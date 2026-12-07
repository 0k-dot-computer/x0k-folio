
# What a fact is, before any substrate has it

```turtle folio:document
implementation:fact-projection\/fact a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The substrate-neutral fact tuple, and the projection of a folio header into a batch of them — typed, ordered, and deliberately uncaused." ;
    x0k:concerns "facts", "projection", "envelope", "substrate", "typing" ;
    x0k:cites architecture:filesystem-graph-materialization ;
    x0k:implements architecture:state-representation ;
    folio:tangleCrate "crates/x0k-fact-projection" ;
    folio:tangleRoot "src/fact.rs" .
```

Every substrate in this system stores facts differently. Dialog-DB writes
them as artifacts with a `string:`/`entity:` text encoding; the entry spine
wraps them in versioned payloads under a content-addressed coordinate. This
chapter is the shape a fact has **between** those — after a document has been
read and before any store has had an opinion.

That between-shape is the whole reason the crate exists. Without it, "project
a document into facts" would have to be written once per substrate, and the
two copies would disagree about a document within a month.

## The tuple

A fact is an entity URI, a predicate, a typed value, and an optional cause.
The typing is the part that carries weight, so it comes first:

<a name="chunk-value"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#value`</sub>

```rust {#value}
/// A typed, substrate-neutral fact value.
///
/// Mirrors the value vocabulary of `dialog_artifacts::Value` without
/// depending on Dialog-DB, so producers and consumers can exchange facts
/// independent of which substrate stores them. Cache writers decide their
/// own encodings (e.g. Dialog-DB's `string:<text>` / `entity:<uri>` UTF-8
/// convention); spine writers decide payload framing.
#[derive(Debug, Clone, PartialEq)]
pub enum FactValue {
    /// A UTF-8 string scalar.
    Text(String),
    /// A reference to another entity, by URI (e.g. `x0k:seed/<uuid>`).
    EntityRef(String),
    /// A boolean.
    Boolean(bool),
    /// A 128-bit unsigned integer.
    UnsignedInt(u128),
    /// A 128-bit signed integer.
    SignedInt(i128),
    /// A floating point number.
    Float(f64),
    /// An opaque byte buffer.
    Bytes(Vec<u8>),
    /// Opaque structured record bytes.
    Record(Vec<u8>),
    /// A symbol (an attribute/predicate used as a value).
    Symbol(String),
    /// A **retraction marker**: the tombstone that
    /// records "the fact `(entity, predicate, inner value)` no longer
    /// holds". The inner value is the retracted fact's value, carried so
    /// the tombstone reproduces the retracted fact's canonical value
    /// bytes ([`crate::payload::canonical_value_bytes`] unwraps the marker) —
    /// which places the tombstone at the SAME spine coordinate and the
    /// SAME relation-graph cell as the assert it retracts, so the two
    /// compete directly under the fold's dominance rule
    /// (`crate::relation_graph::fold_relation_graph`).
    Retracted(Box<FactValue>),
}
```

`EntityRef` being distinct from `Text` is the load-bearing distinction in the
enum. A URI stored as text is a string that happens to look like a reference;
a URI stored as `EntityRef` is an edge the graph can traverse. Every
downstream encoding — Dialog-DB's `entity:` prefix, the spine's coordinate —
is derived from that one bit, and no store has to guess it from the shape of
the characters.

`Retracted` is the other variant worth pausing on: a retraction is not the
absence of a fact but a fact whose value is a tombstone, so it converges the
same way every other assertion does rather than needing a second mechanism.

<a name="chunk-value-accessors"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#value-accessors`</sub>

```rust {#value-accessors}
impl FactValue {
    /// The string payload, if this is a [`FactValue::Text`].
    pub fn as_text(&self) -> Option<&str> {
        match self {
            FactValue::Text(s) => Some(s),
            _ => None,
        }
    }

    /// The target URI, if this is a [`FactValue::EntityRef`].
    pub fn as_entity_ref(&self) -> Option<&str> {
        match self {
            FactValue::EntityRef(uri) => Some(uri),
            _ => None,
        }
    }

    /// The integer payload, if this is a [`FactValue::SignedInt`].
    pub fn as_signed_int(&self) -> Option<i128> {
        match self {
            FactValue::SignedInt(i) => Some(*i),
            _ => None,
        }
    }

    /// Whether this value is a retraction marker.
    pub fn is_retraction(&self) -> bool {
        matches!(self, FactValue::Retracted(_))
    }

    /// The retracted value, if this is a [`FactValue::Retracted`].
    pub fn retracted_value(&self) -> Option<&FactValue> {
        match self {
            FactValue::Retracted(inner) => Some(inner),
            _ => None,
        }
    }
}
```

