# A vocabulary beside its examples

```turtle folio:document
implementation:folio\/document-vocabulary a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "Assemble document-carried vocabulary and instances — one Turtle carrier, `turtle folio:graph` — without a host registry." ;
    x0k:concerns "folio", "ontology", "declarations" ;
    x0k:cites architecture:ontology-modules,
        implementation:ontology\/load,
        implementation:folio\/inline-entities ;
    x0k:implements design:domains-of-your-own ;
    x0k:motivatedBy intent:c5ccd003-77d6-4b0d-8824-649f6221c259 ;
    folio:tangleCrate "crates/x0k-folio" ;
    folio:tangleRoot "src/document_vocabulary.rs" .
```

A paper collection can explain what a Paper means, define it in Turtle,
and declare particular papers in the same document. The collector reads
all definitions before checking any instance. File order is irrelevant;
the caller supplies the input set and every result retains its source
document and byte span.

The explicit carrier is `turtle folio:graph`, for vocabulary and instances
alike; ordinary Turtle examples are prose. A graph block that types a subject
as an OWL term or module declares vocabulary; every other graph block declares
one instance ([`inline-entities.md`](inline-entities.md)), by stating its
class with `a`. Classes compare by full IRI, so paper:Paper and archive:Paper
stay distinct.

This collector validates the named-node class/object-property/datatype-property
subset: one owning module per term, at most one domain and range per property, and
class membership by stated axioms. A class satisfies a domain or range when it
is a class the constraint names, or reaches one by `rdfs:subClassOf`. It refuses
blank-node shapes, non-string Turtle literals in definitions, and colliding class
names. It does not perform general OWL entailment: `rdfs:subClassOf` is the one
axiom it follows. It does not choose a rendered appearance. A block's scalar fields are read against the
datatype properties it loads by `check`
([`checking.md`](checking.md), *Literal fields*), not here.
A reference is whatever IRI the block states; an unknown prefix or a relative
IRI is a syntax error. Unresolved relationship targets remain explicit
relationships; a target this collector declares must match the declared range.
A target it does not declare gets no range check, even when `check` finds a
document of that id ([`checking.md`](checking.md), *One set, one space of
ids*): this collector reads instances, and a document's class is the header
parser's to know.

## The collection and its source locations

A module IRI names vocabulary. A document identity names the source;
neither replaces the other's identity. Namespace aliases normalize to
full IRIs for classes, instances and relationships. The format records
locations as offsets in the Markdown body passed by the caller, and
beside them the line the fence opens on, counted in that same text. Each explicit
block also retains its complete normalized facts, including ontology-module
and namespace declarations, so a database projection does not discard them.

A byte range is what a projection wants and a line is what a person
wants, so both are recorded rather than one being derived at the point
of use. The error display prints the line, because the thing a reader
does with a rejected block is open it: `x0k-folio-cli ingest` used to
say `at [BlockSource { document: "alpha.md", bytes: 129..264 }]`, which
is a Rust struct standing where an editor's address belongs, and now
says `at alpha.md:11`.

<a name="chunk-document-vocabulary"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#document-vocabulary`</sub>

```rust {#document-vocabulary}
use std::collections::{BTreeMap, BTreeSet};
use std::fmt;
use std::ops::Range;
use std::path::Path;
use pulldown_cmark::{CodeBlockKind, Event, Parser, Tag, TagEnd};
use x0k_ontology::concept_facts::{
    camel_to_kebab, OntologyFact, OntologyModel, OntologyValue, OWL_CLASS,
    OWL_DATATYPE_PROPERTY, OWL_OBJECT_PROPERTY, OWL_ONTOLOGY, RDF_TYPE, RDFS_DOMAIN, RDFS_RANGE,
    RDFS_IS_DEFINED_BY, RDFS_SUB_PROPERTY_OF, STRUCTURAL_NODE_PREFIX, X0K_NS,
};
use x0k_ontology::load::TurtleSource;
use crate::colophon::{is_marker, predeclared_prefixes, GRAPH_MARKER};
use crate::inline_entity::{extract_located, read_graph_block, GraphContent, InlineEntity, InlineEntityError, Object};

/// The caller's stable document identity and its Markdown body.
pub struct DocumentSource<'a> {
    pub id: &'a str,
    pub body: &'a str,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct BlockSource {
    pub document: String,
    /// 1-based line the block's opening fence sits on, counted in the
    /// text the caller supplied as the body. Zero for a source that is
    /// not a block — the base vocabulary a conflict names.
    pub line: usize,
    pub bytes: Range<usize>,
}

impl fmt::Display for BlockSource {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self.line {
            0 => write!(f, "{}", self.document),
            line => write!(f, "{}:{}", self.document, line),
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum VocabularyErrorKind {
    Parse,
    Conflict,
    UnknownTerm,
    Unsupported,
    Duplicate,
    InvalidDeclaration,
    InvalidImport,
}

#[derive(Debug, Clone)]
pub struct VocabularyError {
    pub kind: VocabularyErrorKind,
    pub message: String,
    pub sources: Vec<BlockSource>,
}
impl fmt::Display for VocabularyError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.message)?;
        for (index, source) in self.sources.iter().enumerate() {
            write!(f, "{}{source}", if index == 0 { " at " } else { ", " })?;
        }
        Ok(())
    }
}
impl std::error::Error for VocabularyError {}

#[derive(Debug, Clone)]
pub struct Definition {
    pub iri: String,
    pub sources: Vec<BlockSource>,
}

/// The normalized facts contributed by one explicit Turtle block.
#[derive(Debug, Clone)]
pub struct DefinitionBlock {
    pub source: BlockSource,
    pub facts: Vec<OntologyFact>,
}

#[derive(Debug, Clone)]
pub struct DeclaredInstance {
    pub iri: String,
    pub concept: String,
    pub source: BlockSource,
    pub entity: InlineEntity,
}

#[derive(Debug, Clone)]
pub struct Relationship {
    pub subject: String,
    pub predicate: String,
    pub object: String,
    pub source: BlockSource,
}

/// One vocabulary and its validated declarations; no storage or global registry.
pub struct DocumentVocabulary {
    pub model: OntologyModel,
    pub definitions: Vec<Definition>,
    pub definition_blocks: Vec<DefinitionBlock>,
    pub instances: Vec<DeclaredInstance>,
    pub relationships: Vec<Relationship>,
}


```

## Explicit blocks

The Markdown parser supplies fence ranges. Only a graph block that declares
vocabulary contributes definitions; a plain Turtle example remains prose, and a
graph block describing an instance is the instance collector's. The predeclared
prefixes of the base vocabulary are in scope in a definition block, as in every
graph block, and a block's own `@prefix` line shadows one of the same name.

<a name="chunk-collect-blocks"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#collect-blocks`</sub>

