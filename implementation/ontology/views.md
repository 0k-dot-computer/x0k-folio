
# The crate root is a compatibility view

```turtle folio:document
implementation:ontology\/views a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "How the crate root turns whichever module set is present into the class, property, and edge-predicate tables other crates check a document against." ;
    x0k:concerns "ontology", "vocabulary", "codegen", "predicates", "crate-root" ;
    x0k:cites implementation:ontology\/concept-facts,
        implementation:ontology\/load,
        implementation:ontology\/module-bootstrap,
        implementation:ontology\/concept-region,
        implementation:ontology\/declaration ;
    x0k:constrainedBy architecture:state-representation ;
    folio:tangleCrate "crates/x0k-ontology" ;
    folio:tangleRoot "src/lib.rs" .
```

`x0k-ontology` is the crate every other crate reaches for when it needs to
spell a predicate. The authoritative vocabulary — [RDF and
OWL](x0k:wiki/rdf-and-owl) terms — is the self-typed
`x0k:Concept` root in the fact plane; the module files under
`ontology/modules/` are the checked bootstrap that seeds an empty concept
region. What consumers actually link against is neither: it is a pair of
constant slices and one match function that
[`build.rs`](module-bootstrap.md) emits from the union of those files at
compile time, plus one `pub mod` per vocabulary module
carrying the same tables restricted to what that module defines. This
chapter is that root — the Rust module list, the `include!` of the
generated code, and the lookups over the generated tables.

The reason the root is this thin is dependency weight. A consumer that
needs `KNOWN_EDGE_PREDICATES` gets a `&[&str]`, and a folio envelope that
needs to know that `motivated_by` is `x0k:motivatedBy` calls `snake_to_camel`
— a generated `match`, not a parser.

The tables are no longer the only answer, though, and the root is where that
shows. [`load.md`](load.md) reads a module set off a directory at run time, so
a caller can ask a vocabulary the build did not compile: a reader's own
extension module, or the modules a bundle actually shipped. That costs a TTL
parser in the runtime graph, which is why it is the `load` feature — on by
default, because a crate whose whole subject is vocabulary should be able to
read one, and switchable off by a consumer for whom the tables are the whole
story. `x0k-folio` is exactly that consumer and takes this crate with
`default-features = false`: it holds `OntologyModel` values other people
loaded and never opens a file itself.

## The two spellings

The generated tables key a predicate by its snake-case form; camelCase is
the URI suffix in the ontology view and the term a document header writes
(`x0k:motivatedBy`). The map is deterministic
in both directions — insert `_` before each uppercase boundary (excluding
position 0) and lowercase — but the crate exposes only the generated table,
so the two forms can never drift apart from the TTL they were emitted from.

<a name="chunk-module-doc"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#module-doc`</sub>

