```turtle folio:document
implementation:folio\/document-source a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "Prepare a bounded document collection as typed facts using its selected vocabulary." ;
    x0k:cites architecture:folio-backends,
        implementation:folio\/document-vocabulary ;
    x0k:implements design:domains-of-your-own ;
    x0k:motivatedBy intent:c5ccd003-77d6-4b0d-8824-649f6221c259 ;
    folio:tangleCrate "crates/x0k-folio-cli" ;
    folio:tangleRoot "src/source.rs" .
```
<a name="chunk-export-source"></a><sub>[`src/lib.rs`](../../crates/x0k-folio-cli/src/lib.rs) · `#export-source`</sub>

```rust {#export-source file="src/lib.rs"}
pub mod source;
```

# Documents become a queryable collection

A Paper definition in one document gives a paper instance in another its
meaning. We first prepare the selected vocabulary, then project each Folio
document against it. Plain Markdown contributes neither definitions nor facts.
The adapter holds no database, host registry, or private x0k type.

Preparation is a bounded filesystem snapshot. Definition errors refuse that
snapshot; document errors remain attached to individual paths. An ingestion
engine can retain each invalid document's last good contribution. A changed
file refuses the prepared projection: callers prepare again before reconciling.

## The snapshot contract

The source owns sorted paths, per-path results, a vocabulary fingerprint, the
namespace each compact prefix expanded to while it read them, and the edge
predicates that vocabulary declares.
A default collection admits at most 100,000 Markdown files, 16 MiB per file,
and 512 MiB of source bytes. Symlinks are not followed. These limits bound
Markdown input; projection and parser allocation add overhead. The caller
owns loading and bounding the supplied ontology model.

<a name="chunk-source-contract"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#source-contract`</sub>

```rust {#source-contract}
use std::collections::BTreeMap;
use std::path::{Path, PathBuf};
use std::io::Read;
use anyhow::{anyhow, bail, ensure, Context, Result};
use x0k_fact_projection::{envelope_predicates, FactEntry, FactValue};
use x0k_folio::colophon::{
    find_header, parse_envelope_in, parse_turtle, predeclared_prefixes, FolioError, Literal, RDF_JSON,
    XSD_BOOLEAN, XSD_DECIMAL, XSD_DOUBLE, XSD_INTEGER,
};
use x0k_folio::inline_entity::Object;
use x0k_folio::document_vocabulary::{
    self as vocabulary, DeclaredInstance, DocumentSource as VocabularySource,
};
use x0k_folio_ingest::lifecycle::{DocumentProjection, DocumentSource};
use x0k_ontology::concept_facts::{OntologyModel, OntologyValue, RDF_TYPE, X0K_NS};

pub const MAX_FILES: usize = 100_000;
pub const MAX_FILE_BYTES: u64 = 16 * 1024 * 1024;
pub const MAX_TOTAL_BYTES: usize = 512 * 1024 * 1024;
pub const BASE_VOCABULARY_SOURCE: &str = ".folio-base-vocabulary";

#[derive(Debug, Clone, serde::Serialize)]
pub struct SourceDiagnostic {
    pub path: PathBuf,
    pub error: Option<String>,
    pub non_folio: bool,
}

struct Prepared {
    raw_hash: String,
    projection: std::result::Result<Option<DocumentProjection>, String>,
}

pub struct FolioSource {
    roots: Vec<PathBuf>,
    fingerprint: String,
    namespaces: BTreeMap<String, String>,
    edge_predicates: BTreeMap<String, String>,
    prepared: BTreeMap<PathBuf, Prepared>,
    diagnostics: Vec<SourceDiagnostic>,
    base_bytes: Option<Vec<u8>>,
}
```

## Definitions precede envelope interpretation

Reading all source bytes once makes collection order irrelevant. A vocabulary
block inside a Folio document contributes to the selected model even when
that document's header needs a class from another document. The shared format
library owns the Turtle carrier.

<a name="chunk-prepare-source"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#prepare-source`</sub>

```rust {#prepare-source}
impl FolioSource {
    pub fn prepare(root: &Path, base: OntologyModel) -> Result<Self> {
        Self::prepare_with_provenance(root, base, "selected vocabulary")
    }

    pub fn prepare_with_provenance(root: &Path, base: OntologyModel, origin: &str) -> Result<Self> {
        Self::prepare_roots_with_provenance(&[root.to_path_buf()], base, origin)
    }

    pub fn prepare_roots_with_provenance(roots: &[PathBuf], base: OntologyModel, origin: &str) -> Result<Self> {
        ensure!(!roots.is_empty(), "at least one Folio collection root is required");
        let mut canonical = Vec::with_capacity(roots.len());
        for root in roots {
            let root = root.canonicalize().context("open Folio collection")?;
            ensure!(root.is_dir(), "Folio collection root must be a directory: {}", root.display());
            canonical.push(root);
        }
        canonical.sort();
        canonical.dedup();
        let base_path = canonical[0].join(BASE_VOCABULARY_SOURCE);
        if base_path.symlink_metadata().is_ok() {
            bail!("reserved vocabulary source collides with {}", base_path.display());
        }
        let mut contents = BTreeMap::new();
        let mut total = 0usize;
        for root in &canonical {
            for entry in walkdir::WalkDir::new(root).follow_links(false) {
                let entry = entry.context("discover Folio collection")?;
                if !entry.file_type().is_file() || !is_markdown(entry.path()) { continue; }
                if contents.contains_key(entry.path()) { continue; }
                if contents.len() >= MAX_FILES { bail!("collection exceeds 100000 Markdown files"); }
                let size = entry.metadata()?.len();
                if size > MAX_FILE_BYTES { bail!("{} exceeds 16 MiB", entry.path().display()); }
                let bytes = read_markdown(entry.path())?;
                total += bytes.len();
                if total > MAX_TOTAL_BYTES { bail!("collection exceeds 512 MiB"); }
                contents.insert(entry.path().to_path_buf(), bytes);
            }
        }
        let text: Vec<_> = contents.iter().filter_map(|(path, bytes)| {
            std::str::from_utf8(bytes).ok().filter(|body| claims_folio(body))
                .map(|body| (path.to_string_lossy().to_string(), body))
        }).collect();
        let documents: Vec<_> = text.iter().map(|(id, body)| VocabularySource { id, body }).collect();
        let vocabulary = vocabulary::load_definitions(&documents, &base)
            .context("prepare collection vocabulary")?;
        let fingerprint = vocabulary_fingerprint(&vocabulary.model);
        let namespaces = namespace_table(&vocabulary.model);
        let edge_predicates = edge_predicate_table(&vocabulary.model);
        let mut source = Self { roots: canonical, fingerprint, namespaces, edge_predicates, prepared: BTreeMap::new(), diagnostics: Vec::new(), base_bytes: None };
        let mut instances = Vec::new();
        for (path, bytes) in &contents {
            let result = prepare_document(path, bytes, &vocabulary, &mut instances);
            let projection = result.map_err(|error| format!("{error:#}"));
            source.diagnostics.push(SourceDiagnostic {
                path: path.clone(),
                non_folio: matches!(projection, Ok(None)),
                error: projection.as_ref().err().cloned(),
            });
            source.prepared.insert(path.clone(), Prepared {
                raw_hash: blake3::hash(bytes).to_hex().to_string(), projection,
            });
        }
        // Reject every owner of a duplicate identity, without choosing a winner.
        let mut owners: BTreeMap<&str, std::collections::BTreeSet<&str>> = BTreeMap::new();
        for instance in &instances {
            owners.entry(&instance.iri).or_default().insert(&instance.source.document);
        }
        let mut conflicts: BTreeMap<PathBuf, Vec<String>> = BTreeMap::new();
        for (identity, paths) in owners.iter().filter(|(_, paths)| paths.len() > 1) {
            let error = format!("duplicate instance {identity} in {}",
                paths.iter().copied().collect::<Vec<_>>().join(" and "));
            for path in paths {
                conflicts.entry(PathBuf::from(path)).or_default().push(error.clone());
            }
        }
        for diagnostic in &mut source.diagnostics {
            if let Some(errors) = conflicts.get(&diagnostic.path) {
                let error = errors.join("; ");
                diagnostic.error = Some(error.clone());
                source.prepared.get_mut(&diagnostic.path).unwrap().projection = Err(error);
            }
        }
        instances.retain(|instance| !conflicts.contains_key(Path::new(&instance.source.document)));
        // Known cross-document ranges still require a consistent collection model.
        vocabulary::validate_relationships(&vocabulary.model, &instances)?;
        if !base.facts().is_empty() {
            let (bytes, projection) = base_projection(&source.roots, &base, origin)?;
            source.prepared.insert(base_path, Prepared {
                raw_hash: blake3::hash(&bytes).to_hex().to_string(),
                projection: Ok(Some(projection)),
            });
            source.base_bytes = Some(bytes);
        }
        Ok(source)
    }

    pub fn vocabulary_source_count(&self) -> usize { usize::from(self.base_bytes.is_some()) }
    pub fn is_vocabulary_source(&self, path: &Path) -> bool {
        path == self.roots[0].join(BASE_VOCABULARY_SOURCE)
    }
    pub fn root(&self) -> &Path { &self.roots[0] }
    pub fn roots(&self) -> &[PathBuf] { &self.roots }
    pub fn fingerprint(&self) -> &str { &self.fingerprint }
    pub fn namespaces(&self) -> &BTreeMap<String, String> { &self.namespaces }
    pub fn edge_predicates(&self) -> &BTreeMap<String, String> { &self.edge_predicates }
    pub fn diagnostics(&self) -> &[SourceDiagnostic] { &self.diagnostics }
}
```