```rust {#collect-blocks}
struct Block {
    info: String,
    text: String,
    source: BlockSource,
}

fn blocks(document: &DocumentSource<'_>) -> Vec<Block> {
    let mut out = Vec::new();
    let mut active: Option<Block> = None;
    for (event, span) in Parser::new(document.body).into_offset_iter() {
        match event {
            Event::Start(Tag::CodeBlock(CodeBlockKind::Fenced(info))) => {
                active = Some(Block { info: info.to_string(), text: String::new(),
                    source: BlockSource { document: document.id.to_string(),
                        line: 1 + document.body[..span.start].matches('\n').count(), bytes: span } });
            }
            Event::Text(text) if active.is_some() => active.as_mut().unwrap().text.push_str(&text),
            Event::End(TagEnd::CodeBlock) => {
                if let Some(mut block) = active.take() {
                    block.source.bytes.end = span.end;
                    out.push(block);
                }
            }
            _ => {}
        }
    }
    out
}

/// A graph block that declares vocabulary, read with `prefixes` in scope.
/// A block that does not parse here is left to the instance collector, which
/// reads it against the assembled vocabulary and reports it against its own
/// document.
fn declares_vocabulary(block: &Block, prefixes: &[(String, String)]) -> bool {
    is_marker(&block.info, GRAPH_MARKER)
        && matches!(read_graph_block(&block.text, prefixes, block.source.line + 1), Ok(GraphContent::Definitions))
}

/// `@prefix` lines for `prefixes`, set before a definition block's own text
/// so its declarations shadow them.
fn prefix_lines(prefixes: &[(String, String)]) -> String {
    prefixes.iter().map(|(prefix, namespace)| format!("@prefix {prefix}: <{namespace}> .\n")).collect()
}

fn error(kind: VocabularyErrorKind, message: impl Into<String>, sources: &[BlockSource]) -> VocabularyError {
    VocabularyError { kind, message: message.into(), sources: sources.to_vec() }
}


```

## Which vocabulary the base is

Every caller of `load_definitions` has to decide what `base` is, and for a
year each decided separately: `check` replaced the shipped set with
`--vocabulary <dir>`, `ingest` made `--vocabulary` and `--shipped` refuse
each other, and neither could read both at once. A reader following the
guide's invitation to write a module of their own got one verb accepting
their document and the other rejecting it whole, and the repair was to copy
`core.ttl` and `document.ttl` next to their own file — which fixed `check`
and still not `ingest` (the jj re-evaluation, 2026-09-23).

The mistake was treating a module directory as a *replacement*. It is an
extension. A reader adding `jj` subjects still writes `a x0k:Design`,
`x0k:status` and `x0k:refinedBy`, and a vocabulary without the terms a folio
header is made of cannot read a folio document at all. So a named directory is read on top
of the shipped set, and replacing it is a thing you say out loud.

Each side is valid on its own — the shipped set by construction, the
directory by `OntologyModel::load` — and the union is their facts, which is
what every consumer reads. Conflicting definitions are not lost in the
merge: `load_definitions` compares each document declaration against this
base and names both sources, and that check is now reached rather than
sidestepped by a base that did not contain the term.

<a name="chunk-select-vocabulary"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#select-vocabulary`</sub>

```rust {#select-vocabulary}
/// The base vocabulary a verb reads documents against.
///
/// `explicit` is a directory of `*.ttl` module files, read *in addition to*
/// the set this build compiled; `without_shipped` reads that directory
/// alone, for a caller whose set is genuinely complete. With no directory,
/// the shipped set — a folio document is written in terms the shipped
/// modules declare, so no vocabulary at all is not a useful answer.
///
/// One function because two verbs that load differently disagree about one
/// document, which is the defect this replaced.
pub fn select_vocabulary(explicit: Option<&Path>, without_shipped: bool) -> Result<OntologyModel, String> {
    let Some(dir) = explicit else {
        return Ok(OntologyModel::shipped());
    };
    let mine = OntologyModel::load(dir)
        .map_err(|error| format!("loading a vocabulary from {}: {error}", dir.display()))?;
    if without_shipped {
        return Ok(mine);
    }
    let mut facts = OntologyModel::shipped().facts().to_vec();
    facts.extend_from_slice(mine.facts());
    Ok(OntologyModel::new(facts))
}
```

## Definitions before instances

The definitions-only entry point lets readers assemble a vocabulary before
parsing headers and isolate malformed instances to their source document.
Both entry points share the same parser and validation. Definition triples merge by full IRI. Repeating an identical definition
preserves both sources; a different definition refuses the collection.
Namespace aliases share meaning, while conflicting bindings name both
source blocks in the diagnostic.

<a name="chunk-assemble-collection"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#assemble-collection`</sub>