<a name="chunk-entry"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#entry`</sub>

```rust {#entry}
/// One substrate-neutral fact: `entity --predicate--> value`.
///
/// `cause` is the provenance slot: a reference to whatever produced or
/// superseded this fact. The form is producer-defined; the spine write
/// path pins file-ingested facts to the
/// [`crate::payload::file_content_cause`] convention
/// (`file-content:<blake3>` of the source file's bytes),
/// substrate-connected journaled writers stamp the typed
/// `crate::provenance::FactProvenance` rendering
/// (`journal:<producer>@<seq>`), and the
/// Dialog-DB write path asserts uncaused (`None`, the cache's
/// convergence policy) with its read adapter carrying a stored cause
/// through when one exists.
#[derive(Debug, Clone, PartialEq)]
pub struct FactEntry {
    /// Subject entity URI (e.g. `x0k:design/foo`, `x0k:intent/<uuid>`).
    pub entity: String,
    /// Predicate, in its stored spelling (e.g. `x0k:status`,
    /// `vendor:intent/title`, `motivatedBy`). Projection does not
    /// normalize predicate spellings: where a reader and a writer
    /// disagree on a spelling, the skew is preserved verbatim rather
    /// than resolved here.
    pub predicate: String,
    /// Typed value.
    pub value: FactValue,
    /// Optional provenance/cause reference (see type-level docs).
    pub cause: Option<String>,
}
```

<a name="chunk-entry-impl"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#entry-impl`</sub>

```rust {#entry-impl}
impl FactEntry {
    /// Convenience constructor for an uncaused fact.
    pub fn new(entity: impl Into<String>, predicate: impl Into<String>, value: FactValue) -> Self {
        Self {
            entity: entity.into(),
            predicate: predicate.into(),
            value,
            cause: None,
        }
    }

    /// Whether this fact is a retraction (its value is the tombstone
    /// marker [`FactValue::Retracted`]).
    pub fn is_retraction(&self) -> bool {
        self.value.is_retraction()
    }

    /// The retraction of this fact: same `(entity, predicate)`, value
    /// wrapped in [`FactValue::Retracted`] (idempotent — retracting a
    /// retraction targets the same inner value), with `cause` naming
    /// what motivated the removal (e.g.
    /// [`crate::payload::file_content_cause`] of the file state that dropped
    /// the edge, or [`crate::payload::file_deleted_cause`] when the source
    /// file disappeared).
    pub fn to_retraction(&self, cause: Option<String>) -> FactEntry {
        let inner = match &self.value {
            FactValue::Retracted(inner) => inner.clone(),
            other => Box::new(other.clone()),
        };
        FactEntry {
            entity: self.entity.clone(),
            predicate: self.predicate.clone(),
            value: FactValue::Retracted(inner),
            cause,
        }
    }
}
```

## Projection is a document's header, ordered

<a name="chunk-predicates"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#predicates`</sub>

