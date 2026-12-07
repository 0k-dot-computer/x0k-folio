# The faces behind `check`, `affordances`, `declarations` and `icon`

```turtle folio:document
implementation:tangle\/cli-faces a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The three verbs that make a shipped affordance true from the command line: an envelope read against the vocabulary this build compiled, an affordance declaration read out as data, and an icon declaration checked against the profile and written bound to a publication's palette — each proven by running the binary the repository ships." ;
    x0k:concerns "tangle", "cli", "folio", "vocabulary", "affordance", "publishing" ;
    x0k:cites implementation:tangle\/crate,
        implementation:folio\/checking,
        implementation:folio\/inline-entities,
        implementation:icon\/crate,
        implementation:ontology\/load ;
    x0k:implements design:publish-a-region-as-a-repository,
        design:icon-profile,
        affordance:check_a_document_against_shipped_vocabulary,
        affordance:read_declared_affordances,
        affordance:check_an_icon_against_the_profile,
        affordance:show_an_icon_on_a_surface ;
    folio:tangleCrate "crates/x0k-tangle" ;
    folio:tangleRoot "src/faces.rs" .
```

Two of the affordances the `x0k-folio` publication ships claim a human:
[checking a document against the vocabulary that shipped beside it](../../decisions/design/corpus/publish-a-region-as-a-repository/check-a-document-against-its-vocabulary.md "x0k:affordance/check_a_document_against_shipped_vocabulary"), and
[reading the affordances a document declares as data](../../decisions/design/corpus/publish-a-region-as-a-repository/declare-concepts-and-instances.md "x0k:affordance/read_declared_affordances"). Both were true of
the *library* — `x0k_folio::check_corpus` and
`x0k_folio::extract_from_markdown` are public and published — and false
of the *repository*, because nothing a person could run reached either.
The CLI's `check` verified chunk references and stopped; no verb
printed a declaration. A claim on a perception-dependent actor with
nothing to perceive is a false claim, and the design now says so
(`x0k:design/publish-a-region-as-a-repository`, amendment of
2026-09-05). This module is what makes the two claims true from a
shell — and a third pair, from the [icon profile](x0k:design/icon-profile):
[checking an icon against the profile](../../decisions/design/presentation/icon-profile/check-an-icon-against-the-profile.md "x0k:affordance/check_an_icon_against_the_profile")
and [showing it on a surface](../../decisions/design/presentation/icon-profile/show-an-icon-on-any-surface.md "x0k:affordance/show_an_icon_on_a_surface"),
which the `icon` verb makes true for the one surface a shell can
reach, a directory of files. A fourth verb, `declarations`, is plumbing
rather than a claim: every instance a graph block declares, of any
class, as JSON (§ Every declaration, as data).

It holds the mechanism and none of the printing. The CLI
([`crate.md`](crate.md) § The CLI face) calls the functions here and
formats the reports, and every binary that links the CLI — the
`x0k-tangle` the repository ships, the monorepo's `x0k-tangle-bundle` —
prints the same sentences because there is one copy of it. The signifiers for the
verbs live in [`crate.md`](crate.md), under each verb's own heading,
because a signifier is declared where its face lives.

<a name="chunk-doc"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#doc`</sub>

```rust {#doc}
//! The mechanism behind the `check`, `affordances`, `declarations` and
//! `icon` CLI verbs: every folio header under a set of paths read against a
//! named vocabulary, every inline affordance declaration read out as a
//! record, every declared instance of any class read out as data, and
//! every icon declaration checked against the profile and written bound.
//! The CLI (`crate::cli`) calls these and does the printing.
```

<a name="chunk-imports"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#imports`</sub>

```rust {#imports}
use std::collections::{BTreeMap, HashMap, HashSet};
use std::path::{Path, PathBuf};

use anyhow::{Context, Result};
use serde::Serialize;
use x0k_folio::colophon::{
    compact_iri, parse_envelope, parse_envelope_in, predeclared_prefixes, Colophon, DocType,
    FolioError, Literal, RDF_JSON, XSD_BOOLEAN, XSD_DECIMAL, XSD_DOUBLE, XSD_INTEGER,
};
use x0k_folio::document_vocabulary::DocumentSource;
use x0k_folio::envelope_check::{DanglingEdge, Defect};
use x0k_folio::inline_entity::{extract_located, Object};
use x0k_folio::{
    check_corpus, check_declarations, check_instances, declared_facts, document_edges,
    resolve_across,
    extract_from_markdown, CorpusReport, DeclarationReport, EntityId, InlineEntity, ICON_CLASS,
};
use x0k_icon::{check, emit, one_per_grid, Accepted, Grid, Label, Palette};
use x0k_ontology::concept_facts::OntologyModel;

use crate::parser::{parse_document, parse_document_in, ParsedDocument};
```

## The proving chunks

A third thing a document can say about an affordance lives in neither
the header nor a graph block: a code fence that tangles a test may
carry `proves="<affordance id>"` ([`parsing.md`](parsing.md)), which
makes the test the evidence for the claim. All three faces here — the
check, the `affordances` verb, and the repository projector — read that
the same way, so the reader is one function: every chunk of a parsed
document with a non-empty `proves`, with the file it tangles to and the
`#[test]` functions in its bodies. A test function is the `fn` directly
after a `#[test]` line, other attributes between them allowed; nothing
subtler, because the projector asks cargo for these names and cargo's
own filter is no subtler either.

<a name="chunk-proving-chunks"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#proving-chunks`</sub>

```rust {#proving-chunks}
/// One chunk of a tangled document that says what it proves.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProvingChunk {
    /// The chunk's `#name` — with the document's id, the address of
    /// the edge: `<document id>#<chunk>`.
    pub chunk: String,
    /// The crate-relative file the chunk tangles to: its own `file=`,
    /// else the header's `folio:tangleRoot`. `None` when the document
    /// declares neither.
    pub file: Option<PathBuf>,
    /// The affordance ids it proves, as written.
    pub proves: Vec<String>,
    /// The `#[test]` functions in its bodies, in order.
    pub tests: Vec<String>,
    /// Each test's source as the chapter tangles it, aligned with
    /// `tests`: what an affordance's page shows under the test's name.
    pub sources: Vec<String>,
}

/// Every chunk of `parsed` carrying `proves=`, in declaration order.
pub fn proving_chunks(parsed: &ParsedDocument) -> Vec<ProvingChunk> {
    let mut out = Vec::new();
    for name in &parsed.chunk_order {
        for chunk in parsed.chunk_variants(name).unwrap_or_default() {
            if chunk.proves.is_empty() {
                continue;
            }
            let sources = test_fn_sources(&chunk.combined_body());
            out.push(ProvingChunk {
                chunk: name.clone(),
                file: chunk.file_target.clone().or_else(|| parsed.tangle_root.clone()),
                proves: chunk.proves.clone(),
                tests: sources.iter().map(|(name, _)| name.clone()).collect(),
                sources: sources.into_iter().map(|(_, source)| source).collect(),
            });
        }
    }
    out
}

/// The `#[test]` functions in a body: each `fn <name>` after a
/// `#[test]` line, with any further attributes between them skipped.
pub fn test_fn_names(body: &str) -> Vec<String> {
    test_fn_sources(body).into_iter().map(|(name, _)| name).collect()
}

/// Each `#[test]` function in a body with its source: the lines from
/// its `#[test]` to the line before the next, trailing blank lines and
/// any line closing an enclosing item (indented less than the attribute,
/// as a `mod tests` brace is) dropped, and the whole dedented to the
/// margin. A `#[test]` followed by no `fn` names nothing.
pub fn test_fn_sources(body: &str) -> Vec<(String, String)> {
    let lines: Vec<&str> = body.lines().collect();
    let starts: Vec<usize> = lines
        .iter()
        .enumerate()
        .filter(|(_, l)| l.trim().starts_with("#[test]"))
        .map(|(i, _)| i)
        .collect();
    let mut out = Vec::new();
    for (k, &start) in starts.iter().enumerate() {
        let end = starts.get(k + 1).copied().unwrap_or(lines.len());
        let indent = lines[start].len() - lines[start].trim_start().len();
        let mut span: Vec<&str> = lines[start..end].to_vec();
        while span.last().is_some_and(|l| l.trim().is_empty() || l.len() - l.trim_start().len() < indent) {
            span.pop();
        }
        let name = span.iter().skip(1).map(|l| l.trim()).find(|t| !t.starts_with("#[")).and_then(|t| {
            let i = t.find("fn ")?;
            let name: String = t[i + 3..].chars().take_while(|c| c.is_alphanumeric() || *c == '_').collect();
            (!name.is_empty()).then_some(name)
        });
        let Some(name) = name else { continue };
        let source: Vec<String> = span
            .iter()
            .map(|l| {
                let lead = l.len() - l.trim_start().len();
                l[lead.min(indent)..].to_string()
            })
            .collect();
        out.push((name, source.join("\n")));
    }
    out
}
```

## Which documents

The literate verbs discover documents by content sniff — a `.md` whose
header states a tangle target — because a tangler only cares about
those. These verbs care about every document that carries a folio
header, tangling or not: a design document declares affordances and
tangles nothing. So discovery here is the format's own gate: the
document's first fenced block is a `turtle folio:document` header, and
its subject is not `<>`. An untyped `<>` header carries tool
configuration and names nothing, so it counts as no header. A header
that is there and does not parse is discovered — that is what lets the
check report it rather than skip it. A file path is taken as given; a
directory is walked. The result is sorted so two runs over the same
tree print in the same order, and deduplicated because overlapping
paths — `check docs docs/inner` — reach one file twice and the set is
what the verb is about. A document counted twice is a document that
collides with itself, which the vocabulary collector says out loud
(regression: `check_does_not_see_one_document_twice_through_overlapping_paths`).

<a name="chunk-discover"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#discover`</sub>