```rust {#assemble-collection}
/// Collect and validate definitions without interpreting instance declarations.
/// Imports refer only to the supplied base and document collection.
pub fn load_definitions(
    documents: &[DocumentSource<'_>],
    base: &OntologyModel,
) -> Result<DocumentVocabulary, VocabularyError> {
    let mut ids = BTreeSet::new();
    for document in documents {
        if !ids.insert(document.id) {
            return Err(error(VocabularyErrorKind::Duplicate, format!("duplicate source document {}", document.id), &[]));
        }
    }
    let base_prefixes = predeclared_prefixes(base);
    let preamble = prefix_lines(&base_prefixes);
    let mut declarations: Vec<Block> = documents.iter().flat_map(blocks)
        .filter(|block| declares_vocabulary(block, &base_prefixes)).collect();
    declarations.sort_by(|a, b| (&a.source.document, a.source.bytes.start)
        .cmp(&(&b.source.document, b.source.bytes.start)));
    let mut facts = base.facts().to_vec();
    let mut definition_blocks = Vec::new();
    let mut definitions: BTreeMap<String, (BTreeSet<OntologyFact>, Vec<BlockSource>)> = BTreeMap::new();
    let base_definitions: BTreeMap<_, BTreeSet<_>> = declared_terms(base).into_iter().map(|iri| {
        let signature = base.facts().iter().filter(|fact| fact.entity == iri).cloned().collect();
        (iri, signature)
    }).collect();
    let mut prefix_sources = BTreeMap::new();
    for (prefix, namespace) in base.extension_namespaces() {
        prefix_sources.insert(prefix, (namespace, Vec::new()));
    }
    prefix_sources.insert("x0k".into(), (X0K_NS.into(), Vec::new()));
    for block in &declarations {
        let source_name = format!("{}#bytes={}", block.source.document, block.source.bytes.start);
        let text = format!("{preamble}{}", block.text);
        let parsed = OntologyModel::parse_turtle_sources(&[TurtleSource {
            name: Path::new(&source_name), text: &text,
        }]).map_err(|e| {
            let kind = match &e {
                x0k_ontology::load::LoadError::TypedLiteral { .. } => VocabularyErrorKind::Unsupported,
                _ => VocabularyErrorKind::Parse,
            };
            error(kind, e.to_string(), std::slice::from_ref(&block.source))
        })?;
        validate_definition_block(&parsed, &block.source)?;
        for (prefix, namespace) in parsed.extension_namespaces() {
            if !x0k_ontology::load::is_absolute_iri(&namespace) {
                return Err(error(VocabularyErrorKind::InvalidDeclaration,
                    format!("namespace {namespace:?} is not an absolute IRI"), std::slice::from_ref(&block.source)));
            }
            let valid = prefix.chars().next().is_some_and(|c| c.is_ascii_lowercase())
                && prefix.chars().all(|c| c.is_ascii_lowercase() || c.is_ascii_digit() || "+.-".contains(c));
            if !valid {
                return Err(error(VocabularyErrorKind::InvalidDeclaration, format!("invalid namespace prefix {prefix}"), std::slice::from_ref(&block.source)));
            }
            if let Some((prior_namespace, prior_sources)) = prefix_sources.get(&prefix) {
                if prior_namespace != &namespace {
                    let mut sources = prior_sources.clone();
                    sources.push(block.source.clone());
                    return Err(error(VocabularyErrorKind::Conflict, format!("namespace prefix {prefix} names both {prior_namespace} and {namespace}"), &sources));
                }
            }
            prefix_sources.entry(prefix).or_insert_with(|| (namespace, Vec::new())).1.push(block.source.clone());
        }
        for iri in declared_terms(&parsed) {
            let signature: BTreeSet<_> = parsed.facts().iter()
                .filter(|fact| fact.entity == iri).cloned().collect();
            if base_definitions.get(&iri).is_some_and(|prior| prior != &signature) {
                return Err(error(VocabularyErrorKind::Conflict, format!("definition of {iri} conflicts with the selected base vocabulary"),
                    &[BlockSource { document: "<base vocabulary>".into(), line: 0, bytes: 0..0 }, block.source.clone()]));
            }
            match definitions.get_mut(&iri) {
                Some((prior, sources)) if prior == &signature => sources.push(block.source.clone()),
                Some((_, sources)) => {
                    let mut both = sources.clone();
                    both.push(block.source.clone());
                    return Err(error(VocabularyErrorKind::Conflict, format!("conflicting definition of {iri}"), &both));
                }
                None => { definitions.insert(iri, (signature, vec![block.source.clone()])); }
            }
        }
        definition_blocks.push(DefinitionBlock { source: block.source.clone(), facts: parsed.facts().to_vec() });
        facts.extend_from_slice(parsed.facts());
    }
    let model = OntologyModel::new(facts);
    let sources: Vec<_> = declarations.iter().map(|b| b.source.clone()).collect();
    model.import_order().map_err(|e| error(VocabularyErrorKind::InvalidImport, e, &sources))?;
    validate_term_modules(&model, &definitions)?;
    class_index(&model).map_err(|e| error(VocabularyErrorKind::Conflict, e, &sources))?;
    Ok(DocumentVocabulary {
        model, definitions: definitions.into_iter().map(|(iri, (_, sources))| Definition { iri, sources }).collect(),
        definition_blocks, instances: Vec::new(), relationships: Vec::new(),
    })
}

/// Parse instances against an already assembled vocabulary.
pub fn collect_instances(
    documents: &[DocumentSource<'_>],
    model: &OntologyModel,
) -> Result<Vec<DeclaredInstance>, VocabularyError> {
    let classes: BTreeSet<String> = class_index(model).map_err(|e| error(VocabularyErrorKind::Conflict, e, &[]))?
        .into_values().collect();
    let mut instances = Vec::new();
    let mut instance_sources = BTreeMap::new();
    for document in documents {
        for located in extract_located(document.body, None, Some(model)) {
            let source = BlockSource { document: document.id.to_string(), line: located.line, bytes: located.span };
            let entity = located.result.map_err(|e| {
                let kind = if matches!(e, InlineEntityError::InvalidTurtle { .. }) {
                    VocabularyErrorKind::Parse
                } else {
                    VocabularyErrorKind::InvalidDeclaration
                };
                error(kind, e.to_string(), std::slice::from_ref(&source))
            })?;
            if !classes.contains(&entity.class_iri) {
                let name = model.compact(&entity.class_iri).unwrap_or_else(|| entity.class_iri.clone());
                return Err(error(VocabularyErrorKind::UnknownTerm, format!("unknown concept {name}"), std::slice::from_ref(&source)));
            }
            let concept = entity.class_iri.clone();
            let iri = model.expand(&entity.uri.to_string());
            if let Some(prior) = instance_sources.insert(iri.clone(), source.clone()) {
                return Err(error(VocabularyErrorKind::Duplicate, format!("duplicate instance {iri}"), &[prior, source]));
            }
            instances.push(DeclaredInstance { iri, concept, source, entity });
        }
    }
    validate_relationships(model, &instances)?;
    Ok(instances)
}

/// Collect definitions first, then validate the complete instance collection.
pub fn load_documents(
    documents: &[DocumentSource<'_>],
    base: &OntologyModel,
) -> Result<DocumentVocabulary, VocabularyError> {
    let mut vocabulary = load_definitions(documents, base)?;
    vocabulary.instances = collect_instances(documents, &vocabulary.model)?;
    vocabulary.relationships = validate_relationships(&vocabulary.model, &vocabulary.instances)?;
    Ok(vocabulary)
}


```

## Definition ownership and imports

Every term names its owning module. Cross-module domain and range
references require an explicit import path through the selected modules.
The collector never downloads an import.