```rust {#predicates}
/// The one spelling of every header term a folio document states about
/// itself that a substrate projects. Imported by the Dialog-DB ingest in
/// `x0k:implementation/folio/document-source` too: a constant two crates
/// read cannot drift, and two string literals did.
///
/// Each is the term the header itself writes — `x0k:status`,
/// `folio:loroDocId` — compact, because this crate holds no ontology and
/// leaves expansion to the write site. The class is `rdf:type`, spelled as
/// its full IRI because no module compacts the RDF namespace.
pub mod envelope_predicates {
    pub const CLASS: &str = "http://www.w3.org/1999/02/22-rdf-syntax-ns#type";
    pub const STATUS: &str = "x0k:status";
    pub const SUBTYPE: &str = "x0k:subtype";
    pub const BODY_FORMAT: &str = "x0k:bodyFormat";
    pub const CONCERNS: &str = "x0k:concerns";
    pub const SUMMARY: &str = "x0k:summary";
    pub const MATERIALIZATION_LORO_DOC: &str = "x0k:folio/loroDocId";
    pub const MATERIALIZATION_REVISION: &str = "x0k:folio/documentRevisionId";
    pub const MATERIALIZATION_CONTENT_HASH: &str = "x0k:folio/contentHash";
    /// One verb a publication admits to an anonymous reader, as JSON.
    pub const ADMITS_READER_VERB: &str = "x0k:admitsReaderVerb";
    /// A publication's field allowlist by class, as JSON.
    pub const PROJECTION: &str = "x0k:projection";
    /// The header statements a document makes in JSON (`'…'^^rdf:JSON`)
    /// that a view carries: the ones a node reads back about the document
    /// itself, a publication's reader gate.
    pub const JSON_STATEMENTS: [&str; 2] = [ADMITS_READER_VERB, PROJECTION];
    /// A path glob a rule applies to, as a string.
    pub const PATHS: &str = "x0k:paths";
    /// The header statements a document makes as plain strings
    /// (`xsd:string`) that a view carries: a rule's path globs.
    pub const TEXT_STATEMENTS: [&str; 1] = [PATHS];
}
```

`project_envelope` below asserts the class and five of these, because
`ColophonView` carries no summary — the Dialog-DB ingest
(`x0k:implementation/folio/document-source`) projects every statement a
header makes, the summary among them. That is a difference in *which facts*
the two projectors emit, not in what they call them.

A header's JSON statements (`'…'^^rdf:JSON`) project only when their
predicate is one of `JSON_STATEMENTS`: a publication's
`x0k:admitsReaderVerb` and `x0k:projection`, which x0kd's reader gate reads
back from its own spine. Each projects as the text fact of its JSON, one per
statement. Any other JSON statement stays in the document and off the
spine, so a header's configuration (`folio:pipelines`, `x0k:faces`) never
becomes a fact by accident.

Plain string statements follow the same rule through `TEXT_STATEMENTS`: a
rule's `x0k:paths`, one text fact per glob, which is how the entity cell
answers which paths a rule applies to. A string statement under any other
predicate stays off the spine here.

Facts already on a spine under an older spelling are **re-framed, not
refolded**: a fact's stored spelling is what it is, and what retires an old
term is the ingester's own write — each ingest of a document opens a region
barrier at `facts/<entity>` ahead of its leaves, pruning everything older
under that region out of the current view. The barrier only fires for a
document the ingester re-reads, and the ingester skips any file whose content
hash matches its state; clearing the ingester's state file is what makes it
walk the corpus again.

<a name="chunk-view"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#view`</sub>

```rust {#view}
/// A folio header viewed substrate-neutrally.
///
/// The daemon's `Folio` type (which carries `EntityUri`, ontology
/// lookups, and the parsed body) is not wasm-clean, so the ingester builds
/// this view from it: plain strings, edge predicates already resolved to
/// their ontology (camelCase) spelling, edges in the parser's iteration
/// order. `project_envelope` then owns *which facts a header yields*
/// and their typing — the part that must agree across substrates.
#[derive(Debug, Clone, Default, PartialEq)]
pub struct ColophonView {
    /// The doc's URI identity (the header's subject), e.g. `x0k:design/foo`.
    pub uri: String,
    /// `x0k:status`, in its canonical string form (`proposed`, …).
    pub status: String,
    /// The genus name (`design`, `wiki`, …), which a tenant dispatches on.
    pub doc_type: String,
    /// The class the header states, compact (`x0k:Design`); projected as
    /// `rdf:type`. Empty projects no class.
    pub class: String,
    /// Optional `x0k:subtype`.
    pub subtype: Option<String>,
    /// Canonical body format flag (`markdown` or `html`).
    pub body_format: String,
    /// `x0k:concerns`, in statement order.
    pub concerns: Vec<String>,
    /// Materialization pointers (only present when populated).
    pub materialization_loro_doc_id: Option<String>,
    pub materialization_document_revision_id: Option<String>,
    pub materialization_content_hash: Option<String>,
    /// Known edges: `(predicate, target URIs)`, in the parser's iteration
    /// order. A predicate in the shared namespace is spelled by its local
    /// name (`motivatedBy`); the view-construction site decides that.
    pub edges: Vec<(String, Vec<String>)>,
    /// Unknown-predicate edges, preserved verbatim (forward-compat).
    pub unknown_edges: Vec<(String, Vec<String>)>,
    /// The header's JSON statements whose predicate is one of
    /// [`envelope_predicates::JSON_STATEMENTS`]: `(predicate, JSON text)`,
    /// grouped by predicate in that list's order, each predicate's
    /// statements in the order the header states them.
    pub json_statements: Vec<(String, String)>,
    /// The header's string statements whose predicate is one of
    /// [`envelope_predicates::TEXT_STATEMENTS`]: `(predicate, text)`, in the
    /// same order as `json_statements`.
    pub text_statements: Vec<(String, String)>,
}
```