```rust {#discover}
/// Every `.md` under `paths` that carries a folio header, sorted. A path
/// that is a file is taken as given; a directory is walked. A file
/// reached through two overlapping paths appears once.
pub fn discover_folio_documents(paths: &[PathBuf]) -> Result<Vec<PathBuf>> {
    let mut docs = Vec::new();
    for path in paths {
        if path.is_file() {
            if claims_folio(path) {
                docs.push(path.clone());
            }
        } else if path.is_dir() {
            for entry in walkdir::WalkDir::new(path)
                .into_iter()
                .filter_map(|e| e.ok())
            {
                let p = entry.path();
                if p.extension().is_some_and(|e| e == "md") && claims_folio(p) {
                    docs.push(p.to_path_buf());
                }
            }
        }
    }
    docs.sort();
    docs.dedup();
    Ok(docs)
}

fn claims_folio(path: &Path) -> bool {
    std::fs::read_to_string(path)
        .map(|content| carries_header(&content))
        .unwrap_or(false)
}

/// True when a document carries a folio header that names it: a
/// `turtle folio:document` block whose subject is not `<>`. A header that
/// does not parse still counts — it is a header, and a broken one.
pub fn carries_header(content: &str) -> bool {
    !matches!(parse_envelope(content), Err(FolioError::NoHeader | FolioError::Untyped))
}
```

## Which vocabulary

The check reads documents against a vocabulary, and until now there was
only one to read against: whichever ontology modules the binary was
compiled with. That answer is wrong in the one place the check matters
most. A projected repository ships its own module files — the projector
writes them and records where in `PROVENANCE.json`'s `modules_dir` — and
a reader who builds the CLI in
that repository was, until this function, checking those documents
against a vocabulary compiled from a *different* copy of the tree.

So the vocabulary is resolved in three steps, most specific first: the
directory the caller named, else the one this projection recorded, else
the set this build compiled. The middle step is what makes a projected
repository check itself: the files are right there, the record says
where, and nothing has to be passed.

The first step *adds* to the compiled set rather than replacing it, and
that half is [`select_vocabulary`](../folio/document-vocabulary.md), shared
with `x0k-folio-cli` so the two verbs cannot drift apart again. The second
does replace it, and should: a projection's recorded modules are that
projection's whole vocabulary, not an extension of some other build's.

<a name="chunk-vocabulary"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#vocabulary`</sub>

```rust {#vocabulary}
/// The vocabulary a verb reads a header against.
///
/// `explicit` is `--vocabulary <dir>`, a directory of `*.ttl` module
/// files, read on top of the set this build compiled — `only` reads it
/// alone. With no directory, a projection's own `PROVENANCE.json` names the
/// modules it shipped and those are loaded; with neither, the set this
/// build compiled.
pub fn vocabulary(explicit: Option<&Path>, only: bool) -> Result<OntologyModel> {
    if explicit.is_some() {
        return x0k_folio::document_vocabulary::select_vocabulary(explicit, only)
            .map_err(|error| anyhow::anyhow!(error));
    }
    match projected_modules_dir(Path::new("PROVENANCE.json")) {
        Some(dir) => OntologyModel::load(&dir).with_context(|| {
            format!("loading the modules this projection shipped, from {}", dir.display())
        }),
        None => Ok(OntologyModel::shipped()),
    }
}

/// The module directory a projection recorded, when the record is here and
/// the directory is too. Every other case — no record, no `modules_dir`
/// (the projection shipped no vocabulary), a directory since removed — is
/// `None` rather than an error: this is a default being looked for, not a
/// file being required.
fn projected_modules_dir(provenance: &Path) -> Option<PathBuf> {
    let text = std::fs::read_to_string(provenance).ok()?;
    let record: serde_json::Value = serde_json::from_str(&text).ok()?;
    let dir = PathBuf::from(record.get("modules_dir")?.as_str()?);
    dir.is_dir().then_some(dir)
}
```

## The check

The affordance's text names the two outcomes, and
[`checking.md`](../folio/checking.md) keeps them structurally apart: a
**defect** is the vocabulary failing to express what a document
says, and a **dangling edge** is a well-formed target naming no
document and no declaration in the set — the publication boundary doing
its job. The
report here adds one thing in front of the corpus report: a document
whose header does not parse. The affordance promises that the header is
well formed, and a parse failure is that promise broken, so it counts as
a defect and not as a document to skip.

The check runs over the whole set at once rather than one document at
a time, because whether a target is here is a question about the set.

So is the third outcome. The set's inline declarations — affordances
and the signifiers that present them — are read together and handed to
[`check_declarations`](../folio/checking.md): an affordance claimed for
a human that no signifier signifies is a defect, because a
perception-dependent actor has been promised something with nothing to
perceive (`publish-a-region-as-a-repository`, amendment of 2026-09-05).
It has to be the set, because the signifier is declared where the face
lives — the CLI chapter, the library function's section — and never
beside the claim. Which also means a set can be handed the claims and
none of the faces: `check decisions` on a fresh clone scans every
affordance in the collection and not one signifier. That set is not
answering the question, and `check_declarations` says so — a note rather
than a defect, whose standing `--closed` then decides like any other.

The vocabulary those declarations are *typed* by is a property of the
set as well. A collection defines `paper:Paper` in a `turtle folio:graph`
block and declares papers in `turtle folio:graph` blocks beside it; the
definitions are what `ingest` reads, so they are what the check reads
too, or the header pass would refuse `paper:` as an undeclared prefix
with the definition in the same directory. Both are
[`check_instances`](../folio/checking.md), called before the first
header is parsed because its extended model is what the headers are
then read against. Its defects join the declaration report's and its
dangling targets join the note list, at the same grain and with the same
meaning. The two passes hold one list of ids each, and an edge may aim at
either, so [`resolve_across`](../folio/checking.md) joins them last: an edge
that lands on the other list is taken back, and an id on both is refused.
The report hands that model back, because `check`'s chunk pass
reads the same headers and must not disagree about which of them read.

And so is the fourth, which is the second outcome again from the code's
side. A chunk's `proves=` is an edge from the chapter to an affordance,
and one naming nothing in the set is a dangling edge —
reported beside the header's own, as `proves`, with the chunk's
document as its source. Expected when the set is a projection and the
design stayed home; the thing to read when a test was renamed or a
declaration deleted, since the edge on the chunk outlives both. It resolves
as every other edge does, so a `proves=` naming a document or some other
declaration resolves too, and is refused when its class falls outside the
term's `x0k:Affordance` range, as any edge's is. A `proves=` value that is not an id at all is a
defect, the same one a malformed edge target is.

A header defect that names an undeclared term — an edge's predicate or a
literal statement's, on a document of any class — is located before it
is reported: [`Defect::locate`](../folio/checking.md) reads the line that
wrote the term off the document's text, which this pass holds and the
header parse does not keep.

<a name="chunk-vocabulary-report"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#vocabulary-report`</sub>

```rust {#vocabulary-report}
/// What `check` found reading a set of headers against a vocabulary.
#[derive(Debug)]
pub struct VocabularyReport {
    /// The vocabulary the set was read under: the one asked for, extended
    /// by what the set carries. A caller reading the same documents again
    /// reads them under this, so it agrees with `unparsed`.
    pub model: OntologyModel,
    /// Documents whose header does not parse, each with the parser's
    /// reason. A defect: the header is not well formed.
    pub unparsed: Vec<(String, String)>,
    /// The corpus check over every document that parsed: defects, and
    /// the edges that leave the set.
    pub corpus: CorpusReport,
    /// The declarations the set carries, checked together: a human claim
    /// no signifier signifies is a defect, and it is a question about the
    /// set, because the signifier lives in the chapter that holds the
    /// face, not beside the claim. So is every typed instance read
    /// against the vocabulary the set carries — ours and the reader's
    /// alike — because that vocabulary is a property of the set too.
    pub declarations: DeclarationReport,
}

impl VocabularyReport {
    /// True when every header parsed and the vocabulary expressed
    /// everything every document said. Dangling edges do not affect this.
    pub fn is_clean(&self) -> bool {
        self.unparsed.is_empty() && self.corpus.is_clean()
    }
}
```