```rust {#module-doc}
//! Fold-derived ontology compatibility views.
//!
//! `KNOWN_EDGE_PREDICATES` and `snake_to_camel` are emitted by
//! `build.rs` from [`concept_facts::OntologyModel`] and re-exported here.
//! `ontology/modules/*.ttl` are the checked bootstrap/materialized views,
//! one per vocabulary module (`x0k:architecture/ontology-modules`): their
//! union seeds an empty concept region, after which the self-typed
//! `x0k:Concept` root in the fact plane is authoritative. `MODULES` names
//! the set, sorted by name; each `pub mod <name>` (`core`, `document`,
//! …) carries that module's `IRI`, `IMPORTS`, and its slice of the tables,
//! and `MODULE_TABLES` indexes those slices by name for code that must
//! not assume which modules a build shipped — a publication compiles a
//! subset, and only `core` is certain to be present.
//!
//! Which vocabulary a caller asks is a parameter, not a property of the
//! binary: `OntologyModel::shipped` is the set this build compiled, and
//! `OntologyModel::load` (in [`crate::load`]) reads any other off a
//! directory. The TTL
//! parser rides the default-on `load` feature; a consumer that wants only
//! the tables takes this crate with `default-features = false` and gets
//! the generated `&[&str]` slices and `snake_to_camel` with no parser at
//! all.
//!
//! The hand-authored vocabularies that spell x0k's own internal
//! subjects live behind the off-by-default `product` feature; a build
//! that does not ask for it gets the fold and its views and nothing
//! else.
//!
//! The generated tables key a predicate by its snake-case form;
//! camelCase is the URI suffix that appears in the ontology view and the
//! term a document header writes (`x0k:motivatedBy`). The two forms map
//! deterministically by inserting `_` before uppercase letter boundaries
//! (excluding position 0) and lowercasing.
```

## Two kinds of module, and only one of them always ships

The word does double duty here, so the root is where the two are kept
apart. A **vocabulary module** is a declared region of the concept region
— `core`, `document`, `work` — and it has no chapter at all: the generated
file supplies `MODULES`, `MODULE_FILES`, one `pub mod` per shipped
vocabulary module, `MODULE_TABLES` over them, and the crate-level union
`KNOWN_EDGE_PREDICATES`, `ONTOLOGY_CLASSES`, `ONTOLOGY_OBJECT_PROPERTIES`,
and `snake_to_camel`. Which of those exist is decided by the module files
the build was given, so nothing here names one.

The hand-written `pub mod`s below are the other kind, and they are a
shrinking set — two now: what is left of the chapters that spelled a
vocabulary the concept region did not hold, entries and settlements.
Their *terms* have been leaving for modules one chapter at a time
(`x0k:architecture/ontology-modules` §7); what stays behind is the part no
`.ttl` can declare — a minting function, a closed enumeration as a Rust
type, an instance-URI prefix. They are about x0k's own workings and no
consumer of the fold calls them, so they sit behind a `product` feature
that is off by default: `concept_facts` and the generated views are what a
plain build gets, and a workspace that wants one of these asks for the
feature on its own dependency line.

The set shrinks from the other end too, and that is the exit. A residue
with exactly one consumer crate is not a vocabulary crate's business: the
declaration shapes went to `x0k-entry-store`, beside the one function that
consumes a `VocabularyConcept`, and the desired-event shape went with them,
beside the conformance test that is its only caller. The proposal and
finding residues went to `x0k-triage` the same way: their readers' callers
are the cell's own modules, and `servitor-rust-host` reaches them over the
dependency edge it already had on the cell. What stays is the residue
several crates read — `entry_shape` and `settlement_fold`, each read by
crates that are siblings with no shared lower crate, which is a placement
question and not a move.

That is a feature gate rather than a second crate because nothing here is
being built — the residue already exists and its call sites already import
it. The gate says which of them a build knows; splitting the crate would say
it with a version seam instead, and there is no adopter for whom that is the
better answer. The feature's exit condition is not "the last chapter leaves"
but "the last residue finds a home".

<a name="chunk-modules"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#modules`</sub>

```rust {#modules}
pub mod concept_facts;

#[cfg(feature = "load")]
pub mod load;

#[cfg(feature = "product")]
pub mod entry_shape;
#[cfg(feature = "product")]
pub mod settlement_fold;

include!(concat!(env!("OUT_DIR"), "/generated.rs"));
```

## The set this build compiled, as a model

Every consumer that takes a model needs a default, and the honest default is
the vocabulary this build was compiled from. `shipped` folds the emitted
bootstrap facts back into an `OntologyModel` — the same fold a loaded
directory goes through, over the same facts, which is what
[`load.md`](load.md)'s parity test pins. It is the answer a caller gives when
nobody handed it a better one, and it is a model like any other: nothing
downstream may assume it is *the* vocabulary.

<a name="chunk-shipped"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#shipped`</sub>

```rust {#shipped}
impl concept_facts::OntologyModel {
    /// The vocabulary this build compiled, as a model.
    ///
    /// The same facts the generated tables were emitted from, folded back.
    /// A caller with no vocabulary of its own uses this; a caller handed a
    /// module directory uses `OntologyModel::load` instead.
    pub fn shipped() -> Self {
        Self::new(bootstrap_concept_facts())
    }
}
```

## Lookups over the generated tables

Two questions the UI and the envelope validator ask, and a third a host
asks before a fold evaluates an audience. A class URI's label,
or `None` for a synthetic UI-only class the vocabulary does not declare; and
an object property's `(domain, range)`, either half of which may itself be
`None` when the property omits that constraint. The third is a domain's
per-predicate default audiences, read off the same facts the tables were
emitted from, so the answer is the build's and never a copy.

<a name="chunk-lookups"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#lookups`</sub>

```rust {#lookups}
/// The `rdfs:label` for a class URI (bare `x0k:` form), or `None` if the
/// URI is not a vocabulary class (e.g. a synthetic UI-only class like
/// `x0k:Ontology` / `x0k:Home`).
pub fn class_label(uri: &str) -> Option<&'static str> {
    ONTOLOGY_CLASSES
        .iter()
        .find(|c| c.uri == uri)
        .map(|c| c.label)
}

/// The resolved `(domain, range)` for an object-property URI (bare `x0k:`
/// form), or `None` if no shipped module declares it as an object
/// property — `x0k:synthesizes`, a UI-only edge no vocabulary declares at
/// all, is the live example. Either component may itself be `None` when
/// the property omits that constraint, which is a different answer
/// entirely: `cites` is a `core` term with neither a domain nor a range,
/// so it resolves to `Some((None, None))` — declared, and constrained
/// nowhere, since a citation's target may be a document in the corpus or
/// one on the web.
pub fn predicate_domain_range(uri: &str) -> Option<(Option<&'static str>, Option<&'static str>)> {
    ONTOLOGY_OBJECT_PROPERTIES
        .iter()
        .find(|p| p.uri == uri)
        .map(|p| (p.domain, p.range))
}

/// The per-predicate default audiences a module states on its own
/// predicates (`https://0k.computer/ontology/label#defaultAudience`), as `(compact predicate, audience spec JSON)`, sorted. This is what a host
/// hands `Lib.Audience` as a context's `defaults`, keyed there by local name
/// (`x0k:implementation/gallowglass/audience`). Empty for a module this build
/// did not ship, or one that states none.
pub fn default_audiences(module: &str) -> Vec<(String, String)> {
    const DEFAULT_AUDIENCE: &str = "https://0k.computer/ontology/label#defaultAudience";
    let Some(table) = MODULE_TABLES.iter().find(|t| t.name == module) else {
        return Vec::new();
    };
    let namespace = format!("{}#", table.iri);
    let model = concept_facts::OntologyModel::shipped();
    let mut out: Vec<(String, String)> = model
        .facts()
        .iter()
        .filter(|fact| fact.predicate == DEFAULT_AUDIENCE && fact.entity.starts_with(&namespace))
        .filter_map(|fact| match &fact.value {
            concept_facts::OntologyValue::Text(spec) => {
                Some((model.compact(&fact.entity).unwrap_or_else(|| fact.entity.clone()), spec.clone()))
            }
            concept_facts::OntologyValue::Entity(_) => None,
        })
        .collect();
    out.sort();
    out
}

/// The checked `ontology/modules/<name>.ttl` this crate was built from, so
/// round-trip tests compare against the bytes the compiler saw.
pub fn checked_module_file(name: &str) -> Option<&'static str> {
    MODULE_FILES
        .iter()
        .find(|(module, _)| *module == name)
        .map(|(_, contents)| *contents)
}

/// The checked `ontology/shapes/<name>.ttl` this crate was built from, or
/// `None` when the module constrains nothing. Absence is the ordinary case
/// and never a missing file: a shape file exists only where there are shapes.
pub fn checked_shape_file(name: &str) -> Option<&'static str> {
    SHAPE_FILES
        .iter()
        .find(|(module, _)| *module == name)
        .map(|(_, contents)| *contents)
}
```

## Tests

The tests pin the codegen contract rather than any particular predicate
list — and, since the module set is chosen per build (a publication ships a
subset, `x0k:architecture/ontology-modules` §6), they never name a module
that might be absent. A module a publication may leave out keeps its
spellings pinned in its own chapter, which tangles them to this crate's
`tests/`, so a publication that leaves the module out leaves the chapter
and its pins out with it. They walk `MODULE_TABLES`: the set is closed under
imports, `core` is always in it (it is the one module with no imports and
every other module imports it), each term lives in exactly one module and
the union is the sum, and the placement the ADR's table fixes holds for
whichever modules are present. The imports are the table's, with one
addition the table's cut predates: `work` imports `time`, because an
intent's `startedAt`, `completedAt` and `abandonedAt` refine
the time module's `occurred` role, and the ADR's §1 licenses a refinement only of a
property whose module is imported. Predicates the corpus actively uses are
checked module by module for the same reason: `supersedes` sits in `work`
(its declared domain and range are both the union of `Decision` and
`Observation`, and `Observation` is `work`'s own term, so `document`
could not carry the predicate without using a term it does not import)
and `serves` in `product`, so a `[core, document]` build legitimately
lacks both. `constrains` and `constrained_by` are both `document`'s — the
same restriction stated from the deciding side and from the constrained
side — so a build that ships the document genus can spell either end, and
a chapter that declares what it was written under is checkable in the
published repository rather than only in the monorepo. `defines` and `verified_by` are `software`'s, and a
`[core, document, software]` build has them: that set is exactly what the
split was for. `implements` is pinned to `document` because the 197
implementation documents carrying it are the reason the module set exists — a
build that ships the document genus and cannot spell the edge its own
documents carry would be the failure the split was drawn to prevent. It sits
there with a domain and no range: the subject is what puts a predicate in this
table at all (the fold reads `rdfs:domain`, and `x0k:subjectClass` where a
shape carries the subject instead; `rdfs:range` plays no part either way), and
the missing range is what let the predicate land in `document` without naming a
class `document` cannot import. `realizes` is the one whose subject arrives
from a shape: its three carriers live in three modules, so it is `core`'s and
its domain is in `ontology/shapes/core.ttl`.

<a name="chunk-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#tests`</sub>

```rust {#tests}
#[cfg(test)]
mod tests {
    use super::*;

    fn shipped(name: &str) -> bool {
        MODULES.contains(&name)
    }

    #[test]
    fn generated_slice_is_non_empty() {
        if !shipped("document") {
            return;
        }
        assert!(
            !KNOWN_EDGE_PREDICATES.is_empty(),
            "build.rs failed to emit any Decision-domain predicates from \
             ontology/modules/*.ttl; either the parser silently dropped triples \
             or the domain-resolution logic regressed."
        );
    }

    #[test]
    fn every_known_predicate_has_camel_mapping() {
        for snake in KNOWN_EDGE_PREDICATES {
            assert!(
                snake_to_camel(snake).is_some(),
                "KNOWN_EDGE_PREDICATES contains `{snake}` but \
                 snake_to_camel has no mapping for it. The two are emitted \
                 from the same source set in build.rs, so a missing pair \
                 means the codegen regressed."
            );
        }
        // Unknown predicates return None.
        assert_eq!(snake_to_camel("definitely_not_a_predicate"), None);
    }

    /// Predicates the corpus actively uses, by the module that defines them.
    const CANONICAL: &[(&str, &[(&str, &str)])] = &[
        (
            // A predicate whose subject reaches `Decision` through a shape
            // rather than an `rdfs:domain`, which is what `core` residency
            // costs and what clause 8 buys. If this line goes missing the
            // fold has stopped reading the shape half of the T-box union and
            // every decision document's `realizes` edge has gone unrecognised.
            "core",
            &[
                ("realizes", "realizes"),
                // The pair `vocabulary-shapes` §"seven properties" named and
                // then cleared to move: subjects unioning `Decision` with
                // `Observation`, two roots with no common ancestor, so the
                // union is an enumeration of current usage and belongs in a
                // shape. Residency here is what makes them reachable — a
                // `[core, document]` build is what an adopter of the document
                // format takes, and in `work` these were the edge a decision
                // log is made of, spelled by no module such a build ships.
                ("supersedes", "supersedes"),
                ("superseded_by", "supersededBy"),
            ],
        ),
        (
            "document",
            &[
                ("supports", "supports"),
                ("refined_by", "refinedBy"),
                ("mentions", "mentions"),
                ("raises", "raises"),
                ("resolves", "resolves"),
                ("implements", "implements"),
                // Placed here by its `x0k:Decision` domain, with its former
                // `Intent` range now a shape
                // (`x0k:architecture/vocabulary-shapes` §3). Before that it
                // sat in `work`, and a `[core, document]` build — what an
                // adopter of the document format takes — could not spell the
                // commonest edge in the corpus.
                ("motivated_by", "motivatedBy"),
                ("published_by", "publishedBy"),
                ("published_for", "publishedFor"),
                // Same treatment, same reason: an `x0k:Decision` domain, and
                // a range unioning `Decision` with `Observation` — a `work`
                // term — that is now a shape.
                ("informed_by", "informedBy"),
                // Declared 2026-09-04 rather than moved: the publication
                // manifest had carried it as a forward-compat edge no module
                // spelled. Domain `Publication`, which subclasses `Decision`,
                // so it lands in the slice; its two admissible targets span
                // `document` and `product` and are a shape.
                ("excludes", "excludes"),
                // Placed here by its `x0k:Decision` domain, with the union of
                // `Decision`, `Techne` and `SoftwareModule` it used to declare
                // as a range now three `x0k:targetClass` facts. That union
                // spans three modules and was the whole reason the term sat in
                // `product` — a build shipping the subject class could not
                // spell the predicate.
                ("constrains", "constrains"),
                // Declared 2026-09-04, the counterpart authored from the
                // constrained end. Domain `Implementation`, which is where
                // every one of the corpus's 95 uses has its subject, so it
                // lands in the slice beside `implements`; range-free like
                // `implements`, with the Architecture expectation a shape.
                ("constrained_by", "constrainedBy"),
            ],
        ),
        (
            "software",
            &[
                ("defines", "defines"),
                ("verified_by", "verifiedBy"),
            ],
        ),
        (
            "product",
            &[
                ("serves", "serves"),
                ("depends_on", "dependsOn"),
            ],
        ),
    ];

    #[test]
    fn canonical_predicates_are_present() {
        // Smoke check: for every shipped module, the predicates the corpus
        // uses from it are emitted, in the module's own table and in the
        // union. Adding a new Decision-domain predicate to a module file is
        // enough to make it appear; removing one of these (other than
        // during a deliberate ontology edit) should fail loudly.
        for (module, predicates) in CANONICAL {
            if !shipped(module) {
                continue;
            }
            let tables = MODULE_TABLES.iter().find(|t| t.name == *module).unwrap();
            for (snake, camel) in *predicates {
                assert!(
                    tables.edge_predicates.contains(snake),
                    "expected canonical predicate `{snake}` in {module}::EDGE_PREDICATES"
                );
                assert!(
                    KNOWN_EDGE_PREDICATES.contains(snake),
                    "expected canonical predicate `{snake}` in KNOWN_EDGE_PREDICATES"
                );
                assert_eq!((tables.snake_to_camel)(snake), Some(*camel));
                assert_eq!(snake_to_camel(snake), Some(*camel));
            }
        }
    }

    #[test]
    fn modules_partition_the_union() {
        // The index and the name list agree; a checked file exists for
        // every module; the set is closed under imports and rooted in
        // `core`.
        let names: Vec<&str> = MODULE_TABLES.iter().map(|t| t.name).collect();
        assert_eq!(names, MODULES);
        assert!(!MODULES.is_empty(), "x0k-ontology built from an empty module set");
        assert!(shipped("core"), "every module set is rooted in core");
        assert_eq!(core::IRI, "https://0k.computer/ontology/core");
        assert!(core::IMPORTS.is_empty());
        for tables in MODULE_TABLES {
            assert!(checked_module_file(tables.name).is_some(), "no checked file for module {}", tables.name);
            assert_eq!(tables.iri, format!("https://0k.computer/ontology/{}", tables.name));
            for import in tables.imports {
                assert!(
                    MODULE_TABLES.iter().any(|t| t.iri == *import),
                    "{} imports {import}, which the build did not ship",
                    tables.name
                );
            }
        }

        // Each term lives in exactly one module and the union is the sum.
        let class_count: usize = MODULE_TABLES.iter().map(|t| t.classes.len()).sum();
        assert_eq!(class_count, ONTOLOGY_CLASSES.len());
        let property_count: usize = MODULE_TABLES.iter().map(|t| t.object_properties.len()).sum();
        assert_eq!(property_count, ONTOLOGY_OBJECT_PROPERTIES.len());
        let edge_count: usize = MODULE_TABLES.iter().map(|t| t.edge_predicates.len()).sum();
        assert_eq!(edge_count, KNOWN_EDGE_PREDICATES.len());

        // Placement follows the ADR's table, for whichever modules are here.
        for (module, class) in [
            ("core", "x0k:Concept"),
            ("document", "x0k:Decision"),
            ("work", "x0k:Intent"),
            ("actor", "x0k:Techne"),
            ("software", "x0k:Affordance"),
            // Moved down from `product` and `work` on 2026-10-04 (the ADR's
            // implementation note of that date): a publication shipping
            // `software` names its crates in the vocabulary it ships.
            ("software", "x0k:SoftwareModule"),
            ("document", "x0k:Artifact"),
            // Down from `actor` on 2026-10-04 (same note, later entry): the
            // `actor:` ids a shipped affordance is claimed for need the class.
            ("document", "x0k:Actor"),
            ("product", "x0k:Profile"),
            ("paracosm", "paracosm:Place"),
        ] {
            if let Some(tables) = MODULE_TABLES.iter().find(|t| t.name == module) {
                assert!(
                    tables.classes.iter().any(|c| c.uri == class),
                    "{module} should define {class}"
                );
            }
        }
        for (module, imports) in [
            ("document", &["core"][..]),
            ("work", &["core", "document", "time"]),
            ("actor", &["core"]),
            ("software", &["core", "document"]),
            ("paracosm", &["core", "work"]),
            ("product", &["actor", "core", "document", "software", "work"]),
        ] {
            if let Some(tables) = MODULE_TABLES.iter().find(|t| t.name == module) {
                let expected: Vec<String> =
                    imports.iter().map(|i| format!("https://0k.computer/ontology/{i}")).collect();
                assert_eq!(tables.imports, expected, "{module} imports");
            }
        }
        if let Some(document) = MODULE_TABLES.iter().find(|t| t.name == "document") {
            assert!(document.edge_predicates.contains(&"supports"));
            // `motivated_by` is `document`'s since the shape extraction, and
            // `depends_on` is not: its domain is a union of four classes that
            // do not join, so clause 8 places it in `core`… which it has not
            // been moved to yet. What it is NOT is document's, which is the
            // property this line is pinning.
            assert_eq!((document.snake_to_camel)("depends_on"), None);
        }
    }

    #[test]
    fn usage_receipt_spellings_are_pinned() {
        // The passive channel composes only when independent writers use the
        // same predicates, so a renamed term is a wire change even when every
        // local caller still compiles. `usage` is the first module whose terms
        // are *spelled* by code rather than read out of a table
        // (`x0k:implementation/ontology/usage`), so the spellings are pinned
        // here, where the module that mints them can see the assertion.
        //
        // Read off `TERMS` rather than `usage::terms::*` because a publication
        // compiles a subset and this crate's own tests may not name a module
        // beyond `core`. Four of these reach no other table: `at`, `seq`,
        // `produced` and `action` are datatype properties, so `CLASSES` and
        // `OBJECT_PROPERTIES` between them cover only half the vocabulary.
        let Some(usage) = MODULE_TABLES.iter().find(|t| t.name == "usage") else {
            return;
        };
        assert_eq!(
            usage.terms,
            [
                "x0kusage:acted-on",
                "x0kusage:action",
                "x0kusage:at",
                "x0kusage:produced",
                "x0kusage:proposal",
                "x0kusage:seq",
                "x0kusage:settlement",
                "x0kusage:Usage",
            ],
        );
        assert_eq!(usage.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn admission_grant_spellings_are_pinned() {
        // A grant is read back by a fold that never saw the writer, so its
        // predicates are a wire contract exactly as a receipt's are
        // (`x0k:implementation/ontology/admission-grant`). Read off `TERMS`,
        // not `admission_grant::terms::*`, so a publication compiling a
        // subset still builds. Nine of the fourteen are datatype properties
        // and reach neither `CLASSES` nor `OBJECT_PROPERTIES`; this slice is
        // the only view that sees the whole vocabulary.
        let Some(grant) = MODULE_TABLES.iter().find(|t| t.name == "admission-grant") else {
            return;
        };
        assert_eq!(
            grant.terms,
            [
                "x0kgrant:activated-at",
                "x0kgrant:activated-by",
                "x0kgrant:AdmissionGrant",
                "x0kgrant:announcement-limit",
                "x0kgrant:contradicted-by",
                "x0kgrant:min-confidence",
                "x0kgrant:origin",
                "x0kgrant:proposer",
                "x0kgrant:provenance",
                "x0kgrant:retired-at",
                "x0kgrant:retired-by",
                "x0kgrant:side-effect-ceiling",
                "x0kgrant:source",
                "x0kgrant:verb",
            ],
        );
        assert_eq!(grant.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn finding_spellings_are_pinned() {
        // Independent producers join one finding only by writing the same
        // predicates on the same subject-determined entity
        // (`x0k:implementation/ontology/finding`), so a renamed term
        // silently turns one durable claim into two rival ones. Read off
        // `TERMS`, not `finding::terms::*`, so a publication compiling a
        // subset still builds; seven of the nine are datatype properties and
        // reach neither `CLASSES` nor `OBJECT_PROPERTIES`.
        let Some(finding) = MODULE_TABLES.iter().find(|t| t.name == "finding") else {
            return;
        };
        assert_eq!(
            finding.terms,
            [
                "x0kfinding:action",
                "x0kfinding:check",
                "x0kfinding:confidence",
                "x0kfinding:evidence",
                "x0kfinding:Finding",
                "x0kfinding:proposer",
                "x0kfinding:reason",
                "x0kfinding:reported-by",
                "x0kfinding:tree-state",
            ],
        );
        assert_eq!(finding.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn ordering_spellings_are_pinned() {
        // Eleven classes and thirty-nine predicates: seven structural, fifteen
        // input, seventeen on the derivation and its parts
        // (`x0k:implementation/ontology/ordering`); `Metric` names the
        // measuring method a metric-class detection reads. A change to this list is
        // a change to what a basis or a record may hold, never a tidy-up.
        // Read off `TERMS`, not `ordering::terms::*`, so a publication
        // compiling a subset still builds.
        let Some(ordering) = MODULE_TABLES.iter().find(|t| t.name == "ordering") else {
            return;
        };
        assert_eq!(
            ordering.terms,
            [
                "x0kordering:Correction",
                "x0kordering:correction/against",
                "x0kordering:correction/asserter",
                "x0kordering:correction/reason",
                "x0kordering:correction/seq",
                "x0kordering:correction/side",
                "x0kordering:correction/unit",
                "x0kordering:Derivation",
                "x0kordering:derivation/at",
                "x0kordering:derivation/basis",
                "x0kordering:derivation/estimate",
                "x0kordering:derivation/method",
                "x0kordering:derivation/placement",
                "x0kordering:derivation/producer",
                "x0kordering:derivation/question",
                "x0kordering:Detection",
                "x0kordering:detection/confidence",
                "x0kordering:detection/evidence",
                "x0kordering:detection/observed-at",
                "x0kordering:detection/state",
                "x0kordering:Estimate",
                "x0kordering:estimate/high",
                "x0kordering:estimate/kind",
                "x0kordering:estimate/low",
                "x0kordering:estimate/point",
                "x0kordering:estimate/subject",
                "x0kordering:Metric",
                "x0kordering:Placement",
                "x0kordering:placement/rank",
                "x0kordering:placement/unit",
                "x0kordering:Question",
                "x0kordering:question/about",
                "x0kordering:question/asks",
                "x0kordering:question/strain",
                "x0kordering:Route",
                "x0kordering:route/member",
                "x0kordering:route/reaches",
                "x0kordering:State",
                "x0kordering:state/label",
                "x0kordering:state/route",
                "x0kordering:Unit",
                "x0kordering:unit/effort",
                "x0kordering:unit/label",
                "x0kordering:unit/survival",
                "x0kordering:Valuation",
                "x0kordering:valuation/asserter",
                "x0kordering:valuation/reason",
                "x0kordering:valuation/seq",
                "x0kordering:valuation/state",
                "x0kordering:valuation/value",
            ],
        );
        assert_eq!(ordering.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn declaration_spellings_are_pinned() {
        // The declaration plane's own words, and the only module whose term
        // list crosses a namespace: `x0k:fact/fold-rule` keeps the base
        // namespace because every module file in the corpus asserts it on
        // every term, and §1 refuses a rename for tidiness
        // (`x0k:implementation/ontology/declaration`); `x0k:fact/indexed`
        // sits beside it for the same reason. `rdfs:isDefinedBy` is
        // what places a term in a module, not the shape of its URI, so the
        // list below is what a base-namespace term in an extension looks
        // like when it is deliberate.
        let Some(declaration) = MODULE_TABLES.iter().find(|t| t.name == "declaration") else {
            return;
        };
        assert_eq!(
            declaration.terms,
            [
                "x0k:fact/fold-rule",
                "x0k:fact/indexed",
                "x0kdecl:VocabularySet",
                "x0kdecl:vocabulary-set/member",
                "x0kdecl:vocabulary-set/read-set-shape",
                "x0kdecl:vocabulary-set/read-set-type",
            ],
        );
        assert_eq!(declaration.imports, ["https://0k.computer/ontology/core"]);
        // The annotation properties reach neither table: they are not
        // classes, and each relates a term to a rule rather than an
        // individual to another individual. `TERMS` is the only view that
        // holds them.
        for annotation in ["x0k:fact/fold-rule", "x0k:fact/indexed"] {
            assert!(!declaration.classes.iter().any(|class| class.uri == annotation));
            assert!(!declaration.object_properties.iter().any(|property| property.uri == annotation));
        }
    }

    #[test]
    fn proposal_spellings_are_pinned() {
        // Three subsystems' producers write these thirty-three and one fold
        // reads them (`x0k:implementation/ontology/proposal`), so a renamed
        // field is a wire change even when every caller still compiles. Read
        // off `TERMS`, not `proposal::terms::*`, so a publication compiling a
        // subset still builds; twenty-five are datatype properties and reach
        // neither `CLASSES` nor `OBJECT_PROPERTIES`. `SETTLER` and
        // `AUTHORITY` are deliberately absent: a disposition borrows them
        // from `settlement` rather than declaring its own. The `outcome-*`
        // terms are an execution outcome's, the host's advisory report of
        // how an admitted call ended, which only triage's claims set reads.
        let Some(proposal) = MODULE_TABLES.iter().find(|t| t.name == "proposal") else {
            return;
        };
        assert_eq!(
            proposal.terms,
            [
                "x0kproposal:action-args",
                "x0kproposal:action-verb",
                "x0kproposal:confidence",
                "x0kproposal:Disposition",
                "x0kproposal:disposition-at",
                "x0kproposal:disposition-kind",
                "x0kproposal:disposition-policy",
                "x0kproposal:disposition-proposal",
                "x0kproposal:disposition-reason",
                "x0kproposal:disposition-seq",
                "x0kproposal:disposition-until",
                "x0kproposal:evidence",
                "x0kproposal:ExecutionOutcome",
                "x0kproposal:kind",
                "x0kproposal:needs",
                "x0kproposal:outcome-at",
                "x0kproposal:outcome-authority",
                "x0kproposal:outcome-detail",
                "x0kproposal:outcome-kind",
                "x0kproposal:outcome-lane",
                "x0kproposal:outcome-proposal",
                "x0kproposal:outcome-receipt",
                "x0kproposal:outcome-seq",
                "x0kproposal:outcome-writes",
                "x0kproposal:Proposal",
                "x0kproposal:proposed-at",
                "x0kproposal:proposer",
                "x0kproposal:provenance-seq",
                "x0kproposal:provenance-session",
                "x0kproposal:reported-by",
                "x0kproposal:source",
                "x0kproposal:statement",
                "x0kproposal:what-becomes-possible",
                "x0kproposal:why-it-matters",
                "x0kproposal:why-now",
            ],
        );
        assert_eq!(proposal.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn entry_spellings_are_pinned() {
        // Capture is the one place a producer touches the fact plane without
        // saying anything about meaning, and these six are the whole shape
        // (`x0k:implementation/ontology/entry-vocab`). A cell's Gallowglass fold
        // spells four of them as literals, so a rename here is a wire change
        // that no Rust build would catch. Read off `TERMS`, not
        // `entry::terms::*`, so a publication compiling a subset still
        // builds; `echoed-record` is the module's one object property and
        // the four capture values reach neither `CLASSES` nor
        // `OBJECT_PROPERTIES`.
        let Some(entry) = MODULE_TABLES.iter().find(|t| t.name == "entry") else {
            return;
        };
        assert_eq!(
            entry.terms,
            [
                "x0kentry:captured-at",
                "x0kentry:context",
                "x0kentry:echoed-record",
                "x0kentry:Entry",
                "x0kentry:producer",
                "x0kentry:words",
            ],
        );
        assert_eq!(entry.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn claim_spellings_are_pinned() {
        // A claim is a bid written in one claimant's own subspace and read by
        // a fold that never met the claimant
        // (`x0k:implementation/ontology/entry-vocab`), so these nine are
        // exactly the agreement that lets the two meet. Read off `TERMS`, not
        // `claim::terms::*`, so a publication compiling a subset still
        // builds; four are datatype properties and reach neither `CLASSES`
        // nor `OBJECT_PROPERTIES`.
        let Some(claim) = MODULE_TABLES.iter().find(|t| t.name == "claim") else {
            return;
        };
        assert_eq!(
            claim.terms,
            [
                "x0kclaim:Claim",
                "x0kclaim:claimant",
                "x0kclaim:confidence",
                "x0kclaim:corrects",
                "x0kclaim:entry",
                "x0kclaim:kind",
                "x0kclaim:occasion",
                "x0kclaim:polarity",
                "x0kclaim:reason",
            ],
        );
        assert_eq!(claim.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn routing_record_spellings_are_pinned() {
        // The record is the address feedback aims at, so a renamed predicate
        // does not break a build, it detaches every correction from what it
        // corrects (`x0k:implementation/ontology/entry-vocab`). Eleven terms
        // here: nine from that chapter, and `product` and `product-members`,
        // registered into the region by
        // `x0k:implementation/ontology/register-settled-product` (the settled
        // product and its exact member set). `x0krecord:settlement` is the
        // twelfth in this namespace and belongs to `settlement`, which
        // declares it and imports this module for its domain. Read off
        // `TERMS`, not `routing_record::terms::*`, so a publication compiling
        // a subset still builds.
        let Some(record) = MODULE_TABLES.iter().find(|t| t.name == "routing-record") else {
            return;
        };
        assert_eq!(
            record.terms,
            [
                "x0krecord:claim",
                "x0krecord:corrected-by",
                "x0krecord:cut",
                "x0krecord:entry",
                "x0krecord:policy",
                "x0krecord:product",
                "x0krecord:product-members",
                "x0krecord:reason",
                "x0krecord:RoutingRecord",
                "x0krecord:rule-version",
                "x0krecord:verdict",
            ],
        );
        assert_eq!(record.imports, ["https://0k.computer/ontology/core"]);
        assert!(
            !record.terms.contains(&"x0krecord:settlement"),
            "x0krecord:settlement is declared by `settlement`, not by the namespace's owner"
        );
    }

    #[test]
    fn settlement_spellings_are_pinned() {
        // The owner's answer and the attribution any durable settlement
        // carries (`x0k:implementation/ontology/settlement`). Two Gallowglass
        // folds and one Rust store write these at each other, so a rename is
        // a wire change that compiles. Read off `TERMS`, not
        // `settlement::terms::*`, so a publication compiling a subset still
        // builds.
        //
        // `x0krecord:settlement` is here rather than in `routing-record`
        // because `rdfs:isDefinedBy` places a term and the shape of its URI
        // does not. It is why this is the only module of the five to import
        // anything past `core`: its `rdfs:domain` is a `routing-record`
        // class, and §3's closure check refuses a domain reference a module
        // does not transitively import — which also guarantees no build ships
        // this term without the namespace that compacts it.
        let Some(settlement) = MODULE_TABLES.iter().find(|t| t.name == "settlement") else {
            return;
        };
        assert_eq!(
            settlement.terms,
            [
                "x0ksettle:at",
                "x0ksettle:authority",
                "x0ksettle:detail",
                "x0ksettle:entry",
                "x0ksettle:grant",
                "x0ksettle:kind",
                "x0ksettle:outcome",
                "x0ksettle:OwnerSettlement",
                "x0ksettle:seq",
                // `TERMS` is in constant-name order, not URI order, so the
                // crosser lands between `SEQ` and `SETTLER` rather than at
                // the front.
                "x0krecord:settlement",
                "x0ksettle:settler",
            ],
        );
        assert_eq!(
            settlement.imports,
            [
                "https://0k.computer/ontology/core",
                "https://0k.computer/ontology/routing-record",
            ],
        );
    }

    #[test]
    fn routing_policy_spellings_are_pinned() {
        // A policy activates autonomously and is read by a fold that never
        // met the learner (`x0k:implementation/ontology/settlement`), so
        // these five are the whole parameter surface of the settle-or-queue
        // rule. Read off `TERMS`, not `routing_policy::terms::*`, so a
        // publication compiling a subset still builds; three are datatype
        // properties and reach neither `CLASSES` nor `OBJECT_PROPERTIES`.
        let Some(policy) = MODULE_TABLES.iter().find(|t| t.name == "routing-policy") else {
            return;
        };
        assert_eq!(
            policy.terms,
            [
                "x0kpolicy:axis",
                "x0kpolicy:evidence",
                "x0kpolicy:over",
                "x0kpolicy:Policy",
                "x0kpolicy:under",
            ],
        );
        assert_eq!(policy.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn roster_spellings_are_pinned() {
        // The roster is in the settlement fold's read set, and the pending
        // verdict is computed against it
        // (`x0k:implementation/ontology/roster`): a host states these nine,
        // a fold reads them, and the two never meet. Read off `TERMS`, not
        // `roster::terms::*`, so a publication compiling a subset still
        // builds; eight are datatype properties or the class and only
        // `x0kroster:claimant` reaches `OBJECT_PROPERTIES`.
        let Some(roster) = MODULE_TABLES.iter().find(|t| t.name == "roster") else {
            return;
        };
        assert_eq!(
            roster.terms,
            [
                "x0kroster:brief",
                "x0kroster:claimant",
                "x0kroster:ClaimantDeclaration",
                "x0kroster:horizon",
                "x0kroster:kind",
                "x0kroster:polarity",
                "x0kroster:product",
                "x0kroster:product-descriptor",
                "x0kroster:version",
            ],
        );
        assert_eq!(roster.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn claim_inference_spellings_are_pinned() {
        // A host writes an attempt's facts and the caller's declared read
        // wakes on them (`x0k:implementation/ontology/claim-inference`);
        // neither side calls the other, so these fifteen spellings are the
        // whole agreement. Read off `TERMS` for the same reason the roster
        // is: a publication compiling a subset still builds.
        let Some(inference) = MODULE_TABLES.iter().find(|t| t.name == "claim-inference") else {
            return;
        };
        assert_eq!(
            inference.terms,
            [
                "x0kinfer:attempt",
                "x0kinfer:batch",
                "x0kinfer:caller",
                "x0kinfer:cancelled",
                "x0kinfer:claim",
                "x0kinfer:contract-pin",
                "x0kinfer:input-cut",
                "x0kinfer:Invocation",
                "x0kinfer:method-pin",
                "x0kinfer:obligation",
                "x0kinfer:outcome",
                "x0kinfer:published",
                "x0kinfer:result",
                "x0kinfer:state",
                "x0kinfer:subject",
            ],
        );
        assert_eq!(inference.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn session_arrival_spellings_are_pinned() {
        // A settling steer or launch claim proposes these
        // (`x0k:implementation/ontology/session-arrival`) and a delivering
        // operation in another process writes the rest, so the nine
        // spellings are the whole agreement between a reading and the
        // session it is about. Read off `TERMS`, not
        // `session_arrival::terms::*`, so a publication compiling a subset
        // still builds; two are classes and only `x0karrival:session` and
        // `x0karrival:launched-session` reach `OBJECT_PROPERTIES`.
        let Some(arrival) = MODULE_TABLES.iter().find(|t| t.name == "session-arrival") else {
            return;
        };
        assert_eq!(
            arrival.terms,
            [
                "x0karrival:content",
                "x0karrival:delivered-at",
                "x0karrival:goal",
                "x0karrival:InputArrival",
                "x0karrival:launched-session",
                "x0karrival:method",
                "x0karrival:session",
                "x0karrival:SessionLaunch",
                "x0karrival:tempo",
            ],
        );
        assert_eq!(arrival.imports, ["https://0k.computer/ontology/core"]);
    }

    #[test]
    fn role_expansion_table_is_the_fold() {
        // `ROLE_EXPANSION` is what a host hands a Gallowglass view; it must
        // be the concept-fact fold's answer, compacted, and nothing else.
        let model = crate::concept_facts::OntologyModel::shipped();
        let folded = model.role_expansion().expect("the shipped vocabulary expands");
        let compact = |iri: &str| model.compact(iri).unwrap_or_else(|| iri.to_string());
        let expected: Vec<(String, Vec<String>)> = folded.roles().map(|(role, predicates)| {
            let mut members: Vec<String> = predicates.iter().map(|predicate| compact(predicate)).collect();
            members.sort();
            (compact(role), members)
        }).collect();
        let emitted: Vec<(String, Vec<String>)> = ROLE_EXPANSION.iter()
            .map(|(role, members)| (role.to_string(), members.iter().map(|member| member.to_string()).collect()))
            .collect();
        assert_eq!(emitted, expected);
    }

    #[test]
    fn development_spellings_are_pinned() {
        // The repository-governance vocabulary
        // (`x0k:implementation/ontology/development`): what the gate and the
        // guard reason about while work lands, apart from what the system is.
        // tools/ci, the guard and the known-reds list read these words, so a
        // rename is a change to every one of them. The module imports only
        // `core` and no module imports it, so nothing the system runs on
        // depends on how a repository is governed. What names a record's
        // identity (a quarantined crate's path, a scaffold's intent and file,
        // a known red's package and test) is first-writer-wins; what is
        // revised in place (a reason, the intent a red is filed under, the evidence) is
        // last-writer-wins.
        if !shipped("development") {
            return;
        }
        const DEVELOPMENT: &str = "https://0k.computer/ontology/development";
        let development = MODULE_TABLES.iter().find(|t| t.name == "development")
            .expect("the development module is compiled");
        assert_eq!(
            development.terms,
            [
                "x0kdev:cratePath",
                "x0kdev:endsWith",
                "x0kdev:evidence",
                "x0kdev:exit",
                "x0kdev:filedUnder",
                "x0kdev:KnownRed",
                "x0kdev:Landing",
                "x0kdev:markedIn",
                "x0kdev:package",
                "x0kdev:Quarantine",
                "x0kdev:reason",
                "x0kdev:redKind",
                "x0kdev:replacedBy",
                "x0kdev:Scaffold",
                "x0kdev:test",
                "x0kdev:until",
                "x0kdev:why",
            ],
        );
        // A ratchet is a mechanism, a Concept and not a class, so it is no
        // table term; its kind is the fact that says so.
        let ratchet_kind = bootstrap_concept_facts().into_iter().find(|fact| {
            fact.entity == format!("{DEVELOPMENT}#Ratchet")
                && fact.predicate == "https://0k.computer/ontology#termKind"
        }).map(|fact| fact.value);
        assert_eq!(
            ratchet_kind,
            Some(concept_facts::OntologyValue::Entity("https://0k.computer/ontology#kind/mechanism".into())),
        );
        assert_eq!(development.imports, ["https://0k.computer/ontology/core"]);
        for module in MODULE_TABLES {
            assert!(!module.imports.contains(&DEVELOPMENT), "{} imports development", module.name);
        }
        let rule_of = |name: &str| {
            bootstrap_concept_facts().into_iter().find(|fact| {
                fact.entity == format!("{DEVELOPMENT}#{name}")
                    && fact.predicate == "https://0k.computer/ontology#fact/fold-rule"
            }).map(|fact| fact.value)
        };
        let text = |rule: &str| Some(concept_facts::OntologyValue::Text(rule.into()));
        for name in ["cratePath", "until", "markedIn", "package", "test"] {
            assert_eq!(rule_of(name), text("first-writer-wins"), "{name}");
        }
        for name in ["reason", "replacedBy", "exit", "endsWith", "why", "redKind", "filedUnder", "evidence"] {
            assert_eq!(rule_of(name), text("last-writer-wins"), "{name}");
        }
    }

    #[test]
    fn house_rules_spellings_are_pinned() {
        // The house-rules vocabulary (`x0k:implementation/ontology/house-rules`):
        // a rules document scoped to a context or a person, and its
        // versions, each stated once. A judgment's question set names a
        // version by these words and a fold reads `current` to find the one
        // in force, so a rename is a wire change. `current` is the only
        // term that folds last-writer-wins — that fold on the declaring
        // writer's chain order is what "the latest version" means — and
        // every word of a version is first-writer-wins, because a version
        // is never edited, only followed.
        let Some(rules) = MODULE_TABLES.iter().find(|t| t.name == "house-rules") else {
            return;
        };
        assert_eq!(
            rules.terms,
            [
                "x0khouse:current",
                "x0khouse:of",
                "x0khouse:Rules",
                "x0khouse:RulesVersion",
                "x0khouse:scope",
                "x0khouse:text",
                "x0khouse:version",
            ],
        );
        assert_eq!(rules.imports, ["https://0k.computer/ontology/core"]);
        let rule_of = |name: &str| {
            bootstrap_concept_facts().into_iter().find(|fact| {
                fact.entity == format!("https://0k.computer/ontology/house-rules#{name}")
                    && fact.predicate == "https://0k.computer/ontology#fact/fold-rule"
            }).map(|fact| fact.value)
        };
        let text = |rule: &str| Some(concept_facts::OntologyValue::Text(rule.into()));
        assert_eq!(rule_of("current"), text("last-writer-wins"));
        for name in ["scope", "of", "version", "text"] {
            assert_eq!(rule_of(name), text("first-writer-wins"), "{name}");
        }
    }

    #[test]
    fn thoughthook_spellings_are_pinned() {
        // A capture's only channel out is these ten predicates
        // (`x0k:implementation/ontology/thoughthook`): the cell addresses no
        // consumer, so a reader joins the record by writing the same names
        // against the same entity and by nothing else, and a rename is a wire
        // change that leaves every local caller compiling. Read off `TERMS`,
        // not `thoughthook::terms::*`, so a publication compiling a subset
        // still builds; eight of the ten are datatype properties and reach
        // neither `CLASSES` nor `OBJECT_PROPERTIES`.
        let Some(thoughthook) = MODULE_TABLES.iter().find(|t| t.name == "thoughthook") else {
            return;
        };
        assert_eq!(
            thoughthook.terms,
            [
                "x0kthought:captured-at",
                "x0kthought:description",
                "x0kthought:icon-recipe",
                "x0kthought:parent",
                "x0kthought:short-name",
                "x0kthought:source",
                "x0kthought:status",
                "x0kthought:text",
                "x0kthought:Thoughthook",
                "x0kthought:title",
            ],
        );
        assert_eq!(thoughthook.imports, ["https://0k.computer/ontology/core"]);
    }

    /// "Refining never costs you the words you used" is carried by the fold
    /// rules, not by the prose around them: the captured half of the record
    /// is first-writer-wins, so racing appends keep the first words, and the
    /// refined half is last-writer-wins, so refining overwrites the
    /// refinement and never the text (`x0k:design/thoughthook-cell`). A
    /// reader that folds these facts has only the rules to go on, so a rule
    /// flipping is the promise breaking.
    #[test]
    fn the_capture_promise_is_a_fold_rule() {
        if !shipped("thoughthook") {
            return;
        }
        let model = concept_facts::OntologyModel::shipped();
        let fold_rule = format!("{}fact/fold-rule", concept_facts::X0K_NS);
        let rule = |local: &str| -> Option<String> {
            let full = format!("https://0k.computer/ontology/thoughthook#{local}");
            model
                .facts()
                .iter()
                .find(|fact| fact.entity == full && fact.predicate == fold_rule)
                .and_then(|fact| match &fact.value {
                    concept_facts::OntologyValue::Text(value) => Some(value.clone()),
                    concept_facts::OntologyValue::Entity(_) => None,
                })
        };

        // What the catch states, and nothing after it may restate.
        for captured in ["text", "source", "captured-at", "parent"] {
            assert_eq!(
                rule(captured).as_deref(),
                Some("first-writer-wins"),
                "{captured} must keep what the catch said",
            );
        }
        // What a later act is free to replace — including the status, whose
        // retraction is the one thing composting writes.
        for refined in ["title", "description", "short-name", "icon-recipe", "status"] {
            assert_eq!(
                rule(refined).as_deref(),
                Some("last-writer-wins"),
                "{refined} must be replaceable",
            );
        }
    }

    /// Capture never interprets. What a caught thought IMPLIES — a size, a
    /// priority, a season — is a shaping tool's to decide, and that boundary
    /// is what keeps the gesture two seconds long
    /// (`x0k:design/thoughthook-cell`). The vocabulary is where it would
    /// erode first: a predicate arriving costs nobody a compile, and a
    /// capture face would then have a field to fill. So the check is on
    /// absence, and the module file is what it reads.
    #[test]
    fn capture_declares_no_interpretation() {
        let Some(thoughthook) = MODULE_TABLES.iter().find(|t| t.name == "thoughthook") else {
            return;
        };
        for interpretation in ["appetite", "priority", "size", "season", "intent", "rank"] {
            assert!(
                !thoughthook.terms.iter().any(|term| term.contains(interpretation)),
                "a capture must not be able to state {interpretation}: {:?}",
                thoughthook.terms,
            );
        }
    }


    /// Worth enters only by an operator's act, and a correction only ever
    /// speaks of a neighbour. Both are enforced by what the vocabulary does
    /// NOT contain, so the check is on absence and the module file is what
    /// it reads — `prioritization-mechanism` §8 would be circumvented by a
    /// predicate arriving, not by one changing.
    #[test]
    fn the_ordering_asymmetry_is_structural() {
        if !shipped("ordering") {
            return;
        }
        let model = concept_facts::OntologyModel::shipped();
        let in_domain = |class: &str| -> Vec<String> {
            let full = format!("https://0k.computer/ontology/ordering#{class}");
            model
                .facts()
                .iter()
                .filter(|fact| {
                    fact.predicate == concept_facts::RDFS_DOMAIN
                        && fact.value == concept_facts::OntologyValue::Entity(full.clone())
                })
                .filter_map(|fact| model.compact(&fact.entity))
                .collect()
        };

        let detection = in_domain("Detection");
        assert!(!detection.is_empty(), "the module shipped no Detection predicates");
        assert!(
            !detection.iter().any(|uri| uri.contains("worth")
                || uri.contains("value")
                || uri.contains("anchor")),
            "a detection must not be able to state worth: {detection:?}"
        );

        let correction = in_domain("Correction");
        assert!(!correction.is_empty(), "the module shipped no Correction predicates");
        assert!(
            !correction.iter().any(|uri| uri.contains("rank")
                || uri.contains("position")
                || uri.contains("index")),
            "a correction must place against a neighbour, never at a position: {correction:?}"
        );
    }
}
```

## The file

<a name="chunk-root"></a><sub>[`src/lib.rs`](../../crates/x0k-ontology/src/lib.rs) · `#root` · assembles [module-doc](#chunk-module-doc) · [modules](#chunk-modules) · [shipped](#chunk-shipped) · [lookups](#chunk-lookups) · [tests](#chunk-tests)</sub>

```rust {#root}
<<module-doc>>

<<modules>>

<<shipped>>

<<lookups>>

<<tests>>
```

`build.rs` runs before this crate exists, so it cannot depend on it: it
pulls `src/concept_facts.rs` in by path and folds the module set itself.
That is its own chapter — [`module-bootstrap.md`](module-bootstrap.md).