`project_envelope` takes a view, not a parsed folio document. The crate sits
below the folio parser and must not depend on it — a substrate-neutral
projection that imports a document parser is neutral in name only. The view
is the narrow set of envelope facts projection actually reads, and the caller
fills it in from whatever it has.

`unknown_edges` is the forward-compatibility seam: an edge predicate this
build does not know is carried through verbatim rather than dropped, so a
document written against a newer vocabulary loses nothing by passing through
an older node.

<a name="chunk-project"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#project`</sub>

```rust {#project}
/// Project a folio header into substrate-neutral facts.
///
/// Emission order is preserved exactly: status, class, subtype, body
/// format, concerns,
/// materialization fields, known edges, unknown edges, JSON statements,
/// text statements.
/// Scalars and JSON statements' text become
/// [`FactValue::Text`]; edge targets become [`FactValue::EntityRef`] —
/// the typing the Dialog-DB writer encodes as `string:`/`entity:` and a
/// spine writer will frame as fact-entry payloads.
///
/// Projection emits uncaused facts (`cause: None`): the cause is
/// write-site knowledge, not envelope knowledge. The Dialog-DB writer
/// asserts uncaused (its convergence policy); the spine writer stamps
/// [`crate::payload::file_content_cause`] of the source file before appending.
pub fn project_envelope(view: &ColophonView) -> Vec<FactEntry> {
    let mut out: Vec<FactEntry> = Vec::new();
    let uri = view.uri.as_str();

    // Header scalars
    out.push(FactEntry::new(
        uri,
        envelope_predicates::STATUS,
        FactValue::Text(view.status.clone()),
    ));
    if !view.class.is_empty() {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::CLASS,
            FactValue::EntityRef(view.class.clone()),
        ));
    }
    if let Some(s) = &view.subtype {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::SUBTYPE,
            FactValue::Text(s.clone()),
        ));
    }
    out.push(FactEntry::new(
        uri,
        envelope_predicates::BODY_FORMAT,
        FactValue::Text(view.body_format.clone()),
    ));
    for c in &view.concerns {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::CONCERNS,
            FactValue::Text(c.clone()),
        ));
    }

    // Materialization fields (only when populated)
    if let Some(v) = &view.materialization_loro_doc_id {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::MATERIALIZATION_LORO_DOC,
            FactValue::Text(v.clone()),
        ));
    }
    if let Some(v) = &view.materialization_document_revision_id {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::MATERIALIZATION_REVISION,
            FactValue::Text(v.clone()),
        ));
    }
    if let Some(v) = &view.materialization_content_hash {
        out.push(FactEntry::new(
            uri,
            envelope_predicates::MATERIALIZATION_CONTENT_HASH,
            FactValue::Text(v.clone()),
        ));
    }

    // Edges (known, predicate already resolved by the view builder), then
    // unknown-predicate edges verbatim.
    for (predicate, targets) in view.edges.iter().chain(view.unknown_edges.iter()) {
        for target in targets {
            out.push(FactEntry::new(
                uri,
                predicate.clone(),
                FactValue::EntityRef(target.clone()),
            ));
        }
    }

    // JSON statements, each as its JSON text; then string statements.
    for (predicate, json) in &view.json_statements {
        out.push(FactEntry::new(uri, predicate.clone(), FactValue::Text(json.clone())));
    }
    for (predicate, text) in &view.text_statements {
        out.push(FactEntry::new(uri, predicate.clone(), FactValue::Text(text.clone())));
    }

    out
}
```