<a name="chunk-check-vocabulary"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#check-vocabulary`</sub>

```rust {#check-vocabulary}
/// Read every folio document under `paths` against `model`, extended
/// by the vocabulary the set itself carries. Documents are named by their
/// path in the report.
pub fn check_vocabulary(model: &OntologyModel, paths: &[PathBuf]) -> Result<VocabularyReport> {
    let mut unparsed = Vec::new();
    let mut headers: Vec<(String, Colophon)> = Vec::new();
    let classes: HashSet<String> =
        HashSet::from(["affordance".to_string(), "signifier".to_string()]);
    let mut entities: Vec<InlineEntity> = Vec::new();
    // `(document name, document id, proving chunk)` for every tangled
    // document, judged once the set's affordances are all known.
    let mut proofs: Vec<(String, String, ProvingChunk)> = Vec::new();

    // Read the set once and assemble its vocabulary before parsing the
    // first header: a collection that defines `paper:` in a
    // `turtle folio:graph` block may use `paper:` in an id. The collector
    // is handed whole files, header included, so the line it reports in a
    // diagnostic is a line of the file a reader opens.
    let mut documents: Vec<(String, String)> = Vec::new();
    for path in discover_folio_documents(paths)? {
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        documents.push((path.display().to_string(), content));
    }
    let sources: Vec<DocumentSource<'_>> = documents
        .iter()
        .map(|(name, content)| DocumentSource { id: name.as_str(), body: content.as_str() })
        .collect();
    let instances = check_instances(model, &sources);
    let model = &instances.model;

    for (name, content) in &documents {
        let name = name.clone();
        match parse_envelope_in(model, content) {
            Ok((header, body)) => {
                // A chapter's prose link is an edge — `x0k:presupposes` to a
                // wiki page, `x0k:realizes` to an affordance — and is checked
                // as one. The rule is a chapter's; a wiki page or a
                // publication linking a concept page is linking.
                let mut header = header;
                if matches!(header.doc_type, DocType::Implementation) {
                    header.edges = document_edges(&header.edges, &body);
                }
                // A block the extractor refuses is the `affordances` verb's
                // report; the declaration check reads what parsed.
                entities.extend(extract_from_markdown(&body, &classes).into_iter().flatten());
                if header.tangle.is_some() {
                    if let Ok(parsed) = parse_document_in(model, content) {
                        for chunk in proving_chunks(&parsed) {
                            proofs.push((name.clone(), header.id.clone(), chunk));
                        }
                    }
                }
                headers.push((name, header));
            }
            Err(e) => unparsed.push((name, e.to_string())),
        }
    }
    let mut corpus = check_corpus(model, headers.iter().map(|(name, env)| (name.as_str(), env)));
    // The header parse keeps no line per statement; the text it came from
    // does, and an undeclared term is refused at the line that wrote it.
    let texts: HashMap<&str, &str> = documents.iter().map(|(name, content)| (name.as_str(), content.as_str())).collect();
    for (name, defect) in &mut corpus.defects {
        if let Some(content) = texts.get(name.as_str()) {
            defect.locate(content);
        }
    }
    // Every affordance and signifier is a typed instance too, so the two
    // passes read the same blocks and ask different questions of them.
    // The count is therefore the larger of the two and never their sum,
    // which would count every `x0k:` declaration twice.
    let mut declarations = check_declarations(entities.iter());
    declarations.checked = declarations.checked.max(instances.report.checked);
    declarations.defects.extend(instances.report.defects);
    declarations.dangling = instances.report.dangling;
    declarations.notes.extend(instances.report.notes);
    let declared: HashSet<String> = entities
        .iter()
        .filter(|e| e.class == "affordance")
        .map(|e| e.uri.to_string())
        .collect();
    for (name, doc_id, chunk) in proofs {
        for target in chunk.proves {
            if declared.contains(&target) {
                continue;
            }
            match (
                EntityId::parse_in(model, &doc_id),
                EntityId::parse_in(model, &target),
            ) {
                (Ok(subject), Ok(target)) => corpus.dangling.push(DanglingEdge {
                    source: name.clone(),
                    subject,
                    predicate: "proves".to_string(),
                    target,
                }),
                (_, Err(e)) => corpus.defects.push((
                    name.clone(),
                    Defect::MalformedTarget {
                        predicate: format!("proves (chunk `{}`)", chunk.chunk),
                        value: target,
                        reason: e.to_string(),
                    },
                )),
                (Err(e), _) => corpus.defects.push((
                    name.clone(),
                    Defect::MalformedId {
                        value: doc_id.clone(),
                        reason: e.to_string(),
                    },
                )),
            }
        }
    }
    // Last, so every edge above answers to both lists of ids.
    resolve_across(model, &instances.declared, &mut corpus, &mut declarations);
    Ok(VocabularyReport {
        model: instances.model,
        unparsed,
        corpus,
        declarations,
    })
}
```

## The declarations

An affordance is authored inline — a `turtle folio:graph` block stating
`a x0k:Affordance`, under its own heading — and the extractor in
[`inline-entities.md`](../folio/inline-entities.md) turns the block
into an `InlineEntity` and its facts into `(predicate, value)` pairs,
each predicate its compact term (`x0k:status`, `x0k:claimedFor`).
The record this verb prints is that entity with its facts grouped by
predicate, plus the one fact the document does not declare and the
extractor does not mint: `defined_in`, the id of the document whose
header the block sits under.

The extractor prefixes every fact value with its kind — `entity:` for
an id, `string:` for a literal — so a consumer can tell a reference
from a name. The record keeps that distinction and drops the prefix
grammar: a value is `{"entity": "x0k:actor/human"}` or
`{"string": "wip"}`, which JSON tooling can key on without knowing the
extractor's string form. The title and description are fields of the
record, so their `x0k:title` / `x0k:description` facts are not repeated
under `facts`.

<a name="chunk-fact-value"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#fact-value`</sub>

```rust {#fact-value}
/// One value of a declared fact, with the extractor's kind prefix made
/// a tag: an `entity:` value is an id, a `string:` value a literal.
#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum FactValue {
    Entity(String),
    String(String),
}

impl FactValue {
    fn from_extracted(raw: &str) -> Self {
        if let Some(id) = raw.strip_prefix("entity:") {
            Self::Entity(id.to_string())
        } else if let Some(s) = raw.strip_prefix("string:") {
            Self::String(s.to_string())
        } else {
            Self::String(raw.to_string())
        }
    }
}
```

<a name="chunk-affordance-record"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#affordance-record`</sub>

```rust {#affordance-record}
/// One affordance declaration, as the `affordances` verb prints it.
#[derive(Debug, Clone, Serialize)]
pub struct AffordanceRecord {
    /// The block's subject, compact.
    pub id: String,
    /// The enclosing heading's text.
    pub title: String,
    /// The prose under that heading, with the block excised.
    pub description: String,
    /// The id of the document the block was authored in.
    pub defined_in: String,
    /// Every other declared fact, grouped by compact predicate, values in
    /// the order the extractor emitted them.
    pub facts: BTreeMap<String, Vec<FactValue>>,
    /// The chunks under the paths that tangle tests for it (`proves=`),
    /// in the order met. The relation the verb relays, not derives:
    /// whether the tests pass is the projector's business, at projection.
    pub proofs: Vec<ProofRecord>,
}

/// One proof of an affordance, as the `affordances` verb prints it: the
/// chapter's id and the chunk's name — the edge's address,
/// `<chapter>#<chunk>` — and the `#[test]` functions in the chunk.
#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
pub struct ProofRecord {
    pub chapter: String,
    pub chunk: String,
    pub tests: Vec<String>,
}

/// What `affordances` found under a set of paths.
#[derive(Debug, Default)]
pub struct AffordanceReport {
    pub records: Vec<AffordanceRecord>,
    /// Documents the parser refused and blocks the extractor refused,
    /// each with its path and the reason. Reported and skipped, per the
    /// extractor's contract; never fatal to the batch.
    pub skipped: Vec<(String, String)>,
    /// Proving chunks naming an affordance no document under the paths
    /// declares, as `<chapter>#<chunk>` → the id named. The check reports
    /// these as dangling edges; this verb only relays what it read.
    pub unmatched_proofs: Vec<(String, String)>,
}
```

A malformed block is the extractor's error, not the batch's: the
extractor returns one `Result` per attempted record so a caller can
report per error without dropping the rest, and this keeps that shape.
The record also carries the affordance's **proofs** — the proving
chunks under the same paths that name it, each as its chapter's id, its
chunk's name and its test functions — so the relation reaches a
reader's tooling as data. Relayed, not judged: this verb reads what a
chunk says it proves; whether the test passes is settled where the
tests run, at projection, by the projector on our side.

<a name="chunk-declared-affordances"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#declared-affordances`</sub>