## The selected base is a source of its own

A supplied vocabulary contributes through a reserved virtual source path,
`.folio-base-vocabulary`, beneath the corpus root. No file is written there;
an existing filesystem entry refuses preparation. The source's read hook returns
a deterministic snapshot instead. The normal ingestion engine owns its updates,
acknowledgements and deletion when the selected base becomes empty. This
virtual source participates only in collection reconciliation; individual
filesystem events accept Markdown paths, so they cannot delete a virtual
contribution merely because it has no file.

The synthetic identity is stable across model revisions. Its provenance records
the caller's selection, such as a module directory or the shipped vocabulary.
Document-carried blocks retain their own document and byte-span provenance.
An empty base creates no synthetic source and contributes no bundled ontology.

<a name="chunk-project-base"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#project-base`</sub>

```rust {#project-base}
fn ontology_fact(fact: &x0k_ontology::concept_facts::OntologyFact) -> FactEntry {
    let value = match &fact.value {
        OntologyValue::Text(value) => FactValue::Text(value.clone()),
        OntologyValue::Entity(value) => FactValue::EntityRef(value.clone()),
    };
    FactEntry::new(&fact.entity, &fact.predicate, value)
}

fn base_projection(roots: &[PathBuf], base: &OntologyModel, origin: &str) -> Result<(Vec<u8>, DocumentProjection)> {
    let path = roots[0].join(BASE_VOCABULARY_SOURCE);
    let identity = if roots.len() == 1 {
        blake3::hash(roots[0].to_string_lossy().as_bytes()).to_hex().to_string()
    } else {
        let mut hasher = blake3::Hasher::new();
        for root in roots {
            let text = root.to_string_lossy();
            hasher.update(&(text.len() as u64).to_le_bytes());
            hasher.update(text.as_bytes());
        }
        hasher.finalize().to_hex().to_string()
    };
    let uri = format!("urn:folio:base-vocabulary:{identity}");
    let ordered: std::collections::BTreeSet<_> = base.facts().iter().collect();
    let records: Vec<_> = ordered.iter().map(|fact| match &fact.value {
        OntologyValue::Text(value) => (&fact.entity, &fact.predicate, "text", value),
        OntologyValue::Entity(value) => (&fact.entity, &fact.predicate, "entity", value),
    }).collect();
    let bytes = serde_json::to_vec(&(origin, records))?;
    let mut batches: BTreeMap<String, Vec<FactEntry>> = BTreeMap::new();
    for fact in ordered {
        batches.entry(fact.entity.clone()).or_default().push(ontology_fact(fact));
    }
    for (entity, facts) in &mut batches {
        facts.push(FactEntry::new(entity, base.expand("x0k:folio/sourceDocument"), FactValue::EntityRef(uri.clone())));
    }
    batches.entry(uri.clone()).or_default().extend([
        FactEntry::new(&uri, base.expand("x0k:folio/sourceKind"), FactValue::Text("selected-vocabulary".into())),
        FactEntry::new(&uri, base.expand("x0k:folio/sourceOrigin"), FactValue::Text(origin.into())),
        FactEntry::new(&uri, base.expand("x0k:folio/sourcePath"), FactValue::Text(path.to_string_lossy().into())),
    ]);
    Ok((bytes, DocumentProjection { uri, content_hash: String::new(), batches: batches.into_iter().collect() }))
}
```

An id reaches the store expanded — `model.expand` turns `paper:design/alpha`
into the namespace its module declared — and nothing downstream can undo that
without the same table. So the source keeps it: every prefix the assembled
model licenses, paired with the namespace it expands to, base namespace
included. A reader asking a question later types the prefix their own
documents are written in, and an answer that resolves it any other way is
about a document that does not exist.

<a name="chunk-namespace-table"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#namespace-table`</sub>

```rust {#namespace-table}
/// Every compact prefix this collection's vocabulary licenses, and the
/// namespace it expands to. The base namespace is always licensed; the rest
/// come from the selected modules and the collection's own ontology blocks,
/// which is the same set `expand` resolves against when a document's id is
/// projected.
fn namespace_table(model: &OntologyModel) -> BTreeMap<String, String> {
    let mut table = BTreeMap::from([("x0k".to_string(), X0K_NS.to_string())]);
    table.extend(model.extension_namespaces());
    table
}
```