Two things about that function are contracts rather than implementation.

**Emission order is preserved exactly** — status, class, subtype, body
format, concerns, materialization fields, known edges, then unknown edges. A
caller that diffs two projections of the same document is comparing
sequences, so a reordering here would read as every fact having changed.

**The facts come out uncaused**, and that is a statement about where
knowledge lives rather than an omission. An envelope knows what it asserts;
it does not know why it is being read. The Dialog-DB writer asserts uncaused
because that is its convergence policy; the spine writer stamps the source
file's content hash before appending. Both are write-site decisions, and
putting a cause here would force this function to hold one of them.

## What a tenant adds

<a name="chunk-doc-facts"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#doc-facts`</sub>

```rust {#doc-facts}
/// A tenant's contribution to the file→spine projection.
///
/// `applications-are-tenants` §4 says a tenant's filesystem projections are
/// "registered with the substrate's generic projection mechanism, which
/// parses through the tenant's library rather than compiling the tenant's
/// vocabulary into itself." This trait is that seam, and it lives here
/// rather than in the ingester because this crate is already the neutral
/// contract both sides name: the substrate's file→spine walker
/// (`x0k-folio-daemon`) consumes `DocFactSource`, a tenant
/// (`x0k_grove::file_projection::GroveDocFacts`) implements it, and neither
/// crate has to name the other.
///
/// The substrate keeps everything that is generic — discovering files,
/// hashing them, deciding what changed, stamping the `file-content:` cause,
/// diffing a re-ingest against the prior projection, retracting on delete.
/// The tenant supplies only meaning: given the neutral view of a parsed
/// folio envelope and its body, which additional facts does this document
/// assert in the tenant's own vocabulary?
///
/// Implementations must return an empty vector for documents they do not
/// claim — every document in the corpus is offered to every registered
/// source, and a tenant recognizes its own by `view.doc_type`.
///
/// Facts come back uncaused, exactly like `project_envelope`'s: the cause
/// is write-site knowledge. The ingester stamps them and they are then
/// indistinguishable from envelope facts for diffing and retraction.
pub trait DocFactSource: Send + Sync {
    /// Extra facts this document asserts, in the tenant's vocabulary.
    ///
    /// `view` carries the envelope (URI, doc type, resolved edges); `body`
    /// is the document's body, its header lifted out.
    fn doc_facts(&self, view: &ColophonView, body: &str) -> Vec<FactEntry>;
}
```

Envelope facts are the ones every document has. A tenant that wants more —
facts in its own vocabulary, read out of the body — implements this. The
contract is that an implementation returns an empty vector for documents it
does not claim: every document is offered to every registered source, and a
tenant recognises its own by `view.doc_type` rather than by being routed.

## Composing the module

<a name="chunk-module-doc"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#module-doc`</sub>

```rust {#module-doc}
//! The substrate-neutral fact tuple, and the projection of a folio
//! header into one.
//!
//! A fact is `(entity URI, predicate, typed value, optional cause)` — the
//! shape facts have *between* substrates, before a Dialog-DB cache writer
//! applies its `string:`/`entity:` text encoding and before the entry spine
//! wraps them in payloads. `project_envelope` turns a document's envelope,
//! viewed through the neutral `ColophonView`, into a batch of them, and
//! `DocFactSource` is the seam a tenant extends to add its own.
```

<a name="chunk-tests"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#tests`</sub>