```rust {#declared-affordances}
/// Read every inline affordance declaration under `paths`.
pub fn declared_affordances(paths: &[PathBuf]) -> Result<AffordanceReport> {
    let classes: HashSet<String> = HashSet::from(["affordance".to_string()]);
    let mut report = AffordanceReport::default();
    let mut proofs: Vec<(String, ProofRecord)> = Vec::new();
    for path in discover_folio_documents(paths)? {
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        let name = path.display().to_string();
        let (header, body) = match parse_envelope(&content) {
            Ok(parsed) => parsed,
            Err(e) => {
                report.skipped.push((name, e.to_string()));
                continue;
            }
        };
        for extracted in extract_from_markdown(&body, &classes) {
            match extracted {
                Ok(entity) => report.records.push(record_of(&entity, &header.id)),
                Err(e) => report.skipped.push((name.clone(), e.to_string())),
            }
        }
        if header.tangle.is_some() {
            if let Ok(parsed) = parse_document(&content) {
                for chunk in proving_chunks(&parsed) {
                    let record = ProofRecord {
                        chapter: header.id.clone(),
                        chunk: chunk.chunk,
                        tests: chunk.tests,
                    };
                    for target in chunk.proves {
                        proofs.push((target, record.clone()));
                    }
                }
            }
        }
    }
    // Joined once every declaration under the paths is known, so a proof
    // that precedes its affordance in the walk still finds it.
    for (target, proof) in proofs {
        match report.records.iter_mut().find(|r| r.id == target) {
            Some(record) => record.proofs.push(proof),
            None => report
                .unmatched_proofs
                .push((format!("{}#{}", proof.chapter, proof.chunk), target)),
        }
    }
    Ok(report)
}

fn record_of(entity: &InlineEntity, defined_in: &str) -> AffordanceRecord {
    let mut facts: BTreeMap<String, Vec<FactValue>> = BTreeMap::new();
    for (predicate, value) in declared_facts(entity) {
        if predicate == "x0k:title" || predicate == "x0k:description" {
            continue;
        }
        facts
            .entry(predicate)
            .or_default()
            .push(FactValue::from_extracted(&value));
    }
    AffordanceRecord {
        id: entity.uri.to_string(),
        title: entity.title.clone(),
        description: entity.description.clone(),
        defined_in: defined_in.to_string(),
        facts,
        proofs: Vec::new(),
    }
}
```


## The icons

An icon is declared where the thing it depicts is declared — an
`svg x0k:icon` block in the section of an affordance, a class, a status
word — and the [profile](x0k:design/icon-profile) says what may be drawn
there. The `icon` verb asks two things of a set of documents. Does every
declaration keep the profile: each drawing goes through the checker
(`x0k-icon`) and comes back accepted or refused rule by rule, and the
verb never redraws. And, given a palette, what does each look like on a
surface that cannot resolve a variable: the per-scheme files a
repository's pages show through a `<picture>`.

An icon has no id of its own; it is named after what it depicts. The
extractor gives an icon the id of its section, and the verb looks in
the same section for the entity declared beside it — an affordance, a
signifier — and names the outputs after that, as the profile asks, so a
file written here is the file the projector writes. A section that
declares only the icon keeps the section's name.

<a name="chunk-icon-report"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#icon-report`</sub>

```rust {#icon-report}
/// One icon declaration under the paths, accepted: the document and
/// section it is declared in, the label its outputs carry — the stem
/// from the entity declared beside it, or the section's own, and the
/// heading as the title — and the drawing.
#[derive(Debug)]
pub struct IconRecord {
    pub document: String,
    pub section: String,
    pub label: Label,
    pub icon: Accepted,
}

/// What `icon` found under a set of paths.
#[derive(Debug, Default)]
pub struct IconReport {
    /// Every declaration the checker accepted, in the order met.
    pub accepted: Vec<IconRecord>,
    /// Every section whose declaration the checker refused: where
    /// (`<path> § <heading>`) and the refusal, rule by rule.
    pub refused: Vec<(String, String)>,
    /// Documents the parser refused and blocks the extractor refused,
    /// each with its path and the reason. Reported and skipped.
    pub skipped: Vec<(String, String)>,
}
```

One section may declare two icons, on the two grids; the profile refuses
a second on the same grid. The check for a section is therefore over its
drawings together, and where both grids are drawn the 16 — the working
size, the one every page shows — is the one a consumer gets. The
projector checks a section the same way, through this function.

<a name="chunk-check-section"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#check-section`</sub>

```rust {#check-section}
/// A section's icons through the checker: every drawing accepted, one
/// per grid, and the 16 drawing where a section declares both. `Err` is
/// every refusal, rule by rule, as the checker names them.
pub fn check_section(svgs: &[String]) -> Result<Accepted, String> {
    let mut accepted: Vec<Accepted> = Vec::new();
    let mut refusals: Vec<String> = Vec::new();
    for svg in svgs {
        match check(svg) {
            Ok(icon) => accepted.push(icon),
            Err(refusal) => refusals.push(refusal.to_string()),
        }
    }
    for defect in one_per_grid(&accepted.iter().collect::<Vec<_>>()) {
        refusals.push(defect.to_string());
    }
    if !refusals.is_empty() {
        return Err(refusals.join("\n"));
    }
    if accepted.is_empty() {
        return Err("no drawing".to_string());
    }
    let sixteen = accepted.iter().position(|icon| icon.grid() == Grid::Sixteen).unwrap_or(0);
    Ok(accepted.swap_remove(sixteen))
}

/// The drawing an icon record carries: the extractor hands an
/// `svg x0k:icon` block back as written.
pub fn icon_svg(entity: &InlineEntity) -> Option<String> {
    entity.svg.clone()
}
```

<a name="chunk-declared-icons"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#declared-icons`</sub>

```rust {#declared-icons}
/// Read and check every icon declaration under `paths`.
pub fn declared_icons(paths: &[PathBuf]) -> Result<IconReport> {
    let classes: HashSet<String> = ["affordance", "signifier", "interface", ICON_CLASS]
        .iter()
        .map(|c| c.to_string())
        .collect();
    let mut report = IconReport::default();
    for path in discover_folio_documents(paths)? {
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        let name = path.display().to_string();
        let (_, body) = match parse_envelope(&content) {
            Ok(parsed) => parsed,
            Err(e) => {
                report.skipped.push((name, e.to_string()));
                continue;
            }
        };
        // Every declaration of the body, because an icon is named after
        // the entity declared in its section.
        let mut entities: Vec<InlineEntity> = Vec::new();
        for extracted in extract_from_markdown(&body, &classes) {
            match extracted {
                Ok(entity) => entities.push(entity),
                Err(e) => report.skipped.push((name.clone(), e.to_string())),
            }
        }
        let mut sections: Vec<&str> = Vec::new();
        for entity in entities.iter().filter(|e| e.class == ICON_CLASS) {
            if !sections.contains(&entity.title.as_str()) {
                sections.push(&entity.title);
            }
        }
        for section in sections {
            let in_section = |e: &&InlineEntity| e.title == section;
            let icons: Vec<&InlineEntity> =
                entities.iter().filter(in_section).filter(|e| e.class == ICON_CLASS).collect();
            let depicted = entities
                .iter()
                .filter(in_section)
                .find(|e| e.class != ICON_CLASS)
                .unwrap_or(icons[0]);
            let svgs: Vec<String> = icons.iter().filter_map(|e| icon_svg(e)).collect();
            match check_section(&svgs) {
                Ok(icon) => report.accepted.push(IconRecord {
                    document: name.clone(),
                    section: section.to_string(),
                    label: Label::for_entity(&depicted.uri.to_string(), section),
                    icon,
                }),
                Err(refusal) => report.refused.push((format!("{name} § {section}"), refusal)),
            }
        }
    }
    Ok(report)
}

/// Write every accepted icon as its light and dark files under `out`,
/// bound to `palette` — the form a surface that cannot resolve a variable
/// shows. The paths written, in order.
pub fn write_icon_files(report: &IconReport, palette: &Palette, out: &Path) -> Result<Vec<PathBuf>> {
    std::fs::create_dir_all(out).with_context(|| format!("creating {}", out.display()))?;
    let mut written = Vec::new();
    for record in &report.accepted {
        for (file, text) in emit::files(&record.icon, palette, &record.label) {
            let path = out.join(&file);
            std::fs::write(&path, text).with_context(|| format!("writing {}", path.display()))?;
            written.push(path);
        }
    }
    Ok(written)
}
```

The palette is a publication's: the `x0k:palette` statement in its
header binds the profile's four paint roles to colours, once per scheme,
and it is the only palette a projected repository has — there is no
theme document in reach, which is why the profile lets a publication
carry one (`x0k:design/icon-profile` § "The paints"). `icon --palette`
names that document and reads the statement through the binder's own
type, so a statement that is not four roles per scheme refuses, naming
why, rather than binding a mark to nothing.

The statement is one `rdf:JSON` literal whose text is the structure,
and reading one is a function of its own because the palette is not the
only structure a publication header states that way. It refuses a
structure stated twice or stated as anything but JSON, because either
would leave the reader to guess which declaration was meant.