The same argument reaches one question further. "What leaves this document"
is asked one predicate at a time, and the asker has to know which predicates
exist — which, in a collection with a module of its own, is not the list the
binary compiled. So the source records those too, each under its compact term
(`x0k:motivatedBy`, `bs:supersededBy`) — the spelling a header writes it with,
and the label a row carries back.

<a name="chunk-edge-predicate-table"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#edge-predicate-table`</sub>

```rust {#edge-predicate-table}
/// Every object property this collection's vocabulary declares, keyed by its
/// compact term. The value is the expanded IRI a fact is stored under.
fn edge_predicate_table(model: &OntologyModel) -> BTreeMap<String, String> {
    model.object_properties().into_iter()
        .map(|property| (property.uri.clone(), model.expand(&property.uri)))
        .collect()
}
```

The fingerprint covers sorted vocabulary facts with length-delimited fields;
it is independent of file ordering. The projection version participates so a
changed mapping cannot silently reuse checkpoints from the old mapping.

<a name="chunk-stamp-vocabulary"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#stamp-vocabulary`</sub>

```rust {#stamp-vocabulary}
fn vocabulary_fingerprint(model: &OntologyModel) -> String {
    let mut hash = blake3::Hasher::new();
    hash.update(b"folio-document-source-v2");
    let ordered: std::collections::BTreeSet<_> = model.facts().iter().collect();
    for fact in ordered {
        let (tag, value) = match &fact.value {
            OntologyValue::Text(value) => (b't', value),
            OntologyValue::Entity(value) => (b'e', value),
        };
        hash.update(&[tag]);
        for field in [&fact.entity, &fact.predicate, value] {
            hash.update(&(field.len() as u64).to_le_bytes());
            hash.update(field.as_bytes());
        }
    }
    hash.finalize().to_hex().to_string()
}

/// A document whose first fenced block is a header: its graph blocks are
/// read for vocabulary, and its header for the document.
fn claims_folio(content: &str) -> bool {
    find_header(content).is_some()
}

fn read_markdown(path: &Path) -> Result<Vec<u8>> {
    let mut bytes = Vec::new();
    std::fs::File::open(path)?.take(MAX_FILE_BYTES + 1).read_to_end(&mut bytes)?;
    if bytes.len() as u64 > MAX_FILE_BYTES { bail!("{} exceeds 16 MiB", path.display()); }
    Ok(bytes)
}

fn is_markdown(path: &Path) -> bool {
    path.extension().is_some_and(|ext| ext.eq_ignore_ascii_case("md"))
}
```

## A projection belongs to one prepared revision

Even an unchanged document must be reconsidered after its vocabulary changes.
The engine's revision hook combines the source bytes and model fingerprint.
Ordinary edits remain local. The same checkpoint tracks vocabulary changes,
so stale facts are retracted through normal source recovery.

<a name="chunk-serve-source"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#serve-source`</sub>

```rust {#serve-source}
impl DocumentSource for FolioSource {
    fn discover(&self, root: &Path) -> Result<Vec<PathBuf>> {
        if root.canonicalize()? != self.roots[0] { bail!("prepared source belongs to a different root"); }
        Ok(self.prepared.keys().cloned().collect())
    }
    fn accepts(&self, path: &Path) -> bool { is_markdown(path) }
    fn read(&self, path: &Path) -> Result<Vec<u8>> {
        if path == self.roots[0].join(BASE_VOCABULARY_SOURCE) {
            return self.base_bytes.clone().ok_or_else(|| anyhow!("no selected base vocabulary"));
        }
        read_markdown(path)
    }
    fn revision_hash(&self, bytes: &[u8]) -> String {
        let mut hash = blake3::Hasher::new();
        hash.update(self.fingerprint.as_bytes());
        hash.update(bytes);
        hash.finalize().to_hex().to_string()
    }
    fn project(&self, path: &Path, bytes: &[u8], hash: &str) -> Result<Option<DocumentProjection>> {
        let prepared = self.prepared.get(path).ok_or_else(|| anyhow!("source was not prepared: {}", path.display()))?;
        if prepared.raw_hash != blake3::hash(bytes).to_hex().as_str() {
            bail!("source changed after preparation: {}", path.display());
        }
        let mut projection = prepared.projection.clone().map_err(|error| anyhow!(error))?;
        if let Some(projection) = &mut projection { projection.content_hash = hash.to_string(); }
        Ok(projection)
    }
}
```

## Envelopes, definitions, and instances share typed facts

Envelope metadata projects to **the term the vocabulary declares**. That
sentence is the whole contract, and it had been half-true: `summary` went out
as `x0k:summary` while its five neighbours went out as `x0k:folio/docType`,
`x0k:folio/status`, `x0k:folio/concern` and the rest — a parallel spelling for
words `document.ttl` already defines. The failure mode is the bad one. A
reader greps the vocabulary they were told to read, writes a query on
`#status`, and gets **zero rows and no error**, because a predicate no fact
uses is not a mistake to a datalog engine, just a join that matches nothing.
Two maintainers evaluating the tool on the same day each lost an evening
there, one of them recovering only by reading this file's source.

The header closes that gap by construction: it is written in the
vocabulary's own terms, so every statement it makes is projected as the fact
it states — subject, predicate and object as written, the class included as
`rdf:type`. There is no field table to keep in agreement with `document.ttl`;
there is only the vocabulary. One default is stated for the document: a body
format the header does not state is `markdown`, and the projection says so, so
every document answers `x0k:bodyFormat`.

The folio daemon writes the same headers to the entry spine through
`x0k_fact_projection::project_envelope`, and the two projectors must name one
term per field — a reader who queries the term one of them emitted and reads
what the other wrote would get zero rows and no error. The spine side's terms
live once, in `x0k_fact_projection::envelope_predicates`, and
`header_fields_carry_the_substrate_spelling` below projects one header both
ways and pins which terms both sides assert and which each carries alone.

The `folio:` namespace holds two kinds of term. **Provenance** — which file a
document was read from, which document a declaration block sits in, at what
byte offsets, which vocabulary was selected — is minted by this projection
and is about the projection, not about the document. **Tool configuration** —
`folio:tangleCrate` and its neighbours — is stated by the document and
projected like every other statement it makes.

Definitions keep the original RDF predicates and values. A header statement
whose object is an IRI is an edge, and its predicate must be an object
property the vocabulary declares, or the document is refused. References
remain entity values, never strings with an encoding prefix.

<a name="chunk-project-document"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#project-document`</sub>

