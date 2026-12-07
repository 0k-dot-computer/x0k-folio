
# The repository projector: a region, made buildable

```turtle folio:document
implementation:tangle\/region-repo a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The projector behind this repository: crates vendored, literate documents carried beside the code they generate, licensing applied at the boundary, and guards that refuse a projection which would leak an unpublished dependency." ;
    x0k:concerns "tangle", "publication", "projection", "repository", "licensing", "provenance" ;
    x0k:cites design:author-and-publish-the-same-surface,
        implementation:tangle\/publishing,
        implementation:tangle\/receiving,
        implementation:tangle\/collection,
        implementation:tangle\/pipeline,
        implementation:folio\/colophon ;
    x0k:implements design:publish-a-region-as-a-repository ;
    folio:tangleCrate "crates/x0k-tangle" ;
    folio:tangleRoot "src/region_repo.rs" .
```

A publication names a region of the graph. This chapter turns that
region into a **git repository** that anyone can clone
and build with plain `cargo` — the published crates' source, the
literate documents that produce the generated half of it, a workspace
manifest, the license bodies, a README tangled from the publication
document itself, and a CI script that proves the committed code is
what the documents tangle to. The design commitment
it implements is one sentence: *the repository is the region, made
buildable*. Nothing in the output is tended beside the corpus; every
run regenerates the whole tree from the publication doc and the crates
it names, so the public repository cannot drift from the region it came
from.

Four decisions shape everything below. The projection is **guarded**:
before a byte is written, every published crate must be `public`-tier
and every path dependency must resolve inside the publication or be
severed behind a feature flag — the disclosure boundary from the design,
enforced as a property of the output. The projection is **re-entrant**:
an output directory that already holds a projection is projected *into*,
keeping its history and the paths the publication declares as overlay,
so repeated publishes append to one public history. And **licensing is
part of the act of publishing**: the source tree stays proprietary, the
publication doc's `x0k:license` field says what the projection is released
under, and the projector refuses to invent one. And **the README is an
authored artifact, not a template**: the publication document carries
a tangle configuration whose output is the projected repository's
`README.md`, and the projector tangles it with the projection
directory as the workspace — the public face of the repository is
written in the corpus, per publication, and carries the same
`@generated` header as every other projection. Its **contents page is
not authored**: the chunk carries a marker naming the concepts the book
is organized into, and the projector writes every shipped document there
under the group that claims it, each described by the `x0k:summary` its own
header declares. Membership is exhaustive, so a chapter added to the
corpus cannot go unlisted in the public face. Nor is what the
repository **affords** authored: the same page opens with one row per
affordance the publication publishes, drawn from the extracted
declaration and the signifiers that point at it, so the table cannot
show a face nobody declared or a chapter the repository does not ship.
Nor is an affordance's **status**: a row reads `proven`, `declared` or
`claimed` from what the record holds — a chunk that tangles a test and
says `proves=` it, run green in the projected workspace; a signifier
and no proof; or neither — and no document types it. And each chapter
group says what it *rests on*: the concept pages its chapters
`presuppose`, which a publication ships as named documents like any
other.

The carried example is the publication that publishes this very crate,
`decisions/publications/x0k-folio.md`: three crates
(`x0k-folio`, `x0k-syntax`, `x0k-tangle`), three publish-excluded
parts (`x0k-types` and `x0k-surface-build`, severed behind features;
`x0k-ontology`, whose vocabulary is the private ontology and which
nothing shipped uses), an overlay of `CONTRIBUTING.md`, `license: MIT`
with a `x0k:copyright` holder, and a `## README` section holding the
markdown chunk its `tangle: root: README.md` projects. It also
carries the projector's one genuinely circular constraint: the tangler
that regenerates the bundle's code *is a crate in the bundle*, so a
fresh clone has no `x0k-tangle` until it builds one. Committing both the
literate `.md` sources and their tangled `@generated` output is what
breaks that bootstrap circle, and the projected `tools/ci` is what keeps
the two from drifting apart afterwards.

<a name="chunk-module-doc"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#module-doc`</sub>

```rust {#module-doc}
//! Repository projection — the git-repo Surface for a Publication.
//!
//! This backend projects a publication region into a
//! standalone, buildable repository: the published crates' source (both
//! `@generated` and hand-written), the literate documents that back the
//! generated code, a standalone workspace manifest, the license bodies for
//! the publication's declared license (the `x0k:license` field of the
//! publication doc is authoritative — licensing is part of the act of
//! publishing; the source tree stays proprietary), a README tangled from the
//! publication doc's own tangle configuration (the projection dir is the tangle
//! workspace, so `root: README.md` lands at the repo root; chunks routed to
//! declared `x0k:overlay` paths write those files once, and the README's
//! `<!-- x0k:contents -->` marker is replaced by the generated contents
//! page, grouped by the concepts that marker names and opening with one
//! row per affordance declaration the publication publishes, drawn from
//! the extracted record, the icons its rows show under `affordances/`), a committed
//! `Cargo.lock`, a forge-agnostic `tools/ci` that re-tangles and diffs
//! against the committed generated files, and `tools/mkdocs_folio.py`, the
//! hook a MkDocs site enables to show folio's fenced blocks as code. It realizes
//! `x0k:design/publish-a-region-as-a-repository`.
//!
//! Membership is **crate-granular**: the publication's `publishes` edges name
//! `x0k:software-module/<crate>` members. `excludes` names publish-flagged parts
//! held back (the publishing-flag severances); the projector enforces that an
//! excluded crate is reachable only through an optional, feature-gated
//! dependency — a hard dependency on an excluded crate fails the projection.
//! `excludes` may also hold back a single literate document
//! (`x0k:implementation/<area>/<stem>`): a feature can sever a dependency but
//! not keep a feature-gated module's source out of the tarball, so the
//! chapters behind a default-off feature are excluded by id and their
//! `@generated` outputs are dropped with them.
//! A vendored `@generated` file whose source document is outside the
//! projection's literate set is dropped and recorded, never shipped.
//!
//! `publishes` may also name **vocabulary modules** (`x0k:ontology-module/<name>`,
//! `x0k:architecture/ontology-modules` §6): the projector carries exactly
//! those `ontology/modules/<name>.ttl` files, refuses a selection whose
//! `owl:imports` closure is not inside it, refuses a module file carrying
//! an instance fact, and stamps each shipped module's `owl:versionIRI`
//! with the publication's version. When the vocabulary crate itself is
//! published the modules travel inside its package
//! (`x0k-ontology/ontology/modules/`) so `cargo package` can build the
//! tarball; otherwise they stay at the projection root. One copy either
//! way; `modules_rel_dir` below decides which, and `PROVENANCE.json`
//! records the answer.
//!
//! `publishes` may also name a **decision document**, whole or by section
//! (`x0k:design/<stem>#<heading-path>`), which is how an affordance's
//! declaration reaches the audience as data. What a publication affords is
//! derived from the modules it publishes, never claimed, so the projector
//! holds the closure rule of
//! `x0k:architecture/publication-is-the-shipping-unit` §7: every module a
//! published declaration names under `enabledBy` is published, or excluded —
//! a declaration naming a module the audience will not have is refused.
//!
//! A publication may declare `x0k:prebuilt` — target triples, and optionally an
//! npm wrapper or a shell installer — and the projection then also carries a
//! release lane: a
//! forge-agnostic `tools/release-artifacts` that packages the entry-point
//! binaries for one target, a `.github/workflows/release.yml` that runs it per
//! declared target on a tag under SLSA build provenance, and an `npm/` package
//! whose `postinstall` fetches the matching asset and refuses to install it
//! unless it matches a digest pinned into the package at publish time (and,
//! where `gh` is present, its build attestation) — so `npx` reaches the tool
//! with no Rust toolchain and nothing unverified is ever executed. The
//! installer is the same logic in POSIX `sh`: an `install.sh` the release
//! attaches beside the archives it installs, checked against the release's
//! `SHA256SUMS`, for a reader with no Node either. Every release also
//! carries its source closure — `tools/release-vendor` packages the committed
//! tree with every crate its lockfile resolves, git dependencies included, as
//! one asset the sums and the attestation cover — so a rebuild needs no
//! network. The lane is
//! inert for a publication that declares none, and it never enters `tools/ci`:
//! it is a distribution lane, not a build dependency.
//!
//! The projector emits a `PROVENANCE.json` (the inbound-contribution seam) and
//! refuses to disclose anything above `public` access tier.
```

<a name="chunk-uses"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#uses`</sub>

```rust {#uses}
use anyhow::{anyhow, bail, Context, Result};
use std::collections::{BTreeMap, BTreeSet, HashSet};
use std::fmt;
use std::path::{Path, PathBuf};
use std::sync::Arc;

use serde::Deserialize;

use x0k_folio::colophon::{
    host_frontmatter, is_marker, parse_envelope, predeclared_prefixes, render_document,
    strip_header, Colophon, DocType, XSD_STRING, BODY_FORMAT_MARKDOWN,
};
use x0k_folio::transclusion::extract_section;
use x0k_folio::{EntityId, InlineEntity, ICON_CLASS};
use x0k_icon::{emit, Accepted, Label, Palette, RoleBinding};

use crate::faces::{check_section, colophon_palette, header_json, icon_svg, proving_chunks};
use crate::parser::parse_document;
use crate::pipeline::PipelineRegistry;
use crate::pipeline_runner::{content_hash, tangle_document, TangleSidecar};
use crate::collection::{documents_declaring, CorpusLayout, Vocabulary};
use crate::region_gfm::{
    relative_link, weave_affordance_section, AffordanceEvidence, ChapterLinks,
    ProofEvidence,
};

mod affordance_links;
mod crate_layout;
mod dependency_closure;
mod projected_links;
mod release_workflow;
use affordance_links::expand_affordance_links;
use crate_layout::{dir_of, manifest_targets, normalized_relative, organized_path};
use dependency_closure::{manifest_access, manifest_package_str, path_deps, released_crates};
pub(crate) use dependency_closure::released_crates_of;
use projected_links::{organized_link, organized_markdown, Reach};
use release_workflow::{NPM_PUBLISH_JOB, RELEASE_WORKFLOW};
pub(crate) use projected_links::dead_links;
#[cfg(test)]
use affordance_links::{affordance_description, render_affordance_links};
#[cfg(test)]
use projected_links::organized_srcset;
```

Members are named by `x0k:software-module/<crate>` URIs for crates and
`x0k:ontology-module/<name>` URIs for vocabulary modules; a module URI
resolves to the module IRI `https://0k.computer/ontology/<name>` and the
tree file `ontology/modules/<name>.ttl`. `excludes` alone may also name
`x0k:implementation/<area>/<stem>` — a single literate document held
back, which is the third grain the severances need. `publishes` alone
may also name a *document*, whole or by section, by its id in any
namespace the vocabulary declares —
see [Documents the publication names](#documents-the-publication-names). Nothing here says how the
projected repository is built — its toolchain, its floor, the Git
sources it admits, its supply-chain policy, the marks its rows show:
those are the publication's to state, and
[the publication's build policy](#the-publications-build-policy) reads
them.

<a name="chunk-constants"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#constants`</sub>

```rust {#constants}
const SOFTWARE_MODULE_PREFIX: &str = "x0k:software-module/";
const ONTOLOGY_MODULE_PREFIX: &str = "x0k:ontology-module/";
/// A literate document, by the id its own header declares. Only
/// `excludes` may name one — see [`member_names`].
const IMPLEMENTATION_DOC_PREFIX: &str = "x0k:implementation/";
/// A vocabulary module's IRI is this base plus its name; its file in the
/// tree is `ontology/modules/<name>.ttl` (`x0k:architecture/ontology-modules` §4).
const MODULE_IRI_BASE: &str = "https://0k.computer/ontology/";
const MODULES_DIR: &str = "ontology/modules";

/// A module's shapes travel with it (`x0k:architecture/vocabulary-shapes`
/// §5), so this directory is projected alongside `MODULES_DIR` for exactly
/// the selected modules and is never selected from separately.
const SHAPES_DIR: &str = "ontology/shapes";
/// The crate that compiles the module files. When a publication ships it, the
/// modules travel *inside* the package — see [`modules_rel_dir`].
const ONTOLOGY_CRATE: &str = "x0k-ontology";
/// The predicates the module-file reader looks at, as N-Triples tokens.
const RDF_TYPE: &str = "<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>";
const RDFS_COMMENT: &str = "<http://www.w3.org/2000/01/rdf-schema#comment>";
const OWL_ONTOLOGY: &str = "<http://www.w3.org/2002/07/owl#Ontology>";
const OWL_IMPORTS: &str = "<http://www.w3.org/2002/07/owl#imports>";
const OWL_VERSION_IRI: &str = "<http://www.w3.org/2002/07/owl#versionIRI>";
/// Any triple under this namespace is an instance fact, and a module file
/// never carries one (ADR §3).
const INSTANCE_NAMESPACE: &str = "<https://0k.computer/instance/";
/// Trailing comment on a feature severed because a dependency beneath it
/// is not published. Enabling it genuinely cannot build.
const SEVERED_FEATURE_NOTE: &str =
    "# severed in this publication: its dependency is not published; enabling it does not build";

/// Trailing comment on a feature the publication severed BY DECLARATION.
///
/// A second note because the first one's claim is false here. A declared
/// severance may gate only code, with every dependency beneath it
/// published — the source ships and compiles, and the publication is
/// saying it does not support the feature, not that the feature is broken.
/// Reusing the derived note would put a false sentence in a manifest the
/// audience reads (`publication-is-the-shipping-unit` §9, "Two acts").
const DECLARED_SEVERANCE_NOTE: &str =
    "# severed in this publication: not supported here; the crate declares it, this publication does not enable it";
```

## Contract

The options are deliberately few. `license` is `None` by default so the
publication doc is the carrier; `allow_dirty` is the one escape hatch
past the guards, for inspecting a projection that is not yet clean; the
`.github/workflows/` wrappers are optional because the CI contract is
two forge-agnostic scripts, and a caller targeting another forge skips
the wrappers entirely.

<a name="chunk-options"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#options`</sub>

```rust {#options}
/// Options controlling a repository projection.
#[derive(Debug, Clone)]
pub struct RepoProjectOptions {
    /// Explicit SPDX license override. `None` (the default) means the license
    /// comes from the publication doc's `x0k:license` header field — the
    /// manifest is authoritative, per "licensing is part of the act of
    /// publishing". `Some` is a deliberate caller override. The projector
    /// never invents a license and never silently relicenses: with neither
    /// carrier present the projection refuses.
    pub license: Option<String>,
    /// `git init` + initial commit in the output dir (outside the monorepo).
    pub git_init: bool,
    /// Bypass the leak / closure / publish-exclusion guards. Escape hatch only.
    pub allow_dirty: bool,
    /// Emit the `.github/workflows/` thin wrappers. The forge-agnostic
    /// contract is `tools/ci` + `tools/x0k-guard-generated`; the workflows
    /// only call those scripts, and callers targeting another forge skip
    /// them entirely.
    pub emit_github: bool,
}

impl Default for RepoProjectOptions {
    fn default() -> Self {
        Self {
            license: None,
            git_init: true,
            allow_dirty: false,
            emit_github: true,
        }
    }
}
```

The report is what the CLI prints and what
[`publishing.md`](publishing.md) carries forward. Two revisions travel
in it: `corpus_rev` is the jj change id of the working copy — stable
across amendments, but naming a *mutable* change — and `corpus_commit`
is the immutable git commit id of the described parent (`@-`). The
receiver ([`receiving.md`](receiving.md)) reproduces its reference
projection from the second, precisely because the first can be amended
after the fact. When the run re-projects over an earlier projection,
the previous pair is read from that projection's `PROVENANCE.json` so
the new commit message can name the link it follows.

<a name="chunk-report"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#report`</sub>

```rust {#report}
/// Summary of a repository-projection run.
#[derive(Debug, Clone, Default)]
pub struct RepoProjectReport {
    pub output_dir: PathBuf,
    pub crates: Vec<String>,
    /// Each crate's directory before the relayout (`crate_layout::crate_dirs`).
    pub crate_dirs: BTreeMap<String, String>,
    pub excluded: Vec<String>,
    /// Crates a publication this one uses releases, each with the version
    /// this projection depends on. Not vendored: the registry serves them.
    pub released: BTreeMap<String, String>,
    pub literate_docs: Vec<PathBuf>,
    pub leak_violations: Vec<String>,
    pub closure_violations: Vec<String>,
    /// A git commit was made this run. False when `git_init` is off, and
    /// false when re-projecting into an existing repo changed nothing (no
    /// empty commits — history stays navigable by real change).
    pub committed: bool,
    /// The SPDX expression actually applied, and where it came from.
    pub license: String,
    pub license_source: LicenseSource,
    /// The corpus revision this projection was taken from (recorded in
    /// `PROVENANCE.json` and the commit message): the jj change id, which
    /// is stable across amendments but names a mutable commit.
    pub corpus_rev: String,
    /// The immutable git commit id of the described corpus commit the
    /// projection was taken from (`@-` in a jj workspace, `HEAD` in a git
    /// checkout). A receiver reproduces the reference projection from
    /// this, since a change id's content can be amended.
    pub corpus_commit: String,
    /// The `corpus_rev` of the projection previously in `output_dir`
    /// (from its `PROVENANCE.json`), when re-projecting over one.
    pub previous_corpus_rev: Option<String>,
    /// The `corpus_commit` of the previous projection, when it recorded one.
    pub previous_corpus_commit: Option<String>,
    /// Resolved `x0k:overlay` paths — projected-repo-relative paths the
    /// projector preserves exactly as found instead of regenerating.
    pub overlay: Vec<String>,
    /// Projected-repo-relative paths of `@generated` files that arrived
    /// with a vendored crate but whose source document is not in this
    /// projection's literate set — dropped from the tree (their document
    /// is outside the region) and recorded in `PROVENANCE.json`.
    pub dropped_generated: Vec<String>,
    /// Features this publication severed by declaration, as
    /// `<crate>#<feature>`. Recorded in `PROVENANCE.json`: a severed
    /// feature TRAVELS (unlike an exclusion), so a receiver reading the
    /// manifest finds it declared and empty and would otherwise have no
    /// way to tell a publication's choice from a crate's own default-off
    /// feature.
    pub severed: Vec<String>,
    /// The vocabulary modules the publication ships
    /// (`x0k:ontology-module/<name>` under `publishes`), in declaration
    /// order; each is written to `<modules_dir>/<name>.ttl`.
    pub modules: Vec<String>,
    /// The version stamped into every shipped module's `owl:versionIRI`
    /// and where it came from; `None` when no module ships.
    pub module_version: Option<(String, ModuleVersionSource)>,
    /// Literate documents held back by `excludes`
    /// (`x0k:implementation/<area>/<stem>`), in sorted order. Their
    /// `@generated` outputs are dropped with them, and appear in
    /// `dropped_generated`.
    pub excluded_docs: Vec<String>,
    /// Documents the publication named under `publishes`, as
    /// reference → projection-relative path. A reference carrying a
    /// `#anchor` projected one section; one without projected the whole
    /// document.
    pub documents: BTreeMap<String, String>,
    /// The projection-relative directory the shipped modules were written
    /// to — `x0k-ontology/ontology/modules` when the vocabulary crate is
    /// published, `ontology/modules` when it is not (`modules_rel_dir`).
    /// `None` when no module ships.
    pub modules_dir: Option<String>,
    /// The icons the contents page's rows and the affordance pages show
    /// — each affordance's own, the actor marks, the status and test
    /// marks — by stem → the projection-relative path of the light file,
    /// the dark twin beside it as `-dark.svg`. Empty when the publication
    /// names no affordance. Not in `PROVENANCE.json`'s `path_map`: an
    /// icon is read from its declaration and written bound, and an edit
    /// to the bound file has no corpus source to route back to.
    pub figures: BTreeMap<String, String>,
    /// Every proof test run this projection, by its id
    /// (`x0k:test/<crate>/<file>::<fn>`) → what it did — or, under
    /// [`Proofs::Recorded`], what the record replayed said it did. Recorded
    /// in `PROVENANCE.json` under `proofs`, because the README's status
    /// marks are claims the provenance should back. Empty when no
    /// published affordance names a proof, or when proofs were skipped.
    pub proofs: BTreeMap<String, ProofOutcome>,
    /// Whether the proofs were run at all — false under [`Proofs::Skip`],
    /// when every row reads at most `declared`, and under
    /// [`Proofs::Recorded`], when what the rows read was replayed.
    pub proofs_run: bool,
    /// Chunks that say `proves=` an affordance this publication does not
    /// publish (`<chapter id>#<chunk> proves <id>`). A note, not a
    /// refusal: the proof stays in its chapter, the audience just does
    /// not see the claim it backs.
    pub unpublished_proof_targets: Vec<String>,
    /// Concept pages a shipped chapter `presupposes` and the publication
    /// does not publish, once each. The *rests on* line prints these as
    /// plain text; this list is the wiki's writing queue.
    pub unpublished_concepts: Vec<String>,
    /// The prebuilt-binary distribution the publication declares
    /// (`x0k:prebuilt`) — the release tag its assets are cut at, the target
    /// triples, and the npm wrapper when one is declared. `None` when the
    /// publication declares none, in which case the projection carries no
    /// release workflow and no wrapper.
    pub prebuilt: Option<PrebuiltSummary>,
    /// The modules of the collection's own vocabulary the shipped documents
    /// are written in, read from the `--vocabulary` directories with
    /// everything they import there, by name. Empty when the documents use
    /// no term beyond what this build compiled and the publication names.
    pub vocabulary: Vec<String>,
    /// The projection-relative directory `vocabulary` was written to; `None`
    /// when it is empty.
    pub vocabulary_dir: Option<String>,
    /// Hand-written source files a shipped document's `from=` mirror quotes
    /// and no shipped crate carries, by their collection-relative path —
    /// the path they have in the projection too.
    pub sources: BTreeSet<String>,
    /// The files the publication carries (`x0k:carries`), projected path →
    /// collection path: the two are equal until the organized layout moves
    /// one. Recorded with the mirrored sources under `PROVENANCE.json`'s
    /// `sources`, since a receiver routes an edit to either back the same way.
    pub carried: BTreeMap<String, String>,
}
```

A module's `owl:versionIRI` is the version of the publication that
ships it (ADR §6), and a publication has no version of its own yet —
the projector reads each crate's manifest `version` and never one for
the whole. The choice is made here: the **`entryPoint` crate's
version** when the publication declares one (x0k-folio's is
`x0k-tangle`, so its modules carry the tangler's version, which is the
version a consumer of the bundle already tracks), else the **corpus
revision** the provenance already records. Which one was used is
recorded in `PROVENANCE.json` beside the version.

<a name="chunk-module-version-source"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#module-version-source`</sub>

```rust {#module-version-source}
/// Where the version stamped into shipped modules' `owl:versionIRI` came from.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ModuleVersionSource {
    /// The manifest `version` of the crate the publication's `entryPoint`
    /// names.
    EntryPointCrate,
    /// The corpus revision (`corpus_rev`) — the publication declares no
    /// entry point.
    CorpusRev,
}

impl ModuleVersionSource {
    pub fn as_str(self) -> &'static str {
        match self {
            ModuleVersionSource::EntryPointCrate => "entry-point-crate",
            ModuleVersionSource::CorpusRev => "corpus-rev",
        }
    }
}
```

<a name="chunk-license-source"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#license-source`</sub>

```rust {#license-source}
/// Where the applied license expression came from.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum LicenseSource {
    /// The publication doc's `x0k:license` header field (the default path).
    #[default]
    PublicationDoc,
    /// An explicit caller/CLI override.
    Override,
}
```

One knob is not on the options struct. An affordance's **proofs** — the
chunks that tangle tests and say `proves=` it — are run in the projected
workspace, and how they are run differs by seat: a shell-out to `cargo`
everywhere a person or the publish pipeline projects, a closure in the
projector's own tests, and nothing at all when a caller only wants to
look at a tree. The CLI and the publish pipeline want the shell-out, so
that is what [`project_publication_repo`](#the-projection-as-an-outline)
does, and `project_publication_repo_with` takes the runner for a caller
that wants another. A runner is handed one target at a time and answers
with what the harness printed, by name.

The receiver is the fourth seat, and it wants none of the three. It
rebuilds the projection a contributor cloned in order to diff against it
([`receiving.md`](receiving.md) § "The reference"), and the tree it needs
is the one the clone holds — status marks included, since those are
projected bytes too. Running the proofs again would cost a full `cargo
test` of the published crates per receive and could only reproduce what
the clone's `PROVENANCE.json` already records; skipping them would draw
every proven row as `not run` and report the README as changed. So it
hands the projector the clone's own record, and the projector replays it.

<a name="chunk-proofs"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#proofs`</sub>

```rust {#proofs}
/// How the proofs the published affordances name are run at projection.
#[derive(Clone, Default)]
pub enum Proofs {
    /// `cargo test` in the projected workspace, under the cargo on PATH
    /// (or the one `$CARGO` names) — the default, and what the publish
    /// pipeline runs.
    #[default]
    Cargo,
    /// Run nothing. A proof that did not run is still listed on its row
    /// and counts for nothing: the table cannot say `proven` over a test
    /// nobody ran.
    Skip,
    /// A caller-supplied runner. The projector's own tests use one, so
    /// the derivation is exercised without a shell-out.
    With(ProofRunner),
    /// Run nothing, and replay what an earlier projection recorded, by
    /// test id — the receiver rebuilding the projection a clone was taken
    /// from, out of that clone's `PROVENANCE.json`. A test the record does
    /// not name reads `not run`, as under `Skip`; nothing is refused,
    /// because nothing ran.
    Recorded(BTreeMap<String, ProofOutcome>),
}

/// A runner: given the projected repository and one target, the outcome
/// of every test the harness reported, by the name it printed.
pub type ProofRunner =
    Arc<dyn Fn(&Path, &ProofTarget) -> Result<Vec<(String, ProofOutcome)>> + Send + Sync>;

impl fmt::Debug for Proofs {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(match self {
            Proofs::Cargo => "Cargo",
            Proofs::Skip => "Skip",
            Proofs::With(_) => "With(..)",
            Proofs::Recorded(_) => "Recorded(..)",
        })
    }
}

/// One `cargo test` invocation: a crate, the target inside it, and the
/// test functions asked for by name.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProofTarget {
    pub crate_name: String,
    pub target: TestTarget,
    pub tests: Vec<String>,
}

/// Where a proving chunk's tests compile: the crate's library (a chunk
/// under `src/`) or one integration-test binary (`tests/<stem>.rs`).
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
pub enum TestTarget {
    Lib,
    Test(String),
}

/// What one proof test did.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ProofOutcome {
    Passed,
    Failed,
}

impl ProofOutcome {
    pub fn as_str(self) -> &'static str {
        match self {
            ProofOutcome::Passed => "passed",
            ProofOutcome::Failed => "failed",
        }
    }

    /// The outcome `as_str` spells `s` as — how `PROVENANCE.json` records
    /// it. `None` for any other word.
    pub fn parse(s: &str) -> Option<Self> {
        match s {
            "passed" => Some(ProofOutcome::Passed),
            "failed" => Some(ProofOutcome::Failed),
            _ => None,
        }
    }
}
```

## The projection, as an outline

The entry point reads as the whole algorithm: parse the publication,
settle the license, the overlay and the build policy, open the report, run the guards,
select and check the vocabulary modules, discover the literate
documents, resolve the documents the publication named and check
that what they declare is closed over the crate set,
prepare the output directory, vendor the crates and the
modules, copy the documents, emit the scaffolding, put the overlay
back, commit, with
[the links a severance left dangling](#the-links-a-severance-leaves-dangling)
demoted between the scaffolding and the relayout. The order matters in
three places — every guard runs before any write (the module checks
included); the literate set is known before a crate is vendored, because
vendoring judges each `@generated` file against it; and the severed
links are demoted before the relayout, because the relayout re-tangles
the projection's own documents and a rewrite that is not in those
documents does not survive it — and the fragments below hang off this
outline in that order.

<a name="chunk-project-publication-repo"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#project-publication-repo` · assembles [read-publication](#chunk-read-publication) · [resolve-license](#chunk-resolve-license) · [resolve-overlay](#chunk-resolve-overlay) · [read-build-policy](#chunk-read-build-policy) · [open-report](#chunk-open-report) · [gather-manifests-and-guard](#chunk-gather-manifests-and-guard) · [refuse-on-violations](#chunk-refuse-on-violations) · [select-modules](#chunk-select-modules) · [discover-literate-docs](#chunk-discover-literate-docs) · [select-documents](#chunk-select-documents) · [resolve-prebuilt](#chunk-resolve-prebuilt) · [prepare-output-dir](#chunk-prepare-output-dir) · [vendor-crates](#chunk-vendor-crates) · [vendor-modules](#chunk-vendor-modules) · [copy-docs-and-scaffold](#chunk-copy-docs-and-scaffold) · [sever-doc-links-call](#chunk-sever-doc-links-call) · [restore-overlay-and-commit](#chunk-restore-overlay-and-commit)</sub>

```rust {#project-publication-repo}
/// Project the publication decision doc at `region_doc` into a standalone repo
/// under `output_dir`, resolving crate sources against `workspace`. The
/// proofs the published affordances name run under `cargo`.
pub fn project_publication_repo(
    region_doc: &Path,
    output_dir: &Path,
    workspace: &Path,
    opts: &RepoProjectOptions,
) -> Result<RepoProjectReport> {
    project_publication_repo_with(region_doc, output_dir, workspace, opts, &Proofs::Cargo)
}

/// As [`project_publication_repo`], with the proof runner chosen by the
/// caller.
pub fn project_publication_repo_with(
    region_doc: &Path,
    output_dir: &Path,
    workspace: &Path,
    opts: &RepoProjectOptions,
    proofs: &Proofs,
) -> Result<RepoProjectReport> {
    project_publication_repo_in(region_doc, output_dir, workspace, opts, proofs, &Vocabulary::shipped())
}

/// As [`project_publication_repo_with`], reading the publication and every
/// document it names against `vocabulary` — the modules this build compiled
/// plus the ones a caller named (`collection` § "The vocabulary a
/// publication is read in").
pub fn project_publication_repo_in(
    region_doc: &Path,
    output_dir: &Path,
    workspace: &Path,
    opts: &RepoProjectOptions,
    proofs: &Proofs,
    vocabulary: &Vocabulary,
) -> Result<RepoProjectReport> {
    <<read-publication>>

    <<resolve-license>>

    <<resolve-overlay>>

    <<read-build-policy>>

    <<open-report>>

    <<gather-manifests-and-guard>>
    <<refuse-on-violations>>

    <<select-modules>>

    <<discover-literate-docs>>

    <<select-documents>>

    <<resolve-prebuilt>>

    <<prepare-output-dir>>

    <<vendor-crates>>

    <<vendor-modules>>

    <<copy-docs-and-scaffold>>

    <<sever-doc-links-call>>

    <<restore-overlay-and-commit>>
}
```

A publication doc is a folio document whose header states `a x0k:Publication`
(the header is parsed by the shared colophon parser,
[`colophon.md`](../folio/colophon.md)). `publishes` is the in-set and
`excludes` the severances. The in-set may hold crates, and when it does
the projection is a Cargo workspace exactly as it always was; it may
equally hold only documents — a collection of reports, or Python beside
the chapters that generate it — and then the repository is those
documents, what they tangle to, and the vocabulary they are written in,
with no manifest at all. What it may not be is empty: a publication
that names nothing is refused rather than projected as an empty
repository. Modules ride along in the same edge; nothing severs a
module, so `excludes` may not name one.

`excludes` has a third grain, finer than a crate. A feature can sever a
crate's *dependency*, but it cannot keep the source of a
feature-gated module out of the tarball: the chapters behind a
default-off feature still name their crate in `folio:tangleCrate`, so
document discovery selects them and their `@generated` output rides
along as dead code a public reader is invited to read. The vocabulary
crate is exactly that case — eight product chapters behind a
default-off `product` feature. So a publication may exclude a
**document** by the id its own header declares, and the rest
follows from a rule the projector already had: a `@generated` file
whose source document is outside the literate set is dropped. Excluding
the document is therefore the whole act; nothing separate deletes the
code.

<a name="chunk-read-publication"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#read-publication`</sub>

```rust {#read-publication}
// Every write below is joined onto the output directory, and the tangler
// reports what it wrote as absolute paths that are matched against it: a
// relative `--output-dir` is made absolute once, here, so nothing later
// compares a relative prefix with an absolute path.
let output_dir = &absolute_dir(output_dir)
    .with_context(|| format!("resolving output dir {}", output_dir.display()))?;
let content = std::fs::read_to_string(region_doc)
    .with_context(|| format!("reading publication doc {}", region_doc.display()))?;
let (env, _body) = vocabulary
    .read(&content)
    .map_err(|e| anyhow!("the publication doc has no readable header: {e}"))?;
if env.doc_type != DocType::Publication {
    bail!(
        "document is not a publication (type is `{}`)",
        env.doc_type.as_str()
    );
}

// `docs` is always empty here: `member_names` reads every document id
// under `publishes` — an `x0k:implementation/` chapter's included — as a
// document selection, the grain `documents` holds: documents this
// publication names, whole or by section, in any namespace the vocabulary
// declares. Which of them are chapters is the literate set's to say.
// `severed: _` — `publishes` never carries a fragment (member_names
// refuses one), so this is always empty here; the severances come from the
// `severs` edge read below.
let Members { crates, modules, docs: _, documents, severed: _ } =
    member_names(env.edges.get("x0k:publishes"), "publishes", vocabulary)?;
if crates.is_empty() && modules.is_empty() && documents.is_empty() {
    bail!(
        "publication has an empty `publishes` membership — it names no crate, no \
         vocabulary module and no document, so there is nothing to project"
    );
}
// Whether the projection is a Cargo workspace. Without a published crate
// there is no manifest to write, no lockfile to resolve and no `cargo`
// step for CI to run — and no reason to ask Cargo where packages live.
let cargo = !crates.is_empty();
// An entry point is where a reader starts, so it is a member: a document
// named there that `publishes` does not name is a start the projection
// would not carry.
let entry_points = member_names(env.edges.get("x0k:entryPoint"), "entryPoint", vocabulary)?;
if let Some(entry) = entry_points
    .documents
    .iter()
    .find(|entry| !documents.iter().any(|d| d.reference == entry.reference))
{
    bail!(
        "`entryPoint` names `{}`, which `publishes` does not — an entry point is where \
         a reader starts, so it is a member",
        entry.reference
    );
}
let excluded = member_names(env.edges.get("x0k:excludes"), "excludes", vocabulary)?;
if let Some(m) = excluded.modules.first() {
    bail!(
        "`excludes` names vocabulary module `{m}` — nothing severs a module; \
         leave it out of `publishes` instead"
    );
}
let excluded_docs: BTreeSet<String> = excluded.docs.into_iter().collect();
let excluded: BTreeSet<String> = excluded.crates.into_iter().collect();
let builds_apart = member_names(env.edges.get("x0k:buildsApart"), "buildsApart", vocabulary)?.crates;
if let Some(apart) = builds_apart.iter().find(|apart| !crates.contains(apart)) {
    bail!("`buildsApart` names `{apart}`, which `publishes` does not: only a shipped crate is built apart");
}

// Declared severances (`publication-is-the-shipping-unit` §9). Validated
// here rather than at the rewrite, because a severance that names nothing
// severs nothing while the publication's prose goes on telling the
// audience that a feature still live in `default` is unsupported. The same
// rule an `excludes` document id matching no document already gets.
let severed = member_names(env.edges.get("x0k:severs"), "severs", vocabulary)?.severed;
let published_set: BTreeSet<&str> = crates.iter().map(String::as_str).collect();
for sev in &severed {
    if !published_set.contains(sev.krate.as_str()) {
        bail!(
            "`severs` names `{}#{}` but `{}` is not in `publishes`; a \
             publication severs a feature of a crate it ships",
            sev.krate, sev.feature, sev.krate
        );
    }
    if excluded.contains(&sev.krate) {
        bail!(
            "`severs` names `{}#{}` while `excludes` holds `{}` back; an \
             excluded crate has no manifest in the projection to sever in",
            sev.krate, sev.feature, sev.krate
        );
    }
    if sev.feature == "default" {
        bail!(
            "`severs` names `{}#default`; severing empties a feature and \
             takes it out of `default`, which is not a thing `default` can \
             be done to. Name the features it lists instead",
            sev.krate
        );
    }
}
let published: BTreeSet<String> = crates.iter().cloned().collect();

// The palette the icons on the contents page and the affordance pages
// are bound with — the profile's four roles as colours, per scheme.
// Read now; required only once a row has a mark to show.
let palette = colophon_palette(&env)?;

// Where this corpus keeps its chapters, its decisions and its concept
// pages. Read once, from the corpus being projected, and carried to every
// step that resolves a path (`collection::CorpusLayout`).
let layout = CorpusLayout::read(workspace);
let packages = if cargo {
    SourcePackages::read(workspace)?
} else {
    SourcePackages::none(workspace)?
};
```

The layout deserves a sentence, because it is the only thing here the
projector used to *assume*. A publication's chapters were discovered by
walking a compiled-in `knowledge/implementation/`, and a named document
was found by joining its class onto a compiled-in `decisions/`. Both are
now read from the corpus's own class registry
(`x0k:implementation/tangle/collection`, "The corpus layout"), which
is `x0k:architecture/monorepo-layout` §5's one resolver table for a folio
document. The projector therefore has no opinion about where a corpus
keeps things; it has a reader for the table that says — and when the
table does not place a named document, the id the document's own header
declares does, wherever in the collection it sits.

The header is read in a `vocabulary` (`collection` § "The
vocabulary a publication is read in"): the modules this build compiled,
plus whatever directories the caller named with `--vocabulary`. That
is what lets a collection typed in its own module be published at all,
and it is the one reading every later step uses — the members, the
literate set, the named documents — so the projector never reads one
document two ways.

The license has exactly two carriers, and neither is a default. The
publication doc's `x0k:license` field is authoritative; a caller's explicit
override is a deliberate act recorded as such in the provenance. With
neither present the projection refuses, naming the doc that should
declare it — publishing the same region under a different license is
authoring a different publication, not passing a different flag. The
expression is resolved to its license bodies here, before any guard
or write, so an identifier the projector has no body for refuses the
projection up front rather than leaving a repository with a `license`
field and no text behind it.

The MIT text opens with a `Copyright (c) <year> <holder>` line, and
the holder is a fact the projector cannot invent: the publication's
`x0k:copyright` header field names it, and an MIT publication without
one refuses. The year is the projection year — the notice dates the
act of publishing, which is what the projector performs.

<a name="chunk-resolve-license"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-license`</sub>

```rust {#resolve-license}
// Licensing is part of the act of publishing: the publication doc's
// `x0k:license` field is authoritative, and an explicit caller override is
// the only alternative. There is no silent default.
let (license, license_source) = match &opts.license {
    Some(l) => (l.clone(), LicenseSource::Override),
    None => (
        header_literal(&env, "x0k:license").ok_or_else(|| {
            anyhow!(
                "publication `{}` carries no `x0k:license` in its header and no explicit \
                 license override was given — declare the license in the publication doc \
                 (or pass --license to override deliberately)",
                env.id
            )
        })?,
        LicenseSource::PublicationDoc,
    ),
};
let copyright = header_literal(&env, "x0k:copyright");
let license_bodies = license_files(&license, copyright.as_deref(), current_year())?;
```

Deliberate divergence has one channel. The publication's `x0k:overlay`
lists projected-repo-relative paths the *public side* owns — community
files such as `CONTRIBUTING.md`, a forge's issue templates — and the
projector preserves them exactly as found instead of regenerating them.
Everything not listed is authoritative from the corpus and is
regenerated wholesale.

<a name="chunk-resolve-overlay"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-overlay`</sub>

```rust {#resolve-overlay}
// Deliberate divergence: `x0k:overlay` names projected-repo-relative paths
// the public side owns (community files such as CONTRIBUTING.md). They
// are preserved exactly as found on re-projection; everything else is
// authoritative from the corpus.
let overlay = overlay_paths(&env)?;
```

How the projected repository is built is the publication's to say —
its toolchain and floor, the Git revisions it admits, its supply-chain
policy, the marks its rows show — and a publication that says nothing
gets the neutral answer to each
([§ "The publication's build policy"](#the-publications-build-policy)).
It is read here, before any guard, because the first guard to need it
is the manifest reader's: a Git dependency is admitted only at a
revision the publication pins.

<a name="chunk-read-build-policy"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#read-build-policy`</sub>

```rust {#read-build-policy}
// The publication's own build policy, or the neutral default for each
// item it does not state. The pins go to the manifest reader, which
// refuses any other Git source.
let policy = BuildPolicy::read(&env, &content, workspace)?;
let packages = SourcePackages { git_pins: policy.git_pins.clone(), ..packages };
```

The report is opened before the guards run so that violations have
somewhere to accumulate; the two revisions and the previous
projection's pair are resolved here too. The crates.io keys
(`x0k:repository`, `x0k:keywords`) are optional header keys the shared
parser tolerates but does not own, so this module reads them itself.

<a name="chunk-open-report"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#open-report`</sub>

```rust {#open-report}
let (corpus_rev, corpus_commit) = current_corpus_revision(workspace);
let mut report = RepoProjectReport {
    output_dir: output_dir.to_path_buf(),
    crates: crates.clone(),
    excluded: excluded.iter().cloned().collect(),
    excluded_docs: excluded_docs.iter().cloned().collect(),
    license: license.clone(),
    license_source,
    corpus_rev,
    corpus_commit,
    previous_corpus_rev: previous_provenance_field(output_dir, "corpus_rev"),
    previous_corpus_commit: previous_provenance_field(output_dir, "corpus_commit"),
    overlay: overlay.clone(),
    modules: modules.clone(),
    ..Default::default()
};

// crates.io metadata sourced from the publication doc (optional keys the
// shared header parser tolerates and this reader owns).
let crates_io = CratesIoMeta {
    repository: header_literal(&env, "x0k:repository"),
    keywords: header_literals(&env, "x0k:keywords"),
};

// What this publication takes from the registry rather than shipping.
let released = released_crates(workspace, &layout, vocabulary, &packages, &env)?;
if let Some(name) = crates.iter().find(|name| released.contains_key(*name)) {
    bail!(
        "`publishes` names `{name}`, which a publication under `usesPublication` \
         releases; a crate ships from one publication"
    );
}
report.released = released.clone();
```

### The guards

One pass over the published crates' manifests collects what the
vendoring step needs later (each crate's version, its source-tree
license) and applies the two guards from the design. The **leak guard**
is the disclosure boundary: a crate whose `[package.metadata.x0k]
access` is anything but `public` cannot be projected. The **closure
guard** is self-containment: each `path` dependency must be in the
publication, or be publish-excluded *and* optional (a feature-gated
severance the manifest rewrite can cut), or it is an escape into the
monorepo. `workspace-hack` is the one exemption — a build-performance
artifact the vendoring step strips, never shipped. The same pass reads
each crate's `edition`, because the standalone workspace declares one
edition under `[workspace.package]` that every crate inherits.

<a name="chunk-gather-manifests-and-guard"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#gather-manifests-and-guard`</sub>

```rust {#gather-manifests-and-guard}
let mut versions: BTreeMap<String, String> = BTreeMap::new();
let mut source_licenses: BTreeMap<String, String> = BTreeMap::new();
let mut editions: BTreeSet<String> = BTreeSet::new();
for name in &crates {
    let manifest = packages.manifest(name)?;
    if let Some(v) = manifest_package_str(&manifest, "version") {
        versions.insert(name.clone(), v);
    }
    if let Some(e) = manifest_package_str(&manifest, "edition") {
        editions.insert(e);
    }
    source_licenses.insert(
        name.clone(),
        manifest_package_str(&manifest, "license").unwrap_or_else(|| "(none)".to_string()),
    );
    // Leak guard: every published crate must be public-tier.
    let access = manifest_access(&manifest);
    if access != "public" {
        report.leak_violations.push(format!(
            "crate `{name}` is access = \"{access}\", not public"
        ));
    }
    // Closure + publish-exclusion: examine each path dependency.
    for (dep, optional, target) in path_deps(&manifest) {
        // `workspace-hack` is a monorepo build-perf artifact stripped by the
        // vendoring step (never shipped) — treat it as implicitly excluded.
        if target == "workspace-hack" {
            continue;
        }
        if published.contains(&target) {
            continue; // in-set
        }
        if excluded.contains(&target) {
            if !optional {
                report.closure_violations.push(format!(
                    "crate `{name}` depends on publish-excluded `{target}` non-optionally (dep `{dep}`) — gate it behind a feature first"
                ));
            }
            continue; // severable exclusion
        }
        if released.contains_key(&target) {
            continue; // the registry serves it
        }
        report.closure_violations.push(format!(
            "crate `{name}` has escaping path dep `{dep}` → `{target}` (not published, not excluded)"
        ));
    }
}
```

A crate another publication releases is not an escape. `x0k:usesPublication`
names that publication, which has to state a registry, and every crate it
publishes stays out of this projection: a dependency on one projects to the
version its sources hold and resolves from the registry. The two publications
release separately, and this one builds on what the other has released, so its
lock cannot resolve until that version is up. `publish-repo` says so before it
starts.

A violation refuses the whole projection with every finding listed;
`allow_dirty` downgrades the refusal to the warnings the CLI prints. No
partial tree is ever written under a guard failure, because the guards
run before the output directory is even created.

<a name="chunk-refuse-on-violations"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#refuse-on-violations`</sub>

```rust {#refuse-on-violations}
if !opts.allow_dirty
    && (!report.leak_violations.is_empty() || !report.closure_violations.is_empty())
{
    let mut msg = String::from("repository projection refused — guard violations:\n");
    for v in report
        .leak_violations
        .iter()
        .chain(report.closure_violations.iter())
    {
        msg.push_str("  - ");
        msg.push_str(v);
        msg.push('\n');
    }
    bail!(msg);
}
```

### The vocabulary modules

A shipped module is read from the tree, checked, and held until the
write phase. Three refusals stand between the selection and the
output, none of them reachable by `allow_dirty` — the instance refusal
is a disclosure guard with no inspection use, and a broken import
closure has no partial tree worth looking at. First, **closure**: every
module a shipped module imports must be shipped too. ADR §6 also
admits an import "resolved by version to a module another publication
ships"; that cross-publication resolution is a follow-up this unit
names and does not build, so today an import outside the selection
refuses, naming the module and the import it is missing. Second,
**instances**: a line under `https://0k.computer/instance/` refuses the
module — the materializer never writes one (ADR §3), and this is the
projector's last line of defence should it slip. Third, a module that
already carries an `owl:versionIRI` refuses: the tree never holds one;
the projector stamps it (ADR §4).

The version is settled here too, once for every shipped module, and
only when a module ships — a publication without modules records no
module version. Finally, the empty case: `x0k-ontology` published with
no module selected would be a crate whose build script finds no
modules directory in the projection, so the projector refuses up front
and says what to add.

<a name="chunk-select-modules"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#select-modules`</sub>

```rust {#select-modules}
let mut vocab_modules: Vec<VocabModule> = Vec::new();
for name in &modules {
    vocab_modules.push(read_vocab_module(workspace, &packages, name)?);
}
let selected: BTreeSet<&str> = modules.iter().map(String::as_str).collect();
for m in &vocab_modules {
    for import in &m.imports {
        if !selected.contains(import.as_str()) {
            bail!(
                "vocabulary module `{}` imports `{import}`, which the publication does not \
                 ship — add `x0k:ontology-module/{import}` under `publishes` (resolving an \
                 import to a module another publication ships is not supported yet)",
                m.name
            );
        }
    }
}
if published.contains("x0k-ontology") && modules.is_empty() {
    bail!(
        "x0k-ontology needs at least one vocabulary module; name it under `publishes` \
         as `x0k:ontology-module/<name>`"
    );
}
report.module_version = if modules.is_empty() {
    None
} else {
    Some(match entry_points.crates.first() {
        Some(c) => {
            let v = versions.get(c).ok_or_else(|| {
                anyhow!(
                    "`entryPoint` crate `{c}` is not a published crate with a manifest \
                     `version`, so no version can be stamped into the shipped modules"
                )
            })?;
            (v.clone(), ModuleVersionSource::EntryPointCrate)
        }
        None if !report.corpus_rev.is_empty() => {
            (report.corpus_rev.clone(), ModuleVersionSource::CorpusRev)
        }
        None => bail!(
            "the publication declares no `entryPoint` and the workspace has no corpus \
             revision — nothing to stamp into the shipped modules' owl:versionIRI"
        ),
    })
};
```

### The literate set

Which documents travel with the crates is settled before anything is
written, because two later steps consult the answer: vendoring drops a
`@generated` file whose source is not in the set, and the document
copy is the set itself. A workspace with more than one edition among
its published crates is refused here too — the standalone workspace
declares one — and a crate that declares none inherits 2021.

<a name="chunk-discover-literate-docs"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#discover-literate-docs`</sub>

```rust {#discover-literate-docs}
let (literate, named_chapters) = discover_literate_docs(
    workspace, vocabulary, &packages, &published, &excluded_docs, &documents,
)?;
// A chapter the publication named ships in the literate set; what is left
// of the named documents is projected as documents.
let documents: Vec<DocSelection> = documents
    .into_iter()
    .filter(|sel| sel.id.fragment.is_some() || !named_chapters.contains(&sel.id.to_string()))
    .collect();
let literate_set: BTreeSet<String> = literate
    .iter()
    .map(|d| d.rel.to_string_lossy().to_string())
    .collect();
let edition = match editions.len() {
    0 => "2021".to_string(),
    1 => editions.iter().next().cloned().unwrap_or_default(),
    _ => bail!(
        "published crates disagree on `edition` ({:?}) — the standalone workspace declares one",
        editions
    ),
};
```

### The named documents

The decision documents the publication named are resolved next, and for
the same reason the literate set is settled early: this step refuses —
on an id that names no document, on an anchor that heads no section —
and a refusal must land before the output directory is touched.

<a name="chunk-select-documents"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#select-documents`</sub>

```rust {#select-documents}
let projected_docs = project_named_documents(workspace, &layout, vocabulary, &documents)?;
affordance_closure(&projected_docs, vocabulary, &published, &excluded)?;
// Every document the projection ships, as `(path, text)`: the chapters as
// the corpus holds them, the named documents as they were cut.
let mut instance_sources: Vec<(String, String)> = literate.iter().map(|doc|
    Ok((doc.rel.to_string_lossy().to_string(), std::fs::read_to_string(workspace.join(&doc.rel))?)))
    .collect::<Result<_>>()?;
instance_sources.extend(projected_docs.iter().map(|doc| (doc.rel.to_string_lossy().to_string(), doc.text.clone())));
// What those documents need that is not a document: the modules of the
// collection's own vocabulary they are written in, and the source files
// their `from=` mirrors quote. Both refuse here, before anything is written.
let collection_vocabulary = collection_modules(vocabulary, &instance_sources, &vocab_modules)?;
if !collection_vocabulary.is_empty() && published.contains(ONTOLOGY_CRATE) {
    bail!(
        "the publication ships `{ONTOLOGY_CRATE}`, whose modules travel inside it, and its \
         documents are written in a vocabulary of the collection's own ({}) — carrying both \
         is not supported yet",
        collection_vocabulary.iter().map(|m| m.name.as_str()).collect::<Vec<_>>().join(", ")
    );
}
report.sources = mirrored_sources(workspace, &packages, &published, &literate_set, &instance_sources)?;
// What the crates and documents read that is neither: a tree the
// publication names to ship as the collection holds it.
report.carried = carried_files(&env, workspace, &packages, &literate_set)?
    .into_iter()
    .filter(|file| !report.sources.contains(file))
    .map(|file| (file.clone(), file))
    .collect();
let mut affordances =
    affordance_records(&projected_docs, vocabulary, workspace, &literate, &mut report)?;
let vocabulary_overview = if vocab_modules.is_empty() {
    None
} else {
    Some(vocabulary_overview(&vocab_modules, palette.as_ref())?)
};
let icons = read_icons(workspace, &layout, vocabulary, &packages, &affordances, palette.clone(), &policy.marks)?;
```

The records the contents page's affordance rows are drawn from are read
here too, while the named documents and the literate set are both in
hand — the declarations from the former, the signifiers from both, and
the proofs from the tangled chapters
(§ "Each affordance, as a row of the contents page"). So are the icons
the rows will show, each through the profile's checker, because a
drawing outside the profile is a refusal and every refusal runs before
a write. Nothing is written yet; the proofs run once the repository
they run in exists, and the page they open is rendered once the README
is tangled.

### Projecting into an existing repository

The obvious move is to wipe the output directory and start over. That
would throw away the public repository's history on every publish, and
with it the base an outside contribution needs. Instead a prior
projection — recognized by its `.git` or its `PROVENANCE.json` — is
projected *into*: the overlay paths are moved aside, the regenerated
region is cleared so nothing stale survives, and after the write the
overlay is restored over whatever the projector produced. `.git` and
`target/` are the only things that persist through the clear.

<a name="chunk-prepare-output-dir"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prepare-output-dir`</sub>

```rust {#prepare-output-dir}
// A prior projection (a `.git`, or a PROVENANCE.json) is projected INTO,
// not beside: the overlay paths are stashed, the regenerated region is
// cleared so nothing stale survives, and the overlay is restored after
// the write. History (`.git`) and build state (`target/`) are kept.
std::fs::create_dir_all(output_dir)
    .with_context(|| format!("creating output dir {}", output_dir.display()))?;
let existing_repo = output_dir.join(".git").exists();
let prior_projection = existing_repo || output_dir.join("PROVENANCE.json").is_file();
let stash = if prior_projection {
    let stash = stash_overlay(output_dir, &overlay)?;
    clear_regenerated_region(output_dir)?;
    Some(stash)
} else {
    None
};
```

Each published crate is copied whole, stripped of any `@generated`
file the region does not own, and its manifest rewritten (the
mechanics are below).

<a name="chunk-vendor-crates"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#vendor-crates`</sub>

```rust {#vendor-crates}
// Declared severances, grouped by the crate whose manifest carries them.
let declared_severances: BTreeMap<String, BTreeSet<String>> =
    severed.iter().fold(BTreeMap::new(), |mut acc, sev| {
        acc.entry(sev.krate.clone())
            .or_default()
            .insert(sev.feature.clone());
        acc
    });
report.severed = severed
    .iter()
    .map(|s| format!("{}#{}", s.krate, s.feature))
    .collect();
report.crate_dirs = crate_layout::crate_dirs(&crates, &packages.roots);
let vendor_ctx = VendorCtx {
    packages: &packages,
    license: &license,
    published: &published,
    excluded: &excluded,
    released: &released,
    versions: &versions,
    crates_io: &crates_io,
    literate_set: &literate_set,
    declared_severances: &declared_severances,
    rust_version: policy.rust_version.is_some(),
    dirs: &report.crate_dirs,
};
let mut severed_features: BTreeMap<String, BTreeSet<String>> = BTreeMap::new();
for name in &crates {
    let (dropped, features) = vendor_crate(output_dir, name, &vendor_ctx)
        .with_context(|| format!("vendoring crate `{name}`"))?;
    report.dropped_generated.extend(dropped);
    if !features.is_empty() {
        severed_features.insert(name.clone(), features);
    }
}
let crate_dir_list: Vec<String> = crates.iter().map(|name| dir_of(&report.crate_dirs, name).to_string()).collect();
```

Where the shipped modules land depends on whether the crate that reads
them is published, and the deciding fact is `cargo package`. A crate's
package tarball is the crate directory and nothing above it, so a build
script that reads `../ontology/modules` cannot build from one: every
crates.io path — including this pipeline's own per-crate rehearsal —
refuses with `read module directory …/package/ontology/modules: No such
file or directory`. So when `x0k-ontology` is among the published
crates the modules are written *inside* it, at
`x0k-ontology/ontology/modules/<name>.ttl`, which its build script
prefers over the repository-root copy for exactly this reason; when it
is not published the root layout stays as the tree has it. **One copy
either way** — two spellings of one vocabulary in a single repository
is a drift hazard, and the projector never writes both. Which layout a
given projection used is recorded in `PROVENANCE.json`
(`modules_dir`), so the record says where to look rather than leaving a
reader to guess.

<a name="chunk-modules-rel-dir"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#modules-rel-dir`</sub>

```rust {#modules-rel-dir}
/// The projection-relative directory the shipped `*.ttl` module files go in.
///
/// `ontology/modules` at the projection root when the vocabulary crate is
/// not published — the layout the corpus tree has, and the one
/// `x0k-ontology`'s build script falls back to one level up. When the
/// crate *is* published the modules are its build-script input and must
/// travel inside the package or `cargo package` cannot verify the tarball,
/// so they go to `x0k-ontology/ontology/modules`, which the build script
/// prefers. Never both: one vocabulary, one copy.
/// The shapes directory beside [`modules_rel_dir`]'s answer.
fn shapes_rel_dir(crates: &[String]) -> PathBuf {
    if crates.iter().any(|c| c == ONTOLOGY_CRATE) {
        Path::new(ONTOLOGY_CRATE).join(SHAPES_DIR)
    } else {
        PathBuf::from(SHAPES_DIR)
    }
}

fn modules_rel_dir(crates: &[String]) -> PathBuf {
    if crates.iter().any(|c| c == ONTOLOGY_CRATE) {
        Path::new(ONTOLOGY_CRATE).join(MODULES_DIR)
    } else {
        PathBuf::from(MODULES_DIR)
    }
}
```

Each file is the tree's bytes with one line added: the `owl:versionIRI`
stamped at its sorted position among the triples, so the shipped file is
still the sorted N-Triples set the module contract promises —
`x0k-ontology`'s round-trip test re-renders the file from its facts,
sorted, and compares bytes, and a stamp placed anywhere else fails it
(found on the first `[core, document]` projection, 2026-09-02).

<a name="chunk-vendor-modules"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#vendor-modules`</sub>

```rust {#vendor-modules}
let modules_rel = modules_rel_dir(&crates);
if let Some((version, _)) = &report.module_version {
    let modules_dir = output_dir.join(&modules_rel);
    std::fs::create_dir_all(&modules_dir)?;
    let shapes_dir = output_dir.join(shapes_rel_dir(&crates));
    for m in &vocab_modules {
        let path = modules_dir.join(format!("{}.ttl", m.name));
        std::fs::write(&path, m.stamped(version))
            .with_context(|| format!("writing vocabulary module {}", path.display()))?;
        tracing::info!(module = %m.name, version = %version, "region_repo.module.written");
        let Some(shapes) = &m.shapes else { continue };
        std::fs::create_dir_all(&shapes_dir)?;
        let path = shapes_dir.join(format!("{}.ttl", m.name));
        std::fs::write(&path, shapes)
            .with_context(|| format!("writing vocabulary shapes {}", path.display()))?;
        tracing::info!(module = %m.name, "region_repo.shapes.written");
    }
    if let Some(svg) = &vocabulary_overview {
        std::fs::write(modules_dir.parent().unwrap().join("overview.svg"), svg)?;
    }
    report.modules_dir = Some(modules_rel.to_string_lossy().to_string());
}
// The collection's own modules, byte for byte as the `--vocabulary`
// directories hold them — not stamped, not judged by our module contract —
// beside ours when ours ship at the root (never inside the vocabulary
// crate: the select step refused that pairing).
if !collection_vocabulary.is_empty() {
    let modules_dir = output_dir.join(MODULES_DIR);
    std::fs::create_dir_all(&modules_dir)?;
    for m in &collection_vocabulary {
        let path = modules_dir.join(format!("{}.ttl", m.name));
        std::fs::write(&path, &m.text)
            .with_context(|| format!("writing vocabulary module {}", path.display()))?;
        if let Some(shapes) = &m.shapes {
            let dir = output_dir.join(SHAPES_DIR);
            std::fs::create_dir_all(&dir)?;
            std::fs::write(dir.join(format!("{}.ttl", m.name)), shapes)?;
        }
        tracing::info!(module = %m.name, "region_repo.collection_module.written");
    }
    report.vocabulary = collection_vocabulary.iter().map(|m| m.name.clone()).collect();
    report.vocabulary_dir = Some(MODULES_DIR.to_string());
}
```

The literate documents that back the published crates come next — they
are what make the generated half of the source honest — and then the
scaffolding: the workspace manifest, the license bodies (at the root
and inside each crate, so a `cargo package` tarball carries its
terms), the CI scripts, a `.gitignore` (build state and direnv's shell
state, never the lockfile), the lockfile, `PROVENANCE.json`
(the seam the receiver reads), and last the README and any overlay
first drafts, tangled from the publication doc into a projection that already
names its provenance — the dispatcher admits a publication document
only into a root carrying `PROVENANCE.json`
([`dispatcher.md`](dispatcher.md) § "tangle_document"), so the order
here is the guard being satisfied, not a coincidence. The contents
page is written into the tangled README last, opening with the
affordance rows when the publication names any, and the icons those
rows and the affordance pages show go under `affordances/` beside it.

The lockfile is committed, not ignored: the workspace ships a binary,
and `tools/ci` diffs the whole tree after a build, so an ignored lock
would be a file every CI run rewrote and nobody pinned. It is
generated in the projection with `cargo generate-lockfile` (a private
target dir; no build) — about half a second against a warm registry
index, and the projection's own `cargo build --locked` afterwards is
what proves it.

<a name="chunk-copy-docs-and-scaffold"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#copy-docs-and-scaffold`</sub>

```rust {#copy-docs-and-scaffold}
// Where the weave may link to: every chapter by its id, every named
// document by the reference the publication wrote, every affordance by
// its page.
let mut uri_to_rel: BTreeMap<String, String> = literate
    .iter()
    .map(|d| (d.id.clone(), d.rel.to_string_lossy().to_string()))
    .collect();
for doc in &projected_docs {
    uri_to_rel.insert(doc.reference.clone(), doc.rel.to_string_lossy().to_string());
}
for record in &affordances {
    uri_to_rel.insert(record.id.clone(), record.document.clone());
}
let affordance_pages: BTreeMap<String, (String, String)> = affordances
    .iter()
    .map(|r| (r.id.clone(), (r.title.clone(), r.document.clone())))
    .collect();
let links = ChapterLinks { uri_to_rel: &uri_to_rel, affordances: &affordance_pages };
let source_refs: Vec<_> = instance_sources.iter().map(|(id, text)| (id.as_str(), text.as_str())).collect();
let base = selected_vocabulary_model(&vocab_modules)?;
let instances = crate::instance_rendering::InstancePresentation::collect(&source_refs, &base);
// The prefixes the documents were read with that the published vocabulary
// does not predeclare: a projected document using one says where it points
// itself.
let undeclared = undeclared_prefixes(&base, &vocabulary.prefixes());
let mut path_map = weave_literate_docs(workspace, output_dir, &literate, &links, &instances, &undeclared, &mut report)?;
write_projected_documents(output_dir, &projected_docs, &instances, &undeclared, &mut path_map, &mut report)?;
write_mirrored_sources(workspace, output_dir, &report.sources)?;
write_carried_files(workspace, output_dir, &report.carried)?;

if cargo {
    let apart: Vec<String> = builds_apart.iter().map(|name| dir_of(&report.crate_dirs, name).to_string()).collect();
    crate_layout::emit_workspace_manifest(output_dir, &crate_dir_list, &apart, &edition, &policy, &packages)?;
}
emit_licenses(output_dir, &crate_dir_list, &license_bodies)?;
let ci = CiPlan::of(
    cargo,
    &published,
    &literate,
    &layout,
    report.vocabulary_dir.as_deref(),
    !report.sources.is_empty(),
);
emit_ci_and_guard(output_dir, opts.emit_github, &ci, &policy)?;
// `.direnv/` is a contributor's shell state; without the entry `tools/ci`
// reports it as drift to anyone running CI from a direnv checkout.
std::fs::write(output_dir.join(".gitignore"), "/target\n**/target\n.direnv/\n")?;
if cargo {
    generate_lockfile(output_dir)?;
}
run_proofs(output_dir, &mut affordances, proofs, &mut report)?;
weave_affordance_pages(output_dir, &projected_docs, &affordances, icons.as_ref())?;
emit_provenance(
    output_dir,
    &env.id,
    &path_map,
    &report,
    &license,
    license_source,
    &source_licenses,
)?;
// The named chapters no crate vendors are tangled where they now stand —
// the projection is a tangle root from the moment it names its provenance —
// so what they generate, and the sidecar recording it, are the bytes the
// `tools/ci` re-tangle will write.
retangle_named_chapters(output_dir, &literate)?;
// The tangler reads the staged publication in the vocabulary it was built
// with; a publication written in a named one says where those prefixes
// point in the copy it reads.
let beyond_build = undeclared_prefixes(
    &x0k_ontology::concept_facts::OntologyModel::shipped(),
    &vocabulary.prefixes(),
);
let publication_pages =
    tangle_publication_doc(
        region_doc, workspace, output_dir, &overlay, &layout, palette.as_ref(),
        prebuilt.as_ref().is_some_and(|plan| plan.npm.is_some()),
        &beyond_build,
    )?;
write_readme_contents(
    output_dir,
    &publication_pages,
    &literate,
    &vocab_modules,
    &modules_rel,
    &affordances,
    icons.as_ref(),
    &projected_docs,
    &mut report,
    &layout,
)?;
```

The proofs run at the one point in the sequence where they can: after
the crates are vendored and the lockfile resolved — the tree `tools/ci`
would run — and before the provenance is written, so the outcomes it
records are the run's. A red proof refuses here, after writes, which is
the one refusal in this projector that leaves a tree behind; the tree is
the failing repository, which is what a maintainer needs to see, and
nothing is committed (`committed` stays false).

The README is authored, not templated — with one section the
publication document does not write: its **contents page**. Two facts
meet there and neither belongs in the authored chunk. *What* the
repository ships the projector already computes — the crates, the
literate set, the vocabulary modules. What each of those documents is
*about* the document itself already carries, in the `x0k:summary` its
header declares. Restating either in the README chunk makes it a
second authority for a sentence something else owns, and the failure
mode is silence: add a chapter, forget the line, and the public
contents page is quietly short one entry with nothing to catch it.

So the contract is a division of labour. An authored root-level Markdown page declares
*where* the contents go, and *how the book is organized*, by carrying
one marker — an HTML comment, which every Markdown renderer hides and
this projector can find unambiguously:

```text
<!-- x0k:contents -->
```

The projector replaces that marker with the whole page: every shipped
literate document, linked at its title and followed by its own
`x0k:summary`, then the shipped vocabulary modules followed by their module
fact's `rdfs:comment`. Nothing about a document is written twice.

The map may live in `IMPLEMENTATION.md` while `README.md` carries
`<!-- x0k:affordance-links -->`: each affordance's mark, linked title, and opening description paragraph.
A bare marker lists every published declaration in `publishes` order. An
introduction usually wants fewer, and in the order a newcomer meets them,
so the marker may name the declarations it lists, one id per line:

```text
<!-- x0k:affordance-links
  x0k:affordance/tangle_source_from_a_document
  x0k:affordance/query_the_documents
-->
```

The list is then exactly those, in that order. Unlike a contents group
the selection is not exhaustive, since leaving a declaration out of the
introduction is the point, but it cannot go stale: an id the publication
does not publish refuses, naming what it does publish, and so does an id
named twice.

Both lists come from the same extracted records. The map retains the
surface cues and proof status; the introduction leaves those to the
linked pages. We inspect only the publication's regenerated root-level
Markdown outputs, so a marker in a shipped chapter or a public-owned
overlay is never interpreted as publication layout. All generated links
are relative to that common repository root.

What the projector cannot derive is **the shape of the book**. A
repository is a set of crates; a book is a sequence of concepts, and the
two do not coincide — the chapter that says what a header is and the
chapter that checks one against its vocabulary teach together and ship
from different crates. So the marker carries named **groups**, each
heading a concept, with explicit membership:

```text
<!-- x0k:contents
# What a document is
> The header, the block tree beneath it, and the identity that names it.
  folio/format
  folio/colophon
  folio/structural
# Chunks, and resolving them
> Named blocks, the references between them, and the order a compiler needs.
  tangle/chunk
  tangle/resolution
-->
```

A `# ` line opens a group and its text is the heading, verbatim: the
concept an author named, not a crate the projector inferred. The `> `
line directly under it is that group's one-line blurb — the only
sentence on the page nothing else can supply, because every entry gets
its sentence from a document's `x0k:summary` and a concept has no file to
carry one. Every other line is a member, written `<area>/<stem>`: a bare
stem is unambiguous only inside its area, and a group crosses areas by
design.

Group membership is **exhaustive**, and that is the whole reason to
prefer it. A member naming a document the publication does not ship
refuses, as a stale name always did. The dual — a shipped document that
*no* group names — is the failure the older form could not see, because
it listed the leftovers by path and so always looked complete. Here it
refuses, naming what has no place, and so does a document that two
groups both claim. The page accounts for every chapter or it does not
render.

The older form is still parsed, so nothing had to move at once. A line
`<area>: <stem> <stem> …` is a per-area reading **spine**: it reorders
but never selects, the documents it names leading and the rest following
by path, each area heading under the crate its chapters back. That form
cannot express a group and cannot be exhaustive, so a marker may not mix
the two — one that does refuses rather than half-applying either.

One line under a group's blurb is derived rather than authored: what the
group **rests on**. A chapter's header may say which concept pages a
reader needs first — `presupposes`, an edge to `x0k:wiki/<stem>` — and
the group's line is the union of its chapters' edges, once each in the
order first met, each linked at the page's own title when the
publication ships the page. It is the second motive behind the table
above: not what the code does but what a reader has to already
understand for the chapter to make sense, which the operator put as
*mapping our impl corpus to fundamental concepts in CS*. A concept a
chapter presupposes and the publication does not ship is printed as
its bare stem, unlinked, and noted in the report: that list is the
wiki's writing queue, and the page does not pretend a link.

Three refusals stand around the page, and each one closes a way for it
to say less than the repository holds. A publication with documents or
modules to list and **no marker** refuses — a publication with no contents
map is the silence the marker exists to break, and it is the same
refusal the module table used to make. A **second marker**, including one in another authored page, refuses: the
map has one home. And a shipped document with **no `x0k:summary`**
refuses, naming the document. The alternative was to fall back to the
title, which is already the link text — a line that reads as a
description and carries no information, printed for exactly the
document nobody has described yet. The fix is one line in that
document's own header, which is where the sentence belonged anyway;
a module with no `rdfs:comment` refuses for the same reason.

<a name="chunk-write-readme-contents"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#write-readme-contents`</sub>

```rust {#write-readme-contents}
/// The marker an authored publication page carries where its contents map goes.
/// An HTML comment: hidden in every rendered README, unambiguous to find.
const CONTENTS_MARKER: &str = "<!-- x0k:contents";

/// One named group of the contents page: the heading verbatim from the
/// marker, the one-line blurb under it, and the `<area>/<stem>` members it
/// claims, in the order it names them.
#[derive(Debug, PartialEq)]
struct ContentsGroup {
    heading: String,
    blurb: Option<String>,
    members: Vec<String>,
}

/// What a marker says about the page beneath it. `Groups` is the concept
/// form — named groups with explicit, exhaustive membership. `Spine` is the
/// older per-area reading order, which reorders but never selects; an empty
/// one is a bare `<!-- x0k:contents -->`. A marker declares one or the other.
#[derive(Debug, PartialEq)]
enum ContentsPlan {
    Spine(Vec<(String, Vec<String>)>),
    Groups(Vec<ContentsGroup>),
}

/// A parsed contents marker: the README lines it occupies (`start`..`end`)
/// and the plan it declares.
#[derive(Debug)]
struct ContentsMarker {
    start: usize,
    end: usize,
    plan: ContentsPlan,
}

/// Find the README's one contents marker and parse the plan it carries. Two
/// markers refuse (the page has one home) and so does one that never closes;
/// no marker at all is `None`, and the caller decides whether this
/// publication was allowed to omit it.
fn find_contents_marker(lines: &[&str]) -> Result<Option<ContentsMarker>> {
    let hits: Vec<usize> = lines
        .iter()
        .enumerate()
        .filter(|(_, l)| l.trim_start().starts_with(CONTENTS_MARKER))
        .map(|(i, _)| i)
        .collect();
    if hits.len() > 1 {
        bail!(
            "the README carries {} `{CONTENTS_MARKER} -->` markers; the contents \
             page has exactly one home",
            hits.len()
        );
    }
    let Some(start) = hits.first().copied() else {
        return Ok(None);
    };
    let mut spine: Vec<(String, Vec<String>)> = Vec::new();
    let mut groups: Vec<ContentsGroup> = Vec::new();
    // A blurb belongs to the heading it follows, so the parser remembers
    // whether the last line it took was one.
    let mut under_heading = false;
    let mut end = start + 1;
    // `<!-- x0k:contents -->` on one line carries no plan; otherwise every
    // line up to the closing `-->` is a heading, a blurb, a member, or an
    // `<area>: <stem> …` spine line.
    if !lines[start].trim_end().ends_with("-->") {
        loop {
            let Some(line) = lines.get(end) else {
                bail!("the README's `{CONTENTS_MARKER}` marker is never closed with `-->`");
            };
            end += 1;
            let line = line.trim();
            if line == "-->" {
                break;
            }
            if line.is_empty() {
                continue;
            }
            if let Some(heading) = line.strip_prefix("# ") {
                groups.push(ContentsGroup {
                    heading: heading.trim().to_string(),
                    blurb: None,
                    members: Vec::new(),
                });
                under_heading = true;
                continue;
            }
            if let Some(blurb) = line.strip_prefix("> ") {
                let Some(group) = groups.last_mut().filter(|_| under_heading) else {
                    bail!(
                        "the contents marker's blurb line `{line}` does not sit directly \
                         under a `# ` group heading"
                    );
                };
                group.blurb = Some(blurb.trim().to_string());
                under_heading = false;
                continue;
            }
            under_heading = false;
            if let Some((area, stems)) = line.split_once(':') {
                spine.push((
                    area.trim().to_string(),
                    stems.split_whitespace().map(str::to_string).collect(),
                ));
                continue;
            }
            let Some(group) = groups.last_mut() else {
                bail!(
                    "the contents marker's line `{line}` is neither a `# ` group heading \
                     nor an `<area>: <stem> …` reading order"
                );
            };
            let mut parts = line.split('/');
            match (parts.next(), parts.next(), parts.next()) {
                (Some(a), Some(s), None) if !a.is_empty() && !s.is_empty() => {}
                _ => bail!(
                    "the contents marker's group member `{line}` is not `<area>/<stem>`; a \
                     bare stem is unambiguous only inside one area, and a group crosses areas"
                ),
            }
            group.members.push(line.to_string());
        }
    }
    // Group membership is exhaustive and a spine is not, so a marker holding
    // both is two different promises about the same page.
    if !spine.is_empty() && !groups.is_empty() {
        bail!(
            "the contents marker mixes `# ` groups with `<area>: <stem> …` reading-order \
             lines; a marker declares one form or the other, because groups are exhaustive \
             and a reading order is not"
        );
    }
    let plan = if groups.is_empty() {
        ContentsPlan::Spine(spine)
    } else {
        ContentsPlan::Groups(groups)
    };
    Ok(Some(ContentsMarker { start, end, plan }))
}

/// The name a contents group calls a document by. Bare stems collide once a
/// group spans areas, so membership is written `<area>/<stem>`.
fn doc_member_key(rel: &Path) -> String {
    format!("{}/{}", doc_area(rel), doc_stem(rel))
}

/// One entry of the page: the document's title as the link, and its own
/// header `x0k:summary` as the sentence. A document that does not say what it
/// is about cannot be listed — the fallback would be its title printed
/// twice, which reads as a description and carries no information.
fn contents_entry(doc: &LiterateDoc) -> Result<String> {
    let summary = doc
        .summary
        .as_deref()
        .map(str::trim)
        .filter(|s| !s.is_empty())
        .ok_or_else(|| {
            anyhow!(
                "literate document {} ships with no `x0k:summary` in its header — \
                 the contents page is written from the documents, so a document \
                 that does not say what it is about cannot be listed",
                doc.rel.display()
            )
        })?;
    Ok(format!(
        "- [{}]({}) — {}\n",
        doc.title,
        doc.rel.display(),
        summary
    ))
}

/// The concept pages the publication ships, by id → (title, projected
/// path): what a *rests on* line links. The title is the page's own `#`
/// heading, since the page is a projected document with one.
fn concept_pages(projected: &[ProjectedDoc]) -> BTreeMap<String, (String, String)> {
    projected
        .iter()
        .filter(|d| d.reference.starts_with("x0k:wiki/"))
        .map(|d| {
            let title = heading_title(&strip_header(&d.text), &d.rel);
            (d.reference.clone(), (title, d.rel.to_string_lossy().to_string()))
        })
        .collect()
}

/// The *rests on* line under a group's blurb: the concept pages its
/// chapters `presuppose`, once each in first-seen order, linked at their
/// own titles when the publication ships them and named by their stem
/// when it does not — the second kind is noted in `unpublished`, once.
/// `None` when no chapter of the group presupposes anything.
fn rests_on_line(
    members: &[&LiterateDoc],
    concepts: &BTreeMap<String, (String, String)>,
    unpublished: &mut Vec<String>,
) -> Option<String> {
    let mut ids: Vec<&str> = Vec::new();
    for doc in members {
        for id in &doc.presupposes {
            if !ids.contains(&id.as_str()) {
                ids.push(id);
            }
        }
    }
    if ids.is_empty() {
        return None;
    }
    let items: Vec<String> = ids
        .iter()
        .map(|id| match concepts.get(*id) {
            Some((title, rel)) => format!("[{title}]({rel})"),
            None => {
                if !unpublished.iter().any(|u| u == id) {
                    unpublished.push(id.to_string());
                }
                id.rsplit('/').next().unwrap_or(id).to_string()
            }
        })
        .collect();
    Some(format!("*rests on:* {}\n\n", items.join(" · ")))
}

/// Render the concept groups the marker names. The heading is the group's,
/// verbatim — the crate a chapter backs stays visible in the link's own path,
/// and is no longer what the page is organized by. Membership is exhaustive
/// in both directions: a member the publication does not ship refuses, a
/// shipped document no group names refuses, and a document two groups claim
/// refuses. A contents page either accounts for every chapter or it does not
/// render. Under each group's blurb, what its chapters *rest on*; the lead
/// over the groups says so only when some group does.
fn render_by_group(
    docs: &[LiterateDoc],
    groups: &[ContentsGroup],
    concepts: &BTreeMap<String, (String, String)>,
    unpublished: &mut Vec<String>,
) -> Result<String> {
    let shipped: BTreeMap<String, &LiterateDoc> =
        docs.iter().map(|d| (doc_member_key(&d.rel), d)).collect();
    let mut claimed: BTreeMap<&str, &str> = BTreeMap::new();
    let any_rests_on = groups.iter().any(|g| {
        g.members
            .iter()
            .any(|m| shipped.get(m.as_str()).is_some_and(|d| !d.presupposes.is_empty()))
    });
    let mut out = format!(
        "{SHIPS_LEAD}{}\n\n",
        if any_rests_on { SHIPS_LEAD_RESTS_ON } else { "." }
    );
    for group in groups {
        out.push_str(&format!("### {}\n\n", group.heading));
        if let Some(blurb) = group.blurb.as_deref() {
            out.push_str(blurb);
            out.push_str("\n\n");
        }
        let members: Vec<&LiterateDoc> =
            group.members.iter().filter_map(|m| shipped.get(m.as_str()).copied()).collect();
        if let Some(line) = rests_on_line(&members, concepts, unpublished) {
            out.push_str(&line);
        }
        for member in &group.members {
            let Some(doc) = shipped.get(member.as_str()) else {
                bail!(
                    "the contents marker's group `{}` names `{member}`, which this \
                     publication does not ship",
                    group.heading
                );
            };
            if let Some(first) = claimed.insert(member.as_str(), group.heading.as_str()) {
                bail!(
                    "the contents marker names `{member}` twice: in group `{first}` and in \
                     group `{}`; a shipped document belongs to exactly one group",
                    group.heading
                );
            }
            out.push_str(&contents_entry(doc)?);
        }
        out.push('\n');
    }
    let unclaimed: Vec<&str> = shipped
        .keys()
        .map(String::as_str)
        .filter(|k| !claimed.contains_key(k))
        .collect();
    if !unclaimed.is_empty() {
        bail!(
            "the contents marker's groups name no place for {} shipped document(s): {} — \
             every shipped document belongs to exactly one group, so a chapter cannot drop \
             out of the book unseen",
            unclaimed.len(),
            unclaimed.join(", ")
        );
    }
    Ok(out)
}

/// Render the older per-area form: every shipped document under its area,
/// the areas the spine names leading in the order it names them and the rest
/// following by path, each area heading under the crate its chapters back.
/// The spine selects nothing — a document it does not name still ships — so
/// a name that ships nothing is stale, and stale is silent unless it refuses.
fn render_by_area(
    docs: &[LiterateDoc],
    order: &[(String, Vec<String>)],
    layout: &CorpusLayout,
) -> Result<String> {
    // Group by area directory, keeping the path order discovery produced.
    let mut areas: Vec<(String, Vec<&LiterateDoc>)> = Vec::new();
    for doc in docs {
        let area = doc_area(&doc.rel);
        match areas.iter_mut().find(|(a, _)| *a == area) {
            Some((_, members)) => members.push(doc),
            None => areas.push((area, vec![doc])),
        }
    }
    for (area, _) in order {
        if !areas.iter().any(|(a, _)| a == area) {
            bail!(
                "the contents marker names area `{area}`, which this publication \
                 ships no documents from"
            );
        }
    }
    // Stable, so the areas the marker does not name keep their path order.
    areas.sort_by_key(|(a, _)| order.iter().position(|(o, _)| o == a).unwrap_or(usize::MAX));

    let mut out = String::new();
    for (area, members) in areas.iter_mut() {
        let spine: &[String] = order
            .iter()
            .find(|(a, _)| a == area)
            .map(|(_, s)| s.as_slice())
            .unwrap_or_default();
        for stem in spine {
            if !members.iter().any(|d| doc_stem(&d.rel) == *stem) {
                bail!(
                    "the contents marker's reading order for area `{area}` names \
                     `{stem}`, which this publication does not ship"
                );
            }
        }
        members.sort_by_key(|d| {
            spine.iter().position(|s| *s == doc_stem(&d.rel)).unwrap_or(usize::MAX)
        });
        // The area heads its own section under the crate its chapters back;
        // an area whose documents name no single crate heads under its path.
        let crates: BTreeSet<&str> = members.iter().filter_map(|d| d.crate_name.as_deref()).collect();
        // Under its own directory when its documents share one — a chapter
        // a collection filed outside the implementation root is headed
        // where it lives, not where our corpus would have put it.
        let parents: BTreeSet<&Path> = members.iter().filter_map(|d| d.rel.parent()).collect();
        let crates: Vec<&str> = crates.into_iter().collect();
        let heading = match (crates.as_slice(), parents.len()) {
            ([one], _) => format!("`{one}`"),
            (_, 1) => format!("`{}/`", parents.iter().next().unwrap().display()),
            _ => format!("`{}/{area}/`", layout.implementation_root().display()),
        };
        out.push_str(&format!("### {heading}\n\n"));
        for doc in members.iter() {
            out.push_str(&contents_entry(doc)?);
        }
        out.push('\n');
    }
    Ok(out)
}

/// Render the contents page: what the repository affords, when the
/// publication names any affordance (§ "Each affordance, as a row of the
/// contents page"); the documents under whichever plan the marker declared,
/// each group resting on the concept pages in `concepts` (ids the
/// publication does not ship are collected in `unpublished`); then the
/// shipped vocabulary modules, each described by its own module fact's
/// `rdfs:comment`.
#[allow(clippy::too_many_arguments)] // the page's inputs, named; a struct would only rename the list
fn render_contents(
    docs: &[LiterateDoc],
    plan: &ContentsPlan,
    modules: &[VocabModule],
    modules_rel: &Path,
    affordances: &[AffordanceRecord],
    icons: Option<&Icons>,
    concepts: &BTreeMap<String, (String, String)>,
    unpublished: &mut Vec<String>,
    layout: &CorpusLayout,
) -> Result<String> {
    let mut out = render_affordances(affordances, icons);
    out.push_str(&match plan {
        ContentsPlan::Groups(groups) => render_by_group(docs, groups, concepts, unpublished)?,
        ContentsPlan::Spine(order) => render_by_area(docs, order, layout)?,
    });

    if !modules.is_empty() {
        out.push_str("### Vocabulary modules\n\n");
        for m in modules {
            let comment = m
                .comment
                .as_deref()
                .map(str::trim)
                .filter(|c| !c.is_empty())
                .ok_or_else(|| {
                    anyhow!(
                        "vocabulary module `{}` carries no `rdfs:comment` — the contents \
                         page is written from the module fact, so a module that does not \
                         say what it is cannot be listed",
                        m.name
                    )
                })?;
            out.push_str(&format!(
                "- [`{dir}/{name}.ttl`]({dir}/{name}.ttl) — {comment}\n",
                dir = modules_rel.display(),
                name = m.name
            ));
        }
        out.push('\n');
    }
    Ok(out.trim_end_matches('\n').to_string())
}

/// Replace the authored pages' single contents marker with the generated map, writing
/// the icons its affordance rows and their pages show. A projection with
/// documents, modules or affordances to list and no marker refuses: the
/// alternative is a public map that silently says less than the
/// repository ships.
#[allow(clippy::too_many_arguments)]
fn write_readme_contents(
    output_dir: &Path,
    publication_pages: &[PathBuf],
    docs: &[LiterateDoc],
    modules: &[VocabModule],
    modules_rel: &Path,
    affordances: &[AffordanceRecord],
    icons: Option<&Icons>,
    projected: &[ProjectedDoc],
    report: &mut RepoProjectReport,
    layout: &CorpusLayout,
) -> Result<()> {
    let mut contents_page = None;
    for page in publication_pages {
        let path = output_dir.join(page);
        let text = std::fs::read_to_string(&path)
            .with_context(|| format!("reading publication page {}", page.display()))?;
        let text = match expand_affordance_links(&text, affordances, icons)
            .with_context(|| format!("publication page {}", page.display()))?
        {
            Some(expanded) => {
                std::fs::write(&path, &expanded)?;
                expanded
            }
            None => text,
        };
        let lines: Vec<&str> = text.split_inclusive('\n').collect();
        if let Some(marker) = find_contents_marker(&lines)? {
            if contents_page.is_some() {
                bail!("the publication carries a second contents marker; the map has one home");
            }
            contents_page = Some((path, text, marker));
        }
    }
    let Some((path, text, marker)) = contents_page else {
        if docs.is_empty() && modules.is_empty() && affordances.is_empty() {
            return Ok(());
        }
        bail!(
            "the publication ships {} literate document(s), {} vocabulary module(s) and \
             {} affordance(s) but its authored pages carry no `{CONTENTS_MARKER} -->` marker to \
             write the contents page into",
            docs.len(),
            modules.len(),
            affordances.len()
        );
    };
    let lines: Vec<&str> = text.split_inclusive('\n').collect();
    let concepts = concept_pages(projected);
    let mut unpublished = Vec::new();
    let contents = render_contents(
        docs,
        &marker.plan,
        modules,
        modules_rel,
        affordances,
        icons,
        &concepts,
        &mut unpublished,
        layout,
    )?;
    for id in &unpublished {
        tracing::info!(concept = %id, "region_repo.concept.unpublished");
    }
    report.unpublished_concepts = unpublished;
    write_icons(output_dir, affordances, icons, report)?;
    let mut out = String::new();
    out.extend(lines[..marker.start].iter().copied());
    out.push_str(&contents);
    out.push('\n');
    out.extend(lines[marker.end..].iter().copied());
    std::fs::write(&path, out).context("writing the publication contents page")?;
    tracing::info!(
        documents = docs.len(),
        modules = modules.len(),
        affordances = affordances.len(),
        "region_repo.readme.contents_written"
    );
    Ok(())
}
```

Finally the overlay goes back over the projector's output, and the
result is committed: a root commit for a fresh repository, or one
commit on top of the existing history — none at all when the
re-projection changed nothing, so an idle publish leaves no empty
commit and `committed` says which happened.

<a name="chunk-restore-overlay-and-commit"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#restore-overlay-and-commit`</sub>

```rust {#restore-overlay-and-commit}
if organized_repository_layout(&env)? {
    let reach = Reach::read(workspace, &layout, vocabulary, &env.id, &overlay);
    organize_repository(output_dir, &mut report, &mut path_map, &layout, &reach)?;
    emit_provenance(output_dir, &env.id, &path_map, &report, &license,
        license_source, &source_licenses)?;
}
// After the relayout, and for one reason: the wrapper carries the
// repository's own README as its registry page, and the relayout rewrites
// every Markdown link relative to a file's new home. Emitting the copy
// afterwards is what keeps the two pages the same page.
if let Some(plan) = &prebuilt {
    emit_prebuilt(output_dir, plan, &license, opts.emit_github)?;
}
if let Some(stash) = stash {
    restore_overlay(output_dir, &stash)?;
}

if opts.git_init {
    report.committed = if existing_repo {
        git_commit_projection(output_dir, &env.id, &report)
            .context("committing the re-projection into the existing repo")?
    } else {
        git_init_commit(output_dir, &env.id, &report)
            .context("git init/commit of the projected repo")?;
        true
    };
}

Ok(report)
```

## Reading the header

`x0k:overlay` entries are validated as plain repo-relative paths: no
absolute paths, no `..`, no trailing slash (a directory is named by its
bare path), and never `.git` or `PROVENANCE.json`, which the projector
owns. A bad entry refuses the projection rather than silently
preserving something the publication did not mean.

<a name="chunk-overlay-paths"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#overlay-paths`</sub>

```rust {#overlay-paths}
/// `path` made absolute against the current directory, its `.` and `..`
/// resolved by name — the directory may not exist yet, so it cannot be
/// canonicalized; a root reached through a symlink is matched by its
/// canonical spelling where the tangler's paths are compared.
fn absolute_dir(path: &Path) -> Result<PathBuf> {
    let mut out = PathBuf::new();
    for part in std::path::absolute(path)?.components() {
        match part {
            std::path::Component::ParentDir => {
                out.pop();
            }
            std::path::Component::CurDir => {}
            other => out.push(other),
        }
    }
    Ok(out)
}

/// Read the `x0k:overlay` list from the publication header and validate each
/// entry as a plain projected-repo-relative path (no absolute paths, no `..`,
/// no trailing slash — a directory is named by its bare path).
fn overlay_paths(env: &Colophon) -> Result<Vec<String>> {
    let mut out = Vec::new();
    for raw in header_literals(env, "x0k:overlay") {
        let p = raw.trim().trim_end_matches('/').to_string();
        let path = Path::new(&p);
        if p.is_empty()
            || path.is_absolute()
            || path.components().any(|c| {
                matches!(
                    c,
                    std::path::Component::ParentDir | std::path::Component::RootDir
                )
            })
            || p == "." || p == ".git" || p == "PROVENANCE.json"
        {
            bail!("`x0k:overlay` entry `{raw}` is not a plain projected-repo-relative path");
        }
        if !out.contains(&p) {
            out.push(p);
        }
    }
    Ok(out)
}
```

## The publication's build policy

A projected repository is built with something, pinned to something,
and checked against something, and none of it is the projector's to
decide. Which toolchain CI runs, the oldest Rust the manifests promise,
which Git revisions a dependency may come from, what the supply-chain
check allows, which marks a row of the contents page shows: each is a
choice a publisher makes for their own repository, so each is something
the publication states. The projector reads the statement, and where a
publication states nothing it takes the neutral answer — the one that
adds no claim the publisher did not make.

| What | Stated by | Neutral when unstated |
| --- | --- | --- |
| The toolchain floor (`rust-version`) | `x0k:rustVersion "1.89"` | the source workspace's own `[workspace.package] rust-version`, else none |
| The pinned toolchain (`rust-toolchain.toml`) | `x0k:rustToolchain "1.95.0"` | the source workspace's own `rust-toolchain.toml` as found, else none |
| The Git sources a dependency may take | `x0k:gitPin "<url>?rev=<commit>"`, once per pin | none: a Git dependency is refused |
| The supply-chain policy (`deny.toml`) | a chunk the publication routes to `deny.toml` | none, and no `cargo deny` step |
| The marks a row shows beside its status | `x0k:marks <document>, …` | none: a row shows only an affordance's own icon |
| The branch a publish pushes | `x0k:publishBranch "main"` ([publishing](publishing.md)) | the remote's default branch |
| Where a publish pushes | `x0k:publishRemote "<url>"`, or `--remote` for one run ([publishing](publishing.md)) | the publication's `x0k:repository`, else the `x0k:publishedOn` surface mapped in `config/x0k-tangle.toml`, else none: `--really` refuses |
| The registry a publish uploads crates to | `x0k:publishRegistry "crates.io"` ([publishing](publishing.md)) | none: no crate is uploaded |
| The licence | `x0k:license`, any SPDX expression (above) | none: the projection refuses |
| The crates a plain build leaves out (`default-members`) | `x0k:buildsApart software-module:<crate>, …`, each a crate `publishes` names | none: every crate is a default member |

The scalars are header statements, one value each, because a header is
where a publication already says what it is released under and where it
lives. The supply-chain policy is a table, too long and too commented
for a header literal, so it is a fenced block in the publication routed
`file="deny.toml"` the way `x0k:overlay` first drafts are routed — but where an
overlay first draft is handed to the public side once, the policy is
regenerated on every projection, because it is the publisher's
standing answer, under review in their corpus, not a file the public
side tends. Its `@generated` line comes off like the MkDocs hook's: the
file reads as the policy itself.

The resolved workspace dependencies are not on the list, because they
were never a choice. A published crate that inherits a key
(`anyhow.workspace = true`) inherits what the workspace it lives in
declares, so the standalone workspace declares exactly that value —
read from the source workspace's own `[workspace.dependencies]`, never
from a table here that mirrors it and drifts from it. A key the source
workspace does not declare refuses, naming it.

<a name="chunk-build-policy"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#build-policy`</sub>

```rust {#build-policy}
/// The projected repository's supply-chain policy file. A publication that
/// routes a chunk here states a policy, and the CI script and workflow run
/// `cargo deny` against it; one that routes none states none.
const SUPPLY_CHAIN_POLICY: &str = "deny.toml";

/// How the projected repository is built, pinned and checked: each item the
/// publication states, or the neutral default where it states nothing.
#[derive(Debug, Clone, Default)]
struct BuildPolicy {
    /// The toolchain floor (`workspace.package.rust-version`): the header's
    /// `x0k:rustVersion`, else the source workspace's own, else none.
    rust_version: Option<String>,
    /// What `rust-toolchain.toml` pins.
    toolchain: Toolchain,
    /// The Git revisions a published crate may depend on (`x0k:gitPin`).
    git_pins: Vec<GitPin>,
    /// The publication tangles its own `deny.toml`.
    supply_chain: bool,
    /// The documents whose sections declare the marks a row shows
    /// (`x0k:marks`), in the order the header names them.
    marks: Vec<String>,
}

/// What the projection pins its toolchain to.
#[derive(Debug, Clone, Default, PartialEq, Eq)]
enum Toolchain {
    /// `x0k:rustToolchain` names a channel; the projector writes its
    /// toolchain file around it.
    Stated(String),
    /// The source workspace pins its own, and the projection carries that
    /// file as found.
    Workspace { file: String, text: String },
    /// Nothing pins one, so the projection pins none.
    #[default]
    Unpinned,
}

/// One Git revision a published crate may depend on: `<url>?rev=<commit>`.
#[derive(Debug, Clone, PartialEq, Eq)]
struct GitPin {
    url: String,
    rev: String,
}

impl GitPin {
    fn parse(raw: &str) -> Result<Self> {
        let refuse = || {
            anyhow!(
                "`x0k:gitPin` entry `{raw}` is not `<url>?rev=<commit>` — a pin names one \
                 repository at one revision"
            )
        };
        let (url, rev) = raw.trim().split_once("?rev=").ok_or_else(refuse)?;
        if url.is_empty()
            || url.contains(char::is_whitespace)
            || rev.is_empty()
            || !rev.chars().all(|c| c.is_ascii_alphanumeric())
        {
            return Err(refuse());
        }
        Ok(Self { url: url.to_string(), rev: rev.to_string() })
    }

    /// The `source` Cargo writes into a lockfile for a package at this pin.
    fn lock_source(&self) -> String {
        format!("git+{}?rev={}#{}", self.url, self.rev, self.rev)
    }
}

impl BuildPolicy {
    /// Read the policy from the publication's header and body, falling back
    /// to the source workspace for the two things a workspace states itself.
    fn read(env: &Colophon, publication: &str, workspace: &Path) -> Result<Self> {
        let rust_version = match header_literal(env, "x0k:rustVersion") {
            Some(floor) => Some(floor),
            None => workspace_rust_version(workspace)?,
        };
        let toolchain = match header_literal(env, "x0k:rustToolchain") {
            Some(channel) => Toolchain::Stated(channel),
            None => workspace_toolchain(workspace)?,
        };
        let git_pins = header_literals(env, "x0k:gitPin")
            .iter()
            .map(|raw| GitPin::parse(raw))
            .collect::<Result<Vec<_>>>()?;
        let supply_chain = routes_a_chunk_to(publication, SUPPLY_CHAIN_POLICY);
        let marks = env.edges.get("x0k:marks").cloned().unwrap_or_default();
        Ok(Self { rust_version, toolchain, git_pins, supply_chain, marks })
    }
}

/// Whether a fenced block in `publication` is routed `file="<target>"`.
/// Read off the fences, not through the tangler's parse, which reads the
/// header in the shipped prefixes alone and so refuses a publication typed
/// in a vocabulary of its own.
fn routes_a_chunk_to(publication: &str, target: &str) -> bool {
    use pulldown_cmark::{CodeBlockKind, Event, Parser, Tag};
    Parser::new(publication).any(|event| {
        matches!(event, Event::Start(Tag::CodeBlock(CodeBlockKind::Fenced(info)))
            if crate::parser::parse_info_string(&info).file.as_deref() == Some(Path::new(target)))
    })
}

/// The source workspace's own toolchain floor, when its root manifest
/// states one.
fn workspace_rust_version(workspace: &Path) -> Result<Option<String>> {
    let path = workspace.join("Cargo.toml");
    let Ok(text) = std::fs::read_to_string(&path) else {
        return Ok(None);
    };
    let doc = text
        .parse::<toml_edit::DocumentMut>()
        .with_context(|| format!("parsing {}", path.display()))?;
    Ok(doc
        .get("workspace")
        .and_then(|w| w.get("package"))
        .and_then(|p| p.get("rust-version"))
        .and_then(|v| v.as_str())
        .map(str::to_string))
}

/// The source workspace's own toolchain file, under either name rustup reads.
fn workspace_toolchain(workspace: &Path) -> Result<Toolchain> {
    for file in ["rust-toolchain.toml", "rust-toolchain"] {
        let path = workspace.join(file);
        if path.is_file() {
            let text = std::fs::read_to_string(&path)
                .with_context(|| format!("reading {}", path.display()))?;
            return Ok(Toolchain::Workspace { file: file.to_string(), text });
        }
    }
    Ok(Toolchain::Unpinned)
}
```

The previous projection's revisions come from the `PROVENANCE.json`
already in the output directory. A missing field is tolerated — an
older projection recorded no `corpus_commit` — so the chain simply
starts where the record does.

<a name="chunk-previous-provenance-field"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#previous-provenance-field`</sub>

```rust {#previous-provenance-field}
/// One string field of the `PROVENANCE.json` already in `output_dir`, if
/// there is one — the previous link in the projected history. Absent
/// fields (an older projection without `corpus_commit`) are tolerated.
fn previous_provenance_field(output_dir: &Path, key: &str) -> Option<String> {
    let text = std::fs::read_to_string(output_dir.join("PROVENANCE.json")).ok()?;
    let json: serde_json::Value = serde_json::from_str(&text).ok()?;
    json.get(key)
        .and_then(|v| v.as_str())
        .filter(|s| !s.is_empty())
        .map(|s| s.to_string())
}
```

## The overlay stash

Overlay paths wait under `target/.overlay-stash` while the regenerated
region is cleared. `target/` is the right place because the clear never
touches it, the repository's `.gitignore` already hides it, and a
rename within one filesystem is atomic and cheap even for a directory
tree. Only entries that actually exist are stashed; the publication may
declare an overlay path the public side has not created yet.

<a name="chunk-overlay-stash"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#overlay-stash`</sub>

```rust {#overlay-stash}
/// Where overlay paths wait while the regenerated region is cleared and
/// rewritten. Lives under `target/` (never cleared, git-ignored) so a rename
/// stays on one filesystem.
const OVERLAY_STASH: &str = "target/.overlay-stash";

/// Overlay paths moved aside for the duration of a re-projection.
struct OverlayStash {
    root: PathBuf,
    /// The overlay entries that existed and were moved, repo-relative.
    stashed: Vec<String>,
}

/// Move every existing overlay path out of the way.
fn stash_overlay(output_dir: &Path, overlay: &[String]) -> Result<OverlayStash> {
    let root = output_dir.join(OVERLAY_STASH);
    if root.exists() {
        std::fs::remove_dir_all(&root)?;
    }
    let mut stashed = Vec::new();
    for rel in overlay {
        let src = output_dir.join(rel);
        if !src.exists() {
            continue;
        }
        let dst = root.join(rel);
        if let Some(parent) = dst.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::rename(&src, &dst)
            .with_context(|| format!("stashing overlay path {rel}"))?;
        tracing::info!(path = %rel, "region_repo.overlay.stashed");
        stashed.push(rel.clone());
    }
    Ok(OverlayStash { root, stashed })
}
```

Restoring replaces whatever the projector wrote at an overlay path —
the corpus never wins over the overlay — and removes the stash root so
a clean projection leaves no trace of the mechanism.

<a name="chunk-restore-overlay"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#restore-overlay`</sub>

```rust {#restore-overlay}
/// Put the stashed overlay paths back, replacing anything the projector
/// wrote at those paths — the overlay is preserved exactly as found.
fn restore_overlay(output_dir: &Path, stash: &OverlayStash) -> Result<()> {
    for rel in &stash.stashed {
        let dest = output_dir.join(rel);
        if dest.is_dir() {
            std::fs::remove_dir_all(&dest)?;
        } else if dest.exists() {
            std::fs::remove_file(&dest)?;
        }
        if let Some(parent) = dest.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::rename(stash.root.join(rel), &dest)
            .with_context(|| format!("restoring overlay path {rel}"))?;
        tracing::info!(path = %rel, "region_repo.overlay.restored");
    }
    if stash.root.exists() {
        std::fs::remove_dir_all(&stash.root)?;
    }
    Ok(())
}
```

<a name="chunk-clear-regenerated-region"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#clear-regenerated-region`</sub>

```rust {#clear-regenerated-region}
/// Remove everything in `output_dir` except `.git` and `target/` — the
/// regenerated region is authoritative from the corpus, so nothing a prior
/// projection wrote may linger past a re-projection.
fn clear_regenerated_region(output_dir: &Path) -> Result<()> {
    for entry in std::fs::read_dir(output_dir)? {
        let entry = entry?;
        let name = entry.file_name();
        if name == ".git" || name == "target" {
            continue;
        }
        let path = entry.path();
        if entry.file_type()?.is_dir() {
            std::fs::remove_dir_all(&path)
                .with_context(|| format!("clearing {}", path.display()))?;
        } else {
            std::fs::remove_file(&path)
                .with_context(|| format!("clearing {}", path.display()))?;
        }
    }
    Ok(())
}
```

## Header keys the colophon does not own

Member URIs are split by their kind prefix: `x0k:software-module/`
names a crate (an `excludes` entry may carry a `#feature` suffix
naming the severance, and only the crate name matters here) and
`x0k:ontology-module/` names a vocabulary module. Everything else a
membership edge names is a *document*, by its id, and the id may be in
any namespace the vocabulary declares — ours (`x0k:design/…`,
`x0k:wiki/…`), or a collection's own (`acme:report/q3`, under
`--vocabulary`). That is what lets a collection that is not ours be
published: its documents are named the way it names them, and found by
the id their headers declare
([§ "Documents the publication names"](#documents-the-publication-names)).

Which documents an edge may name differs by edge. `publishes` and
`entryPoint` name documents that cross. `excludes` names a literate
chapter held back: in our namespace that is an `x0k:implementation/`
id and nothing else — any other `x0k:` id there is a mistake to name,
and refused — while in a collection's own namespace the projector
cannot tell a chapter by its prefix, so the id is matched against the
chapters' own headers like any other, and one that matches no chapter
is refused for severing nothing. An id in no namespace the vocabulary
declares is refused on every edge, saying so.

A header spells the `#` that opens a fragment as `%23`, because the id's
IRI already holds its one fragment (`https://0k.computer/ontology#design/…`),
so the edge reaches this reader as `x0k:software-module/foo%23bar`.
`member_names` reads that first `%23` as the separator before it splits,
and from then on every member is in the `<id>#<fragment>` spelling the
transclusion reference and the refusals use.

<a name="chunk-member-names"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#member-names`</sub>

```rust {#member-names}
/// The members a membership edge names, split by kind.
#[derive(Debug, Default)]
struct Members {
    crates: Vec<String>,
    modules: Vec<String>,
    /// Literate documents held back, by the full `x0k:implementation/…` URI.
    /// Kept whole rather than stripped: the match is against a document's own
    /// header id, which is the identity that survives a file move.
    docs: Vec<String>,
    /// Documents the publication selects — whole, or one section of one.
    /// Only `publishes` fills this.
    documents: Vec<DocSelection>,
    /// Features this publication severs, by crate and feature name. Only
    /// `severs` fills this.
    severed: Vec<Severance>,
}

/// One declared feature severance: `x0k:software-module/<crate>#<feature>`.
///
/// A severance is NOT an `excludes` entry, and the distinction is what
/// `excludes` means to everything that reads it: every member of that list
/// is a part which does NOT TRAVEL, and the projection records it so a
/// receiver can account for each absence against the tree. A severed
/// feature travels — the crate ships, the feature ships declared, and
/// unless a document exclusion fires too, so does the source. Naming it
/// under `excludes` would make the residency closure read a published
/// crate as held back (`publication-is-the-shipping-unit` §9, "Two facts,
/// two edges").
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
struct Severance {
    krate: String,
    feature: String,
}

/// A header's member id with its fragment separator written back as `#`:
/// the Turtle spells it `%23`, since the id's IRI holds its own fragment.
/// An id already in the `#` spelling is returned as it came.
fn fragment_separator(u: &str) -> String {
    match u.split_once("%23") {
        Some((id, fragment)) if !u.contains('#') => format!("{id}#{fragment}"),
        _ => u.to_string(),
    }
}

/// Read a membership edge (`publishes`, `excludes`, `entryPoint`): crates
/// lose their `x0k:software-module/` prefix (and any `#feature` suffix),
/// vocabulary modules their `x0k:ontology-module/` prefix, and — under
/// `excludes` only — literate documents keep their whole URI. Any other id
/// under `publishes` or `entryPoint`, in a namespace `vocabulary`
/// declares, is a document selection.
fn member_names(uris: Option<&Vec<String>>, edge: &str, vocabulary: &Vocabulary) -> Result<Members> {
    let mut out = Members::default();
    for u in uris.into_iter().flatten() {
        let u = &fragment_separator(u);
        if let Some(c) = u.strip_prefix(SOFTWARE_MODULE_PREFIX) {
            // The fragment is the feature, and where it is legal is the
            // whole point. This used to be `split('#').next()` on every
            // edge, which silently dropped the fragment — so
            // `excludes: [x0k:software-module/foo#bar]` excluded the ENTIRE
            // crate `foo` while reading, to its author, like a severance of
            // one feature. Severance has its own edge; a fragment anywhere
            // else is a mistake to name, never a suffix to discard.
            match (edge, c.split_once('#')) {
                ("severs", Some((krate, feature))) => {
                    if feature.is_empty() {
                        bail!("`severs` member `{u}` has an empty feature fragment");
                    }
                    out.severed.push(Severance {
                        krate: krate.to_string(),
                        feature: feature.to_string(),
                    });
                }
                ("severs", None) => bail!(
                    "`severs` member `{u}` carries no `#<feature>` fragment; a \
                     severance names one feature of one crate, and a member \
                     without a fragment would sever the crate itself, which is \
                     what `excludes` is for"
                ),
                (_, Some(_)) => bail!(
                    "`{edge}` member `{u}` carries a `#<feature>` fragment; only \
                     `severs` names a feature. Under `{edge}` the fragment used \
                     to be dropped silently, which excluded or published the \
                     whole crate while reading like one feature"
                ),
                (_, None) => out.crates.push(c.to_string()),
            }
        } else if let Some(m) = u.strip_prefix(ONTOLOGY_MODULE_PREFIX) {
            out.modules.push(m.to_string());
        } else if u.starts_with(IMPLEMENTATION_DOC_PREFIX) && edge != "publishes" {
            // A severance, or (under `publishes`, below) a selection. A
            // chapter that tangles into a Cargo crate is not selected — it
            // follows the crate — and the literate set refuses one named
            // there; a chapter that tangles to anything else has no crate
            // to follow, and naming it is how it ships. Anywhere else a
            // chapter id would read as a membership nobody honours.
            if edge != "excludes" {
                bail!(
                    "`{edge}` member `{u}` is a literate document; documents are \
                     not selected but follow the crate they tangle to, so only \
                     `excludes` may name one"
                );
            }
            out.docs.push(u.clone());
        } else if matches!(edge, "publishes" | "entryPoint") {
            // A document, addressed the way the format already addresses
            // one: the transclusion reference `<id>#<heading-path>`, with
            // no anchor meaning the whole document. One address, two
            // directions — the string that pulls a section into a document
            // is the string that projects one out of a region. The id is in
            // any namespace a loaded module declares.
            let id: EntityId = vocabulary.parse_id(u).map_err(|e| {
                anyhow!(
                    "`{edge}` member `{u}` is not a document id in any namespace the \
                     vocabulary declares: {e} — a collection's own namespace is \
                     declared by its module, named with `--vocabulary`"
                )
            })?;
            out.documents.push(DocSelection {
                reference: u.clone(),
                id,
            });
        } else if edge == "excludes" && !u.starts_with("x0k:") && vocabulary.parse_id(u).is_ok() {
            // A chapter in a collection's own namespace: its prefix cannot
            // say it is one, so its header does — the literate set's walk
            // matches it by id, and refuses an id no chapter declares.
            out.docs.push(u.clone());
        } else {
            bail!(
                "`{edge}` member `{u}` is not an x0k:software-module/, an \
                 x0k:ontology-module/, (under `excludes`) an \
                 x0k:implementation/ or a chapter in a collection's own \
                 namespace, or (under `publishes`) a document id in a \
                 namespace the vocabulary declares"
            );
        }
    }
    Ok(out)
}
```

The shared header parser owns the document's identity, genus, status and
tangle configuration; every other literal the header states lands in
`Colophon.properties`, keyed by its compact predicate (`x0k:license`,
`x0k:repository`, `x0k:keywords`, `x0k:overlay`). Publication-specific
statements are read from there, by the consumer that owns them. A scalar
is the first value stated; a list is every value, in statement order,
because a Turtle object list (`x0k:keywords "a", "b"`) is the list.

<a name="chunk-header-literal"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#header-literal`</sub>

```rust {#header-literal}
/// Every value the header states for `predicate` (a compact term such as
/// `x0k:keywords`), in statement order — empty when it states none.
fn header_literals(env: &Colophon, predicate: &str) -> Vec<String> {
    env.properties
        .get(predicate)
        .into_iter()
        .flatten()
        .map(|literal| literal.value.trim().to_string())
        .filter(|value| !value.is_empty())
        .collect()
}

/// The one value the header states for `predicate`, when it states one.
fn header_literal(env: &Colophon, predicate: &str) -> Option<String> {
    header_literals(env, predicate).into_iter().next()
}
```

Two statements are structures rather than scalars — the `x0k:palette`
and the `x0k:prebuilt` of [the prebuilt lane](#the-prebuilt-lane) —
and each is one `rdf:JSON` literal whose text is the structure. Both are
read by one function, `header_json`, which refuses a structure stated
twice or stated as anything but JSON. It and the palette's reader,
`header_palette`, live with the `icon` verb in
[`cli-faces.md`](cli-faces.md) § "The icons", because that verb reads a
publication's palette too and ships where this chapter does not; the
projector imports both from there.

## Vendoring a crate

Manifests are read and rewritten through `toml_edit`, so a hand-authored
`Cargo.toml` keeps its layout and comments through the projection; only
the keys the publication act owns change.

<a name="chunk-manifest-readers"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#manifest-readers`</sub>

```rust {#manifest-readers}
/// crates.io metadata sourced from the publication doc.
#[derive(Debug, Clone, Default)]
struct CratesIoMeta {
    repository: Option<String>,
    keywords: Vec<String>,
}

/// Everything the vendoring step needs to rewrite a crate manifest and to
/// judge the `@generated` files that arrive with the crate.
struct VendorCtx<'a> {
    packages: &'a SourcePackages,
    license: &'a str,
    published: &'a BTreeSet<String>,
    excluded: &'a BTreeSet<String>,
    released: &'a BTreeMap<String, String>,
    versions: &'a BTreeMap<String, String>,
    crates_io: &'a CratesIoMeta,
    /// Workspace-relative paths of every document in the projection's
    /// literate set — the sources a vendored `@generated` file may name.
    literate_set: &'a BTreeSet<String>,
    /// Features this publication severs by declaration, by crate.
    declared_severances: &'a BTreeMap<String, BTreeSet<String>>,
    /// The standalone workspace declares a toolchain floor for crates to
    /// inherit.
    rust_version: bool,
    dirs: &'a BTreeMap<String, String>,
}

/// Cargo owns source residency; publication identities remain package names.
/// Metadata reads membership without resolving dependencies or changing a lock.
struct SourcePackages {
    workspace: PathBuf,
    roots: BTreeMap<String, PathBuf>,
    workspace_dependencies: Option<toml_edit::Table>,
    /// The Git revisions the publication pins; a Git dependency at any other
    /// source refuses. Empty until the build policy is read.
    git_pins: Vec<GitPin>,
}

impl SourcePackages {
    /// No packages: what a publication that ships no crate resolves
    /// against. Cargo is never asked — the collection need not be a Cargo
    /// workspace, nor hold a lockfile, to publish its documents.
    fn none(workspace: &Path) -> Result<Self> {
        Ok(Self {
            workspace: workspace.canonicalize()?,
            roots: BTreeMap::new(),
            workspace_dependencies: None,
            git_pins: Vec::new(),
        })
    }

    /// Whether a chapter's `folio:tangleCrate` names a Cargo package: one of
    /// the workspace's members, or any directory holding a manifest — the
    /// second for a collection whose packages were never read because the
    /// publication ships none of them.
    fn is_cargo_target(&self, path: &str) -> bool {
        self.chapter_package(path).is_some() || self.workspace.join(path).join("Cargo.toml").is_file()
    }

    fn read(workspace: &Path) -> Result<Self> {
        let workspace = workspace.canonicalize()?;
        let mut roots = BTreeMap::new();
        let manifest_path = workspace.join("Cargo.toml");
        let mut workspace_dependencies = None;
        if manifest_path.is_file() {
            let doc = std::fs::read_to_string(&manifest_path)?.parse::<toml_edit::DocumentMut>()?;
            workspace_dependencies = doc.get("workspace").and_then(|w| w.get("dependencies"))
                .and_then(|d| d.as_table()).cloned();
            let output = std::process::Command::new("cargo")
                .args(["metadata", "--offline", "--locked", "--no-deps", "--format-version", "1"])
                .arg("--manifest-path").arg(&manifest_path)
                .current_dir(&workspace).output()
                .context("reading Cargo workspace package locations")?;
            if !output.status.success() {
                bail!("Cargo package discovery failed for {}: {}",
                    manifest_path.display(), String::from_utf8_lossy(&output.stderr));
            }
            let metadata: serde_json::Value = serde_json::from_slice(&output.stdout)?;
            let members = metadata["workspace_members"].as_array()
                .context("Cargo metadata has no workspace_members")?;
            for package in metadata["packages"].as_array()
                .context("Cargo metadata has no packages")? {
                if !members.contains(&package["id"]) { continue; }
                let name = package["name"].as_str().context("Cargo package has no name")?;
                let path = package["manifest_path"].as_str()
                    .context("Cargo package has no manifest_path")?;
                let root = Path::new(path).parent().context("package manifest has no parent")?
                    .canonicalize()?;
                if roots.insert(name.to_string(), root).is_some() {
                    bail!("duplicate workspace package name '{name}'");
                }
            }
        } else {
            // Historical source fixtures have no Cargo workspace manifest.
            // Discover their direct child packages, never guess a package's name.
            for entry in std::fs::read_dir(&workspace)? {
                let root = entry?.path();
                let path = root.join("Cargo.toml");
                if !path.is_file() { continue; }
                let doc = std::fs::read_to_string(&path)?.parse::<toml_edit::DocumentMut>()?;
                let name = package_name(&doc, &path)?;
                if roots.insert(name.clone(), root.canonicalize()?).is_some() {
                    bail!("duplicate package name '{name}'");
                }
            }
        }
        Ok(Self { workspace, roots, workspace_dependencies, git_pins: Vec::new() })
    }

    /// The value the source workspace declares for an inherited dependency
    /// key, as the standalone workspace writes it: an inline table in
    /// `toml_edit`'s own spacing, whatever spacing the source used.
    fn workspace_dependency(&self, key: &str) -> Option<String> {
        let mut value = match self.workspace_dependencies.as_ref()?.get(key)? {
            toml_edit::Item::Value(value) => value.clone(),
            toml_edit::Item::Table(table) => {
                toml_edit::Value::InlineTable(table.clone().into_inline_table())
            }
            _ => return None,
        };
        value.decor_mut().clear();
        if let Some(table) = value.as_inline_table_mut() {
            table.fmt();
        }
        Some(value.to_string())
    }

    fn root(&self, name: &str) -> Result<&Path> {
        self.roots.get(name).map(PathBuf::as_path)
            .with_context(|| format!("publication package '{name}' is not a workspace member"))
    }

    fn chapter_package(&self, path: &str) -> Option<String> {
        let source = self.workspace.join(path).canonicalize().ok()?;
        self.roots.iter().find_map(|(name, root)|
            (*root == source).then(|| name.clone()))
    }

    fn manifest(&self, name: &str) -> Result<toml_edit::DocumentMut> {
        let root = self.root(name)?;
        let path = root.join("Cargo.toml");
        let mut doc = std::fs::read_to_string(&path)?.parse::<toml_edit::DocumentMut>()?;
        self.normalize_dependencies(&mut doc, root)?;
        Ok(doc)
    }

    fn normalize_dependencies(&self, doc: &mut toml_edit::DocumentMut, root: &Path) -> Result<()> {
        fn tables(
            packages: &SourcePackages, table: &mut dyn toml_edit::TableLike, root: &Path,
        ) -> Result<()> {
            for kind in ["dependencies", "dev-dependencies", "build-dependencies"] {
                let Some(deps) = table.get_mut(kind).and_then(|d| d.as_table_like_mut()) else {
                    continue;
                };
                for (key, item) in deps.iter_mut() {
                    let Some(dep) = item.as_table_like_mut() else { continue; };
                    let mut dependency_root = root;
                    if dep.get("workspace").and_then(|v| v.as_bool()) == Some(true) {
                        if let Some(shared) = packages.workspace_dependencies.as_ref()
                            .and_then(|d| d.get(key.get())).and_then(|v| v.as_table_like()) {
                            if shared.get("path").is_some() || shared.get("git").is_some() {
                                dep.remove("workspace");
                                for (k, v) in shared.iter() {
                                    if k == "features" {
                                        if let (Some(local), Some(inherited)) = (
                                            dep.get_mut(k).and_then(|v| v.as_array_mut()), v.as_array(),
                                        ) {
                                            for feature in inherited.iter().filter_map(|v| v.as_str()) {
                                                if !local.iter().any(|v| v.as_str() == Some(feature)) {
                                                    local.push(feature);
                                                }
                                            }
                                            continue;
                                        }
                                    }
                                    if dep.get(k).is_none() { dep.insert(k, v.clone()); }
                                }
                                dependency_root = &packages.workspace;
                            }
                        }
                    }
                    if let Some(git) = dep.get("git").and_then(|v| v.as_str()) {
                        let rev = dep.get("rev").and_then(|v| v.as_str());
                        let pinned = dep.get("branch").is_none() && dep.get("tag").is_none()
                            && packages.git_pins.iter()
                                .any(|pin| pin.url == git && Some(pin.rev.as_str()) == rev);
                        if !pinned {
                            bail!("dependency '{key}' takes Git source `{git}`{}, which is not a \
                                revision this publication pins — state it in the publication's \
                                header as `x0k:gitPin \"{git}?rev=<commit>\"` and depend on that `rev`",
                                rev.map(|r| format!(" at `{r}`")).unwrap_or_default());
                        }
                    }
                    let Some(relative) = dep.get("path").and_then(|v| v.as_str()) else { continue; };
                    let manifest = dependency_root.join(relative).join("Cargo.toml");
                    let target = if manifest.is_file() {
                        let target_doc = std::fs::read_to_string(&manifest)?
                            .parse::<toml_edit::DocumentMut>()?;
                        package_name(&target_doc, &manifest)?
                    } else if !packages.workspace.join("Cargo.toml").is_file() {
                        // Legacy refusal fixtures deliberately omit private dependencies.
                        dep.get("package").and_then(|v| v.as_str()).map(str::to_string)
                            .unwrap_or_else(|| Path::new(relative).file_name()
                                .unwrap_or_default().to_string_lossy().to_string())
                    } else {
                        bail!("dependency '{key}' has no manifest at {}", manifest.display());
                    };
                    if let Some(declared) = dep.get("package").and_then(|v| v.as_str()) {
                        if declared != target {
                            bail!("dependency '{key}' declares '{declared}' but {} names '{target}'",
                                manifest.display());
                        }
                    }
                    if manifest.is_file() {
                        if let Some(expected) = packages.roots.get(&target) {
                            if manifest.parent().unwrap().canonicalize()? != *expected {
                                bail!("dependency '{key}' resolves package '{target}' outside its workspace source root");
                            }
                        }
                    }
                    dep.insert("path", toml_edit::value(format!("../{target}")));
                }
            }
            Ok(())
        }
        tables(self, doc.as_table_mut(), root)?;
        if let Some(targets) = doc.get_mut("target").and_then(|t| t.as_table_like_mut()) {
            for (_, target) in targets.iter_mut() {
                if let Some(table) = target.as_table_like_mut() { tables(self, table, root)?; }
            }
        }
        Ok(())
    }
}

fn package_name(doc: &toml_edit::DocumentMut, path: &Path) -> Result<String> {
    doc.get("package").and_then(|p| p.get("name")).and_then(|n| n.as_str())
        .filter(|name| !name.is_empty() && *name != "." && *name != ".." && !name.contains(std::path::MAIN_SEPARATOR))
        .map(str::to_string).with_context(|| format!("{} has no package.name", path.display()))
}

```

The receiver needs the same residency from the other side. A projection
flattens every vendored crate to `<name>/` at its root, wherever the crate
lives in the source tree; a hand-written edit a contributor makes under
`<name>/` has to go back to that crate's real directory, and only Cargo's
own answer — the one the projector vendored from — says where that is. So
the map is offered as it was read, relative to the workspace:

<a name="chunk-source-package-roots"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#source-package-roots`</sub>

```rust {#source-package-roots}
/// Each workspace package's root, relative to `workspace`, by package
/// name: where the projector vendors `<name>/` from. Read the way the
/// projector reads it, so the receiver routes an edit back to the
/// directory the crate came out of.
pub(crate) fn source_package_roots(workspace: &Path) -> Result<BTreeMap<String, PathBuf>> {
    let packages = SourcePackages::read(workspace)?;
    Ok(packages
        .roots
        .iter()
        .map(|(name, root)| {
            let rel = root.strip_prefix(&packages.workspace).unwrap_or(root);
            (name.clone(), rel.to_path_buf())
        })
        .collect())
}
```

A shipped crate can sit inside another shipped crate's source, as a
plugin's test app sits in the plugin's directory. It keeps that place in
the projection: it is vendored under the outer crate's directory at the
same relative path, the outer crate's copy leaves it out, and it is a
workspace member there. Path dependencies between crates are written for
siblings, `../<crate>`, and then fitted to where each crate sits, so a
nested crate's reach its crates from one directory deeper. A chapter that
generates the nested crate's manifest has that manifest projected with
it, as it has its own crate's.

<a name="chunk-crate-layout"></a><sub>[`src/region_repo/crate_layout.rs`](../../crates/x0k-tangle/src/region_repo/crate_layout.rs) · `#crate-layout`</sub>

```rust {#crate-layout file="src/region_repo/crate_layout.rs"}
//! Where each shipped crate sits in the projection: at the projection's top
//! under its name, or, nested inside another shipped crate's source, under that
//! crate's place; the paths between them; and the organized layout's moves.

use std::collections::BTreeMap;
use std::path::{Component, Path, PathBuf};

use super::OrganizedRoots;

/// Each shipped crate's directory in the projection, before the relayout. A
/// crate whose source lies inside another shipped crate's sits under that
/// crate's directory at the same relative path; every other crate sits at the
/// top, under its name.
pub(super) fn crate_dirs(crates: &[String], roots: &BTreeMap<String, PathBuf>) -> BTreeMap<String, String> {
    fn dir(name: &str, crates: &[String], roots: &BTreeMap<String, PathBuf>) -> String {
        let Some(root) = roots.get(name) else { return name.to_string() };
        let parent = crates.iter()
            .filter(|other| other.as_str() != name)
            .filter_map(|other| Some((other, roots.get(other)?)))
            .filter(|(_, other_root)| root.starts_with(other_root) && root != *other_root)
            .max_by_key(|(_, other_root)| other_root.components().count());
        match parent {
            Some((other, other_root)) => {
                let within = root.strip_prefix(other_root).unwrap_or(root);
                format!("{}/{}", dir(other, crates, roots), within.to_string_lossy())
            }
            None => name.to_string(),
        }
    }
    crates.iter().map(|name| (name.clone(), dir(name, crates, roots))).collect()
}

/// `name`'s directory in `dirs`, or its name when `dirs` does not know it.
pub(super) fn dir_of<'a>(dirs: &'a BTreeMap<String, String>, name: &'a str) -> &'a str {
    dirs.get(name).map_or(name, String::as_str)
}

/// The source roots of the shipped crates nested inside `name`'s source, which
/// `name`'s copy leaves to their own.
pub(super) fn nested_roots(dirs: &BTreeMap<String, String>, roots: &BTreeMap<String, PathBuf>, name: &str) -> Vec<PathBuf> {
    let inside = format!("{}/", dir_of(dirs, name));
    dirs.iter().filter(|(_, dir)| dir.starts_with(&inside)).filter_map(|(other, _)| roots.get(other).cloned()).collect()
}

/// The manifests a chapter whose crate sits at `dir` may own, relative to
/// that directory: its own, then each nested crate's.
pub(super) fn manifest_targets(dirs: &BTreeMap<String, String>, dir: Option<&str>) -> Vec<String> {
    let mut targets = vec!["Cargo.toml".to_string()];
    let Some(dir) = dir else { return targets };
    let inside = format!("{dir}/");
    targets.extend(dirs.values().filter_map(|dir| Some(format!("{}/Cargo.toml", dir.strip_prefix(&inside)?))));
    targets
}

/// The relative path from crate directory `from` to crate directory `to`.
pub(super) fn crate_dir_path(from: &str, to: &str) -> String {
    let (from, to): (Vec<_>, Vec<_>) = (Path::new(from).components().collect(), Path::new(to).components().collect());
    let shared = from.iter().zip(&to).take_while(|(a, b)| a == b).count();
    let up = std::iter::repeat_n("..".to_string(), from.len() - shared);
    let down = to[shared..].iter().map(|part| part.as_os_str().to_string_lossy().to_string());
    up.chain(down).collect::<Vec<_>>().join("/")
}

/// Point each path dependency `doc` names a shipped crate by, written as its
/// sibling `../<crate>`, at that crate's directory from `own`.
pub(super) fn relocate_path_deps(doc: &mut toml_edit::DocumentMut, own: &str, dirs: &BTreeMap<String, String>) {
    fn relocate(table: &mut dyn toml_edit::TableLike, own: &str, dirs: &BTreeMap<String, String>) {
        for kind in ["dependencies", "dev-dependencies", "build-dependencies"] {
            let Some(deps) = table.get_mut(kind).and_then(|d| d.as_table_like_mut()) else { continue };
            for (_, item) in deps.iter_mut() {
                let Some(dep) = item.as_table_like_mut() else { continue };
                let Some(target) = dep.get("path").and_then(toml_edit::Item::as_str).and_then(|p| p.strip_prefix("../")) else { continue };
                if let Some(dir) = dirs.get(target) {
                    dep.insert("path", toml_edit::value(crate_dir_path(own, dir)));
                }
            }
        }
    }
    relocate(doc.as_table_mut(), own, dirs);
    if let Some(targets) = doc.get_mut("target").and_then(|t| t.as_table_like_mut()) {
        for (_, target) in targets.iter_mut() {
            if let Some(target) = target.as_table_like_mut() {
                relocate(target, own, dirs);
            }
        }
    }
}

/// Fit the vendored manifest of the crate at `own` to its place: its path
/// dependencies reach their crates' directories, and its README link climbs
/// as many directories as `own` is deep.
pub(super) fn place_manifest(manifest: &Path, own: &str, dirs: &BTreeMap<String, String>) -> anyhow::Result<()> {
    let mut doc = std::fs::read_to_string(manifest)?.parse::<toml_edit::DocumentMut>()?;
    relocate_path_deps(&mut doc, own, dirs);
    if doc.get("package").and_then(|p| p.get("readme")).and_then(|v| v.as_str()) == Some("../README.md") {
        doc["package"]["readme"] = toml_edit::value(format!("{}README.md", "../".repeat(Path::new(own).components().count())));
    }
    std::fs::write(manifest, doc.to_string())?;
    Ok(())
}

pub(super) fn organized_path(path: &Path, crates: &[String], roots: &OrganizedRoots) -> PathBuf {
    if path == Path::new("x0k-ontology/ontology/overview.svg")
        || path == Path::new("ontology/overview.svg") {
        return PathBuf::from("assets/diagrams/vocabulary.svg");
    }
    if let Ok(tail) = path.strip_prefix(&roots.implementation) {
        return Path::new("implementation").join(tail);
    }
    for (source, destination) in &roots.moves {
        if let Ok(tail) = path.strip_prefix(source) { return Path::new(destination).join(tail); }
    }
    if path == Path::new("CONTRIBUTING.md") { return PathBuf::from("guides/CONTRIBUTING.md"); }
    if crates.iter().any(|name| path.starts_with(name)) { return Path::new("crates").join(path); }
    path.to_path_buf()
}

pub(super) fn normalized_relative(path: &Path) -> Option<PathBuf> {
    let mut result = PathBuf::new();
    for part in path.components() {
        match part {
            Component::Normal(value) => result.push(value),
            Component::CurDir => {},
            Component::ParentDir => { if !result.pop() { return None; } },
            _ => return None,
        }
    }
    Some(result)
}

```

<a name="chunk-dependency-closure"></a><sub>[`src/region_repo/dependency_closure.rs`](../../crates/x0k-tangle/src/region_repo/dependency_closure.rs) · `#dependency-closure`</sub>

```rust {#dependency-closure file="src/region_repo/dependency_closure.rs"}
//! What a publication's path dependencies reach: the crates it ships, and the
//! crates a publication it uses has released.

use super::*;

/// The crates the publications under `x0k:usesPublication` release, each with
/// the version its sources hold. A publication named there has to state a
/// registry: otherwise nothing it ships can be depended on from one.
pub(super) fn released_crates(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    packages: &SourcePackages,
    env: &Colophon,
) -> Result<BTreeMap<String, String>> {
    let mut released = BTreeMap::new();
    for id in env.edges.get("x0k:usesPublication").into_iter().flatten() {
        let path = find_document(workspace, layout, vocabulary, id)?;
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        let (used, _) = vocabulary
            .read(&content)
            .map_err(|e| anyhow!("`{id}` has no readable header: {e}"))?;
        if used.doc_type != DocType::Publication {
            bail!("`usesPublication` names `{id}`, which is not a publication");
        }
        if header_literal(&used, "x0k:publishRegistry").is_none() {
            bail!(
                "`usesPublication` names `{id}`, which states no `x0k:publishRegistry`: \
                 nothing it ships can be depended on from a registry"
            );
        }
        let members = member_names(used.edges.get("x0k:publishes"), "publishes", vocabulary)?;
        for name in members.crates {
            let manifest = packages.manifest(&name)?;
            let version = manifest_package_str(&manifest, "version")
                .ok_or_else(|| anyhow!("crate `{name}` of `{id}` states no version"))?;
            released.insert(name, version);
        }
    }
    Ok(released)
}

/// [`released_crates`] for a publication read from its document, for the
/// publish step, which asks the registry before it projects anything.
pub(crate) fn released_crates_of(
    region_doc: &Path,
    workspace: &Path,
    vocabulary: &Vocabulary,
) -> Result<BTreeMap<String, String>> {
    let content = std::fs::read_to_string(region_doc)
        .with_context(|| format!("reading {}", region_doc.display()))?;
    let (env, _) = vocabulary
        .read(&content)
        .map_err(|e| anyhow!("the publication doc has no readable header: {e}"))?;
    if !env.edges.contains_key("x0k:usesPublication") {
        return Ok(BTreeMap::new());
    }
    let packages = SourcePackages::read(workspace)?;
    released_crates(workspace, &CorpusLayout::read(workspace), vocabulary, &packages, &env)
}

pub(super) fn manifest_access(doc: &toml_edit::DocumentMut) -> String {
    doc.get("package")
        .and_then(|p| p.get("metadata"))
        .and_then(|m| m.get("x0k"))
        .and_then(|x| x.get("access"))
        .and_then(|a| a.as_str())
        .unwrap_or("public")
        .to_string()
}

pub(super) fn manifest_package_str(doc: &toml_edit::DocumentMut, key: &str) -> Option<String> {
    doc.get("package")
        .and_then(|p| p.get(key))
        .and_then(|v| v.as_str())
        .map(|s| s.to_string())
}

/// `(dep-key, optional, target-crate)` for each `path = "..."` dependency.
pub(super) fn path_deps(doc: &toml_edit::DocumentMut) -> Vec<(String, bool, String)> {
    fn collect(table: &dyn toml_edit::TableLike, out: &mut Vec<(String, bool, String)>) {
        for kind in ["dependencies", "dev-dependencies", "build-dependencies"] {
            let Some(deps) = table.get(kind).and_then(|d| d.as_table_like()) else { continue; };
            for (key, item) in deps.iter() {
                let Some(t) = item.as_table_like() else { continue; };
                let Some(path) = t.get("path").and_then(|p| p.as_str()) else { continue; };
                let target = Path::new(path).file_name().and_then(|s| s.to_str())
                    .unwrap_or(path).to_string();
                let optional = t.get("optional").and_then(|o| o.as_bool()).unwrap_or(false);
                out.push((key.to_string(), optional, target));
            }
        }
    }
    let mut out = Vec::new();
    collect(doc.as_table(), &mut out);
    if let Some(targets) = doc.get("target").and_then(|t| t.as_table_like()) {
        for (_, target) in targets.iter() {
            if let Some(table) = target.as_table_like() { collect(table, &mut out); }
        }
    }
    out
}
```

Copying skips `target/` and `.git` — a crate directory in a jj
workspace can carry both — and hands the vendored manifest to the
rewrite.

A crate directory can also carry a `@generated` file whose document
lives outside the region: a demo test tangled from a chapter about
another subsystem, say, that happens to land under the crate's
`tests/`. Its header names a source the projection does not carry, so
inside the public repository it would be a file nobody can regenerate,
guarded against edits, describing something the repository does not
contain. The projector drops such a file rather than ship it, and
records the path in the report so `PROVENANCE.json` says what was held
back. The judgment is the header alone — `@generated by x0k-tangle …
from <doc> — DO NOT EDIT` — read against the literate set the
projection settled before vendoring began.

<a name="chunk-vendor-crate"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#vendor-crate`</sub>

```rust {#vendor-crate}
/// Copy `<workspace>/<crate>/` into `<output>/<crate>/`, drop any
/// `@generated` file whose source document is outside the projection's
/// literate set, then rewrite the vendored manifest (drop workspace-hack +
/// publish-excluded optional deps, sever the features that reference them;
/// set the license + crates.io metadata). Returns the projected-repo-relative
/// paths of the files it dropped, and the features it severed.
fn vendor_crate(
    output_dir: &Path,
    crate_name: &str,
    ctx: &VendorCtx<'_>,
) -> Result<(Vec<String>, BTreeSet<String>)> {
    let src = ctx.packages.root(crate_name)?.to_path_buf();
    let (own, nested) = (dir_of(ctx.dirs, crate_name), crate_layout::nested_roots(ctx.dirs, &ctx.packages.roots, crate_name));
    let dst = output_dir.join(own);
    let mut dropped = Vec::new();
    for entry in walkdir::WalkDir::new(&src).into_iter().filter_entry(|e| {
        let n = e.file_name().to_string_lossy();
        n != "target" && n != ".git" && !nested.iter().any(|root| e.path() == root)
    }) {
        let entry = entry?;
        let rel = entry.path().strip_prefix(&src).unwrap();
        let dest = dst.join(rel);
        if entry.file_type().is_dir() {
            std::fs::create_dir_all(&dest)?;
            continue;
        }
        if let Some(source) = generated_source(entry.path()) {
            if !ctx.literate_set.contains(&source) {
                let projected = Path::new(own).join(rel).to_string_lossy().to_string();
                tracing::info!(
                    path = %projected,
                    source = %source,
                    "region_repo.generated.dropped"
                );
                dropped.push(projected);
                continue;
            }
        }
        if let Some(parent) = dest.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::copy(entry.path(), &dest)
            .with_context(|| format!("copying {}", entry.path().display()))?;
    }
    std::fs::write(dst.join("Cargo.toml"), ctx.packages.manifest(crate_name)?.to_string())?;
    let severed = rewrite_vendored_manifest(&dst.join("Cargo.toml"), ctx)?;
    crate_layout::place_manifest(&dst.join("Cargo.toml"), own, ctx.dirs)?;
    Ok((dropped, severed))
}

/// The source document a file's `@generated by x0k-tangle … from <doc> —
/// DO NOT EDIT` header names, if its first line is such a header.
fn generated_source(path: &Path) -> Option<String> {
    let text = std::fs::read_to_string(path).ok()?;
    let first = text.lines().next()?;
    if !first.contains("@generated by x0k-tangle") {
        return None;
    }
    let after = first.split(" from ").nth(1)?;
    let source = after.split(" — DO NOT EDIT").next()?.trim();
    (!source.is_empty()).then(|| source.to_string())
}
```

The rewrite is where the publication act reaches into each crate. It
does four things, in an order that matters: set the license, inherit
the workspace's edition and toolchain floor, and fill crates.io
metadata gaps; give in-bundle path dependencies a `version`; drop the
dependencies that do not ship; and sever the features that referenced
them.

<a name="chunk-rewrite-vendored-manifest"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#rewrite-vendored-manifest` · assembles [rewrite-package-metadata](#chunk-rewrite-package-metadata) · [rewrite-in-bundle-versions](#chunk-rewrite-in-bundle-versions) · [rewrite-drop-deps](#chunk-rewrite-drop-deps) · [rewrite-prune-features](#chunk-rewrite-prune-features)</sub>

```rust {#rewrite-vendored-manifest}
/// Rewrite one vendored `Cargo.toml`: strip workspace-hack + any publish-excluded
/// optional dep, sever features that referenced a dropped dep (declared, empty,
/// out of `default`), set the license, inherit `edition`/`rust-version` from
/// the workspace, strip the corpus-only `[package.metadata.x0k]`, add the
/// crates.io metadata (`repository`, `readme`, `keywords`), and give in-bundle
/// path deps a `version` so `cargo publish` can resolve them off crates.io.
///
/// Returns the features it severed — the caller needs them to find the items
/// they take out of every build this projection can make.
fn rewrite_vendored_manifest(path: &Path, ctx: &VendorCtx<'_>) -> Result<BTreeSet<String>> {
    let text =
        std::fs::read_to_string(path).with_context(|| format!("reading {}", path.display()))?;
    let mut doc = text
        .parse::<toml_edit::DocumentMut>()
        .with_context(|| format!("parsing {}", path.display()))?;

    <<rewrite-package-metadata>>

    <<rewrite-in-bundle-versions>>

    <<rewrite-drop-deps>>

    <<rewrite-prune-features>>

    std::fs::write(path, doc.to_string()).with_context(|| format!("writing {}", path.display()))?;
    Ok(removed_feats)
}
```

Fields the crate author set (`description`, `readme`, `keywords`) are
kept and the projection only fills gaps — except `license`, which the
publication act always sets, because the source tree's
`LicenseRef-Proprietary` is exactly what must not ship, and `edition`
and `rust-version`, which every published crate inherits from the
standalone workspace so the toolchain floor is declared in one place.
A publication with no floor to state declares none, and then a crate's
`rust-version.workspace = true` would name a key the standalone
workspace does not have — so the inheriting line comes off, while a
floor the crate states as its own literal stays.
The corpus-only `[package.metadata.x0k]` table (module naming, access
class) is stripped: it is monorepo registry vocabulary, and it would
ship inside every crates.io tarball otherwise.

`[lints]` goes the same way, and for a sharper reason than tidiness.
`lints.workspace = true` names a `[workspace.lints]` table in the workspace
the crate lives in, and the crate is about to live somewhere else: the
standalone workspace this projector writes declares no such table, so the
inherited line does not merely lose its meaning — it makes the projected
manifest unreadable, and `cargo generate-lockfile` refuses the whole
projection with *`workspace.lints` was not defined*. The corpus's lint
ratchet is a corpus-side development policy, measured against a backlog
this repository does not carry; a published crate that wants lints declares
them itself. (2026-09-22: the ratchet landed on every hand-authored crate
and every projection died at the lockfile until this line existed.)

<a name="chunk-rewrite-package-metadata"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#rewrite-package-metadata`</sub>

```rust {#rewrite-package-metadata}
// License + crates.io metadata. Existing fields the crate author set
// (description, readme, keywords) are kept; the projection only fills
// gaps — except `license`, which the publication act always sets, and
// `edition`/`rust-version`, which are inherited from the workspace.
// `lints.workspace = true` names a table only the corpus workspace has;
// carried across, it makes the projected manifest unreadable.
doc.remove("lints");
if let Some(pkg) = doc.get_mut("package").and_then(|p| p.as_table_mut()) {
    pkg.insert("license", toml_edit::value(ctx.license));
    let mut inherit = toml_edit::InlineTable::new();
    inherit.insert("workspace", toml_edit::Value::from(true));
    pkg.insert("edition", toml_edit::value(inherit.clone()));
    if ctx.rust_version {
        pkg.insert("rust-version", toml_edit::value(inherit));
    } else if pkg
        .get("rust-version")
        .and_then(|v| v.as_table_like())
        .is_some_and(|t| t.contains_key("workspace"))
    {
        // No floor in the standalone workspace to inherit.
        pkg.remove("rust-version");
    }
    // `[package.metadata.x0k]` is corpus registry vocabulary, not crates.io's.
    let metadata_empty = pkg
        .get_mut("metadata")
        .and_then(|m| m.as_table_like_mut())
        .map(|m| {
            m.remove("x0k");
            m.is_empty()
        });
    if metadata_empty == Some(true) {
        pkg.remove("metadata");
    }
    if let Some(repo) = &ctx.crates_io.repository {
        if pkg.get("repository").is_none() {
            pkg.insert("repository", toml_edit::value(repo.as_str()));
        }
    }
    if pkg.get("readme").is_none() {
        pkg.insert("readme", toml_edit::value("../README.md"));
    }
    if !ctx.crates_io.keywords.is_empty() && pkg.get("keywords").is_none() {
        let mut arr = toml_edit::Array::new();
        // crates.io caps keywords at 5.
        for k in ctx.crates_io.keywords.iter().take(5) {
            arr.push(k.as_str());
        }
        pkg.insert("keywords", toml_edit::value(arr));
    }
}
```

`cargo publish` strips `path` from a dependency and falls back to its
version requirement, so an in-bundle path dependency without a
`version` is unpublishable. The version comes from the target's own
vendored manifest, collected during the guard pass. A dev-dependency is
the same case — `cargo deny` reads it as a wildcard just the same, and
the published tarball carries it — so all three dependency tables are
walked (2026-09-05: a test-only path to `x0k-ontology` was the first).

<a name="chunk-rewrite-in-bundle-versions"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#rewrite-in-bundle-versions`</sub>

```rust {#rewrite-in-bundle-versions}
    // Source dependency paths already name resolved packages.
    fn rewrite_deps(
        table: &mut dyn toml_edit::TableLike, ctx: &VendorCtx<'_>,
        dropped: &mut BTreeSet<String>,
    ) {
        for kind in ["dependencies", "dev-dependencies", "build-dependencies"] {
            let Some(deps) = table.get_mut(kind).and_then(|d| d.as_table_like_mut()) else { continue; };
            let keys: Vec<String> = deps.iter().map(|(k, _)| k.to_string()).collect();
            for key in keys {
                let target = deps.get(&key).and_then(|d| d.as_table_like())
                    .and_then(|d| d.get("path")).and_then(|p| p.as_str())
                    .map(|p| Path::new(p).file_name().unwrap_or_default().to_string_lossy().to_string());
                if key == "workspace-hack" || target.as_ref().is_some_and(|t| ctx.excluded.contains(t)) {
                    deps.remove(&key);
                    dropped.insert(key);
                    continue;
                }
                if let Some(version) = target.as_ref().and_then(|t| ctx.released.get(t)) {
                    if let Some(dep) = deps.get_mut(&key).and_then(|d| d.as_table_like_mut()) {
                        dep.remove("path");
                        dep.insert("version", toml_edit::value(version.as_str()));
                    }
                    continue;
                }
                if let Some(target) = target.filter(|t| ctx.published.contains(t)) {
                    if let Some(dep) = deps.get_mut(&key).and_then(|d| d.as_table_like_mut()) {
                        if dep.get("version").is_none() {
                            if let Some(version) = ctx.versions.get(&target) {
                                dep.insert("version", toml_edit::value(version.as_str()));
                            }
                        }
                    }
                }
            }
        }
    }
    let mut dropped = BTreeSet::new();
    rewrite_deps(doc.as_table_mut(), ctx, &mut dropped);
    if let Some(targets) = doc.get_mut("target").and_then(|t| t.as_table_like_mut()) {
        for (_, target) in targets.iter_mut() {
            if let Some(table) = target.as_table_like_mut() { rewrite_deps(table, ctx, &mut dropped); }
        }
    }


```

Two kinds of dependency are dropped: `workspace-hack`, and any
dependency whose path target is publish-excluded. The closure guard has
already ensured the latter are optional, so removing them cannot break a
default build.

<a name="chunk-rewrite-drop-deps"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#rewrite-drop-deps`</sub>

```rust {#rewrite-drop-deps}
// Dependencies were pruned together with their version rewrite.

```

A feature that named a dropped dependency (`dep:<name>`) would fail to
resolve, so it is *severed*: its name is cleared out of `default` and
its list is emptied, but the declaration stays, carrying a comment that
says why. The declaration has to stay because the crate's
`#[cfg(feature = "…")]` sites ship unchanged — an undeclared feature
turns every one of them into an `unexpected_cfgs` warning, and
`--features motifs` into a hard error instead of an empty build. This
is the mechanical half of the `motifs` severance: the monorepo manifest
keeps the feature live, the projection keeps it as a name that builds
nothing.

<a name="chunk-rewrite-prune-features"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#rewrite-prune-features`</sub>

```rust {#rewrite-prune-features}
// Sever features that reference a dropped dep (via `dep:<name>`): the
// declaration stays (the crate's `#[cfg(feature = …)]` sites ship), its
// list is emptied, and the name leaves `default`.
// The two forms UNION. A feature is severed when a dropped dependency
// makes it unbuildable (derived, below) OR when the publication names it
// under `x0k:severs` (declared). The second form is what makes severance a
// grain of the publication rather than a by-product of crate exclusion: a
// feature that gates only code, with no excluded dependency beneath it,
// has nothing to derive from.
let this_crate = package_name(&doc, path)?;
let no_severances = BTreeSet::new();
let declared_here: &BTreeSet<String> = ctx
    .declared_severances
    .get(&this_crate)
    .unwrap_or(&no_severances);
// Hoisted out of the block below because it is also this function's
// answer: which features this manifest ended up severing.
let mut removed_feats: BTreeSet<String> = BTreeSet::new();
if let Some(features) = doc.get_mut("features").and_then(|f| f.as_table_mut()) {
    let feat_names: Vec<String> = features.iter().map(|(k, _)| k.to_string()).collect();
    // A severance that names a feature the manifest does not declare
    // severs nothing while the publication goes on saying it did.
    for want in declared_here {
        if !feat_names.iter().any(|f| f == want) {
            bail!(
                "`severs` names `{this_crate}#{want}`, which that crate's \
                 manifest does not declare; a publication cannot invent a \
                 feature, only select one"
            );
        }
    }
    for feat in feat_names {
        if feat == "default" {
            continue;
        }
        let refs_dropped = features
            .get(&feat)
            .and_then(|v| v.as_array())
            .map(|arr| {
                arr.iter().any(|e| {
                    e.as_str()
                        .map(|s| {
                            let dep = s.strip_prefix("dep:").unwrap_or(s);
                            dropped.contains(dep)
                        })
                        .unwrap_or(false)
                })
            })
            .unwrap_or(false);
        let declared = declared_here.contains(&feat);
        if refs_dropped || declared {
            let mut empty = toml_edit::Array::new();
            // The derived note claims the feature cannot build, which is
            // true only when a dependency beneath it is gone. A purely
            // declared severance ships source that compiles, so it gets
            // the note that says what is actually true.
            let note = if refs_dropped {
                SEVERED_FEATURE_NOTE
            } else {
                DECLARED_SEVERANCE_NOTE
            };
            empty.decor_mut().set_suffix(format!(" {note}"));
            features.insert(&feat, toml_edit::value(empty));
            removed_feats.insert(feat);
        }
    }
    if let Some(default) = features.get_mut("default").and_then(|d| d.as_array_mut()) {
        default.retain(|e| {
            e.as_str()
                .map(|s| !removed_feats.contains(s))
                .unwrap_or(true)
        });
    }
}
```

### The links a severance leaves dangling

Severing a feature empties its list and leaves its `#[cfg(feature = …)]`
sites alone, which is what keeps the crate buildable. The items behind
those sites are still in the vendored source, and out of every build this
publication can make. The *prose* above them did not get the message: a
doc comment that says `[`FactSource`]` still asks rustdoc to resolve a
name the projection no longer compiles, and `rustdoc -D warnings` — which
the projected CI runs, because prose that links to nothing is a broken
promise — refuses the whole crate. The 2026-09-22 pre-publication run
found fourteen such errors across three files, all downstream of the one
`x0k:severs` edge that takes `envelope`, `seam` and `fold` out of
`x0k-fact-projection`. The pass demotes twenty-one links across five
files, because it also reaches the ones rustdoc never got to: a link in
prose that is itself behind the severed feature is not compiled, so it
is not an error and is stale all the same.

Allowing the lint would close the gate and open a worse hole: the same
allow hides the links that break for reasons nobody chose. So the
severance goes one step further into the source it ships and **demotes
the link to a code span** — `` `FactSource` `` still names the thing and
the sentence still reads, it just stops promising a page that is not
there. Both spellings go the same way, the shorthand `[`X`]` and the
explicit `[`X`](path::to::X)`, because the second is the one a sibling
crate reaches a severed item by.

What this costs is one case, stated rather than engineered around: a
purely *declared* severance leaves code that still compiles under
`--features <severed>`, and in that build the demoted link is a link the
reader no longer has. The publication's own manifest says that feature
is not supported here, so the build is outside what this repository
promises, and the sentence still names the item either way.

**The rewrite lands in the documents, not in their projections**, and
that is the whole of what makes it legal. A projected `.rs` is a
*product*: the repository ships the chapter that produces it, its
sidecar records what that chapter last wrote, and its CI re-tangles the
lot and requires an unchanged tree. Demoting a link in the product
alone leaves the chapter still saying the old thing, so the next tangle
either reverts the demotion or — because the file no longer matches what
the sidecar says the document produced — refuses to touch it at all,
naming the file as hand-edited. Both outcomes were reached in order
(2026-09-23): the pass first ran at vendoring time and was tangled away
everywhere except the bundle's one hand-authored `lib.rs`; moved to the
end, past the relayout's re-tangle, it survived and the projection's own
`tools/ci` stopped with *tangle refused to overwrite 1 file(s) it did
not write*. The tangle-hygiene rule this chapter states for the corpus
holds inside the projection too, and the projector is not exempt from
it.

So the pass rewrites the two kinds of source a document does *not*
regenerate — the chapter's own chunks, and the hand-authored files no
chapter owns — and then re-tangles each chapter it changed, so the
chapter, its outputs and its sidecar say one thing. It runs before the
relayout, whose own re-tangle then reproduces exactly this.

The test that says so is the one this chapter already ends on:
`publication_self_tangle.rs` projects the real publication, re-tangles
every document inside it, and requires an unchanged tree. It is the only
check that can see this defect at all — `rustdoc -D warnings` was green
the whole time the projection was refusing to tangle itself.

<a name="chunk-sever-doc-links-call"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#sever-doc-links-call`</sub>

```rust {#sever-doc-links-call}
// Before the relayout: it re-tangles every literate document the
// projection carries, and what this pass writes has to be what that
// tangle produces.
let crate_dirs: Vec<(String, PathBuf)> =
    crates.iter().map(|name| (name.clone(), output_dir.join(dir_of(&report.crate_dirs, name)))).collect();
sever_doc_links(
    output_dir,
    &crate_dirs,
    &output_dir.join(layout.implementation_root()),
    &severed_features,
)?;
```

Two spellings of a target are read, and deliberately no more: a path
rooted in the file's own crate (bare, `crate::`, `self::`) and one rooted
in a severed crate by name (`x0k_fact_projection::…`). A *bare* name in
another crate resolves through a `use` this pass does not read, and
guessing at one would demote links that were fine. The projected CI's
rustdoc run is what reports that case, and it should.

<a name="chunk-sever-doc-links"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#sever-doc-links`</sub>

```rust {#sever-doc-links}
/// Demote every intra-doc link naming an item a severed feature took out
/// to a plain code span, in the projected chapters and in the sources no
/// chapter owns. Returns how many links were rewritten.
fn sever_doc_links(
    output_dir: &Path,
    crate_dirs: &[(String, PathBuf)],
    doc_root: &Path,
    severed_features: &BTreeMap<String, BTreeSet<String>>,
) -> Result<usize> {
    if severed_features.is_empty() {
        return Ok(0);
    }
    let mut gone: BTreeMap<String, BTreeSet<String>> = BTreeMap::new();
    for (name, dir) in crate_dirs {
        let Some(features) = severed_features.get(name) else { continue };
        let items = severed_items(dir, features)?;
        if !items.is_empty() {
            gone.insert(name.clone(), items);
        }
    }
    if gone.is_empty() {
        return Ok(0);
    }
    let mut rewritten = 0usize;
    rewritten += demote_in_chapters(output_dir, doc_root, &gone)?;
    rewritten += demote_in_unowned_sources(crate_dirs, &gone)?;
    Ok(rewritten)
}
```

A chapter says which crate it tangles into, so the file's own crate —
the frame a bare name is read in — is read off the header rather than
guessed from the path. A chapter that tangles nothing has no code to
link from and is skipped.

The re-tangle is per chapter and only for the ones that changed. It is
what keeps the three things a reader can compare — the chunk, the file,
and the sidecar's record of what that chunk last wrote — saying the same
thing, and it is the step whose absence the projection's CI reported.

<a name="chunk-demote-in-chapters"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#demote-in-chapters`</sub>

```rust {#demote-in-chapters}
/// Rewrite the projected literate chapters, and re-tangle each one that
/// changed so its outputs and its sidecar match its chunks.
fn demote_in_chapters(
    output_dir: &Path,
    doc_root: &Path,
    gone: &BTreeMap<String, BTreeSet<String>>,
) -> Result<usize> {
    let mut rewritten = 0usize;
    for entry in walkdir::WalkDir::new(doc_root).into_iter() {
        let entry = entry?;
        if entry.path().extension().and_then(|e| e.to_str()) != Some("md") {
            continue;
        }
        let text = std::fs::read_to_string(entry.path())
            .with_context(|| format!("reading {}", entry.path().display()))?;
        // The crate this chapter's chunks land in, which is the frame a
        // bare name in them is resolved against. A chapter that tangles
        // nowhere has no code to link from.
        let Some(krate) = parse_document(&text).ok().and_then(|d| d.tangle_crate) else {
            continue;
        };
        let krate = Path::new(&krate)
            .file_name()
            .map(|n| n.to_string_lossy().to_string())
            .unwrap_or(krate);
        let (count, next) = demote_severed_links(&text, &krate, gone);
        if count == 0 {
            continue;
        }
        std::fs::write(entry.path(), next)
            .with_context(|| format!("writing {}", entry.path().display()))?;
        tangle_document(entry.path(), output_dir, &PipelineRegistry::default()).with_context(
            || format!("re-tangling {} after demoting severed links", entry.path().display()),
        )?;
        tracing::info!(
            krate = %krate,
            path = %entry.path().display(),
            links = count,
            "region_repo.severed.links_demoted"
        );
        rewritten += count;
    }
    Ok(rewritten)
}
```

The other half is the source no chapter produces. A published bundle is
rarely fully literate — this one carries a single hand-authored
`lib.rs`, and it is the crate root of the very crate the severance cuts,
so it holds more of these links than any chapter does. Nothing
regenerates it, so the rewrite is the write; a `@generated` header is
the test, and it is the same header vendoring already judges files by.

<a name="chunk-demote-in-unowned-sources"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#demote-in-unowned-sources`</sub>

```rust {#demote-in-unowned-sources}
/// Rewrite the Rust sources no chapter tangles. A `@generated` header
/// means a document owns the file and the chapter pass has it.
fn demote_in_unowned_sources(
    crate_dirs: &[(String, PathBuf)],
    gone: &BTreeMap<String, BTreeSet<String>>,
) -> Result<usize> {
    let mut rewritten = 0usize;
    for (name, dir) in crate_dirs {
        for entry in walkdir::WalkDir::new(dir)
            .into_iter()
            .filter_entry(|e| e.file_name() != "target")
        {
            let entry = entry?;
            if entry.path().extension().and_then(|e| e.to_str()) != Some("rs") {
                continue;
            }
            let text = std::fs::read_to_string(entry.path())
                .with_context(|| format!("reading {}", entry.path().display()))?;
            if text
                .lines()
                .next()
                .is_some_and(|l| l.contains("@generated by x0k-tangle"))
            {
                continue;
            }
            let (count, next) = demote_severed_links(&text, name, gone);
            if count > 0 {
                std::fs::write(entry.path(), next)
                    .with_context(|| format!("writing {}", entry.path().display()))?;
                tracing::info!(
                    krate = %name,
                    path = %entry.path().display(),
                    links = count,
                    "region_repo.severed.links_demoted"
                );
                rewritten += count;
            }
        }
    }
    Ok(rewritten)
}
```

Which names a severance takes out is read from the vendored source
rather than from anything the publication declares, because the
publication names a *feature* and rustdoc resolves an *item*. The
grammar recognized between the two is the one the shipped crates
actually write: a `#[cfg(feature = …)]` line, then the module
declaration, re-export or single named item it gates. Anything else is
not recognized, and its links are left alone — an unrecognized shape
shows up as a red rustdoc run naming the link, never as a silent pass.

<a name="chunk-severed-items"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#severed-items`</sub>

```rust {#severed-items}
/// The item names a crate's severed features take out of every build the
/// projection can make, read from the vendored source.
fn severed_items(crate_dir: &Path, features: &BTreeSet<String>) -> Result<BTreeSet<String>> {
    let mut items = BTreeSet::new();
    for entry in walkdir::WalkDir::new(crate_dir)
        .into_iter()
        .filter_entry(|e| e.file_name() != "target")
    {
        let entry = entry?;
        if entry.path().extension().and_then(|e| e.to_str()) != Some("rs") {
            continue;
        }
        let text = std::fs::read_to_string(entry.path())
            .with_context(|| format!("reading {}", entry.path().display()))?;
        let lines: Vec<&str> = text.lines().collect();
        for (i, line) in lines.iter().enumerate() {
            let trimmed = line.trim();
            if !trimmed.starts_with("#[cfg(") {
                continue;
            }
            if !features
                .iter()
                .any(|f| trimmed.contains(&format!("feature = \"{f}\"")))
            {
                continue;
            }
            collect_item_names(&lines[i + 1..], &mut items);
        }
    }
    Ok(items)
}

/// The names the item after a `#[cfg]` line introduces, added to `out`.
/// Attributes, doc comments and blank lines sit between the two.
fn collect_item_names(rest: &[&str], out: &mut BTreeSet<String>) {
    let mut lines = rest.iter().map(|l| l.trim()).skip_while(|l| {
        l.is_empty() || l.starts_with("//") || l.starts_with("#[") || l.starts_with("#!")
    });
    let Some(first) = lines.next() else { return };
    let mut head = first;
    for prefix in ["pub(crate)", "pub(super)", "pub", "unsafe", "async", "default"] {
        head = head.strip_prefix(prefix).unwrap_or(head).trim_start();
    }
    if let Some(after) = head.strip_prefix("use ") {
        // A re-export may run over several lines; it ends at the `;`.
        let mut path = after.to_string();
        while !path.contains(';') {
            let Some(next) = lines.next() else { break };
            path.push_str(next);
        }
        let path = path.split(';').next().unwrap_or_default();
        match (path.find('{'), path.rfind('}')) {
            (Some(open), Some(close)) if open < close => {
                out.extend(path[open + 1..close].split(',').filter_map(use_name));
            }
            _ => out.extend(use_name(path)),
        }
        return;
    }
    for keyword in [
        "mod ", "fn ", "struct ", "enum ", "trait ", "type ", "const ", "static ", "union ",
    ] {
        if let Some(after) = head.strip_prefix(keyword) {
            let name: String = after
                .trim_start()
                .chars()
                .take_while(|c| c.is_alphanumeric() || *c == '_')
                .collect();
            if !name.is_empty() {
                out.insert(name);
            }
            return;
        }
    }
}

/// The name one `use` entry binds: its alias if it has one, else the last
/// segment of its path. `self` names the module the enclosing path already
/// contributed, and a glob names nothing this pass can see.
fn use_name(entry: &str) -> Option<String> {
    let bound = entry.trim().rsplit(" as ").next()?.trim();
    let last = bound.rsplit("::").next()?.trim();
    (!last.is_empty() && last != "self" && last != "*").then(|| last.to_string())
}
```

The rewrite itself is line-oriented over doc comments only, so a `[` in
code or in an ordinary comment is never a candidate. Each `[…]` is read
with the target that follows it in parentheses, if there is one, and the
whole construct collapses to the label when the target names a severed
item.

<a name="chunk-demote-severed-links"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#demote-severed-links`</sub>

```rust {#demote-severed-links}
/// Rewrite one file's doc comments; returns how many links were demoted
/// and the new text.
fn demote_severed_links(
    text: &str,
    this_crate: &str,
    gone: &BTreeMap<String, BTreeSet<String>>,
) -> (usize, String) {
    let mut count = 0;
    let mut out = String::with_capacity(text.len());
    for line in text.split_inclusive('\n') {
        let body = line.trim_start();
        if !body.starts_with("///") && !body.starts_with("//!") {
            out.push_str(line);
            continue;
        }
        let (n, rewritten) = demote_line(line, this_crate, gone);
        count += n;
        out.push_str(&rewritten);
    }
    (count, out)
}

/// One doc-comment line, with every severed link collapsed to its label.
fn demote_line(
    line: &str,
    this_crate: &str,
    gone: &BTreeMap<String, BTreeSet<String>>,
) -> (usize, String) {
    let mut out = String::with_capacity(line.len());
    let mut count = 0;
    let mut i = 0;
    while i < line.len() {
        let Some(open) = line[i..].find('[').map(|o| i + o) else { break };
        let Some(close) = line[open + 1..].find(']').map(|o| open + 1 + o) else { break };
        let label = &line[open + 1..close];
        // An explicit target follows in parentheses; otherwise the label
        // is the target, which is rustdoc's shorthand form.
        let (target, end) = match line[close + 1..].strip_prefix('(') {
            Some(rest) => match rest.find(')') {
                Some(o) => (&rest[..o], close + 3 + o),
                None => (label, close + 1),
            },
            None => (label, close + 1),
        };
        out.push_str(&line[i..open]);
        if is_severed_path(target, this_crate, gone) {
            out.push_str(label);
            count += 1;
        } else {
            out.push_str(&line[open..end]);
        }
        i = end;
    }
    out.push_str(&line[i..]);
    (count, out)
}

/// Does a link target name an item a severance took out?
fn is_severed_path(
    target: &str,
    this_crate: &str,
    gone: &BTreeMap<String, BTreeSet<String>>,
) -> bool {
    // A target carrying a space, a slash or a generic argument is a URL,
    // a prose aside or a type expression — not a path to one item.
    let target = target.trim().trim_matches('`').trim();
    if target.is_empty() || target.contains([' ', '/', '<', '#']) {
        return false;
    }
    let mut segments = target.split("::").filter(|s| !s.is_empty());
    let Some(first) = segments.next() else { return false };
    // A crate is spelled with underscores in a path and with hyphens in
    // the manifest this pass keyed its answer by.
    let named = first.replace('_', "-");
    let (krate, item) = match first {
        "crate" | "self" => (this_crate.to_string(), segments.next()),
        _ if gone.contains_key(&named) => (named, segments.next()),
        _ => (this_crate.to_string(), Some(first)),
    };
    let Some(item) = item else { return false };
    gone.get(&krate)
        .is_some_and(|items| items.contains(item.trim_end_matches("()")))
}
```

## Reading a vocabulary module

A module file is N-Triples in the fixed shape the materializer writes
(ADR §4; the contract is restated in the ontology-modules brief): one
triple per line, sorted and deduped, string literals only, a `#`
header, and the module fact's lines all opening with the module IRI.
That shape is why the reader is **line-oriented** rather than an RDF
parser: it needs four facts — the `rdf:type owl:Ontology` line to
stamp after, the `owl:imports` objects, the `rdfs:comment` literal,
and the absence of anything under the instance namespace — and every
one is a prefix test on a line. Pulling `oxttl` into `x0k-tangle` for
that would add a parser and its dependency tree to a published crate
whose readers would gain nothing; if the module format ever admits
multi-line or non-canonical Turtle, this reader is what to replace.

An import must be another x0k-hosted module (`https://0k.computer/ontology/<name>`);
a foreign IRI refuses, because admitting foreign terms into the closure
is the trust question the ADR leaves open. The file's bytes are kept
so the write is the tree's file plus one line. All of this is the
contract of *our* modules, the ones a publication names under
`publishes`; a collection's own modules travel by another rule
([§ "A collection's own vocabulary"](#a-collections-own-vocabulary)).

<a name="chunk-vocab-module"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#vocab-module`</sub>

```rust {#vocab-module}
/// A vocabulary module selected for the projection, read from the tree.
struct VocabModule {
    name: String,
    /// Names of the modules its `owl:imports` name.
    imports: Vec<String>,
    /// The module fact's `rdfs:comment`, one line, unescaped.
    comment: Option<String>,
    /// The file as read, byte for byte.
    text: String,
    /// `ontology/shapes/<name>.ttl` as read, when the module has shapes.
    /// Not stamped: `owl:versionIRI` is a fact about the module, and the
    /// module file is where the module's facts are.
    shapes: Option<String>,
}

/// `[a-z][a-z0-9-]*` — the module name grammar of the file contract.
fn is_module_name(name: &str) -> bool {
    let mut chars = name.chars();
    matches!(chars.next(), Some(c) if c.is_ascii_lowercase())
        && chars.all(|c| c.is_ascii_lowercase() || c.is_ascii_digit() || c == '-')
}

/// The N-Triples IRI object of `rest` (`<iri> .`), if that is its shape.
fn ntriples_iri_object(rest: &str) -> Option<&str> {
    rest.trim()
        .strip_suffix('.')
        .map(str::trim_end)
        .and_then(|o| o.strip_prefix('<'))
        .and_then(|o| o.strip_suffix('>'))
}

/// The N-Triples string-literal object of `rest` (`"…" .`), unescaped
/// enough for a README entry: `\"`, `\\`, `\n` (to a space), `\t`.
fn ntriples_string_object(rest: &str) -> Option<String> {
    let body = rest
        .trim()
        .strip_suffix('.')
        .map(str::trim_end)
        .and_then(|o| o.strip_prefix('"'))
        .and_then(|o| o.strip_suffix('"'))?;
    let mut out = String::with_capacity(body.len());
    let mut chars = body.chars();
    while let Some(c) = chars.next() {
        if c != '\\' {
            out.push(c);
            continue;
        }
        match chars.next() {
            Some('n') | Some('r') => out.push(' '),
            Some('t') => out.push('\t'),
            Some(other) => out.push(other),
            None => out.push('\\'),
        }
    }
    Some(out)
}

/// Source ontology pages and modules share the same package/corpus resolution.
/// Publication destinations remain independent of these authoring directories.
fn source_ontology_directory(workspace: &Path, packages: &SourcePackages, kind: &str) -> PathBuf {
    let relative = Path::new("ontology").join(kind);
    let candidates = [
        packages.roots.get(ONTOLOGY_CRATE).map(|root| root.join(&relative)),
        Some(workspace.join(&relative)),
        Some(workspace.join("corpora/x0k").join(&relative)),
    ];
    candidates.into_iter().flatten().find(|path| path.is_dir())
        .unwrap_or_else(|| workspace.join(relative))
}

fn read_vocab_module(workspace: &Path, packages: &SourcePackages, name: &str) -> Result<VocabModule> {
    if !is_module_name(name) {
        bail!("`{name}` is not a vocabulary module name ([a-z][a-z0-9-]*)");
    }
    let rel = format!("{MODULES_DIR}/{name}.ttl");
    let modules_root = source_ontology_directory(workspace, packages, "modules");
    let path = modules_root.join(format!("{name}.ttl"));
    let text = std::fs::read_to_string(&path)
        .with_context(|| format!("reading vocabulary module `{name}` at {rel}"))?;
    let iri = format!("<{MODULE_IRI_BASE}{name}>");
    let mut imports = Vec::new();
    let mut comment = None;
    let mut has_module_fact = false;
    for (i, line) in text.split_inclusive('\n').enumerate() {
        if line.contains(INSTANCE_NAMESPACE) {
            bail!(
                "vocabulary module `{name}` carries an instance fact ({rel}:{} names \
                 {INSTANCE_NAMESPACE}…>) — a module ships its vocabulary and nothing a \
                 product says about itself",
                i + 1
            );
        }
        let Some(rest) = line.strip_prefix(&iri) else {
            continue;
        };
        let rest = rest.trim_start();
        if let Some(obj) = rest.strip_prefix(OWL_IMPORTS) {
            let Some(target) = ntriples_iri_object(obj) else {
                bail!("vocabulary module `{name}`: malformed owl:imports at {rel}:{}", i + 1);
            };
            match target.strip_prefix(MODULE_IRI_BASE).filter(|d| is_module_name(d)) {
                Some(dep) => imports.push(dep.to_string()),
                None => bail!(
                    "vocabulary module `{name}` imports `{target}`, which is not an x0k-hosted \
                     module (`{MODULE_IRI_BASE}<name>`); foreign imports are not admitted"
                ),
            }
        } else if let Some(obj) = rest.strip_prefix(RDF_TYPE) {
            if obj.trim_start().starts_with(OWL_ONTOLOGY) {
                has_module_fact = true;
            }
        } else if let Some(obj) = rest.strip_prefix(RDFS_COMMENT) {
            comment = ntriples_string_object(obj);
        } else if rest.starts_with(OWL_VERSION_IRI) {
            bail!(
                "vocabulary module `{name}` carries an owl:versionIRI in the tree ({rel}:{}); \
                 the projector stamps it",
                i + 1
            );
        }
    }
    if !has_module_fact {
        bail!("vocabulary module `{name}` has no `{iri} rdf:type owl:Ontology` fact in {rel}");
    }
    let shapes_rel = format!("{SHAPES_DIR}/{name}.ttl");
    let shapes = match std::fs::read_to_string(x0k_ontology::load::shapes_dir_for(&modules_root).join(format!("{name}.ttl"))) {
        Ok(text) => Some(text),
        // A module that constrains nothing has no shape file. Absence is the
        // ordinary case, so it must not be an error — the alternative would
        // make every module owe a file it may have nothing to put in.
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => None,
        Err(error) => return Err(error).with_context(|| format!("reading shapes for `{name}` at {shapes_rel}")),
    };
    if let Some(text) = &shapes {
        if let Some(line) = text.lines().position(|line| line.contains(INSTANCE_NAMESPACE)) {
            bail!(
                "shapes for `{name}` carry an instance fact ({shapes_rel}:{} names \
                 {INSTANCE_NAMESPACE}…>) — a shape constrains a vocabulary and says \
                 nothing a product says about itself",
                line + 1
            );
        }
    }
    Ok(VocabModule {
        name: name.to_string(),
        imports,
        comment,
        text,
        shapes,
    })
}

/// Render only the vocabulary texts the publication selected. Never consult
/// the compiled product vocabulary or fetch an import to fill out the picture.
fn selected_vocabulary_model(modules: &[VocabModule]) -> Result<x0k_ontology::concept_facts::OntologyModel> {
    use x0k_ontology::concept_facts::OntologyModel;
    let paths: Vec<PathBuf> = modules.iter().map(|m| PathBuf::from(format!("{}.ttl", m.name))).collect();
    let sources: Vec<_> = modules.iter().zip(&paths).map(|(module, path)|
        x0k_ontology::load::TurtleSource { name: path, text: &module.text }).collect();
    OntologyModel::parse_turtle_sources(&sources).context("parsing selected vocabulary")
}

fn vocabulary_overview(modules: &[VocabModule], palette: Option<&Palette>) -> Result<String> {
    let model = selected_vocabulary_model(modules)?;
    let selected: BTreeSet<_> = modules.iter()
        .map(|m| format!("{MODULE_IRI_BASE}{}", m.name)).collect();
    render_vocabulary_overview(&model, &selected, palette)
}

/// Module panels keep larger vocabularies legible without a crossing-edge
/// graph. Relationship columns preserve the complete declared domain/range.
fn render_vocabulary_overview(
    model: &x0k_ontology::concept_facts::OntologyModel,
    selected: &BTreeSet<String>, palette: Option<&Palette>,
) -> Result<String> {
    use x0k_ontology::concept_facts::*;
    use std::fmt::Write;
    let kinds = [
        (OWL_CLASS, "class"), (OWL_OBJECT_PROPERTY, "relationship"),
        (OWL_DATATYPE_PROPERTY, "data property"), (OWL_ANNOTATION_PROPERTY, "annotation"),
    ];
    let terms: BTreeMap<String, &'static str> = model.facts().iter().filter_map(|fact| {
        if fact.predicate != RDF_TYPE { return None; }
        let OntologyValue::Entity(kind) = &fact.value else { return None; };
        let label = kinds.iter().find(|(iri, _)| kind == iri)?.1;
        model.defining_modules(&fact.entity).iter().any(|module| selected.contains(module))
            .then(|| (fact.entity.clone(), label))
    }).collect();
    let label = |iri: &str| {
        let mut labels: Vec<_> = model.facts().iter().filter_map(|fact| match &fact.value {
            OntologyValue::Text(value) if fact.entity == iri && fact.predicate == RDFS_LABEL =>
                Some(value.clone()),
            _ => None,
        }).collect();
        labels.sort();
        labels.into_iter().next().unwrap_or_else(|| model.compact(iri).unwrap_or_else(|| iri.to_string()))
    };
    let endpoints = |iri: &str, predicate: &str| {
        let values: BTreeSet<_> = model.class_references(iri, predicate).into_iter().map(|target| {
            if terms.contains_key(&target) { label(&target) }
            else if let Some(local) = target.strip_prefix("http://www.w3.org/2001/XMLSchema#") {
                format!("xsd:{local}")
            } else { "(outside selection)".to_string() }
        }).collect();
        if values.is_empty() { "not specified".to_string() }
        else {
            let declarations = model.facts().iter().filter(|fact|
                fact.entity == iri && fact.predicate == predicate).count();
            values.into_iter().collect::<Vec<_>>().join(if declarations > 1 { " and " } else { " or " })
        }
    };
    let parents = |iri: &str| {
        let values: BTreeSet<_> = model.class_references(iri, RDFS_SUBCLASS_OF).into_iter()
            .filter(|parent| parent != iri).map(|parent| {
                if terms.contains_key(&parent) { label(&parent) }
                else { "(outside selection)".to_string() }
            }).collect();
        if values.is_empty() { String::new() }
        else { format!("is a {}", values.into_iter().collect::<Vec<_>>().join(" / ")) }
    };
    let (ink, paper, line, accent) = palette.map(|p|
        (p.light.ink.as_str(), p.light.paper.as_str(), p.light.line.as_str(), p.light.accent.as_str()))
        .unwrap_or(("#17252b", "#ffffff", "#b5c3c8", "#176b79"));
    let (ink, paper, line, accent) = (xml_escape(ink), xml_escape(paper), xml_escape(line), xml_escape(accent));
    let mut body = String::new();
    let mut y = 158usize;
    for module in model.modules().into_iter().filter(|m| selected.contains(&m.iri)) {
        let local: Vec<_> = terms.iter().filter(|(iri, _)|
            model.defining_modules(iri).contains(&module.iri)).collect();
        let classes: Vec<_> = local.iter().copied().filter(|(_, kind)| **kind == "class").collect();
        let properties: Vec<_> = local.iter().copied().filter(|(_, kind)| **kind != "class").collect();
        writeln!(body, "<g data-module=\"{}\"><text x=\"32\" y=\"{y}\" font-size=\"24\" font-weight=\"650\">{}</text>",
            xml_escape(&module.iri), xml_escape(&module.name))?;
        y += 24;
        let imports = module.imports.iter().filter(|iri| selected.contains(*iri))
            .map(|iri| module_name(iri).unwrap_or(iri)).collect::<Vec<_>>();
        let caption = format!("{} {} · {} {}{}", classes.len(),
            if classes.len() == 1 { "class" } else { "classes" }, properties.len(),
            if properties.len() == 1 { "property" } else { "properties" },
            if imports.is_empty() { String::new() } else { format!(" · imports {}", imports.join(", ")) });
        svg_text_lines(&mut body, &caption, 32, y, 108, 14)?;
        y += overview_lines(&caption, 108).len() * 19 + 8;
        if !classes.is_empty() {
            writeln!(body, "<text x=\"32\" y=\"{y}\" font-size=\"13\" fill=\"{accent}\">Concepts defined here</text>")?;
            y += 14;
        }
        for row in classes.chunks(3) {
            let height = row.iter().map(|(iri, _)| overview_lines(&label(iri), 34).len() * 19 + 30
                + if parents(iri).is_empty() { 0 } else { overview_lines(&parents(iri), 38).len() * 19 + 4 })
                .max().unwrap_or(49);
            for (column, (iri, _)) in row.iter().enumerate() {
                let x = 32 + column * 368;
                writeln!(body, "<g data-concept=\"{}\"><title>{}</title><rect x=\"{x}\" y=\"{y}\" width=\"352\" height=\"{height}\" rx=\"6\" fill=\"{paper}\" stroke=\"{line}\"/>",
                    xml_escape(iri), xml_escape(iri))?;
                svg_text_lines(&mut body, &label(iri), x + 14, y + 25, 34, 16)?;
                let parent = parents(iri);
                if !parent.is_empty() {
                    let parent_y = y + 29 + overview_lines(&label(iri), 34).len() * 19;
                    svg_text_lines(&mut body, &parent, x + 14, parent_y, 38, 13)?;
                }
                body.push_str("</g>\n");
            }
            y += height + 12;
        }
        if !properties.is_empty() {
            y += 18;
            writeln!(body, "<text x=\"32\" y=\"{y}\" font-size=\"16\" font-weight=\"600\">Predicates by domain</text>")?;
            y += 20;
            let mut groups: BTreeMap<(String, Vec<String>), Vec<_>> = BTreeMap::new();
            for (iri, kind) in properties {
                let mut identity = model.class_references(iri, RDFS_DOMAIN);
                identity.sort();
                identity.dedup();
                groups.entry((endpoints(iri, RDFS_DOMAIN), identity)).or_default().push((iri, kind));
            }
            for ((domain, _), mut predicates) in groups {
                predicates.sort_by_key(|(iri, _)| (label(iri), (*iri).clone()));
                let heading = format!("Domain: {domain}");
                let heading_height = overview_lines(&heading, 102).len() * 19 + 18;
                writeln!(body, "<g data-domain-group=\"{}\"><rect x=\"32\" y=\"{y}\" width=\"1088\" height=\"{heading_height}\" rx=\"4\" fill=\"{accent}\" fill-opacity=\"0.09\"/>", xml_escape(&domain))?;
                svg_text_lines(&mut body, &heading, 46, y + 24, 102, 16)?;
                y += heading_height + 20;
                writeln!(body, "<g fill=\"{accent}\" font-size=\"11\"><text x=\"46\" y=\"{y}\">PREDICATE</text><text x=\"600\" y=\"{y}\">RANGE</text></g>")?;
                y += 10;
                for (iri, kind) in predicates {
                    let range = endpoints(iri, RDFS_RANGE);
                    let name = label(iri);
                    let height = [&name, &range].iter()
                        .map(|value| overview_lines(value, 49).len() * 19 + 34).max().unwrap();
                    writeln!(body, "<g data-property=\"{}\" data-kind=\"{kind}\"><title>{}</title><path d=\"M32 {y} H1120\" stroke=\"{line}\"/>",
                        xml_escape(iri), xml_escape(iri))?;
                    writeln!(body, "<text x=\"565\" y=\"{}\" fill=\"{accent}\">→</text>", y + 24)?;
                    svg_text_lines(&mut body, &name, 46, y + 24, 49, 16)?;
                    svg_text_lines(&mut body, &range, 600, y + 24, 49, 15)?;
                    if *kind != "relationship" {
                        writeln!(body, "<text x=\"46\" y=\"{}\" font-size=\"11\" fill=\"{accent}\">{kind}</text>", y + height - 7)?;
                    }
                    body.push_str("</g>\\n");
                    y += height;
                }
                body.push_str("</g>\\n");
                y += 22;
            }
        }
        y += 36;
        body.push_str("</g>\n");
    }
    let classes = terms.values().filter(|kind| **kind == "class").count();
    Ok(format!("<svg xmlns=\"http://www.w3.org/2000/svg\" role=\"img\" aria-labelledby=\"title description\" viewBox=\"0 0 1152 {y}\" width=\"1152\" height=\"{y}\">\n\
        <title id=\"title\">The selected base vocabulary</title>\n\
        <desc id=\"description\">{} modules, {classes} classes and {} properties selected by this publication. Modules collect related predicates. The same domain can appear in several modules. Concepts defined here are shown as cards; predicates are grouped by domain. Union alternatives read as or. This vocabulary is a starting point; documents can declare other concepts.</desc>\n\
        <rect width=\"1152\" height=\"{y}\" fill=\"{paper}\"/>\n\
        <g fill=\"{ink}\" font-family=\"system-ui, sans-serif\"><text x=\"32\" y=\"45\" font-size=\"28\" font-weight=\"650\">The selected base vocabulary</text>\n\
        <text x=\"32\" y=\"75\" font-size=\"15\">A starting vocabulary. Documents can define other concepts and instances.</text>\n\
        <text x=\"32\" y=\"100\" font-size=\"15\">Modules collect related predicates. The same domain can appear in several modules.</text>\n{body}</g>\n</svg>\n",
        selected.len(), terms.len() - classes))
}

fn overview_lines(text: &str, width: usize) -> Vec<String> {
    let chars: Vec<_> = text.chars().collect();
    if chars.is_empty() { return vec![String::new()]; }
    chars.chunks(width).map(|chunk| chunk.iter().collect()).collect()
}

fn svg_text_lines(out: &mut String, text: &str, x: usize, y: usize, width: usize, size: usize) -> Result<()> {
    use std::fmt::Write;
    for (row, line) in overview_lines(text, width).iter().enumerate() {
        writeln!(out, "<text x=\"{x}\" y=\"{}\" font-size=\"{size}\">{}</text>", y + row * 19, xml_escape(line))?;
    }
    Ok(())
}

#[cfg(test)]
mod overview_tests {
    use super::{render_vocabulary_overview, BTreeSet};
    use x0k_ontology::concept_facts::*;

    #[test]
    fn overview_covers_property_kinds_and_every_union_endpoint() {
        let module = "https://0k.computer/ontology/document";
        let a = "https://0k.computer/ontology#A";
        let b = "https://0k.computer/ontology#B";
        let relation = "https://0k.computer/ontology#pointsTo";
        let union = "urn:x0k:ontology:blank:union";
        let head = "urn:x0k:ontology:blank:head";
        let tail = "urn:x0k:ontology:blank:tail";
        let mut facts = vec![OntologyFact::entity(module, RDF_TYPE, OWL_ONTOLOGY)];
        for (iri, kind) in [
            (a, OWL_CLASS), (b, OWL_CLASS), (relation, OWL_OBJECT_PROPERTY),
            ("https://0k.computer/ontology#title", OWL_DATATYPE_PROPERTY),
            ("https://0k.computer/ontology#note", OWL_ANNOTATION_PROPERTY),
        ] {
            facts.push(OntologyFact::entity(iri, RDF_TYPE, kind));
            facts.push(OntologyFact::entity(iri, RDFS_IS_DEFINED_BY, module));
        }
        facts.extend([
            OntologyFact::entity(relation, RDFS_DOMAIN, union),
            OntologyFact::entity(relation, RDFS_RANGE, union),
            OntologyFact::entity(union, OWL_UNION_OF, head),
            OntologyFact::entity(head, RDF_FIRST, a),
            OntologyFact::entity(head, RDF_REST, tail),
            OntologyFact::entity(tail, RDF_FIRST, b),
            OntologyFact::entity(tail, RDF_REST, RDF_NIL),
        ]);
        let svg = render_vocabulary_overview(&OntologyModel::new(facts),
            &BTreeSet::from([module.to_string()]), None).unwrap();
        assert_eq!(svg.matches("data-concept=").count(), 2);
        assert_eq!(svg.matches("data-property=").count(), 3);
        assert!(svg.contains("data-domain-group=\"x0k:A or x0k:B\""), "{svg}");
        assert!(!svg.contains("x0k:A and x0k:B"), "{svg}");
        for kind in ["relationship", "data property", "annotation"] {
            assert!(svg.contains(&format!("data-kind=\"{kind}\"")));
        }
    }

    #[test]
    fn overview_groups_predicates_by_domain_within_each_module() {
        let first = "https://0k.computer/ontology/first";
        let second = "https://0k.computer/ontology/second";
        let a = "https://0k.computer/ontology#A";
        let b = "https://0k.computer/ontology#B";
        let mut facts = vec![
            OntologyFact::entity(first, RDF_TYPE, OWL_ONTOLOGY),
            OntologyFact::entity(second, RDF_TYPE, OWL_ONTOLOGY),
        ];
        for class in [a, b] {
            facts.push(OntologyFact::entity(class, RDF_TYPE, OWL_CLASS));
            facts.push(OntologyFact::entity(class, RDFS_IS_DEFINED_BY, first));
        }
        for (name, module, domain) in [
            ("alpha", first, b), ("zeta", first, a), ("beta", first, a), ("other", second, a),
        ] {
            let iri = format!("https://0k.computer/ontology#{name}");
            facts.extend([
                OntologyFact::entity(&iri, RDF_TYPE, OWL_OBJECT_PROPERTY),
                OntologyFact::entity(&iri, RDFS_IS_DEFINED_BY, module),
                OntologyFact::entity(&iri, RDFS_DOMAIN, domain),
                OntologyFact::text(&iri, RDFS_LABEL, name),
            ]);
        }
        let selection = BTreeSet::from([first.to_string(), second.to_string()]);
        let svg = render_vocabulary_overview(&OntologyModel::new(facts.clone()), &selection, None).unwrap();
        let sections: Vec<_> = svg.split("<g data-module=").skip(1).collect();
        assert_eq!(sections.len(), 2);
        let groups: Vec<_> = sections[0].split("<g data-domain-group=").skip(1).collect();
        assert_eq!(groups.len(), 2);
        assert!(groups[0].starts_with("\"x0k:A\""));
        assert!(groups[1].starts_with("\"x0k:B\""));
        let beta = groups[0].find("data-property=\"https://0k.computer/ontology#beta\"").unwrap();
        let zeta = groups[0].find("data-property=\"https://0k.computer/ontology#zeta\"").unwrap();
        assert!(beta < zeta, "predicates are sorted by label within the domain");
        assert!(!groups[0].contains("#alpha"));
        assert!(groups[1].contains("#alpha"));
        assert!(sections[1].contains("data-domain-group=\"x0k:A\""));
        assert!(svg.contains("Concepts defined here"));
        assert!(svg.contains("The same domain can appear in several modules."));
        let reversed = render_vocabulary_overview(&OntologyModel::new(facts.into_iter().rev()), &selection, None).unwrap();
        assert_eq!(svg, reversed);
    }

    #[test]
    fn overview_escapes_labels_and_omits_unselected_terms_and_endpoints() {
        let selected = "https://0k.computer/ontology/document";
        let private = "https://0k.computer/ontology/private";
        let class = "https://0k.computer/ontology#Document";
        let secret = "https://0k.computer/ontology#Secret";
        let property = "https://0k.computer/ontology#mentions";
        let facts = vec![
            OntologyFact::entity(selected, RDF_TYPE, OWL_ONTOLOGY),
            OntologyFact::entity(private, RDF_TYPE, OWL_ONTOLOGY),
            OntologyFact::entity(class, RDF_TYPE, OWL_CLASS),
            OntologyFact::entity(class, RDFS_IS_DEFINED_BY, selected),
            OntologyFact::text(class, RDFS_LABEL, "A <document> & notes"),
            OntologyFact::entity(secret, RDF_TYPE, OWL_CLASS),
            OntologyFact::entity(secret, RDFS_IS_DEFINED_BY, private),
            OntologyFact::text(secret, RDFS_LABEL, "Never disclose me"),
            OntologyFact::entity(property, RDF_TYPE, OWL_OBJECT_PROPERTY),
            OntologyFact::entity(property, RDFS_IS_DEFINED_BY, selected),
            OntologyFact::entity(property, RDFS_DOMAIN, class),
            OntologyFact::entity(property, RDFS_RANGE, secret),
        ];
        let selection = BTreeSet::from([selected.to_string()]);
        let svg = render_vocabulary_overview(&OntologyModel::new(facts.clone()), &selection, None).unwrap();
        assert!(svg.contains("A &lt;document&gt; &amp; notes"));
        assert!(svg.contains("(outside selection)"));
        assert!(!svg.contains("Never disclose"));
        assert!(!svg.contains("#Secret"));
        let reversed = render_vocabulary_overview(&OntologyModel::new(facts.into_iter().rev()), &selection, None).unwrap();
        assert_eq!(svg, reversed, "fact ordering cannot change the diagram");
    }
}

impl VocabModule {
    /// The file with `owl:versionIRI <module IRI>/<version>` inserted at
    /// its sorted position among the triple lines (the header comments and
    /// the blank line after them stay put), otherwise byte-identical.
    fn stamped(&self, version: &str) -> String {
        let stamp = format!(
            "<{base}{name}> {OWL_VERSION_IRI} <{base}{name}/{version}> .\n",
            base = MODULE_IRI_BASE,
            name = self.name
        );
        let mut out = String::with_capacity(self.text.len() + stamp.len());
        let mut placed = false;
        for line in self.text.split_inclusive('\n') {
            let is_triple = !line.starts_with('#') && !line.trim().is_empty();
            if !placed && is_triple && line.as_bytes() > stamp.as_bytes() {
                out.push_str(&stamp);
                placed = true;
            }
            out.push_str(line);
        }
        if !placed {
            if !out.ends_with('\n') && !out.is_empty() {
                out.push('\n');
            }
            out.push_str(&stamp);
        }
        out
    }
}
```

## A collection's own vocabulary

Everything above is *our* vocabulary: modules named under `publishes`,
read from our ontology directories, stamped with the publication's
version, refused if they import outside the x0k-hosted set or carry an
instance fact, and carried inside `x0k-ontology` when that crate ships.
A collection typed in a module of its own — `acme:Report` — is read
against that module through `--vocabulary`, and until now the module
stayed behind: the projection declared `acme:` in every document and
gave its reader no way to know what an `acme:Report` is. `check` in the
projected repository could not read a single header.

So the modules a projection's documents need travel with them. *Need*
is read off the documents themselves: every prefix a shipped document's
header or graph blocks write a name in, matched against the namespace
each module of the `--vocabulary` directories declares. A module that
supplies one ships, and so does everything it imports there, because a
module directory has to load on its own — that is what `--vocabulary`
asks of one, and what the projected `check --vocabulary` will ask of
this one. A module this build already compiled is not shipped for being
used (`x0k:` needs no file), only for being imported. The files cross
byte for byte: none of our module contract applies to someone else's
module — no stamp, no instance refusal, no x0k-hosted import rule —
because that contract is how *we* version and disclose ours, and the
collection's module is the collection's.

They land in `ontology/modules/` at the projection root, beside ours when
ours ship there, and `PROVENANCE.json` names them under `vocabulary`.
A publication that ships `x0k-ontology` carries our modules inside that
crate, where a build script compiles every file it finds; a collection's
module there would be compiled into our vocabulary crate, so that pairing
refuses until something needs it.

<a name="chunk-collection-vocabulary"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#collection-vocabulary`</sub>

```rust {#collection-vocabulary}
/// A module of a collection's own vocabulary, as a `--vocabulary`
/// directory holds it.
struct CollectionModule {
    name: String,
    iri: String,
    imports: Vec<String>,
    /// The prefixes its namespace is written with.
    prefixes: BTreeSet<String>,
    text: String,
    shapes: Option<String>,
}

/// The collection modules the shipped `documents` need: each module of the
/// vocabulary's directories whose namespace a document writes a name in,
/// with its imports there, in name order. A module this build compiled
/// ships only when imported; one the publication already ships as ours,
/// by name, does not ship twice.
fn collection_modules(
    vocabulary: &Vocabulary,
    documents: &[(String, String)],
    ours: &[VocabModule],
) -> Result<Vec<CollectionModule>> {
    use x0k_ontology::concept_facts::OntologyModel;
    if vocabulary.dirs().is_empty() {
        return Ok(Vec::new());
    }
    let compiled: BTreeSet<String> =
        OntologyModel::shipped().modules().into_iter().map(|m| m.iri).collect();
    let mut available: BTreeMap<String, CollectionModule> = BTreeMap::new();
    for dir in vocabulary.dirs() {
        let model = OntologyModel::load(dir)
            .map_err(|e| anyhow!("loading a vocabulary from {}: {e}", dir.display()))?;
        let namespaces = model.extension_namespaces();
        let shapes_dir = x0k_ontology::load::shapes_dir_for(dir);
        for module in model.modules() {
            if available.contains_key(&module.iri) {
                continue; // the first directory named wins, as in reading
            }
            let path = dir.join(format!("{}.ttl", module.name));
            let text = std::fs::read_to_string(&path)
                .with_context(|| format!("reading vocabulary module {}", path.display()))?;
            let shapes = std::fs::read_to_string(shapes_dir.join(format!("{}.ttl", module.name))).ok();
            let prefixes = namespaces
                .iter()
                .filter(|(_, namespace)| Some(namespace) == module.namespace.as_ref())
                .map(|(prefix, _)| prefix.clone())
                .collect();
            available.insert(
                module.iri.clone(),
                CollectionModule {
                    name: module.name,
                    iri: module.iri,
                    imports: module.imports,
                    prefixes,
                    text,
                    shapes,
                },
            );
        }
    }
    let used: BTreeSet<String> = documents.iter().flat_map(|(_, text)| document_prefixes(text)).collect();
    let mut pending: Vec<String> = available
        .values()
        .filter(|m| !compiled.contains(&m.iri) && m.prefixes.iter().any(|p| used.contains(p)))
        .map(|m| m.iri.clone())
        .collect();
    let mut shipping: BTreeSet<String> = BTreeSet::new();
    while let Some(iri) = pending.pop() {
        if !shipping.insert(iri.clone()) {
            continue;
        }
        if let Some(module) = available.get(&iri) {
            pending.extend(module.imports.iter().cloned());
        }
    }
    let ours: BTreeSet<&str> = ours.iter().map(|m| m.name.as_str()).collect();
    let mut out: Vec<CollectionModule> = available
        .into_values()
        .filter(|m| shipping.contains(&m.iri) && !ours.contains(m.name.as_str()))
        .collect();
    out.sort_by(|a, b| a.name.cmp(&b.name));
    Ok(out)
}

/// Every prefix a document's header and graph blocks write a name in.
fn document_prefixes(text: &str) -> BTreeSet<String> {
    use pulldown_cmark::{CodeBlockKind, Event, Parser, Tag, TagEnd};
    let mut used = BTreeSet::new();
    let mut inside = false;
    let mut block = String::new();
    for event in Parser::new(text) {
        match event {
            Event::Start(Tag::CodeBlock(CodeBlockKind::Fenced(info))) => {
                inside = is_marker(&info, "folio:document") || is_marker(&info, "folio:graph");
                block.clear();
            }
            Event::Text(t) if inside => block.push_str(&t),
            Event::End(TagEnd::CodeBlock) if inside => {
                used.extend(turtle_prefixes_used(&block));
                inside = false;
            }
            _ => {}
        }
    }
    used
}
```

## The source a mirror quotes

A document can quote code it does not own: a `from=` chunk names a file
and a symbol, and `check` holds the chunk's body to what the file says.
A chapter's mirror of its own crate's source travels with the crate. A
mirror of anything else — the Python module a page explains, a script
beside the documents — used to travel without its source, and the
projection's `check` then failed on a file that was never there. The
source ships now, at the path the mirror names, so the mirror resolves in
the repository exactly as it did in the collection.

What cannot ship is refused by name, before anything is written: a source
inside a crate the publication does not publish (shipping the file would
publish part of that crate), a `@generated` source whose chapter does not
ship (the copy would be generated code with no document behind it), and
a path the collection does not hold at all. A generated source whose
chapter does ship needs nothing: the chapter produces it.

<a name="chunk-mirrored-sources"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#mirrored-sources`</sub>

```rust {#mirrored-sources}
/// The hand-written files the shipped `documents`' `from=` mirrors quote
/// that no published crate carries, collection-relative. Refuses a source in
/// an unpublished crate, a generated source whose chapter does not ship, and
/// a source the collection does not hold.
fn mirrored_sources(
    workspace: &Path,
    packages: &SourcePackages,
    published: &BTreeSet<String>,
    literate_set: &BTreeSet<String>,
    documents: &[(String, String)],
) -> Result<BTreeSet<String>> {
    let mut sources = BTreeSet::new();
    for (doc, text) in documents {
        let Ok(parsed) = parse_document(text) else { continue };
        for chunk in parsed.chunks.values().flatten() {
            let Some(from) = &chunk.from else { continue };
            let rel = from.to_string_lossy().to_string();
            let path = workspace.join(from);
            // The innermost package holding the file: a workspace whose root
            // is itself a package holds every file, and owns none of them
            // ahead of a member.
            let owner = path.canonicalize().ok().and_then(|abs| {
                packages
                    .roots
                    .iter()
                    .filter(|(_, root)| abs.starts_with(root))
                    .max_by_key(|(_, root)| root.components().count())
                    .map(|(name, _)| name.clone())
            });
            match owner {
                Some(name) if published.contains(&name) => continue,
                Some(name) => bail!(
                    "{doc} mirrors `{rel}` (chunk `{}`), which is source of `{name}` — a crate this \
                     publication does not publish; shipping the file would publish part of it",
                    chunk.name
                ),
                None => {}
            }
            if !path.is_file() {
                bail!(
                    "{doc} mirrors `{rel}` (chunk `{}`), which the collection does not hold — a \
                     mirror the repository cannot resolve",
                    chunk.name
                );
            }
            if let Some(source) = generated_source(&path) {
                if literate_set.contains(&source) {
                    continue;
                }
                bail!(
                    "{doc} mirrors `{rel}` (chunk `{}`), which is generated from {source} — a \
                     chapter this publication does not ship, so the copy would be generated code \
                     with no document behind it",
                    chunk.name
                );
            }
            sources.insert(rel);
        }
    }
    Ok(sources)
}

/// Copy each mirrored source to its own path in the projection.
fn write_mirrored_sources(workspace: &Path, output_dir: &Path, sources: &BTreeSet<String>) -> Result<()> {
    for rel in sources {
        let dst = output_dir.join(rel);
        if let Some(parent) = dst.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::copy(workspace.join(rel), &dst).with_context(|| format!("copying mirrored source {rel}"))?;
        tracing::info!(path = %rel, "region_repo.mirrored_source.copied");
    }
    Ok(())
}

/// Tangle each named chapter no crate vendors, in place in the projection.
fn retangle_named_chapters(output_dir: &Path, literate: &[LiterateDoc]) -> Result<()> {
    for doc in literate.iter().filter(|d| d.retangle) {
        tangle_document(&output_dir.join(&doc.rel), output_dir, &PipelineRegistry::default())
            .with_context(|| format!("tangling {} in the projection", doc.rel.display()))?;
        tracing::info!(doc = %doc.id, "region_repo.chapter.retangled");
    }
    Ok(())
}
```

## The files a publication carries

A crate can read files that are neither its own source nor a document:
a vendored tree it builds programs with, data its tests are held to. In
the collection they sit beside the crate, and the crate finds them there;
a projection that leaves them behind builds and then fails every test
that reads one. A mirror cannot reach them — nothing quotes a compiler
seed — and widening a crate to swallow a tree it does not own would
change what the crate is. So the publication says it outright:
`x0k:carries` names collection-relative paths, each a file or a
directory, and the projection ships them as the collection holds them,
at the same path. `x0k-plan` is the case that asked: its evaluator
compiles with the Gallowglass fork at `third-party/gallowglass`, and its
contract tests read the specification text beside their chapter.

A directory carries the files its version control tracks — what
`jj file list` or `git ls-files` answers for it — so a build product or a
cache beside the tree never rides along; a collection under neither is
walked whole, `.git` and `target` aside. The rules a mirror's source
answers to hold here too, and refuse before anything is written: a path
that is not plain and relative, a path the collection does not hold, a
path inside a crate or holding one (a crate ships by `publishes`, whole
or not at all), and a `@generated` file whose chapter does not ship. A
generated file whose chapter does ship is left to the chapter, which
writes it. A carried file is hand-written source to a receiver: it is
recorded with the mirrored sources in `PROVENANCE.json`'s `sources`,
projected path to collection path, and an edit to it is routed back to
where it came from.

<a name="chunk-carried-files"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#carried-files`</sub>

```rust {#carried-files}
/// The files the publication's `x0k:carries` paths name, collection-relative
/// and sorted: each file named, and every tracked file under each directory
/// named. Refuses a path that is not plain and relative, one the collection
/// does not hold, one inside a crate or holding one, and a `@generated` file
/// whose chapter does not ship; a generated file whose chapter ships is left
/// to that chapter.
fn carried_files(
    env: &Colophon,
    workspace: &Path,
    packages: &SourcePackages,
    literate_set: &BTreeSet<String>,
) -> Result<BTreeSet<String>> {
    let mut files = BTreeSet::new();
    for raw in header_literals(env, "x0k:carries") {
        let rel = raw.trim().trim_end_matches('/').to_string();
        let path = Path::new(&rel);
        // Plain: relative, nothing but named components, and spelled in
        // characters a version-control query reads as a path.
        let plain = !rel.is_empty()
            && path.components().all(|c| matches!(c, std::path::Component::Normal(_)))
            && rel.chars().all(|c| c.is_ascii_alphanumeric() || matches!(c, '.' | '_' | '-' | '/'));
        if !plain {
            bail!("`x0k:carries` entry `{raw}` is not a plain collection-relative path");
        }
        let abs = workspace.join(path);
        if !abs.exists() {
            bail!("`x0k:carries` names `{rel}`, which the collection does not hold");
        }
        let canonical = abs.canonicalize()?;
        if let Some((name, _)) = packages
            .roots
            .iter()
            .find(|(_, root)| canonical.starts_with(root) || root.starts_with(&canonical))
        {
            bail!(
                "`x0k:carries` names `{rel}`, which lies in or holds crate `{name}` — a crate \
                 ships by `publishes`, whole, never as carried files"
            );
        }
        for file in tracked_files(workspace, &rel)? {
            if let Some(source) = generated_source(&workspace.join(&file)) {
                if literate_set.contains(&source) {
                    continue;
                }
                bail!(
                    "`x0k:carries` would ship `{file}`, which is generated from {source} — a \
                     chapter this publication does not ship"
                );
            }
            files.insert(file);
        }
    }
    Ok(files)
}

/// The files under `rel` the collection's version control tracks,
/// collection-relative: `jj file list`, else `git ls-files`, else (a
/// collection under neither) a walk that skips `.git` and `target`.
fn tracked_files(workspace: &Path, rel: &str) -> Result<Vec<String>> {
    let queries: [(&str, &[&str]); 2] = [("jj", &["file", "list", "--"]), ("git", &["ls-files", "--"])];
    for (tool, args) in queries {
        let Ok(out) = std::process::Command::new(tool)
            .current_dir(workspace)
            .args(args)
            .arg(rel)
            .output()
        else {
            continue;
        };
        if !out.status.success() {
            continue;
        }
        let files: Vec<String> = String::from_utf8_lossy(&out.stdout)
            .lines()
            .filter(|line| !line.is_empty())
            .map(str::to_string)
            .collect();
        if files.is_empty() {
            bail!("`x0k:carries` names `{rel}`, under which {tool} tracks no file");
        }
        return Ok(files);
    }
    let mut files = Vec::new();
    for entry in walkdir::WalkDir::new(workspace.join(rel))
        .sort_by_file_name()
        .into_iter()
        .filter_entry(|e| !matches!(e.file_name().to_str(), Some(".git" | "target")))
    {
        let entry = entry?;
        if entry.file_type().is_file() {
            files.push(entry.path().strip_prefix(workspace)?.to_string_lossy().to_string());
        }
    }
    Ok(files)
}

/// Copy each carried file from the collection to its projected path.
fn write_carried_files(workspace: &Path, output_dir: &Path, carried: &BTreeMap<String, String>) -> Result<()> {
    for (projected, source) in carried {
        let dst = output_dir.join(projected);
        if let Some(parent) = dst.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::copy(workspace.join(source), &dst).with_context(|| format!("copying carried file {source}"))?;
    }
    tracing::info!(files = carried.len(), "region_repo.carried.copied");
    Ok(())
}
```

## The literate documents

The literate set is discovered in one walk of the collection — every
Markdown file under the workspace, as the named documents are found
(`collection::collection_documents`), so a chapter is found by the id
its header declares wherever its authors filed it, and an `excludes` id in
any namespace matches it there. The walk sorts what it finds three ways.
First, every document whose `folio:tangleCrate` names a published crate
— the tangled chapters, each with a sidecar. Then the *areas* those
chapters live in (the directory each sits in) admit their prose-only
chapters: a document in such an area with no tangle configuration at all
is an overview or protocol description that the tangled chapters cite
(`tangle/protocol.md` is the one the crate chapter tells a newcomer to
read first), and it ships with them. A document that *does* tangle, to a
crate that is not published (`tangle/bundle.md` → `x0k-tangle-bundle`),
stays out: its area is published but its subject is not.

Third, a chapter whose target is **not a Cargo crate** — a `.py` or a
`.ts` file, a Gallowglass seed, anything a tangle configuration can name
that no `Cargo.toml` owns. It has no crate to follow, so it ships when
the publication names it under `publishes`, by its id, and then it ships
whole: the chapter, and everything it tangles to, re-tangled inside the
projection so the `tools/ci` re-tangle finds the tree exactly as it left
it. One that sits in a published area unnamed is refused by name — the
alternative, which this projector used to do, is to leave it out without
a word while the area around it ships, and a reader of that area would
never learn the chapter existed. A publication answers the refusal by
naming the chapter or by excluding it; either is a decision on the
record. A chapter named under `publishes` that tangles into a Cargo
crate is left to the named-document step, which refuses it: it follows
its crate.

The set is sorted by path so `PROVENANCE.json` is stable across runs.

Each document arrives carrying what the contents page will say about
it — the crate its chapters back, the title it heads with, its
header's `x0k:summary`, the concept pages it `presupposes` and the
affordances it `realizes` — read here because the header and the body
are already in hand here, and asked for again nowhere. The two edges are
read from the prose first: a chapter links the concept page in the
sentence that needs it and the affordance where it realizes it, and the
link is the edge ([`inline-entities.md`](../folio/inline-entities.md)
§ "Links authored inside prose"); a header edge is admitted
and unioned in.

<a name="chunk-discover-literate-docs-fn"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#discover-literate-docs-fn`</sub>

```rust {#discover-literate-docs-fn}
/// One document of the literate set: its workspace-relative path, whether it
/// tangles (and so has a sidecar to carry) or is prose only, and the three
/// facts the contents page is written from — the crate its chapters back, the
/// title it heads with, and the `x0k:summary` its own header declares.
struct LiterateDoc {
    rel: PathBuf,
    tangled: bool,
    /// A chapter the publication named whose target no Cargo crate owns:
    /// nothing vendors its outputs, so the projection tangles it in place,
    /// and its sidecar is the one that tangle writes.
    retangle: bool,
    crate_name: Option<String>,
    title: String,
    summary: Option<String>,
    /// The id its header declares — how a proof names its chapter.
    id: String,
    /// The concept pages it `presupposes` — a prose link to a wiki page,
    /// or a header edge — in the order met: what a reader needs before
    /// this chapter makes sense, and what its contents group *rests on*.
    presupposes: Vec<String>,
    /// The affordances it `realizes` — a prose link to an affordance, or
    /// a header edge — in the order met: what its page lists it under.
    realizes: Vec<String>,
}

/// A document's area — the directory under the implementation root it lives
/// in — and its stem, the two names a contents marker orders by.
fn doc_area(rel: &Path) -> String {
    rel.parent()
        .and_then(Path::file_name)
        .map(|s| s.to_string_lossy().to_string())
        .unwrap_or_default()
}

fn doc_stem(rel: &Path) -> String {
    rel.file_stem().unwrap_or_default().to_string_lossy().to_string()
}

/// A document's title: its first `# ` heading, which is what a reader is
/// offered as the link text. A document with none falls back to its stem —
/// the title is the *name* of the entry, not its description, so a missing
/// one degrades to a filename rather than refusing the projection.
fn heading_title(body: &str, rel: &Path) -> String {
    body.lines()
        .find_map(|l| l.strip_prefix("# "))
        .map(|t| t.trim().to_string())
        .filter(|t| !t.is_empty())
        .unwrap_or_else(|| doc_stem(rel))
}

/// What a candidate chapter's header says it tangles to.
#[derive(Clone, Copy, PartialEq, Eq)]
enum ChapterTarget {
    /// No tangle configuration: a prose-only chapter.
    Prose,
    /// A Cargo crate — published or not, `crate_name` says which.
    Cargo,
    /// Anything no `Cargo.toml` owns: a `.py`, a `.ts`, a seed.
    Other,
}

/// Discover the literate set and the named chapters it claimed: docs whose
/// `folio:tangleCrate` names a published crate, the prose-only docs (no
/// tangle configuration) in the same area directories, and the chapters
/// `named` selects whose target is not a Cargo crate. Docs that tangle to an
/// unpublished crate stay out even when their area is published; a
/// non-Cargo chapter in a published area that nobody named is refused.
fn discover_literate_docs(
    workspace: &Path,
    vocabulary: &Vocabulary,
    packages: &SourcePackages,
    published: &BTreeSet<String>,
    excluded_docs: &BTreeSet<String>,
    named: &[DocSelection],
) -> Result<(Vec<LiterateDoc>, BTreeSet<String>)> {
    // A section is cut from a document, never a chapter selected whole.
    let named: BTreeSet<String> = named
        .iter()
        .filter(|sel| sel.id.fragment.is_none())
        .map(|sel| sel.id.to_string())
        .collect();
    // An excluded id that matches no document excludes nothing, silently —
    // which is the shape of the defect this severance exists to close. Track
    // what was matched and refuse a name that hit nothing.
    let mut unmatched: BTreeSet<String> = excluded_docs.clone();
    // Each candidate, paired with what its header says it tangles to — the
    // fact that separates a prose-only chapter from one that tangles to a
    // crate this publication does not ship, and both from one no crate owns.
    let mut candidates: Vec<(LiterateDoc, ChapterTarget)> = Vec::new();
    for path in crate::collection::collection_documents(workspace) {
        let Ok(text) = std::fs::read_to_string(&path) else {
            continue;
        };
        let Ok((env, body)) = vocabulary.read(&text) else {
            continue;
        };
        if excluded_docs.contains(&env.id) {
            unmatched.remove(&env.id);
            tracing::info!(doc = %env.id, "region_repo.document.excluded");
            continue;
        }
        let rel = path.strip_prefix(workspace).unwrap_or(&path).to_path_buf();
        let crate_path = env.tangle.as_ref().and_then(|t| t.crate_name.as_deref());
        let target = match (&env.tangle, crate_path) {
            (None, _) => ChapterTarget::Prose,
            (Some(_), Some(path)) if packages.is_cargo_target(path) => ChapterTarget::Cargo,
            (Some(_), _) => ChapterTarget::Other,
        };
        // The edges the chapter declares in its prose, unioned with the
        // header's: a link is the edge, written where the sentence needs
        // it (`x0k_folio::document_edges`).
        let edges = x0k_folio::document_edges(&env.edges, &body);
        let doc = LiterateDoc {
            title: heading_title(&body, &rel),
            crate_name: crate_path.and_then(|path| packages.chapter_package(path)),
            summary: env.summary.clone(),
            id: env.id.clone(),
            presupposes: edges.get("x0k:presupposes").cloned().unwrap_or_default(),
            realizes: edges.get("x0k:realizes").cloned().unwrap_or_default(),
            tangled: false,
            retangle: false,
            rel,
        };
        candidates.push((doc, target));
    }
    if !unmatched.is_empty() {
        bail!(
            "`excludes` names literate document(s) no document in the collection declares \
             as its id: {unmatched:?} — an id that matches nothing severs nothing"
        );
    }
    let ships = |doc: &LiterateDoc| doc.crate_name.as_deref().is_some_and(|c| published.contains(c));
    let areas: BTreeSet<PathBuf> = candidates
        .iter()
        .filter(|(doc, target)| *target == ChapterTarget::Cargo && ships(doc))
        .filter_map(|(doc, _)| doc.rel.parent().map(Path::to_path_buf))
        .collect();
    let in_area = |doc: &LiterateDoc| doc.rel.parent().is_some_and(|a| areas.contains(a));
    let mut claimed: BTreeMap<String, PathBuf> = BTreeMap::new();
    let mut unnamed: Vec<String> = Vec::new();
    let mut docs: Vec<LiterateDoc> = Vec::new();
    for (mut doc, target) in candidates {
        match target {
            ChapterTarget::Prose => {
                if in_area(&doc) {
                    docs.push(doc);
                }
            }
            ChapterTarget::Cargo => {
                if ships(&doc) {
                    doc.tangled = true;
                    docs.push(doc);
                }
            }
            ChapterTarget::Other if named.contains(&doc.id) => {
                if let Some(first) = claimed.insert(doc.id.clone(), doc.rel.clone()) {
                    bail!(
                        "`publishes` names `{}`, and both {} and {} declare it as their id — \
                         an id addresses one document",
                        doc.id,
                        first.display(),
                        doc.rel.display()
                    );
                }
                doc.tangled = true;
                doc.retangle = true;
                docs.push(doc);
            }
            ChapterTarget::Other => {
                if in_area(&doc) {
                    unnamed.push(format!("{} ({})", doc.id, doc.rel.display()));
                }
            }
        }
    }
    if !unnamed.is_empty() {
        bail!(
            "chapter(s) tangling to something no Cargo crate owns sit beside chapters this \
             publication ships, and it neither publishes nor excludes them: {} — name each \
             under `publishes` to ship it with what it tangles to, or under `excludes` to \
             hold it back",
            unnamed.join(", ")
        );
    }
    docs.sort_by(|a, b| a.rel.cmp(&b.rel));
    Ok((docs, claimed.into_keys().collect()))
}
```

Each document is copied at its canonical path, so the sidecar's
recorded output paths stay valid inside the projection; a tangled
chapter's sidecar travels with it, a prose chapter has none. The
returned map (canonical path → projected path, identity today) is the
`path_map` in `PROVENANCE.json` — the seam a receiver uses to route a
contributor's edit back to the document it came from.

A chapter does not cross as its bytes. The public repository is read
through a renderer the projector does not own, and that renderer keeps
one word of a fence's info-string, leaves `<<name>>` literal and has no
`x0k:` scheme — so each chapter is woven for it on the way out
([`region-gfm.md`](region-gfm.md)): a caption above every named fence,
`x0k:` links rewritten to where the projection put their targets, nothing
else touched. The weave is a projection and not a fork on two counts the
chapter pins by test: the woven chapter tangles to the bytes the source
does, and it inverts line for line, which is what lets
[`receiving.md`](receiving.md) route a contribution made against the
woven text back to the corpus document. The sidecar records the woven
text's hash, because that is the text the projection's own re-tangle
gate hashes.

A chapter whose crate owns its manifest has that manifest projected
with it. A chapter whose crate directory holds no manifest, a web
package's say, has none to project and crosses as it is.

<a name="chunk-copy-literate-docs"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#copy-literate-docs`</sub>

```rust {#copy-literate-docs}
/// Weave each literate doc for the forge and write it at its corpus-relative
/// path (so sidecar output paths stay valid), and, for tangled docs, its
/// `<stem>.tangle-map.json` sidecar
/// re-hashed over the woven text and with its `source` repo-relative.
/// Returns the published-path → canonical-path map for the provenance seam.
/// A generated manifest's public source must generate its public bytes.
/// Support one complete owner; assembled manifests need an explicit seam.
fn project_manifest_chunk(
    text: &str, rel: &str, package: Option<&str>, target: &str, output_dir: &Path,
) -> Result<String> {
    let Some(manifest_path) = package.map(|p| output_dir.join(p).join(target)).filter(|p| p.is_file()) else { return Ok(text.to_string()); };
    let manifest = std::fs::read_to_string(&manifest_path)?;
    if generated_source(&manifest_path).as_deref() != Some(rel) {
        return Ok(text.to_string());
    }
    let parsed = parse_document(text)?;
    let candidates: Vec<_> = parsed.chunks.values().flatten().filter(|chunk| {
        let lang_root = chunk.lang.as_ref()
            .and_then(|lang| parsed.tangle_roots.iter().find(|(l, _)| l == lang))
            .map(|(_, path)| path);
        chunk.file_target.as_ref().or(lang_root).or(parsed.tangle_root.as_ref())
            .is_some_and(|path| path == Path::new(target))
    }).collect();
    let supported = candidates.len() == 1 && candidates[0].bodies.len() == 1
        && !candidates[0].is_from_ref() && !candidates[0].is_media
        && crate::chunk::find_chunk_refs(&candidates[0].bodies[0].text)
            .iter().all(|reference| reference.escaped);
    if !supported {
        bail!("{} generates Cargo.toml from an assembled or unsupported manifest; \
            repository projection requires one complete manifest chunk", rel);
    }
    let chunk = candidates[0];
    let lines: Vec<_> = text.split_inclusive('\n').collect();
    let opening = chunk.bodies[0].source_line;
    let line = lines.get(opening).context("manifest chunk opening is outside its document")?;
    let trimmed = line.trim_start();
    let delimiter = trimmed.chars().next().context("manifest chunk has no fence")?;
    if delimiter != char::from(96) && delimiter != '~' {
        bail!("{} manifest chunk must use a fenced code block", rel);
    }
    let width = trimmed.chars().take_while(|c| *c == delimiter).count();
    if width < 3 { bail!("{} manifest chunk has an invalid fence", rel); }
    let closing = lines.iter().enumerate().skip(opening + 1)
        .find_map(|(index, line)| {
            let trimmed = line.trim();
            (trimmed.chars().count() >= width && trimmed.chars().all(|c| c == delimiter))
                .then_some(index)
        }).context("manifest chunk has no closing fence")?;
    // The identity tangler adds the generated header itself.
    let body = manifest.split_once('\n').map(|(_, body)| body).unwrap_or("");
    let mut projected = lines[..opening + 1].concat();
    projected.push_str(body);
    if !projected.ends_with('\n') { projected.push('\n'); }
    projected.push_str(&lines[closing..].concat());
    Ok(projected)
}

fn relocate_chapter_crate(text: &str, package: Option<&str>) -> Result<String> {
    let Some(package) = package else { return Ok(text.to_string()); };
    let (mut env, body) = parse_envelope(text).map_err(|e| anyhow!("{e}"))?;
    if env.tangle.as_ref().and_then(|t| t.crate_name.as_deref()) == Some(package) {
        return Ok(text.to_string());
    }
    env.tangle.get_or_insert_with(Default::default).crate_name = Some(package.to_string());
    // The header is re-rendered from the edited colophon and placed by the
    // placement rule; a host frontmatter block stays as it was.
    let front = host_frontmatter(text).map_or("", |range| &text[range]);
    Ok(format!("{front}{}", render_document(&env, &body)))
}

fn weave_literate_docs(
    workspace: &Path,
    output_dir: &Path,
    docs: &[LiterateDoc],
    links: &ChapterLinks,
    instances: &crate::instance_rendering::InstancePresentation,
    undeclared: &[(String, String)],
    report: &mut RepoProjectReport,
) -> Result<BTreeMap<String, String>> {
    let mut path_map = BTreeMap::new();
    for doc in docs {
        let src = workspace.join(&doc.rel);
        let rel_str = doc.rel.to_string_lossy().to_string();
        let text = std::fs::read_to_string(&src)
            .with_context(|| format!("reading literate doc {}", src.display()))?;
        let krate = if doc.tangled { doc.crate_name.as_deref().map(|name| dir_of(&report.crate_dirs, name).to_string()) } else { None };
        let krate = krate.as_deref();
        let mut projected_text = relocate_chapter_crate(&text, krate)?;
        for target in manifest_targets(&report.crate_dirs, krate) {
            projected_text = project_manifest_chunk(&projected_text, &rel_str, krate, &target, output_dir)?;
        }
        let woven = crate::region_gfm::weave_chapter_with_instances(&projected_text, &rel_str, krate, links, instances)
            .with_context(|| format!("weaving literate doc {}", src.display()))?;
        let woven = declare_undeclared_prefixes(&woven, undeclared);
        let dst = output_dir.join(&doc.rel);
        if let Some(parent) = dst.parent() {
            std::fs::create_dir_all(parent)?;
        }
        std::fs::write(&dst, &woven)
            .with_context(|| format!("writing literate doc {}", dst.display()))?;
        report.literate_docs.push(doc.rel.clone());
        path_map.insert(rel_str.clone(), rel_str);
        tracing::info!(doc = %doc.id, "region_repo.document.woven");

        // Sidecar: <stem>.tangle-map.json next to the doc, hashed over the
        // text the projection holds.
        // A chapter the projection re-tangles gets the sidecar that tangle
        // writes, so none is carried for it.
        let sidecar = src.with_extension("tangle-map.json");
        if doc.tangled && !doc.retangle && sidecar.is_file() {
            copy_sidecar_rewriting_source(&sidecar, workspace, output_dir, &woven)?;
        }
    }
    Ok(path_map)
}
```

Cargo package identity does not imply a directory layout. A projection reads
workspace membership once with Cargo metadata in offline, locked, no-deps
mode. This admits moved packages, globbed members and directories whose names
differ from the package. Legacy manifestless fixtures discover direct child
manifests. A missing package name is an error; no package name is guessed.

The same source map selects chapters by their declared tangle directory.
The projected header names the package at its public root. The sidecar
records that public root too, including the identity pipeline's configuration
hash. Paths in every dependency table are resolved through the source
manifest, including aliases, inherited path dependencies and target-specific
tables, before the closure guard runs. Published dependencies then use sibling
package paths. Source lookup never brings a private registry into the projector.

A generated Cargo manifest has a second public projection: its owning code
chunk. Copying and rewriting only Cargo.toml would leave the chapter ready
to restore private paths and licensing on the next tangle. When the manifest
header names a shipped chapter, the projector replaces its one complete
manifest chunk in the public chapter with the rewritten manifest body.
The generated header is still supplied by the tangler. Other chunks and
the canonical corpus remain unchanged. Multi-body or composed manifest
chunks currently refuse with a diagnostic; their composition needs an
explicit transformation before they can ship.

Manifest output hashes use the dispatcher's byte-hash function. Source and
configuration hashes use its string-hash function. These are distinct
contracts even for UTF-8 text; the round-trip test checks both the manifest
bytes and the entire sidecar.

When vocabulary modules travel with the repository, an overview travels
beside their directory as **ontology/overview.svg**. It is derived from the
same selected Turtle texts through OntologyModel, never from a second
vocabulary list or the compiled product vocabulary. Each module shows its
declared concepts and parent classes, followed by predicates grouped by
normalized domain. Modules collect related predicates; a domain can occur in
several modules, so those groups are not exclusive class ownership.
Union alternatives read as “or”; multiple direct RDF constraints read as “and”. Data and annotation properties remain
visible, identified by kind. An undeclared endpoint is labeled as outside the
selection rather than disclosing an unselected concept.

The diagram uses the publication's light palette when present and a neutral
palette otherwise. Modules retain their stable identity order. Domain and predicate labels sort
within each module, with normalized identities breaking ties; labels are
XML-escaped, and full term IRIs travel as titles for inspection. It describes
the supplied vocabulary as a starting point, not as a requirement for every
document. The projection owns this file just as it owns the copied module
files; reprojecting the same selected facts yields identical SVG bytes.

The sidecar is the one file where byte identity is the whole point.
The projected repository's CI re-tangles every document and requires a
clean tree, so the sidecar the projector writes must equal the sidecar
the tangler inside the projection would write. A `serde_json::Value`
round-trip does not: it sorts keys, where the tangler's own
[`TangleSidecar`](pipeline.md) serializes in declaration order, and the
two differ on every sidecar. Re-serializing through the tangler's type
is what makes the projection tangle into itself; the workspace-relative
`source` is what the projection's tangler records.

<a name="chunk-copy-sidecar"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#copy-sidecar`</sub>

```rust {#copy-sidecar}
/// Copy one sidecar into the projection, re-serialized through the tangler's
/// own [`TangleSidecar`] type so the bytes equal what a re-tangle inside the
/// projection writes. The projected repo's CI re-tangles every literate doc
/// and requires a clean tree, so the sidecar must be byte-identical to the
/// tangler's output — not a `serde_json::Value` round-trip, which sorts keys
/// and so differs from the struct-ordered tangler output on every sidecar
/// (pinned by `proof/tests/integration/tests/publication_self_tangle.rs`).
fn copy_sidecar_rewriting_source(
    sidecar: &Path,
    workspace: &Path,
    output_dir: &Path,
    woven: &str,
) -> Result<()> {
    let text = std::fs::read_to_string(sidecar)?;
    let mut parsed: TangleSidecar = serde_json::from_str(&text)
        .with_context(|| format!("parsing sidecar {}", sidecar.display()))?;
    // A stale absolute `source` (an older tangler wrote those) is
    // made workspace-relative; a relative one is already what the
    // projection's tangler would write.
    let abs = Path::new(&parsed.source);
    let rel_src = abs.strip_prefix(workspace).unwrap_or(abs);
    parsed.source = rel_src.to_string_lossy().to_string();
    // The projection holds the woven chapter, and its re-tangle gate
    // hashes that text; a sidecar carrying the corpus hash would be
    // stale on the first run.
    parsed.source_hash = content_hash(woven);
    let chapter = parse_document(woven).map_err(|e| anyhow!("{e:?}"))?;
    let original = std::fs::read_to_string(workspace.join(&parsed.source))?;
    let original = parse_document(&original).map_err(|e| anyhow!("{e:?}"))?;
    let mut config = serde_json::json!({
        "crate": chapter.tangle_crate,
        "root": chapter.tangle_root.as_ref().map(|p| p.to_string_lossy().to_string()),
    });
    if !chapter.tangle_roots.is_empty() {
        config["roots"] = serde_json::Value::Object(chapter.tangle_roots.iter()
            .map(|(lang, path)| (lang.clone(),
                serde_json::Value::String(path.to_string_lossy().to_string())))
            .collect());
    }
    for pipeline in &mut parsed.pipelines {
        if pipeline.kind == crate::IDENTITY_KIND {
            pipeline.config_hash = content_hash(&config.to_string());
            for output in &mut pipeline.outputs {
                if let (Some(old), Some(new)) = (&original.tangle_crate, &chapter.tangle_crate) {
                    if let Ok(suffix) = Path::new(&output.path).strip_prefix(old) {
                        output.path = Path::new(new).join(suffix).to_string_lossy().to_string();
                    }
                }
                if Path::new(&output.path).file_name().is_some_and(|name| name == "Cargo.toml") {
                    output.hash = crate::pipeline_runner::content_hash_bytes(&std::fs::read(output_dir.join(&output.path))?);
                }
            }
        }
    }
    let rel = sidecar.strip_prefix(workspace).unwrap();
    let dst = output_dir.join(rel);
    if let Some(parent) = dst.parent() {
        std::fs::create_dir_all(parent)?;
    }
    std::fs::write(&dst, serde_json::to_string_pretty(&parsed)?)?;
    Ok(())
}
```

## Documents the publication names

The literate set above travels because its crates do — a chapter follows
the code it tangles to, and no publication lists it. Decision documents
are the opposite case. An affordance is declared inside the design that
owns it, under that design's own heading, and the rest of that design —
its context, its rationale, the questions still open on it — is usually
broader than the repository being published. So a publication *names*
what crosses, and it names it at the grain of a section.

The name is the address the format already has. A transclusion pulls a
section into a document by writing `<id>#<heading-path>`; a publication
projects one out of a region by writing the same string, and no reader
who understands the first needs anything new for the second. With no
anchor it is the whole document. Selection is **default-deny**: nothing
under `decisions/` is walked, nothing reachable from a named document
follows it out, and a document crosses because it was named and for no
other reason.

<a name="chunk-doc-selection"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#doc-selection`</sub>

```rust {#doc-selection}
/// A document a publication names under `publishes`: its id, whose
/// `fragment` is the heading-path anchor selecting one section (`None`
/// selects the whole document). The reference as authored travels too,
/// so a refusal names what the publication wrote rather than what the
/// projector made of it.
#[derive(Debug, Clone)]
struct DocSelection {
    reference: String,
    id: EntityId,
}
```

Resolution is by name and never by discovery: a document crosses because
its id was written, and the id is what finds it. The layout is asked
first, because it is where our own corpus keeps things and asking it walks
almost nothing. The id's class picks a
directory through the class registry — `design` for a design,
`commitments` for the class the corpus pluralised — and the identifier is
the file stem,
looked for beneath that directory because a decision moves between topic
subdirectories without changing its id. Every candidate's own header
id must agree, so a stem collision across topics is caught rather than
guessed at, and a document that has been renamed refuses rather than
resolving to a stranger with the same filename.

The layout is a first guess, never the answer that refuses. A collection
that is not ours keeps its documents wherever it keeps them, under names
that need not be their ids, and a registry it never wrote — or the
built-in one standing in for it — knows none of that. So a document the
layout does not place is looked for across the whole collection by the id
its header declares (`collection::documents_declaring`), the way a
literate chapter has always been found. A name is refused only when
*nothing in the collection* declares it, and the refusal says where the
layout looked as well; two documents declaring one id are refused by
name, both of them, because an id addresses one document.

One class lives elsewhere. A **concept page**, `x0k:wiki/<stem>`, is the
document a chapter `presupposes` — what a reader needs to understand
first — and the corpus keeps it at one address, `<wiki root>/<stem>.md`,
with no topic subdirectory to search. The
header must still agree, for the same reason. A concept page crosses
whole: it is one idea at one address, and the prompt graph blocks
(`turtle folio:graph`, `a x0k:Prompt`) it carries — the review cards a reader drills the idea with —
travel verbatim inside it, which is the point of naming the page rather
than a section of it.

<a name="chunk-resolve-named-document"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-named-document`</sub>

```rust {#resolve-named-document}
/// The tree file a named document lives in. The lookup is keyed by the
/// name the publication wrote: [`CorpusLayout`] gives the class its
/// directory, the identifier is the stem, and the topic subdirectory a
/// decision may have moved into is searched for that stem — ids survive a
/// move, paths do not. A `wiki` id is the one class at a single address,
/// with no subdirectory. Nothing here enumerates what either directory
/// holds; a document nobody named is never opened.
fn resolve_named_document(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    sel: &DocSelection,
) -> Result<PathBuf> {
    let want = sel.id.without_fragment().to_string();
    // Where the layout looked and what it found there, for the refusal
    // should the collection not answer either.
    let looked = match layout_document(workspace, layout, vocabulary, sel, &want)? {
        Ok(path) => return Ok(path),
        Err(looked) => looked,
    };
    let mut declaring = documents_declaring(workspace, vocabulary, &BTreeSet::from([want.clone()]))
        .remove(&want)
        .unwrap_or_default();
    match declaring.len() {
        1 => Ok(declaring.remove(0)),
        0 => bail!(
            "`publishes` names `{}`, and {looked}, and no document anywhere in the \
             collection declares `{want}` as its id — a name that selects nothing is \
             the defect",
            sel.reference
        ),
        n => bail!(
            "`publishes` names `{}`, and {n} documents in the collection declare `{want}` \
             as their id: {declaring:?} — an id addresses one document",
            sel.reference
        ),
    }
}

/// The layout's answer for a named document: `Ok(Ok(path))` when it places
/// the document, `Ok(Err(where it looked))` when it does not, and an error
/// when its own directories hold two documents declaring the id.
fn layout_document(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    sel: &DocSelection,
    want: &str,
) -> Result<std::result::Result<PathBuf, String>> {
    let stem = format!("{}.md", sel.id.identifier);
    let class = &sel.id.class;
    if class == "wiki" {
        let wiki_root = layout.class_dir("wiki");
        let path = workspace.join(&wiki_root).join(&stem);
        if !path.is_file() {
            return Ok(Err(format!("there is no {}/{stem}", wiki_root.display())));
        }
        let text = std::fs::read_to_string(&path)
            .with_context(|| format!("reading concept page {}", path.display()))?;
        if !vocabulary.read(&text).map(|(env, _)| env.id == want).unwrap_or(false) {
            return Ok(Err(format!("{} does not declare `{want}` as its id", path.display())));
        }
        return Ok(Ok(path));
    }
    let mut hits: Vec<PathBuf> = Vec::new();
    // What the registry says, then the class name and its plural under the
    // decisions root — a publication may name a class the registry has no
    // row for, and the plural is as good a guess as the singular.
    for dir in layout.decision_search_dirs(class).into_iter().map(|d| workspace.join(d)) {
        if !dir.is_dir() {
            continue;
        }
        for entry in walkdir::WalkDir::new(&dir).into_iter().filter_map(|e| e.ok()) {
            if entry.file_name().to_string_lossy() != stem {
                continue;
            }
            let Ok(text) = std::fs::read_to_string(entry.path()) else {
                continue;
            };
            // The header's own id is the identity; the filename is a
            // convenience that a move may have left behind.
            if vocabulary.read(&text).map(|(env, _)| env.id == want).unwrap_or(false) {
                hits.push(entry.path().to_path_buf());
            }
        }
    }
    match hits.len() {
        1 => Ok(Ok(hits.remove(0))),
        0 => Ok(Err(format!(
            "no document under {}/ declares `{want}` as its id",
            layout.decisions_root().display()
        ))),
        n => bail!(
            "`publishes` names `{}`, and {n} documents declare `{want}` as their \
             id: {hits:?} — an id addresses one document",
            sel.reference
        ),
    }
}
```

A section is cut by the format's own extractor, which matches the final
segment of the heading path, carries the deeper subsections under it, and
returns nothing rather than guessing. Nothing is what the refusal is
built on: an anchor that heads no section is **refused, not skipped**,
the same rule an `excludes` id matching no document already gets. The
message lists the anchors the document does offer, because the slug is
minted from the heading text and capped, and a reader who guessed the
long form should be told the short one rather than left to derive it.

<a name="chunk-project-named-documents"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#project-named-documents`</sub>

```rust {#project-named-documents}
/// One named document, resolved to the markdown that enters the
/// projection and the path it is written to.
struct ProjectedDoc {
    /// Projection-relative destination.
    rel: PathBuf,
    /// Corpus-relative path of the document it was cut from — the
    /// provenance seam a receiver routes an edit back through.
    source_rel: PathBuf,
    /// The reference the publication wrote.
    reference: String,
    text: String,
}

/// Resolve every named document, cutting the sections the anchors select.
/// Runs with the guards, before anything is written: a refusal here must
/// leave no half-built repository behind.
fn project_named_documents(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    selections: &[DocSelection],
) -> Result<Vec<ProjectedDoc>> {
    let mut out = Vec::new();
    for sel in selections {
        if sel.id.class == "wiki" && sel.id.fragment.is_some() {
            bail!(
                "`publishes` names `{}` — a concept page crosses whole, never by section; \
                 name `{}` instead",
                sel.reference,
                sel.id.without_fragment()
            );
        }
        let path = resolve_named_document(workspace, layout, vocabulary, sel)?;
        let source_rel = path.strip_prefix(workspace).unwrap_or(&path).to_path_buf();
        let content = std::fs::read_to_string(&path)
            .with_context(|| format!("reading named document {}", path.display()))?;
        let (env, body) = vocabulary
            .read(&content)
            .map_err(|e| anyhow!("`{}` has no readable header: {e}", source_rel.display()))?;
        // A chapter follows the crate it tangles to and is never named —
        // the rule `member_names` holds for an `x0k:implementation/` id,
        // held here by the header for an id whose prefix cannot say so.
        if env.tangle.as_ref().is_some_and(|t| t.crate_name.is_some()) {
            bail!(
                "`publishes` member `{}` is a literate document ({} tangles to a crate); \
                 documents are not selected but follow the crate they tangle to, so only \
                 `excludes` may name one",
                sel.reference,
                source_rel.display()
            );
        }
        let Some(anchor) = sel.id.fragment.clone() else {
            out.push(ProjectedDoc {
                rel: source_rel.clone(),
                source_rel,
                reference: sel.reference.clone(),
                text: content,
            });
            continue;
        };
        let Some(section) = extract_section(&body, &anchor) else {
            bail!(
                "`publishes` names `{}`, and `{anchor}` heads no section of {} — \
                 an anchor that selects nothing is the defect, not the convenience. \
                 That document offers: {}",
                sel.reference,
                source_rel.display(),
                offered_anchors(&body).join(", ")
            );
        };
        out.push(ProjectedDoc {
            // `<parent stem>/<anchor>.md`, beside the whole document's own
            // path, so where a section came from is legible from the tree.
            rel: source_rel.with_extension("").join(format!("{anchor}.md")),
            source_rel,
            reference: sel.reference.clone(),
            text: section_document(&env, &sel.id, &section),
        });
    }
    Ok(out)
}

/// The anchors a document offers, for the refusal above. The heading scan
/// is deliberately re-derived rather than shared: this is an error
/// message, and the answer that matters — does this anchor resolve — is
/// the extractor's alone.
fn offered_anchors(body: &str) -> Vec<String> {
    body.lines()
        .filter_map(|l| {
            let t = l.trim_start();
            let hashes = t.chars().take_while(|&c| c == '#').count();
            (1..=6)
                .contains(&hashes)
                .then(|| t[hashes..].strip_prefix(' '))
                .flatten()
                .map(|h| x0k_folio::transclusion::heading_slug(h.trim()))
        })
        .collect()
}
```

A fragment carrying no header is not a folio document and cannot be
read as one, so a projected section takes a header of its own: the
parent's identity qualified by the anchor, the parent's genus and status
(a section of a proposed design is proposed), and one edge naming the
document it was cut from. The predicate is `transcludes`, which is the
same relation read the other way — the projected section says its body
came from that address, which is exactly what the publication said when
it named it. That edge dangles in the projection, the parent having
stayed in the corpus, and a dangling edge out of a published region is
the ordinary case this design already accounts for rather than a new kind
of gap.

The section's own markdown is carried at the level it was written at — an
`###` affordance under a design's `## Affordances` arrives as an `###`,
not promoted to the document's `#`. Promoting it would make the projected
file no longer the bytes that were cut, and the extractor has an
edit-through inverse ([`replace_section`](../folio/transclusion.md)) that
splices a replacement over exactly the span it took. Keeping the level is
what leaves that inverse true across the projection.

<a name="chunk-section-document"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#section-document`</sub>

```rust {#section-document}
/// A projected section, as a document: the parent's identity qualified by
/// the anchor, the parent's genus and status, and a `transcludes` edge
/// naming the document it was cut from. That edge dangles — the parent
/// stayed in the corpus — which is what projecting a region out of a
/// larger graph means, not a defect in this file. The anchor's `#` is
/// written `%23` in the header: the id's IRI already holds its fragment.
fn section_document(env: &Colophon, id: &EntityId, section: &str) -> String {
    let mut edges = BTreeMap::new();
    edges.insert("x0k:transcludes".to_string(), vec![id.without_fragment().to_string()]);
    let header = Colophon {
        id: id.to_string().replacen('#', "%23", 1),
        doc_type: env.doc_type.clone(),
        subtype: None,
        status: env.status,
        concerns: Vec::new(),
        summary: None,
        updated_by: None,
        created_at: None,
        updated_at: None,
        edges,
        properties: BTreeMap::new(),
        materialization: None,
        tangle: None,
        pipelines: Vec::new(),
        body_format: BODY_FORMAT_MARKDOWN.to_string(),
    };
    render_document(&header, &format!("\n{}\n", section.trim_end()))
}
```

Writing them is the same act as copying a literate chapter, and records
the same two things: the provenance seam (projected path → the corpus
path it was cut from) and the report line a publisher reads back.

<a name="chunk-write-projected-documents"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#write-projected-documents`</sub>

```rust {#write-projected-documents}
/// Write the projected documents, recording each in the provenance seam
/// and in the report.
fn write_projected_documents(
    output_dir: &Path,
    docs: &[ProjectedDoc],
    instances: &crate::instance_rendering::InstancePresentation,
    undeclared: &[(String, String)],
    path_map: &mut BTreeMap<String, String>,
    report: &mut RepoProjectReport,
) -> Result<()> {
    for doc in docs {
        let dst = output_dir.join(&doc.rel);
        if let Some(parent) = dst.parent() {
            std::fs::create_dir_all(parent)?;
        }
        let text = crate::region_gfm::weave_instance_declarations(&doc.text, &doc.rel.to_string_lossy(), instances)?;
        let text = declare_undeclared_prefixes(&text, undeclared);
        std::fs::write(&dst, text)
            .with_context(|| format!("writing projected document {}", dst.display()))?;
        let rel = doc.rel.to_string_lossy().to_string();
        path_map.insert(rel.clone(), doc.source_rel.to_string_lossy().to_string());
        report.documents.insert(doc.reference.clone(), rel);
        tracing::info!(reference = %doc.reference, "region_repo.document.projected");
    }
    Ok(())
}
```

A projected document is read in the projected repository, under the
vocabulary the publication ships, and that vocabulary predeclares fewer
prefixes than this build does: one per class it declares, and a class
the publication leaves out takes its prefix with it. A header or graph
block in the corpus may still write `x0k:claimedFor actor:human` — `actor:`
is predeclared here, where the actor module is compiled in, and is not
there. So as each document is written into the repository, every
`turtle folio:document` and `turtle folio:graph` block that uses such a
prefix gains an `@prefix` line for it at its top, naming the namespace
this build gives it. The IRIs do not change, only who declares the
prefix, and a prefix both vocabularies predeclare is left alone. Other
Turtle blocks — vocabulary chunks a chapter tangles into files — are not
touched, because their bytes are the tangled output. "This build's
prefixes" means the ones the documents were read with: a collection read
under `--vocabulary` wrote `acme:` because its module predeclares it, and
its projected documents declare `acme:` the same way. The publication
doc itself gets the same treatment once, in the copy the README is
tangled from, because the tangler that reads it knows only the
vocabulary it was built with.

Use is detected in the text: a prefixed name outside string literals,
IRIs and comments. That is enough here, because an unneeded `@prefix`
is harmless and a missed one is the refusal this exists to prevent; the
scanner leans to finding one too many.

<a name="chunk-declare-undeclared-prefixes"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#declare-undeclared-prefixes`</sub>

```rust {#declare-undeclared-prefixes}
/// The prefixes in `reading` — what the documents were read with: this
/// build's, plus a named vocabulary's — that `projected`, the vocabulary a
/// publication ships, does not predeclare, as `(prefix, namespace)`.
fn undeclared_prefixes(
    projected: &x0k_ontology::concept_facts::OntologyModel,
    reading: &[(String, String)],
) -> Vec<(String, String)> {
    let declared: BTreeSet<String> =
        predeclared_prefixes(projected).into_iter().map(|(prefix, _)| prefix).collect();
    reading
        .iter()
        .filter(|(prefix, _)| !declared.contains(prefix))
        .cloned()
        .collect()
}

/// `text` with an `@prefix` line added at the top of each header and graph
/// block for every prefix in `undeclared` the block uses and does not
/// declare itself. A fence inside another fence is quoted, not a block.
fn declare_undeclared_prefixes(text: &str, undeclared: &[(String, String)]) -> String {
    if undeclared.is_empty() {
        return text.to_string();
    }
    let lines: Vec<&str> = text.split_inclusive('\n').collect();
    let mut out = String::with_capacity(text.len());
    let mut index = 0;
    while index < lines.len() {
        let line = lines[index];
        let trimmed = line.trim_start();
        let marker = trimmed.chars().next().filter(|c| *c == '`' || *c == '~');
        let Some(marker) = marker else {
            out.push_str(line);
            index += 1;
            continue;
        };
        let width = trimmed.chars().take_while(|c| *c == marker).count();
        if width < 3 {
            out.push_str(line);
            index += 1;
            continue;
        }
        let info = trimmed[width..].trim();
        if marker == '`' && info.contains('`') {
            // Inline code quoting a fence, not a fence.
            out.push_str(line);
            index += 1;
            continue;
        }
        let close = (index + 1..lines.len()).find(|&at| {
            let t = lines[at].trim();
            t.chars().count() >= width && t.chars().all(|c| c == marker)
        });
        let Some(close) = close else {
            out.push_str(&lines[index..].concat());
            break;
        };
        out.push_str(line);
        let body: String = lines[index + 1..close].concat();
        if is_marker(info, "folio:document") || is_marker(info, "folio:graph") {
            let used = turtle_prefixes_used(&body);
            let declared = turtle_prefixes_declared(&body);
            for (prefix, namespace) in undeclared {
                if used.contains(prefix) && !declared.contains(prefix) {
                    out.push_str(&format!("@prefix {prefix}: <{namespace}> .\n"));
                }
            }
        }
        out.push_str(&body);
        out.push_str(lines[close]);
        index = close + 1;
    }
    out
}

/// The prefixes a block's `@prefix` / `PREFIX` lines declare.
fn turtle_prefixes_declared(turtle: &str) -> BTreeSet<String> {
    turtle
        .lines()
        .filter_map(|line| {
            let line = line.trim_start();
            let rest = line
                .strip_prefix("@prefix")
                .or_else(|| line.get(..6).filter(|head| head.eq_ignore_ascii_case("prefix")).map(|_| &line[6..]))?;
            let (name, _) = rest.trim_start().split_once(':')?;
            Some(name.trim().to_string())
        })
        .collect()
}

/// Every prefix a Turtle text writes a prefixed name with, outside string
/// literals (short and long, either quote), IRIs and comments.
fn turtle_prefixes_used(turtle: &str) -> BTreeSet<String> {
    let chars: Vec<char> = turtle.chars().collect();
    let in_name = |c: char| c.is_alphanumeric() || matches!(c, '_' | '-' | '.' | ':' | '\\' | '/' | '%');
    let mut used = BTreeSet::new();
    let mut at = 0;
    while at < chars.len() {
        let c = chars[at];
        if c == '"' || c == '\'' {
            let long = chars.get(at + 1) == Some(&c) && chars.get(at + 2) == Some(&c);
            at += if long { 3 } else { 1 };
            while at < chars.len() {
                if chars[at] == '\\' {
                    at += 2;
                    continue;
                }
                if long {
                    if chars[at] == c && chars.get(at + 1) == Some(&c) && chars.get(at + 2) == Some(&c) {
                        at += 3;
                        break;
                    }
                } else if chars[at] == c || chars[at] == '\n' {
                    at += 1;
                    break;
                }
                at += 1;
            }
        } else if c == '<' {
            while at < chars.len() && chars[at] != '>' && !chars[at].is_whitespace() {
                at += 1;
            }
            at += 1;
        } else if c == '#' {
            while at < chars.len() && chars[at] != '\n' {
                at += 1;
            }
        } else if c.is_ascii_alphabetic() && (at == 0 || !in_name(chars[at - 1])) {
            let start = at;
            while at < chars.len() && (chars[at].is_alphanumeric() || matches!(chars[at], '_' | '-' | '.')) {
                at += 1;
            }
            if chars.get(at) == Some(&':') {
                used.insert(chars[start..at].iter().collect::<String>());
                // The local name, escapes included, is not a prefix.
                at += 1;
                while at < chars.len() && !chars[at].is_whitespace() && !matches!(chars[at], ';' | ',' | '(' | ')' | '[' | ']') {
                    at += if chars[at] == '\\' { 2 } else { 1 };
                }
            }
        } else {
            at += 1;
        }
    }
    used
}
```

A published declaration is a claim the audience reads as data, and the
crate guard above already says what closure means for this projector:
in the set, or severed by name. The same rule holds for what a
declaration names. What a publication affords is derived from the
modules it publishes, never claimed
(`x0k:architecture/publication-is-the-shipping-unit` §3), so an
affordance whose `enabledBy` names a module that is neither published nor
excluded is a declaration the audience can read and cannot exercise —
and the projector refuses it rather than ship it (§7). `excludes` is the
publication's own statement that the audience will not have that module;
the reason lives in the publication's prose, and the projector holds the
publication to the edge. This is the residency audit
`publish-a-region-as-a-repository` states as a consequence, and the check
that found `x0k-folio-daemon` straddling the x0k-folio boundary, made
mechanical. It is not downgradable, for the reason the anchor refusal is
not: a name that promises what the region does not hold is the defect.

<a name="chunk-affordance-closure"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#affordance-closure`</sub>

```rust {#affordance-closure}
/// The closure rule for published declarations: every module an affordance
/// names under `enabledBy` is published, or excluded. Runs on the projected
/// documents (whole or cut to a section), before anything is written.
fn affordance_closure(
    docs: &[ProjectedDoc],
    vocabulary: &Vocabulary,
    published: &BTreeSet<String>,
    excluded: &BTreeSet<String>,
) -> Result<()> {
    let classes: HashSet<String> = HashSet::from(["affordance".to_string()]);
    let mut violations: Vec<String> = Vec::new();
    for doc in docs {
        let (_, body) = vocabulary
            .read(&doc.text)
            .map_err(|e| anyhow!("projected document `{}` lost its header: {e}", doc.reference))?;
        for record in x0k_folio::extract_from_markdown(&body, &classes) {
            // A malformed block is the extractor's report, not this guard's.
            let Ok(entity) = record else { continue };
            for (predicate, value) in x0k_folio::declared_facts(&entity) {
                if predicate != "x0k:enabledBy" {
                    continue;
                }
                let Some(krate) = value
                    .strip_prefix("entity:")
                    .and_then(|v| v.strip_prefix("x0k:software-module/"))
                else {
                    continue;
                };
                if published.contains(krate) || excluded.contains(krate) {
                    continue;
                }
                violations.push(format!(
                    "affordance `{}` (published via `{}`) is enabledBy `{krate}`, which this \
                     publication neither publishes nor excludes — the audience would read a \
                     claim it cannot exercise",
                    entity.uri, doc.reference
                ));
            }
        }
    }
    if violations.is_empty() {
        return Ok(());
    }
    let mut msg = String::from(
        "repository projection refused — a published declaration is not closed over the crate set:\n",
    );
    for v in &violations {
        msg.push_str("  - ");
        msg.push_str(v);
        msg.push('\n');
    }
    bail!(msg);
}
```

## Each affordance, as a line of the contents page and a page of its own

The contents page answers *what is here*. The question a reader actually
arrives with is *what can I do with it*, and the corpus already holds
that answer as data: the affordance declarations the publication names
under `publishes`, each claimed for an actor, and — since a face declares
its signifier where the face lives — pointed at by `signifier` blocks in
the chapters that hold the faces. So the contents page opens with them:
one short lead and a list, one line per published declaration, drawn
from that record and nothing else. That is the whole point of drawing it
from the record: a line rendered from the declaration cannot show a face
nobody declared or a chapter the publication does not ship, so the list
is honest by construction where prose would be honest by discipline. It
is not a separate section and asks for no marker of its own — a reader
opening the overview meets what the repository affords, then the
chapters that present it, on one page.

The record is small. The declaration gives the identity, the title (its
section's heading), the projected document that declares it, its own
mark — the `svg x0k:icon` block declared beside it, in the profile the
[icon design](x0k:design/icon-profile) fixes — and the
actors it is claimed for — read in both spellings the extractor has
used, the vocabulary's `claimedFor → x0k:actor/<kind>` and the older bare
`actors` list, because the table should not care which extractor drew
the facts. The cues come from signifiers: a signifier `signifies` the
affordance and is `presentedOn` a surface, and the heading it was
declared under is the cue's own name — a CLI verb's, a library
function's. The chapter a signifier was declared in is part of the
record too, because the line links to it: that chapter is where the face
is explained, and it is the chapter the reader wants next.

The proofs come from the code. A chunk that tangles a test says
`proves="<affordance id>"` on its own fence ([`parsing.md`](parsing.md)),
so the evidence for a claim is declared on the block that is the
evidence, and a renamed or deleted test cannot leave a stale claim
behind: the edge goes with the chunk. The record keeps, per proving
chunk, the chapter it is in, the chunk's name, the crate and file it
tangles to, and the `#[test]` functions in it — and, once the proofs
have run, what each did. From those the line's **status** is derived,
one of three words and nothing typed: `proven` when at least one proof
test ran green and none red, `declared` when a signifier reaches it and
no proof stands, `claimed` when neither. An `x0k:status` literal in the
declaration, if one is still there, is not read.

<a name="chunk-affordance-record"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#affordance-record`</sub>

```rust {#affordance-record}
/// One affordance the publication publishes, as the contents page sees
/// it: the declaration's own fields, and the cues and chapters of the
/// signifiers pointing at it. Nothing a row shows is outside this record.
struct AffordanceRecord {
    /// The declared id, e.g. `x0k:affordance/read_a_line`.
    id: String,
    /// The heading of the section that declares it.
    title: String,
    /// Prose from the declaring section; its opening paragraph is the short description.
    description: String,
    /// Projection-relative path of the document that declares it — the
    /// row's link.
    document: String,
    /// Actor kinds it is claimed for (`human`, `ai_agent`), in declaration
    /// order.
    actors: Vec<String>,
    /// `(surface, cue)` per signifier that signifies it: the surface named
    /// by `presentedOn`, and the heading the signifier was declared under.
    surfaces: Vec<(String, String)>,
    /// `(title, projection-relative path)` of each chapter holding a
    /// signifier that signifies it, once each, in the order met.
    chapters: Vec<(String, String)>,
    /// The chunks that tangle tests for it (`proves=`), in the order the
    /// chapters were walked.
    proofs: Vec<Proof>,
    /// What each proof test did, by test id, once the proofs have run.
    outcomes: BTreeMap<String, ProofOutcome>,
    /// The `svg x0k:icon` declarations in the section that declares it —
    /// its own mark, as written, in declaration order. Usually one; the
    /// profile allows one per grid.
    icons: Vec<String>,
}

/// One chunk that tangles tests for an affordance: the chapter it is in
/// (title and projected path — the row links there), the chunk's name,
/// the crate and crate-relative file it tangles to, and the `#[test]`
/// functions in its bodies. Together the chapter's id and the chunk's
/// name are the edge's address, `<chapter id>#<chunk>`.
struct Proof {
    chapter: (String, String),
    chunk: String,
    crate_name: String,
    file: String,
    tests: Vec<String>,
    /// Each test's source, as the chapter tangles it, aligned with `tests`.
    sources: Vec<String>,
}

impl Proof {
    /// The cargo target the file compiles into, or `None` for a file
    /// cargo has no test target for (an example, a benchmark).
    fn target(&self) -> Option<TestTarget> {
        proof_target(&self.file)
    }

    /// The id a test is recorded under, `x0k:test/<crate>/<file>::<fn>`
    /// — the address the corpus already uses for a plain Rust test.
    fn test_id(&self, test: &str) -> String {
        format!("x0k:test/{}/{}::{test}", self.crate_name, self.file)
    }
}

/// `tests/<stem>.rs` is an integration-test target and anything under
/// `src/` is the library; nothing else holds a test cargo can be asked
/// for by target.
fn proof_target(file: &str) -> Option<TestTarget> {
    let path = Path::new(file);
    if path.starts_with("src") {
        return Some(TestTarget::Lib);
    }
    let is_test_file = path.starts_with("tests")
        && path.components().count() == 2
        && path.extension().is_some_and(|e| e == "rs");
    if is_test_file {
        return path
            .file_stem()
            .map(|s| TestTarget::Test(s.to_string_lossy().to_string()));
    }
    None
}

/// The three things a row can say about an affordance. Derived, never
/// typed: an `x0k:status` literal in the declaration is not read.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum AffordanceStatus {
    /// At least one proof test ran green at projection, and none ran red.
    Proven,
    /// A signifier reaches it; no proof stands.
    Declared,
    /// Neither.
    Claimed,
}

impl AffordanceStatus {
    fn as_str(self) -> &'static str {
        match self {
            AffordanceStatus::Proven => "proven",
            AffordanceStatus::Declared => "declared",
            AffordanceStatus::Claimed => "claimed",
        }
    }
}

impl AffordanceRecord {
    /// Every proof test's id, in proof order.
    fn test_ids(&self) -> Vec<String> {
        self.proofs
            .iter()
            .flat_map(|p| p.tests.iter().map(move |t| p.test_id(t)))
            .collect()
    }

    /// The status the row shows. A listed proof whose tests did not run
    /// counts for nothing — `proven` is a fact about a run, not about a
    /// declaration.
    fn status(&self) -> AffordanceStatus {
        let ran: Vec<ProofOutcome> = self
            .test_ids()
            .iter()
            .filter_map(|id| self.outcomes.get(id).copied())
            .collect();
        if !ran.is_empty() && ran.iter().all(|o| *o == ProofOutcome::Passed) {
            AffordanceStatus::Proven
        } else if !self.surfaces.is_empty() {
            AffordanceStatus::Declared
        } else {
            AffordanceStatus::Claimed
        }
    }
}

/// A signifier, as far as the contents page needs it: what it signifies,
/// where it is presented, the cue's name, and the chapter it was declared
/// in.
struct Signifier {
    signifies: Vec<String>,
    surfaces: Vec<String>,
    cue: String,
    chapter: (String, String),
}

/// The `entity:` targets of `predicate` among an entity's facts, with
/// `prefix` stripped — a bare crate, surface or actor name.
fn entity_targets(facts: &[(String, String)], predicate: &str, prefix: &str) -> Vec<String> {
    facts
        .iter()
        .filter(|(p, _)| p == predicate)
        .filter_map(|(_, v)| v.strip_prefix("entity:"))
        .filter_map(|v| v.strip_prefix(prefix))
        .map(str::to_string)
        .collect()
}

/// The record of one declaration. Its actors are the `x0k:claimedFor`
/// statements naming `x0k:actor/<kind>`, once each in statement order.
fn affordance_record(entity: &InlineEntity, document: &str) -> AffordanceRecord {
    let facts = x0k_folio::declared_facts(entity);
    let mut actors: Vec<String> = Vec::new();
    for (predicate, value) in &facts {
        let kind = match predicate.as_str() {
            "x0k:claimedFor" => value.strip_prefix("entity:x0k:actor/"),
            _ => None,
        };
        if let Some(kind) = kind.filter(|k| !actors.iter().any(|a| a == k)) {
            actors.push(kind.to_string());
        }
    }
    AffordanceRecord {
        id: entity.uri.to_string(),
        title: entity.title.clone(),
        description: entity.description.clone(),
        document: document.to_string(),
        actors,
        surfaces: Vec::new(),
        chapters: Vec::new(),
        proofs: Vec::new(),
        outcomes: BTreeMap::new(),
        icons: Vec::new(),
    }
}
```

Where signifiers are looked for is the one decision with reach.
Affordances come from the named documents alone: they are what the
publication chose to publish, in the order it named them. Signifiers
come from those documents *and* from every literate chapter in the
projection, because the cue for a face is declared in the chapter that
holds the face — a tangler verb is signified in the chapter that defines
it — and that chapter ships with its crate, not by name. A signifier in
a chapter the projection does not carry is a cue the audience cannot
see, and so it is not listed. Proofs follow the same rule from the other
side: they are read from the tangled chapters, through the shared
reader in [`cli-faces.md`](cli-faces.md), and a `proves=` naming an
affordance the publication does not publish is a note in the report
rather than a refusal — the proof is still true of its chapter, and the
audience simply is not shown the claim it backs.

<a name="chunk-affordance-records"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#affordance-records`</sub>

```rust {#affordance-records}
/// Read the declarations in one body: affordances and the icons beside
/// them when `declarations` is on, signifiers always. `document` is the
/// projection-relative path of the body being read, and `chapter` the
/// name and path a signifier's row links to. An icon is recorded under
/// the section it is declared in — `(document, heading, drawing)` — and
/// joined to the affordance declared there once every record is known.
/// A malformed block is the extractor's report, not the table's, and is
/// skipped here as the closure guard skips it.
fn read_declarations(
    body: &str,
    declarations: bool,
    document: &str,
    chapter: &(String, String),
    records: &mut Vec<AffordanceRecord>,
    signifiers: &mut Vec<Signifier>,
    icons: &mut Vec<(String, String, String)>,
) {
    let classes: HashSet<String> = HashSet::from([
        "affordance".to_string(),
        "signifier".to_string(),
        ICON_CLASS.to_string(),
    ]);
    for record in x0k_folio::extract_from_markdown(body, &classes) {
        let Ok(entity) = record else { continue };
        match entity.class.as_str() {
            "affordance" if declarations => records.push(affordance_record(&entity, document)),
            ICON_CLASS if declarations => {
                if let Some(svg) = icon_svg(&entity) {
                    icons.push((document.to_string(), entity.title.clone(), svg));
                }
            }
            "signifier" => {
                let facts = x0k_folio::declared_facts(&entity);
                // The cue is the heading the block sits under, unless the
                // block names it: a chapter's heading is often a sentence
                // about the function, and the cue a person reaches for is
                // the function's name.
                let cue = facts
                    .iter()
                    .find(|(p, _)| p == "x0k:cue")
                    .and_then(|(_, v)| v.strip_prefix("string:"))
                    .map(str::to_string)
                    .unwrap_or_else(|| entity.title.clone());
                signifiers.push(Signifier {
                    signifies: entity_targets(&facts, "x0k:signifies", ""),
                    surfaces: entity_targets(&facts, "x0k:presentedOn", "x0k:surface/"),
                    cue,
                    chapter: chapter.clone(),
                });
            }
            _ => {}
        }
    }
}

/// The affordance records the contents page opens with: the declarations
/// in the named documents, in `publishes` order, each joined to the
/// signifiers — from those documents and from every literate chapter —
/// that point at it, and to the proofs the tangled chapters declare for
/// it. Two declarations with one id would be one row printed twice under
/// one name, so that refuses.
fn affordance_records(
    docs: &[ProjectedDoc],
    vocabulary: &Vocabulary,
    workspace: &Path,
    literate: &[LiterateDoc],
    report: &mut RepoProjectReport,
) -> Result<Vec<AffordanceRecord>> {
    let mut records: Vec<AffordanceRecord> = Vec::new();
    let mut signifiers: Vec<Signifier> = Vec::new();
    let mut icons: Vec<(String, String, String)> = Vec::new();
    // `(chapter, chunk, crate, file, tests)` per `proves=` target, joined
    // to the records once they are all known.
    let mut proofs: Vec<(String, Proof)> = Vec::new();
    for doc in docs {
        let (_, body) = vocabulary
            .read(&doc.text)
            .map_err(|e| anyhow!("projected document `{}` lost its header: {e}", doc.reference))?;
        let rel = doc.rel.to_string_lossy().to_string();
        // A projected section is named by its own heading, which is what
        // the row would link a reader to.
        let chapter = (heading_title_any(&body).unwrap_or_else(|| doc.reference.clone()), rel.clone());
        read_declarations(&body, true, &rel, &chapter, &mut records, &mut signifiers, &mut icons);
    }
    for doc in literate {
        let text = std::fs::read_to_string(workspace.join(&doc.rel))
            .with_context(|| format!("reading literate doc {}", doc.rel.display()))?;
        let rel = doc.rel.to_string_lossy().to_string();
        let chapter = (doc.title.clone(), rel.clone());
        read_declarations(&strip_header(&text), false, &rel, &chapter, &mut records, &mut signifiers, &mut icons);
        // The proofs, read with the tangler's own parser so the chunk's
        // file target and bodies are the ones the tangle used.
        let (Some(crate_name), true) = (doc.crate_name.as_deref(), doc.tangled) else {
            continue;
        };
        let parsed = parse_document(&text)
            .with_context(|| format!("parsing literate doc {}", doc.rel.display()))?;
        for chunk in proving_chunks(&parsed) {
            let Some(file) = chunk.file else {
                bail!(
                    "chunk `{}` in {} says `proves=` and tangles to no file — a proof that \
                     is not projected proves nothing",
                    chunk.chunk,
                    doc.rel.display()
                );
            };
            for target in &chunk.proves {
                proofs.push((
                    target.clone(),
                    Proof {
                        chapter: chapter.clone(),
                        chunk: chunk.chunk.clone(),
                        crate_name: crate_name.to_string(),
                        file: file.to_string_lossy().to_string(),
                        tests: chunk.tests.clone(),
                        sources: chunk.sources.clone(),
                    },
                ));
            }
        }
    }
    let mut seen: BTreeSet<&str> = BTreeSet::new();
    for record in &records {
        if !seen.insert(record.id.as_str()) {
            bail!(
                "affordance `{}` is declared twice among the published documents — one id, \
                 one row",
                record.id
            );
        }
    }
    // An icon depicts the thing its section declares: the join is the
    // section, which is the document and the heading.
    for (document, title, svg) in icons {
        if let Some(record) =
            records.iter_mut().find(|r| r.document == document && r.title == title)
        {
            record.icons.push(svg);
        }
    }
    for (target, proof) in proofs {
        match records.iter_mut().find(|r| r.id == target) {
            Some(record) => record.proofs.push(proof),
            // The proof stays in its chapter; the audience just does not
            // see the claim it backs. Noted, not refused.
            None => {
                let chapter_id = literate
                    .iter()
                    .find(|d| d.rel.to_string_lossy() == proof.chapter.1)
                    .map(|d| d.id.as_str())
                    .unwrap_or(proof.chapter.1.as_str());
                let note = format!("{chapter_id}#{} proves {target}", proof.chunk);
                if !report.unpublished_proof_targets.contains(&note) {
                    tracing::info!(proof = %note, "region_repo.proof.unpublished_target");
                    report.unpublished_proof_targets.push(note);
                }
            }
        }
    }
    // A chapter that says it realizes an affordance is listed under it
    // first; the chapters holding a signifier for it follow.
    for doc in literate {
        for id in &doc.realizes {
            if let Some(record) = records.iter_mut().find(|r| &r.id == id) {
                let chapter = (doc.title.clone(), doc.rel.to_string_lossy().to_string());
                if !record.chapters.contains(&chapter) {
                    record.chapters.push(chapter);
                }
            }
        }
    }
    for s in &signifiers {
        for record in records.iter_mut().filter(|r| s.signifies.contains(&r.id)) {
            for surface in &s.surfaces {
                record.surfaces.push((surface.clone(), s.cue.clone()));
            }
            if !record.chapters.contains(&s.chapter) {
                record.chapters.push(s.chapter.clone());
            }
        }
    }
    // A row reads its cues in surface order — `cli` before `sdk` — whatever
    // order the chapters were walked in.
    for record in &mut records {
        record.surfaces.sort();
    }
    Ok(records)
}

/// The first heading of any level in a body, trimmed — the name of a
/// projected section, whose own heading is a `###` rather than the `#` a
/// whole document opens with.
fn heading_title_any(body: &str) -> Option<String> {
    body.lines().find_map(|l| {
        let t = l.trim_start();
        let hashes = t.chars().take_while(|&c| c == '#').count();
        (1..=6)
            .contains(&hashes)
            .then(|| t[hashes..].strip_prefix(' '))
            .flatten()
            .map(|h| h.trim().to_string())
            .filter(|h| !h.is_empty())
    })
}
```

Running the proofs is the projector's one act of execution. It happens
in the projected workspace — the tree a reader would clone — and it
asks cargo for exactly the tests the proofs name, grouped by crate and
target so one `cargo test` serves every proving chunk in a file: a chunk
tangling to `tests/<stem>.rs` runs under `--test <stem>`, one under
`src/` under `--lib`, and a file cargo has no test target for refuses,
naming the chunk. The names are passed as filters, not `--exact`,
because the harness prints a library test with its module path
(`tests::a_line_is_read`) and an integration test bare, and the match
back is by that rule. Every outcome lands in two places: on the record,
where the status is derived from it, and in the report, where
`PROVENANCE.json` reads it — a status mark is a claim, and the
provenance should back it with the run.

A **red proof refuses the projection.** A publication cannot say
`proven` over a failing test, and a failing test is a broken repository
whatever the table says; so is a named test the run never reported,
which is a test that has been renamed away from under its chunk. Under
[`Proofs::Skip`](#contract) nothing runs, nothing is recorded, and the
page cannot read `proven` anywhere: that is the honest reading of a
tree whose tests were not asked. Under `Proofs::Recorded` nothing runs
either, and each test the record names gets the outcome recorded for it,
on its record and in the report, exactly as a run would have put it there
— a replay draws the page the run drew. A test the record does not name
stays unrecorded and reads `not run`; a replay refuses nothing, because a
refusal is a verdict about a run and there was none.

<a name="chunk-run-proofs"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#run-proofs`</sub>

```rust {#run-proofs}
/// Run the proofs the records name, in the projected workspace, and
/// record each test's outcome on its record and in the report. A red
/// test, or a named test the run never reported, refuses the projection.
fn run_proofs(
    output_dir: &Path,
    records: &mut [AffordanceRecord],
    proofs: &Proofs,
    report: &mut RepoProjectReport,
) -> Result<()> {
    let runner: ProofRunner = match proofs {
        Proofs::Cargo => Arc::new(cargo_proof_runner),
        Proofs::With(runner) => runner.clone(),
        Proofs::Skip => {
            let listed: usize = records.iter().map(|r| r.proofs.len()).sum();
            if listed > 0 {
                tracing::warn!(proofs = listed, "region_repo.proofs.skipped");
            }
            return Ok(());
        }
        Proofs::Recorded(recorded) => {
            for record in records.iter_mut() {
                for id in record.test_ids() {
                    if let Some(outcome) = recorded.get(&id) {
                        record.outcomes.insert(id.clone(), *outcome);
                        report.proofs.insert(id, *outcome);
                    }
                }
            }
            tracing::info!(replayed = report.proofs.len(), "region_repo.proofs.replayed");
            return Ok(());
        }
    };
    // One invocation per (crate, target), asking for every test the
    // proofs in that file name, once each.
    let mut targets: BTreeMap<(String, TestTarget), Vec<String>> = BTreeMap::new();
    for record in records.iter() {
        for proof in &record.proofs {
            let Some(target) = proof.target() else {
                bail!(
                    "chunk `{}` in {} proves `{}` but tangles to `{}`, which is neither \
                     `tests/<stem>.rs` nor under `src/` — cargo has no test target for it",
                    proof.chunk,
                    proof.chapter.1,
                    record.id,
                    proof.file
                );
            };
            let tests = targets.entry((proof.crate_name.clone(), target)).or_default();
            for test in &proof.tests {
                if !tests.contains(test) {
                    tests.push(test.clone());
                }
            }
        }
    }
    report.proofs_run = true;
    if targets.is_empty() {
        return Ok(());
    }
    let mut ran: BTreeMap<(String, TestTarget, String), ProofOutcome> = BTreeMap::new();
    for ((crate_name, target), tests) in targets {
        let asked = ProofTarget {
            crate_name: crate_name.clone(),
            target: target.clone(),
            tests: tests.clone(),
        };
        tracing::info!(krate = %crate_name, target = ?target, tests = tests.len(), "region_repo.proofs.run");
        for (printed, outcome) in runner(output_dir, &asked)? {
            // A library test is printed with its module path; an
            // integration test bare.
            let named = tests
                .iter()
                .find(|t| printed == **t || printed.ends_with(&format!("::{t}")));
            if let Some(test) = named {
                ran.insert((crate_name.clone(), target.clone(), test.clone()), outcome);
            }
        }
    }
    let mut failed: Vec<String> = Vec::new();
    let mut missing: Vec<String> = Vec::new();
    for record in records.iter_mut() {
        for proof in &record.proofs {
            let target = proof.target().expect("every proof's target was resolved above");
            for test in &proof.tests {
                let id = proof.test_id(test);
                let key = (proof.crate_name.clone(), target.clone(), test.clone());
                let outcome = match ran.get(&key) {
                    Some(ProofOutcome::Passed) => ProofOutcome::Passed,
                    Some(ProofOutcome::Failed) => {
                        failed.push(id.clone());
                        ProofOutcome::Failed
                    }
                    None => {
                        missing.push(id.clone());
                        ProofOutcome::Failed
                    }
                };
                record.outcomes.insert(id.clone(), outcome);
                report.proofs.insert(id, outcome);
            }
        }
    }
    if failed.is_empty() && missing.is_empty() {
        return Ok(());
    }
    let mut msg = String::from("repository projection refused — a proof did not hold:\n");
    for id in &failed {
        msg.push_str(&format!("  - {id} failed\n"));
    }
    for id in &missing {
        msg.push_str(&format!(
            "  - {id} never ran: no test of that name in its target\n"
        ));
    }
    bail!(msg);
}

/// The default runner: `cargo test -p <crate> --lib|--test <stem> --
/// <names…>` in the projected repository, with the target directory
/// inside it (gitignored, and kept across re-projections like `.git`).
fn cargo_proof_runner(repo: &Path, target: &ProofTarget) -> Result<Vec<(String, ProofOutcome)>> {
    let cargo = std::env::var_os("CARGO").unwrap_or_else(|| "cargo".into());
    let mut cmd = std::process::Command::new(&cargo);
    cmd.arg("test")
        .arg("-p")
        .arg(&target.crate_name)
        .current_dir(repo)
        .env("CARGO_TARGET_DIR", repo.join("target"));
    match &target.target {
        TestTarget::Lib => {
            cmd.arg("--lib");
        }
        TestTarget::Test(stem) => {
            cmd.arg("--test").arg(stem);
        }
    }
    cmd.arg("--").args(&target.tests);
    let out = cmd.output().with_context(|| {
        format!(
            "running `{} test` in {} (cargo must be on PATH or named by $CARGO)",
            cargo.to_string_lossy(),
            repo.display()
        )
    })?;
    let outcomes = cargo_test_outcomes(&String::from_utf8_lossy(&out.stdout));
    if outcomes.is_empty() && !out.status.success() {
        bail!(
            "`cargo test -p {} …` in {} failed before running a test:\n{}",
            target.crate_name,
            repo.display(),
            String::from_utf8_lossy(&out.stderr)
        );
    }
    Ok(outcomes)
}

/// The harness's own lines — `test <name> ... ok`, `... FAILED` — read
/// back. An ignored test prints neither, and so counts as not run.
fn cargo_test_outcomes(stdout: &str) -> Vec<(String, ProofOutcome)> {
    stdout
        .lines()
        .filter_map(|line| {
            let rest = line.trim().strip_prefix("test ")?;
            let (name, status) = rest.rsplit_once(" ... ")?;
            let outcome = if status.starts_with("ok") {
                ProofOutcome::Passed
            } else if status.starts_with("FAILED") {
                ProofOutcome::Failed
            } else {
                return None;
            };
            Some((name.trim().to_string(), outcome))
        })
        .collect()
}
```

### Test status: passed, failed, not run

What a proof test did is one of three words, and each has a mark in the
icon profile (`x0k:design/icon-profile`), declared here with the
outcomes it derives — one to a section, because a section holds one
icon. They are the affordance statuses' own ring family, so the two read
as one across the contents page and the proof table: a solid ring says
the run stands, a dotted ring says nothing has run, and the interior says
what.

#### passed

The test ran green: the solid ring with a tick.

```svg x0k:icon
<svg viewBox="0 0 16 16">
  <circle cx="8" cy="8" r="6" fill="none" stroke="ink" stroke-width="1.5"/>
  <path d="M5 8 L7 10.5 L11 5.5" fill="none" stroke="ink" stroke-width="1.5"/>
</svg>
```

#### failed

The test ran red: the solid ring with a cross — solid, because a red
proof is something that stands, and it refuses the projection.

```svg x0k:icon
<svg viewBox="0 0 16 16">
  <circle cx="8" cy="8" r="6" fill="none" stroke="ink" stroke-width="1.5"/>
  <path d="M5.5 5.5 L10.5 10.5 M10.5 5.5 L5.5 10.5" fill="none" stroke="ink" stroke-width="1.5"/>
</svg>
```

#### not run

The proofs were not asked (`Proofs::Skip`): the dotted ring with a dash.

```svg x0k:icon
<svg viewBox="0 0 16 16">
  <circle cx="8" cy="8" r="6" fill="none" stroke="line" stroke-width="1" stroke-dasharray="1 2"/>
  <path d="M5.5 8 H10.5" fill="none" stroke="line" stroke-width="1"/>
</svg>
```

The list is deliberately quiet. One bold lead says what the lines are;
each line is the affordance's own mark, its title linked to its page,
and after the dash the cues that reach it — each as its surface and its
name — and its status as one word. Everything else the record knows is
on the page: who it is for, the chapters that present the cues, and
what proves it, each test with its body. The pictures are icons in the
profile, shown a little over the height of the text for a subject and
level with it for a status, and none says anything the words beside it
do not, so a reader who cannot see them loses nothing. On the page the
actor mark and the status mark stand beside the status word — the
person, the chip, or the pair for a claim on both; the ring, filled for
`proven`, open for `declared`, dotted for `claimed` — and each test row
carries the ring for what the test did. A line with no cue names none:
an affordance no signifier reaches is a fact about the record, and for
a human claim it is the defect the shipped checker reports.

<a name="chunk-affordance-table"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#affordance-table`</sub>

```rust {#affordance-table}
/// What an actor kind is called in the table: the two the corpus
/// declares by name, and any other as itself.
fn actor_phrase(kind: &str) -> String {
    match kind {
        "human" => "a person".to_string(),
        "ai_agent" => "an agent".to_string(),
        other => other.to_string(),
    }
}

/// The lead over the table: one bold phrase and one sentence, so the rows
/// carry the page.
const AFFORDANCES_LEAD: &str = "**What it can do.** Each capability is declared once, in the design \
that owns it, and has a page projected from that declaration: who it is for, the cues that reach \
it, the chapters that realize it, and the tests that prove it, bodies and all.";

/// The lead over the chapter groups, and the clause added when any group
/// has a *rests on* line.
const SHIPS_LEAD: &str = "**What it ships.** Every chapter, grouped by what it is about rather than \
which crate its code lands in";
const SHIPS_LEAD_RESTS_ON: &str =
    "; under a group, *rests on* names the concepts a reader needs first.";

/// The `<picture>` an icon is shown through: the dark file under the
/// dark scheme, the light one otherwise, the icon's title as `alt`.
fn icon_picture(dir: &str, label: &Label, height: u32) -> String {
    format!(
        "<picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"{dir}/{stem}-dark.svg\">\
         <img alt=\"{alt}\" src=\"{dir}/{stem}-light.svg\" height=\"{height}\"></picture>",
        stem = label.stem,
        alt = xml_escape(&label.title),
    )
}

/// The actor mark and the status mark for one record, as shown from a
/// page whose icon directory is at `dir`.
fn record_marks(rec: &AffordanceRecord, icons: Option<&Icons>, dir: &str) -> String {
    let Some(icons) = icons else {
        return String::new();
    };
    let mut marks: Vec<String> = Vec::new();
    if let Some(label) = actor_mark(&rec.actors).and_then(|class| icons.label(class)) {
        marks.push(icon_picture(dir, label, SUBJECT_ICON_HEIGHT));
    }
    if let Some(label) = icons.label(rec.status().as_str()) {
        marks.push(icon_picture(dir, label, STATUS_ICON_HEIGHT));
    }
    marks.join(" ")
}

/// The affordance list: the lead, and one line per record in `publishes`
/// order — its own mark, the name linked to its page, and after the dash
/// the cues that reach it and its status. Every other thing the record
/// knows is on the page. Empty when there is no record, so a publication
/// that names no declaration gets exactly the contents page it always
/// had.
fn render_affordances(records: &[AffordanceRecord], icons: Option<&Icons>) -> String {
    if records.is_empty() {
        return String::new();
    }
    let mut out = format!("{AFFORDANCES_LEAD}\n\n");
    for rec in records {
        let mut tail: Vec<String> = Vec::new();
        if !rec.surfaces.is_empty() {
            let cues: Vec<String> =
                rec.surfaces.iter().map(|(s, c)| format!("`{s}` `{c}`")).collect();
            tail.push(cues.join(", "));
        }
        tail.push(rec.status().as_str().to_string());
        out.push_str(&format!(
            "{} — {}\n",
            affordance_link(rec, icons),
            tail.join(" · ")
        ));
    }
    out.push('\n');
    out
}

/// One affordance as a list line: its mark and its name linked to its page.
/// The README's short list and the contents page share it.
fn affordance_link(rec: &AffordanceRecord, icons: Option<&Icons>) -> String {
    let icon = icons
        .and_then(|i| i.label(&rec.id))
        .map(|label| format!("{} ", icon_picture(AFFORDANCES_DIR, label, SUBJECT_ICON_HEIGHT)))
        .unwrap_or_default();
    format!("- {icon}**[{}]({})**", rec.title, rec.document)
}

/// Write each named document that declares a published affordance again,
/// with the evidence woven under the declaration
/// ([`region-gfm.md`](region-gfm.md) § "The affordance's page"). After the
/// proofs, because what each test did is part of the evidence; the page
/// was first written with the named documents so a refusal before this
/// point leaves nothing half-claimed.
fn weave_affordance_pages(
    output_dir: &Path,
    docs: &[ProjectedDoc],
    records: &[AffordanceRecord],
    icons: Option<&Icons>,
) -> Result<()> {
    for doc in docs {
        let rel = doc.rel.to_string_lossy().to_string();
        let evidence: Vec<AffordanceEvidence> = records
            .iter()
            .filter(|r| r.document == rel)
            .map(|r| affordance_evidence(r, icons, &rel))
            .collect();
        if evidence.is_empty() {
            continue;
        }
        let page = std::fs::read_to_string(output_dir.join(&doc.rel))?;
        let woven = weave_affordance_section(&page, &evidence);
        std::fs::write(output_dir.join(&doc.rel), woven)
            .with_context(|| format!("writing affordance page {rel}"))?;
        tracing::info!(document = %rel, affordances = evidence.len(), "region_repo.affordance_page.woven");
    }
    Ok(())
}

/// One record as its page shows it, every link made relative to `page`:
/// the actor and status marks beside the status word, and each test's
/// mark beside what it did.
fn affordance_evidence(rec: &AffordanceRecord, icons: Option<&Icons>, page: &str) -> AffordanceEvidence {
    let icon_dir = relative_link(page, AFFORDANCES_DIR);
    // Borrowed once here so the per-test closure below copies a reference
    // rather than moving the string.
    let icon_dir: &str = &icon_dir;
    AffordanceEvidence {
        id: rec.id.clone(),
        marks: record_marks(rec, icons, icon_dir),
        status: rec.status().as_str().to_string(),
        actors: rec.actors.iter().map(|k| actor_phrase(k)).collect::<Vec<_>>().join(", "),
        cues: rec.surfaces.clone(),
        chapters: rec.chapters.iter().map(|(t, r)| (t.clone(), relative_link(page, r))).collect(),
        proofs: rec
            .proofs
            .iter()
            .flat_map(|p| {
                p.tests.iter().zip(p.sources.iter()).map(move |(test, source)| {
                    let outcome = rec.outcomes.get(&p.test_id(test)).copied();
                    ProofEvidence {
                        test: test.clone(),
                        outcome: outcome.map(|o| o.as_str().to_string()),
                        mark: icons
                            .and_then(|i| i.label(test_mark(outcome)))
                            .map(|label| icon_picture(icon_dir, label, STATUS_ICON_HEIGHT))
                            .unwrap_or_default(),
                        chapter: (p.chapter.0.clone(), relative_link(page, &p.chapter.1)),
                        chunk: p.chunk.clone(),
                        source: source.clone(),
                    }
                })
            })
            .collect(),
    }
}
```

The README's short list is a module of its own beside the projector,
`region_repo/affordance_links.rs`: the marker it reads, the list it writes,
and the one paragraph of each description it keeps. It borrows the line
format from the contents page, so the two lists cannot drift apart.

<a name="chunk-affordance-links"></a><sub>[`src/region_repo/affordance_links.rs`](../../crates/x0k-tangle/src/region_repo/affordance_links.rs) · `#affordance-links`</sub>

```rust {#affordance-links file="src/region_repo/affordance_links.rs"}
//! The short affordance list an authored publication page carries where its
//! `<!-- x0k:affordance-links -->` marker is.

use anyhow::{anyhow, bail, Result};

use super::{affordance_link, xml_escape, AffordanceRecord, Icons};

/// The marker's opening: a bare marker closes on the same line, a selecting
/// one names a declaration per line before its `-->`.
const AFFORDANCES_MARKER: &str = "<!-- x0k:affordance-links";

/// Replace each affordance-links marker on an authored page with its list:
/// every published record for a bare marker, or the ids the marker names,
/// in its order. An id the publication does not publish refuses, as does
/// one named twice or a marker never closed. `None` when the page carries
/// no marker.
pub(super) fn expand_affordance_links(
    text: &str,
    records: &[AffordanceRecord],
    icons: Option<&Icons>,
) -> Result<Option<String>> {
    if !text.contains(AFFORDANCES_MARKER) {
        return Ok(None);
    }
    let mut out = String::with_capacity(text.len());
    let mut lines = text.split_inclusive('\n');
    while let Some(line) = lines.next() {
        let Some(rest) = line.trim().strip_prefix(AFFORDANCES_MARKER) else {
            out.push_str(line);
            continue;
        };
        let mut named: Vec<&str> = Vec::new();
        if rest.trim() != "-->" {
            if !rest.trim().is_empty() {
                bail!(
                    "the `{AFFORDANCES_MARKER}` marker's first line carries `{}`; name each \
                     declaration on a line of its own",
                    rest.trim()
                );
            }
            loop {
                let Some(member) = lines.next() else {
                    bail!("the `{AFFORDANCES_MARKER}` marker is never closed with `-->`");
                };
                let member = member.trim();
                if member == "-->" {
                    break;
                }
                if member.is_empty() {
                    continue;
                }
                if named.contains(&member) {
                    bail!("the `{AFFORDANCES_MARKER}` marker names `{member}` twice");
                }
                named.push(member);
            }
        }
        let list = if named.is_empty() {
            render_affordance_links(records, icons)
        } else {
            let selected = named
                .iter()
                .map(|id| {
                    records.iter().find(|r| r.id == *id).ok_or_else(|| {
                        let published: Vec<&str> = records.iter().map(|r| r.id.as_str()).collect();
                        anyhow!(
                            "the `{AFFORDANCES_MARKER}` marker names `{id}`, which this \
                             publication does not publish; it publishes: {}",
                            published.join(", ")
                        )
                    })
                })
                .collect::<Result<Vec<_>>>()?;
            render_affordance_links(selected, icons)
        };
        out.push_str(list.trim_end());
        if line.ends_with('\n') {
            out.push('\n');
        }
    }
    Ok(Some(out))
}

/// Use only the first prose paragraph: later paragraphs, icon declarations,
/// and code belong to the affordance page. Text extraction avoids carrying
/// page-relative links into a root-level list.
pub(super) fn affordance_description(description: &str) -> String {
    use pulldown_cmark::{Event, Parser, Tag, TagEnd};
    let mut paragraph = false;
    let mut text = String::new();
    for event in Parser::new(description) {
        match event {
            Event::Start(Tag::Paragraph) => paragraph = true,
            Event::End(TagEnd::Paragraph) if paragraph => break,
            Event::Text(value) | Event::Code(value) if paragraph => text.push_str(&value),
            Event::SoftBreak | Event::HardBreak if paragraph => text.push(' '),
            _ => {}
        }
    }
    text.split_whitespace().collect::<Vec<_>>().join(" ")
}

pub(super) fn render_affordance_links<'a>(
    records: impl IntoIterator<Item = &'a AffordanceRecord>,
    icons: Option<&Icons>,
) -> String {
    let mut out = String::new();
    for rec in records {
        out.push_str(&format!("{}\n\n", affordance_link(rec, icons)));
        let description = affordance_description(&rec.description);
        if !description.is_empty() {
            out.push_str(&format!("  <p>{}</p>\n\n", xml_escape(&description)));
        }
    }
    out
}
```

The icons are read from their declarations and nothing is drawn here.
An affordance's own mark is the `svg x0k:icon` block beside its
declaration, already on the record; the marks a row shows that are not
its own — a person, an agent, the pair; the three status rings; the
three test rings — are declared where the [icon
design](x0k:design/icon-profile) places them, on the page that is the
class and in the section that defines the word. Which documents define
the words is the publication's to say: its `x0k:marks` names them, and
each status or test mark is the icon under the section headed by its
word in the first of them that has one. A publication that names none
shows no marks beside a row — only an affordance's own icon, which is
the affordance's and not a policy — and reads no class page for an
actor mark either: the marks travel together or not at all. Every declaration goes
through the profile's checker: a drawing outside the profile refuses the
projection naming the rule and the element, because a silently clamped
mark is a mark whose author believes it looks different than it does,
and a mark nothing declares refuses naming where it was looked for. The
checked icons are bound to the publication's own `x0k:palette` — a
projected repository has no theme document, so a publication that names
an affordance and carries no palette refuses — and only the ones a row
or a page uses are written, light and dark, under `affordances/` at the
projection root: not `docs/`, where the carried example keeps its
plates, because `docs` is an overlay path the public side owns and the
projector never regenerates, and a bound icon is precisely the kind of
file that must be regenerated on every publish. None goes in
`PROVENANCE.json`'s `path_map`, which routes edits back to corpus
sources: the icon's source is its declaration, and the bound file is
not where an edit belongs.

<a name="chunk-icons"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#icons`</sub>

```rust {#icons}
/// Projection-relative directory the icons are written to. Not `docs/`:
/// in the carried example that is an overlay path the public side owns
/// and the projector never regenerates, and a bound icon is the opposite
/// kind of file.
const AFFORDANCES_DIR: &str = "affordances";
/// The height a subject's mark — an affordance's own icon, an actor
/// mark — is shown at: a little over the text.
const SUBJECT_ICON_HEIGHT: u32 = 20;
/// The height a status mark is shown at: level with the text.
const STATUS_ICON_HEIGHT: u32 = 16;

/// Where a mark that is not an affordance's own is declared
/// (`x0k:design/icon-profile` § "Where an icon is declared"): an actor
/// set's on the page that is its class, a status word's in the section
/// that defines the word.
enum MarkSource {
    /// `ontology/classes/<Class>.md` — the page that is the class, one
    /// section.
    Class(&'static str),
    /// The section headed by this word, in the first document the
    /// publication's `x0k:marks` names that has one.
    Word(&'static str),
}

/// The marks, under the name a row asks for each by: the class of an
/// actor set, a status word, what a test did.
const MARKS: &[(&str, MarkSource)] = &[
    ("Human", MarkSource::Class("Human")),
    ("AIAgent", MarkSource::Class("AIAgent")),
    ("Actor", MarkSource::Class("Actor")),
    ("proven", MarkSource::Word("proven")),
    ("declared", MarkSource::Word("declared")),
    ("claimed", MarkSource::Word("claimed")),
    ("passed", MarkSource::Word("passed")),
    ("failed", MarkSource::Word("failed")),
    ("not run", MarkSource::Word("not run")),
];

/// The class whose mark an actor set shows: a person, an agent, or the
/// genus for a claim on both. Any actor kind that is not `human` is
/// drawn as the agent, a structured actor. No actor, no mark.
fn actor_mark(actors: &[String]) -> Option<&'static str> {
    let person = actors.iter().any(|k| k == "human");
    let machine = actors.iter().any(|k| k != "human");
    match (person, machine) {
        (true, true) => Some("Actor"),
        (true, false) => Some("Human"),
        (false, true) => Some("AIAgent"),
        (false, false) => None,
    }
}

/// The mark for what a test did — `passed`, `failed` — or `not run`
/// when the proofs were not asked.
fn test_mark(outcome: Option<ProofOutcome>) -> &'static str {
    match outcome {
        Some(outcome) => outcome.as_str(),
        None => "not run",
    }
}

/// Escape text for an XML attribute or text node.
fn xml_escape(s: &str) -> String {
    s.replace('&', "&amp;")
        .replace('<', "&lt;")
        .replace('>', "&gt;")
        .replace('"', "&quot;")
}

/// Every icon the rows and pages may show, checked against the profile
/// and labelled — each record's own under the record's id, the marks
/// under their names — with the palette they are bound with.
struct Icons {
    by_name: BTreeMap<String, (Label, Accepted)>,
    palette: Palette,
}

impl Icons {
    /// The label of an icon the projection holds, by the name a row asks
    /// for it under; `None` for an affordance that declared no mark.
    fn label(&self, name: &str) -> Option<&Label> {
        self.by_name.get(name).map(|(label, _)| label)
    }
}

/// Read every icon the rows may show and check each: the records' own
/// from the records, the marks from the pages the design places them
/// on, the status and test marks in the documents `marks` names. `None`
/// when there is nothing to show — no affordance, or no affordance with
/// a mark and no marks named — and then no palette is asked for. A
/// publication whose rows show marks and whose header binds them to
/// nothing refuses.
fn read_icons(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    packages: &SourcePackages,
    records: &[AffordanceRecord],
    palette: Option<Palette>,
    marks: &[String],
) -> Result<Option<Icons>> {
    if records.is_empty() || (marks.is_empty() && records.iter().all(|r| r.icons.is_empty())) {
        return Ok(None);
    }
    let Some(palette) = palette else {
        bail!(
            "repository projection refused — the publication names affordances, whose rows \
             show icons, and its header carries no `x0k:palette` to bind them with (a projected \
             repository has no theme document; x0k:design/icon-profile § \"The paints\")"
        );
    };
    let mut by_name: BTreeMap<String, (Label, Accepted)> = BTreeMap::new();
    for rec in records {
        if rec.icons.is_empty() {
            continue;
        }
        let place = format!("{} § {}", rec.document, rec.title);
        let icon = check_declared(&place, &rec.icons)?;
        by_name.insert(rec.id.clone(), (Label::for_entity(&rec.id, &rec.title), icon));
    }
    // A publication that names no documents for its marks shows none.
    if !marks.is_empty() {
        let classes = source_ontology_directory(workspace, packages, "classes");
        for (name, source) in MARKS {
            let (label, svgs, place) =
                mark_declaration(workspace, layout, vocabulary, &classes, marks, name, source)?;
            let icon = check_declared(&place, &svgs)?;
            by_name.insert(name.to_string(), (label, icon));
        }
    }
    Ok(Some(Icons { by_name, palette }))
}

/// A section's icons through the checker — the `icon` verb's own
/// reading ([`cli-faces.md`](cli-faces.md)), so the projector and the
/// verb accept and refuse the same drawings. A refusal names the rule
/// and the element, and is the projection's.
fn check_declared(place: &str, svgs: &[String]) -> Result<Accepted> {
    check_section(svgs).map_err(|refusal| {
        anyhow!(
            "repository projection refused — the icon declared on {place} is outside the \
             profile:\n{refusal}"
        )
    })
}

/// One mark's declaration: its label, the drawings in its section, and
/// where that is, for a refusal. A class page is not a folio document —
/// its frontmatter is `class:` and `label:`, and its body opens on prose
/// — so its label stands as the one section's heading, which is what the
/// extractor's section rule needs and what the mark's `alt` says. A mark
/// nothing declares refuses, naming where it was looked for.
fn mark_declaration(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    classes: &Path,
    marks: &[String],
    name: &str,
    source: &MarkSource,
) -> Result<(Label, Vec<String>, String)> {
    let (label, body, heading, place) = match source {
        MarkSource::Class(class) => {
            let path = classes.join(format!("{class}.md"));
            let rel = path.strip_prefix(workspace).unwrap_or(&path).display().to_string();
            let text = std::fs::read_to_string(&path)
                .with_context(|| format!("reading {rel}, the class page declaring the `{name}` mark"))?;
            let front = host_frontmatter(&text)
                .ok_or_else(|| anyhow!("{rel} carries no frontmatter"))?;
            let (frontmatter, body) = (&text[front.clone()], &text[front.end..]);
            let title = frontmatter
                .lines()
                .find_map(|l| l.strip_prefix("label:"))
                .map(|v| v.trim().trim_matches('"').to_string())
                .unwrap_or_else(|| class.to_string());
            let label = Label::for_entity(&format!("x0k:class/{class}"), &title);
            (label, format!("# {title}\n\n{body}"), title, rel)
        }
        MarkSource::Word(heading) => {
            let entity = format!("x0k:{ICON_CLASS}/{}", x0k_folio::transclusion::heading_slug(heading));
            let label = Label::for_entity(&entity, heading);
            let mut looked = Vec::new();
            for document in marks {
                let path = find_document(workspace, layout, vocabulary, document)
                    .with_context(|| format!("locating `{document}`, which `x0k:marks` names"))?;
                let text = std::fs::read_to_string(&path)
                    .with_context(|| format!("reading {}", path.display()))?;
                let body = strip_header(&text);
                let rel = path.strip_prefix(workspace).unwrap_or(&path).display().to_string();
                let svgs = declared_icons(&body, heading);
                if !svgs.is_empty() {
                    return Ok((label, svgs, format!("{rel} § {heading}")));
                }
                looked.push(rel);
            }
            bail!(
                "repository projection refused — the `{name}` mark is declared by no `svg x0k:icon` \
                 block under a `{heading}` section of the documents `x0k:marks` names ({})",
                looked.join(", ")
            );
        }
    };
    let svgs = declared_icons(&body, &heading);
    if svgs.is_empty() {
        bail!(
            "repository projection refused — the `{name}` mark is declared by no `svg x0k:icon` \
             block under {place}"
        );
    }
    Ok((label, svgs, place))
}

/// The `svg x0k:icon` declarations under `heading` in a body, each the
/// drawing as written. Every declaring class is admitted to the walk so
/// the affordance beside an icon is not logged as a stray; only the
/// icons are kept.
fn declared_icons(body: &str, heading: &str) -> Vec<String> {
    let classes: HashSet<String> = ["affordance", "signifier", "interface", ICON_CLASS]
        .iter()
        .map(|c| c.to_string())
        .collect();
    x0k_folio::extract_from_markdown(body, &classes)
        .into_iter()
        .filter_map(Result::ok)
        .filter(|e| e.class == ICON_CLASS && e.title == heading)
        .filter_map(|e| icon_svg(&e))
        .collect()
}

/// The tree file declaring `id`: under the implementation root for a
/// literate document, found by its header; under a class directory for
/// the rest, by the lookup a named document gets.
fn find_document(
    workspace: &Path,
    layout: &CorpusLayout,
    vocabulary: &Vocabulary,
    id: &str,
) -> Result<PathBuf> {
    if id.starts_with(IMPLEMENTATION_DOC_PREFIX) {
        let root = workspace.join(layout.implementation_root());
        for entry in walkdir::WalkDir::new(&root).into_iter().filter_map(|e| e.ok()) {
            if entry.path().extension().is_none_or(|e| e != "md") {
                continue;
            }
            let Ok(text) = std::fs::read_to_string(entry.path()) else {
                continue;
            };
            if vocabulary.read(&text).map(|(env, _)| env.id == id).unwrap_or(false) {
                return Ok(entry.path().to_path_buf());
            }
        }
        bail!(
            "no document under {}/ declares `{id}` as its id",
            layout.implementation_root().display()
        );
    }
    let entity: EntityId =
        vocabulary.parse_id(id).map_err(|e| anyhow!("`{id}` is not a readable id: {e}"))?;
    resolve_named_document(workspace, layout, vocabulary, &DocSelection { reference: id.to_string(), id: entity })
}

/// Write the icons the rows and pages use — each record's own, the actor
/// marks, the status marks, the marks for what each test did — once
/// each, light and dark, bound to the publication's palette, and record
/// each in the report by stem. Nothing is written for a publication that
/// names no affordance: no directory, no report line.
fn write_icons(
    output_dir: &Path,
    records: &[AffordanceRecord],
    icons: Option<&Icons>,
    report: &mut RepoProjectReport,
) -> Result<()> {
    let Some(icons) = icons else {
        return Ok(());
    };
    let mut used: BTreeSet<String> = BTreeSet::new();
    for rec in records {
        if icons.by_name.contains_key(&rec.id) {
            used.insert(rec.id.clone());
        }
        used.extend(actor_mark(&rec.actors).map(str::to_string));
        used.insert(rec.status().as_str().to_string());
        for proof in &rec.proofs {
            for test in &proof.tests {
                let outcome = rec.outcomes.get(&proof.test_id(test)).copied();
                used.insert(test_mark(outcome).to_string());
            }
        }
    }
    std::fs::create_dir_all(output_dir.join(AFFORDANCES_DIR))?;
    for name in used {
        let Some((label, icon)) = icons.by_name.get(&name) else {
            continue;
        };
        for (file, text) in emit::files(icon, &icons.palette, label) {
            std::fs::write(output_dir.join(AFFORDANCES_DIR).join(&file), text)
                .with_context(|| format!("writing icon {file}"))?;
        }
        let light = format!("{AFFORDANCES_DIR}/{}-light.svg", label.stem);
        report.figures.insert(label.stem.clone(), light.clone());
        tracing::info!(icon = %name, figure = %light, "region_repo.icon.written");
    }
    Ok(())
}
```

## Scaffolding

The workspace manifest lists the published crates, declares the
edition every crate inherits and the toolchain floor when the
publication has one, and resolves each inherited dependency key to the
value the source workspace declares for it — only the keys the
vendored crates actually inherit, because an entry nobody references is
a pin a reader would take for a real dependency (the last one that
shipped, `thiserror = "1.0"`, advertised a major version the lockfile
did not even contain).

A crate the publication builds apart (`x0k:buildsApart`) is a member and
not a default member, so a plain `cargo build` or `cargo test`, which is
what `tools/ci` runs, leaves it out, as the monorepo's own default build
does. It ships, and `cargo build -p <crate>` or `--workspace` builds it
where its system libraries are present.

It also carries the dev profile a clone builds with. Without one, a
plain `cargo build` in the projected repository is opt-level 0 across
the whole graph, and an unoptimized `check` over a real documentation
tree took 37 s where the release build took 0.8 s (the Backstage
evaluator, 2026-09-23). The profile is the monorepo's own shape, cut
to the two lines that carry the speed: workspace crates at 1, so
rebuilds stay quick, and every dependency at 3, compiled once and
amortized.

<a name="chunk-emit-workspace-manifest"></a><sub>[`src/region_repo/crate_layout.rs`](../../crates/x0k-tangle/src/region_repo/crate_layout.rs) · `#emit-workspace-manifest`</sub>

```rust {#emit-workspace-manifest file="src/region_repo/crate_layout.rs"}
use std::collections::BTreeSet;

use anyhow::{anyhow, Context, Result};

use super::{BuildPolicy, SourcePackages};

/// Write the workspace manifest over the crates at `crates` (their
/// directories); a crate at a directory in `apart` is a member but no
/// default member.
pub(super) fn emit_workspace_manifest(
    output_dir: &Path,
    crates: &[String],
    apart: &[String],
    edition: &str,
    policy: &BuildPolicy,
    packages: &SourcePackages,
) -> Result<()> {
    let inherited = inherited_dep_keys(output_dir, crates)?;
    let mut s = String::from("[workspace]\nresolver = \"2\"\nmembers = [\n");
    for c in crates {
        s.push_str(&format!("    \"{c}\",\n"));
    }
    if !apart.is_empty() {
        s.push_str("]\ndefault-members = [\n");
        for c in crates.iter().filter(|c| !apart.contains(c)) {
            s.push_str(&format!("    \"{c}\",\n"));
        }
    }
    s.push_str("]\n\n[workspace.package]\n");
    s.push_str(&format!("edition = \"{edition}\"\n"));
    if let Some(floor) = &policy.rust_version {
        s.push_str(&format!("rust-version = \"{floor}\"\n"));
    }
    s.push_str("\n[workspace.dependencies]\n");
    for key in &inherited {
        let value = packages.workspace_dependency(key).ok_or_else(|| {
            anyhow!(
                "a published crate inherits `{key}` (`{key}.workspace = true`), and the \
                 workspace it was projected from declares no `{key}` under \
                 `[workspace.dependencies]` to resolve it to"
            )
        })?;
        s.push_str(&format!("{key} = {value}\n"));
    }
    s.push_str("\n[profile.dev]\nopt-level = 1\n\n[profile.dev.package.\"*\"]\nopt-level = 3\n");
    std::fs::write(output_dir.join("Cargo.toml"), s)?;
    Ok(())
}

/// The inherited dependency keys the vendored crates actually reference
/// (`<key>.workspace = true`), across all three dependency tables.
///
/// Read back off the vendored manifests rather than tracked through the
/// vendoring pass, because the vendored manifest is the authority on what
/// the projection asks for: it is the file cargo will read.
fn inherited_dep_keys(output_dir: &Path, crates: &[String]) -> Result<BTreeSet<String>> {
    let mut keys = BTreeSet::new();
    for name in crates {
        let path = output_dir.join(name).join("Cargo.toml");
        let text = std::fs::read_to_string(&path)
            .with_context(|| format!("reading {}", path.display()))?;
        let doc = text
            .parse::<toml_edit::DocumentMut>()
            .with_context(|| format!("parsing {}", path.display()))?;
        for table in ["dependencies", "dev-dependencies", "build-dependencies"] {
            let Some(deps) = doc.get(table).and_then(|d| d.as_table_like()) else {
                continue;
            };
            for (key, item) in deps.iter() {
                let inherits = item
                    .as_table_like()
                    .and_then(|t| t.get("workspace"))
                    .and_then(|w| w.as_bool())
                    .unwrap_or(false);
                if inherits {
                    keys.insert(key.to_string());
                }
            }
        }
    }
    Ok(keys)
}

#[cfg(test)]
mod tests {
    use super::*;

    fn roots() -> (Vec<String>, BTreeMap<String, PathBuf>) {
        let crates = vec!["plugin".to_string(), "probe".to_string(), "protocol".to_string()];
        let roots = [("plugin", "/ws/surfaces/plugin"), ("probe", "/ws/surfaces/plugin/probe-app"), ("protocol", "/ws/surfaces/protocol")]
            .into_iter().map(|(name, root)| (name.to_string(), PathBuf::from(root))).collect();
        (crates, roots)
    }

    #[test]
    fn a_crate_nested_in_a_shipped_crate_sits_under_its_place() {
        let (crates, roots) = roots();
        let dirs = crate_dirs(&crates, &roots);
        assert_eq!(dirs["probe"], "plugin/probe-app");
        assert_eq!((dirs["plugin"].as_str(), dirs["protocol"].as_str()), ("plugin", "protocol"));
        assert_eq!(nested_roots(&dirs, &roots, "plugin"), vec![PathBuf::from("/ws/surfaces/plugin/probe-app")]);
        assert_eq!(manifest_targets(&dirs, Some("plugin")), ["Cargo.toml", "probe-app/Cargo.toml"]);
        assert_eq!(manifest_targets(&dirs, Some("protocol")), ["Cargo.toml"]);
    }

    #[test]
    fn a_nested_crates_path_dependencies_reach_their_crates_from_its_place() {
        let (crates, roots) = roots();
        let dirs = crate_dirs(&crates, &roots);
        let mut doc: toml_edit::DocumentMut = "[dependencies]\nplugin = { path = \"../plugin\" }\nprotocol = { path = \"../protocol\" }\nserde = \"1\"\n".parse().unwrap();
        relocate_path_deps(&mut doc, &dirs["probe"], &dirs);
        assert_eq!(doc["dependencies"]["plugin"]["path"].as_str(), Some(".."));
        assert_eq!(doc["dependencies"]["protocol"]["path"].as_str(), Some("../../protocol"));
        assert_eq!(crate_dir_path("plugin", "protocol"), "../protocol");
    }
}
```

The license bodies follow from the SPDX expression, read as an
expression: identifiers joined by `OR` / `AND`, optionally
parenthesized. Which licence a publication is released under is the
publisher's choice and any SPDX identifier is one to make; the
projector's part is only that each identifier gets exactly one file
and a body or an honest placeholder in it. `MIT` maps to `LICENSE-MIT`,
`Apache-2.0` to `LICENSE-APACHE`, `MPL-2.0` to `LICENSE-MPL`, and any
other identifier to `LICENSE-<identifier>`. The projector never fakes a
license body: MIT's text is short and canonical and is emitted
verbatim; every other identifier gets a clearly-marked placeholder
naming where the canonical text is, filled in by the maintainer at the
ratify-and-publish step. The earlier substring match (`contains("MIT")`)
is what the expression reading replaced; it would have shipped the MIT
text for `MIT-0` and let `Apache` trip on any identifier that mentioned
it — now `MIT-0` is its own identifier with its own placeholder. Two
things still refuse, because no placeholder could be honest about them:
a `LicenseRef-`/`DocumentRef-` names a licence only its author holds
the text of, and a `WITH` exception names a text the projector does
not carry; and a token that is not an SPDX identifier at all is refused
as one.

MIT's text opens with a copyright line, and a copyright line names a
holder: the header's `x0k:copyright` key. Its absence under `MIT` is a
refusal — a `LICENSE-MIT` with the line missing is a license file
nobody can attribute — and the year is the projection year, because
the notice attaches to the act of publishing, not to the corpus
revision the act projected.

<a name="chunk-license-files"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#license-files`</sub>

```rust {#license-files}
/// `(file name, body)` for every license identifier in the SPDX
/// expression `expr`. Parsed as an expression — identifiers joined by
/// `OR` / `AND`, parentheses tolerated — not substring-matched, so `MIT`
/// never trips `Apache` and `MIT-0` is not `MIT`. Any SPDX identifier is
/// accepted: MIT gets its text, every other identifier a placeholder
/// naming its canonical text. A `LicenseRef-`/`DocumentRef-`, a `WITH`
/// exception, or a token that is no SPDX identifier refuses. `MIT` needs
/// the `copyright` holder for its notice line; without one it refuses too.
fn license_files(
    expr: &str,
    copyright: Option<&str>,
    year: i32,
) -> Result<Vec<(String, String)>> {
    let mut out: Vec<(String, String)> = Vec::new();
    let mut expect_exception = false;
    for token in expr
        .split_whitespace()
        .map(|t| t.trim_matches(|c| c == '(' || c == ')'))
        .filter(|t| !t.is_empty())
    {
        if expect_exception {
            bail!(
                "license expression `{expr}`: `WITH {token}` names a license exception, \
                 and the projector carries no exception texts — declare a plain SPDX \
                 identifier the projector has a body for"
            );
        }
        // SPDX writes its operators all upper or all lower case; either
        // spelling is an operator, never an identifier.
        match token {
            "OR" | "AND" | "or" | "and" => continue,
            "WITH" | "with" => {
                expect_exception = true;
                continue;
            }
            _ => {}
        }
        let entry = match token {
            "MIT" => {
                let Some(holder) = copyright.map(str::trim).filter(|h| !h.is_empty()) else {
                    bail!(
                        "license expression `{expr}`: MIT's notice line names a copyright \
                         holder, and the publication declares no `x0k:copyright` — add one to \
                         the header"
                    );
                };
                ("LICENSE-MIT".to_string(), MIT_LICENSE.replace("{copyright}", &format!("{year} {holder}")))
            }
            // The projector never fakes a license body: every identifier but
            // MIT gets a clearly-marked placeholder naming the canonical
            // text, filled in by the maintainer at the ratify-and-publish
            // step (the publication stays `proposed`).
            "Apache-2.0" => ("LICENSE-APACHE".to_string(), APACHE_PLACEHOLDER.to_string()),
            "MPL-2.0" => ("LICENSE-MPL".to_string(), MPL_PLACEHOLDER.to_string()),
            other if other.starts_with("LicenseRef-") || other.starts_with("DocumentRef-") => bail!(
                "license expression `{expr}`: `{other}` names a licence only its author holds the \
                 text of, and the projector never emits a license field its tree has no text for"
            ),
            other if spdx_identifier(other) => (
                format!("LICENSE-{other}"),
                SPDX_PLACEHOLDER.replace("{id}", other),
            ),
            other => bail!(
                "license expression `{expr}`: `{other}` is not an SPDX license identifier"
            ),
        };
        if !out.iter().any(|(f, _)| *f == entry.0) {
            out.push(entry);
        }
    }
    if out.is_empty() {
        bail!("license expression `{expr}` names no license identifier");
    }
    Ok(out)
}

/// Whether `token` has the shape of an SPDX license identifier: letters,
/// digits, `.`, `-` and `+`, opening on a letter or digit. The shape and not
/// the list — the list moves, and a publisher naming a licence newer than
/// this build is still naming a licence.
fn spdx_identifier(token: &str) -> bool {
    token.chars().next().is_some_and(|c| c.is_ascii_alphanumeric())
        && token.chars().all(|c| c.is_ascii_alphanumeric() || matches!(c, '.' | '-' | '+'))
}

/// The projection year, from the system clock (UTC): the year the
/// license notice is dated.
fn current_year() -> i32 {
    let secs = std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .map(|d| d.as_secs() as i64)
        .unwrap_or(0);
    // Civil-from-days (Howard Hinnant), enough for the year alone.
    let z = secs.div_euclid(86_400) + 719_468;
    let era = z.div_euclid(146_097);
    let doe = z - era * 146_097;
    let yoe = (doe - doe / 1460 + doe / 36_524 - doe / 146_096) / 365;
    let y = yoe + era * 400;
    let doy = doe - (365 * yoe + yoe / 4 - yoe / 100);
    let mp = (5 * doy + 2) / 153;
    let m = if mp < 10 { mp + 3 } else { mp - 9 };
    (if m <= 2 { y + 1 } else { y }) as i32
}
```

Every license body is written at the repository root and again into
each published crate's directory: `cargo package` builds a tarball from
the crate directory alone, and a crates.io tarball with a `license`
field and no license text is the same lie as a repository without one.

<a name="chunk-emit-licenses"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#emit-licenses`</sub>

```rust {#emit-licenses}
fn emit_licenses(output_dir: &Path, crates: &[String], bodies: &[(String, String)]) -> Result<()> {
    for (file, body) in bodies {
        std::fs::write(output_dir.join(file), body)?;
        for c in crates {
            std::fs::write(output_dir.join(c).join(file), body)?;
        }
    }
    Ok(())
}
```

The lockfile comes from cargo itself: `cargo generate-lockfile`
resolves the workspace without building anything. The target directory
is a private one under the projection's `target/` (git-ignored, never
cleared) so the resolve leaves nothing in the tree, and a registry
that cannot be reached falls back to `--offline` — a warm local index
resolves the same set — before the run refuses.

<a name="chunk-generate-lockfile"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#generate-lockfile`</sub>

```rust {#generate-lockfile}
/// Write `Cargo.lock` for the projected workspace with `cargo
/// generate-lockfile` (no build; a private target dir). Tries the
/// network first, then `--offline` against the local registry index.
fn generate_lockfile(output_dir: &Path) -> Result<()> {
    let cargo = std::env::var_os("CARGO").unwrap_or_else(|| "cargo".into());
    let target = output_dir.join("target/.lockfile-resolve");
    let run = |offline: bool| -> Result<std::process::Output> {
        let mut cmd = std::process::Command::new(&cargo);
        cmd.arg("generate-lockfile")
            .current_dir(output_dir)
            .env("CARGO_TARGET_DIR", &target);
        if offline {
            cmd.arg("--offline");
        }
        cmd.output().with_context(|| {
            format!(
                "running `{} generate-lockfile` (cargo must be on PATH or named by $CARGO)",
                cargo.to_string_lossy()
            )
        })
    };
    let out = run(false)?;
    let out = if out.status.success() { out } else { run(true)? };
    let _ = std::fs::remove_dir_all(&target);
    let _ = std::fs::remove_dir(output_dir.join("target"));
    if !out.status.success() {
        bail!(
            "`cargo generate-lockfile` failed in {} (online, then --offline):\n{}",
            output_dir.display(),
            String::from_utf8_lossy(&out.stderr)
        );
    }
    tracing::info!(dir = %output_dir.display(), "region_repo.lockfile.generated");
    Ok(())
}
```

The README is the entry document the design asks for, and it is
**tangled, not templated**. The publication document carries a
tangle configuration whose `folio:tangleRoot` is `README.md` — with no `folio:tangleCrate`, the
identity pipeline resolves that relative to the tangle workspace — and
a named markdown chunk in its body that is the whole file. The
projector copies the publication doc into the projection at its
corpus-relative path, tangles it with the projection directory as the
workspace, and removes the copy again. The copy is what makes the
tangler's own machinery produce the right bytes without any special
case: the `@generated` header names the corpus path
(`from decisions/publications/<stem>.md`) because that is where the
copy sat relative to the workspace root; the dispatcher's containment
check accepts `README.md` because it lands under the root; and the
dispatcher's publication guard accepts the run because
`PROVENANCE.json` is already there. Tangling the corpus's own file in
place would fail both ways — the header would carry an absolute
checkout path, and the sidecar would be written beside the doc, into
the corpus.

The same tangle may *write the first draft of* the overlay. A README that links
`CONTRIBUTING.md` links an overlay path — one the public side owns and
that does not exist on a first projection — so the publication doc may
carry further chunks routed to declared overlay paths
(`{#contributing file="CONTRIBUTING.md"}`), and the projector writes
each one only when the path is absent. Absent is the whole rule: a
first draft is handed to the public side, and from the moment
it exists the projector never touches it again — an existing file at
the path is put back over the tangle's output here, and on a
re-projection the stash restore does the same for anything the
public side kept. A first draft also loses its `@generated` header line: the
public side owns the file, and the projection's own
`tools/x0k-guard-generated` keys on exactly that line, so a first draft that
kept it would refuse the overlay's first contribution. Outputs are
checked against the declared set — `README.md` plus the overlay, an
exact path or a path under an overlay directory — and anything else
is a refusal: a chunk routed to a regenerated path would be a second
writer for a file the crates or the corpus already own.

The README's diagrams are the one other thing the doc may route, and
they are bound the way the icons are. A chunk routed to
`assets/diagrams/<stem>.svg` names its colours by role — `{{ink}}`,
`{{line}}`, `{{paper}}`, `{{accent}}`, the icon profile's four paints
and no others — and the projector writes it once per scheme, as
`<stem>-light.svg` and `<stem>-dark.svg`, with the publication's
`x0k:palette` bound in; the unbound file never ships. That is what keeps a
theme change a change to one block: the palette moves, and every
diagram, icon and page follows on the next projection. A diagram that
carried its colours as literals would be a first draft instead, owned by the
public side from its first projection and left behind by every palette
after it. A role the palette does not carry refuses, naming the
reference, and so does a diagram in a publication with no palette.

The supply-chain policy is the last thing a publication may route, and
the one that is not prose: a chunk routed to `deny.toml` is the
publication's own `cargo deny` policy
([§ "The publication's build policy"](#the-publications-build-policy)).
It is corpus-owned like the README — rewritten on every projection —
but it reaches the repository without the `@generated` line, the way
the MkDocs hook does: it is configuration a tool reads, and it reads as
the policy itself.

<a name="chunk-tangle-readme"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#tangle-readme`</sub>

```rust {#tangle-readme}
/// Tangle the publication doc's own tangle configuration into the projection:
/// its `root: README.md` chunk becomes `<output_dir>/README.md`, and any
/// chunk routed (`file="…"`) to a declared overlay path writes that path
/// when it is absent, any chunk routed to `assets/diagrams/<stem>.svg`
/// is bound to `palette` once per scheme, and a chunk routed to `deny.toml`
/// is the publication's supply-chain policy. The doc is copied to its corpus-relative path inside
/// the projection for the duration of the tangle so the `@generated`
/// header names that path and every write stays under the projection
/// root; the copy and its sidecar are removed afterwards (the publication
/// doc is corpus-private, and `tools/ci` in the projection never
/// re-tangles the README). The staged copy declares `staging` — the
/// prefixes the publication was read with that this build's tangler does
/// not predeclare — in its header, so the tangler reads what the projector
/// read; with none it is the doc's own bytes.
#[allow(clippy::too_many_arguments)]
fn tangle_publication_doc(
    region_doc: &Path,
    workspace: &Path,
    output_dir: &Path,
    overlay: &[String],
    layout: &CorpusLayout,
    palette: Option<&Palette>,
    npm_page: bool,
    staging: &[(String, String)],
) -> Result<Vec<PathBuf>> {
    let rel = region_doc
        .canonicalize()
        .ok()
        .and_then(|abs| {
            workspace
                .canonicalize()
                .ok()
                .and_then(|ws| abs.strip_prefix(&ws).ok().map(|r| r.to_path_buf()))
        })
        .unwrap_or_else(|| {
            layout
                .class_dir("publication")
                .join(region_doc.file_name().unwrap_or_default())
        });
    let copy = output_dir.join(&rel);
    if let Some(parent) = copy.parent() {
        std::fs::create_dir_all(parent)?;
    }
    if staging.is_empty() {
        std::fs::copy(region_doc, &copy)
            .with_context(|| format!("staging {} for the README tangle", rel.display()))?;
    } else {
        let text = std::fs::read_to_string(region_doc)
            .with_context(|| format!("reading {} for the README tangle", rel.display()))?;
        std::fs::write(&copy, declare_undeclared_prefixes(&text, staging))
            .with_context(|| format!("staging {} for the README tangle", rel.display()))?;
    }

    // Overlay files present before the tangle are the public side's; the
    // tangle may overwrite them, and they go back afterwards.
    let is_overlay = |p: &Path| {
        overlay.iter().any(|o| {
            let o = Path::new(o);
            p == o || p.starts_with(o)
        })
    };
    let mut kept: Vec<(PathBuf, Vec<u8>)> = Vec::new();
    for entry in overlay {
        let path = output_dir.join(entry);
        if path.is_file() {
            kept.push((PathBuf::from(entry), std::fs::read(&path)?));
        }
    }

    let tangled = tangle_document(&copy, output_dir, &PipelineRegistry::default());

    // The staged copy and its sidecar never ship, whatever the tangle did.
    let _ = std::fs::remove_file(&copy);
    let _ = std::fs::remove_file(copy.with_extension("tangle-map.json"));
    let mut dir = copy.parent();
    while let Some(d) = dir {
        if d == output_dir || std::fs::remove_dir(d).is_err() {
            break;
        }
        dir = d.parent();
    }

    let tangled = tangled.with_context(|| {
        format!("tangling the README from publication doc {}", rel.display())
    })?;
    // The tangler names what it wrote by absolute path, under the root as it
    // resolved it; the output directory is absolute already, and its
    // canonical spelling covers a root reached through a symlink.
    let canonical = output_dir.canonicalize().unwrap_or_else(|_| output_dir.to_path_buf());
    let outputs: Vec<PathBuf> = tangled
        .identity_outputs
        .iter()
        .map(|o| {
            o.path
                .strip_prefix(output_dir)
                .or_else(|_| o.path.strip_prefix(&canonical))
                .unwrap_or(&o.path)
                .to_path_buf()
        })
        .collect();
    let readme = Path::new("README.md");
    // A publication may tangle root-level Markdown: the README, a declared
    // overlay first draft like CONTRIBUTING.md, and corpus-owned guidance such as
    // AGENTS.md. One-level guides/*.md are also authored here, and
    // `npm/README.md` when a wrapper is declared; every other package path
    // remains the projector's job and never the document's.
    let root_markdown = |p: &Path| {
        p.parent().is_none_or(|d| d.as_os_str().is_empty())
            && p.extension().is_some_and(|e| e == "md")
    };
    // A diagram: an SVG routed under `assets/diagrams/`, bound to the palette below.
    let diagram = |p: &Path| {
        p.parent() == Some(Path::new("assets/diagrams")) && p.extension().is_some_and(|e| e == "svg")
    };
    // The one package path a publication may write: the npm wrapper's page
    // on the registry, and only when it declares a wrapper to have one.
    let registry_page = |p: &Path| npm_page && p == Path::new("npm/README.md");
    // The publication's own supply-chain policy.
    let supply_chain = |p: &Path| p == Path::new(SUPPLY_CHAIN_POLICY);
    let stray: Vec<&PathBuf> = outputs
        .iter()
        .filter(|p| !(p.as_path() == readme || is_overlay(p) || root_markdown(p) || diagram(p)
            || registry_page(p) || supply_chain(p)
            || (p.parent() == Some(Path::new("guides")) && p.extension().is_some_and(|e| e == "md"))))
        .collect();
    if !outputs.iter().any(|p| p == readme) || !stray.is_empty() {
        bail!(
            "publication {} must tangle `README.md` (a tangle configuration with \
             `folio:tangleRoot \"README.md\"` and one named markdown chunk) plus, at most, other \
             root-level Markdown documents and its `deny.toml` — its declared overlay paths {:?} are \
             seeded once, any other root-level Markdown is regenerated every \
             projection; it tangled {:?}",
            rel.display(),
            overlay,
            outputs
        );
    }
    // Only a declared overlay path is *written once*: the public side owns it from the
    // moment it exists, so the `@generated` line comes off and a prior version
    // wins. Everything else the publication tangles — the README, AGENTS.md —
    // stays corpus-owned and is rewritten on every projection, header and all,
    // which is what keeps the guard refusing edits to it downstream.
    for seed in outputs.iter().filter(|p| is_overlay(p)) {
        let path = output_dir.join(seed);
        if let Some((_, bytes)) = kept.iter().find(|(k, _)| k == seed) {
            std::fs::write(&path, bytes)?;
            tracing::info!(path = %seed.display(), "region_repo.overlay.seed_kept");
            continue;
        }
        // The public side owns a first draft from the moment it exists; the
        // `@generated` line would make the guard refuse its first edit.
        let text = std::fs::read_to_string(&path)?;
        let body = match text.split_once('\n') {
            Some((first, rest)) if first.contains("@generated by x0k-tangle") => rest.to_string(),
            _ => text,
        };
        std::fs::write(&path, body)?;
        tracing::info!(path = %seed.display(), "region_repo.overlay.seeded");
    }
    // The supply-chain policy is regenerated every time, but reads as the
    // policy itself: the `@generated` line comes off, as the MkDocs hook's does.
    for policy in outputs.iter().filter(|p| supply_chain(p) && !is_overlay(p)) {
        let path = output_dir.join(policy);
        let text = std::fs::read_to_string(&path)?;
        if let Some((first, rest)) = text.split_once('\n') {
            if first.contains("@generated by x0k-tangle") {
                std::fs::write(&path, rest)?;
            }
        }
        tracing::info!(path = %policy.display(), "region_repo.supply_chain.tangled");
    }
    // A diagram is bound to the palette like the icons: its `{{role}}`
    // references become the scheme's colours, once per scheme, and the
    // unbound file never ships.
    for source in outputs.iter().filter(|p| diagram(p) && !is_overlay(p)) {
        let path = output_dir.join(source);
        let text = std::fs::read_to_string(&path)?;
        let palette = palette.ok_or_else(|| {
            anyhow!(
                "{} routes a diagram to {} but carries no `x0k:palette` to bind it with",
                rel.display(),
                source.display()
            )
        })?;
        let stem = source.file_stem().and_then(|s| s.to_str()).unwrap_or_default();
        for (scheme, roles) in [("light", &palette.light), ("dark", &palette.dark)] {
            let bound = bind_diagram(&text, roles).with_context(|| {
                format!("binding {} for the {scheme} scheme", source.display())
            })?;
            std::fs::write(output_dir.join(source.with_file_name(format!("{stem}-{scheme}.svg"))), bound)?;
        }
        std::fs::remove_file(&path)?;
        tracing::info!(path = %source.display(), "region_repo.diagram.bound");
    }
    tracing::info!(source = %rel.display(), "region_repo.readme.tangled");
    Ok(outputs.into_iter().filter(|p| !is_overlay(p) && root_markdown(p)).collect())
}

/// Bind a diagram's `{{role}}` references to one scheme of the palette.
/// Only the icon profile's four roles exist; any other name refuses.
fn bind_diagram(text: &str, roles: &RoleBinding) -> Result<String> {
    let mut out = String::with_capacity(text.len());
    let mut rest = text;
    while let Some(start) = rest.find("{{") {
        out.push_str(&rest[..start]);
        let after = &rest[start + 2..];
        let Some(end) = after.find("}}") else {
            bail!("an unclosed `{{{{` role reference");
        };
        let name = after[..end].trim();
        let value = match name {
            "ink" => &roles.ink,
            "line" => &roles.line,
            "paper" => &roles.paper,
            "accent" => &roles.accent,
            other => bail!(
                "`{{{{{other}}}}}` is not one of the palette's roles (ink, line, paper, accent)"
            ),
        };
        out.push_str(value);
        rest = &after[end + 2..];
    }
    out.push_str(rest);
    Ok(out)
}
```

The CI contract is two forge-agnostic scripts: `tools/ci` builds, tests,
lints, documents, re-tangles — with the bundle's own freshly built
`x0k-tangle` when the bundle carries it, with the released one otherwise
([§ "The CI plan"](#the-ci-plan)) — and fails on any change to the tree;
`tools/x0k-guard-generated` refuses commits that edit an `@generated`
file over a range. The GitHub workflow files only call those scripts,
which is why they are optional.

Beside them the projection pins a toolchain when the publication has
one to pin ([§ "The publication's build policy"](#the-publications-build-policy)),
in `rust-toolchain.toml` rather than a workflow step. A workflow step would pin only the one
forge whose wrappers are optional, and the contract is that any runner
calls `tools/ci`; a `rust-toolchain.toml` pins every runner *and* the
contributor running the same script locally, which is the point — the
projection's green is reproducible or it is decoration. The cost is that
a contributor with rustup fetches that version; the alternative is a
tree whose CI result depends on the month `ubuntu-latest` was imaged.

The pin is the ceiling and says nothing about the floor. The floor is
`rust-version` in the workspace manifest, and the thing that makes it
true rather than aspirational is the clippy step below: clippy's
`incompatible_msrv` fails the build on any item stable later than the
declared floor. That pairing is the whole of the MSRV claim — a pinned
modern toolchain proves the code compiles *at all*, and only the lint
proves it compiles for the oldest reader the manifest invites.

The two checks a publication can ask for are part of the same scripts,
present exactly when it asks. A publication that pins Git revisions
gets `tools/check-git-pins`, which refuses a lockfile resolving any Git
source but those revisions — `cargo deny` matches a Git URL, never a
commit — and `tools/ci` runs it first. A publication that tangles a
`deny.toml` gets the `cargo deny` step in `tools/ci` and the
`supply-chain` job, on a weekly timer, in the workflow; one that does
not gets neither, rather than a `cargo deny` run against a policy
nobody wrote, whose defaults would refuse every licence in the graph.

### The CI plan

Not every projection is a Cargo workspace, and not every one carries the
tangler. `tools/ci` is therefore assembled from what this projection
holds, and the [`CiPlan`] below is that inventory. The Cargo steps run
when a crate ships, and the toolchain file is written only then — a
repository of reports has no toolchain to pin. The tangler is built from
source when the projection ships `x0k-tangle` itself, which is the
bootstrap circle the opening of this chapter describes; anywhere else
`cargo run -p x0k-tangle` names a package the repository does not
contain, so CI installs the **released** tangler instead, pinned to the
version that made the projection — the one whose output the committed
tree is — through the release's own installer, which refuses an archive
whose SHA-256 the release's `SHA256SUMS` does not list. It lands under
`target/`, which the repository ignores, so installing it is not drift.
`FOLIO_VERSION` in the environment moves the pin and `X0K_TANGLE` names a
tangler already installed; either is the runner's explicit act.

The pin is this crate's own version, `env!("CARGO_PKG_VERSION")` as
`x0k-tangle` was compiled, and nothing else: not a constant, not the
version of the binary that linked this library. The installer fetches by
*release* number, so the pin is right exactly when `x0k-tangle` carries
the number of the release its binary ships in, and that is the release
rule: cutting a release sets `x0k-tangle`'s version to the release's
number, whether or not its own surface moved, and nothing in this chapter
changes. A projection made by an unreleased build pins a release that
does not exist yet, which is the one honest answer — its output is what
that release will produce.

The re-tangle names the corpus's implementation root, as it always has,
when every tangled chapter lives under it; a chapter filed elsewhere is
named by its path, and a projection with nothing to tangle and no crate
skips the step. Last, a projection that carries what only
`x0k-tangle check` can see — a vocabulary of the collection's own, or a
`from=` mirror of a source file — runs `check` over the whole tree, with
the shipped modules named, so a header in a term no module declares or
a mirror that no longer shows its source fails CI. A projection that
carries neither runs no `check` step, which keeps the script every
earlier projection committed unchanged.

<a name="chunk-ci-plan"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#ci-plan`</sub>

```rust {#ci-plan}
/// What `tools/ci` has to do for this projection — assembled from what it
/// ships, so a projection that is not a Cargo workspace, or does not carry
/// the tangler, gets steps that can run in it.
struct CiPlan {
    /// A crate ships: build, test, lint and document it, and pin its
    /// toolchain when the publication has one to pin.
    cargo: bool,
    /// The projection ships `x0k-tangle`: CI builds it from source. `None`
    /// means it installs this released version instead.
    installed_tangler: Option<&'static str>,
    /// What the re-tangle names, as shell words; `None` skips it.
    tangle: Option<String>,
    /// `x0k-tangle check`'s options when CI runs it; `None` when the
    /// projection carries nothing only `check` can see.
    check: Option<String>,
}

/// The crate whose source, when a publication ships it, is the tangler CI
/// runs.
const TANGLER_CRATE: &str = "x0k-tangle";

impl CiPlan {
    fn of(
        cargo: bool,
        published: &BTreeSet<String>,
        literate: &[LiterateDoc],
        layout: &CorpusLayout,
        vocabulary_dir: Option<&str>,
        mirrors: bool,
    ) -> CiPlan {
        let root = layout.implementation_root();
        let tangled: Vec<&Path> = literate.iter().filter(|d| d.tangled).map(|d| d.rel.as_path()).collect();
        let tangle = if tangled.iter().all(|p| p.starts_with(root)) {
            // The step every Cargo projection has always run.
            (cargo || !tangled.is_empty()).then(|| sh_word(&root.display().to_string()))
        } else {
            Some(tangled.iter().map(|p| sh_word(&p.display().to_string())).collect::<Vec<_>>().join(" "))
        };
        let check = match vocabulary_dir {
            Some(dir) => Some(format!("--vocabulary {} ", sh_word(dir))),
            None => mirrors.then(String::new),
        };
        CiPlan {
            cargo,
            installed_tangler: (!published.contains(TANGLER_CRATE)).then_some(env!("CARGO_PKG_VERSION")),
            tangle,
            check,
        }
    }
}

/// `word` as one POSIX shell word: as it is when it is plainly a path,
/// single-quoted otherwise.
fn sh_word(word: &str) -> String {
    if !word.is_empty() && word.chars().all(|c| c.is_ascii_alphanumeric() || "._/-+".contains(c)) {
        word.to_string()
    } else {
        format!("'{}'", word.replace('\'', r"'\''"))
    }
}
```

<a name="chunk-emit-ci-and-guard"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#emit-ci-and-guard`</sub>

```rust {#emit-ci-and-guard}
fn emit_ci_and_guard(
    output_dir: &Path,
    emit_github: bool,
    plan: &CiPlan,
    policy: &BuildPolicy,
) -> Result<()> {
    // The CI contract is two forge-agnostic scripts any runner calls:
    // `tools/ci` (build + test + clippy + doc + re-tangle-and-diff) and
    // `tools/x0k-guard-generated` (refuse hand-edits to @generated files over
    // a commit range). Forge workflow files are thin wrappers over these.
    // A toolchain file, when the publication has one and ships a crate for
    // it to build, pins what all of them run on.
    match &policy.toolchain {
        _ if !plan.cargo => {}
        Toolchain::Stated(channel) => std::fs::write(
            output_dir.join("rust-toolchain.toml"),
            TOOLCHAIN_FILE.replace("{channel}", channel),
        )?,
        Toolchain::Workspace { file, text } => std::fs::write(output_dir.join(file), text)?,
        Toolchain::Unpinned => {}
    }
    let tools = output_dir.join("tools");
    std::fs::create_dir_all(&tools)?;
    if !policy.git_pins.is_empty() {
        std::fs::write(tools.join("check-git-pins"), git_pin_check(&policy.git_pins))?;
    }
    // A MkDocs site's hook, not a step of any gate. The tangled file's
    // `@generated` line names this document's corpus path, so it comes off,
    // as no other script under `tools/` carries one.
    let hook = match MKDOCS_HOOK.split_once('\n') {
        Some((first, rest)) if first.contains("@generated by x0k-tangle") => rest,
        _ => MKDOCS_HOOK,
    };
    std::fs::write(tools.join("mkdocs_folio.py"), hook)?;
    let mut mode_755 = vec![tools.join("x0k-guard-generated"), tools.join("ci")];
    std::fs::write(&mode_755[0], GUARD_SCRIPT)?;
    // The chapters are written at their corpus-relative paths, so the
    // directory the re-tangle walks is the corpus's, not a constant.
    std::fs::write(&mode_755[1], ci_script(plan, policy))?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        for path in mode_755.drain(..) {
            let mut perm = std::fs::metadata(&path)?.permissions();
            perm.set_mode(0o755);
            std::fs::set_permissions(&path, perm)?;
        }
    }
    if emit_github {
        let wf_dir = output_dir.join(".github/workflows");
        std::fs::create_dir_all(&wf_dir)?;
        std::fs::write(wf_dir.join("ci.yml"), ci_workflow(policy))?;
        std::fs::write(wf_dir.join("guard-generated.yml"), GUARD_WORKFLOW)?;
    }
    Ok(())
}

/// `tools/ci`, with the steps `plan` says this projection needs and the
/// checks the publication's policy asks for: the Git pin check when it pins
/// a revision, `cargo deny` when it states a supply-chain policy.
fn ci_script(plan: &CiPlan, policy: &BuildPolicy) -> String {
    let tangler = match plan.installed_tangler {
        None => "cargo run --locked -q -p x0k-tangle --bin x0k-tangle --".to_string(),
        Some(_) => "\"$tangler\"".to_string(),
    };
    let needs_tangler = plan.tangle.is_some() || plan.check.is_some();
    let mut script = String::from(CI_SHEBANG);
    script.push_str(if plan.cargo { CI_PURPOSE_CARGO } else { CI_PURPOSE_DOCUMENTS });
    script.push_str("set -eu\n");
    if !policy.git_pins.is_empty() {
        script.push_str(CI_GIT_PIN_STEP);
    }
    if plan.cargo {
        script.push_str(CI_CARGO_STEPS);
    }
    if policy.supply_chain {
        script.push_str(CI_SUPPLY_CHAIN_STEP);
    }
    if let (Some(version), true) = (plan.installed_tangler, needs_tangler) {
        script.push_str(&CI_INSTALL_TANGLER.replace("{version}", version));
    }
    if let Some(paths) = &plan.tangle {
        script.push_str(match plan.installed_tangler {
            None => CI_RETANGLE_FROM_SOURCE,
            Some(_) => CI_RETANGLE,
        });
        script.push_str(&format!("{tangler} tangle {paths} --workspace .\n"));
    }
    if let Some(options) = &plan.check {
        script.push_str(CI_CHECK);
        script.push_str(&format!("{tangler} check {options}--workspace . .\n"));
    }
    script.push_str(CI_CLEAN_TREE);
    script
}

/// The CI workflow, with the supply-chain job and its timer when the
/// publication states a supply-chain policy.
fn ci_workflow(policy: &BuildPolicy) -> String {
    let (schedule, job) = if policy.supply_chain {
        (CI_WORKFLOW_SCHEDULE, CI_WORKFLOW_SUPPLY_CHAIN_JOB)
    } else {
        ("", "")
    };
    CI_WORKFLOW.replace("{schedule}", schedule).replace("{supply_chain_job}", job)
}

/// `tools/check-git-pins` for `pins`: every Git `source` in `Cargo.lock`
/// must be one of them, exactly.
fn git_pin_check(pins: &[GitPin]) -> String {
    let allowed: Vec<String> = pins.iter().map(GitPin::lock_source).collect();
    // One pin compares whole; several are looked up in the space-separated list.
    let unpinned = if allowed.len() == 1 {
        "source != allowed"
    } else {
        "index(\" \" allowed \" \", \" \" source \" \") == 0"
    };
    GIT_PIN_CHECK.replace("{allowed}", &allowed.join(" ")).replace("{unpinned}", unpinned)
}
```

`PROVENANCE.json` (schema `x0k.provenance/v1`) records everything the
receiver needs and everything the relicense act should leave behind:
the publication URI, both corpus revisions, the path map, the overlay,
the crate list, the publish-excluded crates and documents, the literate
documents that back the generated code, the vocabulary modules shipped with the
version stamped into them and where that version came from, the
license applied, where that decision came from, what each crate
declared in the source tree it was projected from, and the outcome of
every proof test the README's status marks rest on. The three list
fields are what the old templated README computed and restated; the
authored README points at them instead.

<a name="chunk-emit-provenance"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#emit-provenance`</sub>

```rust {#emit-provenance}
fn emit_provenance(
    output_dir: &Path,
    publication_uri: &str,
    path_map: &BTreeMap<String, String>,
    report: &RepoProjectReport,
    license: &str,
    license_source: LicenseSource,
    source_licenses: &BTreeMap<String, String>,
) -> Result<()> {
    let mut prov = serde_json::json!({
        "schema": "x0k.provenance/v1",
        "publication_uri": publication_uri,
        "corpus_rev": report.corpus_rev,
        // The immutable companion of `corpus_rev`: a change id can be
        // amended, a commit id cannot, and the receiver's reference
        // projection is reproduced from this one.
        "corpus_commit": report.corpus_commit,
        "path_map": path_map,
        "link_rewrites": [],
        // The facts a templated README used to restate, kept where the
        // authored README can point at them: what the bundle carries,
        // what the publishing flags hold back, which documents back the
        // generated code.
        "crates": report.crates,
        "excluded": report.excluded,
        // Documents held back by `excludes`. Recorded beside the excluded
        // crates for the same reason: a reader comparing this record to the
        // tree should find every absence accounted for, and the receiver
        // needs to know a missing document was a decision, not a gap.
        "excluded_docs": report.excluded_docs,
        "literate_docs": report
            .literate_docs
            .iter()
            .map(|p| p.to_string_lossy().to_string())
            .collect::<Vec<_>>(),
        // Deliberate divergence: paths the public side owns. The projector
        // preserves them as found; a receiver does not flow them back.
        "overlay": report.overlay,
        // `@generated` files that arrived with a vendored crate but whose
        // source document is outside this projection's literate set.
        "dropped_generated": report.dropped_generated,
        "severed": report.severed,
        // Documents the publication named (reference → projected path).
        // A section's reference carries the `#anchor` that cut it, so a
        // receiver can route an edit back to the heading it came from.
        "documents": report.documents,
        // The vocabulary modules shipped, the directory they were written
        // to (which depends on whether the vocabulary crate is published —
        // `modules_rel_dir`), the version stamped into their
        // `owl:versionIRI`, and where that version came from
        // (`entry-point-crate` or `corpus-rev`).
        "modules": report.modules,
        "modules_dir": report.modules_dir,
        "module_version": report.module_version.as_ref().map(|(v, _)| v.as_str()),
        "module_version_source": report.module_version.as_ref().map(|(_, s)| s.as_str()),
        // The proofs the README's status marks rest on: every test the
        // published affordances name, by id, and what it did in this
        // projection. `proofs_run` is false when the caller skipped them,
        // in which case no row could have read `proven`.
        "proofs": report
            .proofs
            .iter()
            .map(|(id, outcome)| (id.as_str(), outcome.as_str()))
            .collect::<BTreeMap<_, _>>(),
        "proofs_run": report.proofs_run,
        // The prebuilt lane, when the publication declares one. A repository
        // carrying an npm wrapper is making a promise about a URL — that a
        // release exists at this tag, with these assets — and the record
        // should say which promise, so a receiver can check it was kept.
        "prebuilt": report.prebuilt.as_ref().map(|p| serde_json::json!({
            "version": p.version,
            "tag": p.tag,
            "targets": p.targets,
            "commands": p.commands,
            "npm_package": p.npm_package,
            "installer": p.installer,
        })),
        // The relicense act, recorded: what this projection is released
        // under, where that decision came from, and what each crate declared
        // in the source tree it was projected from. The last one needs its
        // own note: read bare, a map of `LicenseRef-Proprietary` beside a
        // LICENSE-MIT and four MIT manifests reads as a contradiction about
        // this repository's terms, when what it records is the *before* side
        // of a relicense.
        "license_applied": license,
        "license_source": match license_source {
            LicenseSource::PublicationDoc => "publication-doc",
            LicenseSource::Override => "cli-override",
        },
        "relicensed_from": {
            "note": "What each crate's manifest declared in the private source \
tree this projection was taken from. Historical record of the relicense act, \
not this repository's terms: those are `license_applied` above and the \
LICENSE-* files beside this record.",
            "declared": source_licenses,
        },
    });
    // What only a projection beyond the Cargo case carries is recorded only
    // when it carries it, so every earlier record reads as it did: the
    // collection's own vocabulary and where it went, and the mirrored
    // sources — projected path → collection path, the shape `path_map` has,
    // so a receiver routes an edit to one back where it came from.
    if !report.vocabulary.is_empty() {
        prov["vocabulary"] = serde_json::json!(report.vocabulary);
        prov["vocabulary_dir"] = serde_json::json!(report.vocabulary_dir);
    }
    // The carried files are sources in the same sense — hand-written, routed
    // back by path — so they join the mirrored ones in the one map.
    let sources: BTreeMap<String, String> = report
        .sources
        .iter()
        .map(|s| (s.clone(), s.clone()))
        .chain(report.carried.iter().map(|(projected, source)| (projected.clone(), source.clone())))
        .collect();
    if !sources.is_empty() {
        prov["sources"] = serde_json::json!(sources);
    }
    std::fs::write(
        output_dir.join("PROVENANCE.json"),
        serde_json::to_string_pretty(&prov)?,
    )?;
    Ok(())
}
```

## The prebuilt lane

Everything above makes a repository a reader can *build*. That is not the
same as one a reader can *install*, and the gap is not academic: a
projection of this publication is a 250 KB repository whose lockfile
resolves 355 packages, whose debug build is a 114 MB binary in a 638 MB
`target/`, and whose tree-sitter grammars want a C compiler. A
maintainer will pay that once. A drive-by contributor fixing a comment
will not pay it at all, and the projected `tools/x0k-guard-generated`
is what turns their one-line web edit into a re-tangle they cannot run
— so the repository's own contribution rule is the thing the toolchain
cost blocks. The design's answer to "buildable with ordinary tools" has
already been sharpened once, from `cargo build` to "on an ordinary
distribution path" (`x0k:design/publish-a-region-as-a-repository`, the
2026-09-03 packaging amendment); this section is the same sharpening
one step further out, for a consumer whose ordinary tools are not
Cargo's.

The lane is small and it is **opt-in**. A publication that says nothing
gets exactly the tree it got before — no workflow, no wrapper, not a
byte different. A publication that declares `x0k:prebuilt` gets the first
of these, and each of the other two when it names it:

1. A **release script and workflow**: `tools/release-artifacts`, which
   builds the publication's entry-point binaries for one target triple
   and packages them with a checksum, and a `.github/workflows/release.yml`
   that calls it once per declared target on a runner that builds that
   target natively, attests the assets with SLSA build provenance, and
   attaches them to the tag's release. This alone is what lets a
   consumer `curl` a binary in their own CI and check it with
   `gh attestation verify`. The same release carries [the source
   closure](#the-source-closure) — the tree and every crate it
   resolves, in one attested tarball — so it can be rebuilt with no
   network at all.
2. An **npm wrapper**, when the declaration names one: a `npm/` package
   whose `postinstall` resolves this machine's platform to one of those
   assets, fetches it, checks it against a digest pinned into the
   package at publish time and against the build provenance, and unpacks
   it — so `npx <package>` runs the tool with no Rust anywhere. The
   pattern is the one the JavaScript ecosystem already accepts from
   esbuild, swc, biome and `@parcel/watcher`; nothing here is novel
   except that it refuses rather than installs what it cannot verify.
3. A **shell installer**, when the declaration names one: an
   `install.sh` at the repository root, which the release workflow
   attaches to the release beside the archives, so that
   `releases/latest/download/install.sh` is always the script that
   belongs to the binaries it installs. It is the postinstall's logic
   in POSIX `sh` — platform to asset, fetch, `SHA256SUMS`, build
   provenance where `gh` can check it, refuse on any mismatch — for a
   reader with neither Rust nor Node. [The installer](#the-installer)
   below is its whole text and argument.

None is a build dependency. `tools/ci` is untouched by this section —
a clone with no `node` goes green exactly as before — and the wrapper's
own checks live in a separate `tools/ci-npm` that skips itself when
`node` is absent. We are adding a lane, not a rung.

### What makes an installed binary trustworthy

The ordinary criticism of the postinstall pattern is exact and it
applies to us: a script that downloads a binary and runs it has moved
the trust boundary from "code a reader reviewed" to "whatever answered
that URL". So the lane's verification is the part of it worth arguing
about, and it has three layers, each closing a hole the one below it
leaves open.

**The digest, pinned in the package.** Every asset's SHA-256 is written
into `npm/package.json` before the wrapper is published — not fetched
alongside the asset it vouches for. A checksum served from the same
release as the artifact catches a truncated download and nothing else;
a digest that travels inside the npm tarball is a claim made at publish
time, by a different act, on a different host, and covered by npm's own
provenance attestation over that tarball. The postinstall **fails
closed** on a mismatch: it refuses, says which digest it wanted and
which it got, and installs nothing. There is no fallback to running the
bytes anyway. When no digest is pinned — a wrapper packed by hand from
a clone, never one the release workflow published — the postinstall
falls back to the release's `SHA256SUMS` and says out loud that it is
doing so, because that is a weaker claim and a consumer should be able
to see which one they got.

**The build attestation.** The release workflow emits SLSA build
provenance (`actions/attest-build-provenance`), which ties every asset
to the workflow file, the commit and the runner that produced it, and
is verifiable with `gh attestation verify <file> --repo <owner>/<repo>`
against a public transparency log. There is no key for us to hold or
lose. The wrapper runs that verification when `gh` is on the consumer's
PATH and **fails closed on a failed verification**; where `gh` is
absent it says so and prints the command. `<PREFIX>_ATTESTATION` is the
one dial: `check` (the default), `require` — an absent verifier is
fatal too, which is the setting a CI that cares should use — and `skip`,
for a machine that cannot reach the transparency log, which prints a
warning naming exactly what was not checked. The dial never touches the
digest. Verifying a Sigstore bundle inside the wrapper would mean a
dependency tree in a package whose whole value is having none, and a
hand-rolled verifier is worse than an honest boundary.

One measured consequence, because it will bite somebody: `gh
attestation verify` exits non-zero both when an asset is *not* attested
and when the CLI cannot reach or authenticate to the API, and the exit
code does not distinguish them. We treat both as fatal — that is what
fail-closed means — and the refusal says so, and names the command to
run by hand before reaching for `skip`. Proven against a real
unattested artifact: `gh` returned `HTTP 404 … /attestations/sha256:…`
and the install refused with an empty `vendor/`.

**And nothing here publishes.** The projector emits the machinery;
cutting a release is an act performed by the projected repository's own
CI, on a tag, under the maintainer's account.

The layer this lane does *not* provide is author-keyed trust that
survives the forge — a release signed by a key a consumer already
vouches for, independent of who controls the GitHub account. That is
`x0k:architecture/distribution-channels`, it addresses x0k profiles
rather than `npm install`, and it is not what a JavaScript maintainer's
CI can check today.

### What a publication declares

The declaration is one header statement, an `rdf:JSON` literal.
`targets` is the whole of the first lane; the nested `npm` object is the
second, and its absence is how a publication takes the release binaries
without the wrapper. The nested `installer` object is the third,
independent of the second — a publication may declare either, both, or
neither.

```turtle
    x0k:prebuilt '''{"targets": ["x86_64-unknown-linux-musl", "aarch64-apple-darwin"],
        "npm": {"package": "@0k/folio", "bin": {"folio": "x0k-tangle"}},
        "installer": {"envPrefix": "FOLIO"}}'''^^rdf:JSON ;
```

Everything else is derived from what the publication already says.
The version is the `entryPoint` crate's manifest version — the same
choice the shipped vocabulary modules' `owl:versionIRI` already makes,
for the same reason: a bundle's consumer already tracks that number.
The release URL is built from `x0k:repository`. The asset base name is the
publication's own slug. The binaries are the `[[bin]]` targets the
`entryPoint` crates declare, so a publication cannot ship a wrapper
around a binary it does not publish. `bin` exists only to *name* those
binaries for the command line, which matters for one npm rule: `npx
@0k/folio` runs the bin whose name matches the package's unscoped name,
so a package called `folio` wrapping a binary called `x0k-tangle` needs
somebody to say so.

<a name="chunk-prebuilt-decl"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-decl`</sub>

```rust {#prebuilt-decl}
/// A target triple a publication releases binaries for, with everything the
/// two consumers of that choice need: the `(process.platform, process.arch)`
/// pair a Node install resolves through, the archive shape, and a runner that
/// builds the triple natively.
#[derive(Debug, Clone, Copy)]
struct PrebuiltTarget {
    triple: &'static str,
    node_platform: &'static str,
    node_arch: &'static str,
    /// `.zip` on Windows because that is what a Windows user's tooling opens.
    /// The postinstall unpacks both with `tar`, which is bsdtar on Windows and
    /// macOS and reads zip archives, so the wrapper needs no unzip dependency.
    archive: &'static str,
    exe: &'static str,
    runner: &'static str,
    /// A shell line the runner needs before `cargo build` reaches this triple;
    /// empty when it needs none.
    setup: &'static str,
}
```

The table is deliberately a closed set. A triple outside it refuses the
projection instead of being guessed at, because every entry carries two
claims the projector cannot derive from a triple's spelling — which
runner builds it without a cross-linker, and which `process.platform` /
`process.arch` pair a consumer arrives with. Adding a triple is adding a
row here, under review, not a field in a publication document.

<a name="chunk-prebuilt-table"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-table`</sub>

```rust {#prebuilt-table}
/// Every triple this projector knows how to release for. Each row is a runner
/// that builds the triple *natively* — no cross-linker, no `cross` — and a
/// Node platform pair the postinstall resolves from.
const PREBUILT_TARGETS: &[PrebuiltTarget] = &[
    PrebuiltTarget { triple: "x86_64-unknown-linux-musl", node_platform: "linux",
        node_arch: "x64", archive: ".tar.gz", exe: "", runner: "ubuntu-latest",
        setup: "sudo apt-get update && sudo apt-get install -y musl-tools" },
    PrebuiltTarget { triple: "x86_64-unknown-linux-gnu", node_platform: "linux",
        node_arch: "x64", archive: ".tar.gz", exe: "", runner: "ubuntu-latest", setup: "" },
    PrebuiltTarget { triple: "aarch64-unknown-linux-musl", node_platform: "linux",
        node_arch: "arm64", archive: ".tar.gz", exe: "", runner: "ubuntu-24.04-arm",
        setup: "sudo apt-get update && sudo apt-get install -y musl-tools" },
    PrebuiltTarget { triple: "aarch64-unknown-linux-gnu", node_platform: "linux",
        node_arch: "arm64", archive: ".tar.gz", exe: "", runner: "ubuntu-24.04-arm", setup: "" },
    // GitHub retires macOS runner labels on a schedule: `macos-13` was gone
    // when v0.1.1's release ran (2026-09-23) and the job queued forever;
    // `macos-14` is deprecated. `macos-15-intel` is the Intel runner that
    // remains, and `macos-15` its Apple-silicon sibling.
    PrebuiltTarget { triple: "x86_64-apple-darwin", node_platform: "darwin",
        node_arch: "x64", archive: ".tar.gz", exe: "", runner: "macos-15-intel", setup: "" },
    PrebuiltTarget { triple: "aarch64-apple-darwin", node_platform: "darwin",
        node_arch: "arm64", archive: ".tar.gz", exe: "", runner: "macos-15", setup: "" },
    PrebuiltTarget { triple: "x86_64-pc-windows-msvc", node_platform: "win32",
        node_arch: "x64", archive: ".zip", exe: ".exe", runner: "windows-latest", setup: "" },
    PrebuiltTarget { triple: "aarch64-pc-windows-msvc", node_platform: "win32",
        node_arch: "arm64", archive: ".zip", exe: ".exe", runner: "windows-11-arm", setup: "" },
];
```

The declaration reads as its own type, with unknown fields refused —
a misspelled key in a distribution declaration is the kind of mistake
whose symptom is a release nobody can install.

<a name="chunk-prebuilt-header-types"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-header-types`</sub>

```rust {#prebuilt-header-types}
/// The header's `x0k:prebuilt` structure, as declared.
#[derive(Debug, Clone, Deserialize)]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
struct PrebuiltDecl {
    /// Target triples, each a row of [`PREBUILT_TARGETS`].
    targets: Vec<String>,
    /// The tag a release is cut at is `{tag_prefix}{version}`; `v` by default.
    #[serde(default)]
    tag_prefix: Option<String>,
    #[serde(default)]
    npm: Option<NpmDecl>,
    #[serde(default)]
    installer: Option<InstallerDecl>,
}

/// The `installer` member: an `install.sh` the release carries. Its one
/// field names the script's environment variables — `<envPrefix>_VERSION`,
/// `<envPrefix>_INSTALL_DIR` and the rest — and defaults to the asset name,
/// upper-cased, because a reader who has two such installers needs two names.
#[derive(Debug, Clone, Default, Deserialize)]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
struct InstallerDecl {
    #[serde(default)]
    env_prefix: Option<String>,
}

/// The `npm` member: the wrapper package, and the command names it links.
#[derive(Debug, Clone, Deserialize)]
#[serde(deny_unknown_fields, rename_all = "camelCase")]
struct NpmDecl {
    package: String,
    /// `npm publish --access <this>`; `public`, which is the only value that
    /// makes sense for a publication, unless a scoped private package says so.
    #[serde(default)]
    access: Option<String>,
    /// Command name → the binary it runs. Empty means one command per
    /// entry-point binary, named after the binary.
    #[serde(default)]
    bin: BTreeMap<String, String>,
}
```

What the projection *did* is the report's business, and the receiver's:
a repository that carries a wrapper is making a promise about a URL, and
`PROVENANCE.json` should say which one.

<a name="chunk-prebuilt-summary"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-summary`</sub>

```rust {#prebuilt-summary}
/// The prebuilt distribution a projection emitted, for the report and the
/// provenance. `None` when the publication declares none.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PrebuiltSummary {
    /// The entry-point crate's version — what the wrapper publishes as and
    /// what the release tag names.
    pub version: String,
    /// The tag a release must be cut at for the wrapper's URLs to resolve.
    pub tag: String,
    /// Target triples, in declaration order.
    pub targets: Vec<String>,
    /// Command name → the binary it runs.
    pub commands: BTreeMap<String, String>,
    /// The npm package the wrapper publishes as, when one is declared.
    pub npm_package: Option<String>,
    /// The installer's asset name (`install.sh`), when one is declared.
    pub installer: Option<String>,
}
```

### Resolving the declaration

Resolution is where every refusal lives, and it runs before a byte is
written — with the other guards, not with the emitters. Six things can
be wrong, and each one is a release that would fail at a consumer's
`npm install` rather than at ours: an unknown triple; two triples that
land on the same Node platform, so no rule could pick between them; no
`entryPoint`, hence no version to tag; a command naming a binary no
published crate builds; a wrapper with no `x0k:repository` to build a URL
from; and a `x0k:repository` that is not a GitHub project, whose release
URL shape we would be inventing. The installer adds two of its own: an
installer over targets that are all Windows, which `sh` cannot reach, and
an `envPrefix` that is not a portable variable name.

The call sits with the guards, not with the emitters, so a declaration
that cannot produce an installable release refuses before the output
directory exists.

<a name="chunk-resolve-prebuilt"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-prebuilt`</sub>

```rust {#resolve-prebuilt}
let prebuilt = resolve_prebuilt(&env, &entry_points, &packages, &versions, &crates_io)?;
report.prebuilt = prebuilt.as_ref().map(PrebuiltPlan::summary);
```

<a name="chunk-resolve-prebuilt-fn"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-prebuilt-fn` · assembles [resolve-prebuilt-binaries](#chunk-resolve-prebuilt-binaries) · [resolve-prebuilt-npm](#chunk-resolve-prebuilt-npm) · [resolve-prebuilt-installer](#chunk-resolve-prebuilt-installer)</sub>

```rust {#resolve-prebuilt-fn}
/// Read and check the publication's `x0k:prebuilt` declaration. `Ok(None)` when
/// it carries none — the projection is then byte-identical to one from a
/// projector that had never heard of this lane.
fn resolve_prebuilt(
    env: &Colophon,
    entry: &Members,
    packages: &SourcePackages,
    versions: &BTreeMap<String, String>,
    crates_io: &CratesIoMeta,
) -> Result<Option<PrebuiltPlan>> {
    let Some(decl) = header_json::<PrebuiltDecl>(env, "x0k:prebuilt")? else {
        return Ok(None);
    };
    if decl.targets.is_empty() {
        bail!("`x0k:prebuilt` declares no `targets` — name at least one target triple");
    }
    let mut targets: Vec<&'static PrebuiltTarget> = Vec::new();
    let mut seen: BTreeMap<String, &str> = BTreeMap::new();
    for triple in &decl.targets {
        let target = PREBUILT_TARGETS
            .iter()
            .find(|t| t.triple == triple)
            .ok_or_else(|| {
                anyhow!(
                    "`x0k:prebuilt` names target `{triple}`, which this projector has no \
                     release row for — known targets: {}",
                    PREBUILT_TARGETS.iter().map(|t| t.triple).collect::<Vec<_>>().join(", ")
                )
            })?;
        let key = format!("{}-{}", target.node_platform, target.node_arch);
        if let Some(other) = seen.insert(key.clone(), target.triple) {
            bail!(
                "`x0k:prebuilt` names both `{other}` and `{triple}`, which a consumer on \
                 {key} cannot choose between — name one per platform"
            );
        }
        targets.push(target);
    }
    <<resolve-prebuilt-binaries>>
    <<resolve-prebuilt-npm>>
    <<resolve-prebuilt-installer>>
    Ok(Some(PrebuiltPlan {
        tag_prefix,
        version,
        tag,
        targets,
        asset_prefix,
        entry_crate,
        commands,
        binary_crates,
        npm,
        installer,
    }))
}
```

The binaries come from the entry point, which is also where the version
comes from — one edge answering both questions, because they are the
same question: *what does a consumer of this publication run, and which
number names it?*

<a name="chunk-resolve-prebuilt-binaries"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-prebuilt-binaries`</sub>

```rust {#resolve-prebuilt-binaries}
let entry_crate = entry.crates.first().cloned().ok_or_else(|| {
    anyhow!(
        "`x0k:prebuilt` needs an `entryPoint` crate: its manifest `version` is what the \
         release is tagged with and what the wrapper publishes as"
    )
})?;
let version = versions.get(&entry_crate).cloned().ok_or_else(|| {
    anyhow!("`entryPoint` crate `{entry_crate}` has no manifest `version` to release at")
})?;
let tag_prefix = decl.tag_prefix.clone().unwrap_or_else(|| "v".to_string());
let tag = format!("{tag_prefix}{version}");
// Binary → the crate that builds it, for the release script's `-p`. Every
// entry-point crate contributes its binaries; a publication that names two
// entry points releases both, which is what x0k-folio's tangler and CLI are.
let mut binary_crates: BTreeMap<String, String> = BTreeMap::new();
for name in &entry.crates {
    for bin in crate_binaries(packages, name)? {
        binary_crates.insert(bin, name.clone());
    }
}
if binary_crates.is_empty() {
    bail!(
        "no `entryPoint` crate of this publication declares a binary, so there is \
         nothing to release"
    );
}
// The asset base name is the publication's own slug — derived, so two
// publications of one corpus cannot collide by forgetting to differ.
let asset_prefix = env
    .id
    .rsplit('/')
    .next()
    .filter(|s| !s.is_empty())
    .unwrap_or("release")
    .to_string();
```

The wrapper's own resolution is one question with two halves: which
commands does npm link, and to what URL do they resolve. The first half
defaults to the binaries themselves, which is right for a package whose
name already matches a binary and wrong for `@0k/folio`; the second is
the publication's `x0k:repository`, which the manifests already carry, read as a GitHub
project because that is the only release-URL shape this lane emits.

<a name="chunk-resolve-prebuilt-npm"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-prebuilt-npm`</sub>

```rust {#resolve-prebuilt-npm}
let commands: BTreeMap<String, String> = match decl.npm.as_ref() {
    Some(n) if !n.bin.is_empty() => n.bin.clone(),
    _ => binary_crates.keys().map(|b| (b.clone(), b.clone())).collect(),
};
for (command, bin) in &commands {
    if !binary_crates.contains_key(bin) {
        bail!(
            "`x0k:prebuilt` maps command `{command}` to binary `{bin}`, which no \
             `entryPoint` crate of this publication builds (it builds: {})",
            binary_crates.keys().cloned().collect::<Vec<_>>().join(", ")
        );
    }
    if command.is_empty()
        || !command.chars().all(|c| c.is_ascii_alphanumeric() || matches!(c, '.' | '_' | '-'))
    {
        bail!("`x0k:prebuilt` command name `{command}` is not a plain command name");
    }
}
let npm = match decl.npm {
    None => None,
    Some(n) => {
        let project = github_project(
            crates_io,
            "`x0k:prebuilt` `npm` needs the publication's `x0k:repository` — the wrapper's \
             postinstall builds its download URL from it",
            "this wrapper",
        )?;
        Some(NpmPlan {
            env_prefix: env_var_prefix(&n.package),
            package: n.package,
            access: n.access.unwrap_or_else(|| "public".to_string()),
            release_base: format!("https://github.com/{project}/releases/download"),
            homepage: format!("https://github.com/{project}"),
            project,
        })
    }
};
```

The installer resolves the same URL from the same field, and its own
two questions besides: which of the declared targets a POSIX shell can
reach at all, and what its environment variables are called. A Windows
triple is released and simply not the script's — the script names the
release page to a Windows reader instead — but an installer over *only*
Windows targets would be a script that refuses every machine that can
run it, and that is refused here instead.

<a name="chunk-resolve-prebuilt-installer"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#resolve-prebuilt-installer`</sub>

```rust {#resolve-prebuilt-installer}
let installer = match decl.installer {
    None => None,
    Some(i) => {
        let project = github_project(
            crates_io,
            "`x0k:prebuilt` `installer` needs the publication's `x0k:repository` — install.sh \
             builds its download URL from it",
            "install.sh",
        )?;
        let targets: Vec<&'static str> = targets
            .iter()
            .filter(|t| t.archive == ".tar.gz")
            .map(|t| t.triple)
            .collect();
        if targets.is_empty() {
            bail!(
                "`x0k:prebuilt` `installer` needs a target a POSIX shell runs on — every declared \
                 target is Windows, and install.sh would refuse every machine that can run it"
            );
        }
        let env_prefix = i.env_prefix.unwrap_or_else(|| env_var_prefix(&asset_prefix));
        if env_prefix.is_empty()
            || env_prefix.starts_with(|c: char| c.is_ascii_digit())
            || !env_prefix.chars().all(|c| c.is_ascii_uppercase() || c.is_ascii_digit() || c == '_')
        {
            bail!(
                "`x0k:prebuilt` `installer` names envPrefix `{env_prefix}`, which is not a portable \
                 variable name (upper-case letters, digits and `_`, not starting with a digit)"
            );
        }
        Some(InstallerPlan {
            env_prefix,
            release_base: format!("https://github.com/{project}/releases"),
            project,
            targets,
        })
    }
};
```

Both lanes read `x0k:repository` as a GitHub project, so the reading is one
function; each passes the sentence that says what it needed the field
for.

<a name="chunk-github-project"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#github-project`</sub>

```rust {#github-project}
/// The publication's `x0k:repository` as `<owner>/<repo>`, refused with
/// `missing` when absent and when it is not a GitHub project — the only
/// release-URL shape the prebuilt lane builds.
fn github_project(crates_io: &CratesIoMeta, missing: &str, builder: &str) -> Result<String> {
    let repository = crates_io.repository.clone().ok_or_else(|| anyhow!("{missing}"))?;
    Ok(repository
        .trim_end_matches('/')
        .trim_end_matches(".git")
        .strip_prefix("https://github.com/")
        .filter(|p| p.split('/').filter(|s| !s.is_empty()).count() == 2)
        .ok_or_else(|| {
            anyhow!(
                "`repository: {repository}` is not a `https://github.com/<owner>/<repo>` \
                 project, and the release-asset URL shape {builder} builds is GitHub's"
            )
        })?
        .to_string())
}
```

The plan itself is the resolved answer, carried from the guards to the
emitters at the end of the run.

<a name="chunk-prebuilt-plan"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-plan`</sub>

```rust {#prebuilt-plan}
/// Everything the emitters need, resolved and checked.
struct PrebuiltPlan {
    tag_prefix: String,
    version: String,
    tag: String,
    targets: Vec<&'static PrebuiltTarget>,
    /// The asset base name: `<asset_prefix>-<triple><archive>`.
    asset_prefix: String,
    /// The crate whose manifest names the version and describes the wrapper.
    entry_crate: String,
    /// Command name → the binary it runs.
    commands: BTreeMap<String, String>,
    /// Binary → the crate that builds it.
    binary_crates: BTreeMap<String, String>,
    npm: Option<NpmPlan>,
    installer: Option<InstallerPlan>,
}

/// The shell installer's part of a plan.
struct InstallerPlan {
    /// `<owner>/<repo>` — what `gh attestation verify --repo` takes.
    project: String,
    /// `https://github.com/<owner>/<repo>/releases`: `latest/download/<asset>`
    /// and `download/<tag>/<asset>` both hang off it.
    release_base: String,
    /// The prefix of the script's environment variables.
    env_prefix: String,
    /// The declared targets a POSIX shell runs on, in declaration order.
    targets: Vec<&'static str>,
}

/// The npm wrapper half of a plan.
struct NpmPlan {
    package: String,
    access: String,
    /// `<owner>/<repo>` — what `gh attestation verify --repo` takes.
    project: String,
    release_base: String,
    homepage: String,
    /// The prefix of the wrapper's two escape-hatch environment variables,
    /// derived from the package's unscoped name.
    env_prefix: String,
}

impl PrebuiltPlan {
    fn summary(&self) -> PrebuiltSummary {
        PrebuiltSummary {
            version: self.version.clone(),
            tag: self.tag.clone(),
            targets: self.targets.iter().map(|t| t.triple.to_string()).collect(),
            commands: self.commands.clone(),
            npm_package: self.npm.as_ref().map(|n| n.package.clone()),
            installer: self.installer.as_ref().map(|_| INSTALLER_ASSET.to_string()),
        }
    }
}
```

Two small readers finish the resolution. Binaries are read from the
manifest the way Cargo reads them — the `[[bin]]` tables it declares,
and failing those the implicit `src/main.rs` named after the package —
so the wrapper links what a build actually produces. And the wrapper's
environment variables are named after its package, because a consumer
with two such wrappers installed needs two names.

<a name="chunk-crate-binaries"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#crate-binaries`</sub>

```rust {#crate-binaries}
/// The binaries a published crate builds: every `[[bin]]` it declares, and
/// failing those the implicit `src/main.rs` target named after the package.
fn crate_binaries(packages: &SourcePackages, name: &str) -> Result<Vec<String>> {
    let doc = packages.manifest(name)?;
    let mut out: Vec<String> = doc
        .get("bin")
        .and_then(|b| b.as_array_of_tables())
        .map(|bins| {
            bins.iter()
                .filter_map(|b| b.get("name").and_then(|v| v.as_str()).map(str::to_string))
                .collect()
        })
        .unwrap_or_default();
    if out.is_empty() && packages.root(name)?.join("src/main.rs").is_file() {
        out.push(name.to_string());
    }
    Ok(out)
}

/// `@0k/folio` → `FOLIO`, the prefix of `FOLIO_BINARY_DIR` and
/// `FOLIO_BINARY_MIRROR`. A leading digit is not a portable variable name, so
/// a package whose name starts with one is prefixed rather than refused.
fn env_var_prefix(package: &str) -> String {
    let unscoped = package.rsplit('/').next().unwrap_or(package);
    let mut out: String = unscoped
        .chars()
        .map(|c| if c.is_ascii_alphanumeric() { c.to_ascii_uppercase() } else { '_' })
        .collect();
    if out.chars().next().is_some_and(|c| c.is_ascii_digit()) {
        out.insert(0, 'X');
    }
    out
}
```

### Emitting the lane

The emitters run **after** the organized relayout, not with the rest of
the scaffolding. That is deliberate and it is about one file: the
wrapper carries the repository's own `README.md` as its npm page, and
the relayout rewrites every Markdown link it walks relative to a file's
new home. Emitting the copy after the move is what keeps the page npm
shows identical to the page the repository shows, rather than a version
with every link pointed one directory up.

<a name="chunk-emit-prebuilt"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#emit-prebuilt`</sub>

```rust {#emit-prebuilt}
/// Write the prebuilt lane: the release script, the source-closure script, the
/// forge wrapper for both, and
/// — when the publication declares them — the npm package and the shell
/// installer. Everything here is
/// regenerated scaffolding, cleared and rewritten on every projection.
fn emit_prebuilt(
    output_dir: &Path,
    plan: &PrebuiltPlan,
    license: &str,
    emit_github: bool,
) -> Result<()> {
    let bins: Vec<&str> = plan.binary_crates.keys().map(String::as_str).collect();
    let flags = plan
        .binary_crates
        .iter()
        .map(|(bin, krate)| format!("-p {krate} --bin {bin}"))
        .collect::<Vec<_>>()
        .join(" ");
    let script = output_dir.join("tools/release-artifacts");
    std::fs::create_dir_all(output_dir.join("tools"))?;
    std::fs::write(
        &script,
        RELEASE_SCRIPT
            .replace("{bin_flags}", &flags)
            .replace("{bins}", &bins.join(" "))
            .replace("{asset_prefix}", &plan.asset_prefix),
    )?;
    let vendor = output_dir.join("tools/release-vendor");
    std::fs::write(&vendor, release_vendor_script(plan))?;
    let mut executable = vec![script, vendor];
    if let Some(npm) = &plan.npm {
        emit_npm_wrapper(output_dir, plan, npm, license)?;
        let check = output_dir.join("tools/ci-npm");
        std::fs::write(&check, npm_check_script(output_dir, plan))?;
        executable.push(check);
        // The step that pins the release's digests into the wrapper before it
        // is published. In `tools/` and not in `npm/` because it acts on the
        // package rather than shipping inside it.
        let pin = output_dir.join("tools/npm-pin-digests");
        std::fs::write(&pin, NPM_PIN_DIGESTS_JS)?;
        executable.push(pin);
    }
    if let Some(installer) = &plan.installer {
        let path = output_dir.join(INSTALLER_ASSET);
        std::fs::write(&path, installer_script(plan, installer))?;
        executable.push(path);
    }
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        for path in &executable {
            let mut perm = std::fs::metadata(path)?.permissions();
            perm.set_mode(0o755);
            std::fs::set_permissions(path, perm)?;
        }
    }
    if emit_github {
        let dir = output_dir.join(".github/workflows");
        std::fs::create_dir_all(&dir)?;
        std::fs::write(dir.join("release.yml"), release_workflow(plan))?;
    }
    Ok(())
}
```

The wrapper is six files and one of them is a page. The data is in
`package.json` — the platform table, the command map, the release base —
and the logic is fixed text, which is the same division the contents
page already makes: derived facts where the projector can compute them,
authored logic where a reader has to be able to read it.

The page is the registry's, and its reader is not always the repository's.
Carrying the repository README across is the right default — for a package
whose repository is about the package, they are the same page — but a
repository about a format, whose README never says the word npm, publishes a
page that does not describe what the reader is installing. So the publication
may write `npm/README.md` itself, as a chunk like any other file it owns, and
the copy is what happens when it does not. Either way the projector templates
no prose; it chooses between two authored pages.

<a name="chunk-emit-npm-wrapper"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#emit-npm-wrapper`</sub>

```rust {#emit-npm-wrapper}
/// The npm package: a manifest carrying the resolved platform table, the
/// fixed resolution/install logic, one launcher per command, an offline test,
/// and the repository's own README as the package's page.
fn emit_npm_wrapper(
    output_dir: &Path,
    plan: &PrebuiltPlan,
    npm: &NpmPlan,
    license: &str,
) -> Result<()> {
    let dir = output_dir.join("npm");
    std::fs::create_dir_all(dir.join("bin"))?;
    std::fs::create_dir_all(dir.join("lib"))?;
    std::fs::create_dir_all(dir.join("test"))?;
    std::fs::write(
        dir.join("package.json"),
        npm_manifest(output_dir, plan, npm, license)?,
    )?;
    std::fs::write(dir.join("lib/resolve.js"), NPM_RESOLVE_JS)?;
    std::fs::write(dir.join("install.js"), NPM_INSTALL_JS)?;
    std::fs::write(dir.join("test/resolve.test.js"), NPM_RESOLVE_TEST_JS)?;
    for command in plan.commands.keys() {
        std::fs::write(
            dir.join("bin").join(format!("{command}.js")),
            NPM_SHIM_JS.replace("{command}", command),
        )?;
    }
    // `vendor/` is written by the postinstall on the consumer's machine; it is
    // neither committed nor published, and without this entry `tools/ci` would
    // read a maintainer's local `npm install` as drift.
    std::fs::write(dir.join(".gitignore"), "/node_modules/\n/vendor/\n")?;
    // The package's page on the registry: the publication's own, when its
    // document tangled one here (this runs after the publication doc), and
    // otherwise the repository's README. The projector templates no prose
    // either way.
    let page = dir.join("README.md");
    let readme = output_dir.join("README.md");
    if !page.is_file() && readme.is_file() {
        std::fs::copy(&readme, &page)?;
    }
    Ok(())
}
```

The manifest is the one generated JSON, and its `x0k` block is the whole
contract between the two sides of the wrapper: `install.js` writes into
`vendor/` at the path `bin/<command>.js` later reads from, and both
compute it by calling one function over this data.

<a name="chunk-npm-manifest"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-manifest`</sub>

```rust {#npm-manifest}
/// `npm/package.json`: npm's own keys, plus an `x0k` block holding the
/// resolved platform table the postinstall and the launchers both read.
fn npm_manifest(
    output_dir: &Path,
    plan: &PrebuiltPlan,
    npm: &NpmPlan,
    license: &str,
) -> Result<String> {
    let mut targets = serde_json::Map::new();
    for target in &plan.targets {
        targets.insert(
            format!("{}-{}", target.node_platform, target.node_arch),
            serde_json::json!({
                "target": target.triple,
                "archive": target.archive,
                "exe": target.exe,
            }),
        );
    }
    let bin: BTreeMap<String, String> = plan
        .commands
        .keys()
        .map(|c| (c.clone(), format!("bin/{c}.js")))
        .collect();
    let manifest = serde_json::json!({
        "name": npm.package,
        "version": plan.version,
        // The entry-point crate's own description, read from the manifest this
        // projection just vendored — never a sentence the projector writes.
        "description": entry_description(output_dir, &plan.entry_crate),
        "license": license,
        "homepage": npm.homepage,
        "repository": { "type": "git", "url": format!("git+{}.git", npm.homepage) },
        "bin": bin,
        // `vendor/` is absent on purpose: the postinstall writes it on the
        // consumer's machine, and it is never carried in the tarball.
        "files": ["bin", "lib", "install.js", "README.md"],
        "scripts": { "postinstall": "node install.js", "test": "node test/resolve.test.js" },
        "engines": { "node": ">=18" },
        "x0k": {
            "assetPrefix": plan.asset_prefix,
            "tagPrefix": plan.tag_prefix,
            "releaseBase": npm.release_base,
            "checksums": "SHA256SUMS",
            "envPrefix": npm.env_prefix,
            // `<owner>/<repo>`, which is what `gh attestation verify --repo`
            // takes. The wrapper checks the build provenance against it.
            "repo": npm.project,
            "commands": plan.commands,
            "targets": targets,
            // Filled by `tools/npm-pin-digests` in the release workflow, from
            // the assets that release just built. Empty here because the
            // projector cannot know a digest for bytes that do not exist yet —
            // and an empty map is what the postinstall reads as "this wrapper
            // was packed by hand", which it says out loud.
            "digests": serde_json::Map::new(),
        },
    });
    Ok(format!("{}\n", serde_json::to_string_pretty(&manifest)?))
}

/// A vendored crate's manifest, wherever the layout put it. Asked of the tree
/// rather than assumed, because these emitters run after the relayout.
fn vendored_manifest(output_dir: &Path, krate: &str) -> Option<PathBuf> {
    [output_dir.join("crates").join(krate), output_dir.join(krate)]
        .into_iter()
        .map(|dir| dir.join("Cargo.toml"))
        .find(|p| p.is_file())
}

/// The entry-point crate's `description`, which is the wrapper's.
fn entry_description(output_dir: &Path, krate: &str) -> Option<String> {
    let text = std::fs::read_to_string(vendored_manifest(output_dir, krate)?).ok()?;
    manifest_package_str(&text.parse::<toml_edit::DocumentMut>().ok()?, "description")
}
```

The wrapper's checks are their own script for the reason stated at the
top: `tools/ci` must stay a Cargo-only contract. The one check that
could not live in the JavaScript is the version agreement — the wrapper
publishes at the entry-point crate's version, and a wrapper whose
version has drifted from the crate builds a URL for an asset no release
carries.

<a name="chunk-npm-check-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-check-script`</sub>

```rust {#npm-check-script}
/// `tools/ci-npm`: the wrapper's own checks, deliberately outside `tools/ci`.
/// Skips itself when node is absent, so a clone with no JavaScript toolchain
/// is unaffected by this lane's existence.
fn npm_check_script(output_dir: &Path, plan: &PrebuiltPlan) -> String {
    // The relayout may have moved the crates under `crates/`; ask the tree
    // rather than assume, since this script is written after the move.
    let manifest = vendored_manifest(output_dir, &plan.entry_crate)
        .and_then(|p| p.strip_prefix(output_dir).ok().map(Path::to_path_buf))
        .unwrap_or_else(|| Path::new(&plan.entry_crate).join("Cargo.toml"));
    NPM_CHECK_SCRIPT.replace("{entry_manifest}", &manifest.to_string_lossy())
}
```

The release workflow is generated rather than fixed because its matrix
*is* the declared target list; the steps it runs are the same for every
publication.

<a name="chunk-release-workflow"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#release-workflow`</sub>

```rust {#release-workflow}
/// `.github/workflows/release.yml`: one job per declared target calling
/// `tools/release-artifacts`, one job packaging the source closure and
/// attaching every asset to the tag's
/// release, and — when a wrapper is declared — one publishing it.
fn release_workflow(plan: &PrebuiltPlan) -> String {
    let mut matrix = String::new();
    for target in &plan.targets {
        matrix.push_str(&format!("          - target: {}\n", target.triple));
        matrix.push_str(&format!("            runner: {}\n", target.runner));
        matrix.push_str(&format!("            setup: {:?}\n", target.setup));
    }
    let npm_job = match &plan.npm {
        None => String::new(),
        Some(npm) => NPM_PUBLISH_JOB.replace("{access}", &npm.access),
    };
    // Empty when no installer is declared, and then the workflow is
    // byte-identical to the one a projector without this step wrote.
    let installer_step = if plan.installer.is_some() { INSTALLER_STEP } else { "" };
    RELEASE_WORKFLOW
        .replace("{tag_prefix}", &plan.tag_prefix)
        .replace("{asset_prefix}", &plan.asset_prefix)
        .replace("{matrix}", matrix.trim_end_matches('\n'))
        .replace("{installer_step}", installer_step)
        .replace("{npm_job}", &npm_job)
}
```

### The lane's emitted texts

The release script is the forge-agnostic half: a maintainer with no CI
at all runs it once per target and has the same assets in `dist/`.

<a name="chunk-release-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#release-script`</sub>

```rust {#release-script}
/// `tools/release-artifacts` — build the entry-point binaries for ONE target
/// and package them as the asset the wrapper (and a plain `curl`) expects.
const RELEASE_SCRIPT: &str = r#"#!/bin/sh
# Build this repository's release binaries for ONE target triple and package
# them as the asset a release carries:
#
#   tools/release-artifacts <target-triple> [output-dir]
#
# Writes <output-dir>/<asset> and <output-dir>/<asset>.sha256, where <asset> is
# `{asset_prefix}-<target>.tar.gz` (`.zip` on Windows). Nothing here talks to a
# forge or a registry — publishing the asset is the caller's act. The release
# workflow calls this once per target; so can a maintainer, by hand.
set -eu
target="${1:-}"
out="${2:-dist}"
if [ -z "$target" ]; then
  echo "usage: tools/release-artifacts <target-triple> [output-dir]" >&2
  exit 2
fi
case "$target" in
  *-windows-*) exe=".exe"; ext=".zip" ;;
  *)           exe="";     ext=".tar.gz" ;;
esac
# rustup is how a CI runner acquires a target. A nix or distro toolchain that
# already has it needs no step here, so an absent rustup is not an error.
if command -v rustup >/dev/null 2>&1; then
  rustup target add "$target"
fi
# `--locked` for the same reason `tools/ci` uses it: the committed lockfile is
# what was audited, and a release must be built from it.
cargo build --release --locked --target "$target" {bin_flags}
stage="$out/.stage-$target"
rm -rf "$stage"
mkdir -p "$stage" "$out"
for bin in {bins}; do
  cp "target/$target/release/$bin$exe" "$stage/$bin$exe"
done
asset="{asset_prefix}-$target$ext"
# One flat archive of binaries, no leading directory: the postinstall extracts
# straight into its `vendor/`. `tar -a` picks the format from the extension,
# which is how the Windows `.zip` is written by the same line.
if [ "$ext" = ".zip" ]; then
  (cd "$stage" && tar -a -cf "../$asset" ./*)
else
  (cd "$stage" && tar -czf "../$asset" ./*)
fi
rm -rf "$stage"
# `sha256sum` on Linux, `shasum -a 256` on macOS. The two-column output is what
# `sha256sum -c` reads and what the release's SHA256SUMS is concatenated from.
(
  cd "$out"
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$asset" > "$asset.sha256"
  else
    shasum -a 256 "$asset" > "$asset.sha256"
  fi
)
echo "$out/$asset"
"#;
```

### The source closure

A release binary's inputs are all public and all pinned — the lockfile
names every crate by version and checksum, and a git dependency by exact
revision — but a pin is a name, and a name is only as durable as some
copy of what it names. A crates.io version is as close to permanent as
a registry gets: a yank hides it from new resolution and deletes
nothing. A git revision is not: it survives only while some repository
still reaches it, and a force-push or a deleted repository upstream
takes it along. This publication pins ten `dialog-db` crates that way.
So every release carries its own copy of everything it was built from,
as one more asset beside the archives:
`<asset-prefix>-<tag>-vendor.tar.gz`.

What that copy holds is the one choice here worth arguing, and the
answer is **the source too, not only `vendor/`.** The tag's source is
already on the forge — GitHub serves an archive of every tag — and
`vendor/` alone would be enough if that archive were a release asset.
It is not. It is generated on request, no `SHA256SUMS` lists it, no
attestation covers it, and its bytes are not promised stable (a git
upgrade on GitHub's side changed them in January 2023 and broke every
checksum pinned over one). A rebuild recipe that starts from it starts
from the one input the release does not vouch for, fetched from the
forge the recipe exists to do without. The source is also the small
part — about 7 MB of 580 MB unpacked for this publication — and
carrying it removes the recipe's only merge step: `cargo vendor`'s
source replacement belongs in `.cargo/config.toml` at the workspace
root, and a tarball that *is* the workspace root writes it there
already. So the closure is one directory, and the whole recipe is:

```sh
tar -xzf <asset-prefix>-<tag>-vendor.tar.gz
cd <asset-prefix>-<tag>
cargo build --offline --locked --release
```

Two details keep that honest. The tree is the one *committed* at `HEAD`
(`git archive`), not the working one, so a stray local file cannot ride
into a release; and `cargo vendor` runs `--locked` inside that copy, so
the vendored set is exactly the lockfile the tag holds. The step runs in
the release job, before `SHA256SUMS` is assembled and before the
attestation, so the sums list the tarball and the provenance covers it
like any archive — and it runs on every release, not only a
publication's that declares git dependencies, because the registry's
permanence is a policy rather than a property this repository controls.
The script is forge-agnostic in the same way `tools/release-artifacts`
is: a maintainer with no CI runs it from a clean checkout of the tag.

What it does not carry is a toolchain. The recipe needs a Rust at or
above the workspace's `rust-version` and a C compiler, already on the
machine; under rustup, the projected `rust-toolchain.toml` asks for its
pinned version, which must then be installed already, or overridden
with `RUSTUP_TOOLCHAIN`.

<a name="chunk-release-vendor-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#release-vendor-script`</sub>

```rust {#release-vendor-script}
/// `tools/release-vendor`: the fixed text, with the publication's asset prefix
/// written in.
fn release_vendor_script(plan: &PrebuiltPlan) -> String {
    RELEASE_VENDOR_SCRIPT.replace("{asset_prefix}", &plan.asset_prefix)
}

/// `tools/release-vendor` — package the committed tree and every crate it
/// resolves as the one asset an offline rebuild needs.
const RELEASE_VENDOR_SCRIPT: &str = r##"#!/bin/sh
# Package this repository's whole source closure for ONE release, as the asset
# that rebuilds it with no network:
#
#   tools/release-vendor <tag> [output-dir]
#
# Writes <output-dir>/<asset> and <output-dir>/<asset>.sha256, where <asset> is
# `{asset_prefix}-<tag>-vendor.tar.gz`: one directory, `{asset_prefix}-<tag>/`,
# holding the tree committed at HEAD, every crate its Cargo.lock resolves —
# registry and git dependencies alike — under `vendor/`, and a
# `.cargo/config.toml` pointing cargo there instead of at any network source.
# Unpacked anywhere, it builds offline:
#
#   tar -xzf {asset_prefix}-<tag>-vendor.tar.gz
#   cd {asset_prefix}-<tag>
#   cargo build --offline --locked --release
#
# Nothing here talks to a forge — publishing the asset is the caller's act. The
# release workflow calls this once, beside the per-target archives; so can a
# maintainer, by hand, from a clean checkout of the tag.
set -eu
tag="${1:-}"
out="${2:-dist}"
if [ -z "$tag" ]; then
  echo "usage: tools/release-vendor <tag> [output-dir]" >&2
  exit 2
fi
root="{asset_prefix}-$tag"
asset="{asset_prefix}-$tag-vendor.tar.gz"
stage="$out/.stage-vendor"
rm -rf "$stage"
mkdir -p "$stage" "$out"
# The committed tree, not the working one: what is vendored is what the tag
# holds, and a stray local file cannot ride into a release.
git archive --format=tar --prefix="$root/" HEAD | tar -xf - -C "$stage"
(
  cd "$stage/$root"
  mkdir -p .cargo
  # `--locked` for the reason `tools/release-artifacts` uses it: the committed
  # lockfile is what was audited, and the vendored set must be exactly it.
  # `cargo vendor` prints the source replacement on stdout (`--quiet` drops
  # it, so it is not passed). Appending keeps a `.cargo/config.toml` the
  # repository already carries; one that itself replaces a source would
  # conflict, and the first offline build says so.
  cargo vendor --locked vendor >> .cargo/config.toml
)
(cd "$stage" && tar -czf "../$asset" "$root")
rm -rf "$stage"
(
  cd "$out"
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$asset" > "$asset.sha256"
  else
    shasum -a 256 "$asset" > "$asset.sha256"
  fi
)
echo "$out/$asset"
"##;
```

`tools/ci-npm` is short because everything it checks is either a syntax
question node answers itself or the one agreement no JavaScript can see.

<a name="chunk-npm-check-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-check-text`</sub>

```rust {#npm-check-text}
/// `tools/ci-npm` — the wrapper's checks, skipped where node is absent.
const NPM_CHECK_SCRIPT: &str = r#"#!/bin/sh
# The npm wrapper's own checks. Deliberately NOT part of `tools/ci`: the
# wrapper is a distribution lane, not a build dependency, and a clone with no
# JavaScript toolchain has to go green. The release workflow runs this before
# it publishes.
set -eu
if ! command -v node >/dev/null 2>&1; then
  echo "note: skipping the npm wrapper checks (node is not installed)" >&2
  exit 0
fi
node -e 'JSON.parse(require("fs").readFileSync("npm/package.json", "utf8"))'
node --check npm/install.js
node --check npm/lib/resolve.js
node --check tools/npm-pin-digests
for shim in npm/bin/*.js; do node --check "$shim"; done
# The resolution pins: every declared platform maps to one asset URL, an
# undeclared one refuses, a mirror override moves only the base, and a pinned
# digest is a digest for an asset this package actually ships. Offline.
node npm/test/resolve.test.js
# The one agreement no JavaScript here can see. The wrapper publishes at the
# entry-point crate's version and the release is tagged from it, so a wrapper
# that has drifted builds a URL for an asset no release carries.
crate_version=$(sed -n 's/^version = "\(.*\)"$/\1/p' {entry_manifest} | head -n1)
npm_version=$(node -p 'require("./npm/package.json").version')
if [ -n "$crate_version" ] && [ "$crate_version" != "$npm_version" ]; then
  echo "error: npm/package.json is $npm_version but {entry_manifest} is $crate_version" >&2
  exit 1
fi
"#;
```

The resolution module is the only JavaScript worth reading closely, and
it is pure on purpose: no network, no filesystem, no process. That is
what lets one machine check every platform the package ships for,
offline, in the test below it.

<a name="chunk-npm-resolve-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-resolve-text`</sub>

```rust {#npm-resolve-text}
/// `npm/lib/resolve.js` — which asset this machine needs and where it lives.
/// Pure, so the offline test can exercise every shipped platform at once.
const NPM_RESOLVE_JS: &str = r##"'use strict';
// Which release asset this machine needs, and where it lives.
//
// Pure: no network, no filesystem, no child process — everything here is a
// function of package.json and a (platform, arch) pair. That is what lets
// test/resolve.test.js check every platform this package ships for, on one
// machine, offline. install.js is the only file that reaches the network.

function platformKey(platform, arch) {
  return platform + '-' + arch;
}

// The target this machine installs, or a refusal naming what IS shipped. A
// missing platform is the ordinary case for a new architecture, so the message
// has to be actionable rather than merely negative.
function resolveTarget(manifest, platform, arch) {
  var key = platformKey(platform, arch);
  var entry = manifest.x0k.targets[key];
  if (!entry) {
    var shipped = Object.keys(manifest.x0k.targets).sort().join(', ');
    var error = new Error(
      'no prebuilt binary for ' + key + '. Prebuilt platforms: ' +
      shipped + '. Build from source instead (see ' + manifest.homepage +
      ') and point ' + binaryDirVar(manifest) + ' at the directory holding the binaries.'
    );
    error.code = 'EUNSUPPORTEDPLATFORM';
    throw error;
  }
  return { key: key, target: entry.target, archive: entry.archive, exe: entry.exe };
}

function releaseTag(manifest) {
  return manifest.x0k.tagPrefix + manifest.version;
}

function assetName(manifest, entry) {
  return manifest.x0k.assetPrefix + '-' + entry.target + entry.archive;
}

// Overridable so a consumer behind a firewall, or a build that must not reach
// the forge, can serve the same assets from their own mirror.
function releaseBase(manifest, env) {
  return (env && env[mirrorVar(manifest)]) || manifest.x0k.releaseBase;
}

function assetUrl(manifest, entry, env) {
  return releaseBase(manifest, env) + '/' + encodeURIComponent(releaseTag(manifest)) +
    '/' + assetName(manifest, entry);
}

function checksumUrl(manifest, env) {
  return releaseBase(manifest, env) + '/' + encodeURIComponent(releaseTag(manifest)) +
    '/' + manifest.x0k.checksums;
}

function mirrorVar(manifest) { return manifest.x0k.envPrefix + '_BINARY_MIRROR'; }
function binaryDirVar(manifest) { return manifest.x0k.envPrefix + '_BINARY_DIR'; }
function attestationVar(manifest) { return manifest.x0k.envPrefix + '_ATTESTATION'; }

// How hard the postinstall leans on the build attestation. `check` (the
// default) runs the verifier when there is one and aborts if it says no;
// `require` additionally aborts when there is no verifier; `skip` does not run
// it at all, for a machine that cannot reach the transparency log. In every
// mode the digest check is fatal — this dial only moves the second layer.
function attestationMode(manifest, env) {
  var mode = (env && env[attestationVar(manifest)]) || 'check';
  if (mode !== 'check' && mode !== 'require' && mode !== 'skip') {
    throw new Error(attestationVar(manifest) + ' must be check, require or skip (got ' + mode + ')');
  }
  return mode;
}

// The digest the release workflow pinned into this package for this asset, or
// null when the wrapper was packed by hand. Null is not "unverified" — it is
// "verified against the release's own SHA256SUMS instead", which install.js
// says out loud, because it is the weaker of the two claims.
function pinnedDigest(manifest, entry) {
  var digests = manifest.x0k.digests || {};
  var digest = digests[assetName(manifest, entry)];
  return typeof digest === 'string' && digest.length === 64 ? digest : null;
}

// `gh attestation verify <file> --repo <this>` — the command that checks an
// asset against the build provenance the release workflow attested.
function attestationCommand(manifest, file) {
  return ['attestation', 'verify', file, '--repo', manifest.x0k.repo];
}

// Where install.js puts a binary and where bin/<command>.js looks for it. The
// two sides agree because they are the same function; `vendor/` is written at
// install time and is not in the published tarball.
function binaryFile(manifest, entry, command) {
  var bin = manifest.x0k.commands[command];
  if (!bin) { throw new Error(manifest.name + ' has no command named ' + command); }
  return 'vendor/' + bin + entry.exe;
}

module.exports = {
  platformKey: platformKey,
  resolveTarget: resolveTarget,
  releaseTag: releaseTag,
  assetName: assetName,
  releaseBase: releaseBase,
  assetUrl: assetUrl,
  checksumUrl: checksumUrl,
  mirrorVar: mirrorVar,
  binaryDirVar: binaryDirVar,
  attestationVar: attestationVar,
  attestationMode: attestationMode,
  pinnedDigest: pinnedDigest,
  attestationCommand: attestationCommand,
  binaryFile: binaryFile
};
"##;
```

The postinstall is the only impure file, and its first move is to look
for a binary that is already here — the same "local rung first" the
platform's own fetch ladder takes (`x0k:architecture/dependency-fetch-ladder`
§2). That escape hatch is what makes the wrapper usable from a nix build,
an air-gapped mirror, or a maintainer testing an unreleased binary.

<a name="chunk-npm-install-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-install-text`</sub>

```rust {#npm-install-text}
/// `npm/install.js` — the postinstall: fetch, verify, unpack.
const NPM_INSTALL_JS: &str = r##"#!/usr/bin/env node
'use strict';
// postinstall: put this platform's prebuilt binaries in vendor/, and refuse
// rather than install anything this package cannot verify.
//
// Two checks, in this order, both fail-closed:
//
//   1. SHA-256 against the digest pinned in package.json by the release that
//      built the asset. The digest travels inside the npm tarball, so it is
//      not served by the host serving the bytes it vouches for. A wrapper
//      packed by hand carries no pinned digest; that case falls back to the
//      release's own SHA256SUMS and SAYS SO, because it is a weaker claim.
//   2. The build provenance the release attested (SLSA, via Sigstore), when
//      `gh` is on PATH: it ties the asset to the workflow, commit and runner
//      that produced it. A FAILED verification always aborts. An ABSENT
//      verifier prints the command and continues on the default
//      `<PREFIX>_ATTESTATION=check`, and aborts on `=require`; `=skip` does
//      not run it at all and says so loudly. The dial only moves this layer —
//      the digest check above is fatal in every mode.
//
// Nothing here ever runs, chmods, or copies a byte that failed a check.
var fs = require('fs');
var os = require('os');
var path = require('path');
var https = require('https');
var crypto = require('crypto');
var child = require('child_process');
var execFileSync = child.execFileSync;
var resolve = require('./lib/resolve');
var manifest = require('./package.json');

var vendor = path.join(__dirname, 'vendor');

function fail(message) {
  console.error(manifest.name + ': ' + message);
  process.exit(1);
}

function binaries() {
  return Object.keys(manifest.x0k.commands).map(function (c) {
    return manifest.x0k.commands[c];
  });
}

// GitHub redirects release downloads to its object store, so redirects are the
// normal path here, not an edge case.
function get(url, redirects) {
  return new Promise(function (ok, no) {
    https.get(url, { headers: { 'user-agent': manifest.name } }, function (res) {
      if (res.statusCode >= 300 && res.statusCode < 400 && res.headers.location) {
        res.resume();
        if ((redirects || 0) > 5) { no(new Error('too many redirects for ' + url)); return; }
        ok(get(new URL(res.headers.location, url).toString(), (redirects || 0) + 1));
        return;
      }
      if (res.statusCode !== 200) {
        res.resume();
        no(new Error('HTTP ' + res.statusCode + ' for ' + url));
        return;
      }
      var chunks = [];
      res.on('data', function (c) { chunks.push(c); });
      res.on('end', function () { ok(Buffer.concat(chunks)); });
    }).on('error', no);
  });
}

function expectedSum(sums, asset) {
  var lines = sums.split('\n');
  for (var i = 0; i < lines.length; i += 1) {
    var parts = lines[i].trim().split(/\s+/);
    if (parts.length >= 2 && parts[parts.length - 1].replace(/^\*/, '') === asset) {
      return parts[0];
    }
  }
  throw new Error(asset + ' is not listed in ' + manifest.x0k.checksums);
}

// The build provenance, checked where a verifier exists. `gh` shells out to a
// public transparency log, so this is the layer that says WHO built the bytes,
// not merely that they are the bytes somebody listed. A failure here is fatal:
// an asset that fails attestation is exactly the case this check is for.
function attest(archive) {
  var mode = resolve.attestationMode(manifest, process.env);
  var args = resolve.attestationCommand(manifest, archive);
  var line = 'gh ' + args.join(' ');
  if (mode === 'skip') {
    console.error(
      manifest.name + ': WARNING — build provenance NOT checked (' +
      resolve.attestationVar(manifest) + '=skip). The digest matched, so these are the ' +
      'bytes this package expected; nothing has attested WHO built them. To check: ' + line
    );
    return;
  }
  try {
    child.execFileSync('gh', args, { stdio: 'inherit' });
  } catch (e) {
    // ENOENT is "no verifier on this machine"; any other non-zero exit is the
    // verifier itself saying no, and that is never survivable.
    if (e && e.code === 'ENOENT') {
      if (mode === 'require') {
        fail(
          resolve.attestationVar(manifest) + '=require, but the GitHub CLI is not installed, ' +
          'so the build provenance cannot be checked. Install it (https://cli.github.com), ' +
          'or set ' + resolve.attestationVar(manifest) + '=check to accept a digest-only install.'
        );
      }
      console.error(
        manifest.name + ': note — build provenance not checked (no `gh` on PATH). ' +
        'The digest matched. To check the provenance too: ' + line
      );
      return;
    }
    fail(
      'the build provenance for ' + path.basename(archive) + ' did not verify. Refusing to ' +
      'install; nothing was written. This is what a tampered or re-uploaded release asset ' +
      'looks like — and also what an unauthenticated or rate-limited `gh` looks like, so if ' +
      'you believe the release is good, run `' + line + '` yourself before setting ' +
      resolve.attestationVar(manifest) + '=skip.'
    );
  }
}

function install(entry, dir) {
  binaries().forEach(function (bin) {
    var source = path.join(dir, bin + entry.exe);
    if (!fs.existsSync(source)) { fail(source + ' does not exist'); }
    var target = path.join(vendor, bin + entry.exe);
    fs.copyFileSync(source, target);
    fs.chmodSync(target, 0o755);
  });
}

function main() {
  var entry = resolve.resolveTarget(manifest, process.platform, process.arch);
  // Read the dial before anything is fetched: a misspelt value should refuse
  // at once, not after a download whose result it would have governed.
  resolve.attestationMode(manifest, process.env);
  fs.mkdirSync(vendor, { recursive: true });
  // The local rung: a directory of binaries this machine already has. A nix
  // build, a distro package, or a maintainer testing an unreleased build sets
  // this, and the install never reaches the network.
  var provided = process.env[resolve.binaryDirVar(manifest)];
  if (provided) { install(entry, provided); return Promise.resolve(); }
  var asset = resolve.assetName(manifest, entry);
  var pinned = resolve.pinnedDigest(manifest, entry);
  var wanted = pinned
    ? Promise.resolve(pinned)
    : get(resolve.checksumUrl(manifest, process.env)).then(function (sums) {
        console.error(
          manifest.name + ': note — this copy of the wrapper carries no pinned digest, ' +
          'so ' + asset + ' is being checked against the release\'s own ' +
          manifest.x0k.checksums + '. A wrapper published by the release workflow ' +
          'pins the digest instead.'
        );
        return expectedSum(sums.toString('utf8'), asset);
      });
  return wanted.then(function (want) {
    return get(resolve.assetUrl(manifest, entry, process.env)).then(function (bytes) {
      var got = crypto.createHash('sha256').update(bytes).digest('hex');
      if (got !== want) {
        fail(
          'digest mismatch for ' + asset + ': expected ' + want + ', got ' + got +
          '. Refusing to install — nothing was written.'
        );
      }
      var tmp = fs.mkdtempSync(path.join(os.tmpdir(), 'prebuilt-'));
      var archive = path.join(tmp, asset);
      fs.writeFileSync(archive, bytes);
      attest(archive);
      // `tar` reads both shapes we ship: GNU tar for the .tar.gz on Linux, and
      // bsdtar — which is what `tar` is on macOS and on Windows 10 and later —
      // for the .zip. So there is no unzip dependency and no bundled unpacker.
      execFileSync('tar', ['-xf', archive, '-C', tmp], { stdio: 'inherit' });
      fs.unlinkSync(archive);
      install(entry, tmp);
      fs.rmSync(tmp, { recursive: true, force: true });
    });
  });
}

// Through a promise, so that a refusal thrown synchronously — an unsupported
// platform, a misspelt dial — reaches `fail` and prints the sentence written
// for it, rather than a stack trace at somebody's `npm install`.
Promise.resolve().then(main).catch(function (e) { fail(e.message); });
"##;
```

A launcher is three lines of work and one useful error: `--ignore-scripts`
is common enough in locked-down CI that a missing binary needs to say
what happened rather than `ENOENT`.

<a name="chunk-npm-shim-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-shim-text`</sub>

```rust {#npm-shim-text}
/// `npm/bin/<command>.js` — the launcher npm links for one command.
const NPM_SHIM_JS: &str = r##"#!/usr/bin/env node
'use strict';
// Launcher for `{command}`. npm links this file; it runs the real binary that
// install.js put in vendor/, and exits with its status.
var fs = require('fs');
var path = require('path');
var spawnSync = require('child_process').spawnSync;
var resolve = require('../lib/resolve');
var manifest = require('../package.json');

var entry = resolve.resolveTarget(manifest, process.platform, process.arch);
var binary = path.join(__dirname, '..', resolve.binaryFile(manifest, entry, '{command}'));
if (!fs.existsSync(binary)) {
  console.error(manifest.name + ': ' + binary + ' is missing — the install step did not run.');
  console.error('Reinstall without --ignore-scripts, or run: node ' +
    path.join(__dirname, '..', 'install.js'));
  process.exit(1);
}
var run = spawnSync(binary, process.argv.slice(2), { stdio: 'inherit' });
if (run.error) {
  console.error(manifest.name + ': ' + run.error.message);
  process.exit(1);
}
process.exit(run.status === null ? 1 : run.status);
"##;
```

Pinning the digests is the step that turns the postinstall's check from
integrity into something a consumer can lean on, and it can only happen
where the assets exist: between the release job and the publish, in the
workflow, with `dist/` in hand. It refuses rather than publishes a
wrapper missing a digest for a platform it claims.

<a name="chunk-npm-pin-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-pin-text`</sub>

```rust {#npm-pin-text}
/// `tools/npm-pin-digests` — write each built asset's SHA-256 into the
/// wrapper's manifest before it is published.
const NPM_PIN_DIGESTS_JS: &str = r##"#!/usr/bin/env node
'use strict';
// Pin every release asset's SHA-256 into npm/package.json, from the SHA256SUMS
// the release job just assembled. Run between building the assets and
// publishing the wrapper: after this, the digest a consumer checks against
// travels inside the signed npm tarball rather than being fetched from the
// same host as the asset it vouches for.
//
//   tools/npm-pin-digests [dist-dir]
//
// Refuses when an asset the wrapper claims a platform for has no digest — a
// wrapper that promises a platform whose binary did not build is a package
// whose install fails on somebody else's machine.
var fs = require('fs');
var path = require('path');

var dist = process.argv[2] || 'dist';
var file = path.join('npm', 'package.json');
var pkg = JSON.parse(fs.readFileSync(file, 'utf8'));

var sums = fs.readFileSync(path.join(dist, pkg.x0k.checksums), 'utf8');
var seen = {};
sums.split('\n').forEach(function (line) {
  var parts = line.trim().split(/\s+/);
  if (parts.length >= 2) {
    seen[parts[parts.length - 1].replace(/^\*/, '')] = parts[0];
  }
});

var digests = {};
var missing = [];
Object.keys(pkg.x0k.targets).sort().forEach(function (key) {
  var entry = pkg.x0k.targets[key];
  var asset = pkg.x0k.assetPrefix + '-' + entry.target + entry.archive;
  if (seen[asset]) { digests[asset] = seen[asset]; } else { missing.push(asset); }
});
if (missing.length) {
  console.error('error: no digest in ' + dist + '/' + pkg.x0k.checksums +
    ' for ' + missing.join(', '));
  process.exit(1);
}
pkg.x0k.digests = digests;
fs.writeFileSync(file, JSON.stringify(pkg, null, 2) + '\n');
console.log('pinned ' + Object.keys(digests).length + ' digests into ' + file);
"##;
```

The test is what makes the mapping a claim rather than a hope. It runs
on any machine with node, touches nothing, and asks the three questions
a consumer's failure would have asked: does my platform resolve, does an
unshipped one refuse legibly, and does every command npm links reach a
binary the asset carries.

<a name="chunk-npm-test-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#npm-test-text`</sub>

```rust {#npm-test-text}
/// `npm/test/resolve.test.js` — offline pins for the resolution logic.
const NPM_RESOLVE_TEST_JS: &str = r##"'use strict';
// Offline pins for the resolution logic: every platform this package ships for
// maps to exactly one asset URL, an unshipped platform refuses with a message
// naming what IS shipped, and a mirror override moves the base and nothing
// else. No network, no install — `tools/ci-npm` runs this anywhere node is.
var assert = require('assert');
var resolve = require('../lib/resolve');
var manifest = require('../package.json');

var keys = Object.keys(manifest.x0k.targets);
assert.ok(keys.length > 0, 'the package declares at least one platform');

keys.forEach(function (key) {
  var split = key.indexOf('-');
  var platform = key.slice(0, split);
  var arch = key.slice(split + 1);
  var entry = resolve.resolveTarget(manifest, platform, arch);
  assert.strictEqual(entry.target, manifest.x0k.targets[key].target, key);

  var url = resolve.assetUrl(manifest, entry, {});
  assert.ok(url.indexOf(manifest.x0k.releaseBase + '/') === 0, url);
  assert.ok(url.indexOf('/' + resolve.releaseTag(manifest) + '/') > 0, url);
  assert.ok(url.lastIndexOf(resolve.assetName(manifest, entry)) ===
    url.length - resolve.assetName(manifest, entry).length, url);

  var override = {};
  override[resolve.mirrorVar(manifest)] = 'https://mirror.example/dl';
  assert.strictEqual(
    resolve.assetUrl(manifest, entry, override),
    url.replace(manifest.x0k.releaseBase, 'https://mirror.example/dl'),
    'the mirror moves the base and nothing else'
  );

  Object.keys(manifest.x0k.commands).forEach(function (command) {
    var file = resolve.binaryFile(manifest, entry, command);
    var expected = 'vendor/' + manifest.x0k.commands[command] + entry.exe;
    assert.strictEqual(file, expected, command + ' on ' + key);
  });
});

assert.throws(
  function () { resolve.resolveTarget(manifest, 'sunos', 'sparc'); },
  function (e) {
    return e.code === 'EUNSUPPORTEDPLATFORM' &&
      e.message.indexOf(manifest.homepage) > 0 &&
      e.message.indexOf(resolve.binaryDirVar(manifest)) > 0;
  },
  'an unshipped platform refuses and says how to proceed without one'
);

// Every command npm links is a command the launchers and the postinstall know.
Object.keys(manifest.bin).forEach(function (command) {
  assert.ok(manifest.x0k.commands[command], command + ' links to no binary');
  assert.strictEqual(manifest.bin[command], 'bin/' + command + '.js', command);
});

// The digests, if this copy carries any: a pinned digest must be a SHA-256 for
// an asset this package actually ships, and every platform must have one — a
// half-pinned wrapper installs verified on one machine and unverified on the
// next, which is worse than either.
var pinned = Object.keys(manifest.x0k.digests || {});
if (pinned.length > 0) {
  var assets = keys.map(function (key) {
    var entry = manifest.x0k.targets[key];
    return manifest.x0k.assetPrefix + '-' + entry.target + entry.archive;
  });
  pinned.forEach(function (asset) {
    assert.ok(assets.indexOf(asset) >= 0, asset + ' is not an asset this package ships');
    assert.ok(/^[0-9a-f]{64}$/.test(manifest.x0k.digests[asset]), asset + ' has no sha256');
  });
  assert.strictEqual(pinned.length, assets.length, 'every platform is pinned or none is');
  keys.forEach(function (key) {
    var split = key.indexOf('-');
    var entry = resolve.resolveTarget(manifest, key.slice(0, split), key.slice(split + 1));
    assert.ok(resolve.pinnedDigest(manifest, entry), key + ' resolves to its pinned digest');
  });
}

// The attestation command names this repository, whoever asks for it.
assert.deepStrictEqual(
  resolve.attestationCommand(manifest, '/tmp/asset.tar.gz'),
  ['attestation', 'verify', '/tmp/asset.tar.gz', '--repo', manifest.x0k.repo]
);
assert.ok(/^[^/]+\/[^/]+$/.test(manifest.x0k.repo), 'repo is <owner>/<name>');

// The dial: `check` by default, three values, and a typo is a refusal rather
// than a silently weaker install.
var v = resolve.attestationVar(manifest);
assert.strictEqual(resolve.attestationMode(manifest, {}), 'check');
['check', 'require', 'skip'].forEach(function (mode) {
  var env = {};
  env[v] = mode;
  assert.strictEqual(resolve.attestationMode(manifest, env), mode);
});
var bogus = {};
bogus[v] = 'yes';
assert.throws(function () { resolve.attestationMode(manifest, bogus); }, /check, require or skip/);

console.log('ok — ' + keys.length + ' platforms, ' +
  Object.keys(manifest.bin).length + ' commands');
"##;
```

The workflow is the last text and the least interesting: a matrix over
the declared targets, one gather-and-attach job, and a publish job that
declines rather than fails when the registry token is absent — a
repository that has never set one still cuts binary releases.

<a name="chunk-release-workflow-text"></a><sub>[`src/region_repo/release_workflow.rs`](../../crates/x0k-tangle/src/region_repo/release_workflow.rs) · `#release-workflow-text`</sub>

```rust {#release-workflow-text file="src/region_repo/release_workflow.rs"}
/// `.github/workflows/release.yml` — the forge wrapper over
/// `tools/release-artifacts`, with `{matrix}` the declared targets.
pub(super) const RELEASE_WORKFLOW: &str = r###"name: release
on:
  push:
    tags: ["{tag_prefix}*"]
  workflow_dispatch:
    inputs:
      tag:
        description: The existing tag to build and attach assets to
        required: true
permissions:
  contents: write
jobs:
  artifacts:
    strategy:
      # One target's runner being unavailable must not cancel the others: a
      # partial release is recoverable by re-running, a cancelled one is not.
      fail-fast: false
      matrix:
        include:
{matrix}
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ inputs.tag || github.ref_name }}
      - name: Toolchain prerequisites for this target
        if: matrix.setup != ''
        shell: bash
        run: ${{ matrix.setup }}
      - shell: bash
        run: ./tools/release-artifacts "${{ matrix.target }}"
      - uses: actions/upload-artifact@v4
        with:
          name: artifacts-${{ matrix.target }}
          path: dist/*
          if-no-files-found: error
  release:
    needs: artifacts
    runs-on: ubuntu-latest
    permissions:
      contents: write
      # What `actions/attest-build-provenance` needs: an OIDC token to prove to
      # Sigstore which workflow is asking, and write access to this
      # repository's attestations.
      id-token: write
      attestations: write
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ inputs.tag || github.ref_name }}
      - uses: actions/download-artifact@v4
        with:
          path: dist
          pattern: artifacts-*
          merge-multiple: true
      # The release's source closure: the tag's tree and every crate its
      # lockfile resolves, git dependencies included, so a rebuild needs no
      # network. Written before SHA256SUMS, which lists it, and before the
      # attestation, which covers it like the archives.
      - name: Package the source closure
        shell: bash
        env:
          TAG: ${{ inputs.tag || github.ref_name }}
        run: |
          ./tools/release-vendor "$TAG" dist
          test -s "dist/{asset_prefix}-$TAG-vendor.tar.gz"
      - name: One SHA256SUMS for the whole release
        shell: bash
        run: |
          cd dist
          cat ./*.sha256 > SHA256SUMS
          rm -f ./*.sha256
{installer_step}      # SLSA build provenance for every asset: which workflow, which commit,
      # which runner. Verified by a consumer with
      # `gh attestation verify <file> --repo <owner>/<repo>`, against a public
      # transparency log — no key for this project to hold or lose. The
      # wrapper's postinstall runs the same command when `gh` is present.
      - uses: actions/attest-build-provenance@v2
        with:
          subject-path: dist/*
      - name: Attach the assets to the release
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ inputs.tag || github.ref_name }}
        run: |
          if ! gh release view "$TAG" >/dev/null 2>&1; then
            VERSION="${TAG#{tag_prefix}}"
            NOTES=$(mktemp)
            trap 'rm -f "$NOTES"' EXIT
            if [ -f CHANGELOG.md ]; then
              awk -v v="$VERSION" '
                index($0, "## [" v "]") == 1 || index($0, "## " v " ") == 1 || $0 == "## " v { in_section=1; next }
                in_section && /^## / { exit }
                in_section { print }
              ' CHANGELOG.md > "$NOTES"
            fi
            if grep -q '[^[:space:]]' "$NOTES" 2>/dev/null; then
              gh release create "$TAG" --title "$TAG" --notes-file "$NOTES"
            else
              gh release create "$TAG" --title "$TAG" --generate-notes
            fi
          fi
          gh release upload "$TAG" dist/* --clobber
{npm_job}"###;

/// The wrapper's publish job, appended to the workflow when the publication
/// declares an npm package.
pub(super) const NPM_PUBLISH_JOB: &str = r#"  npm:
    needs: release
    runs-on: ubuntu-latest
    permissions:
      contents: read
      # `npm publish --provenance` attests the tarball the same way the release
      # job attests the binaries, so the pinned digests inside it are covered.
      id-token: write
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ inputs.tag || github.ref_name }}
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          registry-url: "https://registry.npmjs.org"
      - uses: actions/download-artifact@v4
        with:
          path: dist
          pattern: artifacts-*
          merge-multiple: true
      - name: Pin the release's digests into the wrapper
        # The whole point of the wrapper's fail-closed install: after this the
        # digest a consumer checks against ships inside the npm tarball, rather
        # than being fetched from the host serving the bytes it vouches for.
        shell: bash
        run: |
          cd dist && cat ./*.sha256 > SHA256SUMS && cd ..
          ./tools/npm-pin-digests dist
      - shell: bash
        run: ./tools/ci-npm
      - name: The wrapper's version is the tag
        shell: bash
        env:
          TAG: ${{ inputs.tag || github.ref_name }}
        run: |
          version=$(node -p 'require("./npm/package.json").version')
          expected="$(node -p 'require("./npm/package.json").x0k.tagPrefix')$version"
          if [ "$TAG" != "$expected" ]; then
            echo "error: tag $TAG does not name the wrapper's version ($expected)" >&2
            exit 1
          fi
      - name: Publish the wrapper
        # The token is the one secret this lane needs. Without it the binary
        # release still happened; only the wrapper is skipped, and loudly.
        shell: bash
        working-directory: npm
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: |
          if [ -z "${NODE_AUTH_TOKEN:-}" ]; then
            echo "note: NPM_TOKEN is not set — skipping the npm publish" >&2
            exit 0
          fi
          npm publish --provenance --access {access}
"#;
```

### The installer

The npm wrapper asks its reader for Node and asks its publisher for a
registry account, a token, and a second package to version beside the
crates. The binaries it delivers are already on the release, attested,
with one `SHA256SUMS` beside them, and all the wrapper adds is a
decision — which of those archives is this machine's — and a refusal
when the archive is not the one the sums list. That is a shell script,
and a shell script is on every machine the Unix targets name. So the
installer is the postinstall's logic in POSIX `sh`, carried *as a
release asset* rather than published anywhere: the release workflow
copies `install.sh` into the release beside the archives, so
`releases/latest/download/install.sh` is always the script that
belongs to the latest binaries, and a stable URL elsewhere is a
redirect to it rather than a copy that has to be kept in step.

Its checks are the wrapper's, in the wrapper's order, with the one
difference stated rather than hidden. **The digest is the release's
own `SHA256SUMS`**, fetched from the same release as the archive — the
claim the wrapper makes only when it has no pinned digest, and says out
loud is the weaker one. It catches a truncated or corrupted download and
an archive replaced without its sums; it does not catch a release whose
sums were replaced with it. **The build provenance** is what does, and
the script runs `gh attestation verify` when the GitHub CLI is present
and signed in, and refuses on a failed verification exactly as the
wrapper does. A `gh` that is installed but signed out is not a failed
verification — it exits 4 and prints `gh auth login` before asking the
API anything (measured 2026-09-25) — so the script asks `gh auth status`
first and treats a signed-out `gh` like an absent one: one line saying
the provenance was not checked, and the command that checks it. A
mismatch or a failed verification exits non-zero before the install
directory is created, so nothing is ever half-installed.

The rest is the ordinary contract of a `curl | sh` script, each piece a
refusal someone would otherwise meet as a stack of shell errors. The
machine resolves through `uname` to the first declared triple it can
run — musl before glibc on Linux, because the static binary runs on
both, and the native Apple-silicon binary for a shell running under
Rosetta — and an undeclared machine, Windows included, is refused with
the two ways that remain: the release page and `cargo install --git`.
`curl` is preferred and `wget` is the fallback; `sha256sum` and
`shasum -a 256` are both accepted, and a machine with neither is refused
rather than installed unchecked. The binaries go to
`<PREFIX>_INSTALL_DIR`, by default `~/.local/bin`, with no `sudo`, and
the last lines say what was installed, where, and whether that
directory is on `PATH`. `<PREFIX>_VERSION` pins a release (the default
is the latest), and `<PREFIX>_BASE_URL` replaces
`https://github.com/<owner>/<repo>/releases` with a directory laid out
the same way — which is how the script is exercised against a local
copy of a release without the network. The whole script is one
function called on its last line, so a pipe that is cut halfway runs
nothing, and nothing it starts can read the rest of the script from
the pipe as its own input.

<a name="chunk-installer-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#installer-script`</sub>

```rust {#installer-script}
/// The asset name the installer ships under, at the projection root and on
/// the release. `releases/latest/download/install.sh` resolves to it.
const INSTALLER_ASSET: &str = "install.sh";

/// `install.sh`: the fixed text, with the plan's facts written in.
fn installer_script(plan: &PrebuiltPlan, installer: &InstallerPlan) -> String {
    let bins: Vec<&str> = plan.binary_crates.keys().map(String::as_str).collect();
    let crates: BTreeSet<&str> = plan.binary_crates.values().map(String::as_str).collect();
    INSTALL_SH
        .replace("{env}", &installer.env_prefix)
        .replace("{project}", &installer.project)
        .replace("{release_base}", &installer.release_base)
        .replace("{asset_prefix}", &plan.asset_prefix)
        .replace("{tag_prefix}", &plan.tag_prefix)
        .replace("{targets}", &installer.targets.join(" "))
        .replace("{bins}", &bins.join(" "))
        .replace("{crates}", &crates.into_iter().collect::<Vec<_>>().join(" "))
}
```

The script is the one emitted text a stranger runs without reading, so
it is written to be read: every refusal is a sentence, and every
sentence says what was not done.

<a name="chunk-installer-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#installer-text`</sub>

```rust {#installer-text}
/// `install.sh` — fetch, verify and install this machine's release archive.
const INSTALL_SH: &str = r##"#!/bin/sh
# Install this repository's prebuilt binaries from its GitHub release:
#
#   curl -fsSL {release_base}/latest/download/install.sh | sh
#
# Resolves this machine to one of the release's archives, downloads it and
# the release's SHA256SUMS, and refuses (non-zero exit, nothing installed)
# unless the archive's SHA-256 is the one SHA256SUMS lists. Where the GitHub
# CLI is installed and signed in, it also checks the archive's build
# provenance, and refuses if that does not verify. No sudo: the binaries go to
# a directory you own.
#
#   {env}_VERSION       the release to install, e.g. 0.1.2 (default: latest)
#   {env}_INSTALL_DIR   where the binaries go (default: $HOME/.local/bin)
#   {env}_ATTESTATION   check (default) or skip: whether to run
#                       `gh attestation verify` when gh is available
#   {env}_BASE_URL      for testing: a URL laid out like, and used in place of,
#                       {release_base}
#
# Generated by the repository projector. POSIX sh: dash, bash, busybox ash and
# macOS /bin/sh all run it.
set -eu

# Everything is one function, called on the last line: a download cut off
# halfway runs nothing, and no command below can read the rest of this script
# from the pipe as its own input.
main() {
  project="{project}"
  asset_prefix="{asset_prefix}"
  tag_prefix="{tag_prefix}"
  targets="{targets}"
  bins="{bins}"
  base="${{env}_BASE_URL:-{release_base}}"
  base="${base%/}"
  version="${{env}_VERSION:-}"
  install_dir="${{env}_INSTALL_DIR:-$HOME/.local/bin}"
  attestation="${{env}_ATTESTATION:-check}"
  releases_page="https://github.com/$project/releases"
  from_source="cargo install --git https://github.com/$project {crates}"

  # Read the dial before anything is fetched: a misspelt value refuses at
  # once, not after a download whose result it would have governed.
  case "$attestation" in
    check | skip) ;;
    *) fail "{env}_ATTESTATION must be check or skip (got '$attestation')" ;;
  esac

  # --- which archive is this machine's ---
  os=$(uname -s)
  arch=$(uname -m)
  case "$arch" in
    x86_64 | amd64) arch=x86_64 ;;
    aarch64 | arm64) arch=aarch64 ;;
  esac
  case "$os" in
    Linux)
      # musl first: the static binary runs on a glibc system too.
      candidates="$arch-unknown-linux-musl $arch-unknown-linux-gnu" ;;
    Darwin)
      # A shell under Rosetta reports x86_64 on Apple silicon; the native
      # binary is the one to install when the release carries it.
      if [ "$arch" = x86_64 ] && [ "$(sysctl -n hw.optional.arm64 2>/dev/null || true)" = 1 ]; then
        candidates="aarch64-apple-darwin x86_64-apple-darwin"
      else
        candidates="$arch-apple-darwin"
      fi ;;
    MINGW* | MSYS* | CYGWIN* | Windows_NT)
      fail "install.sh does not cover Windows. Take the .zip for your machine from $releases_page, or build from source: $from_source" ;;
    *) candidates="" ;;
  esac
  target=""
  for candidate in $candidates; do
    case " $targets " in
      *" $candidate "*) target="$candidate"; break ;;
    esac
  done
  if [ -z "$target" ]; then
    fail "no prebuilt binary for $os $(uname -m); this release carries $targets. See $releases_page, or build from source: $from_source"
  fi

  # --- where it lives ---
  if [ -n "$version" ]; then
    case "$version" in
      "$tag_prefix"*) tag="$version" ;;
      *) tag="$tag_prefix$version" ;;
    esac
    url="$base/download/$tag"
  else
    tag="latest"
    url="$base/latest/download"
  fi
  asset="$asset_prefix-$target.tar.gz"

  # --- the tools this needs, each with a fallback or a refusal ---
  if command -v curl >/dev/null 2>&1; then
    fetcher=curl
  elif command -v wget >/dev/null 2>&1; then
    fetcher=wget
  else
    fail "neither curl nor wget is installed; one of them is needed to download $asset"
  fi
  if command -v sha256sum >/dev/null 2>&1; then
    hasher=sha256sum
  elif command -v shasum >/dev/null 2>&1; then
    hasher=shasum
  else
    fail "neither sha256sum nor shasum is installed, so $asset cannot be checked; refusing to install it unchecked"
  fi

  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  trap 'exit 1' HUP INT TERM

  say "downloading $asset ($tag) from $url"
  fetch "$url/$asset" "$tmp/$asset" || fail "could not download $url/$asset"
  fetch "$url/SHA256SUMS" "$tmp/SHA256SUMS" || fail "could not download $url/SHA256SUMS"

  # --- the digest: fail closed ---
  want=$(awk -v a="$asset" '$2 == a || $2 == "*" a { print $1; exit }' "$tmp/SHA256SUMS")
  if [ -z "$want" ]; then
    fail "$asset is not listed in SHA256SUMS; refusing to install. Nothing was written to $install_dir."
  fi
  got=$(digest "$tmp/$asset")
  if [ "$got" != "$want" ]; then
    fail "SHA-256 mismatch for $asset: SHA256SUMS lists $want, the download is $got. Refusing to install; nothing was written to $install_dir."
  fi
  say "SHA-256 matches SHA256SUMS ($got)"

  # --- the build provenance: fail closed where it can be checked ---
  check="gh attestation verify $asset --repo $project"
  if [ "$attestation" = skip ]; then
    say "build provenance NOT checked ({env}_ATTESTATION=skip); to check it, download $asset and run: $check"
  elif ! command -v gh >/dev/null 2>&1; then
    say "build provenance not checked (gh is not installed); to check it, download $asset and run: $check"
  elif ! gh auth status >/dev/null 2>&1 </dev/null; then
    say "build provenance not checked (gh is not signed in); to check it, run gh auth login, download $asset and run: $check"
  elif gh attestation verify "$tmp/$asset" --repo "$project" </dev/null >&2; then
    say "build provenance verified: $asset was built by $project's release workflow"
  else
    fail "the build provenance of $asset did not verify; refusing to install, nothing was written to $install_dir. If you believe the release is good, run $check yourself before setting {env}_ATTESTATION=skip."
  fi

  # --- unpack, then install: nothing is written until every check passed ---
  mkdir "$tmp/unpacked"
  tar -xzf "$tmp/$asset" -C "$tmp/unpacked" || fail "could not unpack $asset"
  for bin in $bins; do
    [ -f "$tmp/unpacked/$bin" ] || fail "$asset does not contain $bin; refusing to install"
  done
  mkdir -p "$install_dir" || fail "cannot create $install_dir; set {env}_INSTALL_DIR to a directory you can write"
  for bin in $bins; do
    staged="$install_dir/.$bin.install.$$"
    cp "$tmp/unpacked/$bin" "$staged" || fail "cannot write to $install_dir"
    chmod 755 "$staged"
    mv -f "$staged" "$install_dir/$bin"
  done

  # --- what happened ---
  printf 'installed from %s (%s):\n' "$asset" "$tag"
  for bin in $bins; do
    reported=$("$install_dir/$bin" --version </dev/null 2>/dev/null | head -n 1 || true)
    printf '  %s  %s\n' "$install_dir/$bin" "$reported"
  done
  case ":${PATH:-}:" in
    *":$install_dir:"*) printf '%s is on your PATH.\n' "$install_dir" ;;
    *) printf '%s is NOT on your PATH; add it, e.g.\n  export PATH="%s:%s"\n' "$install_dir" "$install_dir" "\$PATH" ;;
  esac
}

say() { printf 'install.sh: %s\n' "$*" >&2; }
fail() { say "error: $*"; exit 1; }
fetch() {
  if [ "$fetcher" = curl ]; then
    curl -fsSL -o "$2" "$1"
  else
    wget -q -O "$2" "$1"
  fi
}
# `sha256sum` on Linux, `shasum -a 256` on macOS; both print the digest first.
digest() {
  if [ "$hasher" = sha256sum ]; then
    sha256sum "$1" | awk '{ print $1 }'
  else
    shasum -a 256 "$1" | awk '{ print $1 }'
  fi
}

main "$@"
"##;
```

The workflow step is the whole of the installer's place in the release:
it rides in the job that already holds every archive, after
`SHA256SUMS` is assembled — the script is not one of the archives the
sums vouch for — and before the attestation, which covers it like any
other asset. A runner without `shellcheck` still releases; the check is
a guard on the text, not a gate on the binaries.

<a name="chunk-installer-step-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#installer-step-text`</sub>

```rust {#installer-step-text}
/// The release job's installer step, spliced in when one is declared.
const INSTALLER_STEP: &str = r#"      # The installer rides the release whose archives it installs, so
      # `releases/latest/download/install.sh` is always the latest binaries'
      # script. Copied in after SHA256SUMS (it is not one of the archives the
      # sums vouch for) and before the attestation, which covers it too.
      - name: Attach the installer
        shell: bash
        run: |
          if command -v shellcheck >/dev/null 2>&1; then
            shellcheck -s sh install.sh
          else
            echo "note: shellcheck is not on this runner; install.sh is attached unlinted" >&2
          fi
          cp install.sh dist/install.sh
"#;
```

## Revisions and git

Both identifiers come from one snapshot. In a jj workspace, the working-copy
commit captures the actual source tree, including uncommitted edits. An empty
working-copy commit with one parent uses that parent's pair: the tree is
identical and the landed revision remains addressable. A plain Git
checkout supplies HEAD only when clean: a dirty Git tree has no recorded
immutable snapshot, so both identifiers remain empty.

<a name="chunk-current-corpus-rev"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#current-corpus-rev`</sub>

```rust {#current-corpus-rev}
/// One coherent snapshot identity; never attribute a dirty tree to its parent.
fn current_corpus_revision(workspace: &Path) -> (String, String) {
    if let Ok(out) = std::process::Command::new("jj")
        .current_dir(workspace)
        .args(["--no-pager", "log", "-r", "@", "--no-graph", "-T",
            "if(empty && parents.len() == 1, parents.map(|p| p.change_id() ++ \"\\n\" ++ p.commit_id()).join(\"\"), change_id ++ \"\\n\" ++ commit_id)"])
        .output()
    {
        if out.status.success() {
            if let Some((change, commit)) = String::from_utf8_lossy(&out.stdout).trim().split_once('\n') {
                if !change.is_empty() && !commit.is_empty() {
                    return (change.to_string(), commit.to_string());
                }
            }
        }
    }
    let clean = std::process::Command::new("git").current_dir(workspace)
        .args(["status", "--porcelain"]).output()
        .is_ok_and(|out| out.status.success() && out.stdout.is_empty());
    if clean {
        if let Ok(out) = std::process::Command::new("git").current_dir(workspace)
            .args(["rev-parse", "HEAD"]).output() {
            if out.status.success() {
                let commit = String::from_utf8_lossy(&out.stdout).trim().to_string();
                return (commit.clone(), commit);
            }
        }
    }
    (String::new(), String::new())
}
```

<a name="chunk-current-corpus-commit"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#current-corpus-commit`</sub>

```rust {#current-corpus-commit}
// Revision and commit must be resolved together by current_corpus_revision.
```

Git is driven through the binary with a fixed committer identity, so a
projection's commits are recognizably the projector's. The commit
message is the navigable link back into the corpus: the subject names
the publication and change id, the trailers carry the immutable commit
and — on a re-projection — the previous projection's pair.

<a name="chunk-git-run-and-commit"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#git-run-and-commit`</sub>

```rust {#git-run-and-commit}
/// Run one git command in `output_dir`, failing on a non-zero exit.
fn git_run(output_dir: &Path, args: &[&str]) -> Result<()> {
    let status = std::process::Command::new("git")
        .current_dir(output_dir)
        .args(args)
        .status()
        .with_context(|| format!("git {:?}", args))?;
    if !status.success() {
        bail!("git {:?} failed", args);
    }
    Ok(())
}

/// `git commit` with the projector's fixed identity.
fn git_commit(output_dir: &Path, message: &str) -> Result<()> {
    git_run(
        output_dir,
        &[
            "-c",
            "user.name=0k-dot-computer",
            "-c",
            "user.email=hello@0k.computer",
            "commit",
            "-q",
            "-m",
            message,
        ],
    )
}
```

<a name="chunk-projection-message"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#projection-message`</sub>

```rust {#projection-message}
/// Commit message for a projection: subject names the publication and the
/// corpus revision; the body carries the immutable corpus commit and the
/// previous projection's revision and commit, so the projected history is
/// navigable back into the corpus.
fn projection_message(publication_uri: &str, report: &RepoProjectReport, initial: bool) -> String {
    let rev = if report.corpus_rev.is_empty() {
        "(unknown corpus rev)".to_string()
    } else {
        report.corpus_rev.clone()
    };
    let mut msg = if initial {
        format!("Initial projection of {publication_uri} at {rev}")
    } else {
        format!("Projection of {publication_uri} at {rev}")
    };
    msg.push_str("\n\nCorpus-Rev: ");
    msg.push_str(&rev);
    if !report.corpus_commit.is_empty() {
        msg.push_str("\nCorpus-Commit: ");
        msg.push_str(&report.corpus_commit);
    }
    if let Some(prev) = &report.previous_corpus_rev {
        msg.push_str("\nPrevious-Corpus-Rev: ");
        msg.push_str(prev);
    }
    if let Some(prev) = &report.previous_corpus_commit {
        msg.push_str("\nPrevious-Corpus-Commit: ");
        msg.push_str(prev);
    }
    msg.push('\n');
    msg
}
```

<a name="chunk-git-init-and-reproject"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#git-init-and-reproject`</sub>

```rust {#git-init-and-reproject}
/// Fresh repository: `git init` + the root commit.
fn git_init_commit(output_dir: &Path, publication_uri: &str, report: &RepoProjectReport) -> Result<()> {
    git_run(output_dir, &["init", "-q"])?;
    git_run(output_dir, &["add", "-A"])?;
    git_commit(output_dir, &projection_message(publication_uri, report, true))
}

/// Existing repository: stage the re-projection and commit it on top of the
/// current history. Returns `false` (and commits nothing) when the tree is
/// unchanged, so an idle re-publish leaves no empty commit.
fn git_commit_projection(
    output_dir: &Path,
    publication_uri: &str,
    report: &RepoProjectReport,
) -> Result<bool> {
    git_run(output_dir, &["add", "-A"])?;
    let out = std::process::Command::new("git")
        .current_dir(output_dir)
        .args(["status", "--porcelain"])
        .output()
        .context("git status --porcelain")?;
    if !out.status.success() {
        bail!("git status --porcelain failed");
    }
    if out.stdout.iter().all(|b| b.is_ascii_whitespace()) {
        tracing::info!(
            corpus_rev = %report.corpus_rev,
            "region_repo.reprojection.unchanged"
        );
        return Ok(false);
    }
    git_commit(output_dir, &projection_message(publication_uri, report, false))?;
    Ok(true)
}
```

## The emitted texts

The license bodies, the CI script, its two workflow wrappers, and the
generated-file guard are committed into every projection, verbatim but
for the steps the publication's build policy adds or leaves out.

<a name="chunk-license-texts"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#license-texts`</sub>

```rust {#license-texts}
const MIT_LICENSE: &str = r#"MIT License

Copyright (c) {copyright}

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
"#;

const APACHE_PLACEHOLDER: &str = "Apache License 2.0\n\n\
This is a placeholder. Before publication, replace this file with the canonical\n\
Apache License 2.0 text from https://www.apache.org/licenses/LICENSE-2.0.txt\n";

const MPL_PLACEHOLDER: &str = "Mozilla Public License Version 2.0\n\n\
This is a placeholder. Before publication, replace this file with the canonical\n\
MPL-2.0 text from https://www.mozilla.org/media/MPL/2.0/index.txt\n";

/// Any other SPDX identifier's placeholder, `{id}` the identifier.
const SPDX_PLACEHOLDER: &str = "{id}\n\n\
This is a placeholder. Before publication, replace this file with the canonical\n\
{id} text from https://spdx.org/licenses/{id}.html\n";
```

<a name="chunk-ci-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#ci-script`</sub>

```rust {#ci-script}
// The forge-agnostic CI entry point committed into the projected repo. Any
// runner — GitHub Actions, a bare cron job, a pre-push hook — calls this one
// script; the emitted workflow files are thin wrappers over it. It is
// assembled by [`ci_script`] from the pieces below, in this order.
const CI_SHEBANG: &str = "#!/bin/sh\n";

/// What the script proves, for a projection that is a Cargo workspace.
const CI_PURPOSE_CARGO: &str = r#"# Forge-agnostic CI for this projected repo: build, test, and prove the
# committed @generated code is byte-identical to a fresh tangle of the
# literate sources. Any runner calls this script; nothing here is specific
# to a hosting forge.
"#;

/// What the script proves, for a projection that ships no crate.
const CI_PURPOSE_DOCUMENTS: &str = r#"# Forge-agnostic CI for this projected repo: prove the committed
# @generated files are byte-identical to a fresh tangle of the literate
# sources, and that every document reads in the vocabulary it ships with.
# Any runner calls this script; nothing here is specific to a hosting forge.
"#;

/// The Cargo half: build, test, lint, document.
const CI_CARGO_STEPS: &str = r#"# `--locked`: Cargo.lock is committed, and a lock cargo would rewrite is
# drift the diff below must see, not silently absorb. Each step covers the
# workspace's default members: a crate the manifest leaves out of
# `default-members` ships, and is built where its system libraries are.
cargo build --locked
cargo test --locked
# Lints, warnings denied. Two defect classes this closes. First, an item newer
# than the `rust-version` the manifests declare: clippy's `incompatible_msrv`
# is the only thing in this repository that checks that claim, so without this
# step the MSRV is a comment. Second, ordinary lint rot in code a reader is
# invited to read as documentation.
cargo clippy --locked --all-targets -- -D warnings
# The prose ships as the crate documentation, so a link in it that resolves to
# nothing is a broken promise, not a cosmetic warning.
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps
"#;

/// The released tangler, for a projection that does not carry its source.
/// `{version}` is the version that made the projection.
const CI_INSTALL_TANGLER: &str = r#"# The tangler. This repository does not carry its source, so CI runs the
# x0k-tangle release this projection was made with, installed under target/
# by the release's own installer, which refuses an archive whose SHA-256 the
# release's SHA256SUMS does not list. FOLIO_VERSION moves the pin;
# X0K_TANGLE names a tangler already installed.
FOLIO_VERSION="${FOLIO_VERSION:-{version}}"
tangler="${X0K_TANGLE:-}"
if [ -z "$tangler" ]; then
  tangler="$PWD/target/x0k-folio-$FOLIO_VERSION/x0k-tangle"
  if [ ! -x "$tangler" ]; then
    curl -fsSL https://0k.computer/folio/install.sh |
      FOLIO_VERSION="$FOLIO_VERSION" FOLIO_INSTALL_DIR="${tangler%/*}" sh
  fi
fi
if [ ! -x "$tangler" ]; then
  echo "error: no x0k-tangle at $tangler (installing x0k-folio $FOLIO_VERSION failed)" >&2
  exit 1
fi
"#;

/// The re-tangle, by the tangler built from this repository's source.
const CI_RETANGLE_FROM_SOURCE: &str = r#"# Re-tangle every literate document (the tangler discovers the ones with a
# tangle configuration). A tangle failure fails CI — it is never swallowed.
# `cargo run` finds the binary wherever CARGO_TARGET_DIR put it.
"#;

/// The re-tangle, by the installed tangler.
const CI_RETANGLE: &str = r#"# Re-tangle every literate document (the tangler discovers the ones with a
# tangle configuration). A tangle failure fails CI — it is never swallowed.
"#;

/// The read-only check, for a projection carrying a vocabulary of its own
/// or a `from=` mirror.
const CI_CHECK: &str = r#"# Read every document's header in the vocabulary this repository ships, and
# every `from=` mirror against the source it quotes: a term no module
# declares, or a mirror that no longer shows what its source holds, fails.
"#;

/// The drift gate every projection ends on.
const CI_CLEAN_TREE: &str = r#"# The committed @generated code and .tangle-map.json sidecars must be exactly
# what the tangler just wrote: any modified or untracked file is drift.
if [ -n "$(git status --porcelain)" ]; then
  echo "error: re-tangling the literate sources changed the tree:" >&2
  git status --porcelain >&2
  git --no-pager diff >&2
  exit 1
fi
"#;

/// `tools/ci`'s first step when the publication pins Git revisions.
const CI_GIT_PIN_STEP: &str = "sh tools/check-git-pins\n";

/// `tools/ci`'s `cargo deny` step, when the publication states a
/// supply-chain policy.
const CI_SUPPLY_CHAIN_STEP: &str = r#"# Supply-chain policy (deny.toml): advisories, licences, duplicate bans,
# sources. cargo-deny is the ONLY check here that can see YANKED crates —
# cargo-audit needs a git-format registry index and cargo has defaulted to the
# sparse one since 1.70 — so this is the mechanized guard on both the yanked
# check and the licence story of an MIT release, not belt-and-braces.
#
# Guarded twice, because neither failure mode is a policy finding: absent
# tooling is a skip, and a failure to FETCH the advisory database is a skip
# too. Somebody cloning this repo on a flaky network must not see a red CI run
# that says nothing about the code. An actual finding IS a hard failure —
# `check` runs `--offline` against the database `fetch` just proved it has.
if command -v cargo-deny >/dev/null 2>&1; then
  if cargo deny fetch; then
    cargo deny --offline check
  else
    echo "note: skipping cargo-deny — could not fetch the advisory database" >&2
  fi
else
  echo "note: skipping cargo-deny (install it: cargo install cargo-deny)" >&2
fi
"#;
```

The Git pin check is the fourth emitted text, a template the
publication's pins fill: `{allowed}` is the lockfile `source` of each
pin, and `{unpinned}` the test that a resolved source is none of them.
The supply-chain policy it sits beside is not an emitted text at all —
it is the publication's own `deny.toml`, tangled from the publication
([§ "The publication's build policy"](#the-publications-build-policy)).

<a name="chunk-deny-config"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#deny-config`</sub>

```rust {#deny-config}
/// `tools/check-git-pins` — refuses a `Cargo.lock` resolving any Git source
/// but the publication's pinned revisions. `cargo deny` matches Git URLs, not
/// an exact commit; with Cargo's locked checks this pins both the direct
/// manifests and the resolved Git closure. Filled by [`git_pin_check`].
const GIT_PIN_CHECK: &str = r#"#!/bin/sh
set -eu
awk -v allowed='{allowed}' '
/^[[:space:]]*source[[:space:]]*=[[:space:]]*"git\+/ {
    source = $0
    sub(/^[^"]*"/, "", source)
    sub(/"[[:space:]]*$/, "", source)
    if ({unpinned}) {
        print "error: Cargo.lock contains an unapproved Git source or revision" > "/dev/stderr"
        failed = 1
    }
}
END { exit failed }
' Cargo.lock
"#;
```

<a name="chunk-toolchain-file"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#toolchain-file`</sub>

```rust {#toolchain-file}
/// The toolchain `tools/ci` and every contributor run on. Pinned so a green
/// run means the same thing everywhere; the floor a reader may build with is
/// the separate `rust-version` claim, checked by the clippy step.
const TOOLCHAIN_FILE: &str = r#"# The toolchain this repository is built and tested on. Pinned so that a CI
# run and a local `tools/ci` run are the same build.
#
# This is the CEILING. The FLOOR — the oldest Rust that can build this
# repository — is `rust-version` in the workspace Cargo.toml, and `tools/ci`
# proves it: clippy's `incompatible_msrv` lint fails on any item stable later
# than that version.
[toolchain]
channel = "{channel}"
components = ["clippy"]
"#;
```

<a name="chunk-workflow-wrappers"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#workflow-wrappers`</sub>

```rust {#workflow-wrappers}
const CI_WORKFLOW: &str = r#"name: ci
on:
  push:
  pull_request:
{schedule}jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./tools/ci
{supply_chain_job}"#;

/// The workflow's timer, when the publication states a supply-chain policy.
const CI_WORKFLOW_SCHEDULE: &str = r#"  schedule:
    # A new advisory invalidates a dependency graph that nothing has changed,
    # so supply-chain runs on a timer as well as on every push.
    - cron: "0 6 * * 1"
"#;

/// The workflow's `cargo deny` job, when the publication states a
/// supply-chain policy.
const CI_WORKFLOW_SUPPLY_CHAIN_JOB: &str = r#"  supply-chain:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      # `tools/ci` skips cargo-deny when it is not installed, so that a clone
      # builds without it. CI is where the policy has to actually run, so this
      # job installs it and fails on a finding. Separate job: it is slower than
      # the build, and parallel means it costs the fast signal nothing.
      - run: cargo install cargo-deny --locked
      - run: cargo deny check
"#;

const GUARD_WORKFLOW: &str = r#"name: guard-generated
on: [pull_request]
jobs:
  guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - run: ./tools/x0k-guard-generated "${{ github.event.pull_request.base.sha }}" "${{ github.sha }}"
"#;
```

<a name="chunk-guard-script"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#guard-script`</sub>

```rust {#guard-script}
const GUARD_SCRIPT: &str = r#"#!/bin/sh
# Reject PR edits to @generated files. Generated code is not an edit surface —
# edit the literate .md the file's header points to; the code is re-tangled from
# it on the next publish.
set -eu
base="${1:-HEAD~1}"
head="${2:-HEAD}"
fail=0
for f in $(git diff --name-only "$base" "$head"); do
  [ -f "$f" ] || continue
  grep -Iq . "$f" || continue  # skip binary files
  first=$(head -n1 "$f" 2>/dev/null || true)
  case "$first" in
    *"@generated by x0k-tangle"*"DO NOT EDIT"*)
      src=$(printf '%s\n' "$first" | sed -n 's/.* from \(.*\) — DO NOT EDIT.*/\1/p')
      echo "error: $f is generated${src:+ from $src} and cannot be edited directly."
      echo "       edit the literate document instead; the code is regenerated on the next publish."
      fail=1
      ;;
  esac
done
exit $fail
"#;
```

### The MkDocs hook

A folio document is Markdown, and a reader should be able to put it into
the site generator they already use and see its fenced blocks as code.
GitHub and Docusaurus read a fence's language as the first word of its
info string and keep the rest as metadata, so they show folio's blocks as
written. Python-Markdown, under MkDocs, does not: both of its fence
extensions, `fenced_code` and `pymdownx.superfences`, accept an opening of
a language and an optional attribute list in braces, and nothing else. A
typed block's opening, `turtle folio:document` or `turtle folio:graph`, is
a language and a marker word, so neither reads it as a fence: the block
falls through to inline code, and on a full page the prose after it runs
into it. `fenced_code` refuses a chunk's opening,
`python {#backoff from="pkg/retry.py"}`, the same way; `superfences`
accepts it.

The format does not change to suit one renderer. The projection ships a
hook for MkDocs' own `hooks:` setting instead. It runs on each page's
Markdown before the fence extension does and rewrites folio's fence
openings into the form both extensions read: a typed block becomes a plain
fence of its language, and a chunk becomes `{.python #backoff}`, code in
its language under the chunk's id, with the attributes that say where the
code came from left out of the page. Nothing else moves. It finds fences
the way CommonMark does — a run of three or more backticks or tildes
indented at most three spaces, closed by a run of the same character at
least as long — so a fence inside a longer fence is content, and a line
indented four spaces, which is indented code, is never an opening. A fence
nested in a list item under four or more spaces is left as written; folio
puts none there.

A page may hide its header: `folio_header: hide` in its front matter, or
under `extra:` for the whole site, with the page's own setting winning.
Then the page's first fenced block, when its info string is exactly
`turtle folio:document`, is dropped with everything in it. Only the
header: a graph block is part of what the page says, not what the
document claims about itself.

The hook is tangled into this crate beside the module, compiled into the
projector, and committed into every projection as `tools/mkdocs_folio.py`,
without the `@generated` line its tangled copy carries. The corpus's
publication gate builds a fixture with it under both fence extensions, and
without it to show the gap it closes, before any projection goes out.

<a name="chunk-mkdocs-hook"></a><sub>[`templates/mkdocs_folio.py`](../../crates/x0k-tangle/templates/mkdocs_folio.py) · `#mkdocs-hook`</sub>

```python {#mkdocs-hook file="templates/mkdocs_folio.py"}
"""MkDocs hook: show a folio document's fenced blocks as code.

Python-Markdown accepts a fence opening of a language and, optionally, an
attribute list in braces. folio writes two other forms, and both fall through
to inline code that runs on into the prose after the block:

- a typed block, ``turtle folio:document`` (the header) or
  ``turtle folio:graph``: a language and a marker word;
- a chunk, ``python {#backoff from="pkg/retry.py" symbol="Backoff.next"}``:
  a language and then the attributes.

This hook rewrites those openings before Markdown runs, and nothing else:
a typed block becomes a plain ``turtle`` fence, and a chunk becomes
``{.python #backoff}``, which pymdownx.superfences and fenced_code both read
as Python code with the chunk's id. The other attributes name where the
code came from and are not shown. Fences inside another fence, and indented
code, are left alone.

Copy this file into your site and name it in ``mkdocs.yml``, by its path
relative to that file::

    hooks:
      - mkdocs_folio.py

To drop the header instead of showing it, set ``folio_header: hide`` in a
page's front matter, or under ``extra:`` for the whole site; a page's own
setting wins. Only the page's first fenced block is dropped, and only when its
info string is exactly ``turtle folio:document``.
"""

import re

_OPENING = re.compile(r"^( {0,3})(`{3,}|~{3,})(.*?)\s*$")
_TYPED = re.compile(r"^([\w+.-]+)[ \t]+[A-Za-z][\w-]*:[\w/-]+$")
_CHUNK = re.compile(r"^([\w+.-]+)[ \t]*\{[ \t]*#([^\s}\"']+)[^}]*\}$")
_HEADER = "turtle folio:document"


def _closes(line, fence):
    match = _OPENING.match(line.rstrip("\r\n"))
    return (
        match is not None
        and match.group(2)[0] == fence[0]
        and len(match.group(2)) >= len(fence)
        and match.group(3) == ""
    )


def _opening(indent, fence, info):
    typed = _TYPED.match(info)
    if typed:
        return f"{indent}{fence}{typed.group(1)}"
    chunk = _CHUNK.match(info)
    if chunk:
        return f"{indent}{fence}{{.{chunk.group(1)} #{chunk.group(2)}}}"
    return None


def rewrite(markdown, drop_header=False):
    """Return ``markdown`` with folio's fence openings in a form Markdown reads."""
    out = []
    fence = None  # the opening run of the fence we are inside, if any
    dropping = False
    seen_fence = False
    for line in markdown.splitlines(keepends=True):
        if fence is not None:
            if _closes(line, fence):
                fence = None
                if dropping:
                    dropping = False
                    continue
            if not dropping:
                out.append(line)
            continue
        match = _OPENING.match(line.rstrip("\r\n"))
        if match is None or (match.group(2)[0] == "`" and "`" in match.group(3)):
            out.append(line)
            continue
        indent, fence, info = match.groups()
        first, seen_fence = not seen_fence, True
        if drop_header and first and info == _HEADER:
            dropping = True
            continue
        opening = _opening(indent, fence, info)
        if opening is None:
            out.append(line)
        else:
            ending = line[len(line.rstrip("\r\n")):]
            out.append(opening + ending)
    return "".join(out)


def on_page_markdown(markdown, page, config, files):
    setting = page.meta.get("folio_header", (config.get("extra") or {}).get("folio_header"))
    return rewrite(markdown, drop_header=setting == "hide")
```

<a name="chunk-mkdocs-hook-text"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#mkdocs-hook-text`</sub>

```rust {#mkdocs-hook-text}
/// The hook above, as the projector commits it into `tools/mkdocs_folio.py`.
const MKDOCS_HOOK: &str = include_str!("../templates/mkdocs_folio.py");
```

## Tests

The license-expression reader is the one piece of this module with
enough cases to pin in-module: a single identifier yields a single
body, the dual expression yields both in declaration order, a
parenthesized expression is read through, and an unknown identifier —
`MIT-0` is the trap the substring match would have fallen into — or a
`WITH` exception refuses. MIT carries its notice line, dated with the
year it was given and naming the holder, and refuses without one; the
year reader is checked against a date whose year is not in doubt.

<a name="chunk-tests"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#tests`</sub>

`````rust {#tests}
#[cfg(test)]
mod tests {
    use super::*;

    const HOLDER: Option<&str> = Some("0k.computer");

    /// A chapter whose crate directory holds no Cargo manifest, a web
    /// package's say, has no manifest to project, and crosses as it is.
    #[test]
    fn a_chapter_no_cargo_crate_owns_has_no_manifest_to_project() {
        let out = tempfile::tempdir().unwrap();
        std::fs::create_dir_all(out.path().join("apps/page")).unwrap();
        let text = "# A page\n\n```typescript {#entry file=\"src/page.ts\"}\nexport {};\n```\n";
        let projected = project_manifest_chunk(text, "implementation/page.md", Some("apps/page"), "Cargo.toml", out.path()).unwrap();
        assert_eq!(projected, text);
    }

    fn uris(list: &[&str]) -> Vec<String> {
        list.iter().map(|s| s.to_string()).collect()
    }

    /// A severance names one feature of one crate.
    #[test]
    fn severs_reads_the_fragment_as_a_feature() {
        let m = member_names(
            Some(&uris(&[
                "x0k:software-module/x0k-fact-projection#envelope",
                "x0k:software-module/x0k-fact-projection#seam",
            ])),
            "severs",
            &Vocabulary::shipped(),
        )
        .expect("severances parse");
        assert_eq!(
            m.severed,
            vec![
                Severance { krate: "x0k-fact-projection".into(), feature: "envelope".into() },
                Severance { krate: "x0k-fact-projection".into(), feature: "seam".into() },
            ]
        );
        // A severance is not a crate membership: the crate is already in
        // `publishes`, and pushing it here would double-count it.
        assert!(m.crates.is_empty());

        // The header's own spelling: the separator written `%23`.
        let encoded = member_names(
            Some(&uris(&["x0k:software-module/x0k-fact-projection%23envelope"])),
            "severs",
            &Vocabulary::shipped(),
        )
        .expect("an encoded severance parses");
        assert_eq!(
            encoded.severed,
            vec![Severance { krate: "x0k-fact-projection".into(), feature: "envelope".into() }]
        );
    }

    /// A header or graph block using a prefix the published vocabulary does
    /// not predeclare declares it itself in the projected copy; a prefix
    /// both predeclare, one the block declares, one inside a string or an
    /// IRI or a comment, and every other block are left as they were.
    #[test]
    fn a_projected_block_declares_the_prefixes_the_published_vocabulary_lacks() {
        let undeclared = vec![
            ("actor".to_string(), "https://0k.computer/ontology#actor/".to_string()),
            ("software-module".to_string(), "https://0k.computer/ontology#software-module/".to_string()),
            ("test".to_string(), "https://0k.computer/ontology#test/".to_string()),
        ];
        let page = "# Read\n\n```turtle folio:document\ndesign:read a x0k:Design ;\n    x0k:summary \"test:not-a-name\" .\n```\n\n\
            ### Read a line\n\n```turtle folio:graph\naffordance:read_a_line a x0k:Affordance ;\n    \
            x0k:claimedFor actor:human ;\n    x0k:enabledBy software-module:demo-crate ;\n    \
            rdfs:seeAlso <urn:test:x> . # test:also-not\n```\n\n\
            ````turtle folio:graph\n@prefix actor: <https://0k.computer/ontology#actor/> .\naffordance:b a x0k:Affordance ;\n    x0k:claimedFor actor:ai_agent .\n````\n\n\
            ```turtle {#vocab file=\"v.ttl\"}\nx0k:p rdfs:range actor:human .\n```\n\n\
            ```markdown\n```turtle folio:graph\nx0k:q x0k:r actor:quoted .\n```\n```\n";
        let projected = declare_undeclared_prefixes(page, &undeclared);
        let expected = page
            .replacen(
                "```turtle folio:graph\naffordance:read_a_line",
                "```turtle folio:graph\n@prefix actor: <https://0k.computer/ontology#actor/> .\n\
                 @prefix software-module: <https://0k.computer/ontology#software-module/> .\naffordance:read_a_line",
                1,
            );
        assert_eq!(projected, expected);
        // The prefix tables themselves: what the projection must declare is
        // what this build predeclares beyond the published vocabulary.
        assert!(undeclared_prefixes(
            &x0k_ontology::concept_facts::OntologyModel::shipped(),
            x0k_folio::colophon::shipped_prefixes(),
        )
        .is_empty());
    }

    /// A fragment outside `severs` is a mistake to name, not a suffix to
    /// discard.
    ///
    /// This is the shape the projector got WRONG: `member_names` did
    /// `split('#').next()` on every edge, so
    /// `excludes: [x0k:software-module/foo#bar]` excluded the entire crate
    /// `foo` while reading, to whoever wrote it, like a severance of one
    /// feature. Silence in the permissive direction, over a boundary.
    #[test]
    fn a_feature_fragment_outside_severs_refuses() {
        for edge in ["publishes", "excludes", "entryPoint"] {
            let err = member_names(
                Some(&uris(&["x0k:software-module/x0k-folio#plugins"])),
                edge,
                &Vocabulary::shipped(),
            )
            .expect_err("a fragment is only legal under `severs`");
            let msg = err.to_string();
            assert!(msg.contains("only `severs` names a feature"), "{edge}: {msg}");
        }
    }

    /// And a severance without a fragment names the crate, which is
    /// `excludes`'s job and a very different fact.
    #[test]
    fn severs_without_a_fragment_refuses() {
        let err = member_names(
            Some(&uris(&["x0k:software-module/x0k-folio"])),
            "severs",
            &Vocabulary::shipped(),
        )
        .expect_err("a severance needs a feature");
        assert!(err.to_string().contains("carries no `#<feature>` fragment"), "{err}");
    }

    #[test]
    fn license_files_reads_the_expression_not_substrings() {
        let mit = license_files("MIT", HOLDER, 2026).unwrap();
        assert_eq!(mit.iter().map(|(f, _)| f.as_str()).collect::<Vec<_>>(), ["LICENSE-MIT"]);
        assert!(mit[0].1.starts_with("MIT License\n\nCopyright (c) 2026 0k.computer\n"));

        let dual = license_files("MIT OR Apache-2.0", HOLDER, 2026).unwrap();
        assert_eq!(
            dual.iter().map(|(f, _)| f.as_str()).collect::<Vec<_>>(),
            ["LICENSE-MIT", "LICENSE-APACHE"]
        );

        let parenthesized = license_files("(MIT OR Apache-2.0) AND MPL-2.0", HOLDER, 2026).unwrap();
        assert_eq!(
            parenthesized.iter().map(|(f, _)| f.as_str()).collect::<Vec<_>>(),
            ["LICENSE-MIT", "LICENSE-APACHE", "LICENSE-MPL"]
        );
    }

    /// Any SPDX identifier is the publisher's to name. One the projector
    /// carries no text for gets its own file holding a placeholder that
    /// names the canonical text — and `MIT-0` is still not `MIT`.
    #[test]
    fn any_spdx_identifier_gets_its_own_file_and_never_another_s_text() {
        let mit0 = license_files("MIT-0", None, 2026).unwrap();
        assert_eq!(mit0.iter().map(|(f, _)| f.as_str()).collect::<Vec<_>>(), ["LICENSE-MIT-0"]);
        assert!(mit0[0].1.starts_with("MIT-0\n\nThis is a placeholder."), "{}", mit0[0].1);
        assert!(mit0[0].1.contains("https://spdx.org/licenses/MIT-0.html"), "{}", mit0[0].1);
        assert!(!mit0[0].1.contains("Permission is hereby granted"), "never the MIT text");

        let bsd = license_files("BSD-3-Clause or GPL-2.0+", None, 2026).unwrap();
        assert_eq!(
            bsd.iter().map(|(f, _)| f.as_str()).collect::<Vec<_>>(),
            ["LICENSE-BSD-3-Clause", "LICENSE-GPL-2.0+"],
            "either operator spelling joins identifiers"
        );
    }

    #[test]
    fn license_files_refuses_references_exceptions_and_non_identifiers() {
        let err = license_files("LicenseRef-Proprietary", HOLDER, 2026).unwrap_err().to_string();
        assert!(err.contains("LicenseRef-Proprietary"), "{err}");
        let err = license_files("Apache-2.0 WITH LLVM-exception", HOLDER, 2026)
            .unwrap_err()
            .to_string();
        assert!(err.contains("exception"), "{err}");
        let err = license_files("MIT/X11", HOLDER, 2026).unwrap_err().to_string();
        assert!(err.contains("`MIT/X11` is not an SPDX license identifier"), "{err}");
        assert!(license_files("OR", HOLDER, 2026).is_err(), "no identifier at all refuses");
    }

    #[test]
    fn mit_refuses_without_a_copyright_holder() {
        let err = license_files("MIT", None, 2026).unwrap_err().to_string();
        assert!(err.contains("copyright"), "{err}");
        assert!(license_files("MIT", Some("  "), 2026).is_err(), "blank holder refuses");
        // Apache-2.0 alone carries no notice line and needs no holder.
        assert!(license_files("Apache-2.0", None, 2026).is_ok());
    }

    /// An inherited key resolves to what the source workspace declares,
    /// in `toml_edit`'s spacing whatever the source's: the projection does
    /// not churn when somebody reformats the root manifest.
    #[test]
    fn an_inherited_dependency_resolves_to_the_workspace_s_own_value() {
        let root = "[workspace.dependencies]\nanyhow = \"1.0\"\nclap = {version = \"4\", features = [\"derive\"]}\n\n[workspace.dependencies.tracing-subscriber]\nversion = \"0.3\"\nfeatures = [\"env-filter\"]\n"
            .parse::<toml_edit::DocumentMut>()
            .unwrap();
        let packages = SourcePackages {
            workspace: PathBuf::from("/nowhere"),
            roots: BTreeMap::new(),
            workspace_dependencies: root["workspace"]["dependencies"].as_table().cloned(),
            git_pins: Vec::new(),
        };
        assert_eq!(packages.workspace_dependency("anyhow").as_deref(), Some("\"1.0\""));
        assert_eq!(
            packages.workspace_dependency("clap").as_deref(),
            Some("{ version = \"4\", features = [\"derive\"] }")
        );
        assert_eq!(
            packages.workspace_dependency("tracing-subscriber").as_deref(),
            Some("{ version = \"0.3\", features = [\"env-filter\"] }")
        );
        assert_eq!(packages.workspace_dependency("serde"), None);
    }

    #[test]
    fn a_git_pin_is_one_repository_at_one_revision() {
        let pin = GitPin::parse("https://example.org/dep?rev=0123abcd").unwrap();
        assert_eq!(pin.lock_source(), "git+https://example.org/dep?rev=0123abcd#0123abcd");
        for bad in ["https://example.org/dep", "https://example.org/dep?rev=", "?rev=0123", "https://example.org/dep?rev=main~1"] {
            let err = GitPin::parse(bad).unwrap_err().to_string();
            assert!(err.contains("`x0k:gitPin`"), "{bad}: {err}");
        }
    }

    /// Several pins: the check admits each and nothing else.
    #[test]
    fn the_pin_check_admits_every_pin_and_only_the_pins() {
        let pins = [
            GitPin::parse("https://example.org/one?rev=aaaa").unwrap(),
            GitPin::parse("https://example.org/two?rev=bbbb").unwrap(),
        ];
        let dir = tempfile::tempdir().unwrap();
        std::fs::write(dir.path().join("check"), git_pin_check(&pins)).unwrap();
        for (source, admitted) in [
            ("git+https://example.org/one?rev=aaaa#aaaa", true),
            ("git+https://example.org/two?rev=bbbb#bbbb", true),
            ("git+https://example.org/two?rev=aaaa#aaaa", false),
            ("git+https://example.org/one", false),
        ] {
            std::fs::write(
                dir.path().join("Cargo.lock"),
                format!("version = 4\n[[package]]\nname = \"dep\"\nversion = \"0.1.0\"\nsource = \"{source}\"\n"),
            )
            .unwrap();
            let status = std::process::Command::new("sh").arg("check").current_dir(dir.path()).status().unwrap();
            assert_eq!(status.success(), admitted, "{source}");
        }
    }

    #[test]
    fn current_year_is_a_plausible_year() {
        let y = current_year();
        assert!((2026..2200).contains(&y), "{y}");
    }

    /// A document just complete enough to be rendered into the contents page.
    fn doc(rel: &str, title: &str, summary: Option<&str>) -> LiterateDoc {
        let rel = PathBuf::from(rel);
        LiterateDoc {
            id: format!("x0k:implementation/{}", doc_member_key(&rel)),
            rel,
            tangled: true,
            retangle: false,
            crate_name: Some("demo-crate".to_string()),
            title: title.to_string(),
            summary: summary.map(str::to_string),
            presupposes: Vec::new(),
            realizes: Vec::new(),
        }
    }

    /// The page for `docs` under `plan`, with no modules, no affordances,
    /// and no concept pages shipped.
    fn render(docs: &[LiterateDoc], plan: &ContentsPlan) -> Result<String> {
        render_contents(docs, plan, &[], Path::new("ontology/modules"), &[], None, &BTreeMap::new(), &mut Vec::new(), &CorpusLayout::default())
    }

    fn marker_of(text: &str) -> Result<Option<ContentsMarker>> {
        find_contents_marker(&text.split_inclusive('\n').collect::<Vec<_>>())
    }

    #[test]
    fn a_bare_marker_carries_no_plan() {
        let m = marker_of("# R\n\n<!-- x0k:contents -->\n\n## After\n")
            .unwrap()
            .expect("the marker is found");
        assert_eq!((m.start, m.end), (2, 3), "the marker is its own one line");
        assert_eq!(m.plan, ContentsPlan::Spine(Vec::new()));
        assert!(marker_of("# R\n\nno marker here\n").unwrap().is_none());
    }

    #[test]
    fn a_multi_line_marker_carries_one_reading_order_per_area() {
        let m = marker_of("<!-- x0k:contents\ntangle: protocol parsing\nfolio: format\n-->\nafter\n")
            .unwrap()
            .expect("the marker is found");
        assert_eq!((m.start, m.end), (0, 4), "start through the closing `-->`");
        assert_eq!(
            m.plan,
            ContentsPlan::Spine(vec![
                ("tangle".to_string(), vec!["protocol".to_string(), "parsing".to_string()]),
                ("folio".to_string(), vec!["format".to_string()]),
            ])
        );
    }

    #[test]
    fn a_group_marker_carries_a_heading_a_blurb_and_area_qualified_members() {
        let m = marker_of(
            "<!-- x0k:contents\n# What a document is\n> The header and the tree.\n  folio/format\n  tangle/chunk\n# Just a heading\n  folio/colophon\n-->\n",
        )
        .unwrap()
        .expect("the marker is found");
        assert_eq!((m.start, m.end), (0, 8), "start through the closing `-->`");
        let ContentsPlan::Groups(groups) = m.plan else {
            panic!("the marker declares groups");
        };
        assert_eq!(groups[0].heading, "What a document is");
        assert_eq!(groups[0].blurb.as_deref(), Some("The header and the tree."));
        assert_eq!(groups[0].members, vec!["folio/format", "tangle/chunk"]);
        // A group need not carry a blurb; nothing else supplies one either.
        assert_eq!(groups[1].blurb, None);
        assert_eq!(groups[1].members, vec!["folio/colophon"]);
    }

    #[test]
    fn a_marker_mixing_groups_with_reading_order_lines_refuses() {
        let err = marker_of("<!-- x0k:contents\n# A concept\n  demo/a\ndemo: b\n-->\n")
            .unwrap_err()
            .to_string();
        assert!(err.contains("mixes"), "{err}");
        // Either order, because neither form is the one that arrived second.
        let err = marker_of("<!-- x0k:contents\ndemo: b\n# A concept\n  demo/a\n-->\n")
            .unwrap_err()
            .to_string();
        assert!(err.contains("mixes"), "{err}");
    }

    #[test]
    fn a_bare_stem_and_a_stray_blurb_both_refuse() {
        let err = marker_of("<!-- x0k:contents\n# A concept\n  format\n-->\n")
            .unwrap_err()
            .to_string();
        assert!(err.contains("`format`") && err.contains("<area>/<stem>"), "{err}");
        let err = marker_of("<!-- x0k:contents\n> orphaned blurb\n-->\n")
            .unwrap_err()
            .to_string();
        assert!(err.contains("blurb"), "{err}");
    }

    #[test]
    fn a_second_marker_an_unclosed_one_and_a_malformed_order_line_all_refuse() {
        let err = marker_of("<!-- x0k:contents -->\n<!-- x0k:contents -->\n")
            .unwrap_err()
            .to_string();
        assert!(err.contains("one home"), "{err}");
        let err = marker_of("<!-- x0k:contents\ntangle: protocol\n").unwrap_err().to_string();
        assert!(err.contains("never closed"), "{err}");
        let err = marker_of("<!-- x0k:contents\ntangle protocol\n-->\n").unwrap_err().to_string();
        assert!(err.contains("tangle protocol"), "{err}");
    }

    #[test]
    fn the_reading_order_leads_and_the_rest_follows_by_path() {
        let docs = vec![
            doc("knowledge/implementation/demo/a.md", "A", Some("The first.")),
            doc("knowledge/implementation/demo/b.md", "B", Some("The second.")),
            doc("knowledge/implementation/demo/c.md", "C", Some("The third.")),
        ];
        let plan = ContentsPlan::Spine(vec![("demo".to_string(), vec!["c".to_string()])]);
        let page = render(&docs, &plan).unwrap();
        let expected = [
            "### `demo-crate`",
            "",
            "- [C](knowledge/implementation/demo/c.md) — The third.",
            "- [A](knowledge/implementation/demo/a.md) — The first.",
            "- [B](knowledge/implementation/demo/b.md) — The second.",
        ]
        .join("\n");
        assert_eq!(page, expected, "{page}");
    }

    /// A group of the page, named the way a marker names one.
    fn group(heading: &str, blurb: Option<&str>, members: &[&str]) -> ContentsGroup {
        ContentsGroup {
            heading: heading.to_string(),
            blurb: blurb.map(str::to_string),
            members: members.iter().map(|m| m.to_string()).collect(),
        }
    }

    #[test]
    fn a_group_heads_the_page_verbatim_and_crosses_areas() {
        let docs = vec![
            doc("knowledge/implementation/demo/a.md", "A", Some("The first.")),
            doc("knowledge/implementation/other/b.md", "B", Some("The second.")),
        ];
        let plan = ContentsPlan::Groups(vec![
            group("What a document is", Some("The header and the tree."), &["other/b"]),
            group("Chunks", None, &["demo/a"]),
        ]);
        let page = render(&docs, &plan).unwrap();
        let expected = [
            "**What it ships.** Every chapter, grouped by what it is about rather than which crate its code lands in.",
            "",
            "### What a document is",
            "",
            "The header and the tree.",
            "",
            "- [B](knowledge/implementation/other/b.md) — The second.",
            "",
            "### Chunks",
            "",
            "- [A](knowledge/implementation/demo/a.md) — The first.",
        ]
        .join("\n");
        assert_eq!(page, expected, "{page}");
        assert!(!page.contains("demo-crate"), "no crate is derived into a heading");
    }

    #[test]
    fn a_group_naming_an_unshipped_document_refuses() {
        let docs = vec![doc("knowledge/implementation/demo/a.md", "A", Some("The first."))];
        let plan = ContentsPlan::Groups(vec![group("Concept", None, &["demo/a", "demo/renamed-away"])]);
        let err = render(&docs, &plan)
            .unwrap_err()
            .to_string();
        assert!(
            err.contains("demo/renamed-away") && err.contains("Concept"),
            "names the stale member and its group: {err}"
        );
    }

    #[test]
    fn a_shipped_document_no_group_names_refuses() {
        let docs = vec![
            doc("knowledge/implementation/demo/a.md", "A", Some("The first.")),
            doc("knowledge/implementation/demo/b.md", "B", Some("The second.")),
        ];
        let plan = ContentsPlan::Groups(vec![group("Concept", None, &["demo/a"])]);
        let err = render(&docs, &plan)
            .unwrap_err()
            .to_string();
        assert!(err.contains("demo/b"), "names the chapter with no place: {err}");
        assert!(!err.contains("demo/a"), "and only that one: {err}");
    }

    #[test]
    fn a_document_two_groups_both_claim_refuses() {
        let docs = vec![doc("knowledge/implementation/demo/a.md", "A", Some("The first."))];
        let plan = ContentsPlan::Groups(vec![
            group("First", None, &["demo/a"]),
            group("Second", None, &["demo/a"]),
        ]);
        let err = render(&docs, &plan)
            .unwrap_err()
            .to_string();
        assert!(
            err.contains("demo/a") && err.contains("First") && err.contains("Second"),
            "names the document and both groups: {err}"
        );
    }

    #[test]
    fn a_document_with_no_summary_refuses_rather_than_printing_its_title_twice() {
        let docs = vec![doc("knowledge/implementation/demo/a.md", "A", None)];
        let bare = ContentsPlan::Spine(Vec::new());
        let err = render(&docs, &bare)
            .unwrap_err()
            .to_string();
        assert!(err.contains("demo/a.md") && err.contains("summary"), "{err}");
        // An empty summary is the same silence as an absent one.
        let docs = vec![doc("knowledge/implementation/demo/a.md", "A", Some("  "))];
        assert!(render(&docs, &bare).is_err());
        // And a grouped page is no more forgiving than an ungrouped one.
        let grouped = ContentsPlan::Groups(vec![group("Concept", None, &["demo/a"])]);
        assert!(render(&docs, &grouped).is_err());
    }

    #[test]
    fn a_group_rests_on_what_its_chapters_presuppose_linked_when_shipped_and_bare_when_not() {
        let mut a = doc("knowledge/implementation/demo/a.md", "A", Some("The first."));
        a.presupposes = vec!["x0k:wiki/first-lines".to_string(), "x0k:wiki/newlines".to_string()];
        let mut b = doc("knowledge/implementation/demo/b.md", "B", Some("The second."));
        b.presupposes = vec!["x0k:wiki/first-lines".to_string()];
        let c = doc("knowledge/implementation/demo/c.md", "C", Some("The third."));
        let plan = ContentsPlan::Groups(vec![
            group("Lines", Some("Where a line ends."), &["demo/a", "demo/b"]),
            group("Nothing presupposed", None, &["demo/c"]),
        ]);
        let concepts = BTreeMap::from([(
            "x0k:wiki/first-lines".to_string(),
            ("First lines".to_string(), "knowledge/wiki/first-lines.md".to_string()),
        )]);
        let mut unpublished = Vec::new();
        let page = render_contents(&[a, b, c], &plan, &[], Path::new("ontology/modules"), &[], None, &concepts, &mut unpublished, &CorpusLayout::default()).unwrap();
        let expected = [
            "**What it ships.** Every chapter, grouped by what it is about rather than which crate its code lands in; under a group, *rests on* names the concepts a reader needs first.",
            "",
            "### Lines",
            "",
            "Where a line ends.",
            "",
            "*rests on:* [First lines](knowledge/wiki/first-lines.md) · newlines",
            "",
            "- [A](knowledge/implementation/demo/a.md) — The first.",
            "- [B](knowledge/implementation/demo/b.md) — The second.",
            "",
            "### Nothing presupposed",
            "",
            "- [C](knowledge/implementation/demo/c.md) — The third.",
        ]
        .join("\n");
        assert_eq!(page, expected, "{page}");
        // Once each, in the order first met; the unshipped one is the queue.
        assert_eq!(unpublished, vec!["x0k:wiki/newlines"]);
    }

    #[test]
    fn test_fn_names_and_cargo_outcomes_are_read_back_by_name() {
        let body = "#[test]\nfn one() {}\n\n#[test]\n#[ignore]\nfn two_ignored() {}\n\nfn helper() {}\n\n#[test]\npub async fn three<T>() {}\n";
        assert_eq!(crate::faces::test_fn_names(body), vec!["one", "two_ignored", "three"]);

        let stdout = "running 3 tests\ntest one ... ok\ntest tests::nested ... FAILED\ntest two_ignored ... ignored\n\ntest result: FAILED.\n";
        assert_eq!(
            cargo_test_outcomes(stdout),
            vec![
                ("one".to_string(), ProofOutcome::Passed),
                ("tests::nested".to_string(), ProofOutcome::Failed),
            ]
        );
    }

    #[test]
    fn a_proof_file_maps_to_a_cargo_target_or_to_nothing() {
        assert_eq!(proof_target("tests/proof.rs"), Some(TestTarget::Test("proof".to_string())));
        assert_eq!(proof_target("src/lib.rs"), Some(TestTarget::Lib));
        assert_eq!(proof_target("src/deep/module.rs"), Some(TestTarget::Lib));
        assert_eq!(proof_target("tests/common/mod.rs"), None, "a helper module is no target");
        assert_eq!(proof_target("examples/demo.rs"), None);
    }

    /// A record with the given cues, proofs and outcomes, and nothing else.
    fn record(surfaces: &[&str], tests: &[&str], outcomes: &[(&str, ProofOutcome)]) -> AffordanceRecord {
        let proof = Proof {
            chapter: ("Proof".to_string(), "knowledge/implementation/demo/proof.md".to_string()),
            chunk: "root".to_string(),
            crate_name: "demo-crate".to_string(),
            file: "tests/proof.rs".to_string(),
            tests: tests.iter().map(|t| t.to_string()).collect(),
            sources: tests.iter().map(|t| format!("#[test]\nfn {t}() {{}}")).collect(),
        };
        AffordanceRecord {
            id: "x0k:affordance/read_a_line".to_string(),
            title: "Read a line".to_string(),
            description: "Read the first line as text.".to_string(),
            document: "d.md".to_string(),
            actors: vec!["human".to_string()],
            surfaces: surfaces.iter().map(|s| ("cli".to_string(), s.to_string())).collect(),
            chapters: Vec::new(),
            outcomes: outcomes.iter().map(|(t, o)| (proof.test_id(t), *o)).collect(),
            proofs: if tests.is_empty() { Vec::new() } else { vec![proof] },
            icons: Vec::new(),
        }
    }

    #[test]
    fn split_publication_pages_keep_full_map_and_compact_links() {
        let out = tempfile::tempdir().unwrap();
        std::fs::write(out.path().join("README.md"), "# Read\n<!-- x0k:affordance-links -->\n[Implementation](IMPLEMENTATION.md)\n").unwrap();
        std::fs::write(out.path().join("IMPLEMENTATION.md"), "# Map\n<!-- x0k:contents -->\n").unwrap();
        let records = [record(&["demo-line"], &["one"], &[("one", ProofOutcome::Passed)])];
        let docs = [doc("knowledge/implementation/demo/one.md", "One chapter", Some("The complete chapter."))];
        let mut report = RepoProjectReport::default();
        write_readme_contents(
            out.path(), &[PathBuf::from("README.md"), PathBuf::from("IMPLEMENTATION.md")],
            &docs, &[], Path::new("ontology/modules"), &records, None, &[], &mut report,
            &CorpusLayout::default(),
        ).unwrap();
        let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
        let map = std::fs::read_to_string(out.path().join("IMPLEMENTATION.md")).unwrap();
        let link = affordance_link(&records[0], None);
        assert!(readme.contains(&link));
        assert!(!readme.contains("demo-line") && !readme.contains("proven"));
        assert!(!readme.contains("One chapter"));
        assert!(map.contains(&link) && map.contains("demo-line") && map.contains("proven"));
        assert!(map.contains("One chapter") && map.contains("The complete chapter."));
        assert!(!readme.contains("<!-- x0k:") && !map.contains("<!-- x0k:"));
    }

    #[test]
    fn authored_pages_refuse_duplicate_maps_and_ignore_unlisted_files() {
        let out = tempfile::tempdir().unwrap();
        for page in ["README.md", "IMPLEMENTATION.md"] {
            std::fs::write(out.path().join(page), "<!-- x0k:contents -->\n").unwrap();
        }
        let docs = [doc("knowledge/implementation/demo/one.md", "One", Some("One."))];
        let write = |pages: &[PathBuf]| write_readme_contents(
            out.path(), pages, &docs, &[], Path::new("ontology/modules"), &[], None, &[],
            &mut RepoProjectReport::default(), &CorpusLayout::default(),
        );
        let both = [PathBuf::from("README.md"), PathBuf::from("IMPLEMENTATION.md")];
        assert!(write(&both).unwrap_err().to_string().contains("second contents marker"));
        std::fs::write(out.path().join("README.md"), "# Introduction\n").unwrap();
        assert!(write(&both[..1]).unwrap_err().to_string().contains("carry no"));
        write(&both).expect("the map has one authored home");
    }

    #[test]
    fn affordance_blurbs_use_the_first_prose_paragraph_as_plain_text() {
        let description = "```rust\nignored code\n```\n\nRead **one** [line](relative.md) with `parse_line`.\nKeep < and & literal.\n\nLonger explanation.\n\n```svg\n<svg/>\n```";
        assert_eq!(affordance_description(description), "Read one line with parse_line. Keep < and & literal.");
        let mut rec = record(&[], &[], &[]);
        rec.description = description.to_string();
        let page = render_affordance_links(&[rec], None);
        assert!(page.contains("<p>Read one line with parse_line. Keep &lt; and &amp; literal.</p>"));
        assert!(!page.contains("relative.md") && !page.contains("Longer explanation") && !page.contains("<svg"));
        let mut rec = record(&[], &[], &[]);
        rec.description.clear();
        assert!(!render_affordance_links(&[rec], None).contains("<p>"));
    }

    /// The affordance-links marker selects: a bare marker lists every
    /// published record in `publishes` order, a marker naming ids lists
    /// exactly those in its own order, and an id the publication does not
    /// publish, or one named twice, refuses.
    #[test]
    fn an_affordance_links_marker_lists_what_it_names_in_its_order() {
        let named = |id: &str, title: &str| {
            let mut rec = record(&[], &[], &[]);
            rec.id = format!("x0k:affordance/{id}");
            rec.title = title.to_string();
            rec
        };
        let records = [named("first", "First"), named("second", "Second"), named("third", "Third")];
        // The titles a page lists, in the order it lists them.
        let titles = |page: &str| -> Vec<&'static str> {
            let mut found: Vec<(usize, &'static str)> = ["First", "Second", "Third"]
                .into_iter()
                .filter_map(|t| page.find(&format!("**[{t}]")).map(|at| (at, t)))
                .collect();
            found.sort();
            found.into_iter().map(|(_, t)| t).collect()
        };

        let bare = expand_affordance_links("# Read\n<!-- x0k:affordance-links -->\nAfter\n", &records, None)
            .unwrap()
            .unwrap();
        assert_eq!(titles(&bare), ["First", "Second", "Third"], "{bare}");
        assert!(bare.starts_with("# Read\n") && bare.ends_with("\nAfter\n"), "{bare}");

        let page = "# Read\n<!-- x0k:affordance-links\n  x0k:affordance/third\n\n  x0k:affordance/first\n-->\nAfter\n";
        let chosen = expand_affordance_links(page, &records, None).unwrap().unwrap();
        assert_eq!(titles(&chosen), ["Third", "First"], "{chosen}");
        assert!(!chosen.contains("x0k:affordance") && chosen.ends_with("\nAfter\n"), "{chosen}");

        let stale = "<!-- x0k:affordance-links\n  x0k:affordance/gone\n-->\n";
        let err = expand_affordance_links(stale, &records, None).unwrap_err().to_string();
        assert!(err.contains("`x0k:affordance/gone`") && err.contains("x0k:affordance/second"), "{err}");

        let twice = "<!-- x0k:affordance-links\n  x0k:affordance/first\n  x0k:affordance/first\n-->\n";
        assert!(expand_affordance_links(twice, &records, None).unwrap_err().to_string().contains("twice"));

        let open = "<!-- x0k:affordance-links\n  x0k:affordance/first\n";
        assert!(expand_affordance_links(open, &records, None).unwrap_err().to_string().contains("never closed"));

        assert_eq!(expand_affordance_links("# No marker\n", &records, None).unwrap(), None);
    }

    #[test]
    fn status_is_derived_from_the_record_and_never_typed() {
        use AffordanceStatus::*;
        assert_eq!(record(&[], &[], &[]).status(), Claimed);
        assert_eq!(record(&["demo-line"], &[], &[]).status(), Declared);
        // A proof listed but not run counts for nothing.
        assert_eq!(record(&["demo-line"], &["one"], &[]).status(), Declared);
        assert_eq!(record(&[], &["one"], &[]).status(), Claimed);
        assert_eq!(record(&[], &["one"], &[("one", ProofOutcome::Passed)]).status(), Proven);
        assert_eq!(
            record(&["demo-line"], &["one", "two"], &[("one", ProofOutcome::Passed), ("two", ProofOutcome::Failed)]).status(),
            Declared,
            "one red test and the row cannot say proven"
        );
        assert_eq!(
            record(&[], &["one"], &[("one", ProofOutcome::Passed)]).test_ids(),
            vec!["x0k:test/demo-crate/tests/proof.rs::one"]
        );
    }

    /// Severing a feature leaves the items behind it in the source and out
    /// of every build the projection can make, so the prose above them has
    /// to stop linking to what rustdoc can no longer resolve. The incident
    /// is the 2026-09-22 pre-publication run: fourteen unresolved links
    /// across three files, all behind one `x0k:severs` edge.
    #[test]
    fn a_severance_demotes_the_links_to_what_it_took_out() {
        let ws = tempfile::tempdir().expect("tempdir");
        let krate = ws.path().join("demo-facts");
        std::fs::create_dir_all(krate.join("src")).unwrap();
        std::fs::write(
            krate.join("src/lib.rs"),
            concat!(
                "//! - [`project_envelope`] projects a header, and\n",
                "//!   [`relation_graph::fold_relation_graph`] folds it.\n",
                "//! [`FactEntry`] and [the guide](https://example.invalid/a) stay.\n",
                "pub mod fact;\n",
                "#[cfg(feature = \"fold\")]\n",
                "pub mod relation_graph;\n",
                "#[cfg(feature = \"envelope\")]\n",
                "pub use fact::{project_envelope, ColophonView};\n",
                "pub use fact::FactEntry;\n",
                "// [`project_envelope`] in an ordinary comment is not a link.\n",
            ),
        )
        .unwrap();

        let features: BTreeSet<String> =
            ["envelope", "fold"].iter().map(|f| f.to_string()).collect();
        let items = severed_items(&krate, &features).expect("severed items read");
        assert_eq!(
            items.iter().map(String::as_str).collect::<Vec<_>>(),
            ["ColophonView", "project_envelope", "relation_graph"],
            "a gated module and a gated brace-list re-export are both severances"
        );

        let gone = BTreeMap::from([("demo-facts".to_string(), items)]);
        let lib = std::fs::read_to_string(krate.join("src/lib.rs")).unwrap();
        let (count, rewritten) = demote_severed_links(&lib, "demo-facts", &gone);
        assert_eq!(count, 2);
        assert!(rewritten.contains("//! - `project_envelope` projects a header, and"));
        assert!(rewritten.contains("//!   `relation_graph::fold_relation_graph` folds it."));
        assert!(
            rewritten.contains("[`FactEntry`] and [the guide](https://example.invalid/a) stay."),
            "a live item and a URL are not severances"
        );
        assert!(
            rewritten.contains("// [`project_envelope`] in an ordinary comment"),
            "only doc comments carry intra-doc links"
        );

        // A sibling crate reaches a severed item by the crate's own name,
        // and by that name only: a bare one resolves through a `use` this
        // pass does not read, and demoting it would be a guess.
        let consumer = concat!(
            "//! [`Rendered`](demo_facts::Rendered) stays; ",
            "[`project_envelope`](demo_facts::project_envelope) goes.\n",
            "//! A bare [`ColophonView`] here is left for rustdoc to report.\n",
        );
        let (count, rewritten) = demote_severed_links(consumer, "demo-folio", &gone);
        assert_eq!(count, 1);
        assert!(
            rewritten.contains("[`Rendered`](demo_facts::Rendered) stays; `project_envelope` goes.")
        );
        assert!(rewritten.contains("A bare [`ColophonView`] here"));
    }
}
`````

## What a publication ships, pinned

The guards above decide what may leave the corpus; the tests in this section
watch them decide it, over a projection made by the real projector into a real
directory. They share one fixture, because the questions share one subject —
*what did this publication actually ship, and does the repository say so?* Three
tiny vocabulary modules stand in for the ontology: `core`, which imports
nothing; `document`, which imports `core`; and `orphan`, which imports a module
the tree does not hold.

<a name="chunk-modules-doc"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-doc`</sub>

```rust {#modules-doc file="tests/region_repo_modules.rs"}
//! Pins for the vocabulary modules a publication ships
//! (`x0k:implementation/tangle/region-repo`, against ADR
//! `x0k:architecture/ontology-modules` §3, §4 and §6), together with the
//! document severance and the contents page that share its fixture.
//!
//! The fixture under `tests/fixtures/ontology-modules/` is three tiny
//! modules: `core` (no imports), `document` (imports `core`), and `orphan`
//! (imports a module the tree does not hold).
```

<a name="chunk-modules-uses"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-uses`</sub>

```rust {#modules-uses file="tests/region_repo_modules.rs"}
use std::path::Path;
use std::sync::Arc;

use x0k_folio::colophon::{expand_compact, parse_envelope, shipped_prefixes, turtle_name, DocType};
use x0k_tangle::region_repo::{
    project_publication_repo_in, project_publication_repo_with, ProofOutcome, ProofTarget, Proofs,
};
use x0k_tangle::{
    receive_repo, tangle_document, PipelineRegistry, ReceiveOptions, RepoProjectOptions, Vocabulary,
};
```

The fixture documents are string constants so a test can read as one
paragraph. `demo-crate` is the published crate; `colophon` and `extra` are two
chapters of it in one area, which is the minimum shape in which a severance can
hold one document back and keep the other.

<a name="chunk-modules-consts"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-consts`</sub>

```rust {#modules-consts file="tests/region_repo_modules.rs"}
fn fixture() -> std::path::PathBuf {
    std::path::PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets CARGO_MANIFEST_DIR when it runs a test")).join("tests/fixtures/ontology-modules")
}
/// Shapes for those fixtures: `document` constrains one predicate, `core`
/// constrains nothing, so the two halves of §5 are both in the fixture set.
fn shape_fixture() -> std::path::PathBuf {
    std::path::PathBuf::from(std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets CARGO_MANIFEST_DIR when it runs a test")).join("tests/fixtures/ontology-shapes")
}

const DOC_REL: &str = "knowledge/implementation/demo/colophon.md";
/// A second chapter of the same crate, in the same area, tangling to its own
/// file — the subject of the document-severance pins below.
const EXTRA_REL: &str = "knowledge/implementation/demo/extra.md";
const EXTRA_ID: &str = "x0k:implementation/demo/extra";
const PUB_REL: &str = "decisions/publications/demo.md";
/// A decision document in the corpus, in a topic subdirectory the way the
/// real corpus files them. Two affordances under one `## Affordances`
/// heading: one the demo publication can honestly ship, one it cannot.
const DESIGN_REL: &str = "decisions/design/corpus/demo-design.md";
const DESIGN_ID: &str = "x0k:design/demo-design";
const SHIPPABLE: &str = "read-a-line-out-of-a-document";

const DOC: &str = "# The demo colophon\n\n```turtle folio:document\nimplementation:demo\\/colophon a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"The demo crate's one exported function, and where it trims.\" ;\n    folio:tangleCrate \"demo-crate\" ;\n    folio:tangleRoot \"src/lib.rs\" .\n```\n\n```rust {#root}\n/// First line of `s`, trimmed.\npub fn parse_line(s: &str) -> &str {\n    s.lines().next().unwrap_or(\"\").trim()\n}\n```\n";
```

The publication doc is built by `format!` rather than kept as a fixture file
because almost every test varies one field of it — which crates, which modules,
whether there is an entry point, what `excludes` names. The `excludes` list is
interpolated verbatim, so a test can name a document, a module, or nonsense and
see what the reader does with it. It carries the `x0k-folio` publication's own
`x0k:palette` block, because a fixture that names an affordance shows icons and
a header with no palette refuses.

<a name="chunk-modules-publication-fixture"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-publication-fixture`</sub>

```rust {#modules-publication-fixture file="tests/region_repo_modules.rs"}
/// A publication doc publishing `demo-crate` plus `modules`, with
/// `demo-crate` as the entry point (so the stamped version is its
/// manifest `version`, `0.1.0`).
fn publication(crates: &[&str], modules: &[&str], entry_point: bool) -> String {
    publication_full(crates, modules, entry_point, &[], &[])
}

/// As [`publication`], with an `x0k:excludes` edge carrying `excludes` verbatim
/// (whole URIs, so a test can name a document, a module, or nonsense).
fn publication_excluding(
    crates: &[&str],
    modules: &[&str],
    entry_point: bool,
    excludes: &[&str],
) -> String {
    publication_full(crates, modules, entry_point, excludes, &[])
}

/// As [`publication`], additionally naming `documents` under `publishes`
/// verbatim — a document id, or one with a `#anchor` selecting a section.
fn publication_publishing(crates: &[&str], documents: &[&str]) -> String {
    publication_full(crates, &[], true, &[], documents)
}

/// The publication's `x0k:palette` statement, in the icon profile's shape —
/// the `x0k-folio` publication's own literals, so the fixture's icons are
/// bound the way the real ones are.
const PALETTE: &str = "    x0k:palette '{\"light\":{\"ink\":\"#111111\",\"line\":\"#b88e44\",\"paper\":\"#fffff8\",\"accent\":\"#b88e44\"},\"dark\":{\"ink\":\"#e2e8f0\",\"line\":\"#96b4dc\",\"paper\":\"#1e293b\",\"accent\":\"#96b4dc\"}}'^^rdf:JSON ;\n";

/// The publication's `x0k:marks` statement: the two documents the fixture
/// declares the status and test marks in, as the `x0k-folio` publication
/// names its own. A test of a publication that names none drops it.
const MARKS: &str = "    x0k:marks design:publish-a-region-as-a-repository, implementation:tangle\\/region-repo ;\n";

/// The statement that closes the fixture publication's header. A test that
/// adds a statement puts it ahead of this line ([`with_statements`]).
const HEADER_LAST: &str = "    folio:tangleRoot \"README.md\" .\n";

/// `doc` with `statements` — whole `    predicate object ;` lines — added to
/// its header.
fn with_statements(doc: &str, statements: &str) -> String {
    doc.replacen(HEADER_LAST, &format!("{statements}{HEADER_LAST}"), 1)
}

/// A compact id (`x0k:software-module/demo-crate`) as a header's Turtle
/// spells it; a fragment's `#` is written `%23`, since the IRI already
/// holds its own.
fn turtle_id(id: &str) -> String {
    let id = id.replacen('#', "%23", 1);
    turtle_name(&expand_compact(&id, shipped_prefixes()), shipped_prefixes())
}

fn publication_full(
    crates: &[&str],
    modules: &[&str],
    entry_point: bool,
    excludes: &[&str],
    documents: &[&str],
) -> String {
    let publishes: Vec<String> = crates
        .iter()
        .map(|c| turtle_id(&format!("x0k:software-module/{c}")))
        .chain(modules.iter().map(|m| turtle_id(&format!("x0k:ontology-module/{m}"))))
        .chain(documents.iter().map(|d| turtle_id(d)))
        .collect();
    let mut statements = String::new();
    if !publishes.is_empty() {
        statements.push_str(&format!("    x0k:publishes {} ;\n", publishes.join(", ")));
    }
    if !excludes.is_empty() {
        let excluded: Vec<String> = excludes.iter().map(|e| turtle_id(e)).collect();
        statements.push_str(&format!("    x0k:excludes {} ;\n", excluded.join(", ")));
    }
    if entry_point {
        statements.push_str("    x0k:entryPoint x0k:software-module\\/demo-crate ;\n");
    }
    format!(
        "# Demo\n\n```turtle folio:document\npublication:demo a x0k:Publication ;\n    x0k:status \"proposed\" ;\n    x0k:license \"MIT\" ;\n    x0k:copyright \"Demo Authors\" ;\n{statements}{PALETTE}{MARKS}{HEADER_LAST}```\n\n```markdown {{#readme}}\n# Demo\n\nA demo publication.\n\n## What is here\n\n<!-- x0k:contents -->\n\n## Afterwards\n\nText after the contents.\n```\n"
    )
}
```

The workspace is assembled with the real tangler, not with plausible files.
A hand-written `lib.rs` would let a test pass while the projector's actual input
— a `@generated` file with a sidecar naming its document — had stopped being
produced.

<a name="chunk-modules-write-crate"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-write-crate`</sub>

```rust {#modules-write-crate file="tests/region_repo_modules.rs"}
fn write_crate(ws: &Path, name: &str) {
    std::fs::create_dir_all(ws.join(name).join("src")).unwrap();
    std::fs::write(
        ws.join(name).join("Cargo.toml"),
        format!(
            "[package]\nname = \"{name}\"\nversion = \"0.1.0\"\nedition = \"2021\"\nlicense = \"LicenseRef-Proprietary\"\n\n[package.metadata.x0k]\naccess = \"public\"\n\n[dependencies]\n"
        ),
    )
    .unwrap();
    std::fs::write(ws.join(name).join("src/lib.rs"), "pub fn one() -> u8 {\n    1\n}\n").unwrap();
}
```

<a name="chunk-modules-workspace"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-workspace`</sub>

```rust {#modules-workspace file="tests/region_repo_modules.rs"}
/// A workspace with `demo-crate` (tangled by the real tangler), the
/// fixture modules copied under `ontology/modules/`, and a publication doc
/// naming `modules`.
fn workspace(modules: &[&str], entry_point: bool) -> tempfile::TempDir {
    let tmp = tempfile::tempdir().expect("tempdir");
    let ws = tmp.path();
    write_crate(ws, "demo-crate");
    std::fs::create_dir_all(ws.join(DOC_REL).parent().unwrap()).unwrap();
    std::fs::write(ws.join(DOC_REL), DOC).unwrap();
    tangle_document(&ws.join(DOC_REL), ws, &PipelineRegistry::default()).expect("tangle");
    // A second chapter of the same crate, tangling to its own file, so a
    // document severance has something to take out without emptying the crate.
    std::fs::write(
        ws.join(EXTRA_REL),
        format!(
            "# The extra chapter\n\n```turtle folio:document\n{} a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"A second chapter, so a document severance has something to take out.\" ;\n    folio:tangleCrate \"demo-crate\" ;\n    folio:tangleRoot \"src/extra.rs\" .\n```\n\n```rust {{#root}}\n/// Length of `s`.\npub fn measure(s: &str) -> usize {{\n    s.len()\n}}\n```\n",
            turtle_id(EXTRA_ID)
        ),
    )
    .unwrap();
    tangle_document(&ws.join(EXTRA_REL), ws, &PipelineRegistry::default()).expect("tangle extra");
    std::fs::create_dir_all(ws.join("ontology/modules")).unwrap();
    for entry in std::fs::read_dir(fixture()).unwrap() {
        let entry = entry.unwrap();
        std::fs::copy(entry.path(), ws.join("ontology/modules").join(entry.file_name())).unwrap();
    }
    std::fs::create_dir_all(ws.join("ontology/shapes")).unwrap();
    for entry in std::fs::read_dir(shape_fixture()).unwrap() {
        let entry = entry.unwrap();
        std::fs::copy(entry.path(), ws.join("ontology/shapes").join(entry.file_name())).unwrap();
    }
    // A decision document sits in the corpus for every projection here.
    // Most of these tests never name it, which is the point: it must not
    // cross unless a publication says so.
    std::fs::create_dir_all(ws.join(DESIGN_REL).parent().unwrap()).unwrap();
    std::fs::write(ws.join(DESIGN_REL), demo_design()).unwrap();
    declare_marks(ws);
    std::fs::create_dir_all(ws.join(PUB_REL).parent().unwrap()).unwrap();
    std::fs::write(
        ws.join(PUB_REL),
        publication(&["demo-crate"], modules, entry_point),
    )
    .unwrap();
    std::fs::write(ws.join(".gitignore"), "/target\n").unwrap();
    tmp
}
```

Two shapes of call, because roughly half of these tests are about refusal:
one that expects a report and one that expects an error message to read.
Both run the proofs through a fake runner — one that answers green for
whatever it is asked — so nothing here shells out to cargo; the one test
that does says so, and skips when there is no cargo to run.

<a name="chunk-modules-project-helpers"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-project-helpers`</sub>

```rust {#modules-project-helpers file="tests/region_repo_modules.rs"}
/// An icon declaration: the profile's drawing in its fence.
fn icon(svg: &str) -> String {
    format!("```svg x0k:icon\n{svg}```\n\n")
}

/// The icon profile's own drawings (`x0k:design/icon-profile` § "The
/// first inhabitants"), verbatim: the tangle mark for the shippable
/// affordance, the three actors, and the two ring families. The fixture
/// declares the design's marks so the projection is judged against what
/// it will really show.
const TANGLE_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <path d=\"M2.5 1.5 H8.5 L11 4 V14.5 H2.5 Z\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n  <path d=\"M8.5 1.5 V4 H11\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n  <path d=\"M4.5 6.5 H9 M4.5 8.5 H7\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n  <rect x=\"6.5\" y=\"9.5\" width=\"7\" height=\"4\" rx=\"0.5\" fill=\"paper\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M8 11.5 H12\" fill=\"none\" stroke=\"ink\" stroke-width=\"1\"/>\n</svg>\n";
const PERSON_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"4.5\" r=\"2.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M2.5 14.5 V13 Q2.5 9 8 9 Q13.5 9 13.5 13 V14.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n</svg>\n";
const AGENT_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <rect x=\"4\" y=\"4\" width=\"8\" height=\"8\" rx=\"1\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M6 4 V2 M10 4 V2 M6 12 V14 M10 12 V14 M4 6 H2 M4 10 H2 M12 6 H14 M12 10 H14\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n  <rect x=\"6.5\" y=\"6.5\" width=\"3\" height=\"3\" fill=\"ink\"/>\n</svg>\n";
const ACTOR_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"5\" cy=\"5\" r=\"2\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M1.5 13.5 V12 Q1.5 8.5 5 8.5 Q8.5 8.5 8.5 12 V13.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <rect x=\"9\" y=\"7.5\" width=\"5.5\" height=\"5.5\" rx=\"0.5\" fill=\"paper\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M10.5 7.5 V6 M13 7.5 V6 M10.5 13 V14.5 M13 13 V14.5\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n  <rect x=\"11\" y=\"9.5\" width=\"1.5\" height=\"1.5\" fill=\"ink\"/>\n</svg>\n";
const PROVEN_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <circle cx=\"8\" cy=\"8\" r=\"3\" fill=\"ink\"/>\n</svg>\n";
const DECLARED_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n</svg>\n";
const CLAIMED_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"line\" stroke-width=\"1\" stroke-dasharray=\"1 2\"/>\n</svg>\n";
const PASSED_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M5 8 L7 10.5 L11 5.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n</svg>\n";
const FAILED_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n  <path d=\"M5.5 5.5 L10.5 10.5 M10.5 5.5 L5.5 10.5\" fill=\"none\" stroke=\"ink\" stroke-width=\"1.5\"/>\n</svg>\n";
const NOT_RUN_ICON: &str = "<svg viewBox=\"0 0 16 16\">\n  <circle cx=\"8\" cy=\"8\" r=\"6\" fill=\"none\" stroke=\"line\" stroke-width=\"1\" stroke-dasharray=\"1 2\"/>\n  <path d=\"M5.5 8 H10.5\" fill=\"none\" stroke=\"line\" stroke-width=\"1\"/>\n</svg>\n";

/// The marks a row shows that are not an affordance's own, declared where
/// the design places them: the actor marks on the pages that are their
/// classes, the status words' in the design that defines the words, the
/// test outcomes' in the chapter that derives them. Every projection here
/// has them, because every row shows a status.
fn declare_marks(ws: &Path) {
    std::fs::create_dir_all(ws.join("ontology/classes")).unwrap();
    for (class, label, svg) in [
        ("Human", "Human", PERSON_ICON),
        ("AIAgent", "AI Agent Actor", AGENT_ICON),
        ("Actor", "Actor", ACTOR_ICON),
    ] {
        std::fs::write(
            ws.join(format!("ontology/classes/{class}.md")),
            format!("---\nclass: x0k:{class}\nlabel: {label}\nregister: actor\n---\n\nA kind of actor.\n\n{}", icon(svg)),
        )
        .unwrap();
    }
    std::fs::write(
        ws.join("decisions/design/corpus/publish-a-region-as-a-repository.md"),
        format!(
            "# Publishing\n\n```turtle folio:document\ndesign:publish-a-region-as-a-repository a x0k:Design ;\n    x0k:status \"proposed\" .\n```\n\n## Affordance status\n\n### proven\n\n{}### declared\n\n{}### claimed\n\n{}",
            icon(PROVEN_ICON),
            icon(DECLARED_ICON),
            icon(CLAIMED_ICON)
        ),
    )
    .unwrap();
    std::fs::create_dir_all(ws.join("knowledge/implementation/tangle")).unwrap();
    std::fs::write(
        ws.join("knowledge/implementation/tangle/region-repo.md"),
        format!(
            "# The projector\n\n```turtle folio:document\nimplementation:tangle\\/region-repo a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"The chapter that derives what a test did.\" .\n```\n\n#### passed\n\n{}#### failed\n\n{}#### not run\n\n{}",
            icon(PASSED_ICON),
            icon(FAILED_ICON),
            icon(NOT_RUN_ICON)
        ),
    )
    .unwrap();
}

/// The decision-document fixture: a design whose `## Affordances` heading
/// holds two `###` sections, the shippable one claimed for a human and
/// carrying its mark. Built rather than kept as a constant so the
/// affordance fences read as themselves.
fn demo_design() -> String {
    let mut d = String::new();
    d.push_str("# The demo design\n\n```turtle folio:document\ndesign:demo-design a x0k:Design ;\n    x0k:status \"proposed\" .\n```\n\n");
    d.push_str("Context this repository has no use for.\n\n");
    d.push_str("### Affordances\n\n");
    d.push_str("### Read a line out of a document\n\nI read the first line, and the shipped crate is what lets me.\n\n");
    d.push_str("```turtle folio:graph\naffordance:read_a_line a x0k:Affordance ;\n    x0k:status \"wip\" ;\n    x0k:claimedFor x0k:actor\\/human ;\n    x0k:enabledBy x0k:software-module\\/demo-crate .\n```\n\n");
    d.push_str("Its mark: a document with its block sliding out.\n\n");
    d.push_str(&icon(TANGLE_ICON));
    d.push_str("### Run the whole fleet\n\nI do a thing this bundle cannot do.\n\n");
    d.push_str("```turtle folio:graph\naffordance:run_the_whole_fleet a x0k:Affordance ;\n    x0k:status \"wip\" ;\n    x0k:enabledBy x0k:software-module\\/unshipped-crate .\n```\n");
    d
}

/// Whether any file under `dir` carries `needle` — the shape of "this did
/// not cross", asked of the whole projection rather than of one path.
fn tree_carries(dir: &Path, needle: &str) -> bool {
    let Ok(entries) = std::fs::read_dir(dir) else {
        return false;
    };
    for entry in entries.flatten() {
        let path = entry.path();
        if path.is_dir() {
            if path.file_name().is_some_and(|n| n == "target") {
                continue;
            }
            if tree_carries(&path, needle) {
                return true;
            }
        } else if std::fs::read_to_string(&path).is_ok_and(|t| t.contains(needle)) {
            return true;
        }
    }
    false
}

fn project(ws: &Path, out: &Path) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    project_with(ws, out, &runner_reporting(ProofOutcome::Passed))
}

/// A runner that reports every test it is asked for as `outcome`, and
/// never runs cargo.
fn runner_reporting(outcome: ProofOutcome) -> Proofs {
    Proofs::With(Arc::new(move |_repo: &Path, target: &ProofTarget| {
        Ok(target.tests.iter().map(|t| (t.clone(), outcome)).collect())
    }))
}

fn project_with(ws: &Path, out: &Path, proofs: &Proofs) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    project_publication_repo_with(
        &ws.join(PUB_REL),
        out,
        ws,
        &RepoProjectOptions {
            license: None,
            git_init: false,
            allow_dirty: false,
            emit_github: false,
        },
        proofs,
    )
}

fn project_err(ws: &Path) -> String {
    let out = tempfile::tempdir().unwrap();
    let err = project(ws, out.path()).expect_err("projection is refused");
    format!("{err:#}")
}

/// Rewrite the fixture's contents marker and project, expecting a refusal.
/// Every contents-marker guard is asked the same way: swap the one line the
/// publication's README carries and read what the projector says back.
fn project_err_with_marker(marker: &str) -> String {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace("<!-- x0k:contents -->", marker),
    )
    .unwrap();
    project_err(ws.path())
}

/// The fixture's README with a `## What you can do here` section carrying
/// the retired `<!-- x0k:affordances -->` marker, ahead of the afterword —
/// a comment like any other to this projector.
fn with_affordances_marker(publication: &str) -> String {
    publication.replace(
        "## Afterwards\n",
        "## What you can do here\n\n<!-- x0k:affordances -->\n\n## Afterwards\n",
    )
}

/// A prose-only chapter in the demo crate's area declaring a signifier: the
/// `demo-line` verb, presented on the CLI, signifying the shippable
/// affordance. It ships because its area does, not by name — which is how
/// a face's cue reaches the projection.
fn declare_signifier(ws: &Path) {
    std::fs::write(
        ws.join("knowledge/implementation/demo/verbs.md"),
        "# The demo verbs\n\n```turtle folio:document\nimplementation:demo\\/verbs a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"The demo crate's one verb, and the cue that reaches it.\" .\n```\n\n## demo-line\n\nPrints the first line of a file.\n\n```turtle folio:graph\nsignifier:demo-line a x0k:Signifier ;\n    x0k:signifies affordance:read_a_line ;\n    x0k:presentedOn surface:cli .\n```\n",
    )
    .unwrap();
}
```

### The module set

The first test is the whole positive contract in one pass. A closed
selection `[core, document]` ships both files with exactly one `owl:versionIRI`
line inserted at its sorted position among the triples and every other byte
identical to the source, lists them under the README's contents marker, and
records them in `PROVENANCE.json` with the stamped version and where it came
from. Byte-identity is the part worth stating: a vocabulary that is *rewritten*
on the way out is a second vocabulary, and no consumer could tell which one it
had.

<a name="chunk-modules-closed-selection"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-closed-selection`</sub>

```rust {#modules-closed-selection file="tests/region_repo_modules.rs"}
#[test]
fn a_closed_selection_projects_each_module_stamped_and_otherwise_verbatim() {
    let ws = workspace(&["core", "document"], true);
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");
    assert_eq!(report.modules, vec!["core".to_string(), "document".to_string()]);

    for name in ["core", "document"] {
        let source =
            std::fs::read_to_string(fixture().join(format!("{name}.ttl"))).unwrap();
        let shipped = std::fs::read_to_string(
            out.path().join("ontology/modules").join(format!("{name}.ttl")),
        )
        .unwrap_or_else(|e| panic!("{name}.ttl is shipped: {e}"));
        let stamp = format!(
            "<https://0k.computer/ontology/{name}> <http://www.w3.org/2002/07/owl#versionIRI> \
             <https://0k.computer/ontology/{name}/0.1.0> .\n"
        );
        assert_eq!(
            shipped.matches("owl#versionIRI").count(),
            1,
            "{name}: exactly one versionIRI"
        );
        assert!(
            shipped.contains(&stamp),
            "{name}: the versionIRI stamp is present verbatim:\n{shipped}"
        );
        let triples: Vec<&str> = shipped
            .lines()
            .filter(|l| !l.starts_with('#') && !l.trim().is_empty())
            .collect();
        let mut sorted = triples.clone();
        sorted.sort();
        assert_eq!(triples, sorted, "{name}: the shipped file is still sorted N-Triples");
        assert_eq!(
            shipped.replacen(&stamp, "", 1),
            source,
            "{name}: byte-identical apart from the stamp, header included"
        );
    }

    // The contents page stands where the marker was: the crate's documents
    // (path order, with no reading order authored), then the modules, each
    // described by its own module fact's `rdfs:comment`.
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    // The README is the publication's readme chunk, never its header.
    assert!(!readme.contains("```turtle folio:document"), "{readme}");
    assert!(!readme.contains("x0k:Publication"), "{readme}");
    let expected = "\
## What is here

### `demo-crate`

- [The demo colophon](knowledge/implementation/demo/colophon.md) — The demo crate's one exported function, and where it trims.
- [The extra chapter](knowledge/implementation/demo/extra.md) — A second chapter, so a document severance has something to take out.

### Vocabulary modules

- [`ontology/modules/core.ttl`](ontology/modules/core.ttl) — The self-typed root and the subclass relation every other module stands on.
- [`ontology/modules/document.ttl`](ontology/modules/document.ttl) — The document genus, its kinds, and the edges between documents.

## Afterwards
";
    assert!(readme.contains(expected), "contents page:\n{readme}");

    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["modules"], serde_json::json!(["core", "document"]));
    assert_eq!(prov["module_version"], "0.1.0");
    assert_eq!(prov["module_version_source"], "entry-point-crate");
}
```

Shapes ride with their modules rather than being selected. A publication
names `document`, and `document`'s shapes cross with it — no publication
mentions a shape file, and none can select one on its own
(`x0k:architecture/vocabulary-shapes` §5). The negative half is what makes it
a rule instead of a copy: a selection that leaves a module out leaves its
shapes out too, and a module that constrains nothing ships no file at all.

<a name="chunk-modules-shapes-travel"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-shapes-travel`</sub>

```rust {#modules-shapes-travel file="tests/region_repo_modules.rs"}
#[test]
fn a_module_carries_its_shapes_and_only_its_own() {
    let ws = workspace(&["core", "document"], true);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");

    let source = std::fs::read_to_string(shape_fixture().join("document.ttl")).unwrap();
    let shipped = std::fs::read_to_string(out.path().join("ontology/shapes/document.ttl"))
        .expect("document's shapes crossed with document");
    // Unstamped, unlike the module file: `owl:versionIRI` is a fact about the
    // module, and the module file is where the module's facts are.
    assert_eq!(shipped, source, "a shape file crosses byte for byte");
    assert!(
        !out.path().join("ontology/shapes/core.ttl").exists(),
        "core constrains nothing, so it ships no shape file"
    );
}

#[test]
fn a_module_left_out_leaves_its_shapes_behind() {
    let ws = workspace(&["core"], true);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    assert!(
        !out.path().join("ontology/shapes/document.ttl").exists(),
        "document was not selected, so its shapes must not cross either"
    );
}
```


A publication ships a *set*, not a list of files, and the three ways a set
can fail to be closed each get a test. `[document]` alone names an import the
selection does not carry; `[orphan]` names one the tree does not hold; and a
name that is neither refuses before anything is projected. Each refusal names
both ends, because "incomplete module set" without the two module names leaves
the maintainer to guess.

<a name="chunk-modules-import-outside-selection"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-import-outside-selection`</sub>

```rust {#modules-import-outside-selection file="tests/region_repo_modules.rs"}
#[test]
fn an_import_outside_the_selection_is_refused_naming_both_modules() {
    let ws = workspace(&["document"], true);
    let err = project_err(ws.path());
    assert!(
        err.contains("`document`") && err.contains("`core`"),
        "names the importing module and the missing import: {err}"
    );
    assert!(
        err.contains("x0k:ontology-module/core"),
        "says what to add under publishes: {err}"
    );
}
```

<a name="chunk-modules-import-absent"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-import-absent`</sub>

```rust {#modules-import-absent file="tests/region_repo_modules.rs"}
#[test]
fn an_import_absent_from_the_tree_is_refused_naming_it() {
    let ws = workspace(&["orphan"], true);
    let err = project_err(ws.path());
    assert!(
        err.contains("`orphan`") && err.contains("`absent`"),
        "names the module and its absent import: {err}"
    );
}
```

A module file is a vocabulary, and a vocabulary is not a place to keep
instances. A file carrying an instance line is refused rather than trimmed —
trimming would make the published file differ from the corpus file, which is the
one property the stamping rule above works to preserve.

<a name="chunk-modules-instance-line"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-instance-line`</sub>

```rust {#modules-instance-line file="tests/region_repo_modules.rs"}
#[test]
fn a_module_file_carrying_an_instance_line_is_refused() {
    let ws = workspace(&["core"], true);
    let path = ws.path().join("ontology/modules/core.ttl");
    let mut text = std::fs::read_to_string(&path).unwrap();
    text.push_str(
        "<https://0k.computer/instance/ab12> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> \
         <https://0k.computer/ontology#Concept> .\n",
    );
    std::fs::write(&path, text).unwrap();
    let err = project_err(ws.path());
    assert!(
        err.contains("`core`") && err.contains("https://0k.computer/instance/"),
        "names the module and the instance namespace: {err}"
    );
}
```

<a name="chunk-modules-not-in-tree"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-not-in-tree`</sub>

```rust {#modules-not-in-tree file="tests/region_repo_modules.rs"}
#[test]
fn a_module_that_is_not_in_the_tree_is_refused() {
    let ws = workspace(&["missing"], true);
    let err = project_err(ws.path());
    assert!(err.contains("`missing`"), "names the module: {err}");
}
```

Publishing `x0k-ontology` with no module is the coherent-looking mistake:
the crate builds its tables from module files at build time, so a tarball with
the crate and none of its input cannot compile. The refusal is on the pair, not
on either half.

<a name="chunk-modules-ontology-without-module"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-ontology-without-module`</sub>

```rust {#modules-ontology-without-module file="tests/region_repo_modules.rs"}
#[test]
fn x0k_ontology_without_a_module_is_refused() {
    let ws = workspace(&[], true);
    write_crate(ws.path(), "x0k-ontology");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication(&["demo-crate", "x0k-ontology"], &[], true),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(
        err.contains("x0k-ontology needs at least one vocabulary module"),
        "{err}"
    );
}
```

The stamp needs a version, and the version comes from the entry point's
manifest. Without an entry point it falls back to the corpus revision, and with
neither it refuses — an unstamped module file would be a vocabulary nobody can
cite.

<a name="chunk-modules-stamp-fallback"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-stamp-fallback`</sub>

```rust {#modules-stamp-fallback file="tests/region_repo_modules.rs"}
#[test]
fn without_an_entry_point_the_stamp_falls_back_to_the_corpus_rev_or_refuses() {
    let ws = workspace(&["core"], false);
    let out = tempfile::tempdir().unwrap();
    match project(ws.path(), out.path()) {
        Ok(report) => {
            let (version, _) = report.module_version.clone().expect("a stamp");
            assert_eq!(version, report.corpus_rev);
            let prov: serde_json::Value = serde_json::from_str(
                &std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap(),
            )
            .unwrap();
            assert_eq!(prov["module_version_source"], "corpus-rev");
        }
        Err(err) => {
            let err = format!("{err:#}");
            assert!(
                err.contains("no `entryPoint`") && err.contains("no corpus revision"),
                "{err}"
            );
        }
    }
}
```

A publication that ships no vocabulary at all still has documents to list.
The contents marker is replaced by the document pages and no vocabulary section
appears — the marker is a position, not a promise that modules exist.

<a name="chunk-modules-no-module-still-lists"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-no-module-still-lists`</sub>

```rust {#modules-no-module-still-lists file="tests/region_repo_modules.rs"}
#[test]
fn a_publication_shipping_no_module_still_lists_its_documents() {
    let ws = workspace(&[], true);
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");
    assert!(report.modules.is_empty());
    assert!(report.module_version.is_none());
    assert!(!out.path().join("ontology").exists(), "no modules directory");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(
        readme.contains(
            "- [The extra chapter](knowledge/implementation/demo/extra.md) — A second \
             chapter, so a document severance has something to take out.\n\n## Afterwards\n"
        ),
        "the documents are listed and no vocabulary section follows them:\n{readme}"
    );
    assert!(!readme.contains("Vocabulary modules"), "{readme}");
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["modules"], serde_json::json!([]));
    assert!(prov["module_version"].is_null());
}
```

### Where the modules land

The layout has two cases and they are mutually exclusive, which is why they
are two tests rather than one. When `x0k-ontology` is among the published
crates, the module files are its build-script input and must travel *inside* its
package or `cargo package` fails verifying the tarball. When the crate is held
back, nothing in the bundle reads them, and they keep the tree's own root
layout. Never both: one vocabulary, one copy.

<a name="chunk-modules-layout-published"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-layout-published`</sub>

```rust {#modules-layout-published file="tests/region_repo_modules.rs"}
#[test]
fn publishing_the_vocabulary_crate_puts_the_modules_inside_it() {
    let ws = workspace(&["core", "document"], true);
    write_crate(ws.path(), "x0k-ontology");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication(&["demo-crate", "x0k-ontology"], &["core", "document"], true),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    for name in ["core", "document"] {
        let inside = out
            .path()
            .join("x0k-ontology/ontology/modules")
            .join(format!("{name}.ttl"));
        assert!(inside.is_file(), "{} is not inside the crate", inside.display());
    }
    // One copy: the root layout must NOT also exist.
    assert!(
        !out.path().join("ontology").exists(),
        "the root copy shipped too — two spellings of one vocabulary"
    );
    // The record says which layout this projection used, and the README's
    // module entries point at the same place.
    assert_eq!(
        report.modules_dir.as_deref(),
        Some("x0k-ontology/ontology/modules")
    );
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["modules_dir"], "x0k-ontology/ontology/modules");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(
        readme.contains("- [`x0k-ontology/ontology/modules/core.ttl`](x0k-ontology/ontology/modules/core.ttl) —"),
        "{readme}"
    );
}
```

<a name="chunk-modules-layout-unpublished"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-layout-unpublished`</sub>

```rust {#modules-layout-unpublished file="tests/region_repo_modules.rs"}
#[test]
fn without_the_vocabulary_crate_the_modules_stay_at_the_root() {
    let ws = workspace(&["core", "document"], true);
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    for name in ["core", "document"] {
        assert!(out
            .path()
            .join("ontology/modules")
            .join(format!("{name}.ttl"))
            .is_file());
    }
    assert!(
        !out.path().join("x0k-ontology").exists(),
        "no vocabulary crate is published, so nothing goes inside one"
    );
    assert_eq!(report.modules_dir.as_deref(), Some("ontology/modules"));
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["modules_dir"], "ontology/modules");
}
```

### Severing a document

A publication may hold back a single literate *document*, by the id its
own header declares. A cargo feature can sever a crate's dependency but cannot
keep a feature-gated chapter's source out of the tarball: the chapter still
names its crate in `folio:tangleCrate`, so discovery selects it and its `@generated`
output ships as dead code a public reader is invited to read. Excluding the
document is the whole act — the projector's existing rule, that a generated file
whose source is outside the literate set is dropped, takes the code out with it.
Nothing separate deletes anything.

<a name="chunk-modules-excluded-document"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-excluded-document`</sub>

```rust {#modules-excluded-document file="tests/region_repo_modules.rs"}
#[test]
fn an_excluded_document_takes_its_generated_output_with_it() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_excluding(&["demo-crate"], &[], true, &[EXTRA_ID]),
    )
    .unwrap();
    // Both chapters and both outputs exist in the corpus before the projection.
    assert!(ws.path().join(EXTRA_REL).is_file());
    assert!(ws.path().join("demo-crate/src/extra.rs").is_file());

    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    // The document does not travel, and neither does its sidecar.
    assert!(!out.path().join(EXTRA_REL).exists(), "the excluded chapter shipped");
    assert!(!out
        .path()
        .join("knowledge/implementation/demo/extra.tangle-map.json")
        .exists());
    // Nor its `@generated` output — dropped by the rule that was already
    // there, and recorded as dropped rather than silently missing.
    assert!(
        !out.path().join("demo-crate/src/extra.rs").exists(),
        "the excluded chapter's generated code shipped"
    );
    assert!(
        report
            .dropped_generated
            .iter()
            .any(|p| p == "demo-crate/src/extra.rs"),
        "{:?}",
        report.dropped_generated
    );
    // The sibling chapter is untouched: a severance is one document, not an area.
    assert!(out.path().join(DOC_REL).is_file());
    assert!(out.path().join("demo-crate/src/lib.rs").is_file());
    assert!(!report.literate_docs.iter().any(|p| p.ends_with("extra.md")));
    assert!(report.literate_docs.iter().any(|p| p.ends_with("colophon.md")));

    // Recorded beside the excluded crates, so a reader comparing the record to
    // the tree finds every absence accounted for.
    assert_eq!(report.excluded_docs, vec![EXTRA_ID.to_string()]);
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["excluded_docs"], serde_json::json!([EXTRA_ID]));
    assert!(prov["dropped_generated"]
        .as_array()
        .unwrap()
        .iter()
        .any(|p| p == "demo-crate/src/extra.rs"));
}
```

The document grain widens what `excludes` accepts; it does not open the
edge. A URI of no recognised kind is still an error naming it, a document named
under `publishes` is refused rather than ignored — a document is not a
membership, it follows the crate it tangles to — and an `excludes` id that
matches nothing refuses too. That last one is the quiet form of the failure this
severance exists to close: an exclusion that severs nothing, silently.

<a name="chunk-modules-unrecognised-excludes"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-unrecognised-excludes`</sub>

```rust {#modules-unrecognised-excludes file="tests/region_repo_modules.rs"}
#[test]
fn an_unrecognised_excludes_uri_is_still_refused_naming_it() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_excluding(&["demo-crate"], &[], true, &["x0k:seed/something-else"]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("x0k:seed/something-else"), "names the URI: {err}");
    assert!(err.contains("`excludes` member"), "{err}");
}
```

<a name="chunk-modules-document-under-publishes"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-document-under-publishes`</sub>

```rust {#modules-document-under-publishes file="tests/region_repo_modules.rs"}
#[test]
fn a_document_under_publishes_is_refused() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &["x0k:implementation/demo/extra"]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("only `excludes` may name one"), "{err}");
}
```

<a name="chunk-modules-excluded-matches-nothing"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-excluded-matches-nothing`</sub>

```rust {#modules-excluded-matches-nothing file="tests/region_repo_modules.rs"}
#[test]
fn an_excluded_document_that_matches_nothing_is_refused() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_excluding(
            &["demo-crate"],
            &[],
            true,
            &["x0k:implementation/demo/typo"],
        ),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("x0k:implementation/demo/typo"), "{err}");
    assert!(err.contains("severs nothing"), "{err}");
}
```

### Naming a document, and a section of one

An affordance is declared inside the design that owns it, and the rest of
that design is broader than the repository. So the publication names the
section, at the address the format already has, and gets a document back:
the section's own prose and its affordance fence, under a header whose
id is the parent's qualified by the anchor and whose one edge names the
document it was cut from. Everything else about that design — its
context, and the sibling affordance this bundle could not honestly claim
— stays behind.

<a name="chunk-modules-named-section"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-named-section`</sub>

```rust {#modules-named-section file="tests/region_repo_modules.rs"}
#[test]
fn a_named_section_crosses_as_a_document_and_the_rest_of_its_design_does_not() {
    let ws = workspace(&[], true);
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();

    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    // Beside the document's own path, under its stem: where a section came
    // from is legible from the tree.
    let rel = format!("decisions/design/corpus/demo-design/{SHIPPABLE}.md");
    let text = std::fs::read_to_string(out.path().join(&rel)).expect("the section shipped");

    // A fragment carrying no header is not a folio document.
    let (header, _) = parse_envelope(&text).expect("the section carries a header");
    assert_eq!(header.id, reference.replacen('#', "%23", 1), "the anchor is percent-encoded: {text}");
    assert_eq!(header.doc_type, DocType::Design, "{text}");
    assert_eq!(header.status.map(|s| s.as_str()), Some("proposed"), "{text}");
    assert_eq!(
        header.edges.get("x0k:transcludes"),
        Some(&vec![DESIGN_ID.to_string()]),
        "the edge naming the document it was cut from: {text}"
    );
    // The section itself, heading and all, with its affordance declaration.
    assert!(text.contains("### Read a line out of a document"), "{text}");
    assert!(text.contains("affordance:read_a_line a x0k:Affordance"), "{text}");

    // The sibling affordance names a crate this publication does not ship,
    // and section granularity is exactly what keeps it out.
    assert!(!tree_carries(out.path(), "run_the_whole_fleet"));
    // Nor does the design's own prose cross, nor the whole document.
    assert!(!tree_carries(out.path(), "Context this repository has no use for"));
    assert!(!out.path().join(DESIGN_REL).exists());

    // Recorded twice, as every membership is: in the report a publisher
    // reads, and in the provenance a receiver routes an edit back through.
    assert_eq!(report.documents.get(&reference), Some(&rel));
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["documents"][&reference], serde_json::json!(rel));
    assert_eq!(prov["path_map"][&rel], serde_json::json!(DESIGN_REL));
}
```

Naming the document without an anchor takes the whole of it, at its own
path — the same address, read the way a transclusion with no anchor reads
it. The whole design carries the fleet affordance too, so the publication
has to say, in `excludes`, that the crate it names is one the audience
will not have; the closure rule below is what asks.

<a name="chunk-modules-named-whole-document"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-named-whole-document`</sub>

```rust {#modules-named-whole-document file="tests/region_repo_modules.rs"}
#[test]
fn a_document_named_without_an_anchor_crosses_whole() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_full(
            &["demo-crate"],
            &[],
            true,
            &["x0k:software-module/unshipped-crate"],
            &[DESIGN_ID],
        ),
    )
    .unwrap();

    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    let text = std::fs::read_to_string(out.path().join(DESIGN_REL)).expect("the design shipped");
    let design = demo_design();
    let prose = &design[..design.find("```turtle folio:graph").unwrap()];
    assert!(text.starts_with(prose), "the design's prose crosses as written:\n{text}");
    assert!(text.contains("```turtle folio:graph\naffordance:read_a_line a x0k:Affordance ;\n"), "the declaration stays as written: {text}");
    assert!(text.contains("</picture> *"), "the evidence is woven under the declaration: {text}");
    assert_eq!(report.documents.get(DESIGN_ID), Some(&DESIGN_REL.to_string()));
}
```

Selection is default-deny, and this is the test that says so: the design
sits in the corpus for every projection in this file, and crosses in
exactly the two above. Nothing reachable from a published crate, and
nothing under `decisions/`, drags it out.

<a name="chunk-modules-unnamed-document"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-unnamed-document`</sub>

```rust {#modules-unnamed-document file="tests/region_repo_modules.rs"}
#[test]
fn a_decision_document_the_publication_did_not_name_does_not_cross() {
    let ws = workspace(&[], true);
    assert!(ws.path().join(DESIGN_REL).is_file(), "the fixture is in the corpus");

    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    assert!(report.documents.is_empty(), "{:?}", report.documents);
    assert!(!out.path().join("decisions").exists());
    assert!(!tree_carries(out.path(), DESIGN_ID));
    assert!(!tree_carries(out.path(), "x0k:affordance/read_a_line"));
}
```

And an anchor that heads no section is **refused, not skipped** — the same
rule an `excludes` id matching no document already gets, for the same
reason: a name that silently selects nothing is the defect. The message
names the anchor and lists the ones the document offers, because the slug
is minted from the heading text and capped, so the anchor a reader
guesses is not always the one that resolves.

<a name="chunk-modules-anchor-matches-nothing"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-anchor-matches-nothing`</sub>

```rust {#modules-anchor-matches-nothing file="tests/region_repo_modules.rs"}
#[test]
fn an_anchor_that_heads_no_section_is_refused_naming_it() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &["x0k:design/demo-design#read-a-line-out-of-a-file"]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("read-a-line-out-of-a-file"), "names the anchor: {err}");
    assert!(err.contains("heads no section"), "{err}");
    // And tells the reader what the document does offer.
    assert!(err.contains(SHIPPABLE), "{err}");
}
```

The id half is refused the same way, and by the document's own id
rather than by its filename: a publication naming a document the corpus
does not declare has selected nothing.

<a name="chunk-modules-document-id-matches-nothing"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-document-id-matches-nothing`</sub>

```rust {#modules-document-id-matches-nothing file="tests/region_repo_modules.rs"}
#[test]
fn a_named_document_no_corpus_document_declares_is_refused() {
    let ws = workspace(&[], true);
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &["x0k:design/demo-desgin#brief"]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("x0k:design/demo-desgin"), "{err}");
    assert!(err.contains("selects nothing"), "{err}");
}
```

### A collection that is not ours

Everything above names documents in our namespace and keeps them where
our corpus keeps them. A collection somebody else wrote does neither: its
documents are typed in its own module, named in its own namespace, and
filed wherever its authors file things. `acme` is the smallest such
collection — a module declaring a namespace and one class, three reports
in three unrelated directories (one under a `docs/` of its own), and a
publication naming two of them by id. Nothing here has a registry, so the
layout the projector tries first is the built-in one, and it places none
of the three: every member is found by the id its header declares.

The module is handed over as `--vocabulary` hands it, a directory of
module files read beside the compiled set, and the projection is judged
on what crossed and where: the two named reports at the paths they have
in the collection, each declaring the `acme:` prefix the repository's own
vocabulary does not; the third report nowhere. Under the organized layout
the report under `docs/` stays under `docs/` — that directory is the
collection's, not the `docs/` convention our corpus's registry declares.

<a name="chunk-modules-outside-collection"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-outside-collection`</sub>

```rust {#modules-outside-collection file="tests/region_repo_modules.rs"}
/// The `acme` module, as an outside collection would write it: its own
/// namespace and one class, beside a `core` stub so the directory loads
/// on its own (the shape `check --vocabulary` reads).
fn acme_vocabulary() -> tempfile::TempDir {
    let dir = tempfile::tempdir().unwrap();
    std::fs::write(
        dir.path().join("core.ttl"),
        "<https://0k.computer/ontology/core> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Ontology> .\n",
    )
    .unwrap();
    std::fs::write(
        dir.path().join("acme.ttl"),
        concat!(
            "<https://0k.computer/ontology/acme> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Ontology> .\n",
            "<https://0k.computer/ontology/acme> <http://www.w3.org/2002/07/owl#imports> <https://0k.computer/ontology/core> .\n",
            "<https://0k.computer/ontology/acme> <http://purl.org/vocab/vann/preferredNamespaceUri> \"https://acme.example/ontology/\" .\n",
            "<https://acme.example/ontology/Report> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Class> .\n",
            "<https://acme.example/ontology/Report> <http://www.w3.org/2000/01/rdf-schema#isDefinedBy> <https://0k.computer/ontology/acme> .\n",
            "<https://acme.example/ontology/Report> <http://www.w3.org/2000/01/rdf-schema#label> \"Report\" .\n",
        ),
    )
    .unwrap();
    dir
}

/// The three `acme` reports: `(path, id, a line only that report says)`.
/// Two are published; the draft is not.
const ACME_REPORTS: [(&str, &str, &str); 3] = [
    ("field-notes/2026/quarterly.md", "acme:report\\/q3", "What the third quarter showed."),
    ("docs/annual/summary-of-the-year.md", "acme:report\\/annual-2026", "The year, in one page."),
    ("field-notes/drafts/unfinished.md", "acme:report\\/draft", "Not ready for anyone."),
];

/// A workspace holding the `acme` reports beside the demo crate, and a
/// publication naming two of them, by id, in `acme`'s own namespace.
fn acme_workspace(statements: &str) -> tempfile::TempDir {
    let ws = workspace(&[], true);
    for (rel, id, line) in ACME_REPORTS {
        let path = ws.path().join(rel);
        std::fs::create_dir_all(path.parent().unwrap()).unwrap();
        std::fs::write(
            path,
            format!("# A report\n\n```turtle folio:document\n{id} a acme:Report ;\n    x0k:status \"draft\" .\n```\n\n{line}\n"),
        )
        .unwrap();
    }
    std::fs::write(
        ws.path().join(PUB_REL),
        with_statements(&publication(&["demo-crate"], &[], true), statements),
    )
    .unwrap();
    ws
}

const ACME_PUBLISHES: &str = "    x0k:publishes acme:report\\/q3, acme:report\\/annual-2026 ;\n";

fn project_acme(ws: &Path, out: &Path) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    let vocabulary = acme_vocabulary();
    project_publication_repo_in(
        &ws.join(PUB_REL),
        out,
        ws,
        &RepoProjectOptions { license: None, git_init: false, allow_dirty: false, emit_github: false },
        &runner_reporting(ProofOutcome::Passed),
        &Vocabulary::load(&[vocabulary.path().to_path_buf()])?,
    )
}

#[test]
fn a_collection_in_its_own_namespace_publishes_its_documents_by_id() {
    let ws = acme_workspace(ACME_PUBLISHES);
    let out = tempfile::tempdir().unwrap();
    let report = project_acme(ws.path(), out.path()).expect("the acme collection projects");

    for (rel, id, line) in &ACME_REPORTS[..2] {
        let reference = id.replace('\\', "");
        assert_eq!(report.documents.get(&reference), Some(&rel.to_string()), "{:?}", report.documents);
        let text = std::fs::read_to_string(out.path().join(rel)).expect("the report crossed where it lives");
        assert!(text.contains(line), "{text}");
        // The repository's vocabulary does not declare `acme:`, so the
        // report says where it points.
        assert!(text.contains("@prefix acme: <https://acme.example/ontology/> .\n"), "{text}");
    }
    // Named by nobody, so it stays.
    assert!(!out.path().join(ACME_REPORTS[2].0).exists());
    assert!(!tree_carries(out.path(), ACME_REPORTS[2].2));
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["path_map"][ACME_REPORTS[0].0], serde_json::json!(ACME_REPORTS[0].0));

    // The organized layout leaves a collection's own `docs/` where it is.
    let ws = acme_workspace(&format!("{ACME_PUBLISHES}    x0k:repositoryLayout \"organized\" ;\n"));
    let out = tempfile::tempdir().unwrap();
    project_acme(ws.path(), out.path()).expect("the organized acme projection");
    assert!(out.path().join(ACME_REPORTS[1].0).is_file(), "the collection's docs/ is not ours to rename");
    assert!(!out.path().join("assets/diagrams/annual/summary-of-the-year.md").exists());
}

#[test]
fn a_member_no_document_in_the_collection_declares_is_refused_by_name() {
    let ws = acme_workspace("    x0k:publishes acme:report\\/q4 ;\n");
    let out = tempfile::tempdir().unwrap();
    let err = format!("{:#}", project_acme(ws.path(), out.path()).expect_err("q4 was never written"));
    assert!(err.contains("`acme:report/q4`"), "names the member: {err}");
    assert!(err.contains("no document anywhere in the collection declares"), "{err}");
    assert!(!out.path().join("README.md").exists(), "refused before anything was written");

    // An entry point is a member: one `publishes` does not name is refused.
    let ws = acme_workspace(&format!("{ACME_PUBLISHES}    x0k:entryPoint acme:report\\/draft ;\n"));
    let err = format!("{:#}", project_acme(ws.path(), out.path()).expect_err("the draft is not published"));
    assert!(err.contains("`entryPoint` names `acme:report/draft`"), "{err}");
}
```

### A collection with no crate

Every collection above sits beside `demo-crate`. These have no crate at
all: a workspace with no `Cargo.toml` anywhere, which used to be refused
before a file was read. The first is reports alone — the `acme` reports
filed where their authors file them, and a publication naming two.
What crosses is the two reports and the module they are typed in, with
everything it imports from the directory it came from (the `core` stub
beside it, without which the directory does not load on its own); what
does not is every trace of Cargo — no manifest, no lockfile, no
toolchain, no `cargo` step. Its `tools/ci` installs the released tangler
this projection was made with, never builds one, and reads every header
against the shipped modules.

<a name="chunk-modules-no-crate"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-no-crate`</sub>

```rust {#modules-no-crate file="tests/region_repo_modules.rs"}
/// A collection with no crate: the `acme` reports, and a publication naming
/// two of them. `statements` are the publication's further header lines.
fn documents_only_workspace(statements: &str) -> tempfile::TempDir {
    let ws = tempfile::tempdir().unwrap();
    for (rel, id, line) in ACME_REPORTS {
        let path = ws.path().join(rel);
        std::fs::create_dir_all(path.parent().unwrap()).unwrap();
        std::fs::write(
            path,
            format!("# A report\n\n```turtle folio:document\n{id} a acme:Report ;\n    x0k:status \"draft\" .\n```\n\n{line}\n"),
        )
        .unwrap();
    }
    std::fs::create_dir_all(ws.path().join("publications")).unwrap();
    std::fs::write(
        ws.path().join("publications/field-notes.md"),
        format!(
            "# Field notes\n\n```turtle folio:document\npublication:field-notes a x0k:Publication ;\n    x0k:status \"proposed\" ;\n    x0k:license \"Apache-2.0\" ;\n{statements}    folio:tangleRoot \"README.md\" .\n```\n\n```markdown {{#readme}}\n# Field notes\n\nThe reports worth reading.\n```\n"
        ),
    )
    .unwrap();
    ws
}

fn project_documents_only(
    ws: &Path,
    out: &Path,
    vocabulary: &Path,
) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    project_publication_repo_in(
        &ws.join("publications/field-notes.md"),
        out,
        ws,
        &RepoProjectOptions { license: None, git_init: false, allow_dirty: false, emit_github: false },
        &Proofs::Skip,
        &Vocabulary::load(&[vocabulary.to_path_buf()])?,
    )
}

#[test]
fn a_collection_of_documents_alone_projects_with_the_vocabulary_it_is_written_in() {
    let ws = documents_only_workspace(ACME_PUBLISHES);
    let vocabulary = acme_vocabulary();
    let out = tempfile::tempdir().unwrap();
    let report = project_documents_only(ws.path(), out.path(), vocabulary.path())
        .expect("a publication of documents alone projects");

    assert!(report.crates.is_empty());
    for (rel, _, line) in &ACME_REPORTS[..2] {
        let text = std::fs::read_to_string(out.path().join(rel)).expect("the report crossed");
        assert!(text.contains(line), "{text}");
    }
    assert!(!out.path().join(ACME_REPORTS[2].0).exists(), "the draft was named by nobody");
    // Nothing of Cargo.
    for absent in ["Cargo.toml", "Cargo.lock", "rust-toolchain.toml"] {
        assert!(!out.path().join(absent).exists(), "{absent} in a projection with no crate");
    }
    // The module the reports are typed in, and the one it imports, byte for
    // byte; recorded where `check` will be pointed at them.
    for module in ["acme", "core"] {
        assert_eq!(
            std::fs::read(out.path().join(format!("ontology/modules/{module}.ttl"))).unwrap(),
            std::fs::read(vocabulary.path().join(format!("{module}.ttl"))).unwrap(),
            "{module}.ttl crossed as written"
        );
    }
    assert_eq!(report.vocabulary, vec!["acme".to_string(), "core".to_string()]);
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap()).unwrap();
    assert_eq!(prov["vocabulary"], serde_json::json!(["acme", "core"]));
    assert_eq!(prov["vocabulary_dir"], serde_json::json!("ontology/modules"));

    let ci = std::fs::read_to_string(out.path().join("tools/ci")).unwrap();
    assert!(!ci.contains("cargo "), "no Cargo step in a projection with no crate:\n{ci}");
    assert!(
        ci.contains(&format!("FOLIO_VERSION=\"${{FOLIO_VERSION:-{}}}\"", env!("CARGO_PKG_VERSION"))),
        "the tangler is pinned to the version that projected:\n{ci}"
    );
    assert!(ci.contains("https://0k.computer/folio/install.sh"), "{ci}");
    assert!(ci.contains("\"$tangler\" check --vocabulary ontology/modules --workspace . .\n"), "{ci}");
    // Nothing tangles here, so nothing is re-tangled.
    assert!(!ci.contains("\"$tangler\" tangle"), "{ci}");
}

#[test]
fn a_document_in_no_module_the_vocabulary_holds_ships_no_module() {
    // The publication names one report and the reports are typed in `acme`;
    // a directory that also holds a module nobody writes in ships only what
    // the reports need.
    let ws = documents_only_workspace("    x0k:publishes acme:report\\/q3 ;\n");
    let vocabulary = acme_vocabulary();
    std::fs::write(
        vocabulary.path().join("unused.ttl"),
        concat!(
            "<https://0k.computer/ontology/unused> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2002/07/owl#Ontology> .\n",
            "<https://0k.computer/ontology/unused> <http://purl.org/vocab/vann/preferredNamespaceUri> \"https://unused.example/ontology/\" .\n",
        ),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project_documents_only(ws.path(), out.path(), vocabulary.path()).expect("projects");
    assert_eq!(report.vocabulary, vec!["acme".to_string(), "core".to_string()]);
    assert!(!out.path().join("ontology/modules/unused.ttl").exists());
}
```

The second is code beside its documents, and none of it Rust: a page that
quotes a function out of `pkg/mod.py` with a `from=` mirror, and a
chapter that tangles `pkg/gen.py`. Neither has a crate to follow, so
both are named. Both files ship — the quoted one as written, the
generated one tangled in the projection with its sidecar — and `tools/ci`
re-tangles the chapter by its path and runs `check`, which holds the
mirror to its source.

<a name="chunk-modules-python-collection"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-python-collection`</sub>

```rust {#modules-python-collection file="tests/region_repo_modules.rs"}
/// A collection with no crate: `pkg/mod.py` by hand, a page mirroring a
/// function out of it, and a chapter tangling `pkg/gen.py`.
fn python_workspace(publishes: &str) -> tempfile::TempDir {
    let ws = tempfile::tempdir().unwrap();
    let root = ws.path();
    std::fs::create_dir_all(root.join("pkg")).unwrap();
    std::fs::write(root.join("pkg/mod.py"), "def area(w, h):\n    return w * h\n").unwrap();
    std::fs::create_dir_all(root.join("notes")).unwrap();
    std::fs::write(
        root.join("notes/area.md"),
        "# Area\n\n```turtle folio:document\ndesign:area a x0k:Design ;\n    x0k:status \"proposed\" .\n```\n\nThe whole of it:\n\n```python {#area from=\"pkg/mod.py\" symbol=\"area\"}\ndef area(w, h):\n    return w * h\n```\n",
    )
    .unwrap();
    std::fs::create_dir_all(root.join("chapters")).unwrap();
    std::fs::write(
        root.join("chapters/gen.md"),
        "# The generated half\n\n```turtle folio:document\nimplementation:pkg\\/gen a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"The constant the package exports.\" ;\n    folio:tangleCrate \"pkg\" ;\n    folio:tangleRoot \"gen.py\" .\n```\n\n```python {#root}\ndef answer():\n    return 42\n```\n",
    )
    .unwrap();
    tangle_document(&root.join("chapters/gen.md"), root, &PipelineRegistry::default())
        .expect("the chapter tangles in its collection");
    std::fs::create_dir_all(root.join("publications")).unwrap();
    std::fs::write(
        root.join("publications/pkg.md"),
        format!(
            "# pkg\n\n```turtle folio:document\npublication:pkg a x0k:Publication ;\n    x0k:status \"proposed\" ;\n    x0k:license \"Apache-2.0\" ;\n    x0k:publishes {publishes} ;\n    folio:tangleRoot \"README.md\" .\n```\n\n```markdown {{#readme}}\n# pkg\n\nA package and its pages.\n\n<!-- x0k:contents -->\n```\n"
        ),
    )
    .unwrap();
    ws
}

fn project_python(ws: &Path, out: &Path) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    project_publication_repo_in(
        &ws.join("publications/pkg.md"),
        out,
        ws,
        &RepoProjectOptions { license: None, git_init: false, allow_dirty: false, emit_github: false },
        &Proofs::Skip,
        &Vocabulary::shipped(),
    )
}

#[test]
fn a_chapter_tangling_python_and_a_mirror_of_python_ship_whole() {
    let ws = python_workspace("design:area, implementation:pkg\\/gen");
    let out = tempfile::tempdir().unwrap();
    let report = project_python(ws.path(), out.path()).expect("the package projects");

    // The mirror's source, as written, at the path the mirror names.
    assert_eq!(
        std::fs::read(out.path().join("pkg/mod.py")).unwrap(),
        std::fs::read(ws.path().join("pkg/mod.py")).unwrap()
    );
    assert_eq!(report.sources.iter().collect::<Vec<_>>(), vec!["pkg/mod.py"]);
    // The chapter, what it tangles to, and the sidecar that tangle wrote.
    assert!(report.literate_docs.contains(&std::path::PathBuf::from("chapters/gen.md")), "{:?}", report.literate_docs);
    let generated = std::fs::read_to_string(out.path().join("pkg/gen.py")).expect("the chapter's output ships");
    assert!(generated.contains("from chapters/gen.md"), "{generated}");
    assert!(generated.contains("return 42"), "{generated}");
    assert!(out.path().join("chapters/gen.tangle-map.json").is_file());
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap()).unwrap();
    assert_eq!(prov["sources"], serde_json::json!({ "pkg/mod.py": "pkg/mod.py" }));

    let ci = std::fs::read_to_string(out.path().join("tools/ci")).unwrap();
    assert!(ci.contains("\"$tangler\" tangle chapters/gen.md --workspace .\n"), "{ci}");
    assert!(ci.contains("\"$tangler\" check --workspace . .\n"), "{ci}");
    assert!(!ci.contains("cargo "), "{ci}");
}

#[test]
fn a_mirror_of_a_file_the_collection_does_not_hold_is_refused_by_name() {
    let ws = python_workspace("design:area");
    std::fs::remove_file(ws.path().join("pkg/mod.py")).unwrap();
    let out = tempfile::tempdir().unwrap();
    let err = format!("{:#}", project_python(ws.path(), out.path()).expect_err("nothing to mirror"));
    assert!(err.contains("`pkg/mod.py`") && err.contains("does not hold"), "{err}");
    assert!(!out.path().join("README.md").exists(), "refused before anything was written");
}
```

The same collection carries a tree nothing quotes
([§ "The files a publication carries"](#the-files-a-publication-carries)):
`vendor/tree`, a text file and a binary one a directory down, with a
build product beside them that must not cross. The tempdir is under no
version control, so the walk decides what the tree holds. Carrying
`pkg` instead is refused, because `pkg/gen.py` is the output of a
chapter this publication does not name.

<a name="chunk-modules-carried-tree"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-carried-tree`</sub>

```rust {#modules-carried-tree file="tests/region_repo_modules.rs"}
/// The Python collection with a `vendor/tree` beside it, and a publication
/// naming `publishes` and carrying `carries` (a Turtle literal list).
fn carrying_workspace(publishes: &str, carries: &str) -> tempfile::TempDir {
    let ws = python_workspace(&format!("{publishes} ;\n    x0k:carries {carries}"));
    let tree = ws.path().join("vendor/tree");
    std::fs::create_dir_all(tree.join("dist")).unwrap();
    std::fs::create_dir_all(tree.join("target")).unwrap();
    std::fs::write(tree.join("seed.txt"), "the seed, as text\n").unwrap();
    std::fs::write(tree.join("dist/seed.bin"), [0u8, 159, 146, 150, 255]).unwrap();
    std::fs::write(tree.join("target/build.o"), "a build product").unwrap();
    ws
}

#[test]
fn a_carried_tree_ships_as_the_collection_holds_it() {
    let ws = carrying_workspace("design:area", "\"vendor/tree\"");
    let out = tempfile::tempdir().unwrap();
    let report = project_python(ws.path(), out.path()).expect("the tree is carried");
    for rel in ["vendor/tree/seed.txt", "vendor/tree/dist/seed.bin"] {
        assert_eq!(
            std::fs::read(out.path().join(rel)).unwrap(),
            std::fs::read(ws.path().join(rel)).unwrap(),
            "{rel} crossed byte for byte"
        );
    }
    assert!(!out.path().join("vendor/tree/target").exists(), "a build product is not carried");
    assert_eq!(
        report.carried.keys().collect::<Vec<_>>(),
        vec!["vendor/tree/dist/seed.bin", "vendor/tree/seed.txt"]
    );
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap()).unwrap();
    assert_eq!(prov["sources"]["vendor/tree/seed.txt"], serde_json::json!("vendor/tree/seed.txt"));
    assert_eq!(prov["sources"]["pkg/mod.py"], serde_json::json!("pkg/mod.py"), "the mirror is still a source");
}

#[test]
fn a_carried_path_that_is_not_plain_not_held_or_an_unshipped_output_is_refused() {
    for (carries, expected) in [
        ("\"../outside\"", "not a plain collection-relative path"),
        ("\"vendor/absent\"", "does not hold"),
        ("\"pkg\"", "generated from chapters/gen.md"),
    ] {
        let ws = carrying_workspace("design:area", carries);
        let out = tempfile::tempdir().unwrap();
        let err = format!("{:#}", project_python(ws.path(), out.path()).expect_err(carries));
        assert!(err.contains(expected), "{carries}: {err}");
        assert!(!out.path().join("README.md").exists(), "{carries}: refused before anything was written");
    }
}
```

A chapter whose target no crate owns, sitting in an area the publication
ships, used to be left out without a word. It is refused now, by id, and
the publication's answer — excluding it here — is what lets the
projection through. The demo area gains a chapter tangling a Python
script beside `demo-crate`'s two.

<a name="chunk-modules-unnamed-chapter"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-unnamed-chapter`</sub>

```rust {#modules-unnamed-chapter file="tests/region_repo_modules.rs"}
const SCRIPT_ID: &str = "x0k:implementation/demo/script";

fn with_script_chapter(ws: &Path) {
    std::fs::write(
        ws.join("knowledge/implementation/demo/script.md"),
        format!(
            "# The release script\n\n```turtle folio:document\n{} a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    folio:tangleRoot \"tools/release.py\" .\n```\n\n```python {{#root}}\nprint(\"release\")\n```\n",
            turtle_id(SCRIPT_ID)
        ),
    )
    .unwrap();
}

#[test]
fn a_chapter_no_crate_owns_beside_shipped_chapters_is_refused_until_named_or_excluded() {
    let ws = workspace(&[], true);
    with_script_chapter(ws.path());
    let err = project_err(ws.path());
    assert!(err.contains(SCRIPT_ID), "names the chapter: {err}");
    assert!(err.contains("knowledge/implementation/demo/script.md"), "{err}");
    assert!(err.contains("neither publishes nor excludes"), "{err}");

    std::fs::write(
        ws.path().join(PUB_REL),
        publication_excluding(&["demo-crate"], &[], true, &[SCRIPT_ID]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("excluded, it is a decision on the record");
    assert!(report.excluded_docs.contains(&SCRIPT_ID.to_string()));
    assert!(!out.path().join("tools/release.py").exists());
}

#[test]
fn a_relative_output_dir_projects() {
    let ws = workspace(&[], true);
    let out = tempfile::tempdir().unwrap();
    // The same directory, named relative to where the test runs.
    let cwd = std::env::current_dir().unwrap();
    let common = cwd.ancestors().find(|a| out.path().starts_with(a)).expect("one filesystem root");
    let mut relative = std::path::PathBuf::new();
    for _ in cwd.strip_prefix(common).unwrap().components() {
        relative.push("..");
    }
    relative.push(out.path().strip_prefix(common).unwrap());
    assert!(relative.is_relative());
    project(ws.path(), &relative).expect("a relative output dir projects");
    assert!(out.path().join("README.md").is_file());
}
```

### A publication's own build policy

The fixture publication above states the policy the `x0k-folio`
publication states for its marks, and nothing else of ours. An outside
publication may state none of it, and then every item takes its neutral
default ([§ "The publication's build policy"](#the-publications-build-policy)):
no toolchain pinned and no floor claimed, no supply-chain policy and no
step that would run one, no Git pin check, no status or actor mark
beside a row — only the affordance's own icon — and the licence it
names, here `Apache-2.0` with no copyright holder, which that licence's
text does not ask for. Stating one item carries exactly that item; a
workspace that pins its own toolchain has it carried as found. A stated
Git pin is the only Git source the projection admits, both in the
manifests and in the lockfile `tools/check-git-pins` reads, and a
publication's own `deny.toml` reaches the repository as the policy
itself, with the `cargo deny` step that runs it.

<a name="chunk-modules-build-policy"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-build-policy`</sub>

```rust {#modules-build-policy file="tests/region_repo_modules.rs"}
/// The shippable affordance's publication as somebody else would write
/// it: `Apache-2.0` with no holder, and not one policy statement beyond
/// `statements`.
fn policy_free_publication(statements: &str) -> String {
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    let doc = publication_publishing(&["demo-crate"], &[reference.as_str()])
        .replace(
            "    x0k:license \"MIT\" ;\n    x0k:copyright \"Demo Authors\" ;\n",
            "    x0k:license \"Apache-2.0\" ;\n",
        )
        .replace(MARKS, "");
    with_statements(&doc, statements)
}

fn read(out: &Path, rel: &str) -> String {
    std::fs::read_to_string(out.join(rel)).unwrap_or_else(|e| panic!("{rel}: {e}"))
}

#[test]
fn a_publication_stating_no_policy_projects_with_the_neutral_defaults() {
    let ws = workspace(&[], true);
    std::fs::write(ws.path().join(PUB_REL), policy_free_publication("")).unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("a publication stating no policy projects");

    // No toolchain pinned, no floor claimed, and no crate inheriting one.
    assert!(!out.path().join("rust-toolchain.toml").exists());
    let root = read(out.path(), "Cargo.toml");
    assert!(root.contains("[workspace.package]\nedition = \"2021\"\n\n"), "{root}");
    assert!(!root.contains("rust-version"), "{root}");
    let manifest = read(out.path(), "demo-crate/Cargo.toml");
    assert!(!manifest.contains("rust-version"), "{manifest}");
    // No supply-chain policy, no step that would run one, no pin check.
    assert!(!out.path().join("deny.toml").exists());
    assert!(!out.path().join("tools/check-git-pins").exists());
    let ci = read(out.path(), "tools/ci");
    assert!(!ci.contains("check-git-pins") && !ci.contains("cargo deny"), "{ci}");
    // Nothing of ours crosses into somebody else's repository.
    for ours in ["dialog-db", "Dialog", "x0k-folio publication"] {
        assert!(!tree_carries(out.path(), ours), "`{ours}` crossed into an outside publication");
    }
    // The licence it names, and no holder asked of it.
    assert_eq!(report.license, "Apache-2.0");
    assert!(out.path().join("LICENSE-APACHE").is_file());
    assert!(!out.path().join("LICENSE-MIT").exists());
    assert!(manifest.contains("license = \"Apache-2.0\""), "{manifest}");
    // The row shows the affordance's own mark, and no actor or status mark.
    assert_eq!(report.figures.keys().collect::<Vec<_>>(), ["read-a-line"], "{:?}", report.figures);
    let page = read(out.path(), SHIPPABLE_PAGE);
    assert!(!page.contains("human-light.svg") && !page.contains("claimed-light.svg"), "{page}");
}

#[test]
fn a_policy_the_publication_states_is_the_one_the_projection_carries() {
    // A floor, and only a floor.
    let ws = workspace(&[], true);
    std::fs::write(ws.path().join(PUB_REL), policy_free_publication("    x0k:rustVersion \"1.70\" ;\n")).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    let root = read(out.path(), "Cargo.toml");
    assert!(root.contains("[workspace.package]\nedition = \"2021\"\nrust-version = \"1.70\"\n"), "{root}");
    let manifest = read(out.path(), "demo-crate/Cargo.toml");
    assert!(manifest.contains("rust-version = { workspace = true }"), "{manifest}");
    assert!(!out.path().join("rust-toolchain.toml").exists(), "a floor pins no toolchain");

    // A toolchain, stated: the projection pins that channel.
    std::fs::write(ws.path().join(PUB_REL), policy_free_publication("    x0k:rustToolchain \"1.80.0\" ;\n")).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    let toolchain = read(out.path(), "rust-toolchain.toml");
    assert!(toolchain.contains("[toolchain]\nchannel = \"1.80.0\"\n"), "{toolchain}");
    assert!(!read(out.path(), "Cargo.toml").contains("rust-version"));

    // Unstated, a workspace's own toolchain file is carried as found.
    std::fs::write(ws.path().join(PUB_REL), policy_free_publication("")).unwrap();
    std::fs::write(ws.path().join("rust-toolchain.toml"), "[toolchain]\nchannel = \"1.81.0\"\n").unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    assert_eq!(read(out.path(), "rust-toolchain.toml"), "[toolchain]\nchannel = \"1.81.0\"\n");
}

/// The one Git revision the Git tests pin, and a supply-chain policy a
/// publication might state for it.
const PIN: &str = "https://github.com/dialog-db/dialog-db?rev=3fac7ad3e691d401fb5c18c18ffb23de74342742";
const DENY_POLICY: &str = "[sources]\nunknown-git = \"deny\"\nallow-git = [\"https://github.com/dialog-db/dialog-db\"]\n";

#[test]
fn a_stated_git_pin_is_the_only_git_source_the_projection_admits() {
    let ws = workspace(&[], true);
    let doc = with_statements(&publication(&["demo-crate"], &[], true), &format!("    x0k:gitPin \"{PIN}\" ;\n"));
    std::fs::write(ws.path().join(PUB_REL), format!("{doc}\n```toml {{#deny file=\"deny.toml\"}}\n{DENY_POLICY}```\n")).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    // The publication's policy, as the policy itself.
    assert_eq!(read(out.path(), "deny.toml"), DENY_POLICY);
    let ci = read(out.path(), "tools/ci");
    assert!(ci.contains("set -eu\nsh tools/check-git-pins\n"), "{ci}");
    assert!(ci.contains("cargo deny --offline check"), "{ci}");
    let approved = "git+https://github.com/dialog-db/dialog-db?rev=3fac7ad3e691d401fb5c18c18ffb23de74342742#3fac7ad3e691d401fb5c18c18ffb23de74342742";
    for (source, expected) in [
        (approved.to_string(), true),
        (approved.replace("3fac7ad3e691d401fb5c18c18ffb23de74342742", "0000000000000000000000000000000000000000"), false),
        (approved.replace("dialog-db/dialog-db", "someone/another"), false),
    ] {
        std::fs::write(out.path().join("Cargo.lock"), format!("version = 4\n[[package]]\nname = \"dialog-query\"\nversion = \"0.1.0\"\nsource = \"{source}\"\n")).unwrap();
        let status = std::process::Command::new("sh").arg("tools/check-git-pins")
            .current_dir(out.path()).output().unwrap().status;
        assert_eq!(status.success(), expected, "{source}");
    }
}

#[test]
fn a_git_dependency_the_publication_does_not_pin_is_refused_before_resolution() {
    let ws = workspace(&[], true);
    let manifest = ws.path().join("demo-crate/Cargo.toml");
    let text = std::fs::read_to_string(&manifest).unwrap();
    std::fs::write(manifest, format!("{text}\ndialog-query = {{ git = \"https://github.com/dialog-db/dialog-db\", rev = \"0000000000000000000000000000000000000000\" }}\n")).unwrap();
    // Pinned at another revision.
    std::fs::write(
        ws.path().join(PUB_REL),
        with_statements(&publication(&["demo-crate"], &[], true), &format!("    x0k:gitPin \"{PIN}\" ;\n")),
    )
    .unwrap();
    let error = project_err(ws.path());
    assert!(error.contains("not a revision this publication pins"), "{error}");
    assert!(error.contains("at `0000000000000000000000000000000000000000`"), "{error}");
    // Pinned nowhere: the same refusal, naming the statement that would admit it.
    std::fs::write(ws.path().join(PUB_REL), publication(&["demo-crate"], &[], true)).unwrap();
    let error = project_err(ws.path());
    assert!(error.contains("x0k:gitPin \"https://github.com/dialog-db/dialog-db?rev=<commit>\""), "{error}");
}
```

What a publication affords is derived from the modules it publishes, so a
declaration it discloses may not name a module the audience will not have.
The fleet affordance names a crate this publication does not ship, and
naming its section is refused with the affordance, the reference that
published it, and the crate — everything a publisher needs to either ship
the crate or sever it by name.

<a name="chunk-modules-affordance-closure-refused"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-closure-refused`</sub>

```rust {#modules-affordance-closure-refused file="tests/region_repo_modules.rs"}
#[test]
fn a_published_affordance_naming_an_unshipped_module_is_refused() {
    let ws = workspace(&[], true);
    let reference = format!("{DESIGN_ID}#run-the-whole-fleet");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("x0k:affordance/run_the_whole_fleet"), "{err}");
    assert!(err.contains(&reference), "names what published it: {err}");
    assert!(err.contains("unshipped-crate"), "{err}");
    assert!(err.contains("neither publishes nor excludes"), "{err}");
}
```

Severing the crate by name is the publication saying so, and then the
declaration crosses: the audience reads an affordance whose enabling module
the publication has told them, in the same edge that severs a dependency,
they do not get.

<a name="chunk-modules-affordance-closure-excluded"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-closure-excluded`</sub>

```rust {#modules-affordance-closure-excluded file="tests/region_repo_modules.rs"}
#[test]
fn a_published_affordance_naming_an_excluded_module_crosses() {
    let ws = workspace(&[], true);
    let reference = format!("{DESIGN_ID}#run-the-whole-fleet");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_full(
            &["demo-crate"],
            &[],
            true,
            &["x0k:software-module/unshipped-crate"],
            &[reference.as_str()],
        ),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("an excluded module is a stated absence");
    assert!(tree_carries(out.path(), "run_the_whole_fleet"));
}
```

### The contents page

An area's teaching order lives in no field of any header, so the contents
marker may carry one: a line per area, `<area>: <stem> …`. It names a *spine*,
not a membership list — a named chapter is pulled ahead of path order, and
everything the spine does not name still ships, after the named ones, by path.

<a name="chunk-modules-reading-order"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-reading-order`</sub>

```rust {#modules-reading-order file="tests/region_repo_modules.rs"}
#[test]
fn the_contents_marker_may_author_a_reading_order() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace(
            "<!-- x0k:contents -->",
            "<!-- x0k:contents\ndemo: extra\n-->",
        ),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let extra = readme.find("demo/extra.md").expect("extra is listed");
    let colophon = readme.find("demo/colophon.md").expect("colophon is listed");
    assert!(
        extra < colophon,
        "the spine orders `extra` ahead of the path order:\n{readme}"
    );
}
```

A spine name that ships nothing is stale, and stale is silent unless it
refuses — the ordering would simply stop applying and nobody would see it. The
same holds for an area the publication ships nothing from: an ordering with no
subject.

<a name="chunk-modules-reading-order-unshipped-doc"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-reading-order-unshipped-doc`</sub>

```rust {#modules-reading-order-unshipped-doc file="tests/region_repo_modules.rs"}
#[test]
fn a_reading_order_naming_an_unshipped_document_is_refused() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace(
            "<!-- x0k:contents -->",
            "<!-- x0k:contents\ndemo: colophon renamed-away\n-->",
        ),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(
        err.contains("renamed-away") && err.contains("`demo`"),
        "names the stale stem and its area: {err}"
    );
}
```

<a name="chunk-modules-reading-order-unshipped-area"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-reading-order-unshipped-area`</sub>

```rust {#modules-reading-order-unshipped-area file="tests/region_repo_modules.rs"}
#[test]
fn a_reading_order_naming_an_unshipped_area_is_refused() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace("<!-- x0k:contents -->", "<!-- x0k:contents\nfolio: format\n-->"),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("`folio`"), "names the absent area: {err}");
}
```

The concept form is what the book uses. A `# ` line heads a group, the `> `
line under it is the group's own sentence, and the members are
`<area>/<stem>` — so the page reads as concepts rather than as crates, and a
crate is visible only where it always was, in a chapter's own path.

<a name="chunk-modules-concept-groups"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-concept-groups`</sub>

```rust {#modules-concept-groups file="tests/region_repo_modules.rs"}
#[test]
fn concept_groups_head_the_page_verbatim_with_their_blurbs() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace(
            "<!-- x0k:contents -->",
            "<!-- x0k:contents\n# What the demo is\n> Two chapters, and the order they teach in.\n  demo/extra\n  demo/colophon\n-->",
        ),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let expected = "\
### What the demo is

Two chapters, and the order they teach in.

- [The extra chapter](knowledge/implementation/demo/extra.md) — A second chapter, so a document severance has something to take out.
- [The demo colophon](knowledge/implementation/demo/colophon.md) — The demo crate's one exported function, and where it trims.
";
    assert!(readme.contains(expected), "the grouped contents page:\n{readme}");
    assert!(
        !readme.contains("### `demo-crate`"),
        "the crate no longer heads a section:\n{readme}"
    );
}
```

Four refusals guard the concept form, and the two that matter most are the
ones the spine could not make. A member that ships nothing is stale, as it
always was. A shipped document that *no* group names is the chapter that
would drop out of the book unseen — the spine listed it by path and looked
complete. A document two groups both claim is the same chapter printed twice
under contradictory concepts. And a marker carrying both forms is two
different promises about one page, so it refuses rather than half-applying
either.

<a name="chunk-modules-group-unshipped-member"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-group-unshipped-member`</sub>

```rust {#modules-group-unshipped-member file="tests/region_repo_modules.rs"}
#[test]
fn a_group_naming_an_unshipped_document_is_refused() {
    let err = project_err_with_marker(
        "<!-- x0k:contents\n# Everything\n  demo/colophon\n  demo/extra\n  demo/renamed-away\n-->",
    );
    assert!(
        err.contains("demo/renamed-away") && err.contains("Everything"),
        "names the stale member and the group that names it: {err}"
    );
}
```

<a name="chunk-modules-group-unnamed-document"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-group-unnamed-document`</sub>

```rust {#modules-group-unnamed-document file="tests/region_repo_modules.rs"}
#[test]
fn a_shipped_document_that_no_group_names_is_refused() {
    let err = project_err_with_marker("<!-- x0k:contents\n# Half of it\n  demo/colophon\n-->");
    assert!(
        err.contains("demo/extra"),
        "names the chapter that would have dropped out of the book: {err}"
    );
}
```

<a name="chunk-modules-group-claimed-twice"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-group-claimed-twice`</sub>

```rust {#modules-group-claimed-twice file="tests/region_repo_modules.rs"}
#[test]
fn a_document_two_groups_both_claim_is_refused() {
    let err = project_err_with_marker(
        "<!-- x0k:contents\n# First\n  demo/colophon\n  demo/extra\n# Second\n  demo/extra\n-->",
    );
    assert!(
        err.contains("demo/extra") && err.contains("First") && err.contains("Second"),
        "names the document and both groups: {err}"
    );
}
```

<a name="chunk-modules-group-mixed-forms"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-group-mixed-forms`</sub>

```rust {#modules-group-mixed-forms file="tests/region_repo_modules.rs"}
#[test]
fn a_marker_mixing_groups_with_a_reading_order_is_refused() {
    let err = project_err_with_marker(
        "<!-- x0k:contents\n# Everything\n  demo/colophon\n  demo/extra\ndemo: extra\n-->",
    );
    assert!(err.contains("mixes"), "refuses rather than half-applying either: {err}");
}
```

The last two refusals are both about a README that would be quietly less
than the repository. A publication with documents and modules to list and no
marker has nowhere to put them; a document with no `x0k:summary` cannot be
described, and a link with no description is exactly the degradation the
contents page exists to prevent.

<a name="chunk-modules-no-contents-marker"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-no-contents-marker`</sub>

```rust {#modules-no-contents-marker file="tests/region_repo_modules.rs"}
#[test]
fn a_publication_with_no_contents_marker_is_refused() {
    let ws = workspace(&["core", "document"], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        doc.replace("<!-- x0k:contents -->\n\n", ""),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(
        err.contains("x0k:contents") && err.contains("2 vocabulary module"),
        "names the missing marker and what had nowhere to go: {err}"
    );
}
```

<a name="chunk-modules-document-without-summary"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-document-without-summary`</sub>

```rust {#modules-document-without-summary file="tests/region_repo_modules.rs"}
#[test]
fn a_document_without_a_summary_is_refused_naming_it() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(EXTRA_REL)).unwrap();
    let stripped: String = doc
        .lines()
        .filter(|l| !l.starts_with("    x0k:summary"))
        .map(|l| format!("{l}\n"))
        .collect();
    std::fs::write(ws.path().join(EXTRA_REL), stripped).unwrap();
    let err = project_err(ws.path());
    assert!(
        err.contains("demo/extra.md") && err.contains("summary"),
        "names the undescribed document: {err}"
    );
}
```


### The affordance rows

The contents page opens with what the repository affords, when the
publication names any affordance. The shippable section of the demo design
is one declaration — claimed for a human, enabled by the demo crate — and
the fixture's verb chapter is a prose-only document in the demo crate's
area that ships because its area does, never by name; the signifier in it
says `demo-line` on the CLI signifies that affordance. So the page opens
with one line and one row: the title linked to the projected section, who
it is for, the cue as its surface and its name, and the verb chapter linked
the way the groups below link theirs — ahead of the first chapter group,
inside the page the contents marker already stood for. The line's picture is
the affordance's own mark, read from the declaration beside its block and
bound to the publication's palette, light and dark under `affordances/`; the
page beside it shows the person's mark from the class page and the open ring;
each is named in the report, never in the provenance seam: an icon's source
is its declaration, not the bound file.

<a name="chunk-modules-affordance-rows"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-rows`</sub>

```rust {#modules-affordance-rows file="tests/region_repo_modules.rs"}
#[test]
fn the_contents_page_opens_with_the_affordances_the_publication_publishes() {
    let ws = workspace(&[], true);
    declare_signifier(ws.path());
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let expected = "\
## What is here

**What it can do.** Each capability is declared once, in the design that owns it, and has a page projected from that declaration: who it is for, the cues that reach it, the chapters that realize it, and the tests that prove it, bodies and all.

- <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"affordances/read-a-line-dark.svg\"><img alt=\"Read a line out of a document\" src=\"affordances/read-a-line-light.svg\" height=\"20\"></picture> **[Read a line out of a document](decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)** — `cli` `demo-line` · declared

### `demo-crate`
";
    assert!(readme.contains(expected), "the list opens the contents page:\n{readme}");
    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    assert!(page.contains("*declared* · for a person · reachable through `cli` `demo-line`\n\n*realized in* [The demo verbs](../../../../knowledge/implementation/demo/verbs.md)\n"), "the cue and the chapter are on the page:\n{page}");

    let light = std::fs::read_to_string(out.path().join("affordances/read-a-line-light.svg"))
        .expect("the light icon is written");
    let dark = std::fs::read_to_string(out.path().join("affordances/read-a-line-dark.svg"))
        .expect("the dark icon is written");
    for svg in [&light, &dark] {
        assert!(svg.contains("role=\"img\" aria-label=\"Read a line out of a document\""), "{svg}");
        assert!(
            svg.contains("<rect x=\"6.5\" y=\"9.5\" width=\"7\" height=\"4\" rx=\"0.5\""),
            "the design's tangle mark, as declared: {svg}"
        );
        assert!(svg.contains("stroke-linecap=\"round\""), "the profile's caps: {svg}");
    }
    // Bound to the publication's palette, light and dark, on a
    // transparent ground.
    assert!(light.contains("stroke=\"#b88e44\"") && light.contains("stroke=\"#111111\""), "gold and ink:\n{light}");
    assert!(dark.contains("stroke=\"#96b4dc\"") && dark.contains("stroke=\"#e2e8f0\""), "blue and slate:\n{dark}");
    // The person's mark from the class page, for the page's header; and
    // only the marks used.
    let person = std::fs::read_to_string(out.path().join("affordances/human-light.svg"))
        .expect("the actor mark is written");
    assert!(person.contains("aria-label=\"Human\""), "{person}");
    assert!(person.contains("<circle cx=\"8\" cy=\"4.5\" r=\"2.5\""), "the design's bust: {person}");
    assert!(page.contains("affordances/human-light.svg\" height=\"20\""), "the actor mark is on the page: {page}");
    assert!(!out.path().join("affordances/aiagent-light.svg").exists(), "only the icons used");
    assert!(!out.path().join("affordances/actor-light.svg").exists());
    // A signifier and no proof: the open ring, and only that ring.
    let ring = std::fs::read_to_string(out.path().join("affordances/declared-light.svg"))
        .expect("the status ring is written");
    assert!(ring.contains("aria-label=\"declared\""), "{ring}");
    assert_eq!(ring.matches("<circle").count(), 1, "an open ring: {ring}");
    assert!(page.contains("affordances/declared-light.svg\" height=\"16\""), "the ring is on the page: {page}");
    assert!(!out.path().join("affordances/claimed-light.svg").exists());

    assert_eq!(
        report.figures,
        std::collections::BTreeMap::from([
            ("declared".to_string(), "affordances/declared-light.svg".to_string()),
            ("human".to_string(), "affordances/human-light.svg".to_string()),
            ("read-a-line".to_string(), "affordances/read-a-line-light.svg".to_string()),
        ])
    );
    assert!(report.proofs.is_empty() && report.proofs_run, "nothing to run, and nothing skipped");
    let prov = std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap();
    assert!(!prov.contains("affordances/"), "a bound icon has no corpus source to record: {prov}");
}
```

A claim on both kinds of actor gets the genus mark — the person and the
chip, one icon from the Actor page — and a line with no cue names none:
with no signifier anywhere in the fixture, the affordance is reachable
through nothing the audience can perceive and presented by no chapter,
and the line carries its status alone rather than guessing at a face.

<a name="chunk-modules-affordance-actor-set"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-actor-set`</sub>

```rust {#modules-affordance-actor-set file="tests/region_repo_modules.rs"}
#[test]
fn a_claim_on_both_actors_gets_both_marks_and_an_unreached_face_a_dash() {
    let ws = workspace(&[], true);
    let design = std::fs::read_to_string(ws.path().join(DESIGN_REL)).unwrap();
    std::fs::write(
        ws.path().join(DESIGN_REL),
        design.replace("x0k:claimedFor x0k:actor\\/human ;", "x0k:claimedFor x0k:actor\\/human, x0k:actor\\/ai_agent ;"),
    )
    .unwrap();
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let row = "- <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"affordances/read-a-line-dark.svg\"><img alt=\"Read a line out of a document\" src=\"affordances/read-a-line-light.svg\" height=\"20\"></picture> **[Read a line out of a document](decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)** — claimed\n";
    assert!(readme.contains(row), "no cue, and nothing else claimed:\n{readme}");

    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    assert!(page.contains("affordances/actor-light.svg\" height=\"20\""), "the genus mark on the page: {page}");
    let svg = std::fs::read_to_string(out.path().join("affordances/actor-light.svg"))
        .expect("the mark for both is written");
    assert!(svg.contains("aria-label=\"Actor\""), "{svg}");
    assert!(svg.contains("<circle") && svg.contains("<rect"), "the person and the chip: {svg}");
    // Neither signifier nor proof: the dotted ring.
    let ring = std::fs::read_to_string(out.path().join("affordances/claimed-light.svg"))
        .expect("the status ring is written");
    assert!(ring.contains("aria-label=\"claimed\"") && ring.contains("stroke-dasharray=\"1 2\""), "{ring}");
    assert_eq!(report.figures.len(), 3, "the affordance's own mark, one actor mark and one ring: {:?}", report.figures);
    assert!(!out.path().join("affordances/human-light.svg").exists());
}
```

A publication that names no affordance gets exactly the contents page it
always had: no lead line, no table, no icon directory, no report line.
The opening is not a section that can be empty; it is absent.

<a name="chunk-modules-affordance-none"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-none`</sub>

```rust {#modules-affordance-none file="tests/region_repo_modules.rs"}
#[test]
fn a_publication_naming_no_affordance_renders_the_contents_page_unchanged() {
    let ws = workspace(&[], true);
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(
        readme.contains("## What is here\n\n### `demo-crate`\n\n- [The demo colophon]"),
        "the page opens with its first group:\n{readme}"
    );
    assert!(!readme.contains("affords") && !readme.contains("<picture"), "{readme}");
    assert!(!out.path().join("affordances").exists(), "no affordance, no directory");
    assert!(report.figures.is_empty(), "{:?}", report.figures);
}
```

The standalone marker an earlier projector replaced, `<!-- x0k:affordances
-->`, is a comment like any other now: a README still carrying it is left
verbatim, and nothing refuses over it.

<a name="chunk-modules-affordance-old-marker"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-old-marker`</sub>

```rust {#modules-affordance-old-marker file="tests/region_repo_modules.rs"}
#[test]
fn the_retired_affordances_marker_is_left_verbatim() {
    let ws = workspace(&[], true);
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(ws.path().join(PUB_REL), with_affordances_marker(&doc)).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("the marker is only a comment");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(
        readme.contains("## What you can do here\n\n<!-- x0k:affordances -->\n\n## Afterwards\n"),
        "left as written:\n{readme}"
    );
    assert!(!out.path().join("affordances").exists());
}
```

### The proofs, and what a row rests on

A chunk that tangles a test may say what it proves, and the affordance
reads its status from that and from the run. The fixture's proof chapter
is a third chapter of the demo crate: it tangles one test to
`tests/proof.rs`, names the shippable affordance on the fence, and in its
one sentence of prose links the concept page it presupposes and the
affordance it realizes — the links are the edges, and the header
declares none. It is tangled by the real tangler, so the proof the
projector reads is the one the tangle used.

<a name="chunk-modules-proof-fixture"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-fixture`</sub>

```rust {#modules-proof-fixture file="tests/region_repo_modules.rs"}
const PROOF_REL: &str = "knowledge/implementation/demo/proof.md";
const PROOF_ID: &str = "x0k:implementation/demo/proof";
const CONCEPT_ID: &str = "x0k:wiki/first-lines";
const CONCEPT_REL: &str = "knowledge/wiki/first-lines.md";
const PROOF_TEST: &str = "x0k:test/demo-crate/tests/proof.rs::a_line_is_read";
const SHIPPABLE_PAGE: &str = "decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md";

/// A tangled chapter of the demo crate whose one chunk tangles a test and
/// says it proves `proves`, and which presupposes the concept page.
fn declare_proof(ws: &Path, proves: &str) {
    std::fs::write(
        ws.join(PROOF_REL),
        format!(
            "# Proving the demo\n\n```turtle folio:document\n{} a x0k:Implementation ;\n    x0k:status \"draft\" ;\n    x0k:summary \"The test that proves a line is read.\" ;\n    folio:tangleCrate \"demo-crate\" ;\n    folio:tangleRoot \"tests/proof.rs\" .\n```\n\nReads [First lines]({CONCEPT_ID}) to [read a line]({proves}).\n\n```rust {{#root proves=\"{proves}\"}}\n#[test]\nfn a_line_is_read() {{\n    assert_eq!(demo_crate::parse_line(\" a \\nb\"), \"a\");\n}}\n```\n",
            turtle_id(PROOF_ID)
        ),
    )
    .unwrap();
    tangle_document(&ws.join(PROOF_REL), ws, &PipelineRegistry::default()).expect("tangle proof");
}

/// The concept page the proof chapter presupposes, carrying a review card.
fn write_concept(ws: &Path) {
    std::fs::create_dir_all(ws.join("knowledge/wiki")).unwrap();
    std::fs::write(
        ws.join(CONCEPT_REL),
        format!(
            "# First lines\n\n```turtle folio:document\n{} a x0k:Wiki ;\n    x0k:status \"draft\" ;\n    x0k:summary \"What the first line of a text is.\" .\n```\n\nThe first line is the text up to its first newline.\n\n```turtle folio:graph\nx0k:prompt\\/first-lines-definition a x0k:Prompt ;\n    x0k:subtype \"qa\" ;\n    x0k:q \"What is the first line?\" ;\n    x0k:a \"The text up to the first newline.\" .\n```\n",
            turtle_id(CONCEPT_ID)
        ),
    )
    .unwrap();
}

/// A publication naming the shippable section and `documents` besides,
/// its contents marker in the group form claiming every demo chapter.
fn grouped_publication(documents: &[&str]) -> String {
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    let mut named = vec![reference.as_str()];
    named.extend_from_slice(documents);
    publication_publishing(&["demo-crate"], &named).replace(
        "<!-- x0k:contents -->",
        "<!-- x0k:contents\n# What the demo is\n> Two chapters, and the test that proves them.\n  demo/colophon\n  demo/extra\n  demo/proof\n-->",
    )
}
```

With the fake runner answering green, the README lists the affordance as
proven and links its page, where the filled ring stands beside the word
and the tick beside the test; the outcome is on the report,
and the same outcome is in `PROVENANCE.json` under the test's id — the
status mark is a claim, and the provenance backs it with the run.

<a name="chunk-modules-proof-proven"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-proven`</sub>

```rust {#modules-proof-proven file="tests/region_repo_modules.rs"}
#[test]
fn a_proving_chunk_lists_its_test_and_the_row_reads_proven() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let line = "- <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"affordances/read-a-line-dark.svg\"><img alt=\"Read a line out of a document\" src=\"affordances/read-a-line-light.svg\" height=\"20\"></picture> **[Read a line out of a document](decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)** — proven\n";
    assert!(readme.contains(line), "proven, and the page linked:\n{readme}");

    assert!(report.proofs_run);
    assert_eq!(report.proofs.get(PROOF_TEST), Some(&ProofOutcome::Passed), "{:?}", report.proofs);
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["proofs"][PROOF_TEST], serde_json::json!("passed"));
    assert_eq!(prov["proofs_run"], serde_json::json!(true));

    let ring = std::fs::read_to_string(out.path().join("affordances/proven-light.svg"))
        .expect("the status ring is written");
    assert!(ring.contains("aria-label=\"proven\""), "{ring}");
    assert_eq!(ring.matches("<circle").count(), 2, "a ring with its centre filled: {ring}");
    assert_eq!(report.figures.get("proven").map(String::as_str), Some("affordances/proven-light.svg"));
    assert!(!out.path().join("affordances/declared-light.svg").exists(), "only the rings used");
    // The test's own mark, for its row on the page.
    let passed = std::fs::read_to_string(out.path().join("affordances/passed-light.svg"))
        .expect("the test mark is written");
    assert!(passed.contains("aria-label=\"passed\"") && passed.contains("<path d=\"M5 8 L7 10.5 L11 5.5\""), "the tick: {passed}");
    assert!(!out.path().join("affordances/not-run-light.svg").exists());
    // The test crossed with its chapter, as any tangled output does.
    assert!(out.path().join("demo-crate/tests/proof.rs").exists());
    assert!(report.unpublished_proof_targets.is_empty());
}
```

A red proof refuses the projection, naming the test. Nothing is claimed
over it: the README and the provenance are never written, because the
refusal lands before either.

<a name="chunk-modules-proof-refused"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-refused`</sub>

```rust {#modules-proof-refused file="tests/region_repo_modules.rs"}
#[test]
fn a_red_proof_refuses_the_projection_naming_the_test() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let err = project_with(ws.path(), out.path(), &runner_reporting(ProofOutcome::Failed))
        .expect_err("a red proof refuses");
    let err = format!("{err:#}");
    assert!(err.contains(PROOF_TEST) && err.contains("failed"), "names the test: {err}");
    assert!(!out.path().join("README.md").exists(), "no page claims what the run refused");
    assert!(!out.path().join("PROVENANCE.json").exists());
}
```

Skipping the proofs is honest in the other direction: the test is still
on the page, marked not run, and the status reads `declared` or `claimed`
as the signifiers say, never `proven`.

<a name="chunk-modules-proof-skipped"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-skipped`</sub>

```rust {#modules-proof-skipped file="tests/region_repo_modules.rs"}
#[test]
fn skipped_proofs_are_listed_and_prove_nothing() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project_with(ws.path(), out.path(), &Proofs::Skip).expect("projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(readme.contains(" — claimed\n") && !readme.contains("proven"), "{readme}");
    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    assert!(page.contains("alt=\"claimed\"") && !page.contains("alt=\"proven\""), "{page}");
    assert!(page.contains("<code>a_line_is_read</code> · <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"../../../../affordances/not-run-dark.svg\"><img alt=\"not run\" src=\"../../../../affordances/not-run-light.svg\" height=\"16\"></picture> not run ·"), "{page}");
    assert!(out.path().join("affordances/not-run-light.svg").exists() && !out.path().join("affordances/passed-light.svg").exists());
    assert!(!report.proofs_run && report.proofs.is_empty());
}
```

A replay draws what the run drew. The fixture is projected once with the
green runner and once replaying that run's record: the README, the
affordance page and the marks are byte for byte the same, the report carries
the same outcomes, and `proofs_run` says that nothing ran. A record naming no
test draws what a skip draws.

<a name="chunk-modules-proof-recorded"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-recorded`</sub>

```rust {#modules-proof-recorded file="tests/region_repo_modules.rs"}
fn projected(out: &Path, path: &str) -> String {
    std::fs::read_to_string(out.join(path)).unwrap_or_else(|e| panic!("{path}: {e}"))
}

#[test]
fn a_recorded_run_replays_to_the_page_the_run_drew() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let ran = tempfile::tempdir().unwrap();
    let run = project(ws.path(), ran.path()).expect("projection");
    assert_eq!(run.proofs.get(PROOF_TEST), Some(&ProofOutcome::Passed), "{:?}", run.proofs);

    let replayed = tempfile::tempdir().unwrap();
    let replay = project_with(ws.path(), replayed.path(), &Proofs::Recorded(run.proofs.clone()))
        .expect("projection");
    assert_eq!(replay.proofs, run.proofs, "the record is the report");
    assert!(!replay.proofs_run, "nothing ran");
    for page in ["README.md", SHIPPABLE_PAGE, "affordances/proven-light.svg", "affordances/passed-light.svg"] {
        assert_eq!(projected(ran.path(), page), projected(replayed.path(), page), "{page}");
    }

    let skipped = tempfile::tempdir().unwrap();
    project_with(ws.path(), skipped.path(), &Proofs::Skip).expect("projection");
    let unnamed = tempfile::tempdir().unwrap();
    let none = project_with(ws.path(), unnamed.path(), &Proofs::Recorded(Default::default()))
        .expect("projection");
    assert!(none.proofs.is_empty() && !none.proofs_run);
    for page in ["README.md", SHIPPABLE_PAGE] {
        assert_eq!(projected(skipped.path(), page), projected(unnamed.path(), page), "{page}");
    }
}
```

The receiver is the caller the replay exists for, so the pin that matters is
end to end and needs a cargo that would say no. The fixture's proof is made
to panic, and the clone is projected with the green runner, so its
`PROVENANCE.json` records the test as passed while a real `cargo test` would
fail it. Receiving that clone builds the reference projection; if the
receiver ran the proofs, the reference would be refused over the red test and
the receive with it. It succeeds, and finds the clone unchanged — the
replayed marks are the clone's marks.

<a name="chunk-modules-proof-receive"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-receive`</sub>

```rust {#modules-proof-receive file="tests/region_repo_modules.rs"}
#[test]
fn receiving_a_clone_replays_its_proofs_and_runs_none() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let chapter = ws.path().join(PROOF_REL);
    let text = std::fs::read_to_string(&chapter).unwrap();
    let failing = text.replace(
        "assert_eq!(demo_crate::parse_line(\" a \\nb\"), \"a\");",
        "panic!(\"a receive ran the proofs\");",
    );
    assert_ne!(failing, text, "the proof is made to fail under cargo");
    std::fs::write(&chapter, failing).unwrap();
    tangle_document(&chapter, ws.path(), &PipelineRegistry::default()).expect("tangle proof");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let clone = tempfile::tempdir().unwrap();
    project(ws.path(), clone.path()).expect("projection");
    let prov: serde_json::Value =
        serde_json::from_str(&projected(clone.path(), "PROVENANCE.json")).unwrap();
    assert_eq!(prov["proofs"][PROOF_TEST], serde_json::json!("passed"));

    let scratch = tempfile::tempdir().unwrap();
    let opts = ReceiveOptions { scratch: Some(scratch.path().to_path_buf()), ..Default::default() };
    let report = receive_repo(clone.path(), ws.path(), &opts)
        .expect("the reference replays the clone's record rather than running cargo");
    let changed: Vec<&str> = report.changes.iter().map(|c| c.path.as_str()).collect();
    assert!(changed.is_empty(), "an untouched clone reads as untouched: {changed:?}");
}
```

The one test that runs cargo. It projects the fixture and lets the default
runner ask the projected workspace for the demo proof, which is a crate
with no dependencies and one test — seconds, when there is a cargo to
run it with, and a printed skip when there is not.

<a name="chunk-modules-proof-cargo"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-cargo`</sub>

```rust {#modules-proof-cargo file="tests/region_repo_modules.rs"}
#[test]
fn the_real_cargo_runs_the_demo_proof_when_it_is_on_path() {
    let cargo = std::env::var_os("CARGO").unwrap_or_else(|| "cargo".into());
    let available = std::process::Command::new(&cargo)
        .arg("--version")
        .output()
        .is_ok_and(|o| o.status.success());
    if !available {
        eprintln!("skipped: no cargo on PATH or in $CARGO to run the demo proof with");
        return;
    }
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project_with(ws.path(), out.path(), &Proofs::Cargo).expect("projection");
    assert_eq!(report.proofs.get(PROOF_TEST), Some(&ProofOutcome::Passed), "{:?}", report.proofs);
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(readme.contains("](decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)** — proven\n"), "{readme}");
}
```

A `proves=` naming an affordance the publication does not publish is a
note, not a refusal: the proof stays in its chapter, and the audience is
not shown the claim it backs.

<a name="chunk-modules-proof-unpublished"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-proof-unpublished`</sub>

```rust {#modules-proof-unpublished file="tests/region_repo_modules.rs"}
#[test]
fn a_proof_of_an_unpublished_affordance_is_noted_and_the_row_unchanged() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/run_the_whole_fleet");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");
    assert_eq!(
        report.unpublished_proof_targets,
        vec![format!("{PROOF_ID}#root proves x0k:affordance/run_the_whole_fleet")]
    );
    assert!(report.proofs.is_empty(), "nothing was asked for: {:?}", report.proofs);
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(readme.contains("](decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)** — claimed\n"), "the line says claimed and nothing else: {readme}");
    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    assert!(!page.contains("<details>"), "no proof reaches the page: {page}");
}
```

What a group rests on is derived from its chapters' `presupposes` edges,
and links the concept page when the publication names it: the page lands
at its own path under `knowledge/wiki/`, review cards and all, and is
recorded like any named document.

<a name="chunk-modules-rests-on"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-rests-on`</sub>

```rust {#modules-rests-on file="tests/region_repo_modules.rs"}
#[test]
fn a_group_rests_on_the_concept_pages_its_chapters_presuppose() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    write_concept(ws.path());
    std::fs::write(ws.path().join(PUB_REL), grouped_publication(&[CONCEPT_ID])).unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");

    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let expected = "\
**What it ships.** Every chapter, grouped by what it is about rather than which crate its code lands in; under a group, *rests on* names the concepts a reader needs first.

### What the demo is

Two chapters, and the test that proves them.

*rests on:* [First lines](knowledge/wiki/first-lines.md)

- [The demo colophon](knowledge/implementation/demo/colophon.md)";
    assert!(readme.contains(expected), "the group rests on the page, linked at its title:\n{readme}");

    let page = std::fs::read_to_string(out.path().join(CONCEPT_REL)).expect("the concept page crossed");
    assert!(page.contains("```turtle folio:graph\nx0k:prompt\\/first-lines-definition a x0k:Prompt ;\n"), "the review card travels verbatim: {page}");
    assert_eq!(report.documents.get(CONCEPT_ID).map(String::as_str), Some(CONCEPT_REL));
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["path_map"][CONCEPT_REL], serde_json::json!(CONCEPT_REL));
    assert!(report.unpublished_concepts.is_empty());
}
```

A concept a chapter presupposes and the publication does not ship is
printed bare — the stem, no link — and noted: the wiki's writing queue.
And a concept page is named whole or not at all.

<a name="chunk-modules-rests-on-unpublished"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-rests-on-unpublished`</sub>

```rust {#modules-rests-on-unpublished file="tests/region_repo_modules.rs"}
#[test]
fn an_unpublished_concept_is_plain_text_and_noted() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    std::fs::write(ws.path().join(PUB_REL), grouped_publication(&[])).unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(readme.contains("\n\n*rests on:* first-lines\n\n- [The demo colophon]"), "{readme}");
    assert_eq!(report.unpublished_concepts, vec![CONCEPT_ID.to_string()]);
    assert!(!out.path().join("knowledge/wiki").exists());

    std::fs::write(
        ws.path().join(PUB_REL),
        grouped_publication(&[&format!("{CONCEPT_ID}#first-lines")]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("crosses whole"), "a concept page is not sectioned: {err}");
    std::fs::write(ws.path().join(PUB_REL), grouped_publication(&[CONCEPT_ID])).unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("knowledge/wiki/first-lines.md"), "names the path that is not there: {err}");
}
```

### The chapter crosses woven, and stays the same tangle

The projection's own gate is a re-tangle of every chapter and a clean
tree after it. A woven chapter has to pass that gate as the corpus bytes
did, which is the first invariant: the tangler inside the projection,
run on the woven text, rewrites nothing — not the generated file, not the
sidecar, whose hash is the woven text's. And the weave inverts: the
source is recovered from the woven chapter exactly, which is what the
receiver relies on.

<a name="chunk-modules-woven-chapter"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-woven-chapter`</sub>

```rust {#modules-woven-chapter file="tests/region_repo_modules.rs"}
#[test]
fn a_chapter_crosses_woven_and_re_tangles_clean() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    write_concept(ws.path());
    std::fs::write(ws.path().join(PUB_REL), grouped_publication(&[CONCEPT_ID])).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");

    let source = std::fs::read_to_string(ws.path().join(PROOF_REL)).unwrap();
    let woven = std::fs::read_to_string(out.path().join(PROOF_REL)).unwrap();
    assert_ne!(woven, source, "the chapter is woven, not copied");
    assert!(
        woven.contains("Reads [First lines](../../wiki/first-lines.md \"x0k:wiki/first-lines\") to [read a line](../../../decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md \"x0k:affordance/read_a_line\").\n"),
        "links land on the shipped copies, ids kept as titles:\n{woven}"
    );
    assert!(
        woven.contains("<a name=\"chunk-root\"></a><sub>[`tests/proof.rs`](../../../demo-crate/tests/proof.rs) · `#root` · proves [Read a line out of a document](../../../decisions/design/corpus/demo-design/read-a-line-out-of-a-document.md)</sub>\n\n```rust {#root proves=\"x0k:affordance/read_a_line\"}\n"),
        "the caption says the file, the chunk and the proof:\n{woven}"
    );
    assert_eq!(x0k_tangle::region_gfm::unweave_chapter(&woven), source, "the weave inverts");

    // The gate: re-tangling the woven chapter inside the projection
    // rewrites nothing.
    let generated = out.path().join("demo-crate/tests/proof.rs");
    let sidecar = out.path().join("knowledge/implementation/demo/proof.tangle-map.json");
    let (before_gen, before_side) =
        (std::fs::read_to_string(&generated).unwrap(), std::fs::read_to_string(&sidecar).unwrap());
    tangle_document(&out.path().join(PROOF_REL), out.path(), &PipelineRegistry::default())
        .expect("re-tangle inside the projection");
    assert_eq!(std::fs::read_to_string(&generated).unwrap(), before_gen, "same tangle");
    assert_eq!(std::fs::read_to_string(&sidecar).unwrap(), before_side, "same sidecar, hashed over the woven text");
}
```

### The affordance's page

The section that declares the affordance crosses as its page, and the
projector writes the evidence under the declaration: the actor and status
marks and the status word, who it is for, the chapter that said in its prose that it
realizes the affordance, and the proof test with its outcome and its body
under `<details>`, every link relative to the page.

<a name="chunk-modules-affordance-page"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-affordance-page`</sub>

```rust {#modules-affordance-page file="tests/region_repo_modules.rs"}
#[test]
fn relocated_ontology_class_pages_supply_publication_marks() {
    let ws = workspace(&[], true);
    std::fs::create_dir_all(ws.path().join("corpora/x0k")).unwrap();
    std::fs::rename(ws.path().join("ontology"), ws.path().join("corpora/x0k/ontology")).unwrap();
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    ).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("relocated class pages supply marks");
    assert!(out.path().join("affordances/human-light.svg").is_file());
    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    assert!(page.contains("human-light.svg"), "{page}");
}

#[test]
fn the_affordance_page_carries_its_evidence() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");

    let page = std::fs::read_to_string(out.path().join(SHIPPABLE_PAGE)).unwrap();
    let expected = "```\n\n<picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"../../../../affordances/human-dark.svg\"><img alt=\"Human\" src=\"../../../../affordances/human-light.svg\" height=\"20\"></picture> <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"../../../../affordances/proven-dark.svg\"><img alt=\"proven\" src=\"../../../../affordances/proven-light.svg\" height=\"16\"></picture> *proven* · for a person\n\n*realized in* [Proving the demo](../../../../knowledge/implementation/demo/proof.md)\n\n*proven by* each test below, as its chapter tangles it and as it ran at projection.\n\n<details><summary><code>a_line_is_read</code> · <picture><source media=\"(prefers-color-scheme: dark)\" srcset=\"../../../../affordances/passed-dark.svg\"><img alt=\"passed\" src=\"../../../../affordances/passed-light.svg\" height=\"16\"></picture> passed · <a href=\"../../../../knowledge/implementation/demo/proof.md#chunk-root\">#root</a> in Proving the demo</summary>\n\n```rust\n#[test]\nfn a_line_is_read() {\n    assert_eq!(demo_crate::parse_line(\" a \\nb\"), \"a\");\n}\n```\n\n</details>\n";
    assert!(page.contains(expected), "the evidence under the declaration:\n{page}");
    assert!(page.contains("```turtle folio:graph\naffordance:read_a_line a x0k:Affordance ;\n"), "the declaration stays as written: {page}");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    assert!(!readme.contains("a_line_is_read"), "the test is on the page, not the README: {readme}");
}
```

Two refusals belong to the icons, and both land before a write. A drawing
outside the profile — here a literal colour where a role must be — is
refused naming the rule and the element, because a silently altered mark
is a mark its author believes looks different than it does; and a
publication whose rows show marks with no `x0k:palette` to bind them
refuses, because a projected repository has no theme to fall back on.

<a name="chunk-modules-icon-refusals"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-icon-refusals`</sub>

```rust {#modules-icon-refusals file="tests/region_repo_modules.rs"}
#[test]
fn an_icon_outside_the_profile_refuses_the_projection_naming_the_rule() {
    let ws = workspace(&[], true);
    let design = std::fs::read_to_string(ws.path().join(DESIGN_REL)).unwrap();
    std::fs::write(
        ws.path().join(DESIGN_REL),
        design.replacen("stroke=\"ink\"", "stroke=\"#111111\"", 1),
    )
    .unwrap();
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    std::fs::write(
        ws.path().join(PUB_REL),
        publication_publishing(&["demo-crate"], &[reference.as_str()]),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("rule 5 (a literal paint)"), "the rule is named: {err}");
    assert!(err.contains("read-a-line-out-of-a-document.md § Read a line out of a document"), "and where: {err}");
}

#[test]
fn a_publication_whose_rows_show_marks_needs_a_palette() {
    let ws = workspace(&[], true);
    let reference = format!("{DESIGN_ID}#{SHIPPABLE}");
    let doc = publication_publishing(&["demo-crate"], &[reference.as_str()]).replace(PALETTE, "");
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("no `x0k:palette`"), "{err}");

    // A publication that names no affordance shows no mark, and asks for none.
    let ws = workspace(&[], true);
    let doc = publication(&["demo-crate"], &[], true).replace(PALETTE, "");
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("no rows, no palette needed");
}
```

### The prebuilt lane

The lane's contract is two claims and a promise. The claims: a
publication that declares nothing gets a tree with no trace of it, and a
publication that declares it gets a release script, a workflow whose
matrix is the declared targets, and a wrapper whose manifest agrees with
both. The promise is the one no test here can keep — that a release
actually exists at the tag the wrapper's URLs name — so what is pinned
instead is everything up to it: the URL is built from the declaration,
every declared platform resolves to exactly one asset, and an undeclared
one refuses legibly.

The fixture is the same demo crate with a binary added, because a
publication with nothing to run has nothing to release.

<a name="chunk-prebuilt-fixture"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-fixture`</sub>

```rust {#prebuilt-fixture file="tests/region_repo_modules.rs"}
/// Give `demo-crate` a binary, so a prebuilt declaration has something to
/// release. Declared as a `[[bin]]`, which is the shape the reader looks at
/// before it falls back to an implicit `src/main.rs`.
fn write_binary(ws: &Path, bin: &str) {
    let manifest = ws.join("demo-crate/Cargo.toml");
    let text = std::fs::read_to_string(&manifest).unwrap();
    std::fs::write(
        &manifest,
        format!("{text}\n[[bin]]\nname = \"{bin}\"\npath = \"src/main.rs\"\n"),
    )
    .unwrap();
    std::fs::write(ws.join("demo-crate/src/main.rs"), "fn main() {}\n").unwrap();
}

const REPOSITORY: &str = "https://github.com/demo-org/demo-repo";

/// Two targets on two platforms, one wrapper, one command whose name is not
/// its binary's — which is the case `bin` exists for.
const PREBUILT: &str = r#"{"targets": ["x86_64-unknown-linux-musl", "aarch64-apple-darwin"], "npm": {"package": "@demo/tool", "bin": {"tool": "demo-tool"}}}"#;

/// Rewrite the fixture publication's header to carry `x0k:repository` and a
/// `x0k:prebuilt` statement — `prebuilt` is its JSON — and give the crate a
/// binary to release.
fn declare_prebuilt(ws: &Path, repository: Option<&str>, prebuilt: &str) {
    write_binary(ws, "demo-tool");
    let doc = std::fs::read_to_string(ws.join(PUB_REL)).unwrap();
    let repo = repository
        .map(|r| format!("    x0k:repository \"{r}\" ;\n"))
        .unwrap_or_default();
    std::fs::write(
        ws.join(PUB_REL),
        with_statements(&doc, &format!("{repo}    x0k:prebuilt '{prebuilt}'^^rdf:JSON ;\n")),
    )
    .unwrap();
}

/// As [`project`], with the forge wrappers emitted: the release workflow is
/// one of them, so the tests that read it project this way.
fn project_github(ws: &Path, out: &Path) -> anyhow::Result<x0k_tangle::RepoProjectReport> {
    project_publication_repo_with(
        &ws.join(PUB_REL),
        out,
        ws,
        &RepoProjectOptions {
            license: None,
            git_init: false,
            allow_dirty: false,
            emit_github: true,
        },
        &runner_reporting(ProofOutcome::Passed),
    )
}
```

Inertness first, because it is the property the rest of the corpus
depends on: every publication already projected must keep projecting the
tree it projected before.

<a name="chunk-prebuilt-inert"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-inert`</sub>

```rust {#prebuilt-inert file="tests/region_repo_modules.rs"}
#[test]
fn a_publication_declaring_no_prebuilt_carries_no_release_lane() {
    let ws = workspace(&[], true);
    let out = tempfile::tempdir().unwrap();
    let report = project_github(ws.path(), out.path()).expect("projection");
    assert!(report.prebuilt.is_none(), "nothing was declared");
    for absent in [
        "npm",
        "tools/release-artifacts",
        "tools/release-vendor",
        "tools/ci-npm",
        "tools/npm-pin-digests",
        "install.sh",
        ".github/workflows/release.yml",
    ] {
        assert!(!out.path().join(absent).exists(), "{absent} is not emitted");
    }
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert!(prov["prebuilt"].is_null(), "the record says there is no lane");
    assert!(
        !tree_carries(out.path(), "postinstall"),
        "no file in the projection mentions a postinstall"
    );
}
```

The positive pass reads the whole lane in one projection: the summary,
the script's build line, the manifest npm will read, the workflow's
matrix, and the record.

<a name="chunk-prebuilt-emitted"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-emitted`</sub>

```rust {#prebuilt-emitted file="tests/region_repo_modules.rs"}
#[test]
fn a_prebuilt_declaration_emits_the_release_lane_and_the_wrapper() {
    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT);
    let out = tempfile::tempdir().unwrap();
    let report = project_github(ws.path(), out.path()).expect("projection");

    let summary = report.prebuilt.clone().expect("the lane is declared");
    assert_eq!(summary.version, "0.1.0", "the entry-point crate's version");
    assert_eq!(summary.tag, "v0.1.0");
    assert_eq!(
        summary.targets,
        vec![
            "x86_64-unknown-linux-musl".to_string(),
            "aarch64-apple-darwin".to_string()
        ]
    );
    assert_eq!(summary.npm_package.as_deref(), Some("@demo/tool"));

    // The forge-agnostic half names the crate, the binary, and the asset.
    let script = std::fs::read_to_string(out.path().join("tools/release-artifacts")).unwrap();
    assert!(script.contains("-p demo-crate --bin demo-tool"), "{script}");
    assert!(
        script.contains("asset=\"demo-$target$ext\""),
        "the asset is named for the publication:\n{script}"
    );
    // Its companion packages the source closure under the same prefix, once
    // per release rather than per target, and is executable like it.
    let vendor = std::fs::read_to_string(out.path().join("tools/release-vendor")).unwrap();
    assert!(vendor.contains("asset=\"demo-$tag-vendor.tar.gz\""), "{vendor}");
    assert!(!vendor.contains("{asset_prefix}"), "{vendor}");
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let mode = std::fs::metadata(out.path().join("tools/release-vendor"))
            .unwrap()
            .permissions()
            .mode();
        assert_eq!(mode & 0o111, 0o111, "tools/release-vendor is executable");
    }
    if let Ok(lint) = std::process::Command::new("shellcheck")
        .args(["-s", "sh", "tools/release-vendor"])
        .current_dir(out.path())
        .output()
    {
        assert!(
            lint.status.success(),
            "shellcheck:\n{}",
            String::from_utf8_lossy(&lint.stdout)
        );
    }

    // The manifest npm reads: valid JSON, with `bin`, `postinstall` and the
    // platform table agreeing with each other.
    let pkg: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("npm/package.json")).unwrap())
            .expect("package.json is JSON");
    assert_eq!(pkg["name"], "@demo/tool");
    assert_eq!(pkg["version"], "0.1.0");
    assert_eq!(pkg["scripts"]["postinstall"], "node install.js");
    assert_eq!(pkg["bin"]["tool"], "bin/tool.js");
    assert_eq!(pkg["x0k"]["commands"]["tool"], "demo-tool");
    assert_eq!(pkg["x0k"]["envPrefix"], "TOOL");
    assert_eq!(pkg["x0k"]["repo"], "demo-org/demo-repo");
    // Empty, and present: the projector cannot know a digest for bytes that do
    // not exist, and the postinstall reads the empty map as "packed by hand".
    assert_eq!(pkg["x0k"]["digests"], serde_json::json!({}));
    assert_eq!(
        pkg["x0k"]["releaseBase"],
        "https://github.com/demo-org/demo-repo/releases/download"
    );
    assert_eq!(
        pkg["x0k"]["targets"]["linux-x64"]["target"],
        "x86_64-unknown-linux-musl"
    );
    assert_eq!(
        pkg["x0k"]["targets"]["darwin-arm64"]["target"],
        "aarch64-apple-darwin"
    );
    for file in ["npm/bin/tool.js", "npm/lib/resolve.js", "npm/install.js"] {
        assert!(out.path().join(file).is_file(), "{file}");
    }
    // The registry page is the repository's own README, not a second one
    // written for npm — the projector templates no prose.
    assert_eq!(
        std::fs::read_to_string(out.path().join("npm/README.md")).unwrap(),
        std::fs::read_to_string(out.path().join("README.md")).unwrap()
    );

    // The workflow's matrix is the declared targets, each on a runner that
    // builds it natively.
    let workflow =
        std::fs::read_to_string(out.path().join(".github/workflows/release.yml")).unwrap();
    assert!(workflow.contains("- target: x86_64-unknown-linux-musl"), "{workflow}");
    assert!(workflow.contains("runner: macos-15"), "{workflow}");
    assert!(!workflow.contains("macos-13") && !workflow.contains("macos-14"), "{workflow}");
    assert!(
        workflow.contains("npm publish --provenance --access public"),
        "{workflow}"
    );
    // The verification the operator asked for: assets attested at release, the
    // wrapper's own tarball attested at publish, digests pinned in between.
    assert!(
        workflow.contains("actions/attest-build-provenance@v2"),
        "{workflow}"
    );
    assert!(workflow.contains("./tools/npm-pin-digests dist"), "{workflow}");
    assert!(out.path().join("tools/npm-pin-digests").is_file());
    assert!(
        workflow.contains("./tools/release-vendor \"$TAG\" dist")
            && workflow.contains("dist/demo-$TAG-vendor.tar.gz"),
        "every release packages its source closure:\n{workflow}"
    );

    // And the promise the repository is now making is in the record.
    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["prebuilt"]["tag"], "v0.1.0");
    assert_eq!(prov["prebuilt"]["npm_package"], "@demo/tool");
}
```

The page is the one file of the wrapper a publication may write for
itself, and the copy is the fallback rather than the rule. The test pins
both directions, because the fallback is what every publication that does
not care about npm relies on — and the override is what the one that does
relies on. A reader of the `x0k-folio` registry page found the repository's
README there, which never says the word npm: the page said nothing about
what they were installing.

<a name="chunk-prebuilt-registry-page"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-registry-page`</sub>

```rust {#prebuilt-registry-page file="tests/region_repo_modules.rs"}
#[test]
fn a_publication_writing_the_registry_page_keeps_it() {
    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT);
    // The page is a chunk like any other file the publication owns.
    let doc = std::fs::read_to_string(ws.path().join(PUB_REL)).unwrap();
    std::fs::write(
        ws.path().join(PUB_REL),
        format!(
            "{doc}\n````markdown {{#npm-page file=\"npm/README.md\"}}\n# @demo/tool\n\nThe npm wrapper for the demo tool.\n````\n"
        ),
    )
    .unwrap();
    let out = tempfile::tempdir().unwrap();
    project_github(ws.path(), out.path()).expect("projection");
    let page = std::fs::read_to_string(out.path().join("npm/README.md")).unwrap();
    assert!(page.contains("The npm wrapper for the demo tool."), "{page}");
    assert_ne!(
        page,
        std::fs::read_to_string(out.path().join("README.md")).unwrap(),
        "the publication's page is not the repository's README"
    );
}
```

`tools/ci` is the line this lane must not cross. A clone with no
JavaScript toolchain has to go green, so the check is byte-identity of
the script itself, not an absence of the word *npm* somewhere nearby.

<a name="chunk-prebuilt-ci-untouched"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-ci-untouched`</sub>

```rust {#prebuilt-ci-untouched file="tests/region_repo_modules.rs"}
#[test]
fn the_lane_never_enters_the_repositorys_own_ci() {
    let plain_ws = workspace(&[], true);
    let plain = tempfile::tempdir().unwrap();
    project_github(plain_ws.path(), plain.path()).expect("projection");
    let before = std::fs::read_to_string(plain.path().join("tools/ci")).unwrap();

    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT);
    let out = tempfile::tempdir().unwrap();
    project_github(ws.path(), out.path()).expect("projection");
    let after = std::fs::read_to_string(out.path().join("tools/ci")).unwrap();
    assert_eq!(
        before, after,
        "`tools/ci` is byte-identical with and without the lane"
    );
    assert!(!after.contains("node"), "{after}");
    assert!(!after.contains("npm"), "{after}");

    // The wrapper's checks live in their own script, which skips itself where
    // node is absent rather than failing a clone that has none.
    let check = std::fs::read_to_string(out.path().join("tools/ci-npm")).unwrap();
    assert!(check.contains("skipping the npm wrapper checks"), "{check}");
    assert!(check.contains("demo-crate/Cargo.toml"), "{check}");
}
```

Every refusal is a release a consumer would have discovered instead of
us, so they are pinned together, each by the sentence it says back.

<a name="chunk-prebuilt-refusals"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-refusals`</sub>

```rust {#prebuilt-refusals file="tests/region_repo_modules.rs"}
#[test]
fn a_declaration_that_could_not_produce_an_installable_release_refuses() {
    for (prebuilt, repository, needle) in [
        (
            r#"{"targets": ["x86_64-unknown-freebsd"]}"#,
            Some(REPOSITORY),
            "no release row",
        ),
        (
            r#"{"targets": ["x86_64-unknown-linux-gnu", "x86_64-unknown-linux-musl"]}"#,
            Some(REPOSITORY),
            "cannot choose between",
        ),
        (
            r#"{"targets": ["x86_64-apple-darwin"], "npm": {"package": "@demo/tool"}}"#,
            None,
            "needs the publication's `x0k:repository`",
        ),
        (
            r#"{"targets": ["x86_64-apple-darwin"], "npm": {"package": "@demo/tool"}}"#,
            Some("https://example.com/demo"),
            "is not a `https://github.com/<owner>/<repo>` project",
        ),
        (
            r#"{"targets": ["x86_64-apple-darwin"], "npm": {"package": "@demo/tool", "bin": {"tool": "not-a-binary"}}}"#,
            Some(REPOSITORY),
            "which no `entryPoint` crate",
        ),
        (
            r#"{"tarjets": ["x86_64-apple-darwin"]}"#,
            Some(REPOSITORY),
            "does not read",
        ),
        (
            r#"{"targets": []}"#,
            Some(REPOSITORY),
            "declares no `targets`",
        ),
        (
            r#"{"targets": ["x86_64-pc-windows-msvc"], "installer": {}}"#,
            Some(REPOSITORY),
            "needs a target a POSIX shell runs on",
        ),
        (
            r#"{"targets": ["x86_64-apple-darwin"], "installer": {}}"#,
            None,
            "`x0k:prebuilt` `installer` needs the publication's `x0k:repository`",
        ),
        (
            r#"{"targets": ["x86_64-apple-darwin"], "installer": {"envPrefix": "my-tool"}}"#,
            Some(REPOSITORY),
            "not a portable variable name",
        ),
    ] {
        let ws = workspace(&[], true);
        declare_prebuilt(ws.path(), repository, prebuilt);
        let err = project_err(ws.path());
        assert!(err.contains(needle), "expected `{needle}` in:\n{err}");
    }
}

#[test]
fn a_prebuilt_declaration_without_an_entry_point_refuses() {
    let ws = workspace(&[], false);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT);
    let err = project_err(ws.path());
    assert!(err.contains("needs an `entryPoint` crate"), "{err}");
}
```

The last test is the one that matters most to a consumer and costs the
least to run: the wrapper's own offline test, executed against the
wrapper this projection just wrote. It skips where there is no node,
for the same reason `tools/ci` skips `cargo-deny`.

<a name="chunk-prebuilt-wrapper-test"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-wrapper-test`</sub>

```rust {#prebuilt-wrapper-test file="tests/region_repo_modules.rs"}
#[test]
fn the_wrapper_resolves_every_declared_platform_offline() {
    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");
    let Ok(run) = std::process::Command::new("node")
        .arg("npm/test/resolve.test.js")
        .current_dir(out.path())
        .output()
    else {
        eprintln!("skipping: no `node` to run the wrapper's own test with");
        return;
    };
    let stdout = String::from_utf8_lossy(&run.stdout).to_string();
    assert!(
        run.status.success(),
        "the wrapper's test:\n{stdout}{}",
        String::from_utf8_lossy(&run.stderr)
    );
    assert!(stdout.contains("2 platforms, 1 commands"), "{stdout}");

    // And the launchers and the postinstall are parseable JavaScript, which is
    // what `tools/ci-npm` asks node before it runs anything.
    for file in ["npm/install.js", "npm/lib/resolve.js", "npm/bin/tool.js"] {
        let checked = std::process::Command::new("node")
            .args(["--check", file])
            .current_dir(out.path())
            .output()
            .expect("node is here, having just run");
        assert!(
            checked.status.success(),
            "{file}: {}",
            String::from_utf8_lossy(&checked.stderr)
        );
    }
}
```

The installer is pinned the same two ways: what the projection writes,
read back as text, and the script itself run offline against the one
case that needs no network — a machine the release does not carry,
which must be refused with the two ways that remain and nothing
installed. The full install, the tampered archive and the other shells
are proven against a local copy of a real release, outside this test
(the brief's oracle runs, recorded with the change that added them).

<a name="chunk-prebuilt-installer"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#prebuilt-installer`</sub>

```rust {#prebuilt-installer file="tests/region_repo_modules.rs"}
/// Three targets, one of them Windows, and an installer with no wrapper:
/// the third lane on its own.
const PREBUILT_INSTALLER: &str = r#"{"targets": ["x86_64-unknown-linux-musl", "aarch64-apple-darwin", "x86_64-pc-windows-msvc"], "installer": {"envPrefix": "DEMO_TOOL"}}"#;

#[test]
fn an_installer_declaration_emits_install_sh_and_the_step_that_attaches_it() {
    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT_INSTALLER);
    let out = tempfile::tempdir().unwrap();
    let report = project_github(ws.path(), out.path()).expect("projection");
    let summary = report.prebuilt.clone().expect("the lane is declared");
    assert_eq!(summary.installer.as_deref(), Some("install.sh"));
    assert_eq!(summary.npm_package, None);
    assert!(!out.path().join("npm").exists(), "an installer is not a wrapper");

    let script = std::fs::read_to_string(out.path().join("install.sh")).unwrap();
    assert!(script.starts_with("#!/bin/sh\n"), "{script}");
    for fact in [
        "project=\"demo-org/demo-repo\"",
        "asset_prefix=\"demo\"",
        "tag_prefix=\"v\"",
        // The POSIX targets, and not the Windows one the release also carries.
        "targets=\"x86_64-unknown-linux-musl aarch64-apple-darwin\"",
        "bins=\"demo-tool\"",
        "${DEMO_TOOL_INSTALL_DIR:-$HOME/.local/bin}",
        "${DEMO_TOOL_BASE_URL:-https://github.com/demo-org/demo-repo/releases}",
        "cargo install --git https://github.com/$project demo-crate",
    ] {
        assert!(script.contains(fact), "`{fact}` in:\n{script}");
    }
    for placeholder in [
        "{env}", "{project}", "{release_base}", "{asset_prefix}", "{tag_prefix}",
        "{targets}", "{bins}", "{crates}",
    ] {
        assert!(!script.contains(placeholder), "{placeholder} left in:\n{script}");
    }
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let mode = std::fs::metadata(out.path().join("install.sh")).unwrap().permissions().mode();
        assert_eq!(mode & 0o111, 0o111, "install.sh is executable");
    }

    // The release job copies the script in after SHA256SUMS is assembled and
    // before the attestation, so the attestation covers it and the sums do not
    // claim it.
    let workflow =
        std::fs::read_to_string(out.path().join(".github/workflows/release.yml")).unwrap();
    let sums = workflow.find("cat ./*.sha256 > SHA256SUMS").expect("sums step");
    let copy = workflow.find("cp install.sh dist/install.sh").expect("the installer step");
    let attest = workflow.find("actions/attest-build-provenance@v2").expect("attest step");
    assert!(sums < copy && copy < attest, "{workflow}");
    assert!(!workflow.contains("npm publish"), "{workflow}");

    let prov: serde_json::Value =
        serde_json::from_str(&std::fs::read_to_string(out.path().join("PROVENANCE.json")).unwrap())
            .unwrap();
    assert_eq!(prov["prebuilt"]["installer"], "install.sh");
    assert!(prov["prebuilt"]["npm_package"].is_null());

    // shellcheck is the lint the release step runs; where it is installed the
    // emitted text must pass it, and where it is not this assertion is the
    // release step's own business.
    if let Ok(lint) = std::process::Command::new("shellcheck")
        .args(["-s", "sh", "install.sh"])
        .current_dir(out.path())
        .output()
    {
        assert!(
            lint.status.success(),
            "shellcheck:\n{}",
            String::from_utf8_lossy(&lint.stdout)
        );
    }
}

/// A `uname` that reports `os` and `arch`, first on a PATH, so the script can
/// be run as though on another machine — and a `sysctl` that denies Apple
/// silicon, so the Rosetta probe does not see through the disguise on a Mac.
#[cfg(unix)]
fn fake_uname(dir: &Path, os: &str, arch: &str) {
    use std::os::unix::fs::PermissionsExt;
    for (name, body) in [
        ("uname", format!("#!/bin/sh\ncase \"$1\" in -s) echo {os} ;; -m) echo {arch} ;; esac\n")),
        ("sysctl", "#!/bin/sh\necho 0\n".to_string()),
    ] {
        let path = dir.join(name);
        std::fs::write(&path, body).unwrap();
        std::fs::set_permissions(&path, std::fs::Permissions::from_mode(0o755)).unwrap();
    }
}

#[cfg(unix)]
#[test]
fn install_sh_refuses_a_machine_the_release_does_not_carry() {
    let ws = workspace(&[], true);
    declare_prebuilt(ws.path(), Some(REPOSITORY), PREBUILT_INSTALLER);
    let out = tempfile::tempdir().unwrap();
    project_github(ws.path(), out.path()).expect("projection");
    for (os, arch, needle) in [
        ("FreeBSD", "amd64", "no prebuilt binary for FreeBSD"),
        ("MINGW64_NT-10.0-26100", "x86_64", "does not cover Windows"),
        // Declared for macOS on arm64 only; an Intel Mac is not carried.
        ("Darwin", "x86_64", "no prebuilt binary for Darwin"),
    ] {
        let fake = tempfile::tempdir().unwrap();
        let home = tempfile::tempdir().unwrap();
        fake_uname(fake.path(), os, arch);
        let run = std::process::Command::new("sh")
            .arg(out.path().join("install.sh"))
            .env("PATH", format!("{}:{}", fake.path().display(), std::env::var("PATH").unwrap_or_default()))
            .env("HOME", home.path())
            .output()
            .expect("sh runs");
        let stderr = String::from_utf8_lossy(&run.stderr).to_string();
        assert!(!run.status.success(), "{os} {arch} is refused:\n{stderr}");
        for said in [
            needle,
            "https://github.com/demo-org/demo-repo/releases",
            "cargo install --git https://github.com/demo-org/demo-repo demo-crate",
        ] {
            assert!(stderr.contains(said), "`{said}` for {os} {arch}:\n{stderr}");
        }
        assert!(
            !home.path().join(".local").exists(),
            "nothing is installed on a refused machine"
        );
    }
}
```

<a name="chunk-modules-root"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-root` · assembles [modules-doc](#chunk-modules-doc) · [modules-uses](#chunk-modules-uses) · [modules-consts](#chunk-modules-consts) · [modules-publication-fixture](#chunk-modules-publication-fixture) · [modules-write-crate](#chunk-modules-write-crate) · [modules-workspace](#chunk-modules-workspace) · [modules-project-helpers](#chunk-modules-project-helpers) · [modules-closed-selection](#chunk-modules-closed-selection) · [modules-shapes-travel](#chunk-modules-shapes-travel) · [modules-import-outside-selection](#chunk-modules-import-outside-selection) · [modules-import-absent](#chunk-modules-import-absent) · [modules-instance-line](#chunk-modules-instance-line) · [modules-not-in-tree](#chunk-modules-not-in-tree) · [modules-ontology-without-module](#chunk-modules-ontology-without-module) · [modules-stamp-fallback](#chunk-modules-stamp-fallback) · [modules-no-module-still-lists](#chunk-modules-no-module-still-lists) · [modules-layout-published](#chunk-modules-layout-published) · [modules-layout-unpublished](#chunk-modules-layout-unpublished) · [modules-excluded-document](#chunk-modules-excluded-document) · [modules-unrecognised-excludes](#chunk-modules-unrecognised-excludes) · [modules-document-under-publishes](#chunk-modules-document-under-publishes) · [modules-excluded-matches-nothing](#chunk-modules-excluded-matches-nothing) · [modules-named-section](#chunk-modules-named-section) · [modules-named-whole-document](#chunk-modules-named-whole-document) · [modules-unnamed-document](#chunk-modules-unnamed-document) · [modules-anchor-matches-nothing](#chunk-modules-anchor-matches-nothing) · [modules-document-id-matches-nothing](#chunk-modules-document-id-matches-nothing) · [modules-outside-collection](#chunk-modules-outside-collection) · [modules-no-crate](#chunk-modules-no-crate) · [modules-python-collection](#chunk-modules-python-collection) · [modules-carried-tree](#chunk-modules-carried-tree) · [modules-unnamed-chapter](#chunk-modules-unnamed-chapter) · [modules-build-policy](#chunk-modules-build-policy) · [modules-affordance-closure-refused](#chunk-modules-affordance-closure-refused) · [modules-affordance-closure-excluded](#chunk-modules-affordance-closure-excluded) · [modules-reading-order](#chunk-modules-reading-order) · [modules-reading-order-unshipped-doc](#chunk-modules-reading-order-unshipped-doc) · [modules-reading-order-unshipped-area](#chunk-modules-reading-order-unshipped-area) · [modules-concept-groups](#chunk-modules-concept-groups) · [modules-group-unshipped-member](#chunk-modules-group-unshipped-member) · [modules-group-unnamed-document](#chunk-modules-group-unnamed-document) · [modules-group-claimed-twice](#chunk-modules-group-claimed-twice) · [modules-group-mixed-forms](#chunk-modules-group-mixed-forms) · [modules-no-contents-marker](#chunk-modules-no-contents-marker) · [modules-document-without-summary](#chunk-modules-document-without-summary) · [modules-affordance-rows](#chunk-modules-affordance-rows) · [modules-affordance-actor-set](#chunk-modules-affordance-actor-set) · [modules-affordance-none](#chunk-modules-affordance-none) · [modules-affordance-old-marker](#chunk-modules-affordance-old-marker) · [modules-proof-fixture](#chunk-modules-proof-fixture) · [modules-proof-proven](#chunk-modules-proof-proven) · [modules-proof-refused](#chunk-modules-proof-refused) · [modules-proof-skipped](#chunk-modules-proof-skipped) · [modules-proof-recorded](#chunk-modules-proof-recorded) · [modules-proof-receive](#chunk-modules-proof-receive) · [modules-proof-cargo](#chunk-modules-proof-cargo) · [modules-proof-unpublished](#chunk-modules-proof-unpublished) · [modules-rests-on](#chunk-modules-rests-on) · [modules-rests-on-unpublished](#chunk-modules-rests-on-unpublished) · [modules-woven-chapter](#chunk-modules-woven-chapter) · [modules-affordance-page](#chunk-modules-affordance-page) · [modules-icon-refusals](#chunk-modules-icon-refusals) · [prebuilt-fixture](#chunk-prebuilt-fixture) · [prebuilt-inert](#chunk-prebuilt-inert) · [prebuilt-emitted](#chunk-prebuilt-emitted) · [prebuilt-registry-page](#chunk-prebuilt-registry-page) · [prebuilt-ci-untouched](#chunk-prebuilt-ci-untouched) · [prebuilt-refusals](#chunk-prebuilt-refusals) · [prebuilt-wrapper-test](#chunk-prebuilt-wrapper-test) · [prebuilt-installer](#chunk-prebuilt-installer)</sub>

```rust {#modules-root file="tests/region_repo_modules.rs"}
<<modules-doc>>

<<modules-uses>>

<<modules-consts>>

<<modules-publication-fixture>>

<<modules-write-crate>>

<<modules-workspace>>

<<modules-project-helpers>>

<<modules-closed-selection>>

<<modules-shapes-travel>>

<<modules-import-outside-selection>>

<<modules-import-absent>>

<<modules-instance-line>>

<<modules-not-in-tree>>

<<modules-ontology-without-module>>

<<modules-stamp-fallback>>

<<modules-no-module-still-lists>>

<<modules-layout-published>>

<<modules-layout-unpublished>>

<<modules-excluded-document>>

<<modules-unrecognised-excludes>>

<<modules-document-under-publishes>>

<<modules-excluded-matches-nothing>>

<<modules-named-section>>

<<modules-named-whole-document>>

<<modules-unnamed-document>>

<<modules-anchor-matches-nothing>>

<<modules-document-id-matches-nothing>>

<<modules-outside-collection>>

<<modules-no-crate>>

<<modules-python-collection>>

<<modules-carried-tree>>

<<modules-unnamed-chapter>>

<<modules-build-policy>>

<<modules-affordance-closure-refused>>

<<modules-affordance-closure-excluded>>

<<modules-reading-order>>

<<modules-reading-order-unshipped-doc>>

<<modules-reading-order-unshipped-area>>

<<modules-concept-groups>>

<<modules-group-unshipped-member>>

<<modules-group-unnamed-document>>

<<modules-group-claimed-twice>>

<<modules-group-mixed-forms>>

<<modules-no-contents-marker>>

<<modules-document-without-summary>>

<<modules-affordance-rows>>

<<modules-affordance-actor-set>>

<<modules-affordance-none>>

<<modules-affordance-old-marker>>

<<modules-proof-fixture>>

<<modules-proof-proven>>

<<modules-proof-refused>>

<<modules-proof-skipped>>

<<modules-proof-recorded>>

<<modules-proof-receive>>

<<modules-proof-cargo>>

<<modules-proof-unpublished>>

<<modules-rests-on>>

<<modules-rests-on-unpublished>>

<<modules-woven-chapter>>

<<modules-affordance-page>>

<<modules-icon-refusals>>

<<prebuilt-fixture>>

<<prebuilt-inert>>

<<prebuilt-emitted>>

<<prebuilt-registry-page>>

<<prebuilt-ci-untouched>>

<<prebuilt-refusals>>

<<prebuilt-wrapper-test>>

<<prebuilt-installer>>
```

## Composing the module

<a name="chunk-root"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#root` · assembles [module-doc](#chunk-module-doc) · [uses](#chunk-uses) · [constants](#chunk-constants) · [options](#chunk-options) · [report](#chunk-report) · [module-version-source](#chunk-module-version-source) · [license-source](#chunk-license-source) · [proofs](#chunk-proofs) · [project-publication-repo](#chunk-project-publication-repo) · [overlay-paths](#chunk-overlay-paths) · [build-policy](#chunk-build-policy) · [previous-provenance-field](#chunk-previous-provenance-field) · [overlay-stash](#chunk-overlay-stash) · [restore-overlay](#chunk-restore-overlay) · [clear-regenerated-region](#chunk-clear-regenerated-region) · [member-names](#chunk-member-names) · [header-literal](#chunk-header-literal) · [manifest-readers](#chunk-manifest-readers) · [source-package-roots](#chunk-source-package-roots) · [vendor-crate](#chunk-vendor-crate) · [rewrite-vendored-manifest](#chunk-rewrite-vendored-manifest) · [sever-doc-links](#chunk-sever-doc-links) · [demote-in-chapters](#chunk-demote-in-chapters) · [demote-in-unowned-sources](#chunk-demote-in-unowned-sources) · [severed-items](#chunk-severed-items) · [demote-severed-links](#chunk-demote-severed-links) · [vocab-module](#chunk-vocab-module) · [modules-rel-dir](#chunk-modules-rel-dir) · [collection-vocabulary](#chunk-collection-vocabulary) · [mirrored-sources](#chunk-mirrored-sources) · [carried-files](#chunk-carried-files) · [discover-literate-docs-fn](#chunk-discover-literate-docs-fn) · [copy-literate-docs](#chunk-copy-literate-docs) · [copy-sidecar](#chunk-copy-sidecar) · [doc-selection](#chunk-doc-selection) · [resolve-named-document](#chunk-resolve-named-document) · [project-named-documents](#chunk-project-named-documents) · [section-document](#chunk-section-document) · [write-projected-documents](#chunk-write-projected-documents) · [declare-undeclared-prefixes](#chunk-declare-undeclared-prefixes) · [affordance-closure](#chunk-affordance-closure) · [affordance-record](#chunk-affordance-record) · [affordance-records](#chunk-affordance-records) · [run-proofs](#chunk-run-proofs) · [affordance-table](#chunk-affordance-table) · [icons](#chunk-icons) · [license-files](#chunk-license-files) · [emit-licenses](#chunk-emit-licenses) · [generate-lockfile](#chunk-generate-lockfile) · [tangle-readme](#chunk-tangle-readme) · [write-readme-contents](#chunk-write-readme-contents) · [ci-plan](#chunk-ci-plan) · [emit-ci-and-guard](#chunk-emit-ci-and-guard) · [prebuilt-decl](#chunk-prebuilt-decl) · [prebuilt-table](#chunk-prebuilt-table) · [prebuilt-header-types](#chunk-prebuilt-header-types) · [prebuilt-summary](#chunk-prebuilt-summary) · [prebuilt-plan](#chunk-prebuilt-plan) · [resolve-prebuilt-fn](#chunk-resolve-prebuilt-fn) · [crate-binaries](#chunk-crate-binaries) · [github-project](#chunk-github-project) · [emit-prebuilt](#chunk-emit-prebuilt) · [emit-npm-wrapper](#chunk-emit-npm-wrapper) · [npm-manifest](#chunk-npm-manifest) · [npm-check-script](#chunk-npm-check-script) · [release-workflow](#chunk-release-workflow) · [installer-script](#chunk-installer-script) · [emit-provenance](#chunk-emit-provenance) · [current-corpus-rev](#chunk-current-corpus-rev) · [current-corpus-commit](#chunk-current-corpus-commit) · [git-run-and-commit](#chunk-git-run-and-commit) · [projection-message](#chunk-projection-message) · [git-init-and-reproject](#chunk-git-init-and-reproject) · [license-texts](#chunk-license-texts) · [ci-script](#chunk-ci-script) · [deny-config](#chunk-deny-config) · [toolchain-file](#chunk-toolchain-file) · [workflow-wrappers](#chunk-workflow-wrappers) · [guard-script](#chunk-guard-script) · [mkdocs-hook-text](#chunk-mkdocs-hook-text) · [release-script](#chunk-release-script) · [release-vendor-script](#chunk-release-vendor-script) · [npm-check-text](#chunk-npm-check-text) · [npm-resolve-text](#chunk-npm-resolve-text) · [npm-install-text](#chunk-npm-install-text) · [npm-shim-text](#chunk-npm-shim-text) · [npm-pin-text](#chunk-npm-pin-text) · [npm-test-text](#chunk-npm-test-text) · [installer-text](#chunk-installer-text) · [installer-step-text](#chunk-installer-step-text) · [tests](#chunk-tests)</sub>

```rust {#root}
<<module-doc>>

<<uses>>

<<constants>>

<<options>>

<<report>>

<<module-version-source>>

<<license-source>>

<<proofs>>

<<project-publication-repo>>

<<overlay-paths>>

<<build-policy>>

<<previous-provenance-field>>

<<overlay-stash>>

<<restore-overlay>>

<<clear-regenerated-region>>

<<member-names>>

<<header-literal>>

<<manifest-readers>>

<<source-package-roots>>


<<vendor-crate>>

<<rewrite-vendored-manifest>>

<<sever-doc-links>>

<<demote-in-chapters>>

<<demote-in-unowned-sources>>

<<severed-items>>

<<demote-severed-links>>

<<vocab-module>>

<<modules-rel-dir>>

<<collection-vocabulary>>

<<mirrored-sources>>

<<carried-files>>

<<discover-literate-docs-fn>>

<<copy-literate-docs>>

<<copy-sidecar>>

<<doc-selection>>

<<resolve-named-document>>

<<project-named-documents>>

<<section-document>>

<<write-projected-documents>>

<<declare-undeclared-prefixes>>

<<affordance-closure>>

<<affordance-record>>

<<affordance-records>>

<<run-proofs>>

<<affordance-table>>

<<icons>>

<<license-files>>

<<emit-licenses>>

<<generate-lockfile>>

<<tangle-readme>>

<<write-readme-contents>>

<<ci-plan>>

<<emit-ci-and-guard>>

<<prebuilt-decl>>

<<prebuilt-table>>

<<prebuilt-header-types>>

<<prebuilt-summary>>

<<prebuilt-plan>>

<<resolve-prebuilt-fn>>

<<crate-binaries>>

<<github-project>>

<<emit-prebuilt>>

<<emit-npm-wrapper>>

<<npm-manifest>>

<<npm-check-script>>

<<release-workflow>>

<<installer-script>>

<<emit-provenance>>

<<current-corpus-rev>>

<<current-corpus-commit>>

<<git-run-and-commit>>

<<projection-message>>

<<git-init-and-reproject>>

<<license-texts>>

<<ci-script>>

<<deny-config>>

<<toolchain-file>>

<<workflow-wrappers>>

<<guard-script>>

<<mkdocs-hook-text>>

<<release-script>>

<<release-vendor-script>>

<<npm-check-text>>

<<npm-resolve-text>>

<<npm-install-text>>

<<npm-shim-text>>

<<npm-pin-text>>

<<npm-test-text>>


<<installer-text>>

<<installer-step-text>>

<<tests>>
```

## What the tests pin, and what stays hard

`proof/tests/integration/tests/publication_repo_bootstrap.rs` projects the
carried example and pins the contract from the outside: the license
comes from the publication doc and is recorded, with exactly the
bodies its expression names (`LICENSE-MIT` alone for `MIT`; a scratch
`MIT OR Apache-2.0` publication keeps the dual path covered, and an
identifier the projector carries no text for, `MIT-0`, gets its own
placeholder and never the MIT text); a publication without a license
refuses; the README is byte-for-byte the tangled chunk of the
publication doc under the `@generated` header with its contents
marker replaced by the generated page, and no corpus identifiers in
it; a publication that tangles no README refuses; a document with no
`x0k:summary` refuses; a reading-order name that ships nothing refuses;
`PROVENANCE.json` carries the crate, excluded, and literate-document
lists; tangled sources and generated outputs arrive in pairs while a
prose-only chapter in a published area arrives alone; a vendored
`@generated` file from outside the literate set is dropped and named
in `dropped_generated`; a severed feature stays declared, empty and
annotated, and `[package.metadata.x0k]` does not ship; the lockfile is
committed and every crate carries the license text with its notice
line; an overlay path the publication doc seeds is written once,
without a `@generated` header, and never overwritten; a chunk routed
anywhere else refuses; the CI contract is forge-agnostic with GitHub
optional; a re-projection appends to the existing history; overlay
paths survive re-projection while other hand edits do not; and an
overlay entry must be a plain relative path.
The shipped set — the vocabulary modules, the severed document, the
contents page, the affordance rows that open it with their proofs and
derived status, and the concept pages a group rests on — is pinned above against the fixture under
`tests/fixtures/ontology-modules/`, over projections this chapter's own
projector makes.
`proof/tests/integration/tests/publication_self_tangle.rs` closes the circle
this chapter opened with: it projects the bundle, re-tangles every
document inside the projection with the in-tree tangler — the same
work `tools/ci` does — and requires an unchanged tree. It lives in the
monorepo's integration crate, not in `x0k-tangle/tests`, because it is
a test *of the publication* and must not ship inside it.

The hard part is not the vendoring; it is that the projector's output
is judged by a tangler it does not control. Any byte the tangler
inside the projection writes differently — a sidecar field order, a
header format, a `source` path shape — is drift the public CI reports
against the maintainer's own repository. The projector cannot check
that property by reading code; it can only produce it by reusing the
tangler's own types, and let the self-tangle test say when that stops
being enough.

The introduction and the implementation map are two projections of the same
records. Moving the map keeps the complete reading order and proof status;
the compact list retains the mark and destination, followed by the opening
description paragraph, without the status tail.
A second map is still ambiguous even when it lives in another file.

<a name="chunk-modules-split-contents"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#modules-split-contents`</sub>

```rust {#modules-split-contents file="tests/region_repo_modules.rs"}
#[test]
fn implementation_map_and_compact_readme_share_affordances() {
    let ws = workspace(&[], true);
    declare_proof(ws.path(), "x0k:affordance/read_a_line");
    let original = grouped_publication(&[]);
    let start = original.find("<!-- x0k:contents").unwrap();
    let end = start + original[start..].find("-->").unwrap() + 3;
    let marker = &original[start..end];
    let split = original.replace(marker, "<!-- x0k:affordance-links -->\n\n[Implementation](IMPLEMENTATION.md)");
    let split = format!("{split}\n```markdown {{#implementation file=\"IMPLEMENTATION.md\"}}\n# Implementation\n\n{marker}\n```\n");
    std::fs::write(ws.path().join(PUB_REL), split).unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).expect("split projection");
    let readme = std::fs::read_to_string(out.path().join("README.md")).unwrap();
    let map = std::fs::read_to_string(out.path().join("IMPLEMENTATION.md")).unwrap();
    let title = "**[Read a line out of a document]";
    let short = readme.lines().find(|l| l.contains(title)).unwrap();
    let full = map.lines().find(|l| l.contains(title)).unwrap();
    assert_eq!(full, format!("{short} — proven"));
    assert!(short.contains("<picture>"), "the compact row keeps its mark");
    assert!(!readme.contains("### What the demo is"));
    assert!(map.contains("### What the demo is"), "{map}");
    assert!(map.contains("@generated by x0k-tangle"));
    assert!(!readme.contains("<!-- x0k:"));
    assert!(!map.contains("<!-- x0k:"));
    assert!(report.proofs_run);
    assert_eq!(report.proofs.get(PROOF_TEST), Some(&ProofOutcome::Passed));
}

#[test]
fn contents_map_cannot_have_two_authored_homes() {
    let ws = workspace(&[], true);
    let original = publication_publishing(&["demo-crate"], &[]);
    let doc = format!("{original}\n```markdown {{#implementation file=\"IMPLEMENTATION.md\"}}\n<!-- x0k:contents -->\n```\n");
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let out = tempfile::tempdir().unwrap();
    let err = project(ws.path(), out.path()).unwrap_err();
    assert!(format!("{err:#}").contains("second contents marker"), "{err:#}");
}

#[test]
fn overlay_contents_marker_is_not_a_publication_map() {
    let ws = workspace(&[], true);
    let original = with_statements(
        &publication_publishing(&["demo-crate"], &[]),
        "    x0k:overlay \"CONTRIBUTING.md\" ;\n",
    )
    .replace("<!-- x0k:contents -->", "");
    let doc = format!("{original}\n```markdown {{#contributing file=\"CONTRIBUTING.md\"}}\n<!-- x0k:contents -->\n```\n");
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let out = tempfile::tempdir().unwrap();
    let err = project(ws.path(), out.path()).unwrap_err();
    assert!(format!("{err:#}").contains("carry no"), "{err:#}");
}

#[test]
fn a_diagram_chunk_is_bound_to_the_palette_once_per_scheme() {
    let ws = workspace(&[], true);
    let original = publication_publishing(&["demo-crate"], &[]);
    let doc = format!(
        "{original}\n```svg {{#plate file=\"assets/diagrams/plate.svg\"}}\n<svg xmlns=\"http://www.w3.org/2000/svg\">\
         <rect fill=\"{{{{paper}}}}\" stroke=\"{{{{ line }}}}\"/><text fill=\"{{{{ink}}}}\">folio</text>\
         <circle fill=\"{{{{accent}}}}\"/></svg>\n```\n"
    );
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    assert!(!out.path().join("assets/diagrams/plate.svg").exists(), "the unbound diagram never ships");
    let light = std::fs::read_to_string(out.path().join("assets/diagrams/plate-light.svg")).unwrap();
    let dark = std::fs::read_to_string(out.path().join("assets/diagrams/plate-dark.svg")).unwrap();
    assert!(light.contains("fill=\"#fffff8\" stroke=\"#b88e44\""), "{light}");
    assert!(light.contains("<text fill=\"#111111\">"), "{light}");
    assert!(dark.contains("fill=\"#1e293b\" stroke=\"#96b4dc\""), "{dark}");
    assert!(dark.contains("<circle fill=\"#96b4dc\"/>"), "{dark}");
    assert!(light.starts_with("<!-- @generated"), "corpus-owned, regenerated every projection: {light}");
}

#[test]
fn a_diagram_naming_a_role_outside_the_palette_is_refused() {
    let ws = workspace(&[], true);
    let original = publication_publishing(&["demo-crate"], &[]);
    let doc = format!(
        "{original}\n```svg {{#plate file=\"assets/diagrams/plate.svg\"}}\n<svg><rect fill=\"{{{{gold}}}}\"/></svg>\n```\n"
    );
    std::fs::write(ws.path().join(PUB_REL), doc).unwrap();
    let out = tempfile::tempdir().unwrap();
    let err = format!("{:#}", project(ws.path(), out.path()).unwrap_err());
    assert!(err.contains("`{{gold}}` is not one of the palette's roles"), "{err}");
}

#[test]
fn the_projected_workspace_builds_dev_with_an_optimized_profile() {
    let ws = workspace(&[], true);
    std::fs::write(ws.path().join(PUB_REL), publication_publishing(&["demo-crate"], &[])).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    let manifest = std::fs::read_to_string(out.path().join("Cargo.toml")).unwrap();
    let doc = manifest.parse::<toml_edit::DocumentMut>().expect("the manifest parses");
    let dev = &doc["profile"]["dev"];
    assert_eq!(dev["opt-level"].as_integer(), Some(1), "{manifest}");
    assert_eq!(dev["package"]["*"]["opt-level"].as_integer(), Some(3), "{manifest}");
}

/// A real Cargo workspace whose package identity differs from its directory.
fn moved_workspace() -> tempfile::TempDir {
    let ws = workspace(&["core"], true);
    let root = ws.path();
    std::fs::create_dir_all(root.join("substrate/components")).unwrap();
    std::fs::rename(root.join("demo-crate"), root.join("substrate/components/entry")).unwrap();
    write_crate(root, "helper-crate");
    std::fs::rename(root.join("helper-crate"), root.join("substrate/components/support")).unwrap();
    for rel in [DOC_REL, EXTRA_REL] {
        let text = std::fs::read_to_string(root.join(rel)).unwrap();
        std::fs::write(root.join(rel), text.replace("folio:tangleCrate \"demo-crate\"", "folio:tangleCrate \"substrate/components/entry\"")).unwrap();
        tangle_document(&root.join(rel), root, &PipelineRegistry::default()).unwrap();
    }
    let manifest = root.join("substrate/components/entry/Cargo.toml");
    let text = std::fs::read_to_string(&manifest).unwrap();
    std::fs::write(manifest, format!("{text}\nsupport = {{ package = \"helper-crate\", path = \"../support\" }}\n\
        [target.'cfg(unix)'.build-dependencies]\n\
        helper = {{ package = \"helper-crate\", path = \"../support\" }}\n")).unwrap();
    std::fs::write(root.join("Cargo.toml"),
        "[workspace]\nresolver = \"2\"\nmembers = [\"substrate/components/*\"]\n").unwrap();
    std::fs::write(root.join(PUB_REL),
        publication(&["demo-crate", "helper-crate"], &["core"], true)).unwrap();
    std::fs::create_dir_all(root.join("corpora/x0k")).unwrap();
    std::fs::rename(root.join("ontology"), root.join("corpora/x0k/ontology")).unwrap();
    ws
}

#[test]
fn relocated_packages_project_by_identity_and_retangle_without_drift() {
    let ws = moved_workspace();
    assert!(!ws.path().join("Cargo.lock").exists());
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    assert!(!ws.path().join("Cargo.lock").exists(), "metadata must not write a lock");
    assert!(!out.path().join("substrate").exists());
    let manifest = std::fs::read_to_string(out.path().join("demo-crate/Cargo.toml")).unwrap();
    assert!(manifest.contains("path = \"../helper-crate\""), "{manifest}");
    assert!(!manifest.contains("../support"), "{manifest}");
    let chapter = out.path().join(DOC_REL);
    let text = std::fs::read_to_string(&chapter).unwrap();
    let (env, _) = x0k_folio::colophon::parse_envelope(&text).unwrap();
    assert_eq!(env.tangle.unwrap().crate_name.as_deref(), Some("demo-crate"));
    let generated = out.path().join("demo-crate/src/lib.rs");
    let sidecar = chapter.with_extension("tangle-map.json");
    let code_before = std::fs::read(&generated).unwrap();
    let sidecar_before = std::fs::read(&sidecar).unwrap();
    tangle_document(&chapter, out.path(), &PipelineRegistry::default()).unwrap();
    assert_eq!(std::fs::read(&generated).unwrap(), code_before);
    assert_eq!(std::fs::read(&sidecar).unwrap(), sidecar_before);
    let manifest_before = std::fs::read(out.path().join("demo-crate/Cargo.toml")).unwrap();
    project(ws.path(), out.path()).unwrap();
    assert_eq!(std::fs::read(out.path().join("demo-crate/Cargo.toml")).unwrap(), manifest_before);
    assert_eq!(std::fs::read(&generated).unwrap(), code_before);
    assert_eq!(std::fs::read(&sidecar).unwrap(), sidecar_before);
}

#[test]
fn relocated_aliased_dependency_cannot_escape_the_publication() {
    let ws = moved_workspace();
    std::fs::write(ws.path().join(PUB_REL), publication(&["demo-crate"], &["core"], true)).unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("helper-crate") && err.contains("escaping path dep"), "{err}");
}

#[test]
fn source_package_without_a_name_refuses_instead_of_guessing_its_directory() {
    let ws = workspace(&[], true);
    std::fs::write(ws.path().join("demo-crate/Cargo.toml"),
        "[package]\nversion = \"0.1.0\"\n").unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("package.name"), "{err}");
}


#[test]
fn relocated_workspace_inherited_paths_are_materialized_and_guarded() {
    let ws = moved_workspace();
    let root = ws.path();
    std::fs::write(root.join("Cargo.toml"),
        "[workspace]\nresolver = \"2\"\nmembers = [\"substrate/components/*\"]\n\
         [workspace.dependencies]\nsupport = { package = \"helper-crate\", path = \"substrate/components/support\", features = [\"inherited\"] }\n").unwrap();
    let helper = root.join("substrate/components/support/Cargo.toml");
    let text = std::fs::read_to_string(&helper).unwrap();
    std::fs::write(helper, format!("{text}\n[features]\ninherited = []\nlocal = []\n")).unwrap();
    let entry = root.join("substrate/components/entry/Cargo.toml");
    let text = std::fs::read_to_string(&entry).unwrap();
    std::fs::write(entry, text.replace(
        "support = { package = \"helper-crate\", path = \"../support\" }",
        "support = { workspace = true, features = [\"local\"] }")).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(root, out.path()).unwrap();
    let text = std::fs::read_to_string(out.path().join("demo-crate/Cargo.toml")).unwrap();
    let manifest = text.parse::<toml_edit::DocumentMut>().unwrap();
    let dep = &manifest["dependencies"]["support"];
    assert_eq!(dep["path"].as_str(), Some("../helper-crate"));
    let features: Vec<_> = dep["features"].as_array().unwrap().iter().filter_map(|v| v.as_str()).collect();
    assert_eq!(features, ["local", "inherited"]);
    assert!(dep.get("workspace").is_none());
    std::fs::write(root.join(PUB_REL), publication(&["demo-crate"], &["core"], true)).unwrap();
    assert!(project_err(root).contains("escaping path dep"));
}

/// `moved_workspace` with `helper-crate` shipped by a second publication,
/// `support`, which states `registry`; the first ships `demo-crate` and uses it.
fn workspace_using_a_publication(registry: bool) -> tempfile::TempDir {
    let ws = moved_workspace();
    let root = ws.path();
    let used = publication(&["helper-crate"], &["core"], true).replace("publication:demo", "publication:support");
    let statement = if registry { "    x0k:publishRegistry \"crates.io\" ;\n" } else { "" };
    std::fs::write(
        root.join(PUB_REL).with_file_name("support.md"),
        with_statements(&used, statement),
    )
    .unwrap();
    std::fs::write(
        root.join(PUB_REL),
        with_statements(
            &publication(&["demo-crate"], &["core"], true),
            "    x0k:usesPublication publication:support ;\n",
        ),
    )
    .unwrap();
    ws
}

#[test]
fn a_dependency_on_a_used_publication_projects_to_its_released_version() {
    let ws = workspace_using_a_publication(true);
    let out = tempfile::tempdir().unwrap();
    // Nothing serves `helper-crate`, so the lock refuses: the projection
    // really does resolve it from the registry.
    let err = format!("{:#}", project(ws.path(), out.path()).expect_err("no registry serves it"));
    assert!(err.contains("helper-crate") && !err.contains("escaping path dep"), "{err}");
    let text = std::fs::read_to_string(out.path().join("demo-crate/Cargo.toml")).unwrap();
    let manifest = text.parse::<toml_edit::DocumentMut>().unwrap();
    let dep = &manifest["dependencies"]["support"];
    assert_eq!(dep["version"].as_str(), Some("0.1.0"));
    assert_eq!(dep["package"].as_str(), Some("helper-crate"));
    assert!(dep.get("path").is_none(), "{text}");
    assert!(text.contains("build-dependencies"), "{text}");
    assert!(!text.contains("path ="), "{text}");
    assert!(!out.path().join("helper-crate").exists());
}

#[test]
fn a_used_publication_that_states_no_registry_is_refused() {
    let ws = workspace_using_a_publication(false);
    let err = project_err(ws.path());
    assert!(err.contains("publication:support") || err.contains("x0k:publication/support"), "{err}");
    assert!(err.contains("x0k:publishRegistry"), "{err}");
}

#[test]
fn a_crate_ships_from_one_publication() {
    let ws = workspace_using_a_publication(true);
    std::fs::write(
        ws.path().join(PUB_REL),
        with_statements(
            &publication(&["demo-crate", "helper-crate"], &["core"], true),
            "    x0k:usesPublication publication:support ;\n",
        ),
    )
    .unwrap();
    let err = project_err(ws.path());
    assert!(err.contains("helper-crate") && err.contains("one publication"), "{err}");
}

#[test]
fn relocated_target_and_development_dependencies_obey_the_same_closure() {
    for table in ["dev-dependencies", "build-dependencies", "target.'cfg(unix)'.dependencies"] {
        let ws = moved_workspace();
        let manifest = ws.path().join("substrate/components/entry/Cargo.toml");
        let text = std::fs::read_to_string(&manifest).unwrap();
        let head = text.split("[dependencies]").next().unwrap();
        std::fs::write(manifest,
            format!("{head}\n[{table}]\naliased = {{ package = \"helper-crate\", path = \"../support\" }}\n")).unwrap();
        std::fs::write(ws.path().join(PUB_REL), publication(&["demo-crate"], &["core"], true)).unwrap();
        let err = project_err(ws.path());
        assert!(err.contains("aliased") && err.contains("escaping path dep"), "{table}: {err}");
    }
}


fn with_owned_manifest(root: &Path, assembled: bool) -> String {
    let path = root.join(DOC_REL);
    let mut chapter = std::fs::read_to_string(&path).unwrap();
    let manifest = std::fs::read_to_string(root.join("substrate/components/entry/Cargo.toml")).unwrap();
    let fence = char::from(96).to_string().repeat(3);
    if assembled {
        chapter.push_str(&format!("\n{fence}toml {{#manifest file=\"Cargo.toml\"}}\n<<manifest-body>>\n{fence}\n\
            \n{fence}toml {{#manifest-body}}\n{manifest}{fence}\n"));
    } else {
        chapter.push_str(&format!("\n{fence}toml {{#manifest file=\"Cargo.toml\"}}\n{manifest}{fence}\n"));
    }
    std::fs::write(&path, &chapter).unwrap();
    tangle_document(&path, root, &PipelineRegistry::default()).unwrap();
    chapter
}

#[test]
fn projected_manifest_owner_retangles_public_license_paths_and_sidecar() {
    let ws = moved_workspace();
    let canonical = with_owned_manifest(ws.path(), false);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    let manifest = out.path().join("demo-crate/Cargo.toml");
    let chapter = out.path().join(DOC_REL);
    let sidecar = chapter.with_extension("tangle-map.json");
    let before = std::fs::read(&manifest).unwrap();
    let sidecar_before = std::fs::read(&sidecar).unwrap();
    let public_source = std::fs::read_to_string(&chapter).unwrap();
    assert!(public_source.contains("license = \"MIT\""));
    assert!(public_source.contains("path = \"../helper-crate\""));
    assert!(!public_source.contains("LicenseRef-Proprietary"));
    tangle_document(&chapter, out.path(), &PipelineRegistry::default()).unwrap();
    assert_eq!(std::fs::read(&manifest).unwrap(), before, "re-tangle preserves projected manifest");
    assert_eq!(std::fs::read(&sidecar).unwrap(), sidecar_before, "re-tangle preserves manifest hash");
    project(ws.path(), out.path()).unwrap();
    assert_eq!(std::fs::read(&manifest).unwrap(), before, "reprojection is stable");
    assert_eq!(std::fs::read_to_string(ws.path().join(DOC_REL)).unwrap(), canonical,
        "publication transformations never edit canonical source");
}

#[test]
fn assembled_manifest_owner_refuses_instead_of_restoring_private_manifest() {
    let ws = moved_workspace();
    with_owned_manifest(ws.path(), true);
    let err = project_err(ws.path());
    assert!(err.contains("one complete manifest chunk"), "{err}");
}


#[test]
fn overview_is_derived_from_selected_modules_and_reprojects_identically() {
    let ws = workspace(&["core", "document"], true);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    let path = out.path().join("ontology/overview.svg");
    let first = std::fs::read_to_string(&path).unwrap();
    assert_eq!(first.matches("data-module=").count(), 2);
    assert_eq!(first.matches("data-concept=").count(), 2);
    assert_eq!(first.matches("data-property=").count(), 1);
    assert!(first.contains("data-concept=\"https://0k.computer/ontology#Document\""));
    assert!(first.contains("data-property=\"https://0k.computer/ontology#mentions\""));
    assert!(!first.contains("orphan"));
    project(ws.path(), out.path()).unwrap();
    assert_eq!(std::fs::read_to_string(&path).unwrap(), first);
    std::fs::write(ws.path().join(PUB_REL), publication(&["demo-crate"], &["core"], true)).unwrap();
    project(ws.path(), out.path()).unwrap();
    let core = std::fs::read_to_string(&path).unwrap();
    assert_eq!(core.matches("data-concept=").count(), 1);
    assert_eq!(core.matches("data-property=").count(), 0);
    assert!(!core.contains("ontology#Document"));
    assert!(!core.contains("ontology#mentions"));
}

#[test]
fn overview_travels_beside_a_packaged_vocabulary() {
    let ws = workspace(&["core"], true);
    write_crate(ws.path(), "x0k-ontology");
    std::fs::write(ws.path().join(PUB_REL),
        publication(&["demo-crate", "x0k-ontology"], &["core"], true)).unwrap();
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    assert!(out.path().join("x0k-ontology/ontology/overview.svg").is_file());
    assert!(!out.path().join("ontology/overview.svg").exists());
}

#[test]
fn a_publication_without_vocabulary_has_no_overview() {
    let ws = workspace(&[], true);
    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).unwrap();
    assert!(!out.path().join("ontology/overview.svg").exists());
}


#[test]
fn configured_relocated_corpus_selects_and_retangles_its_chapters() {
    let ws = moved_workspace();
    let root = ws.path();
    std::fs::create_dir_all(root.join("corpora/example")).unwrap();
    std::fs::rename(root.join("knowledge/implementation"), root.join("corpora/example/implementation")).unwrap();
    std::fs::create_dir_all(root.join("config")).unwrap();
    std::fs::write(root.join("config/projection-classes.toml"),
        "[corpus]\nimplementation = \"corpora/example/implementation\"\n").unwrap();
    for name in ["colophon.md", "extra.md"] {
        tangle_document(&root.join("corpora/example/implementation/demo").join(name), root, &PipelineRegistry::default()).unwrap();
    }
    let out = tempfile::tempdir().unwrap();
    let report = project(root, out.path()).unwrap();
    assert!(!report.literate_docs.is_empty());
    assert!(report.literate_docs.iter().all(|path| path.starts_with("corpora/example/implementation")));
    let doc = out.path().join("corpora/example/implementation/demo/colophon.md");
    let before = std::fs::read(out.path().join("demo-crate/src/lib.rs")).unwrap();
    tangle_document(&doc, out.path(), &PipelineRegistry::default()).unwrap();
    assert_eq!(std::fs::read(out.path().join("demo-crate/src/lib.rs")).unwrap(), before);
}


```

The split changes where a reader starts; the map still accounts for everything shipped.




## Organized repository layout

The publication can select `x0k:repositoryLayout "organized"`. A final structured projection maps packages, chapters and assets, then regenerates source headers and sidecars from the moved literate owners. Canonical provenance values remain unchanged; public path-map keys move. Overlay files are restored afterward. Unknown layouts and colliding destinations refuse. Markdown links are parsed outside code; authored command examples belong to the publication source.

What moves is read from the layout, not written in. The literate root becomes `implementation/` and the projector's own icons `assets/icons/` in every projection; our corpus's decisions root and concept pages become `decisions/` and `background/` only because its registry declares them (`OrganizedRoots`). A collection whose registry declares nothing keeps its own paths — a `docs/` or `wiki/` of its own is its, not ours to rename.

<a name="chunk-organized-layout"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#organized-layout`</sub>

```rust {#organized-layout file="src/region_repo.rs"}

fn organized_repository_layout(env: &Colophon) -> Result<bool> {
    let values = env.properties.get("x0k:repositoryLayout").map(Vec::as_slice).unwrap_or_default();
    let value = match values {
        [] => return Ok(false),
        [one] => one,
        many => bail!("x0k:repositoryLayout is stated {} times; state it once", many.len()),
    };
    if value.datatype != XSD_STRING {
        bail!("x0k:repositoryLayout must be a string (canonical or organized), not a `{}` literal", value.datatype);
    }
    match value.value.as_str() {
        "canonical" => Ok(false),
        "organized" => Ok(true),
        other => bail!("unknown repositoryLayout {other}"),
    }
}

/// Where the organized layout moves things from. The literate root and the
/// projector's own icon directory are every projection's. The corpus's own
/// roots — its decisions and its concept pages, renamed `decisions/` and
/// `background/`, and the `wiki/` and `docs/` conventions beside them — are
/// only a corpus's whose registry declares it; an outside collection's paths
/// are taken as they are, never renamed on a guess.
struct OrganizedRoots {
    implementation: PathBuf,
    /// `(source prefix, destination)`, tried in order.
    moves: Vec<(PathBuf, &'static str)>,
}

impl OrganizedRoots {
    /// The roots `layout` gives: the corpus's own moves when a registry
    /// declares the corpus, the projector's alone otherwise.
    fn of(layout: &CorpusLayout) -> OrganizedRoots {
        let mut roots = OrganizedRoots::outside(layout.implementation_root());
        if layout.declared_corpus_root().is_some() {
            roots.moves = vec![
                (layout.decisions_root().to_path_buf(), "decisions"),
                (layout.class_dir("wiki"), "background"),
                (PathBuf::from("wiki"), "background"),
                (PathBuf::from(AFFORDANCES_DIR), "assets/icons"),
                (PathBuf::from("docs"), "assets/diagrams"),
            ];
        }
        roots
    }

    /// A collection no registry declares: the literate root moves to
    /// `implementation/` and the projector's icons to `assets/icons/`, and
    /// nothing of the collection's own is renamed.
    fn outside(implementation: &Path) -> OrganizedRoots {
        OrganizedRoots {
            implementation: implementation.to_path_buf(),
            moves: vec![(PathBuf::from(AFFORDANCES_DIR), "assets/icons")],
        }
    }
}

```

### Where a projected link lands

Every Markdown link in the projected tree passes through one place,
`region_repo/projected_links.rs`, after the relayout has planned where each
file goes. A relative link whose target the projection holds is followed to
that file's new home. A relative link whose target it does not hold would be
dead on the forge, and lands somewhere else:

- **on the target's public page**, when another publication ships that file
  whole: one that is accepted, published for the public, and names its
  `x0k:repository`. The page is the file at the path that publication's own
  layout gives it, on its `x0k:publishBranch`, or on the repository's default
  branch (`HEAD`) when it states none. A publication that only names a
  section of the file ships no copy of the whole, and gives no page;
- **as its own text** otherwise: the link is removed and its words stay. A
  file only a proposed publication names, a file in no publication, and a
  file the corpus does not hold all read this way.

Nothing else is a public copy. The corpus itself is private, and no URL is
written that a publication does not state. A target the published side owns
(`x0k:overlay`) counts as held. A link in raw HTML whose target is published
elsewhere gets its page; one with no page is left as written, since its
words cannot be told from its markup. A link in code is not a link.

The publish step checks the result rather than trusting the rewrite:
`dead_links` reads every Markdown file the finished tree holds and names
each relative link whose target the tree lacks, and `publish-repo` refuses
a projection that has one before it builds. It covers what the rewrite
does not reach: a file written after the relayout, a raw HTML link with no
page, a projection in the canonical layout.

<a name="chunk-projected-links"></a><sub>[`src/region_repo/projected_links.rs`](../../crates/x0k-tangle/src/region_repo/projected_links.rs) · `#projected-links`</sub>

```rust {#projected-links file="src/region_repo/projected_links.rs"}
//! Every Markdown link the organized layout carries, made to land: on the
//! file's new home when the projection holds it, else on its page in the
//! public repository of the publication that ships it, else as its text.

use super::*;

/// What a link may reach: the files the projection holds, at their published
/// paths; the paths the published side owns; and each corpus file another
/// publication publishes whole, by its corpus path, with its public page.
#[derive(Default)]
pub(super) struct Reach {
    held: BTreeSet<PathBuf>,
    overlay: Vec<String>,
    published: BTreeMap<PathBuf, String>,
}

/// Where one relative link lands.
enum Landing {
    /// A file the projection holds, relative to the linking file's new home.
    Moved(String),
    /// The file's page in another publication's public repository.
    Published(String),
    /// Nowhere: the link becomes its text.
    Text,
}

impl Reach {
    /// The pages the collection's other publications give: every
    /// publication document under the layout's publication directories that
    /// is accepted, published for the public and names its repository,
    /// except `own`, contributes each document it publishes whole. A
    /// publication whose members do not resolve is skipped and logged: it is
    /// that publication's defect, never this projection's refusal.
    pub(super) fn read(workspace: &Path, layout: &CorpusLayout, vocabulary: &Vocabulary, own: &str, overlay: &[String]) -> Reach {
        let roots = OrganizedRoots::of(layout);
        let mut documents = BTreeSet::new();
        for dir in layout.decision_search_dirs("publication") {
            for entry in walkdir::WalkDir::new(workspace.join(dir)).into_iter().filter_map(|e| e.ok()) {
                if entry.path().extension().is_some_and(|ext| ext == "md") { documents.insert(entry.into_path()); }
            }
        }
        let mut published = BTreeMap::new();
        for path in documents {
            let Some((env, _)) = std::fs::read_to_string(&path).ok().and_then(|text| vocabulary.read(&text).ok()) else { continue };
            let public = env.edges.get("x0k:publishedFor").into_iter().flatten()
                .any(|audience| audience == "x0k:actor/public-internet" || audience == "x0k:audience/public");
            let accepted = env.status.map(|s| s.as_str()) == Some("accepted");
            let repository = header_literal(&env, "x0k:repository").filter(|url| url.starts_with("https://"));
            let (Some(repository), true, true) = (repository, public, accepted) else { continue };
            if env.doc_type != DocType::Publication || env.id == own { continue; }
            let branch = header_literal(&env, "x0k:publishBranch").unwrap_or_else(|| "HEAD".to_string());
            let organized = organized_repository_layout(&env).unwrap_or(false);
            let members = match member_names(env.edges.get("x0k:publishes"), "publishes", vocabulary) {
                Ok(members) => members,
                Err(e) => { tracing::warn!(publication = %env.id, error = %e, "region_repo.links.publication_skipped"); continue }
            };
            for selection in members.documents.iter().filter(|s| s.id.fragment.is_none()) {
                let Ok(found) = resolve_named_document(workspace, layout, vocabulary, selection) else {
                    tracing::warn!(publication = %env.id, document = %selection.reference, "region_repo.links.document_unresolved");
                    continue;
                };
                let corpus = found.strip_prefix(workspace).unwrap_or(&found).to_path_buf();
                let at = if organized { organized_path(&corpus, &[], &roots) } else { corpus.clone() };
                let page = format!("{}/blob/{branch}/{}", repository.trim_end_matches('/'), at.to_string_lossy());
                published.entry(corpus).or_insert(page);
            }
        }
        Reach { held: BTreeSet::new(), overlay: overlay.to_vec(), published }
    }

    /// The same reach, holding `files`: the projection's paths after the relayout.
    pub(super) fn holding<'a>(&self, files: impl Iterator<Item = &'a PathBuf>) -> Reach {
        Reach { held: files.cloned().collect(), overlay: self.overlay.clone(), published: self.published.clone() }
    }

    /// Does the projection hold `path`, as a file, a directory of files, or a
    /// path the published side owns?
    fn holds(&self, path: &Path) -> bool {
        let text = path.to_string_lossy();
        self.held.range(path.to_path_buf()..).next().is_some_and(|first| first.starts_with(path))
            || self.overlay.iter().any(|o| match o.strip_suffix('/') {
                Some(dir) => text == dir || text.starts_with(o.as_str()),
                None => text == o.as_str(),
            })
    }

    /// Where `target`, written in the file at `old` before the relayout and
    /// at `new` after it, lands; `None` for a link that is not relative.
    fn land(&self, target: &str, old: &Path, new: &Path, crates: &[String], roots: &OrganizedRoots) -> Option<Landing> {
        if target.starts_with(['#', '/']) || target.contains(':') { return None; }
        let end = target.find(['#', '?']).unwrap_or(target.len());
        if end == 0 { return None; }
        let resolved = normalized_relative(&old.parent().unwrap_or(Path::new("")).join(&target[..end]));
        if let Some(resolved) = &resolved {
            if self.holds(&organized_path(resolved, crates, roots)) {
                return organized_link(target, old, new, crates, roots).map(Landing::Moved);
            }
            if let Some(page) = self.published.get(resolved) {
                tracing::info!(file = %new.display(), target, page = %page, "region_repo.link.published_elsewhere");
                return Some(Landing::Published(format!("{page}{}", &target[end..])));
            }
        }
        tracing::info!(file = %new.display(), target, "region_repo.link.unlinked");
        Some(Landing::Text)
    }
}

/// Every relative link or image in a Markdown file under `root` whose
/// target the tree does not hold, as `file -> target`, in path order. A
/// target that climbs out of the tree is dead: a forge serves nothing above
/// a repository. A link in code is not a link.
pub(crate) fn dead_links(root: &Path) -> Result<Vec<String>> {
    use pulldown_cmark::{Event, Parser, Tag};
    let mut dead = Vec::new();
    let walk = walkdir::WalkDir::new(root).sort_by_file_name().into_iter()
        .filter_entry(|e| !matches!(e.file_name().to_str(), Some(".git" | "target" | "node_modules")));
    for entry in walk {
        let entry = entry?;
        let rel = entry.path().strip_prefix(root)?;
        if !entry.file_type().is_file() || rel.extension().is_none_or(|ext| ext != "md") { continue; }
        let text = std::fs::read_to_string(entry.path()).with_context(|| format!("reading {}", entry.path().display()))?;
        for event in Parser::new_ext(&text, pulldown_cmark::Options::all()) {
            let Event::Start(Tag::Link { dest_url, .. } | Tag::Image { dest_url, .. }) = event else { continue };
            if dest_url.is_empty() || dest_url.starts_with('#') || dest_url.contains(':') { continue; }
            let path = &dest_url[..dest_url.find(['#', '?']).unwrap_or(dest_url.len())];
            let target = match path.strip_prefix('/') {
                Some(from_root) => normalized_relative(Path::new(from_root)),
                None => normalized_relative(&rel.parent().unwrap_or(Path::new("")).join(path)),
            };
            if !target.is_some_and(|target| root.join(target).exists()) {
                dead.push(format!("{} -> {dest_url}", rel.display()));
            }
        }
    }
    Ok(dead)
}

pub(super) fn organized_link(target: &str, old: &Path, new: &Path, crates: &[String], roots: &OrganizedRoots) -> Option<String> {
    if target.starts_with(['#', '/']) || target.contains(':') { return None; }
    let end = target.find(['#', '?']).unwrap_or(target.len());
    let path = &target[..end];
    if path.is_empty() { return None; }
    let resolved = normalized_relative(&old.parent().unwrap_or(Path::new("")).join(path))?;
    let relocated = organized_path(&resolved, crates, roots);
    let relative = crate::region_gfm::relative_link(&new.to_string_lossy(), &relocated.to_string_lossy());
    Some(format!("{relative}{}", &target[end..]))
}

/// Preserve descriptors and whitespace, rewriting only each candidate URL.
/// URL tokens can contain commas (notably data URLs); only trailing commas
/// terminate a descriptor-free candidate.
pub(super) fn organized_srcset(value: &str, old: &Path, new: &Path, crates: &[String], roots: &OrganizedRoots) -> String {
    let bytes = value.as_bytes();
    let mut cursor = 0;
    let mut edits = Vec::new();
    while cursor < bytes.len() {
        while cursor < bytes.len() && (bytes[cursor].is_ascii_whitespace() || bytes[cursor] == b',') { cursor += 1; }
        let start = cursor;
        while cursor < bytes.len() && !bytes[cursor].is_ascii_whitespace() { cursor += 1; }
        let mut end = cursor;
        while end > start && bytes[end-1] == b',' { end -= 1; }
        if start < end {
            if let Some(url) = organized_link(&value[start..end], old, new, crates, roots) {
                edits.push((start, end, url));
            }
        }
        if end == cursor {
            let mut parentheses = 0usize;
            while cursor < bytes.len() {
                match bytes[cursor] {
                    b'(' => parentheses += 1,
                    b')' => parentheses = parentheses.saturating_sub(1),
                    b',' if parentheses == 0 => { cursor += 1; break; },
                    _ => {},
                }
                cursor += 1;
            }
        }
    }
    let mut output = value.to_string();
    for (start, end, url) in edits.into_iter().rev() { output.replace_range(start..end, &url); }
    output
}

/// Operate on parsed Markdown links, reference definitions and rendered HTML.
/// Code blocks and code spans are not URL-bearing document markup. With a
/// `reach`, a link the projection does not hold lands as [`Reach`] says;
/// without one, every link is followed to its new home.
pub(super) fn organized_markdown(text: &str, old: &Path, new: &Path, crates: &[String], roots: &OrganizedRoots, reach: Option<&Reach>) -> String {
    use pulldown_cmark::{Event, Parser, Tag, TagEnd};
    let land = |target: &str| match reach {
        Some(reach) => reach.land(target, old, new, crates, roots),
        None => organized_link(target, old, new, crates, roots).map(Landing::Moved),
    };
    let parser = Parser::new_ext(text, pulldown_cmark::Options::all());
    let mut edits: BTreeMap<usize, (usize, String)> = BTreeMap::new();
    for (_, definition) in parser.reference_definitions().iter() {
        let span = definition.span.clone();
        let slice = &text[span.clone()];
        if let Some(start) = slice.find("]:").and_then(|at| slice[at+2..].find(definition.dest.as_ref()).map(|p| at+2+p)) {
            // A definition that lands nowhere stays; each link using it becomes its text.
            if let Some(Landing::Moved(value) | Landing::Published(value)) = land(&definition.dest) {
                edits.insert(span.start+start, (span.start+start+definition.dest.len(), value));
            }
        }
    }
    // Each open link or image: its whole span, the span of what it encloses,
    // and whether it becomes that text.
    let mut open: Vec<(std::ops::Range<usize>, Option<std::ops::Range<usize>>, bool)> = Vec::new();
    for (event, span) in parser.into_offset_iter() {
        if let Event::End(TagEnd::Link | TagEnd::Image) = event {
            let Some((whole, inner, unlinked)) = open.pop() else { continue };
            if unlinked {
                edits.retain(|start, _| !whole.contains(start));
                let words = inner.map(|inner| text[inner].to_string()).unwrap_or_default();
                edits.insert(whole.start, (whole.end, words));
            }
            continue;
        }
        if let Some((_, inner, _)) = open.last_mut() {
            *inner = Some(match inner.take() { Some(r) => r.start.min(span.start)..r.end.max(span.end), None => span.clone() });
        }
        match event {
            Event::Start(Tag::Link { dest_url, .. } | Tag::Image { dest_url, .. }) => {
                let slice = &text[span.clone()];
                let landing = land(&dest_url);
                if let Some(Landing::Moved(value) | Landing::Published(value)) = &landing {
                    if let Some(start) = slice.find("](").and_then(|at| slice[at+2..].find(dest_url.as_ref()).map(|p| at+2+p)) {
                        edits.insert(span.start+start, (span.start+start+dest_url.len(), value.clone()));
                    }
                }
                open.push((span, None, matches!(landing, Some(Landing::Text))));
            }
            Event::Html(_) | Event::InlineHtml(_) => {
                let slice = &text[span.clone()];
                for attribute in ["href", "src", "srcset"] {
                    for quote in ['"', '\''] {
                        let marker = format!("{attribute}={quote}");
                        let mut offset = 0;
                        while let Some(found) = slice[offset..].find(&marker) {
                            let start = offset+found+marker.len();
                            let Some(length) = slice[start..].find(quote) else { break; };
                            let end = start+length;
                            let target = &slice[start..end];
                            let value = if attribute == "srcset" {
                                Some(organized_srcset(target, old, new, crates, roots))
                            } else {
                                match land(target) { Some(Landing::Moved(v) | Landing::Published(v)) => Some(v), _ => None }
                            };
                            if let Some(value) = value { edits.insert(span.start+start, (span.start+end, value)); }
                            offset = end+1;
                        }
                    }
                }
            }
            _ => {},
        }
    }
    let mut result = text.to_string();
    for (start, (end, value)) in edits.into_iter().rev() { result.replace_range(start..end, &value); }
    result
}

#[cfg(test)]
mod tests {
    use super::*;

    /// The publish step's check names each relative link the tree cannot
    /// serve, a climb out of the tree included, and nothing in code.
    #[test]
    fn dead_links_names_each_relative_link_the_tree_lacks() {
        let temp = tempfile::tempdir().unwrap();
        let root = temp.path();
        std::fs::create_dir_all(root.join("docs")).unwrap();
        std::fs::write(root.join("README.md"), "[here](docs/a.md#top) [gone](docs/b.md) ![pic](/docs/c.png)\n").unwrap();
        std::fs::write(root.join("docs/a.md"), "[up](../README.md) [out](../../x.md) [web](https://example.com) `[code](no.md)`\n\n```\n[fence](no.md)\n```\n").unwrap();
        assert_eq!(dead_links(root).unwrap(), vec!["README.md -> docs/b.md", "README.md -> /docs/c.png", "docs/a.md -> ../../x.md"]);
        std::fs::write(root.join("docs/b.md"), "").unwrap();
        std::fs::write(root.join("docs/c.png"), "").unwrap();
        std::fs::write(root.join("docs/a.md"), "[up](../README.md)\n").unwrap();
        assert_eq!(dead_links(root).unwrap(), Vec::<String>::new());
    }
}
```

<a name="chunk-organized-layout-2"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#organized-layout` · continues</sub>

```rust {#organized-layout file="src/region_repo.rs"}

fn organize_repository(
    root: &Path, report: &mut RepoProjectReport,
    path_map: &mut BTreeMap<String, String>, layout: &CorpusLayout, reach: &Reach,
) -> Result<()> {
    let implementation = layout.implementation_root();
    let roots = OrganizedRoots::of(layout);
    let crates = report.crates.clone();
    let map = |path: &Path| organized_path(path, &crates, &roots);
    // Plan the whole move before writing; two sources never silently overwrite.
    let mut files = BTreeMap::new();
    for entry in walkdir::WalkDir::new(root).into_iter().filter_entry(|entry|
        !matches!(entry.file_name().to_str(), Some(".git" | "target" | OVERLAY_STASH))) {
        let entry = entry?;
        if entry.file_type().is_file() {
            let old = entry.path().strip_prefix(root)?.to_path_buf();
            let new = map(&old);
            if let Some(prior) = files.insert(new.clone(), old.clone()) {
                bail!("organized layout collision: {} and {} both map to {}", prior.display(), old.display(), new.display());
            }
        }
    }
    let reach = reach.holding(files.keys());
    // Capture bytes first, making prefix moves and already-organized assets safe.
    let captured: Vec<_> = files.iter().map(|(new, old)|
        Ok((old.clone(), new.clone(), std::fs::read(root.join(old))?))).collect::<Result<_>>()?;
    for (old, new, _) in &captured { if old != new { std::fs::remove_file(root.join(old))?; } }
    for (_, new, bytes) in &captured {
        let path = root.join(new);
        if let Some(parent) = path.parent() { std::fs::create_dir_all(parent)?; }
        std::fs::write(path, bytes)?;
    }
    // Cargo paths are structural, not global text replacements. A
    // projection that ships no crate has no manifest to rewrite.
    let manifest_path = root.join("Cargo.toml");
    if manifest_path.is_file() {
        let mut workspace = std::fs::read_to_string(&manifest_path)?.parse::<toml_edit::DocumentMut>()?;
        for key in ["members", "default-members"] {
            let Some(members) = workspace["workspace"].get_mut(key).and_then(|m| m.as_array_mut()) else { continue };
            for member in members.iter_mut() {
                if let Some(name) = member.as_str() { *member = toml_edit::Value::from(map(Path::new(name)).to_string_lossy().to_string()); }
            }
        }
        std::fs::write(manifest_path, workspace.to_string())?;
    }
    for package in &crates {
        let old = Path::new(dir_of(&report.crate_dirs, package)).join("Cargo.toml");
        let new = map(&old);
        let path = root.join(&new);
        let mut manifest = std::fs::read_to_string(&path)?.parse::<toml_edit::DocumentMut>()?;
        for field in ["readme", "license-file"] {
            if let Some(target) = manifest["package"].get(field).and_then(|v| v.as_str()) {
                if let Some(value) = organized_link(target, &old, &new, &crates, &roots) {
                    manifest["package"][field] = toml_edit::value(value);
                }
            }
        }
        std::fs::write(path, manifest.to_string())?;
    }
    // Amend complete manifest owners before fresh tangling. The old generated
    // header still identifies its canonical source at this point.
    for (old, new, bytes) in &captured {
        if new.extension().is_none_or(|ext| ext != "md") { continue; }
        let text = String::from_utf8(bytes.clone()).context("Markdown must be UTF-8")?;
        let mut text = organized_markdown(&text, old, new, &crates, &roots, Some(&reach));
        if let Ok(parsed) = parse_document(&text) {
            if let Some(package) = parsed.tangle_crate.as_deref() {
                let projected = map(Path::new(package)).to_string_lossy().to_string();
                text = relocate_chapter_crate(&text, Some(&projected))?;
                for target in manifest_targets(&report.crate_dirs, Some(package)) {
                    text = project_manifest_chunk(&text, &old.to_string_lossy(), Some(&projected), &target, root)?;
                }
            }
        }
        std::fs::write(root.join(new), text)?;
    }
    let ci_path = root.join("tools/ci");
    let ci = std::fs::read_to_string(&ci_path)?;
    // The re-tangle names the literate root whichever tangler runs it.
    let old_command = format!(" tangle {} --workspace .", implementation.display());
    std::fs::write(ci_path, ci.replace(&old_command, " tangle implementation --workspace ."))?;
    // Remove sidecars so no stale source/config/output hash can short-circuit.
    for (_, new, _) in &captured {
        if new.to_string_lossy().ends_with(".tangle-map.json") { std::fs::remove_file(root.join(new))?; }
    }
    if root.join("implementation").is_dir() {
        crate::tangle_directory(&root.join("implementation"), root, &crate::PipelineRegistry::default())?;
    }
    report.literate_docs = report.literate_docs.iter().map(|path| map(path)).collect();
    report.carried = std::mem::take(&mut report.carried).into_iter().map(|(projected, source)|
        (map(Path::new(&projected)).to_string_lossy().to_string(), source)).collect();
    for path in report.documents.values_mut().chain(report.figures.values_mut()).chain(report.dropped_generated.iter_mut()) {
        *path = map(Path::new(path)).to_string_lossy().to_string();
    }
    if let Some(path) = &mut report.modules_dir { *path = map(Path::new(path)).to_string_lossy().to_string(); }
    if root.join("assets/diagrams/vocabulary.svg").is_file() {
        report.figures.insert("vocabulary".to_string(), "assets/diagrams/vocabulary.svg".to_string());
    }
    *path_map = std::mem::take(path_map).into_iter().map(|(public, canonical)|
        (map(Path::new(&public)).to_string_lossy().to_string(), canonical)).collect();
    // Empty authoring prefixes have no place in the public tree.
    let mut dirs: Vec<_> = walkdir::WalkDir::new(root).into_iter().filter_entry(|entry|
        !matches!(entry.file_name().to_str(), Some(".git" | "target" | OVERLAY_STASH)))
        .filter_map(|e| e.ok()).filter(|e| e.file_type().is_dir()).map(|e| e.into_path()).collect();
    dirs.sort_by_key(|p| std::cmp::Reverse(p.components().count()));
    for dir in dirs { if dir != root { let _ = std::fs::remove_dir(dir); } }
    Ok(())
}
```


The provenance regression uses a disposable jj repository when jj is available.
Both clean and edited trees must name the same commit as their change ID; the
edited file must be readable from that exact immutable commit.

<a name="chunk-provenance-snapshot-tests"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#provenance-snapshot-tests`</sub>

```rust {#provenance-snapshot-tests file="src/region_repo.rs"}
#[cfg(test)]
mod provenance_snapshot_tests {
    use super::*;

    fn run(root: &Path, tool: &str, args: &[&str]) -> String {
        let out = std::process::Command::new(tool).current_dir(root).args(args).output().unwrap();
        assert!(out.status.success(), "{tool} {args:?}: {}", String::from_utf8_lossy(&out.stderr));
        String::from_utf8(out.stdout).unwrap().trim().to_string()
    }

    #[test]
    fn jj_provenance_names_the_actual_clean_and_dirty_snapshots() {
        if !std::process::Command::new("jj").arg("--version").output()
            .is_ok_and(|out| out.status.success()) {
            eprintln!("jj snapshot test requires jj; Git provenance is tested independently");
            return;
        }
        let temp = tempfile::tempdir().unwrap();
        let root = temp.path();
        run(root, "jj", &["git", "init"]);
        run(root, "jj", &["config", "set", "--repo", "user.name", "Snapshot test"]);
        run(root, "jj", &["config", "set", "--repo", "user.email", "snapshot@example.test"]);
        std::fs::write(root.join("source.txt"), "committed\n").unwrap();
        run(root, "jj", &["commit", "-m", "baseline"]);
        let clean = current_corpus_revision(root);
        assert_eq!(clean.0, run(root, "jj", &["log", "--no-graph", "-r", &clean.1, "-T", "change_id"]));
        assert_eq!(run(root, "jj", &["file", "show", "-r", &clean.1, "source.txt"]), "committed");
        std::fs::write(root.join("source.txt"), "edited\n").unwrap();
        let dirty = current_corpus_revision(root);
        assert_eq!(clean.1, run(root, "jj", &["log", "--no-graph", "-r", "@-", "-T", "commit_id"]));
        assert_ne!(clean.0, dirty.0, "dirty working copy must not be attributed to its parent");
        assert_ne!(clean.1, dirty.1, "editing changes the immutable snapshot");
        assert_eq!(dirty.0, run(root, "jj", &["log", "--no-graph", "-r", &dirty.1, "-T", "change_id"]));
        assert_eq!(run(root, "jj", &["file", "show", "-r", &dirty.1, "source.txt"]), "edited");
        assert_ne!(dirty.1, run(root, "jj", &["log", "--no-graph", "-r", "@-", "-T", "commit_id"]));
    }

    #[test]
    fn git_provenance_does_not_misidentify_a_dirty_tree_as_head() {
        let temp = tempfile::tempdir().unwrap();
        let root = temp.path();
        run(root, "git", &["init", "-q"]);
        run(root, "git", &["config", "user.name", "Snapshot test"]);
        run(root, "git", &["config", "user.email", "snapshot@example.test"]);
        std::fs::write(root.join("source.txt"), "committed\n").unwrap();
        run(root, "git", &["add", "."]);
        run(root, "git", &["commit", "-qm", "baseline"]);
        let head = run(root, "git", &["rev-parse", "HEAD"]);
        assert_eq!(current_corpus_revision(root), (head.clone(), head));
        std::fs::write(root.join("source.txt"), "edited\n").unwrap();
        assert_eq!(current_corpus_revision(root), (String::new(), String::new()));
    }
}
```

<a name="chunk-organized-layout-tests"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#organized-layout-tests`</sub>

```rust {#organized-layout-tests file="src/region_repo.rs"}

#[cfg(test)]
mod organized_layout_tests {
    use super::*;

    #[test]
    fn organized_links_resolve_from_old_location_to_new_and_skip_code() {
        let old = Path::new("corpora/x0k/implementation/demo/intro.md");
        let new = Path::new("implementation/demo/intro.md");
        let crates = vec!["demo".to_string()];
        let implementation = &OrganizedRoots::outside(Path::new("corpora/x0k/implementation"));
        let tick = char::from(96);
        let source = format!(
            "[crate](../../../../demo/src/lib.rs#part)\n[ref][r]\n\n[r]: ../../../../demo/Cargo.toml\n\
             <img src=\"../../../../affordances/demo-light.svg\">\n\
             {tick}[code](../../../../demo/src/lib.rs){tick}\n\
             {tick}{tick}{tick}md\n[example](../../../../demo/src/lib.rs)\n{tick}{tick}{tick}\n");
        let mapped = organized_markdown(&source, old, new, &crates, implementation, None);
        assert!(mapped.contains("[crate](../../crates/demo/src/lib.rs#part)"), "{mapped}");
        assert!(mapped.contains("[r]: ../../crates/demo/Cargo.toml"), "{mapped}");
        assert!(mapped.contains("src=\"../../assets/icons/demo-light.svg\""), "{mapped}");
        assert!(mapped.contains("[code](../../../../demo/src/lib.rs)"), "{mapped}");
        assert!(mapped.contains("[example](../../../../demo/src/lib.rs)"), "{mapped}");
        assert_eq!(organized_path(Path::new("crates/demo/src/lib.rs"), &crates, implementation), Path::new("crates/demo/src/lib.rs"));
    }

    #[test]
    fn organized_srcset_rewrites_each_candidate_and_preserves_descriptors() {
        let old = Path::new("corpora/x0k/implementation/demo/page.md");
        let new = Path::new("implementation/demo/page.md");
        let implementation = &OrganizedRoots::outside(Path::new("corpora/x0k/implementation"));
        let source = "<source srcset=\"../../../../affordances/a.svg 1x, ../../../../affordances/b.svg 2x\">";
        let mapped = organized_markdown(source, old, new, &[], implementation, None);
        assert_eq!(mapped, "<source srcset=\"../../assets/icons/a.svg 1x, ../../assets/icons/b.svg 2x\">");
        let source = "data:image/svg+xml;base64,AAAA 1x, ../../../../affordances/b.svg 2x";
        assert_eq!(organized_srcset(source, old, new, &[], implementation),
            "data:image/svg+xml;base64,AAAA 1x, ../../assets/icons/b.svg 2x");
        assert_eq!(organized_srcset("../../../../affordances/a.svg, ../../../../affordances/b.svg", old, new, &[], implementation),
            "../../assets/icons/a.svg, ../../assets/icons/b.svg");
    }

    #[test]
    fn repository_layout_rejects_present_non_string_values() {
        let layout = |statements: &str| {
            let doc = format!("# Demo\n\n```turtle folio:document\npublication:demo a x0k:Publication{statements} .\n```\n");
            let (env, _) = parse_envelope(&doc).unwrap_or_else(|e| panic!("{e}\n{doc}"));
            organized_repository_layout(&env)
        };
        assert!(!layout("").unwrap());
        assert!(layout(" ;\n    x0k:repositoryLayout \"organized\"").unwrap());
        assert!(!layout(" ;\n    x0k:repositoryLayout \"canonical\"").unwrap());
        for value in ["1", "true", "'[\"organized\"]'^^rdf:JSON", "'{\"name\":\"organized\"}'^^rdf:JSON"] {
            let error = layout(&format!(" ;\n    x0k:repositoryLayout {value}")).unwrap_err().to_string();
            assert!(error.contains("must be a string"), "{value}: {error}");
        }
        assert!(layout(" ;\n    x0k:repositoryLayout \"sideways\"").unwrap_err().to_string().contains("unknown"));
    }

    #[test]
    fn organized_layout_refuses_destination_collisions_before_moving() {
        let temp = tempfile::tempdir().unwrap();
        let root = temp.path();
        for path in ["demo/a", "crates/demo/a"] {
            std::fs::create_dir_all(root.join(path).parent().unwrap()).unwrap();
            std::fs::write(root.join(path), path).unwrap();
        }
        let mut report = RepoProjectReport { crates: vec!["demo".to_string()], ..Default::default() };
        let layout = CorpusLayout::default();
        let error = organize_repository(root, &mut report, &mut BTreeMap::new(), &layout, &Reach::default()).unwrap_err();
        assert!(error.to_string().contains("collision"));
        assert_eq!(std::fs::read_to_string(root.join("demo/a")).unwrap(), "demo/a");
    }
}
```

<a name="chunk-organized-projection-tests"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#organized-projection-tests`</sub>

```rust {#organized-projection-tests file="tests/region_repo_modules.rs"}

#[test]
fn organized_layout_retangles_and_preserves_canonical_source_mapping() {
    let ws = workspace(&[], true);
    let publication_path = ws.path().join(PUB_REL);
    let text = std::fs::read_to_string(&publication_path).unwrap();
    std::fs::write(&publication_path, with_statements(&text, "    x0k:repositoryLayout \"organized\" ;\n")).unwrap();
    let out = tempfile::tempdir().unwrap();
    let report = project(ws.path(), out.path()).unwrap();
    let root = out.path();
    assert!(root.join("crates/demo-crate/Cargo.toml").is_file());
    assert!(!root.join("demo-crate").exists());
    let chapter = root.join("implementation/demo/colophon.md");
    assert!(chapter.is_file());
    let code = std::fs::read_to_string(root.join("crates/demo-crate/src/lib.rs")).unwrap();
    assert!(code.contains("from implementation/demo/colophon.md"), "{code}");
    assert_eq!(report.literate_docs[0], std::path::PathBuf::from("implementation/demo/colophon.md"));
    let prov: serde_json::Value = serde_json::from_str(&std::fs::read_to_string(root.join("PROVENANCE.json")).unwrap()).unwrap();
    assert_eq!(prov["path_map"]["implementation/demo/colophon.md"].as_str(), Some(DOC_REL));
    let manifest = std::fs::read_to_string(root.join("crates/demo-crate/Cargo.toml")).unwrap();
    assert!(manifest.contains("../../README.md"), "{manifest}");
    let sidecar_path = chapter.with_extension("tangle-map.json");
    let before = std::fs::read(&sidecar_path).unwrap();
    tangle_document(&chapter, root, &PipelineRegistry::default()).unwrap();
    assert_eq!(before, std::fs::read(sidecar_path).unwrap());
    assert_eq!(code, std::fs::read_to_string(root.join("crates/demo-crate/src/lib.rs")).unwrap());
    // The re-tangle names the relaid root. The demo publication does not
    // ship the tangler, so its CI runs the installed one.
    assert!(std::fs::read_to_string(root.join("tools/ci")).unwrap().contains("\"$tangler\" tangle implementation --workspace ."));
    let second = tempfile::tempdir().unwrap();
    project(ws.path(), second.path()).unwrap();
    assert_eq!(std::fs::read(root.join("PROVENANCE.json")).unwrap(), std::fs::read(second.path().join("PROVENANCE.json")).unwrap());
}
```

A published repository has no dead relative link. The pin projects a
decision document whose prose links to four files: itself, a document
another accepted public publication ships whole, a document only a
proposed publication names, and a file the corpus does not hold. It then
reads every Markdown file the projection holds, as a reader's renderer
would, and asks each relative link's target of the tree. The checker is
the test's own, not the projector's, so the projector cannot grade itself.

<a name="chunk-projected-links-tests"></a><sub>[`tests/region_repo_modules.rs`](../../crates/x0k-tangle/tests/region_repo_modules.rs) · `#projected-links-tests`</sub>

```rust {#projected-links-tests file="tests/region_repo_modules.rs"}

/// Every relative link or image in a Markdown file under `root` whose
/// target the tree does not hold, as `file -> target`. A target that climbs
/// out of `root` is dead too: a forge serves nothing above the repository.
fn dead_relative_links(root: &Path) -> Vec<String> {
    use pulldown_cmark::{Event, Parser, Tag};
    let root = root.canonicalize().unwrap();
    let mut dead = Vec::new();
    let walk = walkdir::WalkDir::new(&root).into_iter()
        .filter_entry(|e| !matches!(e.file_name().to_str(), Some(".git" | "target")));
    for entry in walk {
        let entry = entry.unwrap();
        if entry.path().extension().is_none_or(|ext| ext != "md") { continue; }
        let text = std::fs::read_to_string(entry.path()).unwrap();
        for event in Parser::new_ext(&text, pulldown_cmark::Options::all()) {
            let Event::Start(Tag::Link { dest_url, .. } | Tag::Image { dest_url, .. }) = event else { continue };
            if dest_url.is_empty() || dest_url.starts_with('#') || dest_url.contains(':') { continue; }
            let path = dest_url.split(['#', '?']).next().unwrap_or_default();
            let target = match path.strip_prefix('/') {
                Some(from_root) => root.join(from_root),
                None => entry.path().parent().unwrap().join(path),
            };
            if !target.canonicalize().is_ok_and(|held| held.starts_with(&root)) {
                dead.push(format!("{} -> {dest_url}", entry.path().strip_prefix(&root).unwrap().display()));
            }
        }
    }
    dead
}

/// A decision document `id` at `rel`, with nothing but its header and `body`.
fn write_design(ws: &Path, rel: &str, id: &str, body: &str) {
    std::fs::write(ws.join(rel), format!("# {id}\n\n```turtle folio:document\n{} a x0k:Design ;\n    x0k:status \"proposed\" .\n```\n\n{body}", turtle_id(id))).unwrap();
}

#[test]
fn a_projected_link_to_a_file_outside_the_projection_lands_on_its_public_page_or_is_its_text() {
    let ws = workspace(&[], true);
    let corpus = ws.path().join("decisions/design/corpus");
    let links = "See [the neighbour](neighbour.md#why), [the draft](draft.md), [nowhere](nowhere.md) and [itself](demo-design.md).\n";
    let design = demo_design().replacen("Context this repository has no use for.\n", links, 1);
    std::fs::write(ws.path().join(DESIGN_REL), design).unwrap();
    write_design(ws.path(), "decisions/design/corpus/neighbour.md", "x0k:design/neighbour", "## Why\n\nA neighbour.\n");
    write_design(ws.path(), "decisions/design/corpus/draft.md", "x0k:design/draft", "A draft.\n");
    assert!(corpus.join("neighbour.md").is_file() && !corpus.join("nowhere.md").exists());
    // Another publication ships the neighbour whole, accepted, for the public,
    // in a repository it names; a proposed one names the draft.
    let other = |id: &str, status: &str, repo: &str, member: &str| format!(
        "# {id}\n\n```turtle folio:document\n{id} a x0k:Publication ;\n    x0k:status \"{status}\" ;\n    x0k:publishedFor actor:public-internet ;\n    x0k:repository \"{repo}\" ;\n    x0k:repositoryLayout \"organized\" ;\n    x0k:publishes {} .\n```\n",
        turtle_id(member));
    std::fs::write(ws.path().join("decisions/publications/elsewhere.md"),
        other("publication:elsewhere", "accepted", "https://github.com/example/elsewhere", "x0k:design/neighbour")).unwrap();
    std::fs::write(ws.path().join("decisions/publications/unready.md"),
        other("publication:unready", "proposed", "https://github.com/example/unready", "x0k:design/draft")).unwrap();
    let publication = publication_full(&["demo-crate"], &[], true, &["x0k:software-module/unshipped-crate"], &[DESIGN_ID]);
    std::fs::write(ws.path().join(PUB_REL), with_statements(&publication, "    x0k:repositoryLayout \"organized\" ;\n")).unwrap();

    let out = tempfile::tempdir().unwrap();
    project(ws.path(), out.path()).expect("projection");

    assert_eq!(dead_relative_links(out.path()), Vec::<String>::new(), "a projected link lands nowhere");
    let text = std::fs::read_to_string(out.path().join(DESIGN_REL)).unwrap();
    assert!(text.contains(
        "See [the neighbour](https://github.com/example/elsewhere/blob/HEAD/decisions/design/corpus/neighbour.md#why), \
         the draft, nowhere and [itself](demo-design.md).\n"), "{text}");
}
```

## The workflow, as a runner reads it

The release workflow is the one emitted text that is *parsed by
something other than a shell*, so its being well-formed YAML is a
property worth holding rather than assuming: a malformed workflow is
silent on GitHub, and the symptom is a tag that never produces a
release. The test builds a plan directly — the resolution above already
has its own pins — and reads the workflow back as a runner would.

<a name="chunk-prebuilt-workflow-tests"></a><sub>[`src/region_repo.rs`](../../crates/x0k-tangle/src/region_repo.rs) · `#prebuilt-workflow-tests`</sub>

```rust {#prebuilt-workflow-tests file="src/region_repo.rs"}
#[cfg(test)]
mod prebuilt_workflow_tests {
    use super::*;

    fn plan() -> PrebuiltPlan {
        PrebuiltPlan {
            tag_prefix: "v".to_string(),
            version: "1.2.3".to_string(),
            tag: "v1.2.3".to_string(),
            // The first and last rows: a Linux musl build and a Windows one,
            // which is the pair whose archive and runner differ.
            targets: vec![&PREBUILT_TARGETS[0], &PREBUILT_TARGETS[7]],
            asset_prefix: "demo".to_string(),
            entry_crate: "demo".to_string(),
            commands: [("tool".to_string(), "demo-tool".to_string())]
                .into_iter()
                .collect(),
            binary_crates: [("demo-tool".to_string(), "demo".to_string())]
                .into_iter()
                .collect(),
            npm: Some(NpmPlan {
                package: "@demo/tool".to_string(),
                access: "public".to_string(),
                project: "o/r".to_string(),
                release_base: "https://github.com/o/r/releases/download".to_string(),
                homepage: "https://github.com/o/r".to_string(),
                env_prefix: "TOOL".to_string(),
            }),
            installer: None,
        }
    }

    #[test]
    fn the_release_workflow_is_yaml_a_runner_can_read() {
        let text = release_workflow(&plan());
        let yaml: serde_norway::Value =
            serde_norway::from_str(&text).unwrap_or_else(|e| panic!("{e}\n{text}"));
        for job in ["artifacts", "release", "npm"] {
            assert!(!yaml["jobs"][job].is_null(), "job `{job}`:\n{text}");
        }
        // The permissions the attestation needs, on the job that attests.
        let release = &yaml["jobs"]["release"];
        assert_eq!(release["permissions"]["id-token"].as_str(), Some("write"));
        assert_eq!(release["permissions"]["attestations"].as_str(), Some("write"));
        assert_eq!(
            yaml["jobs"]["npm"]["permissions"]["id-token"].as_str(),
            Some("write"),
            "`npm publish --provenance` needs one too"
        );
        let include = yaml["jobs"]["artifacts"]["strategy"]["matrix"]["include"]
            .as_sequence()
            .unwrap_or_else(|| panic!("a matrix:\n{text}"));
        assert_eq!(include.len(), 2);
        assert_eq!(
            include[0]["target"].as_str(),
            Some("x86_64-unknown-linux-musl")
        );
        assert_eq!(include[1]["runner"].as_str(), Some("windows-11-arm"));
        // A runner that needs no preparation carries an empty string, not a
        // missing key: the step's `if:` compares against one.
        assert_eq!(include[1]["setup"].as_str(), Some(""));
    }

    #[test]
    fn a_publication_with_no_wrapper_gets_no_publish_job() {
        let mut bare = plan();
        bare.npm = None;
        let text = release_workflow(&bare);
        let yaml: serde_norway::Value =
            serde_norway::from_str(&text).unwrap_or_else(|e| panic!("{e}\n{text}"));
        assert!(!yaml["jobs"]["release"].is_null(), "{text}");
        assert!(yaml["jobs"]["npm"].is_null(), "{text}");
        assert!(!text.contains("npm publish"), "{text}");
    }

    /// The installer is one step in the release job — the job that holds
    /// every archive — and it leaves the workflow of a publication that
    /// declares none exactly as it was.
    #[test]
    fn an_installer_is_a_release_step_and_nothing_without_one() {
        let without = release_workflow(&plan());
        assert!(!without.contains("install.sh"), "{without}");
        let mut with = plan();
        with.installer = Some(InstallerPlan {
            project: "o/r".to_string(),
            release_base: "https://github.com/o/r/releases".to_string(),
            env_prefix: "TOOL".to_string(),
            targets: vec!["x86_64-unknown-linux-musl"],
        });
        let text = release_workflow(&with);
        assert_eq!(
            text.replace(INSTALLER_STEP, ""),
            without,
            "the step is the whole difference"
        );
        let yaml: serde_norway::Value =
            serde_norway::from_str(&text).unwrap_or_else(|e| panic!("{e}\n{text}"));
        let steps = yaml["jobs"]["release"]["steps"]
            .as_sequence()
            .unwrap_or_else(|| panic!("release steps:\n{text}"));
        let names: Vec<&str> = steps.iter().filter_map(|s| s["name"].as_str()).collect();
        let at = |n: &str| names.iter().position(|x| *x == n).unwrap_or_else(|| panic!("{n}: {names:?}"));
        assert!(at("One SHA256SUMS for the whole release") < at("Attach the installer"));
        assert!(at("Attach the installer") < at("Attach the assets to the release"));
    }

    /// Every release packages its source closure, in the job that sums and
    /// attests: before `SHA256SUMS` is assembled (so the sums list it) and
    /// before the attestation (so the provenance covers it), under the asset
    /// name the script writes.
    #[test]
    fn the_source_closure_is_packaged_before_the_sums_and_the_attestation() {
        for with_npm in [true, false] {
            let mut p = plan();
            if !with_npm {
                p.npm = None;
            }
            let text = release_workflow(&p);
            let yaml: serde_norway::Value =
                serde_norway::from_str(&text).unwrap_or_else(|e| panic!("{e}\n{text}"));
            let steps = yaml["jobs"]["release"]["steps"]
                .as_sequence()
                .unwrap_or_else(|| panic!("release steps:\n{text}"));
            let at = |pred: &dyn Fn(&serde_norway::Value) -> bool, what: &str| {
                steps
                    .iter()
                    .position(pred)
                    .unwrap_or_else(|| panic!("no step {what}:\n{text}"))
            };
            let vendor = at(&|s| s["name"].as_str() == Some("Package the source closure"), "vendoring");
            let sums = at(
                &|s| s["name"].as_str() == Some("One SHA256SUMS for the whole release"),
                "summing",
            );
            let attest = at(
                &|s| {
                    s["uses"]
                        .as_str()
                        .is_some_and(|u| u.starts_with("actions/attest-build-provenance@"))
                },
                "attesting",
            );
            let fetched = at(
                &|s| {
                    s["uses"]
                        .as_str()
                        .is_some_and(|u| u.starts_with("actions/download-artifact@"))
                },
                "gathering the archives",
            );
            assert!(fetched < vendor, "the closure joins the gathered archives:\n{text}");
            assert!(vendor < sums, "SHA256SUMS must list the closure:\n{text}");
            assert!(vendor < attest, "the attestation must cover the closure:\n{text}");
            let run = steps[vendor]["run"].as_str().unwrap_or_default();
            assert!(run.contains("./tools/release-vendor \"$TAG\" dist"), "{run}");
            assert!(
                run.contains("dist/demo-$TAG-vendor.tar.gz"),
                "the step names the asset it attaches:\n{run}"
            );
            assert_eq!(
                steps[vendor]["env"]["TAG"].as_str(),
                Some("${{ inputs.tag || github.ref_name }}"),
                "the tag the release is cut at, on a push and on a dispatch"
            );
        }
        // And the script writes the name the step checks for: one directory
        // named for the tag, the asset beside its `.sha256`.
        let script = release_vendor_script(&plan());
        assert!(script.contains("asset=\"demo-$tag-vendor.tar.gz\""), "{script}");
        assert!(script.contains("root=\"demo-$tag\""), "{script}");
        assert!(script.contains("cargo vendor --locked vendor >> .cargo/config.toml"), "{script}");
        assert!(!script.contains("{asset_prefix}"), "{script}");
    }

    /// The two escape-hatch variables are named after the package, so a
    /// consumer with two such wrappers installed has two names.
    #[test]
    fn the_wrappers_environment_variables_are_named_after_it() {
        assert_eq!(env_var_prefix("@0k/folio"), "FOLIO");
        assert_eq!(env_var_prefix("my-tool"), "MY_TOOL");
        assert_eq!(env_var_prefix("@scope/0day"), "X0DAY");
    }

    /// The release job extracts the matching `## [<version>]` section from
    /// `CHANGELOG.md` and passes it via `--notes-file`, falling back to
    /// `--generate-notes` only when the file or section is absent.
    #[test]
    #[cfg(unix)]
    fn release_workflow_uses_changelog_section_or_falls_back_to_generated_notes() {
        use std::os::unix::fs::PermissionsExt;
        let workflow = release_workflow(&plan());
        let yaml: serde_norway::Value =
            serde_norway::from_str(&workflow).unwrap_or_else(|e| panic!("{e}\n{workflow}"));
        let steps = yaml["jobs"]["release"]["steps"].as_sequence().unwrap();
        let attach = steps
            .iter()
            .find(|s| s["name"].as_str() == Some("Attach the assets to the release"))
            .expect("attach step");
        let run = attach["run"].as_str().expect("attach run script");

        let dir = tempfile::tempdir().unwrap();
        let bin = dir.path().join("bin");
        let dist = dir.path().join("dist");
        std::fs::create_dir_all(&bin).unwrap();
        std::fs::create_dir_all(&dist).unwrap();
        std::fs::write(dist.join("SHA256SUMS"), "abc  file\n").unwrap();
        let log = dir.path().join("gh.log");
        let captured = dir.path().join("notes.txt");
        let gh = bin.join("gh");
        std::fs::write(
            &gh,
            format!(
                r#"#!/usr/bin/env bash
set -euo pipefail
if [ "$1" = "release" ] && [ "$2" = "view" ]; then
  exit 1
fi
echo "$@" >> "{log}"
if [ "$1" = "release" ] && [ "$2" = "create" ]; then
  prev=""
  for arg in "$@"; do
    if [ "$prev" = "--notes-file" ]; then
      cp "$arg" "{captured}"
    fi
    prev="$arg"
  done
fi
"#,
                log = log.display(),
                captured = captured.display(),
            ),
        )
        .unwrap();
        std::fs::set_permissions(&gh, std::fs::Permissions::from_mode(0o755)).unwrap();

        let run_case = |tag: &str| {
            let _ = std::fs::remove_file(&log);
            let _ = std::fs::remove_file(&captured);
            let path = format!("{}:{}", bin.display(), std::env::var("PATH").unwrap_or_default());
            let out = std::process::Command::new("bash")
                .args(["-euo", "pipefail", "-c", run])
                .current_dir(dir.path())
                .env("PATH", path)
                .env("GH_TOKEN", "dummy")
                .env("TAG", tag)
                .output()
                .expect("run attach step");
            assert!(
                out.status.success(),
                "attach step failed: {}",
                String::from_utf8_lossy(&out.stderr)
            );
            (
                std::fs::read_to_string(&log).unwrap_or_default(),
                std::fs::read_to_string(&captured).ok(),
            )
        };

        std::fs::write(
            dir.path().join("CHANGELOG.md"),
            "# Changelog\n\n## [0.7.0] — 2026-12-04\n\n- Added multi-root ingest.\n- Unified defect voice.\n\n## [0.6.0] — 2026-11-01\n\n- Older entry.\n",
        )
        .unwrap();
        let (calls, notes) = run_case("v0.7.0");
        assert!(calls.contains("--notes-file"), "expected --notes-file in: {calls}");
        assert!(!calls.contains("--generate-notes"), "unexpected --generate-notes in: {calls}");
        let notes = notes.expect("captured notes file");
        assert!(notes.contains("Added multi-root ingest."), "{notes}");
        assert!(notes.contains("Unified defect voice."), "{notes}");
        assert!(!notes.contains("Older entry."), "leaked previous release section: {notes}");

        // Missing section falls back to --generate-notes.
        let (calls, notes) = run_case("v0.9.0");
        assert!(calls.contains("--generate-notes"), "expected fallback --generate-notes in: {calls}");
        assert!(notes.is_none(), "should not pass --notes-file when section is missing");
    }
}