<a name="chunk-header-json"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#header-json`</sub>

```rust {#header-json}
/// The one `rdf:JSON` literal the header states for `predicate`, read as
/// `T` — `None` when the header states none. A second value, a literal of
/// another datatype, or JSON that does not read as `T` refuses, naming why.
pub(crate) fn header_json<T: serde::de::DeserializeOwned>(env: &Colophon, predicate: &str) -> Result<Option<T>> {
    let values = env.properties.get(predicate).map(Vec::as_slice).unwrap_or_default();
    let literal = match values {
        [] => return Ok(None),
        [one] => one,
        many => anyhow::bail!("the header states `{predicate}` {} times; state it once", many.len()),
    };
    if literal.datatype != RDF_JSON {
        anyhow::bail!("the header's `{predicate}` is not an `rdf:JSON` literal (datatype `{}`)", literal.datatype);
    }
    serde_json::from_str(&literal.value)
        .map(Some)
        .map_err(|e| anyhow::anyhow!("the header's `{predicate}` does not read: {e}"))
}
```

<a name="chunk-header-palette"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#header-palette`</sub>

```rust {#header-palette}
/// Read the publication header's `x0k:palette` — the icon profile's four
/// roles bound to colours, per scheme — as the binder's own type. `None`
/// when the header states none; a statement that does not read as one
/// refuses, naming why.
pub fn header_palette(content: &str) -> Result<Option<Palette>> {
    let (env, _) = parse_envelope(content)
        .map_err(|e| anyhow::anyhow!("the publication doc has no readable header: {e}"))?;
    colophon_palette(&env)
}

/// [`header_palette`] for a header already read — by a caller that read it
/// in a vocabulary of its own (the repository projector, under
/// `--vocabulary`).
pub fn colophon_palette(env: &Colophon) -> Result<Option<Palette>> {
    header_json::<Palette>(env, "x0k:palette").map_err(|e| {
        anyhow::anyhow!(
            "the publication's `x0k:palette` does not read as the icon profile's four \
             roles (ink, line, paper, accent) per scheme (light, dark): {e}"
        )
    })
}
```

## Every declaration, as data

The `affordances` verb is one class read with an opinion — its record
carries the parent and the proofs. Tools written in another language
want the plain thing: every instance a `turtle folio:graph` block
declares, of whatever class, with the statements already parsed, so
none of them embeds a Turtle reader. `declarations` is that, and
nothing else: one record per instance block, sorted by document and
then by the block's line, each carrying the block's compact subject, its
class in kebab-case, the section's heading and prose (the extractor's
title and description), the path of the document as the walk reached
it, and every statement grouped by compact predicate.

Values keep their type rather than a tagged string: an IRI is its
compact id, a plain string is a JSON string, an `xsd:boolean`,
`xsd:integer`, `xsd:decimal` or `xsd:double` is a JSON boolean or
number, and an `rdf:JSON` literal is the JSON value it holds. A lexical
form that does not read as its datatype stays a string, because a
record that dropped it would be the verb deciding the author was wrong.

Every class is read, declared or not: the blocks are read with no class
filter against the vocabulary `check` would use, so a class the
vocabulary has not grown yet (`x0k:Interface`, `x0k:Prompt`) is still
exported. `--class` narrows to the classes named. A block the extractor
refuses is reported on stderr with its line and skipped. Every Markdown
file under the paths is read, headed or not — a declaration is a
section's, and nothing about it depends on the header above it.

<a name="chunk-declarations"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#declarations`</sub>

```rust {#declarations}
/// One declared instance, as the `declarations` verb prints it.
#[derive(Debug, Clone, Serialize)]
pub struct DeclarationRecord {
    /// The block's subject, compact (`x0k:interface/srs-cell`).
    pub id: String,
    /// The class the block states, kebab-case (`interface`).
    pub class: String,
    /// The enclosing heading's text.
    pub title: String,
    /// The prose under that heading, blocks excised.
    pub description: String,
    /// The document's path as the walk reached it.
    pub document: String,
    /// Every statement other than the class, grouped by compact
    /// predicate, values in statement order.
    pub statements: BTreeMap<String, Vec<serde_json::Value>>,
    /// The block's opening fence, 1-based: the sort key within a document.
    #[serde(skip)]
    pub line: usize,
}

/// What `declarations` found under a set of paths.
#[derive(Debug, Default)]
pub struct DeclarationsReport {
    pub records: Vec<DeclarationRecord>,
    /// Blocks the extractor refused, as `<path>:<line>` and the reason.
    pub skipped: Vec<(String, String)>,
}

/// Every instance the graph blocks under `paths` declare, read against
/// `model`; only those of `classes` (kebab-case) when it is not empty.
pub fn declared_instances(
    model: &OntologyModel,
    paths: &[PathBuf],
    classes: &[String],
) -> Result<DeclarationsReport> {
    let prefixes = predeclared_prefixes(model);
    let mut report = DeclarationsReport::default();
    for path in markdown_files(paths) {
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        let name = path.display().to_string();
        for located in extract_located(&content, None, Some(model)) {
            match located.result {
                Ok(entity) if classes.is_empty() || classes.contains(&entity.class) => {
                    report.records.push(declaration_record(&entity, &name, &prefixes));
                }
                Ok(_) => {}
                Err(e) => report.skipped.push((format!("{name}:{}", located.line), e.to_string())),
            }
        }
    }
    report
        .records
        .sort_by(|a, b| a.document.cmp(&b.document).then(a.line.cmp(&b.line)));
    Ok(report)
}

fn declaration_record(
    entity: &InlineEntity,
    document: &str,
    prefixes: &[(String, String)],
) -> DeclarationRecord {
    let mut statements: BTreeMap<String, Vec<serde_json::Value>> = BTreeMap::new();
    for (predicate, object) in &entity.statements {
        let value = match object {
            Object::Iri(iri) => serde_json::Value::String(compact_iri(iri, prefixes)),
            Object::Literal(literal) => literal_value(literal),
        };
        statements.entry(compact_iri(predicate, prefixes)).or_default().push(value);
    }
    DeclarationRecord {
        id: entity.uri.to_string(),
        class: entity.class.clone(),
        title: entity.title.clone(),
        description: entity.description.clone(),
        document: document.to_string(),
        statements,
        line: entity.line,
    }
}

/// A literal as the JSON value its datatype names; its lexical form as a
/// string when it does not read as one.
fn literal_value(literal: &Literal) -> serde_json::Value {
    let lexical = literal.value.as_str();
    let typed = match literal.datatype.as_str() {
        RDF_JSON => serde_json::from_str(lexical).ok(),
        XSD_BOOLEAN => lexical.parse::<bool>().ok().map(serde_json::Value::Bool),
        XSD_INTEGER | XSD_DECIMAL | XSD_DOUBLE => {
            serde_json::from_str::<serde_json::Number>(lexical.strip_prefix('+').unwrap_or(lexical))
                .ok()
                .map(serde_json::Value::Number)
        }
        _ => None,
    };
    typed.unwrap_or_else(|| serde_json::Value::String(lexical.to_string()))
}

/// Every `.md` under `paths`, sorted and once each: a file taken as
/// given, a directory walked.
fn markdown_files(paths: &[PathBuf]) -> Vec<PathBuf> {
    let mut files = Vec::new();
    for path in paths {
        if path.is_file() {
            files.push(path.clone());
        } else if path.is_dir() {
            files.extend(
                walkdir::WalkDir::new(path)
                    .into_iter()
                    .filter_map(|e| e.ok())
                    .map(|e| e.into_path())
                    .filter(|p| p.extension().is_some_and(|e| e == "md")),
            );
        }
    }
    files.sort();
    files.dedup();
    files
}
```

## Composing the module