```rust {#tests}
#[cfg(test)]
mod tests {
    use super::*;

    fn sample_view() -> ColophonView {
        ColophonView {
            uri: "x0k:design/example".to_string(),
            status: "proposed".to_string(),
            doc_type: "design".to_string(),
            class: "x0k:Design".to_string(),
            subtype: Some("ux".to_string()),
            body_format: "markdown".to_string(),
            concerns: vec!["a".to_string(), "b".to_string()],
            materialization_loro_doc_id: Some("doc-1".to_string()),
            materialization_document_revision_id: None,
            materialization_content_hash: Some("abc123".to_string()),
            edges: vec![(
                "motivatedBy".to_string(),
                vec!["x0k:commitment/owner-controlled-ai".to_string()],
            )],
            unknown_edges: vec![(
                "future_predicate".to_string(),
                vec!["x0k:thing/x".to_string()],
            )],
            json_statements: Vec::new(),
            text_statements: Vec::new(),
        }
    }

    /// A publication's reader statements project as text facts on the
    /// document, one per statement, after everything else it states.
    #[test]
    fn json_statements_project_as_text_after_the_rest() {
        let verb = r#"{"verb":"intent.status","args":{}}"#;
        let projection = r#"{"plan":{"include":["ready"]}}"#;
        let view = ColophonView {
            json_statements: vec![
                (envelope_predicates::ADMITS_READER_VERB.to_string(), verb.to_string()),
                (envelope_predicates::PROJECTION.to_string(), projection.to_string()),
            ],
            ..sample_view()
        };
        let facts = project_envelope(&view);
        let tail: Vec<(&str, &FactValue)> = facts[facts.len() - 2..].iter().map(|f| (f.predicate.as_str(), &f.value)).collect();
        assert_eq!(tail, [
            (envelope_predicates::ADMITS_READER_VERB, &FactValue::Text(verb.to_string())),
            (envelope_predicates::PROJECTION, &FactValue::Text(projection.to_string())),
        ]);
        assert_eq!(facts.len(), project_envelope(&sample_view()).len() + 2);
    }

    #[test]
    fn project_envelope_emits_typed_facts_in_order() {
        let facts = project_envelope(&sample_view());

        // Every fact is on the doc URI and uncaused.
        assert!(facts
            .iter()
            .all(|f| f.entity == "x0k:design/example" && f.cause.is_none()));

        let shorthand: Vec<(&str, &FactValue)> = facts
            .iter()
            .map(|f| (f.predicate.as_str(), &f.value))
            .collect();
        let text = |s: &str| FactValue::Text(s.to_string());
        let entity = |s: &str| FactValue::EntityRef(s.to_string());
        let expected_values = [
            (envelope_predicates::STATUS, text("proposed")),
            (envelope_predicates::CLASS, entity("x0k:Design")),
            (envelope_predicates::SUBTYPE, text("ux")),
            (envelope_predicates::BODY_FORMAT, text("markdown")),
            (envelope_predicates::CONCERNS, text("a")),
            (envelope_predicates::CONCERNS, text("b")),
            (envelope_predicates::MATERIALIZATION_LORO_DOC, text("doc-1")),
            (
                envelope_predicates::MATERIALIZATION_CONTENT_HASH,
                text("abc123"),
            ),
            ("motivatedBy", entity("x0k:commitment/owner-controlled-ai")),
            ("future_predicate", entity("x0k:thing/x")),
        ];
        let expected: Vec<(&str, &FactValue)> =
            expected_values.iter().map(|(p, v)| (*p, v)).collect();
        assert_eq!(shorthand, expected);
    }


}
```

<a name="chunk-root"></a><sub>[`src/fact.rs`](../../crates/x0k-fact-projection/src/fact.rs) · `#root` · assembles [module-doc](#chunk-module-doc) · [value](#chunk-value) · [value-accessors](#chunk-value-accessors) · [entry](#chunk-entry) · [entry-impl](#chunk-entry-impl) · [predicates](#chunk-predicates) · [view](#chunk-view) · [project](#chunk-project) · [doc-facts](#chunk-doc-facts) · [tests](#chunk-tests)</sub>

```rust {#root file="src/fact.rs"}
<<module-doc>>

<<value>>

<<value-accessors>>

<<entry>>

<<entry-impl>>

<<predicates>>

// The envelope PROJECTION is severable; the predicate NAMES above are not.
// `publication-is-the-shipping-unit` §9 severs `envelope` from the
// published crate, and a published consumer (`x0k-folio`'s materializer)
// reads those names to rebuild a folio from facts — it needs the
// vocabulary, never the projection. Splitting them here is what lets the
// severance cut the ~450 lines below without taking eight constants and a
// published caller with them.
#[cfg(feature = "envelope")]
mod envelope {
    use super::*;

    <<view>>

    <<project>>

    <<doc-facts>>
}

#[cfg(feature = "envelope")]
pub use envelope::{ColophonView, DocFactSource, project_envelope};

<<tests>>
```