```rust {#project-document}
fn prepare_document(
    path: &Path, bytes: &[u8], vocabulary: &vocabulary::DocumentVocabulary,
    all_instances: &mut Vec<DeclaredInstance>,
) -> Result<Option<DocumentProjection>> {
    let content = std::str::from_utf8(bytes).context("Markdown is not UTF-8")?;
    let model = &vocabulary.model;
    let envelope = match parse_envelope_in(model, content) {
        Ok((envelope, _)) => envelope,
        Err(FolioError::NoHeader | FolioError::Untyped) => return Ok(None),
        Err(error) => return Err(error.into()),
    };
    let identity = x0k_folio::entity_id::EntityId::parse_in(model, &envelope.id)?;
    let uri = model.expand(&identity.to_string());
    let path_id = path.to_string_lossy();
    let documents = [VocabularySource { id: &path_id, body: content }];
    let instances = vocabulary::collect_instances(&documents, model)?;
    let header = find_header(content).ok_or_else(|| anyhow!("header vanished between reads"))?;
    let prefixes = predeclared_prefixes(model);
    let properties: std::collections::BTreeSet<String> =
        model.object_properties().iter().map(|property| model.expand(&property.uri)).collect();
    let mut facts = Vec::new();
    // Every statement the header makes is a fact, as written: the class as
    // `rdf:type`, an edge as an entity value, a literal by its datatype.
    let mut body_format_stated = false;
    for triple in parse_turtle(&header.text, &prefixes, header.line + 1)? {
        let predicate = triple.predicate.as_str().to_string();
        let value = match triple.object {
            oxrdf::Term::NamedNode(node) => {
                if predicate != RDF_TYPE && !properties.contains(&predicate) {
                    bail!("unknown header object property {}", model.compact(&predicate).unwrap_or(predicate));
                }
                FactValue::EntityRef(node.into_string())
            }
            oxrdf::Term::Literal(literal) => literal_value(&Literal {
                value: literal.value().to_string(),
                datatype: literal.datatype().as_str().to_string(),
            })?,
            oxrdf::Term::BlankNode(_) => bail!("a header holds no blank nodes"),
        };
        body_format_stated |= predicate == model.expand(envelope_predicates::BODY_FORMAT);
        facts.push(FactEntry::new(&uri, predicate, value));
    }
    if !body_format_stated {
        facts.push(FactEntry::new(&uri, model.expand(envelope_predicates::BODY_FORMAT),
            FactValue::Text(envelope.body_format.clone())));
    }
    facts.push(FactEntry::new(&uri, model.expand("x0k:folio/sourcePath"), FactValue::Text(path_id.to_string())));
    for block in vocabulary.definition_blocks.iter().filter(|block| block.source.document == path_id) {
        let mut entities = std::collections::BTreeSet::new();
        for fact in &block.facts {
            facts.push(ontology_fact(fact));
            entities.insert(fact.entity.clone());
        }
        for entity in entities {
            source_facts(&mut facts, &entity, &uri, block.source.bytes.clone(), model);
        }
    }
    for instance in &instances { project_instance(instance, &uri, model, &mut facts)?; }
    all_instances.extend(instances);
    let mut batches: BTreeMap<String, Vec<FactEntry>> = BTreeMap::new();
    for fact in facts { batches.entry(fact.entity.clone()).or_default().push(fact); }
    Ok(Some(DocumentProjection { uri, content_hash: String::new(), batches: batches.into_iter().collect() }))
}
```

## Literals keep their type

A literal is stored by the datatype the block wrote: a string as text, a bare
`true` as a boolean, a bare integer as a signed integer (unsigned past the
signed range), a decimal or double as a float, an `rdf:JSON` literal as record
bytes — the JSON exactly as written. Several objects are several facts. A
literal is preserved as written and not refused here; `check` reads each one
against the datatype property it names, under the same predicate this
projection writes it with ([`checking.md`](checking.md), *Literal fields*). An
instance's heading and prose become its `title` and `description` in its own
namespace, unless the block states them. Beside where its block sits, an
instance records its place among its document's instances of its class,
`folio:sourceOrdinal`, counted from 1 in the order the document declares them
([`inline-entities.md`](inline-entities.md), *The record*): the store answers
instances by id, and the place is how a reader gets them back in the
document's order.

<a name="chunk-project-instance"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#project-instance`</sub>

```rust {#project-instance}
fn project_instance(instance: &DeclaredInstance, document: &str, model: &OntologyModel, facts: &mut Vec<FactEntry>) -> Result<()> {
    facts.push(FactEntry::new(&instance.iri, RDF_TYPE, FactValue::EntityRef(instance.concept.clone())));
    let namespace = model.expand(&format!("{}:", instance.entity.uri.scheme));
    for (predicate, object) in &instance.entity.statements {
        let Object::Literal(literal) = object else { continue };
        facts.push(FactEntry::new(&instance.iri, predicate, literal_value(literal)?));
    }
    for (key, value) in [("title", &instance.entity.title), ("description", &instance.entity.description)] {
        let predicate = format!("{namespace}{key}");
        if !value.is_empty() && !instance.entity.statements.iter().any(|(p, _)| *p == predicate) {
            facts.push(FactEntry::new(&instance.iri, predicate, FactValue::Text(value.clone())));
        }
    }
    for relation in vocabulary::validate_relationships(model, std::slice::from_ref(instance))? {
        facts.push(FactEntry::new(relation.subject, relation.predicate, FactValue::EntityRef(relation.object)));
    }
    source_facts(facts, &instance.iri, document, instance.source.bytes.clone(), model);
    facts.push(FactEntry::new(&instance.iri, model.expand(x0k_folio::inline_entity::SOURCE_ORDINAL),
        FactValue::UnsignedInt(instance.entity.ordinal as u128)));
    Ok(())
}

/// A literal as the fact it is stored as, by its datatype.
fn literal_value(literal: &Literal) -> Result<FactValue> {
    let lexical = literal.value.as_str();
    Ok(match literal.datatype.as_str() {
        XSD_BOOLEAN => FactValue::Boolean(match lexical { "true" | "1" => true, "false" | "0" => false,
            other => bail!("{other:?} is not a boolean") }),
        XSD_INTEGER => match lexical.trim_start_matches('+').parse::<i64>() {
            Ok(n) => FactValue::SignedInt(n.into()),
            Err(_) => FactValue::UnsignedInt(lexical.trim_start_matches('+').parse::<u64>()
                .map_err(|_| anyhow!("{lexical:?} is not an integer this store holds"))?.into()),
        },
        XSD_DECIMAL | XSD_DOUBLE => FactValue::Float(lexical.parse::<f64>()
            .map_err(|_| anyhow!("{lexical:?} is not a number"))?),
        RDF_JSON => FactValue::Record(lexical.as_bytes().to_vec()),
        _ => FactValue::Text(lexical.to_string()),
    })
}

fn source_facts(facts: &mut Vec<FactEntry>, entity: &str, document: &str, bytes: std::ops::Range<usize>, model: &OntologyModel) {
    for (key, value) in [
        ("sourceDocument", FactValue::EntityRef(document.to_string())),
        ("sourceStart", FactValue::UnsignedInt(bytes.start as u128)),
        ("sourceEnd", FactValue::UnsignedInt(bytes.end as u128)),
    ] {
        facts.push(FactEntry::new(entity, model.expand(&format!("x0k:folio/{key}")), value));
    }
}
```