<a name="chunk-root"></a><sub>[`src/faces.rs`](../../crates/x0k-tangle/src/faces.rs) · `#root` · assembles [doc](#chunk-doc) · [imports](#chunk-imports) · [proving-chunks](#chunk-proving-chunks) · [discover](#chunk-discover) · [vocabulary-report](#chunk-vocabulary-report) · [vocabulary](#chunk-vocabulary) · [check-vocabulary](#chunk-check-vocabulary) · [fact-value](#chunk-fact-value) · [affordance-record](#chunk-affordance-record) · [declared-affordances](#chunk-declared-affordances) · [declarations](#chunk-declarations) · [icon-report](#chunk-icon-report) · [check-section](#chunk-check-section) · [declared-icons](#chunk-declared-icons) · [header-json](#chunk-header-json) · [header-palette](#chunk-header-palette)</sub>

```rust {#root}
<<doc>>

<<imports>>

<<proving-chunks>>

<<discover>>

<<vocabulary-report>>

<<vocabulary>>

<<check-vocabulary>>

<<fact-value>>

<<affordance-record>>

<<declared-affordances>>

<<declarations>>

<<icon-report>>

<<check-section>>

<<declared-icons>>

<<header-json>>

<<header-palette>>
```

## Proving the faces

The claim is about the binary — that a person holding the repository
can run `check` and be told, and run `affordances` and read — so the
lowest rung that expresses it runs the built binary
(`CARGO_BIN_EXE_x0k-tangle`) over a fixture in a temp dir. That is
milliseconds, and it is the same binary the repository's CI builds, so
the proof travels with the publication.

The fixtures name no shipped predicate by hand. This crate lives in
two builds that compile different vocabulary slices, and a fixture
that wrote `x0k:implements` would measure the module selection, not the
face — the lesson [`checking.md`](../folio/checking.md) records. The
well-formed fixture takes its edge predicate from the compiled slice at
runtime, spelled as the header's term: the first whose domain admits a
design and whose range is open, as `check` reads them, since a term
with a domain refuses the classes outside it. The defective one uses a
term no module will ever declare.

<a name="chunk-tests-doc"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-doc`</sub>

```rust {#tests-doc file="tests/cli_faces.rs"}
//! Pins for the `check`, `affordances`, `declarations` and `icon` faces of
//! the shipped CLI
//! (`x0k:implementation/tangle/cli-faces`): the built binary is run
//! over a temp fixture, and what it prints and how it exits is the
//! claim.
```

<a name="chunk-tests-uses"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-uses`</sub>

```rust {#tests-uses file="tests/cli_faces.rs"}
use std::fs;
use std::path::Path;
use std::process::{Command, Output};

use tempfile::TempDir;
```

<a name="chunk-tests-fixture"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-fixture`</sub>

```rust {#tests-fixture file="tests/cli_faces.rs"}
/// A predicate this build is certain to accept from a design, as the
/// header writes it: the first document edge whose domain admits a
/// design and whose range is open, so the well-formed fixture measures the
/// face and not the module selection.
fn shipped_predicate() -> String {
    use x0k_ontology::concept_facts::{OntologyModel, RDFS_DOMAIN, RDFS_RANGE};
    let model = OntologyModel::shipped();
    let design = model.expand("x0k:Design");
    let accepts_a_design = |predicate: &str| {
        let iri = model.expand(predicate);
        model.admitted_classes(&iri, RDFS_DOMAIN).is_none_or(|classes| classes.contains(&design))
            && model.admitted_classes(&iri, RDFS_RANGE).is_none()
    };
    x0k_ontology::KNOWN_EDGE_PREDICATES
        .iter()
        .map(|snake| {
            let camel = x0k_ontology::snake_to_camel(snake).expect("every known predicate has a term");
            format!("x0k:{camel}")
        })
        .find(|predicate| accepts_a_design(predicate))
        .expect("a build whose vocabulary declares no document edge a design may state ships no document module")
}

/// A design document with one edge, one affordance and the signifier that
/// presents it.
fn design_doc(predicate: &str) -> String {
    format!(
        "# Fixture\n\n```turtle folio:document\ndesign:fixture a x0k:Design ;\n    \
         x0k:status \"draft\" ;\n    {predicate} design:elsewhere .\n```\n\n\
         ## Affordances\n\n### Frob the widget\n\nI frob a widget from here.\n\n\
         ```turtle folio:graph\naffordance:frob_the_widget a x0k:Affordance ;\n    \
         x0k:status \"wip\" ;\n    x0k:claimedFor x0k:actor\\/human .\n```\n\n\
         ### The frob verb\n\n`frob`, on the command line.\n\n\
         ```turtle folio:graph\nsignifier:frob a x0k:Signifier ;\n    \
         x0k:signifies affordance:frob_the_widget ;\n    x0k:presentedOn surface:cli .\n```\n"
    )
}

fn write(dir: &Path, rel: &str, content: &str) {
    let path = dir.join(rel);
    fs::create_dir_all(path.parent().unwrap()).unwrap();
    fs::write(path, content).unwrap();
}

fn run(args: &[&str], dir: &Path) -> Output {
    Command::new(env!("CARGO_BIN_EXE_x0k-tangle"))
        .args(args)
        .arg(dir)
        .output()
        .expect("the x0k-tangle binary runs")
}
```

The check's two outcomes, each on its own fixture: an edge into the
private corpus is noted and passes; a predicate no module declares is
named and fails.

The last of them is the one `--vocabulary` exists for. A document whose
genus and whose namespace come from a module directory nobody compiled
passes when the verb is pointed at that directory and fails when it is
not — which is the affordance's own promise, said about a vocabulary the
reader chose rather than one the binary was born with.

<a name="chunk-tests-check"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-check` · proves [Check a document against its vocabulary](../../decisions/design/corpus/publish-a-region-as-a-repository/check-a-document-against-its-vocabulary.md)</sub>

```rust {#tests-check file="tests/cli_faces.rs" proves="x0k:affordance/check_a_document_against_shipped_vocabulary"}
#[test]
fn check_notes_an_edge_out_of_the_set_and_passes() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "check failed: {stderr}");
    assert!(
        stderr.contains("x0k:design/elsewhere"),
        "the dangling target is named: {stderr}"
    );
    assert!(
        stderr.contains("note:"),
        "a dangling edge is informational, not a defect: {stderr}"
    );
}

#[test]
fn check_names_an_undeclared_predicate_and_fails() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc("x0k:frobnicates"));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(!out.status.success(), "check passed a defect: {stderr}");
    assert!(
        stderr.contains("frobnicates") && stderr.contains("fixture.md"),
        "the defect names the predicate and the document: {stderr}"
    );
}

/// Found 2026-10-03: a literal statement whose term no module declares
/// passed `check` on a design and on a class a module declares alike. It
/// is refused now, by the term and the line that wrote it, in a file
/// holding a declared literal beside it that is not.
#[test]
fn check_names_an_undeclared_literal_term_and_its_line_and_fails() {
    let tmp = TempDir::new().unwrap();
    let doc = design_doc(&shipped_predicate())
        .replace("x0k:status \"draft\" ;", "x0k:status \"draft\" ;\n    x0k:summary \"s\" ;\n    x0k:fooBar \"x\" ;");
    write(tmp.path(), "docs/fixture.md", &doc);

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(!out.status.success(), "check passed a defect: {stderr}");
    let refusals: Vec<&str> = stderr.lines().filter(|line| line.contains("declared by no ontology module")).collect();
    match refusals.as_slice() {
        [one] => assert!(
            one.contains("fixture.md") && one.contains("`x0k:fooBar` at line 7"),
            "the refusal names the document, the term and its line: {one}"
        ),
        other => panic!("expected one refusal, got {other:?} in {stderr}"),
    }
}

/// A vocabulary a reader could write: `mycorp` in its own namespace,
/// declaring one genus class. The smallest set that closes — `core` has
/// no imports, and `mycorp` imports it.
fn write_scratch_vocabulary(dir: &Path) {
    fs::create_dir_all(dir).unwrap();
    fs::write(
        dir.join("core.ttl"),
        "<https://0k.computer/ontology/core> \
         <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> \
         <http://www.w3.org/2002/07/owl#Ontology> .\n",
    )
    .unwrap();
    fs::write(
        dir.join("mycorp.ttl"),
        concat!(
            "<https://0k.computer/ontology/mycorp> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Ontology> .\n",
            "<https://0k.computer/ontology/mycorp> <http://www.w3.org/2002/07/owl#imports> <https://0k.computer/ontology/core> .\n",
            "<https://0k.computer/ontology/mycorp> <http://purl.org/vocab/vann/preferredNamespaceUri> \"https://mycorp.example/ontology#\" .\n",
            "<https://mycorp.example/ontology#Brief> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Class> .\n",
            "<https://mycorp.example/ontology#Brief> <http://www.w3.org/2000/01/rdf-schema#isDefinedBy> <https://0k.computer/ontology/mycorp> .\n",
            "<https://mycorp.example/ontology#Brief> <http://www.w3.org/2000/01/rdf-schema#label> \"Brief\" .\n",
        ),
    )
    .unwrap();
}

#[test]
fn check_reads_a_document_against_the_vocabulary_it_is_pointed_at() {
    let tmp = TempDir::new().unwrap();
    let modules = tmp.path().join("vocab/modules");
    write_scratch_vocabulary(&modules);
    write(
        tmp.path(),
        "docs/brief.md",
        "# A brief\n\n```turtle folio:document\nmycorp:brief\\/tender-process a mycorp:Brief ;\n    \
         x0k:status \"proposed\" .\n```\n",
    );
    let docs = tmp.path().join("docs");

    let out = run(
        &["check", "--vocabulary", modules.to_str().unwrap()],
        &docs,
    );
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(
        out.status.success(),
        "a genus and a namespace the named vocabulary declares must check clean: {stderr}"
    );

    // The same document against the vocabulary this build compiled: it
    // knows no `mycorp:` prefix, so the header does not parse.
    let out = run(&["check"], &docs);
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(
        !out.status.success(),
        "the shipped vocabulary declares no `brief` genus: {stderr}"
    );
    assert!(stderr.contains("brief.md"), "the document is named: {stderr}");
}

#[test]
fn check_reports_a_header_that_does_not_parse() {
    for header in [
        "design:broken a x0k:Nonsense .",
        "design:broken a x0k:Design ;\n    x0k:status .",
    ] {
        let tmp = TempDir::new().unwrap();
        write(
            tmp.path(),
            "docs/broken.md",
            &format!("# Broken\n\n```turtle folio:document\n{header}\n```\n"),
        );

        let out = run(&["check"], tmp.path());
        let stderr = String::from_utf8_lossy(&out.stderr);
        assert!(!out.status.success(), "check passed a malformed header: {stderr}");
        assert!(
            stderr.contains("broken.md: header does not parse"),
            "the document is named, once as a header: {stderr}"
        );
        assert_eq!(stderr.matches("broken.md").count(), 1, "reported once: {stderr}");
    }
}

/// A design declaring one affordance claimed for the given actor and no
/// signifier.
fn lonely_doc(actor: &str) -> String {
    format!(
        "# Lonely\n\n```turtle folio:document\ndesign:lonely a x0k:Design ;\n    \
         x0k:status \"draft\" .\n```\n\n### Frob alone\n\nI frob, and nothing shows me how.\n\n\
         ```turtle folio:graph\naffordance:frob_alone a x0k:Affordance ;\n    \
         x0k:status \"wip\" ;\n    x0k:claimedFor x0k:actor\\/{actor} .\n```\n"
    )
}

/// A chapter declaring a signifier for some *other* affordance: enough
/// for the set to be one where signification lives, and no answer at all
/// for `frob_alone`.
const SIGNIFYING_CHAPTER: &str = "# Elsewhere\n\n```turtle folio:document\n\
     implementation:elsewhere a x0k:Implementation ;\n    x0k:status \"draft\" .\n```\n\n\
     ### `frob_together`\n\n```turtle folio:graph\nsignifier:frob-together a x0k:Signifier ;\n    \
     x0k:signifies affordance:frob_together ;\n    x0k:presentedOn surface:cli .\n```\n";

#[test]
fn check_names_a_human_claim_no_signifier_signifies_and_fails() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/lonely.md", &lonely_doc("human"));
    write(tmp.path(), "docs/elsewhere.md", SIGNIFYING_CHAPTER);

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(!out.status.success(), "check passed a human claim nothing signifies: {stderr}");
    assert!(
        stderr.contains("x0k:affordance/frob_alone") && stderr.contains("signifier"),
        "the defect names the affordance and what is missing: {stderr}"
    );
}