A block may declare an `owl:DatatypeProperty` as well as a class or an
object property, and until 2026-09-25 it could not: the type was refused
as unsupported, so a collection had no way to say that `reviewed` is a
boolean, and `check` had nothing to read a field against (the Backstage
maintainer's `reviewed: "not-a-boolean"`, which passed). A datatype
property is a term like any other here — one owning module, at most one
domain and one range, a domain naming a declared class in the import
closure — with one difference, in its range. The range of a datatype
property is a datatype, not a class, so it is not looked up among the
classes: it must be an XSD datatype, an IRI in
`http://www.w3.org/2001/XMLSchema#`, or absent. A datatype property whose
range names anything else is refused as unsupported, because a range that
is a class makes the term an object property wearing the wrong type, and
reading it either way would be a guess. Which XSD datatypes the checker
actually interprets, and what contradicts each, is `checking.md`'s to say;
a block may name any of them, and one the checker does not interpret is
loaded and simply not judged.

<a name="chunk-validate-definitions"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#validate-definitions`</sub>

```rust {#validate-definitions}
fn declared_terms(model: &OntologyModel) -> BTreeSet<String> {
    model.facts().iter().filter(|fact| fact.predicate == RDF_TYPE
        && matches!(&fact.value, OntologyValue::Entity(kind)
            if kind == OWL_CLASS || kind == OWL_OBJECT_PROPERTY || kind == OWL_DATATYPE_PROPERTY))
        .map(|fact| fact.entity.clone()).collect()
}

/// The terms `model` types `owl:DatatypeProperty`: the ones whose range is
/// a datatype rather than a class.
fn datatype_properties(model: &OntologyModel) -> BTreeSet<String> {
    model.facts().iter().filter(|fact| fact.predicate == RDF_TYPE
        && fact.value == OntologyValue::Entity(OWL_DATATYPE_PROPERTY.into()))
        .map(|fact| fact.entity.clone()).collect()
}

/// The namespace every XSD datatype IRI lives in — the only range a
/// document-carried datatype property may name.
const XSD_NS: &str = "http://www.w3.org/2001/XMLSchema#";

fn validate_definition_block(model: &OntologyModel, source: &BlockSource) -> Result<(), VocabularyError> {
    if model.facts().iter().any(|f| f.entity.starts_with(STRUCTURAL_NODE_PREFIX)) {
        return Err(error(VocabularyErrorKind::Unsupported, "document definitions currently require named RDF nodes", std::slice::from_ref(source)));
    }
    for fact in model.facts().iter().filter(|fact| fact.predicate == RDF_TYPE) {
        if !matches!(&fact.value, OntologyValue::Entity(kind)
            if kind == OWL_ONTOLOGY || kind == OWL_CLASS || kind == OWL_OBJECT_PROPERTY
                || kind == OWL_DATATYPE_PROPERTY) {
            return Err(error(VocabularyErrorKind::Unsupported,
                format!("document definition has unsupported RDF type {:?}", fact.value), std::slice::from_ref(source)));
        }
    }
    for iri in declared_terms(model) {
        for predicate in [RDFS_DOMAIN, RDFS_RANGE] {
            let values: BTreeSet<_> = model.facts().iter()
                .filter(|fact| fact.entity == iri && fact.predicate == predicate).map(|fact| &fact.value).collect();
            if values.len() > 1 {
                return Err(error(VocabularyErrorKind::Unsupported,
                    format!("{iri} has multiple {predicate} values"), std::slice::from_ref(source)));
            }
        }
        if datatype_properties(model).contains(&iri) {
            let range = model.facts().iter().find(|fact| fact.entity == iri && fact.predicate == RDFS_RANGE);
            if let Some(fact) = range {
                if !matches!(&fact.value, OntologyValue::Entity(datatype) if datatype.starts_with(XSD_NS)) {
                    return Err(error(VocabularyErrorKind::Unsupported,
                        format!("{iri} is a datatype property whose range {:?} is not an XSD datatype; \
                                 a property whose range is a class is an owl:ObjectProperty", fact.value),
                        std::slice::from_ref(source)));
                }
            }
        }
        let owners: BTreeSet<_> = model.facts().iter().filter(|f| f.entity == iri && f.predicate == RDFS_IS_DEFINED_BY)
            .map(|f| &f.value).collect();
        if owners.len() != 1 {
            return Err(error(VocabularyErrorKind::InvalidDeclaration, format!("{iri} must name one rdfs:isDefinedBy module"), std::slice::from_ref(source)));
        }
    }
    let ontologies: BTreeSet<_> = model.facts().iter().filter(|f| f.predicate == RDF_TYPE
        && f.value == OntologyValue::Entity(OWL_ONTOLOGY.into())).map(|f| f.entity.clone()).collect();
    for iri in ontologies {
        if !model.modules().iter().any(|module| module.iri == iri && module.namespace.is_some()) {
            return Err(error(VocabularyErrorKind::InvalidDeclaration, format!("{iri} needs a namespace URI and prefix"), std::slice::from_ref(source)));
        }
    }
    Ok(())
}

fn validate_term_modules(
    model: &OntologyModel,
    definitions: &BTreeMap<String, (BTreeSet<OntologyFact>, Vec<BlockSource>)>,
) -> Result<(), VocabularyError> {
    let modules: BTreeMap<_, _> = model.modules().into_iter().map(|m| (m.iri.clone(), m)).collect();
    let classes: BTreeSet<_> = model.classes().iter().map(|class| model.expand(&class.uri)).collect();
    let datatype_properties = datatype_properties(model);
    for (iri, (_, sources)) in definitions {
        let owners = model.defining_modules(iri);
        let owner = owners.first().and_then(|owner| modules.get(owner))
            .ok_or_else(|| error(VocabularyErrorKind::UnknownTerm, format!("{iri} names a module outside the selected collection"), sources))?;
        if owners.len() != 1 {
            return Err(error(VocabularyErrorKind::InvalidDeclaration, format!("{iri} must have one defining module"), sources));
        }
        if model.compact(iri).is_none() {
            return Err(error(VocabularyErrorKind::UnknownTerm, format!("{iri} has no declared namespace"), sources));
        }
        let closure = model.import_closure(&owner.iri);
        // A datatype property's range is a datatype, already held to the
        // XSD namespace by `validate_definition_block`; only its domain is a class.
        let class_constraints: &[&str] = if datatype_properties.contains(iri) { &[RDFS_DOMAIN] } else { &[RDFS_DOMAIN, RDFS_RANGE] };
        for &predicate in class_constraints {
            for target in model.class_references(iri, predicate) {
                if !classes.contains(&target) {
                    return Err(error(VocabularyErrorKind::UnknownTerm, format!("{iri} {predicate} names undeclared class {target}"), sources));
                }
                let target_owners = model.defining_modules(&target);
                if !target_owners.iter().any(|owner| closure.contains(owner)) {
                    return Err(error(VocabularyErrorKind::UnknownTerm, format!("{iri} uses {target} without importing its defining module"), sources));
                }
            }
        }
        for refined in model.class_references(iri, RDFS_SUB_PROPERTY_OF) {
            let refined_owners = model.defining_modules(&refined);
            if !refined_owners.iter().any(|owner| closure.contains(owner)) {
                return Err(error(VocabularyErrorKind::UnknownTerm, format!("{iri} refines {refined} without importing its defining module"), sources));
            }
        }
    }
    Ok(())
}

fn class_index(model: &OntologyModel) -> Result<BTreeMap<(String, String), String>, String> {
    let mut out = BTreeMap::new();
    for class in model.classes() {
        let (prefix, local) = class.uri.split_once(':').ok_or("class has no namespace")?;
        let key = (model.expand(&format!("{prefix}:")), camel_to_kebab(local));
        let iri = model.expand(&class.uri);
        if let Some(prior) = out.insert(key, iri.clone()) {
            if prior != iri { return Err(format!("class marker collision between {prior} and {iri}")); }
        }
    }
    Ok(out)
}


```

## Relationships retain their types

An object property connects instance identities. A statement whose object is
an IRI is a relationship; its predicate must be an object property the
vocabulary declares. Its domain constrains the source, and its range
constrains a target when that target is a declared instance. Any other target
remains a relationship whose resolution is unknown here.

A constraint names a class and admits what that class answers for. With
`paper:Preprint rdfs:subClassOf paper:Paper` stated, a preprint satisfies a
domain of `paper:Paper`, and so does a class two axioms below it. The reverse
does not hold: a paper does not satisfy a domain of `paper:Preprint`. The walk
is [`OntologyModel::subclass_closure`](../ontology/concept-facts.md), and a
refusal names the classes the constraint states, not everything they admit.

<a name="chunk-validate-relationships"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#validate-relationships`</sub>

```rust {#validate-relationships}
/// Validate every statement an instance makes whose object is an entity: its
/// predicate must be a declared object property, the instance's class must
/// reach a class its domain names, and a target the collection declares must
/// reach one its range names. Returns one relationship per such statement.
pub fn validate_relationships(model: &OntologyModel, instances: &[DeclaredInstance]) -> Result<Vec<Relationship>, VocabularyError> {
    let mut out = Vec::new();
    let by_id: BTreeMap<_, _> = instances.iter().map(|instance| (&instance.iri, &instance.concept)).collect();
    let properties: BTreeSet<_> = model.object_properties().iter().map(|property| model.expand(&property.uri)).collect();
    for instance in instances {
        for (predicate, object) in &instance.entity.statements {
            let Object::Iri(object) = object else { continue };
            if !properties.contains(predicate) {
                return Err(error(VocabularyErrorKind::UnknownTerm, format!("unknown object property {predicate}"), std::slice::from_ref(&instance.source)));
            }
            let constraints = |kind: &str| -> Vec<String> { model.facts().iter().filter_map(|f| {
                if &f.entity == predicate && f.predicate == kind {
                    if let OntologyValue::Entity(value) = &f.value { return Some(value.clone()); }
                }
                None
            }).collect() };
            let domain = constraints(RDFS_DOMAIN);
            let range = constraints(RDFS_RANGE);
            if domain.len() > 1 || range.len() > 1 {
                return Err(error(VocabularyErrorKind::Unsupported, format!("{predicate}: multiple domains/ranges are not supported by document instance validation"), std::slice::from_ref(&instance.source)));
            }
            // Resolve an existing union through the shared model; its structural
            // RDF node is not itself an allowed class. Regression: supplied_union_domain_and_range_accept_members_and_reject_outsiders.
            let allowed_domain = model.class_references(predicate, RDFS_DOMAIN);
            let allowed_range = model.class_references(predicate, RDFS_RANGE);
            for (declared, allowed) in [(&domain, &allowed_domain), (&range, &allowed_range)] {
                if !declared.is_empty() && (allowed.is_empty() || allowed.iter().any(|class| class.starts_with(STRUCTURAL_NODE_PREFIX))) {
                    return Err(error(VocabularyErrorKind::Unsupported, format!("{predicate}: unsupported class constraint"), std::slice::from_ref(&instance.source)));
                }
            }
            let spell = |iri: &str| model.compact(iri).unwrap_or_else(|| iri.to_string());
            let admits = |side: &str, class: &str| model.admitted_classes(predicate, side).is_none_or(|classes| classes.contains(class));
            if !admits(RDFS_DOMAIN, &instance.concept) {
                return Err(error(
                    VocabularyErrorKind::InvalidDeclaration,
                    format!("`{}`: `{}` does not accept `{}`", spell(&instance.iri), spell(predicate), spell(&instance.concept)),
                    std::slice::from_ref(&instance.source),
                ));
            }
            if let Some(actual) = by_id.get(object) {
                if !admits(RDFS_RANGE, actual) {
                    let required = allowed_range.iter().map(|c| spell(c)).collect::<Vec<_>>().join(", ");
                    return Err(error(
                        VocabularyErrorKind::InvalidDeclaration,
                        format!("`{}`: `{}` target `{}` has type `{}`, expected `{required}`", spell(&instance.iri), spell(predicate), spell(object), spell(actual)),
                        std::slice::from_ref(&instance.source),
                    ));
                }
            }
            out.push(Relationship { subject: instance.iri.clone(), predicate: predicate.clone(), object: object.clone(), source: instance.source.clone() });
        }
    }
    Ok(out)
}
```

Supplied vocabularies may use a union of named classes in one domain or
range. Validation uses the model's existing union resolver and accepts a
member, or a class that reaches a member by `rdfs:subClassOf`. Multiple domain
axioms and nested anonymous constraints remain unsupported. Document-carried
definitions still require named nodes.

The returned model and declarations are values. A database adapter can
project them without owning parsing or inventing a second vocabulary.

## The Paper collection

These tests change definitions, input order and namespace spelling while
checking the normalized identities and source locations.

<a name="chunk-tests"></a><sub>[`src/document_vocabulary.rs`](../../crates/x0k-folio/src/document_vocabulary.rs) · `#tests`</sub>

```rust {#tests}

#[cfg(test)]
mod tests {
    use super::*;

    fn ttl(prefix: &str, namespace: &str) -> String {
        format!(r#"@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix vann: <http://purl.org/vocab/vann/> .
@prefix p: <{namespace}> .
<https://example.test/module/{prefix}> a owl:Ontology ;
    vann:preferredNamespacePrefix "{prefix}" ;
    vann:preferredNamespaceUri "{namespace}" .
p:Paper a owl:Class ; rdfs:isDefinedBy <https://example.test/module/{prefix}> .
p:cites a owl:ObjectProperty ; rdfs:domain p:Paper ; rdfs:range p:Paper ;
    rdfs:isDefinedBy <https://example.test/module/{prefix}> .
"#)
    }

    fn definition(prefix: &str, namespace: &str) -> String {
        format!("# Vocabulary\n\n```turtle folio:graph\n{}\n```\n", ttl(prefix, namespace))
    }

    /// A paper instance in a graph block; `target` is written as Turtle
    /// (`paper:paper\/two`, `<https://…>`).
    fn instance(prefix: &str, name: &str, target: Option<&str>) -> String {
        let edge = target.map(|target| format!(" ;\n    {prefix}:cites {target}")).unwrap_or_default();
        format!("## {name}\nA paper.\n\n```turtle folio:graph\n{prefix}:paper\\/{name} a {prefix}:Paper{edge} .\n```\n")
    }

    fn load<'a>(docs: &'a [(&'a str, &'a str)]) -> Result<DocumentVocabulary, VocabularyError> {
        let docs: Vec<_> = docs.iter().map(|(id, body)| DocumentSource { id, body }).collect();
        load_documents(&docs, &OntologyModel::new([]))
    }


    /// Incident: the maintainer eval of 2026-09-22 found `ingest` saying
    /// `at [BlockSource { document: "alpha.md", bytes: 129..264 }]` — a
    /// Rust struct where an editor's address belongs.
    #[test]
    fn a_rejected_block_names_its_line_and_not_a_rust_struct() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        let body = format!("{vocabulary}{}",
            instance("paper", "one", Some("paper:paper\\/two")).replace("paper:cites", "paper:shreds"));
        let error = load(&[("alpha.md", &body)]).err().unwrap();
        let rendered = error.to_string();
        assert!(!rendered.contains("BlockSource"), "{rendered}");
        let line = error.sources[0].line;
        assert!(rendered.ends_with(&format!(" at alpha.md:{line}")), "{rendered}");
        assert!(body.lines().nth(line - 1).unwrap().starts_with("```turtle folio:graph"), "{body}");
    }

    #[test]
    fn supplied_union_domain_and_range_accept_members_and_reject_outsiders() {
        let text = ttl("paper", "https://example.test/paper#")
            .replace("rdfs:domain p:Paper ; rdfs:range p:Paper",
                "rdfs:domain [ owl:unionOf (p:Paper p:Note) ] ; rdfs:range [ owl:unionOf (p:Paper p:Note) ]")
            + "\np:Note a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .\np:Other a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .\n";
        let base = OntologyModel::parse_turtle_sources(&[TurtleSource { name: Path::new("selected.ttl"), text: &text }]).unwrap();
        let note = instance("paper", "note-one", Some("paper:paper\\/target"))
            .replace("paper:paper\\/note-one a paper:Paper", "paper:note\\/note-one a paper:Note");
        let paper = instance("paper", "target", Some("paper:note\\/note-one"));
        let docs = [DocumentSource { id: "note.md", body: &note }, DocumentSource { id: "paper.md", body: &paper }];
        assert_eq!(load_documents(&docs, &base).unwrap().relationships.len(), 2);
        let other = note.replace("paper:note\\/note-one a paper:Note", "paper:other\\/note-one a paper:Other");
        let error = load_documents(&[DocumentSource { id: "other.md", body: &other }], &base).err().unwrap();
        assert!(error.message.contains("does not accept"));
        let other_target = instance("paper", "target", None)
            .replace("paper:paper\\/target a paper:Paper", "paper:other\\/target a paper:Other");
        let note = note.replace("paper:paper\\/target", "paper:other\\/target");
        let error = load_documents(&[DocumentSource { id: "note.md", body: &note },
            DocumentSource { id: "other.md", body: &other_target }], &base).err().unwrap();
        assert!(error.message.contains("expected"));
    }

    /// The paper vocabulary with `terms` added to its one block.
    fn extended(terms: &str) -> String {
        definition("paper", "https://example.test/paper#")
            .replace("p:cites a owl:ObjectProperty", &format!("{terms}\np:cites a owl:ObjectProperty"))
    }

    /// A class of the paper module, stated a subclass of `parent`.
    fn subclass(class: &str, parent: &str) -> String {
        format!("p:{class} a owl:Class ; rdfs:subClassOf p:{parent} ;\n    rdfs:isDefinedBy <https://example.test/module/paper> .")
    }

    /// An unrelated class of the paper module.
    const OTHER: &str = "p:Other a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .";

    /// An instance of `class` in a graph block of its own.
    fn of_class(class: &str, name: &str, target: Option<&str>) -> String {
        instance("paper", name, target).replace(
            &format!("paper:paper\\/{name} a paper:Paper"),
            &format!("paper:{}\\/{name} a paper:{class}", class.to_lowercase()),
        )
    }

    /// What loading `vocabulary` beside `documents` says: the number of
    /// relationships, or the refusal.
    fn relationships(vocabulary: &str, documents: &[&str]) -> Result<usize, String> {
        let names: Vec<String> = (0..documents.len()).map(|at| format!("{at}.md")).collect();
        let mut sources = vec![("vocabulary.md", vocabulary)];
        sources.extend(names.iter().map(String::as_str).zip(documents.iter().copied()));
        load(&sources).map(|loaded| loaded.relationships.len()).map_err(|refused| refused.message)
    }

    #[test]
    fn a_subclass_satisfies_a_domain() {
        let vocabulary = extended(&subclass("Preprint", "Paper"));
        let citing = of_class("Preprint", "one", Some("<https://example.test/elsewhere>"));
        assert_eq!(relationships(&vocabulary, &[&citing]), Ok(1));
    }

    #[test]
    fn a_subclass_satisfies_a_domain_through_a_two_level_chain() {
        let vocabulary = extended(&format!("{}\n{}", subclass("Preprint", "Paper"), subclass("Draft", "Preprint")));
        let citing = of_class("Draft", "one", Some("<https://example.test/elsewhere>"));
        assert_eq!(relationships(&vocabulary, &[&citing]), Ok(1));
    }

    #[test]
    fn a_subclass_satisfies_a_range() {
        let vocabulary = extended(&format!("{}\n{}", subclass("Preprint", "Paper"), subclass("Draft", "Preprint")));
        let citing = instance("paper", "one", Some("paper:draft\\/two"));
        assert_eq!(relationships(&vocabulary, &[&citing, &of_class("Draft", "two", None)]), Ok(1));
    }

    #[test]
    fn a_subclass_of_a_union_member_satisfies_the_union() {
        let text = ttl("paper", "https://example.test/paper#")
            .replace("rdfs:domain p:Paper ; rdfs:range p:Paper",
                "rdfs:domain [ owl:unionOf (p:Paper p:Note) ] ; rdfs:range [ owl:unionOf (p:Paper p:Note) ]")
            + "\np:Note a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .\n"
            + &subclass("Sketch", "Note") + "\n" + OTHER + "\n";
        let base = OntologyModel::parse_turtle_sources(&[TurtleSource { name: Path::new("selected.ttl"), text: &text }]).unwrap();
        let load_two = |subject: &str, target: &str| {
            let documents = [DocumentSource { id: "subject.md", body: subject }, DocumentSource { id: "target.md", body: target }];
            load_documents(&documents, &base).map(|loaded| loaded.relationships.len()).map_err(|refused| refused.message)
        };
        let sketch = of_class("Sketch", "one", Some("paper:sketch\\/two"));
        assert_eq!(load_two(&sketch, &of_class("Sketch", "two", None)), Ok(1));
        let outsider = of_class("Other", "one", Some("paper:sketch\\/two"));
        assert!(load_two(&outsider, &of_class("Sketch", "two", None)).unwrap_err().contains("does not accept"));
        let aimed_outside = of_class("Sketch", "one", Some("paper:other\\/two"));
        assert!(load_two(&aimed_outside, &of_class("Other", "two", None)).unwrap_err().contains("expected"));
    }

    #[test]
    fn a_class_unrelated_to_the_constraint_is_still_refused() {
        let vocabulary = extended(&format!("{}\n{OTHER}", subclass("Preprint", "Paper")));
        let citing = of_class("Other", "one", Some("<https://example.test/elsewhere>"));
        assert!(relationships(&vocabulary, &[&citing]).unwrap_err().contains("does not accept"), "domain");
        let citing = instance("paper", "one", Some("paper:other\\/two"));
        let refused = relationships(&vocabulary, &[&citing, &of_class("Other", "two", None)]).unwrap_err();
        assert!(refused.contains("`paper:paper/one`: `paper:cites` target `paper:other/two` has type `paper:Other`, expected `paper:Paper`"), "range: {refused}");
    }

    /// The axiom reads one way: a preprint is a paper, and a paper is not
    /// thereby a preprint.
    #[test]
    fn a_superclass_does_not_satisfy_a_constraint_on_its_subclass() {
        let vocabulary = extended(&subclass("Preprint", "Paper"))
            .replace("rdfs:domain p:Paper", "rdfs:domain p:Preprint");
        let citing = instance("paper", "one", Some("<https://example.test/elsewhere>"));
        assert!(relationships(&vocabulary, &[&citing]).unwrap_err().contains("does not accept"));
    }

    #[test]
    fn a_subclass_cycle_terminates_and_accepts_only_its_members() {
        let cycle = format!("{}\np:Paper rdfs:subClassOf p:Draft .\n{OTHER}", subclass("Draft", "Paper"));
        let vocabulary = extended(&cycle);
        let member = of_class("Draft", "one", Some("<https://example.test/elsewhere>"));
        assert_eq!(relationships(&vocabulary, &[&member]), Ok(1));
        let outsider = of_class("Other", "one", Some("<https://example.test/elsewhere>"));
        assert!(relationships(&vocabulary, &[&outsider]).unwrap_err().contains("does not accept"));
    }

    #[test]
    fn svg_icons_do_not_become_generic_ontology_instances() {
        let body=format!("{}{}\n```svg x0k:icon\n<svg viewBox=\"0 0 16 16\"/>\n```\n",
            definition("paper","https://example.test/paper#"),instance("paper","alpha",None));
        let loaded=load(&[("mixed",&body)]).unwrap();
        assert_eq!(loaded.instances.len(),1);
        assert_eq!(loaded.instances[0].concept,"https://example.test/paper#Paper");
        let unknown=format!("{body}\n## Unknown\n\n```turtle folio:graph\npaper:missing\\/bad a paper:Missing .\n```\n");
        let error=load(&[("mixed",&unknown)]).err().unwrap();
        assert_eq!(error.kind,VocabularyErrorKind::UnknownTerm);
        assert!(error.message.contains("paper:Missing"), "{}", error.message);
        assert!(unknown[error.sources[0].bytes.clone()].contains("paper:missing\\/bad"));
    }

    #[test]
    fn public_software_slice_validates_enabled_by_without_importing_product() {
        use x0k_ontology::load::TurtleSource;
        let sources:Vec<_>=["core","document","software"].into_iter().flat_map(|module| {
            let mut sources=vec![TurtleSource {name:std::path::Path::new(module),
                text:x0k_ontology::checked_module_file(module).unwrap()}];
            if let Some(text)=x0k_ontology::checked_shape_file(module) {
                sources.push(TurtleSource {name:std::path::Path::new(module),text});
            }
            sources
        }).collect();
        let base=OntologyModel::parse_turtle_sources(&sources).unwrap();
        assert_eq!(base.modules().len(),3);
        // The slice declares the class its crates are named by (moved into
        // `software` on 2026-10-04, `x0k:architecture/ontology-modules`
        // Notes); it still imports nothing of `product`.
        assert!(base.classes().iter().any(|class|base.expand(&class.uri)=="https://0k.computer/ontology#SoftwareModule"));
        assert!(!base.modules().iter().any(|module|module.name=="product"));
        assert!(base.facts().iter().any(|fact|fact.entity=="https://0k.computer/ontology#enabledBy"
            && fact.predicate=="https://0k.computer/ontology#targetClass"
            && matches!(&fact.value,OntologyValue::Entity(target) if target=="https://0k.computer/ontology#SoftwareModule")));
        let source="# Example\n\n```turtle folio:document\ndesign:example a x0k:Design .\n```\n\n## Read a document\nRead it.\n\n```turtle folio:graph\naffordance:read a x0k:Affordance ;\n    x0k:enabledBy x0k:software-module\\/x0k-folio .\n```\n";
        let declarations=load_documents(
            &[DocumentSource {id:"example.md",body:source}],&base).unwrap();
        assert_eq!(declarations.relationships[0].predicate,"https://0k.computer/ontology#enabledBy");
        assert_eq!(declarations.instances[0].concept,"https://0k.computer/ontology#Affordance");
    }

    #[test]
    fn definitions_and_instances_share_a_document_and_cross_file_order_is_irrelevant() {
        let alpha = instance("paper", "alpha", Some("paper:paper\\/beta"));
        let beta = format!("{}{}", definition("paper", "https://example.test/paper#"),
            instance("paper", "beta", None));
        for docs in [[("alpha.md", alpha.as_str()), ("beta.md", beta.as_str())],
            [("beta.md", beta.as_str()), ("alpha.md", alpha.as_str())]] {
            let collected = load(&docs).unwrap();
            assert_eq!(collected.instances.len(), 2);
            let relation = &collected.relationships[0];
            assert_eq!(relation.predicate, "https://example.test/paper#cites");
            assert_eq!(relation.subject, "https://example.test/paper#paper/alpha");
            assert_eq!(relation.object, "https://example.test/paper#paper/beta");
            let definition = collected.definitions.iter().find(|d| d.iri.ends_with("#Paper")).unwrap();
            assert_eq!(definition.sources[0].document, "beta.md");
            assert!(beta[definition.sources[0].bytes.clone()].contains("turtle folio:graph"));
        }
    }

    #[test]
    fn external_references_keep_their_iris_and_unknown_prefixes_or_relative_iris_refuse() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        for target in ["https://example.org/article/42#abstract", "urn:isbn:9780000000000"] {
            let body = format!("{vocabulary}{}", instance("paper", "one", Some(&format!("<{target}>"))));
            let result = load(&[("article.md", &body)]).unwrap();
            assert_eq!(result.relationships[0].object, target);
        }
        for target in ["pape:paper\\/two", "<https://bad IRI>", "<../article>"] {
            let body = format!("{vocabulary}{}", instance("paper", "one", Some(target)));
            assert!(load(&[("article.md", &body)]).is_err(), "{target}");
        }
    }

    #[test]
    fn aliases_expand_to_one_identity_but_same_local_names_in_other_namespaces_stay_distinct() {
        let mut vocabulary = ttl("paper", "https://example.test/paper#");
        vocabulary.push_str("<https://example.test/module/paper> <http://purl.org/vocab/vann/preferredNamespacePrefix> \"papers\" .");
        let one = format!("```turtle folio:graph\n{vocabulary}\n```\n{}", instance("papers", "one", None));
        let two = format!("{}{}", definition("archive", "https://example.test/archive#"), instance("archive", "two", None));
        let result = load(&[("one.md", &one), ("two.md", &two)]).unwrap();
        assert_eq!(result.instances[0].concept, "https://example.test/paper#Paper");
        assert_eq!(result.instances[1].concept, "https://example.test/archive#Paper");
        assert_eq!(result.model.expand("paper:Paper"), result.model.expand("papers:Paper"));
        let duplicate = format!("{one}{}", instance("paper", "one", None));
        let error = load(&[("one.md", &duplicate)]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::Duplicate);
        assert!(error.message.contains("duplicate instance"));
        assert_eq!(error.sources.len(), 2);
    }

    #[test]
    fn repeated_definitions_ignore_triple_order_and_keep_both_sources() {
        let first = definition("paper", "https://example.test/paper#");
        let second = first.replace("rdfs:domain p:Paper ; rdfs:range p:Paper", "rdfs:range p:Paper ; rdfs:domain p:Paper");
        let result = load(&[("a.md", &first), ("b.md", &second)]).unwrap();
        assert!(result.definitions.iter().all(|d| d.sources.len() == 2));
        let changed = second.replace("rdfs:range p:Paper", "rdfs:range p:Other");
        let error = load(&[("a.md", &first), ("b.md", &changed)]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::Conflict);
        assert!(error.message.contains("conflicting definition"));
        assert_eq!(error.sources.iter().map(|s| s.document.as_str()).collect::<Vec<_>>(), vec!["a.md", "b.md"]);
    }

    #[test]
    fn prefix_conflicts_and_missing_imports_are_explicit() {
        let first = definition("paper", "https://example.test/paper#");
        let second = definition("paper", "https://elsewhere.test/paper#");
        let error = load(&[("a.md", &first), ("b.md", &second)]).err().unwrap();
        assert!(error.message.contains("namespace prefix"));
        assert_eq!(error.sources.len(), 2);
        let missing = first.replace("a owl:Ontology ;", "a owl:Ontology ; owl:imports <https://example.test/missing> ;");
        let error = load(&[("missing.md", &missing)]).err().unwrap();
        assert!(error.message.contains("not a module"));
    }

    #[test]
    fn removal_and_unknown_class_cannot_silently_reclassify_instances() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        let record = instance("paper", "one", None);
        assert!(load(&[("vocab.md", &vocabulary), ("one.md", &record)]).is_ok());
        assert!(load(&[("one.md", &record)]).is_err());
        let changed = vocabulary.replace("p:Paper", "p:Other");
        let error = load(&[("vocab.md", &changed), ("one.md", &record)]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::UnknownTerm);
        assert!(error.message.contains("unknown concept"));
    }

    #[test]
    fn tutorials_do_not_declare_and_typed_turtle_literals_are_refused() {
        let tutorial = definition("paper", "https://example.test/paper#").replace("turtle folio:graph", "turtle");
        assert!(load(&[("tutorial.md", &tutorial)]).unwrap().definitions.is_empty());
        let invalid_iri = definition("paper", "https://example.test/paper#")
            .replace("vann:preferredNamespaceUri \"https://example.test/paper#\"", "vann:preferredNamespaceUri \"relative/path\"");
        let error = load(&[("invalid-iri.md", &invalid_iri)]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::InvalidDeclaration);
        assert!(error.message.contains("absolute IRI"));
        let invalid_turtle = "
```turtle folio:graph
not turtle
```";
        assert_eq!(load(&[("invalid.md", invalid_turtle)]).err().unwrap().kind, VocabularyErrorKind::Parse);
        let malformed = definition("paper", "https://example.test/paper#").replace(
            "p:Paper a owl:Class", "p:Paper rdfs:label 42 ; a owl:Class");
        let error = load(&[("bad.md", &malformed)]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::Unsupported);
        assert!(error.message.contains("non-string literal"));
        assert_eq!(error.sources[0].document, "bad.md");
    }

    /// Incident: the Backstage maintainer's `reviewed: "not-a-boolean"`
    /// (2026-09-23) passed because a collection could not declare that
    /// `reviewed` is a boolean at all — `owl:DatatypeProperty` was refused.
    #[test]
    fn a_datatype_property_loads_with_an_xsd_range_or_none_and_is_refused_with_a_class_range() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        let with = |terms: &str| vocabulary.replace("p:cites a owl:ObjectProperty", &format!("{terms}\np:cites a owl:ObjectProperty"));
        let reviewed = "p:reviewed a owl:DatatypeProperty ; rdfs:domain p:Paper ;\n    \
                        rdfs:range <http://www.w3.org/2001/XMLSchema#boolean> ;\n    \
                        rdfs:isDefinedBy <https://example.test/module/paper> .";
        let loaded = load(&[("vocabulary.md", &with(reviewed))]).unwrap();
        assert!(loaded.definitions.iter().any(|d| d.iri == "https://example.test/paper#reviewed"));
        let open = "p:note a owl:DatatypeProperty ; rdfs:domain p:Paper ;\n    \
                    rdfs:isDefinedBy <https://example.test/module/paper> .";
        assert!(load(&[("vocabulary.md", &with(open))]).is_ok());
        let classed = reviewed.replace("<http://www.w3.org/2001/XMLSchema#boolean>", "p:Paper");
        let error = load(&[("vocabulary.md", &with(&classed))]).err().unwrap();
        assert_eq!(error.kind, VocabularyErrorKind::Unsupported);
        assert!(error.message.contains("not an XSD datatype"), "{}", error.message);
    }

    #[test]
    fn unsupported_shapes_and_types_are_refused_even_without_instances() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        for unsupported in [
            vocabulary.replace("rdfs:range p:Paper", "rdfs:range p:Paper, p:Other"),
            vocabulary.replace("owl:ObjectProperty", "owl:DatatypeProperty"),
            vocabulary.replace("rdfs:range p:Paper", "rdfs:range [ owl:unionOf (p:Paper) ]"),
        ] {
            let error = load(&[("vocabulary.md", &unsupported)]).err().unwrap();
            assert_eq!(error.kind, VocabularyErrorKind::Unsupported);
            assert_eq!(error.sources[0].document, "vocabulary.md");
        }
    }

    #[test]
    fn definitions_need_selected_owners_and_imports_for_cross_module_ranges() {
        let paper = definition("paper", "https://example.test/paper#");
        let archive = definition("archive", "https://example.test/archive#");
        let cross = paper.replace("rdfs:range p:Paper", "rdfs:range <https://example.test/archive#Paper>");
        let error = load(&[("p.md", &cross), ("a.md", &archive)]).err().unwrap();
        assert!(error.message.contains("without importing"));
        let imported = cross.replace("a owl:Ontology ;",
            "a owl:Ontology ; owl:imports <https://example.test/module/archive> ;");
        assert!(load(&[("p.md", &imported), ("a.md", &archive)]).is_ok());
        let missing_owner = paper.replace("rdfs:isDefinedBy <https://example.test/module/paper>",
            "rdfs:isDefinedBy <https://example.test/module/missing>");
        assert!(load(&[("p.md", &missing_owner)]).err().unwrap().message.contains("outside the selected collection"));
    }

    #[test]
    fn colliding_kebab_names_and_wrong_relationship_ranges_are_refused() {
        let vocabulary = definition("paper", "https://example.test/paper#");
        let other = definition("archive", "https://example.test/archive#");
        let first = format!("{vocabulary}{}", instance("paper", "one", Some("archive:paper\\/two")));
        let second = format!("{other}{}", instance("archive", "two", None));
        let error = load(&[("one.md", &first), ("two.md", &second)]).err().unwrap();
        assert!(error.message.contains("expected `paper:Paper`"));
        let collision = vocabulary.replace("p:cites a owl:ObjectProperty",
            "p:paper a owl:Class ; rdfs:isDefinedBy <https://example.test/module/paper> .\np:cites a owl:ObjectProperty");
        let error = load(&[("vocab.md", &collision)]).err().unwrap();
        assert!(error.message.contains("class marker collision"));
    }
}
```