## The Paper collection exercises both declaration orders

These tests cross document boundaries, preserve typed fields and references,
and distinguish ordinary Markdown from a malformed Folio document. A changed
definition invalidates the untouched instance document's revision.
Source recovery is asserted by reconciling until the checkpoint carries the
acknowledged revision, and the wait is counted in reconcile passes rather than
seconds. The claim is that acknowledgement arrives, not that it arrives
quickly: a contended machine makes a pass slower without making it less
complete, so a clock over the whole convergence would only test throughput.
Every Dialog-backed test here hands delivery the grace the ingester permits,
which makes the backend's own acknowledgement the thing waited on instead of
the daemon's tuned default, and a pass that still falls short reports the file,
the backend, and the wanted versus observed revision.
short reports the file, the backend, and the wanted versus observed revision.

<a name="chunk-test-source"></a><sub>[`src/source.rs`](../../crates/x0k-folio-cli/src/source.rs) · `#test-source`</sub>

````rust {#test-source}
#[cfg(test)]
mod tests {
    use super::*;

    /// The grace a durability assertion wants from delivery: a pass waits on
    /// the backend's own acknowledgement rather than racing the ingester's
    /// daemon-tuned default, so contention slows a test without changing what
    /// it observes. Capped by the ingester at thirty seconds.
    const GRACE: std::time::Duration = std::time::Duration::from_secs(30);

    /// A wiki document: `id` is its subject as Turtle (`wiki:instance`).
    fn envelope(id: &str, body: &str) -> String {
        format!("```turtle folio:document\n{id} a x0k:Wiki .\n```\n{body}")
    }

    fn definitions() -> &'static str {
        r#"```turtle folio:graph
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix vann: <http://purl.org/vocab/vann/> .
@prefix p: <https://example.test/paper#> .
<https://example.test/module/paper> a owl:Ontology ;
    vann:preferredNamespacePrefix "paper" ;
    vann:preferredNamespaceUri "https://example.test/paper#" .
p:Paper a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .
p:cites a owl:ObjectProperty ; rdfs:domain p:Paper ; rdfs:range p:Paper ;
    rdfs:isDefinedBy <https://example.test/module/paper> .
```
"#
    }

    /// A paper instance; `target` is written as Turtle (`paper:paper\/beta`).
    fn paper(name: &str, target: Option<&str>) -> String {
        let edge = target.map(|target| format!(" ;\n    paper:cites {target}")).unwrap_or_default();
        format!("## {name}\nA paper.\n\n```turtle folio:graph\npaper:paper\\/{name} a paper:Paper ;\n    paper:reviewed true ;\n    paper:pages 12 ;\n    paper:score 1.5{edge} .\n```\n")
    }

    fn project(source: &FolioSource, path: &Path) -> DocumentProjection {
        let bytes = std::fs::read(path).unwrap();
        source.project(path, &bytes, &source.revision_hash(&bytes)).unwrap().unwrap()
    }

    fn selected_base(label: &str) -> OntologyModel {
        let text = definitions().replace("p:Paper a owl:Class",
            &format!("p:Paper rdfs:label \"{label}\" ; a owl:Class"));
        vocabulary::load_definitions(
            &[VocabularySource { id: "base.ttl", body: &text }], &OntologyModel::new([])).unwrap().model
    }

    async fn query_values(backend: &x0k_folio_dialog::DialogBackend, predicate: &str) -> Vec<FactValue> {
        let request = x0k_folio_dialog::QueryRequest {
            premises: vec![serde_json::json!({
                "assert": {"with": {"value": {"the": predicate, "cardinality": "many"}}},
                "where": {"this": {"?": {"name": "entity"}}, "value": {"?": {"name": "value"}}}
            })],
            select: vec!["value".into()], ..Default::default()
        };
        backend.query(request).await.unwrap().rows.into_iter()
            .map(|row| row["value"].clone()).collect()
    }

    #[tokio::test]
    async fn selected_base_updates_and_removal_use_normal_source_recovery() {
        // A visible Dialog commit can precede its lifecycle acknowledgement, so
        // the checkpoint is reconciled until it catches up. The budget is
        // reconcile passes, never the clock: load makes a pass slower, not less
        // complete, and a stopwatch over the whole convergence would assert
        // throughput where durability is meant. Delivery is given the grace the
        // ingester permits, so a pass waits on the backend's own acknowledgement
        // rather than racing the daemon's tuned default; an absent
        // acknowledgement or a retained tombstone must still fail.
        const PASSES: usize = 8;

        /// One entry per expectation the checkpoint has not met, naming the file,
        /// the backend, and wanted versus observed revision. Empty means settled.
        fn shortfall(
            state: &x0k_folio_ingest::lifecycle::IngesterState,
            expected: &[(PathBuf, String)],
        ) -> Vec<String> {
            let mut lines = Vec::new();
            for (path, hash) in expected {
                let key = path.to_string_lossy();
                let file = state.files.get(key.as_ref());
                let record = state.recovery.get(key.as_ref());
                let applied = record.and_then(|record| record.revisions.get("dialog"))
                    .and_then(|revision| revision.applied_hash.as_deref());
                if file.is_some_and(|file| file.content_hash == *hash && file.acked_by.contains("dialog"))
                    && record.is_some_and(|record| !record.deleted) && applied == Some(hash.as_str()) {
                    continue;
                }
                lines.push(format!(
                    "  {} via backend \"dialog\"\n    \
                     want content {hash}, acknowledged, recovery live and applied\n    \
                     have content {}, acknowledged by [{}], recovery {}, applied {}",
                    path.display(),
                    file.map(|file| file.content_hash.as_str()).unwrap_or("(no entry)"),
                    file.map(|file| file.acked_by.iter().cloned().collect::<Vec<_>>().join(", "))
                        .unwrap_or_default(),
                    match record {
                        None => "absent",
                        Some(record) if record.deleted => "tombstoned",
                        Some(_) => "live",
                    },
                    applied.unwrap_or("(none)")));
            }
            let wanted: std::collections::BTreeSet<String> = expected.iter()
                .map(|(path, _)| path.to_string_lossy().to_string()).collect();
            let present: std::collections::BTreeSet<&String> =
                state.files.keys().chain(state.recovery.keys()).collect();
            for key in present.into_iter().filter(|key| !wanted.contains(key.as_str())) {
                lines.push(format!("  {key} via backend \"dialog\"\n    \
                     want no checkpoint entry at all\n    \
                     have a retained entry"));
            }
            lines
        }

        async fn reconcile_until_acknowledged(
            source: &mut FolioSource,
            root: &Path,
            checkpoint: &Path,
            sinks: &std::sync::Mutex<Vec<x0k_folio_ingest::backend::Backend>>,
            expected: &[(PathBuf, String)],
        ) {
            let started = std::time::Instant::now();
            for pass in 1..=PASSES {
                x0k_folio_ingest::lifecycle::reconcile(
                    source, root, checkpoint, sinks, None).await.unwrap();
                let state = x0k_folio_ingest::checkpoint::load_state(checkpoint).unwrap();
                let missing = shortfall(&state, expected);
                if missing.is_empty() { return; }
                assert!(pass < PASSES, "source recovery did not reach the acknowledged \
                    revisions after {PASSES} reconcile passes ({:.1?} elapsed, informational \
                    — the budget is passes, not time):\n{}", started.elapsed(), missing.join("\n"));
                // A pass whose grace expired leaves its backend still writing;
                // back off so the retry meets a free worker instead of spinning.
                tokio::time::sleep(std::time::Duration::from_millis(10) * pass as u32).await;
            }
        }

        let temporary = tempfile::tempdir().unwrap();
        let root = temporary.path().join("corpus");
        std::fs::create_dir(&root).unwrap();
        let path = root.join("instance.md");
        std::fs::write(&path, envelope("wiki:instance", &paper("one", None))).unwrap();
        let backend = x0k_folio_dialog::DialogBackend::open(temporary.path().join("database")).unwrap();
        let sinks = std::sync::Mutex::new(vec![backend.backend("dialog").with_delivery_grace(GRACE)]);
        let checkpoint = temporary.path().join("checkpoint");
        let mut first = FolioSource::prepare_with_provenance(&root, selected_base("Old"), "directory:base.ttl").unwrap();
        assert_eq!(first.diagnostics().len(), 1);
        assert_eq!(first.vocabulary_source_count(), 1);
        let raw = std::fs::read(&path).unwrap();
        let old_revision = first.revision_hash(&raw);
        let virtual_path = root.join(BASE_VOCABULARY_SOURCE);
        let expected = vec![
            (path.clone(), old_revision.clone()),
            (virtual_path.clone(), first.revision_hash(&first.read(&virtual_path).unwrap())),
        ];
        reconcile_until_acknowledged(&mut first, &root, &checkpoint, &sinks, &expected).await;
        assert_eq!(x0k_folio_ingest::lifecycle::apply_path_change(
            &first, &virtual_path, &checkpoint, &sinks).await.unwrap(), 0);
        let label = "http://www.w3.org/2000/01/rdf-schema#label";
        assert_eq!(query_values(&backend, label).await, vec![FactValue::Text("Old".into())]);
        let origin = selected_base("Old").expand("x0k:folio/sourceOrigin");
        assert_eq!(query_values(&backend, &origin).await, vec![FactValue::Text("directory:base.ttl".into())]);
        let mut changed = FolioSource::prepare_with_provenance(&root, selected_base("New"), "shipped").unwrap();
        assert_ne!(changed.revision_hash(&raw), old_revision);
        let changed_revision = changed.revision_hash(&raw);
        let expected = vec![
            (path.clone(), changed_revision.clone()),
            (virtual_path.clone(), changed.revision_hash(&changed.read(&virtual_path).unwrap())),
        ];
        reconcile_until_acknowledged(&mut changed, &root, &checkpoint, &sinks, &expected).await;
        assert_eq!(query_values(&backend, label).await, vec![FactValue::Text("New".into())]);
        assert_eq!(query_values(&backend, &origin).await, vec![FactValue::Text("shipped".into())]);
        let mut removed = FolioSource::prepare(&root, OntologyModel::new([])).unwrap();
        assert_eq!(removed.vocabulary_source_count(), 0);
        assert!(removed.diagnostics()[0].error.is_some());
        reconcile_until_acknowledged(
            &mut removed, &root, &checkpoint, &sinks,
            &[(path.clone(), changed_revision)],
        ).await;
        assert!(query_values(&backend, label).await.is_empty());
        assert!(query_values(&backend, &origin).await.is_empty());
        let state = x0k_folio_ingest::checkpoint::load_state(&checkpoint).unwrap();
        assert_eq!(state.files.len(), 1, "invalid instance keeps its last good source");
        assert!(!state.files.keys().any(|key| key.ends_with(BASE_VOCABULARY_SOURCE)));
    }

    #[tokio::test]
    async fn duplicate_owners_keep_last_good_while_a_healthy_sibling_advances() {
        let temporary = tempfile::tempdir().unwrap();
        let root = temporary.path().join("corpus");
        std::fs::create_dir(&root).unwrap();
        let paths: Vec<_> = ["one", "two", "healthy"].iter().map(|name| {
            let path = root.join(format!("{name}.md"));
            std::fs::write(&path, envelope(&format!("wiki:{name}"), &paper(name, None))).unwrap();
            path
        }).collect();
        let backend = x0k_folio_dialog::DialogBackend::open(temporary.path().join("database")).unwrap();
        let sinks = std::sync::Mutex::new(vec![backend.backend("dialog").with_delivery_grace(GRACE)]);
        let checkpoint = temporary.path().join("checkpoint");
        let mut first = FolioSource::prepare(&root, selected_base("Paper")).unwrap();
        x0k_folio_ingest::lifecycle::reconcile(&mut first, &root, &checkpoint, &sinks, None).await.unwrap();
        let prior = x0k_folio_ingest::checkpoint::load_state(&checkpoint).unwrap();
        for (index, name) in ["one", "two", "healthy"].iter().enumerate() {
            let body = paper(if index < 2 { "shared" } else { name }, None)
                .replace("paper:pages 12", if index < 2 { "paper:pages 99" } else { "paper:pages 13" });
            std::fs::write(&paths[index], envelope(&format!("wiki:{name}"), &body)).unwrap();
        }
        let mut changed = FolioSource::prepare(&root, selected_base("Paper")).unwrap();
        assert_eq!(changed.diagnostics().iter().filter(|d| d.error.is_some()).count(), 2);
        for path in &paths[..2] {
            let diagnostic = changed.diagnostics().iter().find(|d| &d.path == path).unwrap();
            let error = diagnostic.error.as_deref().unwrap();
            assert!(error.contains("duplicate instance https://example.test/paper#paper/shared"));
            assert!(error.contains("one.md") && error.contains("two.md"));
            let bytes = std::fs::read(path).unwrap();
            assert!(changed.project(path, &bytes, &changed.revision_hash(&bytes)).is_err());
        }
        x0k_folio_ingest::lifecycle::reconcile(&mut changed, &root, &checkpoint, &sinks, None).await.unwrap();
        let after = x0k_folio_ingest::checkpoint::load_state(&checkpoint).unwrap();
        for path in &paths[..2] {
            let key = path.to_string_lossy().to_string();
            assert_eq!(prior.files[&key].content_hash, after.files[&key].content_hash);
        }
        let pages = query_values(&backend, "https://example.test/paper#pages").await;
        assert!(pages.contains(&FactValue::SignedInt(12)));
        assert!(pages.contains(&FactValue::SignedInt(13)));
        assert!(!pages.contains(&FactValue::SignedInt(99)));
        assert_ne!(prior.files[&paths[2].to_string_lossy().to_string()].content_hash,
            after.files[&paths[2].to_string_lossy().to_string()].content_hash);
    }

    #[test]
    fn virtual_source_collision_is_refused_and_snapshot_bytes_are_canonical() {
        let root = tempfile::tempdir().unwrap();
        let model = selected_base("Paper");
        let reordered = OntologyModel::new(model.facts().iter().rev().cloned());
        let first = FolioSource::prepare_with_provenance(root.path(), model, "shipped").unwrap();
        let second = FolioSource::prepare_with_provenance(root.path(), reordered, "shipped").unwrap();
        let path = root.path().join(BASE_VOCABULARY_SOURCE);
        assert_eq!(first.read(&path).unwrap(), second.read(&path).unwrap());
        assert_eq!(first.fingerprint(), second.fingerprint());
        assert!(!path.exists());
        std::fs::write(&path, "operator file").unwrap();
        let error = FolioSource::prepare(root.path(), OntologyModel::new([])).err().unwrap();
        assert!(error.to_string().contains("reserved vocabulary source collides"));
        assert_eq!(std::fs::read_to_string(path).unwrap(), "operator file");
    }

    #[test]
    fn public_paper_corpus_runs_without_a_base_vocabulary() {
        let root = std::path::PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets CARGO_MANIFEST_DIR when it runs a test")).join("examples/papers");
        let source = FolioSource::prepare(&root, OntologyModel::new([])).unwrap();
        assert_eq!(source.diagnostics().len(), 3);
        assert_eq!(source.vocabulary_source_count(), 0);
        let vocabulary = project(&source, &root.join("vocabulary.md"));
        assert!(vocabulary.batches.iter().flat_map(|(_, facts)| facts).any(|fact|
            fact.predicate == "http://purl.org/vocab/vann/preferredNamespaceUri"
                && fact.value == FactValue::Text("https://example.org/papers#".into())));
        assert!(source.diagnostics().iter().all(|d| d.error.is_none() && !d.non_folio));
        let alpha = project(&source, &root.join("alpha.md"));
        assert!(alpha.batches.iter().flat_map(|(_, facts)| facts).any(|fact|
            fact.predicate == "https://example.org/papers#cites"
                && fact.value == FactValue::EntityRef("https://example.org/papers#paper/beta".into())));
    }

    #[test]
    fn paper_collection_preserves_definitions_references_types_and_source_links() {
        let root = tempfile::tempdir().unwrap();
        let alpha = root.path().join("a.md");
        let beta = root.path().join("b.md");
        std::fs::write(&alpha, envelope("wiki:a", &paper("alpha", Some("paper:paper\\/beta")))).unwrap();
        std::fs::write(&beta, envelope("wiki:b", &format!("{}{}", definitions(), paper("beta", None)))).unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        assert!(source.diagnostics().iter().all(|d| d.error.is_none() && !d.non_folio));
        let projection = project(&source, &alpha);
        let facts: Vec<_> = projection.batches.iter().flat_map(|(_, facts)| facts).collect();
        assert!(facts.iter().any(|fact| fact.predicate == "https://example.test/paper#cites"
            && fact.value == FactValue::EntityRef("https://example.test/paper#paper/beta".into())));
        for value in [FactValue::Boolean(true), FactValue::SignedInt(12), FactValue::Float(1.5)] {
            assert!(facts.iter().any(|fact| fact.value == value));
        }
        assert!(facts.iter().any(|fact| fact.predicate.ends_with("folio/sourceDocument")
            && fact.value == FactValue::EntityRef(projection.uri.clone())));
        assert!(project(&source, &beta).batches.iter().any(|(entity, _)| entity == "https://example.test/paper#Paper"));
    }

    #[test]
    fn an_instance_records_its_place_among_its_documents_instances() {
        let root = tempfile::tempdir().unwrap();
        let path = root.path().join("papers.md");
        let body = format!("{}{}{}", definitions(), paper("zeta", None), paper("eta", None));
        std::fs::write(&path, envelope("wiki:papers", &body)).unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        let projection = project(&source, &path);
        let place = |name: &str| -> Vec<FactValue> {
            let entity = format!("https://example.test/paper#paper/{name}");
            projection.batches.iter().filter(|(id, _)| *id == entity).flat_map(|(_, facts)| facts)
                .filter(|fact| fact.predicate.ends_with("folio/sourceOrdinal")).map(|fact| fact.value.clone()).collect()
        };
        assert_eq!(place("zeta"), [FactValue::UnsignedInt(1)], "the first declared is first, whatever its id");
        assert_eq!(place("eta"), [FactValue::UnsignedInt(2)]);
    }

    #[test]
    fn external_header_citations_remain_entity_values() {
        let root = tempfile::tempdir().unwrap();
        let path = root.path().join("citation.md");
        std::fs::write(&path, "# Citation\n\n```turtle folio:document\nwiki:citation a x0k:Wiki ;\n    x0k:cites <https://example.org/paper> .\n```\n").unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::shipped()).unwrap();
        let projection = project(&source, &path);
        assert!(projection.batches.iter().flat_map(|(_, facts)| facts).any(|fact|
            fact.predicate.ends_with("#cites")
                && fact.value == FactValue::EntityRef("https://example.org/paper".into())));
    }

    #[test]
    fn prose_does_not_define_and_invalid_documents_remain_visible() {
        let root = tempfile::tempdir().unwrap();
        std::fs::write(root.path().join("README.md"), definitions()).unwrap();
        let invalid = root.path().join("invalid.md");
        std::fs::write(&invalid, "```turtle folio:document\nnot turtle\n```\n").unwrap();
        let unclosed = root.path().join("unclosed.md");
        std::fs::write(&unclosed, "```turtle folio:document\n").unwrap();
        let unknown = root.path().join("unknown.md");
        std::fs::write(&unknown, envelope("wiki:unknown", &paper("one", None))).unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        assert_eq!(source.diagnostics().iter().filter(|d| d.non_folio).count(), 1);
        assert_eq!(source.diagnostics().iter().filter(|d| d.error.is_some()).count(), 3);
        assert!(source.project(&invalid, &std::fs::read(&invalid).unwrap(), "revision").is_err());
    }

    #[test]
    fn model_changes_revise_unchanged_instances_and_stale_snapshots_refuse_edits() {
        let root = tempfile::tempdir().unwrap();
        let vocabulary = root.path().join("vocabulary.md");
        let instance = root.path().join("instance.md");
        std::fs::write(&vocabulary, envelope("wiki:vocabulary", definitions())).unwrap();
        std::fs::write(&instance, envelope("wiki:instance", &paper("one", None))).unwrap();
        let first = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        let bytes = std::fs::read(&instance).unwrap();
        let changed = definitions().replace("p:Paper a owl:Class", "p:Paper rdfs:label \"Paper\" ; a owl:Class");
        std::fs::write(&vocabulary, envelope("wiki:vocabulary", &changed)).unwrap();
        let second = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        assert_ne!(first.revision_hash(&bytes), second.revision_hash(&bytes));
        assert!(first.project(&instance, b"changed", "new").is_err());
        std::fs::remove_file(vocabulary).unwrap();
        let removed = FolioSource::prepare(root.path(), OntologyModel::new([])).unwrap();
        assert!(removed.diagnostics().iter().any(|d| d.error.is_some()));
    }

    /// One header, two projectors. The folio daemon writes a header to the
    /// entry spine through `x0k_fact_projection::project_envelope`; this
    /// module writes the same header to Dialog-DB. A reader who queries the
    /// term one of them emitted and reads what the other wrote gets zero rows
    /// and no error, so the two must name ONE term per field.
    ///
    /// The three assertions are the whole seam: which text terms both sides
    /// assert, and — named rather than tolerated — which each carries alone.
    /// Edges are excluded: they are entity values on both sides.
    #[test]
    fn header_fields_carry_the_substrate_spelling() {
        use std::collections::BTreeSet;
        use x0k_fact_projection::{envelope_predicates as substrate, project_envelope, ColophonView};
        const DOCUMENT: &str = "# Example\n\n```turtle folio:document\ndesign:example a x0k:Design ;\n    \
            x0k:status \"proposed\" ;\n    x0k:summary \"One line.\" ;\n    x0k:concerns \"a\", \"b\" ;\n    \
            folio:loroDocId \"x0k:document/abc\" ;\n    \
            folio:documentRevisionId \"x0k:document-revision/def\" ;\n    \
            folio:contentHash \"blake3:0123\" .\n```\n";
        let root = tempfile::tempdir().unwrap();
        let path = root.path().join("decision.md");
        std::fs::write(&path, DOCUMENT).unwrap();
        let model = OntologyModel::shipped();
        let source = FolioSource::prepare(root.path(), OntologyModel::shipped()).unwrap();
        let projection = project(&source, &path);
        let text = |value: &FactValue| matches!(value, FactValue::Text(_));
        let mine: BTreeSet<String> = projection.batches.iter()
            .flat_map(|(_, facts)| facts)
            .filter(|fact| fact.entity == projection.uri && text(&fact.value))
            .map(|fact| fact.predicate.clone())
            .collect();

        let (colophon, _) = parse_envelope_in(&model, DOCUMENT).unwrap();
        let materialization = colophon.materialization.clone().unwrap_or_default();
        let theirs: BTreeSet<String> = project_envelope(&ColophonView {
            uri: projection.uri.clone(),
            status: colophon.status.unwrap().as_str().into(),
            class: "x0k:Design".into(),
            subtype: colophon.subtype.clone(),
            body_format: colophon.body_format.clone(),
            concerns: colophon.concerns.clone(),
            materialization_loro_doc_id: materialization.loro_doc_id.clone(),
            materialization_document_revision_id: materialization.document_revision_id.clone(),
            materialization_content_hash: materialization.content_hash.clone(),
            ..ColophonView::default()
        }).iter().filter(|fact| text(&fact.value)).map(|fact| model.expand(&fact.predicate)).collect();

        let expand = |terms: &[&str]| terms.iter().map(|term| model.expand(term)).collect::<BTreeSet<_>>();
        assert_eq!(&theirs & &mine, expand(&[
            substrate::STATUS, substrate::BODY_FORMAT, substrate::CONCERNS,
            substrate::MATERIALIZATION_LORO_DOC, substrate::MATERIALIZATION_REVISION,
            substrate::MATERIALIZATION_CONTENT_HASH]));
        assert!((&theirs - &mine).is_empty(), "{:?}", &theirs - &mine);
        assert_eq!(&mine - &theirs, expand(&[substrate::SUMMARY, "x0k:folio/sourcePath"]));
    }

    #[test]
    fn every_header_statement_is_a_fact_and_an_unknown_edge_refuses() {
        let root = tempfile::tempdir().unwrap();
        let path = root.path().join("page.md");
        std::fs::write(&path, "# Page\n\n```turtle folio:document\nimplementation:folio\\/page a x0k:Implementation ;\n    \
            x0k:status \"draft\" ;\n    x0k:confidence \"high\" ;\n    folio:tangleCrate \"substrate/crates/x\" .\n```\n").unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::shipped()).unwrap();
        let projection = project(&source, &path);
        let facts: Vec<_> = projection.batches.iter().flat_map(|(_, facts)| facts).collect();
        let has = |predicate: &str, value: FactValue| facts.iter().any(|fact| fact.predicate == predicate && fact.value == value);
        assert!(has(RDF_TYPE, FactValue::EntityRef(format!("{X0K_NS}Implementation"))));
        assert!(has(&format!("{X0K_NS}confidence"), FactValue::Text("high".into())));
        assert!(has(&format!("{X0K_NS}folio/tangleCrate"), FactValue::Text("substrate/crates/x".into())));
        assert!(has(&format!("{X0K_NS}bodyFormat"), FactValue::Text("markdown".into())));
        std::fs::write(&path, "```turtle folio:document\nwiki:page a x0k:Wiki ;\n    x0k:shreds wiki:other .\n```\n").unwrap();
        let source = FolioSource::prepare(root.path(), OntologyModel::shipped()).unwrap();
        let error = source.diagnostics()[0].error.as_deref().unwrap();
        assert!(error.contains("unknown header object property x0k:shreds"), "{error}");
    }

    /// Run explicitly against operator-selected files; never embed private corpus fixtures.
    #[test]
    #[ignore]
    fn selected_real_corpus() {
        let root = std::env::var_os("FOLIO_SOURCE_CORPUS").expect("FOLIO_SOURCE_CORPUS");
        let source = FolioSource::prepare(Path::new(&root), OntologyModel::shipped()).unwrap();
        if let Some(diagnostic) = source.diagnostics().iter().find(|d| d.error.is_some()) {
            panic!("{}: {}", diagnostic.path.display(), diagnostic.error.as_ref().unwrap());
        }
        assert!(source.diagnostics().iter().any(|d| !d.non_folio));
    }
}
````

The prepared snapshot is deliberately conservative. Conflicting definitions and
known cross-document range mismatches stop collection preparation. Duplicate
instance identities reject every conflicting document, naming all owners; no
owner wins by traversal order. Healthy documents can still advance. Every rejected
document remains visible in diagnostics and keeps its last good database contribution.