/// The jj maintainer persona's first command on a pristine clone
/// (2026-09-22): the guide says "check the folder, any folder", the
/// affordances live in `decisions/` and every signifier one directory
/// over, and seven red errors came back. A set with no signifier in it
/// is not answering the question, so it says so and passes.
#[test]
fn check_notes_a_human_claim_when_the_set_declares_no_signifier_at_all() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/lonely.md", &lonely_doc("human"));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(
        out.status.success(),
        "a scan that holds no signifier failed over its own shape: {stderr}"
    );
    assert!(
        stderr.contains("note:") && stderr.contains("declares no signifier at all"),
        "the note says why it could not answer: {stderr}"
    );

    // The reader who knows the set is the whole collection says so, and
    // the same finding becomes a defect.
    let out = run(&["check", "--closed"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(
        !out.status.success(),
        "--closed says there is nowhere else to look, and check passed: {stderr}"
    );
}

#[test]
fn check_passes_an_agent_only_claim_with_no_signifier() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/lonely.md", &lonely_doc("ai_agent"));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "an agent reads the descriptor; no cue is owed: {stderr}");
}
```

The declaration read back as data. The assertion is on identity,
title, parent, and the human claim as the extractor emits it: an
`x0k:claimedFor` fact whose value is the actor's id.

<a name="chunk-tests-affordances"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-affordances` · proves [Declare concepts and instances](../../decisions/design/corpus/publish-a-region-as-a-repository/declare-concepts-and-instances.md)</sub>

```rust {#tests-affordances file="tests/cli_faces.rs" proves="x0k:affordance/read_declared_affordances"}
#[test]
fn affordances_prints_each_declaration_as_a_record() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));

    let out = run(&["affordances"], tmp.path());
    assert!(
        out.status.success(),
        "affordances failed: {}",
        String::from_utf8_lossy(&out.stderr)
    );
    let records: serde_json::Value =
        serde_json::from_slice(&out.stdout).expect("stdout is a JSON array");
    let records = records.as_array().expect("an array of records");
    assert_eq!(records.len(), 1, "one declaration: {records:?}");

    let record = &records[0];
    assert_eq!(record["id"], "x0k:affordance/frob_the_widget");
    assert_eq!(record["title"], "Frob the widget");
    assert_eq!(record["defined_in"], "x0k:design/fixture");
    assert!(
        record["description"]
            .as_str()
            .unwrap()
            .contains("I frob a widget"),
        "the prose under the heading is the description: {record}"
    );
    assert_eq!(
        record["facts"]["x0k:claimedFor"],
        serde_json::json!([{"entity": "x0k:actor/human"}]),
        "the human claim reaches the record: {record}"
    );
}

#[test]
fn affordances_reports_a_malformed_block_and_keeps_going() {
    let tmp = TempDir::new().unwrap();
    write(
        tmp.path(),
        "docs/bad.md",
        "# Bad\n\n```turtle folio:document\ndesign:bad a x0k:Design .\n```\n\n\
         ## Affordances\n\n### No class here\n\n```turtle folio:graph\n\
         affordance:no_class x0k:status \"wip\" .\n```\n",
    );
    write(tmp.path(), "docs/good.md", &design_doc(&shipped_predicate()));

    let out = run(&["affordances"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "a malformed block is not fatal: {stderr}");
    assert!(
        stderr.contains("bad.md") && stderr.contains("skipped"),
        "the malformed block is reported on stderr: {stderr}"
    );
    let records: serde_json::Value = serde_json::from_slice(&out.stdout).unwrap();
    assert_eq!(records.as_array().unwrap().len(), 1, "the good record survives");
}
```

Every declaration, as data: an undeclared class travels as readily as
a declared one, and each literal arrives as the JSON its datatype
names.

<a name="chunk-tests-declarations"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-declarations`</sub>

```rust {#tests-declarations file="tests/cli_faces.rs"}
/// A section declaring one instance of a class the vocabulary need not
/// know, with a statement of every kind a value can be.
const INTERFACE_DOC: &str = "# Cells\n\n### The SRS cell\n\nWhat the cell answers.\n\n\
    ```turtle folio:graph\nx0k:interface\\/srs-cell a x0k:Interface ;\n    \
    x0k:status \"wip\" ;\n    x0k:weight 3 ;\n    x0k:stable true ;\n    \
    x0k:dependsOn affordance:frob_the_widget ;\n    \
    x0k:config '{\"retries\":2,\"modes\":[\"a\",\"b\"]}'^^rdf:JSON .\n```\n";

#[test]
fn declarations_prints_every_instance_with_typed_values() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));
    write(tmp.path(), "docs/cells.md", INTERFACE_DOC);

    let out = run(&["declarations"], tmp.path());
    assert!(out.status.success(), "{}", String::from_utf8_lossy(&out.stderr));
    let records: serde_json::Value = serde_json::from_slice(&out.stdout).expect("a JSON array");
    let records = records.as_array().unwrap();
    // Sorted by document: cells.md before fixture.md, and within
    // fixture.md the affordance before the signifier.
    let ids: Vec<&str> = records.iter().map(|r| r["id"].as_str().unwrap()).collect();
    assert_eq!(
        ids,
        ["x0k:interface/srs-cell", "x0k:affordance/frob_the_widget", "x0k:signifier/frob"]
    );
    let cell = &records[0];
    assert_eq!(cell["class"], "interface");
    assert_eq!(cell["title"], "The SRS cell");
    assert_eq!(cell["description"], "What the cell answers.");
    assert!(cell["document"].as_str().unwrap().ends_with("cells.md"), "{cell}");
    assert_eq!(cell["statements"]["x0k:status"], serde_json::json!(["wip"]));
    assert_eq!(cell["statements"]["x0k:weight"], serde_json::json!([3]));
    assert_eq!(cell["statements"]["x0k:stable"], serde_json::json!([true]));
    assert_eq!(
        cell["statements"]["x0k:dependsOn"],
        serde_json::json!(["x0k:affordance/frob_the_widget"])
    );
    assert_eq!(
        cell["statements"]["x0k:config"],
        serde_json::json!([{"retries": 2, "modes": ["a", "b"]}])
    );
}

#[test]
fn declarations_narrows_to_the_classes_named() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));
    write(tmp.path(), "docs/cells.md", INTERFACE_DOC);

    let out = run(&["declarations", "--class", "signifier", "--class", "interface"], tmp.path());
    assert!(out.status.success(), "{}", String::from_utf8_lossy(&out.stderr));
    let records: serde_json::Value = serde_json::from_slice(&out.stdout).unwrap();
    let classes: Vec<&str> =
        records.as_array().unwrap().iter().map(|r| r["class"].as_str().unwrap()).collect();
    assert_eq!(classes, ["interface", "signifier"]);
}
```

The proofs, from both faces. A chapter whose one chunk tangles a test and
says what it proves is relayed by `affordances` as the record's `proofs`
— chapter, chunk, test names — and, when the id it names is declared by
no document under the paths, noted by `check` as a dangling `proves` edge
that fails nothing.

<a name="chunk-tests-proofs"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-proofs`</sub>

```rust {#tests-proofs file="tests/cli_faces.rs"}
/// A tangled chapter whose one chunk tangles a test and says it proves
/// `proves`. Nothing here tangles it: both faces read the document.
fn proof_doc(proves: &str) -> String {
    format!(
        "# Proof\n\n```turtle folio:document\nimplementation:fixture\\/proof a x0k:Implementation ;\n    \
         x0k:status \"draft\" ;\n    folio:tangleCrate \"fixture\" ;\n    \
         folio:tangleRoot \"tests/proof.rs\" .\n```\n\n```rust {{#root proves=\"{proves}\"}}\n\
         #[test]\nfn the_widget_frobs() {{}}\n```\n"
    )
}

#[test]
fn affordances_relays_the_proofs_a_chunk_declares() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));
    write(tmp.path(), "docs/proof.md", &proof_doc("x0k:affordance/frob_the_widget"));

    let out = run(&["affordances"], tmp.path());
    assert!(out.status.success(), "{}", String::from_utf8_lossy(&out.stderr));
    let records: serde_json::Value = serde_json::from_slice(&out.stdout).unwrap();
    assert_eq!(
        records[0]["proofs"],
        serde_json::json!([{
            "chapter": "x0k:implementation/fixture/proof",
            "chunk": "root",
            "tests": ["the_widget_frobs"],
        }]),
        "the relation, relayed: {records}"
    );
}

#[test]
fn check_notes_a_proof_naming_no_affordance_here_and_passes() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));
    write(tmp.path(), "docs/proof.md", &proof_doc("x0k:affordance/absent"));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "a dangling proof is a note: {stderr}");
    assert!(
        stderr.contains("note:") && stderr.contains("`proves`") && stderr.contains("x0k:affordance/absent"),
        "the edge is named as such: {stderr}"
    );
}

/// A proof resolves as every edge does: a finding that says it names no
/// document or declaration is true of it too.
#[test]
fn check_resolves_a_proof_naming_a_document_in_the_set() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc(&shipped_predicate()));
    write(tmp.path(), "docs/proof.md", &proof_doc("x0k:design/fixture"));

    let out = run(&["check"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "{stderr}");
    assert!(!stderr.contains("`proves`"), "the target is in the set: {stderr}");
}
```


The icon verb, on the same fixture with a mark declared beside the
affordance — the design's own person, so the verb is measured against a
drawing the profile accepts. Accepted, it says so and exits clean; with
one stroke painted as a colour instead of a role, it names the rule and
the element and where, and fails.

<a name="chunk-tests-icon"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-icon` · proves [Check an icon against the profile](../../decisions/design/presentation/icon-profile/check-an-icon-against-the-profile.md)</sub>

```rust {#tests-icon file="tests/cli_faces.rs" proves="x0k:affordance/check_an_icon_against_the_profile"}
/// The design's mark for a person (`x0k:design/icon-profile` § "The
/// first inhabitants"), verbatim.
const PERSON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"4.5\" r=\"2.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M2.5 14.5 V13 Q2.5 9 8 9 Q13.5 9 13.5 13 V14.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n</svg>\n";

/// The fixture design with `svg` declared as the affordance's mark,
/// beside its block.
fn design_doc_with_icon(svg: &str) -> String {
    design_doc(&shipped_predicate()).replace(
        "x0k:claimedFor x0k:actor\\/human .\n```\n",
        &format!("x0k:claimedFor x0k:actor\\/human .\n```\n\nIts mark.\n\n```svg x0k:icon\n{svg}```\n"),
    )
}

#[test]
fn icon_accepts_a_declaration_in_the_profile() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc_with_icon(PERSON));

    let out = run(&["icon"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "the design's own mark was refused: {stderr}");
    assert!(stderr.contains("1 icon(s) checked, 0 refused"), "{stderr}");
}

#[test]
fn icon_refuses_a_drawing_by_rule_naming_the_element_and_fails() {
    let tmp = TempDir::new().unwrap();
    let literal = PERSON.replacen("stroke=\"ink\"", "stroke=\"#111111\"", 1);
    write(tmp.path(), "docs/fixture.md", &design_doc_with_icon(&literal));

    let out = run(&["icon"], tmp.path());
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(!out.status.success(), "a literal paint passed: {stderr}");
    assert!(stderr.contains("rule 5 (a literal paint): circle #1"), "the rule and the element: {stderr}");
    assert!(stderr.contains("fixture.md § Frob the widget"), "and where: {stderr}");
    assert!(stderr.contains("1 icon(s) checked, 1 refused"), "{stderr}");
}
```

Shown on a surface: with `--out` and a publication's `--palette`, each
accepted declaration becomes its light and dark files, named after the
affordance declared in its section and bound to the publication's
colours — the same pair the repository projector writes.

<a name="chunk-tests-icon-files"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-icon-files` · proves [Show an icon on any surface](../../decisions/design/presentation/icon-profile/show-an-icon-on-any-surface.md)</sub>

```rust {#tests-icon-files file="tests/cli_faces.rs" proves="x0k:affordance/show_an_icon_on_a_surface"}
/// A publication document carrying the palette in the profile's shape, as
/// the header's one `rdf:JSON` literal.
const PUBLICATION: &str = "# Fixture\n\n```turtle folio:document\npublication:fixture a x0k:Publication ;\n    \
    x0k:status \"proposed\" ;\n    \
    x0k:palette '{\"light\":{\"ink\":\"#111111\",\"line\":\"#b88e44\",\"paper\":\"#fffff8\",\"accent\":\"#b88e44\"},\
    \"dark\":{\"ink\":\"#e2e8f0\",\"line\":\"#96b4dc\",\"paper\":\"#1e293b\",\"accent\":\"#96b4dc\"}}'^^rdf:JSON .\n```\n";

#[test]
fn icon_writes_each_declaration_as_its_light_and_dark_files() {
    let tmp = TempDir::new().unwrap();
    write(tmp.path(), "docs/fixture.md", &design_doc_with_icon(PERSON));
    write(tmp.path(), "publication.md", PUBLICATION);
    let out_dir = tmp.path().join("icons");

    let out = Command::new(env!("CARGO_BIN_EXE_x0k-tangle"))
        .args(["icon", "--out"])
        .arg(&out_dir)
        .arg("--palette")
        .arg(tmp.path().join("publication.md"))
        .arg(tmp.path().join("docs"))
        .output()
        .expect("the x0k-tangle binary runs");
    let stderr = String::from_utf8_lossy(&out.stderr);
    assert!(out.status.success(), "{stderr}");
    assert!(stderr.contains("2 file(s) written"), "{stderr}");

    let light = fs::read_to_string(out_dir.join("frob-the-widget-light.svg"))
        .expect("named after the affordance declared in the section");
    let dark = fs::read_to_string(out_dir.join("frob-the-widget-dark.svg")).unwrap();
    assert!(light.contains("aria-label=\"Frob the widget\""), "{light}");
    assert!(light.contains("stroke=\"#111111\""), "bound to the light scheme: {light}");
    assert!(dark.contains("stroke=\"#e2e8f0\""), "bound to the dark scheme: {dark}");
    assert!(!light.contains("\"ink\""), "roles are bound, never written: {light}");
}
```

<a name="chunk-tests-root"></a><sub>[`tests/cli_faces.rs`](../../crates/x0k-tangle/tests/cli_faces.rs) · `#tests-root` · assembles [tests-doc](#chunk-tests-doc) · [tests-uses](#chunk-tests-uses) · [tests-fixture](#chunk-tests-fixture) · [tests-check](#chunk-tests-check) · [tests-affordances](#chunk-tests-affordances) · [tests-declarations](#chunk-tests-declarations) · [tests-proofs](#chunk-tests-proofs) · [tests-icon](#chunk-tests-icon) · [tests-icon-files](#chunk-tests-icon-files)</sub>

```rust {#tests-root file="tests/cli_faces.rs"}
<<tests-doc>>

<<tests-uses>>

<<tests-fixture>>

<<tests-check>>

<<tests-affordances>>

<<tests-declarations>>

<<tests-proofs>>

<<tests-icon>>

<<tests-icon-files>>
```

What this chapter deliberately leaves to the binaries is the wording.
A report is data; how a defect reads on a terminal is the face's
decision, and the two binaries make it identically because they share
the sentence, not because the library imposes it.
