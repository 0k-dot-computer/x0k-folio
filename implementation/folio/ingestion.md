# Document ingestion without a substrate

```turtle folio:document
implementation:folio\/ingestion a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A standalone ingestion engine with host-supplied document projection, named backend ports, and per-source durable recovery." ;
    x0k:concerns "folio", "backends", "fact-plane", "entry-spine", "fan-out", "delivery" ;
    x0k:cites implementation:ontology\/concept-region,
        implementation:entry-spine\/spine,
        architecture:state-representation,
        architecture:applications-are-tenants ;
    x0k:implements design:publish-a-region-as-a-repository ;
    x0k:motivatedBy architecture:folio-backends,
        intent:c5ccd003-77d6-4b0d-8824-649f6221c259 ;
    folio:tangleCrate "crates/x0k-folio-ingest" ;
    folio:tangleRoot "src/backend.rs" .
```

This package is standalone document tooling. It owns filesystem checkpoint
I/O and coordinates database adapters; requiring a cell or an x0k process
would prevent the standalone tool from starting. The host supplies source
discovery, parsing and projection, runtime configuration, and backend
instances. The package holds no registry, profile, spine or activity sink.

The folio ingester folds a document into facts once, then delivers them to
a named list of backends. It records each backend's applied revision and
the facts an interrupted write might have delivered. It persists that
record before calling a sink and keeps deletions pending until every known
backend acknowledges them. One backend's error leaves the others'
acknowledgements intact. Each sink owns one worker. The coordinator snapshots
worker handles under the registry lock, releases it, and submits all ready sinks
before waiting on a shared completion deadline — or, for a closed collection,
on quiescence.

## The grace is for a live delivery, and a batch is not one

A delivery grace answers a question a watcher has to answer: a sink that has
not replied might be slow or might be gone, and a watcher cannot stall its
loop on the difference. So it waits a bounded time, calls the source pending,
and replays it next pass.

Ingesting a directory that is sitting still is not that question, and giving
it that answer does real damage. The grace is a **cap**, not a floor, and once
a source crosses it the run does not degrade gracefully — it collapses. A
worker runs one operation at a time, so the abandoned write keeps the slot,
and a later submission waits for it only up to its own deadline. Under a
grace the writes outlast, each source abandons its write and the next is
refused when its wait runs out, with `backend still busy; source remains
pending`, and a fifteen-document ingest ends with all sixteen sources
pending, `acknowledged_sources: 0`, an empty database and exit 1. Measured
here: fifteen typed ADRs, 61 seconds, nothing committed. Nor is it a
threshold a slower machine merely reaches later — the same collection
committed in 7 seconds on a quiet machine and collapsed under load, so which
answer you get is a coin toss.

So a `grace` of `None` means *wait for the backend to finish*, and the batch
verbs take it. Nothing is being raced: the directory is not changing, there is
no loop to keep moving, and a write that takes a minute is a slow ingest
rather than a lost one. `Some(duration)` keeps the watcher's bounded wait
exactly as it was.

Which caller takes which follows from the same question. The query CLI's
`ingest` and `rebuild` read a closed local collection and wait for
quiescence unless told otherwise; its `watch`, and a daemon's watcher, keep
a bound, because a loop that serves edits as they happen has to keep moving.

The policy is the backend's, so it holds on every path to the sink, not only
the fan-out's. `replace_document`, `replace_document_with_prior` and
`retract_document` call a backend's sink directly, and so does anyone holding
`Backend::sink`. Under quiescence those calls wait for the store too. Under a
bound they wait up to the thirty seconds every grace is capped at, rather than
the fan-out's own shorter grace: the fan-out can give up early because its
journal replays the source on the next pass, and a direct call keeps no
journal, so a write it abandoned would simply be a write that failed. Thirty
seconds is as long as any live caller is allowed to wait, and no longer.

The carried example is the ADR itself. When
`corpora/x0k/decisions/architecture/delivery/folio-backends.md` is saved, the fold
yields seven envelope facts on `x0k:architecture/folio-backends` — status,
type, body format, two concerns, two `motivated_by` edges — every one
caused by `file-content:<blake3 of the file>`. With two backends attached,
say the spine and an in-memory mirror, exactly those seven facts reach
each of them, in one `replace` call each, and the state file afterwards
says the document's hash is acknowledged by `x0k` and by `mirror`. Delete
the file and each backend receives one `retract` of those seven. The
number of documents in the corpus never appears in that account, which is
the cost law the last section pins.

## The port is three small traits

A backend is whatever implements `FactSink`; it may also listen
(`Notifier`) and answer (`QueryEngine`). Three traits rather than one
because an archival mirror should not have to stub a query language, and a
search index should not have to accept facts. The sink is the required
half, and it carries the one contract the core relies on: a batch replayed
into a sink that already applied it is a no-op — idempotency is the sink's,
not the core's:

<a name="chunk-fact-sink"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#fact-sink`</sub>

```rust {#fact-sink}
use std::collections::{BTreeMap, BTreeSet, HashSet};

use anyhow::Result;
use tracing::{info, warn};
use x0k_fact_projection::payload::canonical_value_bytes;
use x0k_fact_projection::{FactEntry, FactValue};

use crate::events::{PathChangeEvent, ScanState};

/// Where a document's facts land. A sink owns its own idempotency —
/// replaying an applied batch is a no-op — and says whether it keeps
/// superseded facts (`folio-backends` §2, §5).
pub trait FactSink: Send {
    /// Durable store identity, checked before reusing acknowledgements.
    /// None is the compatibility contract for sinks without replaceable storage.
    fn incarnation(&mut self) -> Result<Option<String>> { Ok(None) }

    /// Replace a source contribution. Shared-support sinks override this
    /// boundary; the compatibility default retains entity-region semantics.
    fn replace_source(&mut self, source_key: &str, batches: &FactBatches,
        possible_prior: &[FactEntry], cause: &str) -> Result<usize> {
        let _ = source_key;
        let mut count = 0;
        let mut failure = None;
        for (entity, facts) in batches {
            match self.replace(entity, facts, cause) {
                Ok(n) => count += n,
                Err(error) => failure = Some(error),
            }
        }
        let dropped = dropped_cells(possible_prior.to_vec(), batches);
        if !dropped.is_empty() {
            match self.retract(&dropped, cause) {
                Ok(n) => count += n,
                Err(error) => failure = Some(error),
            }
        }
        if let Some(error) = failure { return Err(error); }
        Ok(count)
    }

    /// Replace `entity`'s whole fact region with `facts`, every one caused
    /// by `cause`. Returns how many facts the sink applied.
    fn replace(&mut self, entity: &str, facts: &[FactEntry], cause: &str) -> Result<usize>;
    /// Retract `facts` as previously asserted, the removal caused by `cause`.
    fn retract(&mut self, facts: &[FactEntry], cause: &str) -> Result<usize>;
    /// Whether superseded and retracted facts stay readable in this sink.
    fn retains_history(&self) -> bool;
    /// The current-view facts this sink holds under `cause` — `None` when
    /// the sink keeps no readable view at all (a write-only mirror).
    fn facts_caused_by(&self, cause: &str) -> Result<Option<Vec<FactEntry>>> {
        let _ = cause;
        Ok(None)
    }
}
```

`facts_caused_by` is the one method the ADR's port did not name, and it is
there for the re-ingest diff. The core's durable state is a record of
hashes, not of facts, so when a document changes the core has no copy of
what the previous content projected; it asks a sink that holds a view. The
spine answers from its cause index. A sink that keeps no view says so with
the default and the core moves on to the next.

A notifier hears what the *watch* half of the core sees: a document
changed or vanished, or a whole-tree scan finished with a tree hash. Both
events already exist as the scanner's own types, so the trait names them
rather than re-coining them; every method defaults to silence so a
notifier implements only the events it has a world for:

<a name="chunk-notifier"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#notifier`</sub>

```rust {#notifier}
/// A world outside the fact plane that wants to hear the core's change
/// events — a timeline, a search index, a webhook.
pub trait Notifier: Send {
    /// One folio document was written or removed under a watched root.
    fn document_changed(&mut self, event: &PathChangeEvent) {
        let _ = event;
    }
    /// A full scan of the tree finished; `scan` carries its content hash.
    fn scan_completed(&mut self, scan: &ScanState) {
        let _ = scan;
    }
}
```

A query engine answers in a language it names, over what its own sink
holds. It is declared here so a backend can carry one and a face can ask
"what can I ask, and of whom"; no backend in the tree implements it yet —
the spine's view surface and a Datalog store are both future engines, and
the port does not guess at their result shapes beyond a row of named
values:

<a name="chunk-query-engine"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#query-engine`</sub>

```rust {#query-engine}
/// One answer row: variable name → bound value.
pub type QueryRow = BTreeMap<String, FactValue>;

/// Answers queries in the language the backend names (`datalog`,
/// `spine-view`, `search`) over the facts its own sink holds.
pub trait QueryEngine: Send {
    fn language(&self) -> &str;
    fn query(&self, text: &str) -> Result<Vec<QueryRow>>;
}
```

A synchronous sink owns a dedicated thread; an async sink owns a Tokio actor.
Both admit one operation at a time. Awaited delivery receives its answer on
a one-shot channel, so it does not spend a blocking-pool worker waiting for
another worker. Checkpoint file I/O runs on blocking workers, with the
possible-effect record durable before any source operation is submitted.
The synchronous compatibility face refuses async sinks before submission.

A backend is the named bundle of the three. The name is what the state
file acknowledges against and what every fan-out event carries, so two
backends in one list may not share one:

<a name="chunk-backend"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#backend`</sub>

```rust {#backend}
/// Explicit async source sink; synchronous callers never drive its effects.
pub type SinkFuture<'a,T> = std::pin::Pin<Box<dyn std::future::Future<Output=Result<T>>+Send+'a>>;
pub trait AsyncFactSink: Send {
    fn incarnation(&mut self)->SinkFuture<'_,Option<String>>;
    fn replace_source<'a>(&'a mut self,source:&'a str,batches:&'a FactBatches,
        prior:&'a [FactEntry],cause:&'a str)->SinkFuture<'a,usize>;
    fn facts_caused_by<'a>(&'a mut self,cause:&'a str)->SinkFuture<'a,Option<Vec<FactEntry>>>;
    fn retains_history(&self)->bool;
}

/// A named backend: a required sink and its optional listener and engine.
pub struct Backend {
    pub name: String,
    pub(crate) worker: crate::delivery::Worker,
    /// How long the fan-out waits for this backend, or `None` to wait for it
    /// to finish. See "The grace is for a live delivery, and a batch is not
    /// one" above.
    pub(crate) grace: Option<std::time::Duration>,
    sink: Box<dyn FactSink>,
    pub notifier: Option<Box<dyn Notifier>>,
    pub query: Option<Box<dyn QueryEngine>>,
}

impl Backend {
    pub fn new(name: impl Into<String>, sink: impl FactSink + 'static) -> Self {
        let worker = crate::delivery::Worker::new(Box::new(sink));
        Self { name: name.into(), sink: Box::new(worker.clone()), worker,
            grace: Some(std::time::Duration::from_millis(250)), notifier: None, query: None }
    }
    pub fn new_async(name:impl Into<String>,sink:impl AsyncFactSink+'static)->Self {
        let worker=crate::delivery::Worker::new_async(Box::new(sink));
        Self {name:name.into(),sink:Box::new(worker.clone()),worker,
            grace:Some(std::time::Duration::from_millis(250)),notifier:None,query:None}
    }
    /// Access the worker-backed sink without replacing its delivery identity.
    pub fn sink(&self) -> &dyn FactSink { self.sink.as_ref() }
    pub fn sink_mut(&mut self) -> &mut dyn FactSink { self.sink.as_mut() }
    /// Overall completion grace after fan-out admission, capped at 30 seconds.
    /// Late success remains unacknowledged and is safely replayed. The
    /// live-delivery answer: a watcher cannot stall its loop on the difference
    /// between a slow sink and an absent one. A direct sink call, which has
    /// no journal to replay from, waits the 30-second cap itself.
    pub fn with_delivery_grace(mut self, grace: std::time::Duration) -> Self {
        self.grace = Some(grace.min(crate::delivery::GRACE_CEILING));
        self.settling(Some(crate::delivery::GRACE_CEILING))
    }
    /// Wait for this backend to finish rather than for a clock — the answer
    /// for a closed collection, where nothing is racing the write and
    /// abandoning one leaves the worker busy, so a later source waits on it
    /// and is refused when its own bounded wait runs out first.
    /// The fan-out and every direct sink call both wait.
    pub fn waiting_for_quiescence(mut self) -> Self {
        self.grace = None;
        self.settling(None)
    }
    fn settling(mut self, settle: Option<std::time::Duration>) -> Self {
        self.worker.set_settle(settle);
        self.sink = Box::new(self.worker.clone());
        self
    }
    /// Either policy as one option, for a caller whose verb decides which:
    /// a bounded wait, or `None` for quiescence.
    pub fn grace_policy(self, grace: Option<std::time::Duration>) -> Self {
        match grace {
            Some(grace) => self.with_delivery_grace(grace),
            None => self.waiting_for_quiescence(),
        }
    }
    pub fn with_notifier(mut self, notifier: impl Notifier + 'static) -> Self {
        self.notifier = Some(Box::new(notifier));
        self
    }
    pub fn with_query(mut self, query: impl QueryEngine + 'static) -> Self {
        self.query = Some(Box::new(query));
        self
    }
}

/// The names of `backends`, in list order.
pub fn backend_names(backends: &[Backend]) -> BTreeSet<String> {
    backends.iter().map(|backend| backend.name.clone()).collect()
}
```

## Every sink receives every batch, computed once

The fold produces, for one document, a list of `(entity, facts)` batches:
the document's own region first, then one region per inline entity found
in its body. The fan-out takes that list as given — it never folds, and it
never asks a backend to. What it computes once, before any sink is
touched, is the **diff**: the cells the previous content projected that
the new content no longer asserts. A cell is `(entity, predicate,
canonical value bytes)`, the same identity the spine's coordinate scheme
uses, so the retraction names exactly the facts a reader would otherwise
still see:

<a name="chunk-fact-batches-and-cells"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#fact-batches-and-cells`</sub>

```rust {#fact-batches-and-cells}
/// One document's fold: the document's own region, then one region per
/// inline entity its body declares.
pub type FactBatches = Vec<(String, Vec<FactEntry>)>;

/// The fold-cell identity of a fact — `(entity, predicate, canonical
/// value bytes)` — shared with the spine coordinate scheme.
pub fn fact_cell_key(fact: &FactEntry) -> (String, String, Vec<u8>) {
    (fact.entity.clone(), fact.predicate.clone(), canonical_value_bytes(&fact.value))
}

/// The facts of `batches` the prior projection asserted and the new one
/// does not: what every sink must retract.
fn dropped_cells(prior: Vec<FactEntry>, batches: &FactBatches) -> Vec<FactEntry> {
    let kept: HashSet<(String, String, Vec<u8>)> =
        batches.iter().flat_map(|(_, facts)| facts.iter().map(fact_cell_key)).collect();
    prior.into_iter().filter(|fact| !kept.contains(&fact_cell_key(fact))).collect()
}
```

The ingester owns the previous projection for each backend in durable
state. If the mirror misses an edit removing an inline entity, the entity
remains in its pending record until retraction succeeds. A newer spine view
cannot erase this obligation. A deletion has no new facts.

The compatibility helper below accepts only a cause and cannot provide
restart recovery. The ingester uses the explicit-prior replacement with
its own persisted facts. Source ownership remains entity-wide; independent
support from multiple documents requires a separate contribution model.
A hash-only checkpoint whose failed backend already lost an older revision
cannot reconstruct that backend's vanished facts. Such pre-upgrade stores
need a clean rebuild. An enabled backend absent from a legacy acknowledgement
set is refused with that instruction, since a new empty backend cannot be
distinguished from an old backend whose previous revision was lost. A malformed or unreadable checkpoint fails
before writes rather than being treated as an empty journal.

Recovery work scales with the union of facts from unacknowledged attempts,
which can grow across repeated failed edits. Healthy delivery still scales
with the changed document's footprint. Checkpoints are stored per source:
a delivery writes only that source's pending contribution. A cold scan
writes bytes proportional to its contributions, with two durable writes
per source. Loading all checkpoints still reads the whole index, including
on each watcher event. Tombstones remain while the legacy snapshot exists;
neither read scaling nor tombstone compaction is solved here.

<a name="chunk-prior-projection"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#prior-projection`</sub>

```rust {#prior-projection}
/// What the document's previous content projected, from the first sink
/// that holds a view. Empty when no sink does, or the read fails — then
/// nothing is retracted, and the region barrier is the only pruning.
fn prior_projection(backends: &[Backend], cause: &str) -> Vec<FactEntry> {
    for backend in backends {
        match backend.sink.facts_caused_by(cause) {
            Ok(Some(facts)) => return facts,
            Ok(None) => continue,
            Err(error) => {
                warn!(backend = %backend.name, error = %error, "folio.backend.prior_read_failed");
                return Vec::new();
            }
        }
    }
    Vec::new()
}
```

What one fan-out did is reported back as counts and names, because the
caller has two uses for it: the state file wants to know which backends
acknowledged the document, and the cost law wants to know how much work
was handed out. `facts` and `sink_calls` sum over backends — the very
quantities the law bounds:

<a name="chunk-fan-out-record"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#fan-out-record`</sub>

```rust {#fan-out-record}
/// What one document's fan-out did, summed over the backends it reached.
#[derive(Debug, Clone, Default, PartialEq)]
pub struct FanOut {
    /// Backends whose every call succeeded — including those already
    /// acknowledged before this fan-out and therefore skipped.
    pub acked: BTreeSet<String>,
    /// Facts handed to sinks, replace and retract calls together.
    pub facts: usize,
    /// `replace` and `retract` calls made.
    pub sink_calls: usize,
    /// The diff, computed once and retracted from every reached sink.
    pub retracted: Vec<FactEntry>,
}
```

Replacing a document is then a loop with no cross-backend state in it.
`already` names the backends that acknowledged this exact content on an
earlier pass — a backend added after the corpus existed, or one that was
down, is reconciled by being the only one *not* in that set. A backend
that fails any call is left unacknowledged and its siblings proceed; the
next reconcile offers it the document again. Every backend's outcome is a
structured event, so the timeline can answer "what did the mirror receive
last night" without a code read:

<a name="chunk-replace-document"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#replace-document` · assembles [deliver-one-backend](#chunk-deliver-one-backend)</sub>

```rust {#replace-document}
/// Hand one document's fold to every backend not in `already`, retracting
/// what its previous content (under `prior_cause`) projected and the new
/// content does not. Sinks are independent: one failing leaves the
/// others' acknowledgement intact.
pub fn replace_document(
    backends: &mut [Backend],
    already: &BTreeSet<String>,
    batches: &FactBatches,
    prior_cause: Option<&str>,
    cause: &str,
) -> FanOut {
    let prior = prior_cause.map(|c| prior_projection(backends, c)).unwrap_or_default();
    replace_document_with_prior(backends, already, batches, prior, cause)
}

/// Deliver against a caller-owned durable projection; reads no sink.
pub fn replace_document_with_prior(
    backends: &mut [Backend],
    already: &BTreeSet<String>,
    batches: &FactBatches,
    prior: Vec<FactEntry>,
    cause: &str,
) -> FanOut {
    let retracted = dropped_cells(prior, batches);
    let mut out = FanOut { acked: already.clone(), retracted, ..FanOut::default() };
    for backend in backends.iter_mut().filter(|b| !already.contains(&b.name)) {
        <<deliver-one-backend>>
    }
    out
}
```

Delivery to one backend is the batches in order, then the diff. The
counts are taken from what the sink reports it applied, so a sink that
dedups within a batch counts what it kept:

<a name="chunk-deliver-one-backend"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#deliver-one-backend`</sub>

```rust {#deliver-one-backend}
let mut facts = 0usize;
let mut ok = true;
for (entity, entity_facts) in batches {
    out.sink_calls += 1;
    match backend.sink.replace(entity, entity_facts, cause) {
        Ok(applied) => facts += applied,
        Err(error) => {
            warn!(backend = %backend.name, entity = %entity, error = %error, "folio.backend.replace_failed");
            ok = false;
        }
    }
}
if !out.retracted.is_empty() {
    out.sink_calls += 1;
    match backend.sink.retract(&out.retracted, cause) {
        Ok(applied) => facts += applied,
        Err(error) => {
            warn!(backend = %backend.name, error = %error, "folio.backend.retract_failed");
            ok = false;
        }
    }
}
out.facts += facts;
info!(backend = %backend.name, facts, batches = batches.len(), retracted = out.retracted.len(), ok, "folio.backend.replace");
if ok {
    out.acked.insert(backend.name.clone());
}
```

A deleted document — or one that stopped being a folio — is the diff with
nothing on the new side: everything the last content projected is
retracted from every backend, caused by the deletion. There is no
reason to discard failed acknowledgements. The ingester retains the deletion
record and uses explicit-prior replacement with an empty batch. This
compatibility helper remains for callers owning their recovery:

<a name="chunk-retract-document"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#retract-document`</sub>

```rust {#retract-document}
/// Retract from every backend everything the document's last content
/// (under `prior_cause`) projected; `cause` names the deletion.
pub fn retract_document(backends: &mut [Backend], prior_cause: &str, cause: &str) -> FanOut {
    let retracted = prior_projection(backends, prior_cause);
    let mut out = FanOut { retracted, ..FanOut::default() };
    if out.retracted.is_empty() {
        return out;
    }
    for backend in backends.iter_mut() {
        out.sink_calls += 1;
        match backend.sink.retract(&out.retracted, cause) {
            Ok(applied) => {
                out.facts += applied;
                out.acked.insert(backend.name.clone());
            }
            Err(error) => warn!(backend = %backend.name, error = %error, "folio.backend.retract_failed"),
        }
        info!(backend = %backend.name, facts = out.retracted.len(), "folio.backend.retract");
    }
    out
}
```


## Durable state belongs to one source

A mirror's missed deletion must survive even when no file remains to
trigger another event. Each source therefore owns one durable checkpoint
beside the legacy state path, in a directory whose name ends in
".sources". Its filename is the digest of its exact source path; its
contents repeat that path so a mismatched key is rejected before writing.
The record carries either both file metadata and recovery state, or
neither: the latter is a deletion tombstone.

The source records overlay an existing aggregate snapshot. We leave that
snapshot unchanged during migration. A tombstone must remain on disk to
prevent an older snapshot from resurrecting its file. Incomplete temporary
files are ignored; malformed completed records stop ingestion.

<a name="chunk-source-checkpoint"></a><sub>[`src/checkpoint.rs`](../../crates/x0k-folio-ingest/src/checkpoint.rs) · `#source-checkpoint` · assembles [source-checkpoint-record](#chunk-source-checkpoint-record) · [source-checkpoint-paths](#chunk-source-checkpoint-paths) · [validate-source-checkpoint](#chunk-validate-source-checkpoint) · [load-source-checkpoints](#chunk-load-source-checkpoints) · [ensure-checkpoint-directory](#chunk-ensure-checkpoint-directory) · [write-checkpoint-atomically](#chunk-write-checkpoint-atomically) · [write-source-checkpoint](#chunk-write-source-checkpoint)</sub>

```rust {#source-checkpoint file="src/checkpoint.rs"}
use std::path::{Path, PathBuf};
use anyhow::{Context, Result};
use crate::lifecycle::{IngesterState, IngestedFile, RecoveryRecord};

<<source-checkpoint-record>>
<<source-checkpoint-paths>>
<<validate-source-checkpoint>>
<<load-source-checkpoints>>
<<ensure-checkpoint-directory>>
<<write-checkpoint-atomically>>
<<write-source-checkpoint>>
```

The version belongs to the storage envelope. Fact payloads inside the
recovery record retain their own versioned encoding.

<a name="chunk-source-checkpoint-record"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#source-checkpoint-record`</sub>

```rust {#source-checkpoint-record}
#[derive(serde::Serialize, serde::Deserialize)]
struct SourceCheckpoint {
    version: u32,
    path: String,
    file: Option<IngestedFile>,
    recovery: Option<RecoveryRecord>,
}
```

The hash bounds filename length without normalizing two distinct source
paths into the same key. The stored path is checked whenever a completed
record is read, including before an existing file is replaced.

<a name="chunk-source-checkpoint-paths"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#source-checkpoint-paths`</sub>

```rust {#source-checkpoint-paths}
pub fn source_directory(state_path: &Path) -> PathBuf {
    let mut name = state_path.as_os_str().to_os_string();
    name.push(".sources");
    PathBuf::from(name)
}

fn source_name(path: &str) -> String {
    format!("{}.json", blake3::hash(path.as_bytes()).to_hex())
}

fn read_source(path: &Path) -> Result<SourceCheckpoint> {
    let record: SourceCheckpoint = serde_json::from_slice(&std::fs::read(path)?)
        .with_context(|| format!("decode source checkpoint {}", path.display()))?;
    validate_source(path, &record)?;
    Ok(record)
}
```

A digest collision or misplaced record must never authorize overwriting a
different source. Both the filename and the requested source path are
checked, and an unsupported storage version is an error.

<a name="chunk-validate-source-checkpoint"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#validate-source-checkpoint`</sub>

```rust {#validate-source-checkpoint}
fn validate_source(path: &Path, record: &SourceCheckpoint) -> Result<()> {
    anyhow::ensure!(record.version == 1, "unsupported source checkpoint version");
    anyhow::ensure!(
        path.file_name().and_then(|s| s.to_str()) == Some(source_name(&record.path).as_str()),
        "source checkpoint filename does not match its source: {}", path.display()
    );
    anyhow::ensure!(
        record.file.is_some() == record.recovery.is_some(),
        "source checkpoint has incomplete recovery state: {}", path.display()
    );
    Ok(())
}
```

Startup first reads the legacy snapshot, if present, then applies each
completed source record. This is a linear read of stored state; source
writes do not serialize that aggregate again.

<a name="chunk-load-source-checkpoints"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#load-source-checkpoints`</sub>

```rust {#load-source-checkpoints}
pub fn load_state(state_path: &Path) -> Result<IngesterState> {
    let mut state = match std::fs::read(state_path) {
        Ok(bytes) => serde_json::from_slice(&bytes).context("decode ingester checkpoint")?,
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => IngesterState::default(),
        Err(error) => return Err(error).context("read ingester checkpoint"),
    };
    let directory = source_directory(state_path);
    let entries = match std::fs::read_dir(&directory) {
        Ok(entries) => entries,
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => return Ok(state),
        Err(error) => return Err(error).context("read source checkpoint directory"),
    };
    for entry in entries {
        let path = entry?.path();
        if path.extension().and_then(|s| s.to_str()) != Some("json") { continue; }
        let record = read_source(&path)?;
        match (record.file, record.recovery) {
            (Some(file), Some(recovery)) => {
                state.files.insert(record.path.clone(), file);
                state.recovery.insert(record.path, recovery);
            }
            (None, None) => {
                state.files.remove(&record.path);
                state.recovery.remove(&record.path);
            }
            _ => unreachable!("validated source checkpoint shape"),
        }
    }
    Ok(state)
}
```

The first checkpoint also creates a directory. Syncing its contents does
not make its parent's new directory entry durable, so each newly created
directory syncs its parent before the first source write.

<a name="chunk-ensure-checkpoint-directory"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#ensure-checkpoint-directory`</sub>

```rust {#ensure-checkpoint-directory}
fn ensure_directory(path: &Path) -> Result<()> {
    if path.is_dir() { return Ok(()); }
    let parent = path.parent().filter(|p| !p.as_os_str().is_empty()).unwrap_or(Path::new("."));
    ensure_directory(parent)?;
    match std::fs::create_dir(path) {
        Ok(()) => {}
        Err(error) if error.kind() == std::io::ErrorKind::AlreadyExists && path.is_dir() => {}
        Err(error) => return Err(error).context("create checkpoint directory"),
    }
    std::fs::File::open(parent)?.sync_all().context("sync checkpoint directory parent")
}
```

A completed record appears only after the temporary file is synced and
renamed. Syncing the containing directory makes that replacement durable.
The ingester owns the directory exclusively; this is not a multi-process
locking protocol.

<a name="chunk-write-checkpoint-atomically"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#write-checkpoint-atomically`</sub>

```rust {#write-checkpoint-atomically}
pub fn atomic_write(path: &Path, bytes: &[u8]) -> Result<()> {
    use std::io::Write;
    let directory = path.parent().filter(|p| !p.as_os_str().is_empty()).unwrap_or(Path::new("."));
    ensure_directory(directory)?;
    let temporary = path.with_extension("tmp");
    let mut file = std::fs::File::create(&temporary).context("create checkpoint temporary")?;
    file.write_all(bytes).context("write checkpoint temporary")?;
    file.sync_all().context("sync checkpoint temporary")?;
    std::fs::rename(&temporary, path).context("replace checkpoint")?;
    std::fs::File::open(directory)?.sync_all().context("sync checkpoint directory")
}
```

Before effects, the record contains all possible writes. After effects, it
contains either the narrower acknowledged projection or the still-pending
obligation. The same operation stores a tombstone when deletion finishes.

<a name="chunk-write-source-checkpoint"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#write-source-checkpoint`</sub>

```rust {#write-source-checkpoint}
pub fn write_source_state(state_path: &Path, key: &str, state: &IngesterState) -> Result<()> {
    let path = source_directory(state_path).join(source_name(key));
    match std::fs::symlink_metadata(&path) {
        Ok(_) => {
            let prior = read_source(&path)?;
            anyhow::ensure!(prior.path == key, "source checkpoint digest collision");
        }
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => {}
        Err(error) => return Err(error).context("inspect source checkpoint"),
    }
    let record = SourceCheckpoint {
        version: 1,
        path: key.to_string(),
        file: state.files.get(key).cloned(),
        recovery: state.recovery.get(key).cloned(),
    };
    validate_source(&path, &record)?;
    atomic_write(&path, &serde_json::to_vec(&record)?)
}
```

## A sink that is only a `Vec`

The smallest legitimate backend holds the current view in memory and
nothing else: a mirror, an archival tap, a test's witness. It is a
`FactSink` in eleven lines of logic and it holds a view, so it can answer
`facts_caused_by` too. The handle is shared so the process that built the
backend list can still read what the mirror received after the list has
taken ownership of the sink. Both methods report the batch they accepted,
not the cells they changed — a retraction of a cell the region replacement
already removed is applied, idempotently, and counts as applied:

<a name="chunk-memory-sink"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#memory-sink`</sub>

```rust {#memory-sink}
/// A current-view sink over a `Vec<FactEntry>`: the smallest backend, and
/// the witness the tests below read.
#[derive(Debug, Clone, Default)]
pub struct MemorySink(std::sync::Arc<std::sync::Mutex<Vec<FactEntry>>>);

impl MemorySink {
    /// The current view — replaced regions and retracted cells applied.
    pub fn facts(&self) -> Vec<FactEntry> {
        self.0.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).clone()
    }
}

impl FactSink for MemorySink {
    fn replace(&mut self, entity: &str, facts: &[FactEntry], _cause: &str) -> Result<usize> {
        let mut view = self.0.lock().unwrap_or_else(|poisoned| poisoned.into_inner());
        view.retain(|fact| fact.entity != entity);
        view.extend(facts.iter().cloned());
        Ok(facts.len())
    }
    fn retract(&mut self, facts: &[FactEntry], _cause: &str) -> Result<usize> {
        let gone: HashSet<_> = facts.iter().map(fact_cell_key).collect();
        let mut view = self.0.lock().unwrap_or_else(|poisoned| poisoned.into_inner());
        view.retain(|fact| !gone.contains(&fact_cell_key(fact)));
        Ok(facts.len())
    }
    fn retains_history(&self) -> bool {
        false
    }
    fn facts_caused_by(&self, cause: &str) -> Result<Option<Vec<FactEntry>>> {
        Ok(Some(self.facts().into_iter().filter(|f| f.cause.as_deref() == Some(cause)).collect()))
    }
}
```


## Package and host contract

The package has no parser dependency. It reuses the shared typed facts and
requires the caller to distinguish non-documents from invalid documents.
An invalid document keeps its last-good view and reports an error; this is
not a claim of fresh results or a complete freshness/status interface.

<a name="chunk-ingest-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-folio-ingest/Cargo.toml) · `#ingest-manifest`</sub>

```toml {#ingest-manifest file="Cargo.toml"}
[package]
name = "x0k-folio-ingest"
version = "0.3.1"
edition = { workspace = true }
license = "MIT"
description = "Keeps one or more fact stores in step with a directory of documents: the host projects each changed document into facts, this crate delivers them to every attached store, and an on-disk checkpoint records what each store acknowledged, so a failed or interrupted write is replayed rather than lost."
rust-version = { workspace = true }
repository = "https://github.com/0k-dot-computer/x0k-folio"
readme = "../../README.md"
keywords = ["literate-programming", "tangle", "markdown", "documentation"]

[dependencies]
x0k-fact-projection = { path = "../x0k-fact-projection", version = "0.3.1" }
anyhow = "1"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
blake3 = "1"
tracing = "0.1"
tokio = { version = "1", features = ["rt", "time", "sync", "macros"] }

[dev-dependencies]
tempfile = "3"
```

The host and standalone executable use the same library modules.

<a name="chunk-ingest-modules"></a><sub>[`src/lib.rs`](../../crates/x0k-folio-ingest/src/lib.rs) · `#ingest-modules`</sub>

```rust {#ingest-modules file="src/lib.rs"}
pub mod backend;
mod delivery;
pub mod events;
pub mod lifecycle;
#[doc(hidden)]
pub mod checkpoint;
```

Change notifications and scan summaries are plain data shared with host notifiers.

<a name="chunk-ingestion-events"></a><sub>[`src/events.rs`](../../crates/x0k-folio-ingest/src/events.rs) · `#ingestion-events`</sub>

```rust {#ingestion-events file="src/events.rs"}
use std::path::PathBuf;

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum PathChangeEvent {
    /// `path` still exists and parsed as a folio document.
    Upserted(PathBuf),
    /// `path` no longer exists on disk.
    Removed(PathBuf),
}

/// Per-run summary written to `state_path` and embedded in the milestone row.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub struct ScanState {
    pub scan_root: String,
    pub tree_content_hash: String,
    pub file_count: usize,
    pub started_at_us: u64,
    pub finished_at_us: u64,
}
```

## One lifecycle, supplied by the host

Filesystem paths and shared fact values are the only data crossing the host boundary.

<a name="chunk-lifecycle-imports"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#lifecycle-imports`</sub>

```rust {#lifecycle-imports file="src/lifecycle.rs"}
use std::collections::{BTreeMap, BTreeSet, HashSet};
use std::path::{Path, PathBuf};
use std::sync::Mutex;
use std::time::Duration;
use anyhow::Result;
use tracing::{info, trace, warn};
use x0k_fact_projection::{FactEntry};
use x0k_fact_projection::payload::{file_content_cause, file_deleted_cause, FactPayload};
use crate::backend::{self, Backend, FactBatches, backend_names};
use crate::checkpoint::write_source_state;

async fn load_state(path:&Path)->Result<IngesterState> {
    let path=path.to_path_buf();
    tokio::task::spawn_blocking(move || crate::checkpoint::load_state(&path)).await?
}
async fn persist_source(path:&Path,key:&str,state:&IngesterState)->Result<()> {
    let mut snapshot=IngesterState::default();
    if let Some(file)=state.files.get(key) {snapshot.files.insert(key.into(),file.clone());}
    if let Some(recovery)=state.recovery.get(key) {snapshot.recovery.insert(key.into(),recovery.clone());}
    let path=path.to_path_buf();let key=key.to_string();
    tokio::task::spawn_blocking(move || write_source_state(&path,&key,&snapshot)).await?
}
```

Discovery and projection remain explicit host policies; the engine retains their distinction between a non-document and a rejected document.

<a name="chunk-source-contract"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#source-contract`</sub>

```rust {#source-contract file="src/lifecycle.rs"}
/// The host's complete fact projection for one source revision.
#[derive(Debug, Clone)]
pub struct DocumentProjection {
    pub uri: String,
    pub content_hash: String,
    pub batches: FactBatches,
}

/// None means a non-document; Err preserves its last-good projection.
/// Discovery must cover the complete source set owned by this checkpoint.
pub trait DocumentSource: Send + Sync {
    /// Read a discovered source; virtual sources may override filesystem I/O.
    fn read(&self, path: &Path) -> Result<Vec<u8>> { Ok(std::fs::read(path)?) }

    /// Include prepared vocabulary dependencies when they affect projection.
    fn revision_hash(&self, bytes: &[u8]) -> String {
        blake3::hash(bytes).to_hex().to_string()
    }

    fn discover(&self, root: &Path) -> Result<Vec<PathBuf>>;
    fn accepts(&self, path: &Path) -> bool;
    fn project(&self, path: &Path, bytes: &[u8], hash: &str) -> Result<Option<DocumentProjection>>;
    fn pause_after_write(&mut self, _facts: usize) -> Option<Duration> { None }
}

fn validate_backend_names(backends: &[Backend]) -> Result<()> {
    let mut seen = BTreeSet::new();
    for backend in backends {
        anyhow::ensure!(!backend.name.trim().is_empty(), "backend name must not be empty");
        anyhow::ensure!(seen.insert(&backend.name), "duplicate backend name: {}", backend.name);
    }
    Ok(())
}

fn lock_backends(backends: &Mutex<Vec<Backend>>) -> std::sync::MutexGuard<'_, Vec<Backend>> {
    backends.lock().unwrap_or_else(|poisoned| poisoned.into_inner())
}
```

The state representation preserves existing checkpoints, including the legacy spine acknowledgement spelling. That spelling carries no substrate dependency.

<a name="chunk-checkpoint-state"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#checkpoint-state`</sub>

```rust {#checkpoint-state file="src/lifecycle.rs"}
/// Per-file record persisted in its source checkpoint. `content_hash` is the blake3
/// of the file bytes; a matching hash acknowledged by every configured
/// backend means "no work needed for this file".
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(from = "IngestedFileWire")]
pub struct IngestedFile {
    pub content_hash: String,
    /// EntityUri this file ingested under (string form).
    pub uri: String,
    /// Count of facts the fold emitted on the most recent ingest (one
    /// backend's share, not the fan-out total). Informational; the
    /// ingester does not gate on this.
    pub fact_count: usize,
    /// The backends, by name, that applied this content hash without
    /// error (`folio-backends` §3). A backend absent here is offered the
    /// document again on the next reconcile.
    pub acked_by: BTreeSet<String>,
}

/// The on-disk shape, which also reads records written before backends
/// were named: those carried `spine: true` for "the x0k backend applied
/// it", and a record with neither field acknowledges nothing.
#[derive(serde::Deserialize)]
struct IngestedFileWire {
    content_hash: String,
    uri: String,
    fact_count: usize,
    #[serde(default)]
    spine: bool,
    #[serde(default)]
    acked_by: Option<BTreeSet<String>>,
}

impl From<IngestedFileWire> for IngestedFile {
    fn from(wire: IngestedFileWire) -> Self {
        let acked_by = wire.acked_by.unwrap_or_else(|| {
            if wire.spine {
                BTreeSet::from(["x0k".to_string()])
            } else {
                BTreeSet::new()
            }
        });
        Self {
            content_hash: wire.content_hash,
            uri: wire.uri,
            fact_count: wire.fact_count,
            acked_by,
        }
    }
}

/// State file shape. Top-level map: absolute path string → `IngestedFile`.
#[derive(Debug, Clone, Default, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub struct IngesterState {
    pub files: BTreeMap<String, IngestedFile>,
    #[serde(default)]
    pub recovery: BTreeMap<String, RecoveryRecord>,
}

/// Each backend retains its own possible writes until it acknowledges them.
#[derive(Debug, Clone, Default, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub struct RecoveryRecord {
    pub revisions: BTreeMap<String, BackendRevision>,
    pub deleted: bool,
}

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub struct BackendRevision {
    #[serde(default)]
    pub incarnation: Option<String>,
    pub applied_hash: Option<String>,
    /// None means a legacy checkpoint still needs its own sink's view.
    pub facts: Option<Vec<Vec<u8>>>,
}
```

Delivery retains the same recovery protocol: persist possible writes, deliver independently, narrow only after acknowledgement.

<a name="chunk-deliver-source"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#deliver-source` · assembles [recover-source-prior](#chunk-recover-source-prior) · [collect-current-facts](#chunk-collect-current-facts) · [initialize-backend-revisions](#chunk-initialize-backend-revisions) · [select-target-revision](#chunk-select-target-revision) · [remember-possible-effects](#chunk-remember-possible-effects) · [checkpoint-before-effects](#chunk-checkpoint-before-effects) · [apply-pending-backends](#chunk-apply-pending-backends) · [checkpoint-acknowledgements](#chunk-checkpoint-acknowledgements)</sub>

```rust {#deliver-source file="src/lifecycle.rs"}
/// The grace the whole fan-out runs under: the longest any backend asks for,
/// and `None` — wait for quiescence — if any of them asks for that. The
/// deadline is shared, so one backend that must not be abandoned settles the
/// question for the pass.
fn longest_grace(registry: &[Backend]) -> Option<std::time::Duration> {
    registry.iter().try_fold(std::time::Duration::ZERO, |longest, backend| {
        backend.grace.map(|grace| longest.max(grace))
    })
}
async fn probe_incarnations(sinks: &[(String, crate::delivery::Worker)], deadline: Option<std::time::Instant>)
    -> BTreeMap<String, Result<Option<String>>> {
    let submitted: Vec<_> = sinks.iter().map(|(name,worker)| (name.clone(),worker.identity_awaitable(deadline))).collect();
    let mut answers=BTreeMap::new();
    for (name,ticket) in submitted {
        let result=match ticket {Ok(ticket)=>ticket.identity_async(deadline).await,Err(error)=>Err(error)};
        answers.insert(name,result);
    }
    answers
}
fn bind_incarnation(revision: &mut BackendRevision, value: &Result<Option<String>>,
    acked: &mut BTreeSet<String>, name: &str) -> bool {
    match value {
        Ok(Some(identity)) if !identity.is_empty() => {
            if revision.incarnation.as_ref() != Some(identity) {
                acked.remove(name);
                if revision.incarnation.is_some() {
                    // A fresh store cannot contain the old store's possible writes.
                    revision.applied_hash = None;
                    revision.facts = Some(Vec::new());
                }
                revision.incarnation = Some(identity.clone());
            }
            true
        }
        Ok(None) if revision.incarnation.is_none() => true,
        result => {
            acked.remove(name);
            warn!(backend=%name,result=?result,"folio.backend.identity_unavailable");
            false
        }
    }
}
/// Persist possible effects before delivering them; failed backends keep their
/// own prior facts. Regression: recovery_survives_backend_outage_and_restart.
pub async fn deliver(
    state: &mut IngesterState,
    state_path: &Path,
    path_key: &str,
    backends: &Mutex<Vec<Backend>>,
    desired: Option<&DocumentProjection>,
) -> Result<usize> {
    <<recover-source-prior>>
    <<collect-current-facts>>
    <<initialize-backend-revisions>>
    <<select-target-revision>>
    <<remember-possible-effects>>
    <<checkpoint-before-effects>>
    <<apply-pending-backends>>
    <<checkpoint-acknowledgements>>
}
```

A source without prior state needs no deletion. A legacy checkpoint with ambiguous backend history cannot authorize a write.

<a name="chunk-recover-source-prior"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#recover-source-prior`</sub>

```rust {#recover-source-prior}
let (sinks, grace) = {
    let registry = lock_backends(backends);
    validate_backend_names(&registry)?;
    (registry.iter().map(|backend| (backend.name.clone(),backend.worker.clone())).collect::<Vec<_>>(),
        longest_grace(&registry))
};
let delivery_started = std::time::Instant::now();
let identities = probe_incarnations(&sinks, grace.map(|grace| delivery_started + grace / 3)).await;
let prior = state.files.get(path_key).cloned();
if prior.is_none() && desired.is_none() {
    return Ok(0);
}
if !state.recovery.contains_key(path_key) {
    if let Some(previous) = &prior {
        anyhow::ensure!(
            sinks.iter().all(|sink| previous.acked_by.contains(&sink.0)),
            "legacy checkpoint for {path_key} lacks a backend acknowledgement; rebuild the backend stores and checkpoint from the corpus before retrying"
        );
    }
}
let batches = desired.map(|projection| projection.batches.clone()).unwrap_or_default();
```

The supplied projection is flattened once for checkpoint ownership and fact accounting.

<a name="chunk-collect-current-facts"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#collect-current-facts`</sub>

```rust {#collect-current-facts}
let current: Vec<FactEntry> = batches.iter().flat_map(|(_, facts)| facts.iter().cloned()).collect();
let footprint = current.len();
let recovery = state.recovery.entry(path_key.to_string()).or_default();
```

Each named backend starts from its own known applied revision; a newly attached backend starts with no facts.

<a name="chunk-initialize-backend-revisions"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#initialize-backend-revisions`</sub>

```rust {#initialize-backend-revisions}
let names: BTreeSet<String> = sinks.iter().map(|b| b.0.clone())
    .chain(prior.iter().flat_map(|p| p.acked_by.iter().cloned())).collect();
for name in names {
    recovery.revisions.entry(name.clone()).or_insert_with(|| {
        let applied = prior.as_ref().filter(|p| p.acked_by.contains(&name));
        BackendRevision {
            incarnation: None,
            applied_hash: applied.map(|p| p.content_hash.clone()),
            facts: if applied.is_some() { None } else { Some(Vec::new()) },
        }
    });
}
```

Acknowledgements apply to one revision or to its deletion. A different desired state clears them.

<a name="chunk-select-target-revision"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#select-target-revision`</sub>

```rust {#select-target-revision}
let deleted = desired.is_none();
let same = prior.as_ref().is_some_and(|p| desired.is_some_and(|projection| p.content_hash == projection.content_hash))
    && !recovery.deleted;
let mut acked = if same || (deleted && recovery.deleted) {
    prior.as_ref().map(|p| p.acked_by.clone()).unwrap_or_default()
} else { BTreeSet::new() };
recovery.deleted = deleted;
let hash = desired.map(|projection| projection.content_hash.clone())
    .unwrap_or_else(|| prior.as_ref().unwrap().content_hash.clone());
let cause = if deleted { file_deleted_cause(&hash) } else { file_content_cause(&hash) };
```

Before any effect, each pending backend retains the union of facts it may already hold and facts about to be delivered.

<a name="chunk-remember-possible-effects"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#remember-possible-effects`</sub>

```rust {#remember-possible-effects}
let mut available = BTreeSet::new();
for sink in &sinks {
    if bind_incarnation(recovery.revisions.get_mut(&sink.0).unwrap(), &identities[&sink.0], &mut acked, &sink.0) {
        available.insert(sink.0.clone());
    }
}
let read_wait_started = delivery_started;
let read_deadline = grace.map(|grace| read_wait_started + grace.mul_f32(2.0 / 3.0));
let mut pending_reads = BTreeMap::new();
for sink in &sinks {
    if !available.contains(&sink.0) { continue; }
    let revision = &recovery.revisions[&sink.0];
    if revision.facts.is_none() {
        let cause = file_content_cause(revision.applied_hash.as_deref().unwrap_or_default());
        pending_reads.insert(sink.0.clone(), sink.1.read_awaitable(&cause, read_deadline));
    }
}
let mut ready = BTreeMap::new();
for sink in sinks.iter() {
    if !available.contains(&sink.0) { continue; }
    let revision = recovery.revisions.get_mut(&sink.0).unwrap();
    if revision.facts.is_none() {
        let recovered = match pending_reads.remove(&sink.0).unwrap() {
            Ok(ticket)=>ticket.facts_async(read_deadline).await,Err(error)=>Err(error),
        };
        match recovered {
            Ok(Some(facts)) => {
                revision.facts = Some(facts.iter().map(|f| FactPayload::from_fact(f).to_bytes()).collect());
            }
            result => {
                warn!(backend = %sink.0, result = ?result, "folio.backend.recovery_read_failed");
                acked.remove(&sink.0);
                continue;
            }
        }
    }
    if acked.contains(&sink.0) {
        continue;
    }
    let mut possible = revision.facts.as_ref().unwrap().iter()
        .map(|bytes| FactPayload::from_bytes(bytes).map(FactPayload::into_fact))
        .collect::<std::result::Result<Vec<_>, _>>()?;
    let mut cells: HashSet<_> = possible.iter().map(backend::fact_cell_key).collect();
    possible.extend(current.iter().filter(|f| cells.insert(backend::fact_cell_key(f))).cloned());
    revision.facts = Some(possible.iter().map(|f| FactPayload::from_fact(f).to_bytes()).collect());
    ready.insert(sink.0.clone(), possible);
}
```

The desired metadata and possible writes must reach durable storage before the first sink call.

<a name="chunk-checkpoint-before-effects"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#checkpoint-before-effects`</sub>

```rust {#checkpoint-before-effects}
let completion_grace = grace.map(|grace| grace.saturating_sub(read_wait_started.elapsed()));
state.files.insert(path_key.to_string(), IngestedFile {
    content_hash: hash.clone(),
    uri: desired.map(|projection| projection.uri.clone()).unwrap_or_else(|| prior.unwrap().uri),
    fact_count: footprint,
    acked_by: acked.clone(),
});
// No sink call is permitted before this durable write succeeds.
persist_source(state_path, path_key, state).await?;
```

Only complete backend success narrows its possible facts to the new projection. Its siblings retain independent obligations.

A success is an event too. Until it was one, a run that did everything right
said nothing at all — only failures were recorded — and the tool that spent
eighty seconds of a ninety-second ingest inside `fsync` had no way to say so.
That silence cost a drive its attribution: the 8s and 81s figures reached this
corpus as an unexplained wait, and finding the mechanism afterwards took
`strace` rather than `RUST_LOG=info`. `folio.backend.source` carries the
backend, the source, the fact footprint and how long the acknowledgement took,
which is the smallest record that would have named the culprit.

<a name="chunk-apply-pending-backends"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#apply-pending-backends`</sub>

```rust {#apply-pending-backends}
let deadline = completion_grace.map(|grace| std::time::Instant::now() + grace);
let mut submitted = Vec::new();
for sink in &sinks {
    let Some(possible) = ready.remove(&sink.0) else { continue };
    submitted.push((sink.0.clone(),sink.1.source_awaitable(path_key,&batches,possible,&cause,deadline)));
}
for (name, ticket) in submitted {
    let delivery = std::time::Instant::now();
    let result = match ticket {Ok(ticket)=>ticket.count_async(deadline).await,Err(error)=>Err(error)};
    let elapsed_ms = delivery.elapsed().as_millis() as u64;
    match &result {
        Ok(facts) => info!(path = %path_key, backend = %name, facts = *facts,
            elapsed_ms, "folio.backend.source"),
        Err(error) => warn!(path = %path_key, backend = %name, error = %error,
            elapsed_ms, "folio.backend.source_failed"),
    }
    if result.is_ok() {
        acked.insert(name.clone());
        let revision = state.recovery.get_mut(path_key).unwrap()
            .revisions.get_mut(&name).unwrap();
        revision.applied_hash = if deleted { None } else { Some(hash.clone()) };
        revision.facts = Some(current.iter().map(|f| FactPayload::from_fact(f).to_bytes()).collect());
    }
}
```

Deletion completes after every known backend acknowledges it; the source checkpoint then stores a tombstone.

<a name="chunk-checkpoint-acknowledgements"></a><sub>[`src/backend.rs`](../../crates/x0k-folio-ingest/src/backend.rs) · `#checkpoint-acknowledgements`</sub>

```rust {#checkpoint-acknowledgements}
state.files.get_mut(path_key).unwrap().acked_by = acked.clone();
let known: BTreeSet<_> = state.recovery[path_key].revisions.keys().cloned().collect();
if deleted && known.is_subset(&acked) {
    state.files.remove(path_key);
    state.recovery.remove(path_key);
}
persist_source(state_path, path_key, state).await?;
Ok(footprint)
```

A complete discovery pass may retract absent sources. Cancellation exits before that deletion pass, because an incomplete scan cannot establish absence.

<a name="chunk-reconcile-source-set"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#reconcile-source-set`</sub>

```rust {#reconcile-source-set file="src/lifecycle.rs"}
pub async fn reconcile(
    source: &mut dyn DocumentSource,
    repo_root: &Path,
    state_path: &Path,
    backends: &Mutex<Vec<Backend>>,
    cancel: Option<&std::sync::atomic::AtomicBool>,
) -> Result<(usize, usize, usize)> {
    validate_backend_names(&lock_backends(backends))?;
    let paths = source.discover(repo_root)?;
    let names = backend_names(&lock_backends(backends));
    let mut state = load_state(state_path).await?;
    let (identity_sinks, identity_grace) = {
        let registry=lock_backends(backends);
        (registry.iter().map(|b|(b.name.clone(),b.worker.clone())).collect::<Vec<_>>(),
            longest_grace(&registry))
    };
    let identities=probe_incarnations(&identity_sinks,identity_grace.map(|grace| std::time::Instant::now()+grace)).await;
    let mut ingested = 0usize;
    let mut total_facts = 0usize;
    let mut seen_paths: HashSet<String> = HashSet::new();

    for path in &paths {
        tokio::task::yield_now().await;
        if let Some(cancel) = cancel {
            if cancel.load(std::sync::atomic::Ordering::Relaxed) {
                info!(
                    files_seen = seen_paths.len(),
                    files_total = paths.len(),
                    ingested,
                    "folio ingester: reconcile cancelled by shutdown; \
                     resuming from the state file on next boot"
                );
                return Ok((seen_paths.len(), ingested, total_facts));
            }
        }
        let path_key = path.to_string_lossy().to_string();
        seen_paths.insert(path_key.clone());
        if let (Some(record),Some(file))=(state.recovery.get_mut(&path_key),state.files.get_mut(&path_key)) {
            let before=(record.clone(),file.clone());
            for (name,identity) in &identities {
                if let Some(revision)=record.revisions.get_mut(name) {
                    bind_incarnation(revision,identity,&mut file.acked_by,name);
                }
            }
            if before != (record.clone(),file.clone()) {
                persist_source(state_path,&path_key,&state).await?;
            }
        }
        let bytes = match source.read(path) {
            Ok(b) => b,
            Err(e) => {
                warn!(path = %path.display(), error = %e, "ingester read failed");
                continue;
            }
        };
        let hash = source.revision_hash(&bytes);
        // Backends that already applied this exact content are not
        // written again; the fold is offered to the rest, if any.
        let already: BTreeSet<String> = state
            .files
            .get(&path_key)
            .filter(|prior| prior.content_hash == hash)
            .map(|prior| prior.acked_by.clone())
            .unwrap_or_default();
        if names.is_subset(&already) && state.recovery.get(&path_key)
            .is_some_and(|r| !r.deleted && names.iter().all(|n|
                r.revisions.get(n).is_some_and(|v| v.facts.is_some()))) {
            trace!(path = %path.display(), "ingester: hash unchanged and acknowledged, skipping");
            continue;
        }

        let projection = match source.project(path, &bytes, &hash) {
            Ok(projection) => projection,
            Err(error) => {
                warn!(path = %path.display(), error = %error, "folio.ingester.projection_failed");
                continue;
            }
        };
        let facts_written = deliver(
            &mut state, state_path, &path_key, backends, projection.as_ref()).await?;
        if projection.is_none() { continue; }
        total_facts += facts_written;
        ingested += 1;
        if let Some(pause) = source.pause_after_write(facts_written) {
            tokio::time::sleep(pause).await;
        }

    }

    // Tracked files that disappeared between runs: retract everything
    // their last content projected (single-spine C3 — same path as a
    // watcher-observed deletion).
    let gone: Vec<String> = state
        .files
        .keys()
        .filter(|key| !seen_paths.contains(*key))
        .cloned()
        .collect();
    for key in gone {
        deliver(&mut state, state_path, &key, backends, None).await?;
    }
    Ok((paths.len(), ingested, total_facts))
}
```

An individual event uses the same projection and delivery functions, so the watcher adds scheduling rather than a second ingestion algorithm.

<a name="chunk-apply-source-event"></a><sub>[`src/lifecycle.rs`](../../crates/x0k-folio-ingest/src/lifecycle.rs) · `#apply-source-event`</sub>

```rust {#apply-source-event file="src/lifecycle.rs"}
/// Apply one source event using the same checkpoint and delivery protocol.
pub async fn apply_path_change(
    source: &dyn DocumentSource,
    path: &Path,
    state_path: &Path,
    backends: &Mutex<Vec<Backend>>,
) -> Result<usize> {
    validate_backend_names(&lock_backends(backends))?;
    if !source.accepts(path) { return Ok(0); }
    let mut state = load_state(state_path).await?;
    let key = path.to_string_lossy().to_string();
    if !path.exists() {
        return deliver(&mut state, state_path, &key, backends, None).await;
    }
    let bytes = source.read(path)?;
    let hash = source.revision_hash(&bytes);
    let projection = source.project(path, &bytes, &hash)?;
    deliver(&mut state, state_path, &key, backends, projection.as_ref()).await
}
```

The host chooses what a document means; the engine owns what a failed delivery still owes. Neither role requires the other to own its runtime.

## A source independent of Folio and x0k

The public API tests use a tiny line format so they cannot accidentally rely
on the private parser or registry. They exercise the same lifecycle the
x0k adapter calls, against temporary stores only.

The fixture holds only neutral types.

<a name="chunk-standalone-imports"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#standalone-imports`</sub>

```rust {#standalone-imports file="tests/standalone.rs"}
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, atomic::{AtomicBool, Ordering}};
use anyhow::Result;
use x0k_fact_projection::{FactEntry, FactValue};
use x0k_fact_projection::payload::file_content_cause;
use x0k_folio_ingest::backend::{Backend, FactSink, MemorySink};
use x0k_folio_ingest::lifecycle::{self, DocumentSource, DocumentProjection};
struct Lines;
```

An empty file is not a document; a missing separator is an invalid document. Their outcomes must remain different.

<a name="chunk-standalone-source"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#standalone-source`</sub>

```rust {#standalone-source file="tests/standalone.rs"}
impl DocumentSource for Lines {
    fn discover(&self, root: &Path) -> Result<Vec<PathBuf>> {
        Ok(std::fs::read_dir(root)?.map(|entry| entry.map(|e| e.path()))
            .collect::<std::io::Result<Vec<_>>>()?
            .into_iter().filter(|path| self.accepts(path)).collect())
    }
    fn accepts(&self, path: &Path) -> bool {
        path.extension().and_then(|s| s.to_str()) == Some("txt")
    }
    fn project(&self, _path: &Path, bytes: &[u8], hash: &str) -> Result<Option<DocumentProjection>> {
        let text = std::str::from_utf8(bytes)?.trim();
        if text.is_empty() { return Ok(None); }
        let (uri, label) = text.split_once('=').ok_or_else(|| anyhow::anyhow!("invalid line document"))?;
        let fact = FactEntry {
            entity: uri.to_string(), predicate: "urn:label".to_string(),
            value: FactValue::Text(label.to_string()), cause: Some(file_content_cause(hash)),
        };
        Ok(Some(DocumentProjection {
            uri: uri.to_string(), content_hash: hash.to_string(),
            batches: vec![(uri.to_string(), vec![fact])],
        }))
    }
}
```

The offline sink deliberately offers no readable view. Recovery must use checkpoints rather than asking another store.

<a name="chunk-standalone-outage-sink"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#standalone-outage-sink`</sub>

```rust {#standalone-outage-sink file="tests/standalone.rs"}
struct Offline {
    view: MemorySink,
    down: Arc<AtomicBool>,
}
impl FactSink for Offline {
    fn replace(&mut self, entity: &str, facts: &[FactEntry], cause: &str) -> Result<usize> {
        anyhow::ensure!(!self.down.load(Ordering::SeqCst), "offline");
        self.view.replace(entity, facts, cause)
    }
    fn retract(&mut self, facts: &[FactEntry], cause: &str) -> Result<usize> {
        anyhow::ensure!(!self.down.load(Ordering::SeqCst), "offline");
        self.view.retract(facts, cause)
    }
    fn retains_history(&self) -> bool { false }
}
```

Reconstructing the backend list on every pass makes persisted source state the only continuity available to the engine.

<a name="chunk-standalone-recovery-test"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#standalone-recovery-test`</sub>

```rust {#standalone-recovery-test file="tests/standalone.rs"}
#[tokio::test]
async fn standalone_source_recovers_without_a_backend_read_view() {
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state = scratch.path().join("state.json");
    let file = root.path().join("source.txt");
    let a = MemorySink::default();
    let b = MemorySink::default();
    let down = Arc::new(AtomicBool::new(false));
    let stores = || Mutex::new(vec![
        Backend::new("a", a.clone()),
        Backend::new("b", Offline { view: b.clone(), down: down.clone() }),
    ]);
    std::fs::write(&file, "urn:old=Before").unwrap();
    lifecycle::reconcile(&mut Lines, root.path(), &state, &stores(), None).await.unwrap();
    down.store(true, Ordering::SeqCst);
    std::fs::write(&file, "urn:new=After").unwrap();
    lifecycle::reconcile(&mut Lines, root.path(), &state, &stores(), None).await.unwrap();
    assert_ne!(a.facts(), b.facts());
    down.store(false, Ordering::SeqCst);
    lifecycle::reconcile(&mut Lines, root.path(), &state, &stores(), None).await.unwrap();
    assert_eq!(a.facts(), b.facts());
    assert_eq!(b.facts()[0].entity, "urn:new");
    down.store(true, Ordering::SeqCst);
    std::fs::remove_file(&file).unwrap();
    lifecycle::reconcile(&mut Lines, root.path(), &state, &stores(), None).await.unwrap();
    assert!(a.facts().is_empty() && !b.facts().is_empty());
    down.store(false, Ordering::SeqCst);
    lifecycle::reconcile(&mut Lines, root.path(), &state, &stores(), None).await.unwrap();
    assert!(b.facts().is_empty());
}
```

A rejected edit remains visibly an error at the event boundary; treating it as an empty document would erase the last-good view.

<a name="chunk-standalone-invalid-test"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#standalone-invalid-test`</sub>

```rust {#standalone-invalid-test file="tests/standalone.rs"}
#[tokio::test]
async fn invalid_source_keeps_last_good_but_non_document_retracts() {
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state = scratch.path().join("state.json");
    let file = root.path().join("source.txt");
    let view = MemorySink::default();
    let stores = Mutex::new(vec![Backend::new("memory", view.clone())]);
    std::fs::write(&file, "urn:paper=Readable").unwrap();
    lifecycle::apply_path_change(&Lines, &file, &state, &stores).await.unwrap();
    let before = view.facts();
    std::fs::write(&file, "invalid").unwrap();
    assert!(lifecycle::apply_path_change(&Lines, &file, &state, &stores).await.is_err());
    let (_, ingested, _) = lifecycle::reconcile(&mut Lines, root.path(), &state, &stores, None).await.unwrap();
    assert_eq!(ingested, 0);
    assert_eq!(view.facts(), before);
    std::fs::write(&file, "").unwrap();
    lifecycle::apply_path_change(&Lines, &file, &state, &stores).await.unwrap();
    assert!(view.facts().is_empty());
}
```

These tests establish a usable host boundary. They do not establish a Dialog adapter, arbitrary query semantics, or a complete freshness model.

A backend name identifies its independent checkpoint obligation. Empty or
duplicate names are refused before checkpoints or sink effects.

<a name="chunk-reject-ambiguous-backends"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#reject-ambiguous-backends`</sub>

```rust {#reject-ambiguous-backends file="tests/standalone.rs"}
#[tokio::test]
async fn ambiguous_backend_names_cannot_write_checkpoints_or_facts() {
    for names in [["same", "same"], ["", "second"], ["   ", "second"]] {
        let root = tempfile::tempdir().unwrap();
        let scratch = tempfile::tempdir().unwrap();
        let state = scratch.path().join("state.json");
        let file = root.path().join("source.txt");
        std::fs::write(&file, "urn:paper=Untouched").unwrap();
        let a = MemorySink::default();
        let b = MemorySink::default();
        let stores = Mutex::new(vec![Backend::new(names[0], a.clone()), Backend::new(names[1], b.clone())]);
        assert!(lifecycle::reconcile(&mut Lines, root.path(), &state, &stores, None).await.is_err());
        assert!(lifecycle::apply_path_change(&Lines, &file, &state, &stores).await.is_err());
        assert!(!x0k_folio_ingest::checkpoint::source_directory(&state).exists());
        assert!(a.facts().is_empty() && b.facts().is_empty());
    }
}
```

Independent backend instances require independent names; the same adapter type may appear more than once.

## Source-qualified revision boundary

Changing a prepared vocabulary must invalidate unchanged source bytes. The host
supplies that fingerprint; a source-owning sink receives the source path even
when two sources have identical content.

<a name="chunk-source-revision-boundary"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#source-revision-boundary`</sub>

```rust {#source-revision-boundary file="tests/standalone.rs"}
#[tokio::test]
async fn source_revision_changes_replay_unchanged_bytes_at_source_boundary() {
    struct Versioned(u8);
    impl DocumentSource for Versioned {
        fn discover(&self, root: &Path) -> Result<Vec<PathBuf>> { Lines.discover(root) }
        fn accepts(&self, path: &Path) -> bool { Lines.accepts(path) }
        fn revision_hash(&self, bytes: &[u8]) -> String { format!("{}:{}", self.0, blake3::hash(bytes)) }
        fn project(&self, path: &Path, bytes: &[u8], hash: &str) -> Result<Option<DocumentProjection>> { Lines.project(path, bytes, hash) }
    }
    struct SourceSink(Arc<Mutex<Vec<String>>>);
    impl FactSink for SourceSink {
        fn replace_source(&mut self, source: &str, _batches: &x0k_folio_ingest::backend::FactBatches,
            _prior: &[FactEntry], _cause: &str) -> Result<usize> {
            self.0.lock().unwrap().push(source.into()); Ok(1)
        }
        fn replace(&mut self, _: &str, _: &[FactEntry], _: &str) -> Result<usize> { panic!("entity delivery bypassed source") }
        fn retract(&mut self, _: &[FactEntry], _: &str) -> Result<usize> { panic!("retraction bypassed source") }
        fn retains_history(&self) -> bool { false }
    }
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state = scratch.path().join("state");
    for name in ["a.txt", "b.txt"] { std::fs::write(root.path().join(name), "urn:same=value").unwrap(); }
    let calls = Arc::new(Mutex::new(Vec::new()));
    let sinks = Mutex::new(vec![Backend::new("source", SourceSink(calls.clone()))]);
    lifecycle::reconcile(&mut Versioned(1), root.path(), &state, &sinks, None).await.unwrap();
    assert_eq!(calls.lock().unwrap().len(), 2);
    lifecycle::reconcile(&mut Versioned(1), root.path(), &state, &sinks, None).await.unwrap();
    assert_eq!(calls.lock().unwrap().len(), 2);
    lifecycle::reconcile(&mut Versioned(2), root.path(), &state, &sinks, None).await.unwrap();
    assert_eq!(calls.lock().unwrap().len(), 4);
    let unique: std::collections::BTreeSet<_> = calls.lock().unwrap().iter().cloned().collect();
    assert_eq!(unique.len(), 2);
}
```

## Independent backend execution

A sink owns its worker. A blocked operation cannot retain the registry lock or
prevent an already admitted sibling from running. This test uses a finite gate
so a regression fails without leaving a permanently blocked test thread.

<a name="chunk-independent-delivery-regression"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#independent-delivery-regression`</sub>

```rust {#independent-delivery-regression file="tests/standalone.rs"}
#[tokio::test]
async fn blocked_backend_does_not_own_registry_or_hold_healthy_delivery() {
    use std::sync::Condvar;
    struct Blocked { entered: std::sync::mpsc::Sender<()>, gate: Arc<(Mutex<bool>, Condvar)> }
    impl FactSink for Blocked {
        fn replace(&mut self, _: &str, _: &[FactEntry], _: &str) -> Result<usize> {
            self.entered.send(()).unwrap();
            let (lock, wake) = &*self.gate;
            let mut release = lock.lock().unwrap();
            while !*release { release = wake.wait(release).unwrap(); }
            Ok(1)
        }
        fn retract(&mut self, _: &[FactEntry], _: &str) -> Result<usize> { Ok(0) }
        fn retains_history(&self) -> bool { false }
    }
    let (entered, waiting) = std::sync::mpsc::channel();
    let gate = Arc::new((Mutex::new(false),Condvar::new()));
    let healthy = MemorySink::default();
    let backends = Arc::new(Mutex::new(vec![
        Backend::new("blocked",Blocked { entered,gate:gate.clone() }),
        Backend::new("healthy",healthy.clone()),
    ]));
    let scratch = tempfile::tempdir().unwrap();
    let path = scratch.path().join("state");
    let projection = Lines.project(Path::new("a.txt"),b"urn:example=value","revision").unwrap().unwrap();
    let shared = backends.clone();
    let operation = std::thread::spawn(move || {
        tokio::runtime::Builder::new_current_thread().enable_all().build().unwrap().block_on(async move {
            lifecycle::deliver(&mut Default::default(),&path,"source",&shared,Some(&projection)).await.unwrap();
        });
    });
    waiting.recv_timeout(std::time::Duration::from_secs(3)).unwrap();
    let deadline = std::time::Instant::now()+std::time::Duration::from_millis(200);
    while healthy.facts().is_empty() && std::time::Instant::now()<deadline { std::thread::yield_now(); }
    let progressed = !healthy.facts().is_empty();
    let registry_free = backends.try_lock().is_ok();
    *gate.0.lock().unwrap() = true;
    gate.1.notify_all();
    operation.join().unwrap();
    assert!(progressed,"healthy sink waited for unrelated blocked sink");
    assert!(registry_free,"registry remained locked across sink effects");
}
```

## Worker ownership and completion

One thread owns each blocking sink; one async task owns each async sink.
Each admits at most one in-flight operation. A submission that finds its
worker still holding one, such as a write a delivery gave up on, waits for it
up to the submission's own deadline and is then sent, so it never runs before
the held operation; when the deadline passes first it is refused with
`backend still busy; source remains pending` and never sent. A waiter that
wakes at or after its deadline is refused the same way, even when the slot
was given back as it woke. A submission that finds the slot free is admitted
whatever its deadline, even one already passed; its answer then reads
pending while the operation runs. A blocking
submission waits in the caller; an awaited one waits in a task beside it, so
a delivery's submissions to its other backends are not held up. That task
watches its ticket: when the caller drops the ticket, the task stops waiting
without taking the slot and drops its handle on the worker, so an abandoned
submission never reaches the sink. Waiters are admitted in no promised
order, and a dropped one is never admitted at all.

The slot is held by the request itself and given back when the request is
dropped, however it ends: answered, panicking in its sink (the panic ends
the worker, and the held operation's answer reads pending), or never
received because the worker is gone. A later submission is then answered at
once, by the slot or by `backend worker unavailable`, and never left waiting
on a slot nothing will give back.

What keeps the admission sound: the slot is one flag under one lock, so two
waiters cannot take it at once; an awaited waiter registers for the wake
before it checks the flag, so a give-back between the two still wakes it;
every give-back wakes every waiter, so one refused at its deadline never
swallows the wake another needs; nothing awaits between taking the slot and
sending; and the request channel's single place is empty whenever the slot
is free, because the worker received the last request before it ran it, so
a send under a taken slot cannot find the channel full.

A direct blocking call on a backend reached through the backends lock, as
`replace_document`, `replace_document_with_prior` and `retract_document`
are, or `backends.lock()` then `sink_mut()`, holds that std `Mutex` for its
whole wait on the slot, and a delivery that snapshots the registry waits on
it meanwhile. Only tests make such calls today. A busy
sink retains its unacknowledged source in the durable journal; subsequent
sources can still reach healthy workers. The lifecycle awaits responses and persists checkpoints on blocking workers.
A synchronous sink call refuses an async backend before submitting anything.
All source effects are submitted before
the coordinator waits, using one completion deadline. Late acknowledgements are
not applied to newer revisions; the next reconciliation replays safely.
A direct sink call on the worker waits under the backend's own policy,
carried as `settle`: no deadline for a quiescent backend, the thirty-second
ceiling for a bounded one.

<a name="chunk-backend-worker"></a><sub>[`src/delivery.rs`](../../crates/x0k-folio-ingest/src/delivery.rs) · `#backend-worker`</sub>

```rust {#backend-worker file="src/delivery.rs"}
use std::{sync::{Arc,Condvar,Mutex,MutexGuard,PoisonError,mpsc},time::{Duration,Instant}};
use anyhow::{Result,anyhow};
use x0k_fact_projection::FactEntry;
use crate::backend::{FactBatches,FactSink,AsyncFactSink};

enum Operation {
    Source(String,FactBatches,Vec<FactEntry>,String),
    Replace(String,Vec<FactEntry>,String), Retract(Vec<FactEntry>,String),
    Read(String), Identity,
}
pub(crate) enum Reply {Count(usize),Facts(Option<Vec<FactEntry>>),Identity(Option<String>)}
enum Response {
    Blocking(mpsc::SyncSender<Result<Reply>>),
    Async(tokio::sync::oneshot::Sender<Result<Reply>>),
}
impl Response {
    fn send(self,reply:Result<Reply>) {
        match self {Self::Blocking(tx)=>{let _=tx.send(reply);},Self::Async(tx)=>{let _=tx.send(reply);}}
    }
}
/// An operation, its answer and its hold on the worker's slot, which is given
/// back when the request is dropped however it ends.
struct Request {operation:Operation,response:Response,held:Held}
#[derive(Clone)]
enum Sender {Blocking(mpsc::SyncSender<Request>),Async(tokio::sync::mpsc::Sender<Request>)}
/// The longest a live caller waits on a backend: the cap on every bounded
/// grace, and the bounded wait of a direct sink call.
pub(crate) const GRACE_CEILING:Duration=Duration::from_secs(30);
/// The refusal of a submission whose deadline passed while the worker still
/// held an earlier operation.
const BUSY:&str="backend still busy; source remains pending";
/// A worker's one admission. A submission that finds it taken waits on
/// `freed` (blocking) or `freed_async` (awaited) until it is given back.
struct Slot {taken:Mutex<bool>,freed:Condvar,freed_async:tokio::sync::Notify,
    /// Waits begun, so a test can act while a waiter is parked.
    #[cfg(test)] parked:std::sync::atomic::AtomicUsize}
/// The slot, taken. Dropping it gives the slot back, so an operation that
/// panics in its sink, or is dropped unreceived with a worker that is gone,
/// frees the slot like one that is answered.
struct Held(Arc<Slot>);
impl Drop for Held {fn drop(&mut self){self.0.give_back();}}
impl Slot {
    fn new()->Arc<Self> {
        Arc::new(Self {taken:Mutex::new(false),freed:Condvar::new(),freed_async:tokio::sync::Notify::new(),
            #[cfg(test)] parked:Default::default()})
    }
    fn parking(&self) {
        #[cfg(test)] self.parked.fetch_add(1,std::sync::atomic::Ordering::SeqCst);
    }
    fn lock(&self)->MutexGuard<'_,bool>{self.taken.lock().unwrap_or_else(PoisonError::into_inner)}
    fn try_take(self:&Arc<Self>)->Option<Held> {
        (!std::mem::replace(&mut *self.lock(),true)).then(||Held(self.clone()))
    }
    /// A free slot is taken whatever the deadline. A waiter that wakes at or
    /// after its deadline is refused, even when the slot was given back as it
    /// woke, so a refused submission takes nothing and sends nothing.
    fn take(self:&Arc<Self>,deadline:Option<Instant>)->Result<Held> {
        let mut taken=self.lock();
        while *taken {
            self.parking();
            taken=match deadline {
                None=>self.freed.wait(taken).unwrap_or_else(PoisonError::into_inner),
                Some(at)=>{
                    let left=at.saturating_duration_since(Instant::now());
                    anyhow::ensure!(!left.is_zero(),BUSY);
                    let woken=self.freed.wait_timeout(taken,left).unwrap_or_else(PoisonError::into_inner).0;
                    anyhow::ensure!(Instant::now()<at,BUSY);
                    woken
                }
            };
        }
        *taken=true;
        Ok(Held(self.clone()))
    }
    async fn take_async(self:&Arc<Self>,deadline:Option<Instant>)->Result<Held> {
        loop {
            // Registered before the check, so a give-back between the two still wakes it.
            let mut freed=std::pin::pin!(self.freed_async.notified());
            freed.as_mut().enable();
            if let Some(held)=self.try_take() {return Ok(held);}
            self.parking();
            match deadline {
                None=>freed.await,
                Some(at)=>{
                    // A timeout yields a wake that is ready at its deadline, so the
                    // deadline is checked again after it.
                    tokio::time::timeout_at(at.into(),freed).await.map_err(|_|anyhow!(BUSY))?;
                    anyhow::ensure!(Instant::now()<at,BUSY);
                }
            }
        }
    }
    /// Every waiter wakes and checks again, so one refused at its deadline
    /// never swallows the wake another needs.
    fn give_back(&self) {
        *self.lock()=false;
        self.freed.notify_all();
        self.freed_async.notify_waiters();
    }
}
/// One admitted operation per backend, held in `slot`; a later submission
/// waits for it up to its own deadline, so it never runs before the held one.
/// A dropped ticket's operation still runs once sent; one still waiting is
/// never sent.
/// `settle` is how long a direct sink call waits: `None` until the backend replies.
#[derive(Clone)]
pub(crate) struct Worker {sender:Sender,slot:Arc<Slot>,history:bool,settle:Option<Duration>}
/// An awaited submission that found the worker busy carries `admitted`: it
/// answers once the operation is sent, or with the busy refusal at its deadline.
pub(crate) enum Ticket {
    Blocking(mpsc::Receiver<Result<Reply>>),
    Async(tokio::sync::oneshot::Receiver<Result<Reply>>,Option<tokio::sync::oneshot::Receiver<Result<()>>>),
}
impl Ticket {
    fn receive(self,deadline:Option<Instant>,pending:&'static str)->Result<Reply> {
        let Self::Blocking(receiver)=self else {return Err(anyhow!("async backend requires awaited delivery"));};
        match deadline {
            Some(at)=>receiver.recv_timeout(at.saturating_duration_since(Instant::now())).map_err(|_|anyhow!(pending))?,
            None=>receiver.recv().map_err(|_|anyhow!(pending))?,
        }
    }
    async fn receive_async(self,deadline:Option<Instant>,pending:&'static str)->Result<Reply> {
        match self {
            Self::Blocking(_)=>tokio::task::spawn_blocking(move || self.receive(deadline,pending)).await?,
            Self::Async(receiver,admitted)=>{
                if let Some(admitted)=admitted {admitted.await.map_err(|_|anyhow!(BUSY))??;}
                match deadline {
                    Some(at)=>tokio::time::timeout_at(at.into(),receiver).await
                        .map_err(|_|anyhow!(pending))?.map_err(|_|anyhow!(pending))?,
                    None=>receiver.await.map_err(|_|anyhow!(pending))?,
                }
            }
        }
    }
    pub(crate) fn identity_until(self,deadline:Option<Instant>)->Result<Option<String>> {
        match self.receive(deadline,"backend identity pending")? {
            Reply::Identity(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
    pub(crate) fn facts_until(self,deadline:Option<Instant>)->Result<Option<Vec<FactEntry>>> {
        match self.receive(deadline,"backend read pending")? {
            Reply::Facts(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
    pub(crate) fn count_until(self,deadline:Option<Instant>)->Result<usize> {
        match self.receive(deadline,"backend completion pending")? {
            Reply::Count(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
    pub(crate) async fn identity_async(self,deadline:Option<Instant>)->Result<Option<String>> {
        match self.receive_async(deadline,"backend identity pending").await? {
            Reply::Identity(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
    pub(crate) async fn facts_async(self,deadline:Option<Instant>)->Result<Option<Vec<FactEntry>>> {
        match self.receive_async(deadline,"backend read pending").await? {
            Reply::Facts(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
    pub(crate) async fn count_async(self,deadline:Option<Instant>)->Result<usize> {
        match self.receive_async(deadline,"backend completion pending").await? {
            Reply::Count(value)=>Ok(value),_=>Err(anyhow!("unexpected backend response")),
        }
    }
}
impl Worker {
    pub(crate) fn new(mut sink:Box<dyn FactSink>)->Self {
        let history=sink.retains_history();
        let (sender,receiver)=mpsc::sync_channel::<Request>(1);
        let slot=Slot::new();
        let _=std::thread::Builder::new().name("folio-backend".into()).spawn(move || {
            while let Ok(Request {operation,response,held})=receiver.recv() {
                // A panic in the sink drops `held` as it unwinds.
                let result=match operation {
                    Operation::Source(s,b,p,c)=>sink.replace_source(&s,&b,&p,&c).map(Reply::Count),
                    Operation::Replace(e,f,c)=>sink.replace(&e,&f,&c).map(Reply::Count),
                    Operation::Retract(f,c)=>sink.retract(&f,&c).map(Reply::Count),
                    Operation::Identity=>sink.incarnation().map(Reply::Identity),
                    Operation::Read(c)=>sink.facts_caused_by(&c).map(Reply::Facts),
                };
                drop(held);response.send(result);
            }
        });
        Self {sender:Sender::Blocking(sender),slot,history,settle:Some(GRACE_CEILING)}
    }
    pub(crate) fn new_async(mut sink:Box<dyn AsyncFactSink>)->Self {
        let history=sink.retains_history();
        let (sender,mut receiver)=tokio::sync::mpsc::channel::<Request>(1);
        let slot=Slot::new();
        tokio::spawn(async move {
            while let Some(Request {operation,response,held})=receiver.recv().await {
                // A panic in the sink drops `held` as it unwinds.
                let result=match operation {
                    Operation::Source(s,b,p,c)=>sink.replace_source(&s,&b,&p,&c).await.map(Reply::Count),
                    Operation::Identity=>sink.incarnation().await.map(Reply::Identity),
                    Operation::Read(c)=>sink.facts_caused_by(&c).await.map(Reply::Facts),
                    _=>Err(anyhow!("async source sink requires source replacement")),
                };
                drop(held);response.send(result);
            }
        });
        Self {sender:Sender::Async(sender),slot,history,settle:Some(GRACE_CEILING)}
    }
    /// The backend's policy, as a direct sink call reads it.
    pub(crate) fn set_settle(&mut self,settle:Option<Duration>){self.settle=settle;}
    fn settled(&self)->Option<Instant>{self.settle.map(|wait|Instant::now()+wait)}
    fn synchronous(&self)->Result<()> {
        anyhow::ensure!(matches!(self.sender,Sender::Blocking(_)),"async backend requires awaited delivery");
        Ok(())
    }
    /// Admit `operation` once the worker holds nothing, waiting for an earlier
    /// operation no later than `deadline` and refusing as busy after it. A
    /// blocking submission waits here; an awaited one waits beside its caller,
    /// so the caller's submissions to other backends are not held up.
    fn submit(&self,operation:Operation,awaitable:bool,deadline:Option<Instant>)->Result<Ticket> {
        if !awaitable {
            let (tx,rx)=mpsc::sync_channel(1);
            let held=self.slot.take(deadline)?;
            self.send(Request {operation,response:Response::Blocking(tx),held})?;
            return Ok(Ticket::Blocking(rx));
        }
        let (tx,rx)=tokio::sync::oneshot::channel();
        let response=Response::Async(tx);
        if let Some(held)=self.slot.try_take() {
            self.send(Request {operation,response,held})?;
            return Ok(Ticket::Async(rx,None));
        }
        let (mut admit,admitted)=tokio::sync::oneshot::channel();
        let worker=self.clone();
        tokio::spawn(async move {
            // A dropped ticket ends the wait without taking the slot, and
            // this task's handle on the worker with it.
            let taken=tokio::select! {
                biased;
                ()=admit.closed()=>return,
                taken=worker.slot.take_async(deadline)=>taken,
            };
            // A ticket dropped as the slot was taken gives the slot back unsent.
            if admit.is_closed() {return;}
            let sent=taken.and_then(|held|worker.send(Request {operation,response,held}));
            let _=admit.send(sent);
        });
        Ok(Ticket::Async(rx,Some(admitted)))
    }
    /// Send under the taken slot. A request the worker cannot receive is
    /// dropped here, and its hold on the slot with it.
    fn send(&self,request:Request)->Result<()> {
        let sent=match &self.sender {
            Sender::Blocking(sender)=>sender.try_send(request).is_ok(),
            Sender::Async(sender)=>sender.try_send(request).is_ok(),
        };
        anyhow::ensure!(sent,"backend worker unavailable");
        Ok(())
    }
    pub(crate) fn source(&self,source:&str,batches:&FactBatches,prior:Vec<FactEntry>,cause:&str,deadline:Option<Instant>)->Result<Ticket> {
        self.submit(Operation::Source(source.into(),batches.clone(),prior,cause.into()),false,deadline)
    }
    pub(crate) fn source_awaitable(&self,source:&str,batches:&FactBatches,prior:Vec<FactEntry>,cause:&str,deadline:Option<Instant>)->Result<Ticket> {
        self.submit(Operation::Source(source.into(),batches.clone(),prior,cause.into()),true,deadline)
    }
    pub(crate) fn identity_awaitable(&self,deadline:Option<Instant>)->Result<Ticket>{self.submit(Operation::Identity,true,deadline)}
    pub(crate) fn read_awaitable(&self,cause:&str,deadline:Option<Instant>)->Result<Ticket>{self.submit(Operation::Read(cause.into()),true,deadline)}
    pub(crate) fn start_identity(&self,deadline:Option<Instant>)->Result<Ticket>{self.submit(Operation::Identity,false,deadline)}
    pub(crate) fn start_read(&self,cause:&str,deadline:Option<Instant>)->Result<Ticket>{self.submit(Operation::Read(cause.into()),false,deadline)}
    pub(crate) fn read(&self,cause:&str,deadline:Option<Instant>)->Result<Option<Vec<FactEntry>>> {
        self.synchronous()?;
        self.start_read(cause,deadline)?.facts_until(deadline)
    }
}
impl FactSink for Worker {
    fn incarnation(&mut self)->Result<Option<String>> {
        self.synchronous()?;
        let deadline=self.settled();
        self.start_identity(deadline)?.identity_until(deadline)
    }
    fn replace_source(&mut self,source:&str,batches:&FactBatches,prior:&[FactEntry],cause:&str)->Result<usize> {
        self.synchronous()?;
        let deadline=self.settled();
        self.source(source,batches,prior.to_vec(),cause,deadline)?.count_until(deadline)
    }
    fn replace(&mut self,entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
        self.synchronous()?;
        let deadline=self.settled();
        self.submit(Operation::Replace(entity.into(),facts.into(),cause.into()),false,deadline)?.count_until(deadline)
    }
    fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> {
        self.synchronous()?;
        let deadline=self.settled();
        self.submit(Operation::Retract(facts.into(),cause.into()),false,deadline)?.count_until(deadline)
    }
    fn facts_caused_by(&self,cause:&str)->Result<Option<Vec<FactEntry>>>{self.read(cause,self.settled())}
    fn retains_history(&self)->bool{self.history}
}
```

A submission that finds the worker holding an earlier operation waits for it
up to its own deadline, and when that deadline passes first it is refused as
busy, never sent. The refusal leaves the worker as it was, so the next
submission after the held operation finishes is admitted. Both ways of
waiting, blocking and awaited, refuse the same way. The tests after it pin
the three ways the slot could otherwise be lost or misused: a sink that
panics gives it back, so a waiter under quiescence is answered instead of
waiting forever; a dropped ticket's waiting operation never reaches the
sink; and a waiter woken at its deadline, by a give-back that lands just
then, is refused and takes nothing. The last is made exact without racing
clocks: the test holds the slot's lock from the moment the waiter parks
until its deadline has passed, so the give-back and the deadline land
together.

<a name="chunk-busy-submission-deadline"></a><sub>[`src/delivery.rs`](../../crates/x0k-folio-ingest/src/delivery.rs) · `#busy-submission-deadline`</sub>

```rust {#busy-submission-deadline file="src/delivery.rs"}
#[cfg(test)]
mod tests {
    use super::*;
    /// A sink whose identity answer waits until the test releases it.
    struct Gated(mpsc::Receiver<()>);
    impl FactSink for Gated {
        fn incarnation(&mut self)->Result<Option<String>>{let _=self.0.recv();Ok(Some("held".into()))}
        fn replace(&mut self,_:&str,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retract(&mut self,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retains_history(&self)->bool{false}
    }
    #[tokio::test]
    async fn a_submission_whose_deadline_passes_behind_a_held_operation_is_refused_as_busy() {
        let (release,held)=mpsc::channel();
        let worker=Worker::new(Box::new(Gated(held)));
        let first=worker.start_identity(None).unwrap();
        let wait=Duration::from_millis(50);
        for awaited in [false,true] {
            let started=Instant::now();
            let refused=if awaited {
                match worker.identity_awaitable(Some(started+wait)) {Ok(ticket)=>ticket.identity_async(Some(started+wait)).await,Err(error)=>Err(error)}
            } else {
                worker.start_identity(Some(started+wait)).and_then(|ticket|ticket.identity_until(Some(started+wait)))
            };
            assert_eq!(refused.map_err(|error|error.to_string()),Err("backend still busy; source remains pending".to_string()));
            assert!(started.elapsed()>=wait,"refused before its deadline, after {:?}",started.elapsed());
        }
        release.send(()).unwrap();
        assert_eq!(first.identity_until(None).unwrap(),Some("held".to_string()));
        release.send(()).unwrap();
        let deadline=Some(Instant::now()+GRACE_CEILING);
        let next=worker.start_identity(deadline).unwrap().identity_until(deadline);
        assert_eq!(next.unwrap(),Some("held".to_string()),"a refused submission left the worker busy");
    }
    /// A sink whose first identity answer panics.
    struct Panics(bool);
    impl FactSink for Panics {
        fn incarnation(&mut self)->Result<Option<String>> {
            assert!(std::mem::replace(&mut self.0,true),"the sink panics on its first call");
            Ok(Some("after".into()))
        }
        fn replace(&mut self,_:&str,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retract(&mut self,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retains_history(&self)->bool{false}
    }
    #[tokio::test]
    async fn a_sink_that_panics_gives_the_slot_back_so_the_next_submission_is_answered_at_once() {
        // Under quiescence a slot the panic left taken would be waited on
        // forever; this bound turns that into a failure.
        let bound=Duration::from_secs(10);
        for awaited in [false,true] {
            let worker=Worker::new(Box::new(Panics(false)));
            let first=worker.start_identity(None).unwrap();
            assert_eq!(first.identity_until(None).map_err(|error|error.to_string()),Err("backend identity pending".to_string()));
            let next=if awaited {
                tokio::time::timeout(bound,async {worker.identity_awaitable(None)?.identity_async(None).await}).await.ok()
            } else {
                let (answer,answered)=mpsc::channel();
                let handle=worker.clone();
                std::thread::spawn(move || {let _=answer.send(handle.start_identity(None).and_then(|ticket|ticket.identity_until(None)));});
                tokio::task::spawn_blocking(move || answered.recv_timeout(bound)).await.unwrap().ok()
            };
            let next=next.expect("the next submission waited on a slot the panic left taken").map_err(|error|error.to_string());
            // The worker ended with the panic: the submission finds it gone.
            assert!(matches!(next.as_ref().map_err(String::as_str),Err("backend worker unavailable"|"backend identity pending")),
                "awaited {awaited}: {next:?}");
        }
    }
    /// A sink that counts identity calls, holds the first until released, and
    /// signals when it is dropped, which is when its worker has ended.
    struct Counted {calls:Arc<std::sync::atomic::AtomicUsize>,release:mpsc::Receiver<()>,dropped:mpsc::Sender<()>}
    impl FactSink for Counted {
        fn incarnation(&mut self)->Result<Option<String>> {
            if self.calls.fetch_add(1,std::sync::atomic::Ordering::SeqCst)==0 {let _=self.release.recv();}
            Ok(Some("counted".into()))
        }
        fn replace(&mut self,_:&str,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retract(&mut self,_:&[FactEntry],_:&str)->Result<usize>{Ok(0)}
        fn retains_history(&self)->bool{false}
    }
    impl Drop for Counted {fn drop(&mut self){let _=self.dropped.send(());}}
    #[tokio::test]
    async fn an_awaited_submission_whose_ticket_is_dropped_never_reaches_the_sink() {
        let (release,gate)=mpsc::channel();
        let (dropped,ended)=mpsc::channel();
        let calls=Arc::new(std::sync::atomic::AtomicUsize::new(0));
        let worker=Worker::new(Box::new(Counted {calls:calls.clone(),release:gate,dropped}));
        let first=worker.start_identity(None).unwrap();
        drop(worker.identity_awaitable(None).unwrap());
        release.send(()).unwrap();
        assert_eq!(first.identity_until(None).unwrap(),Some("counted".to_string()));
        drop(worker);
        // The worker ends once no handle on it remains, after any operation
        // still sent to it has run.
        let ended=tokio::task::spawn_blocking(move || ended.recv_timeout(Duration::from_secs(10))).await.unwrap();
        assert!(ended.is_ok(),"a handle on the worker outlived the dropped ticket");
        assert_eq!(calls.load(std::sync::atomic::Ordering::SeqCst),1,"the dropped ticket's operation reached the sink");
    }
    /// Lock the slot once a waiter has parked on it.
    fn parked_lock(slot:&Slot)->std::sync::MutexGuard<'_,bool> {
        loop {
            let taken=slot.taken.lock().unwrap();
            if slot.parked.load(std::sync::atomic::Ordering::SeqCst)>0 {return taken;}
            drop(taken);std::thread::yield_now();
        }
    }
    #[test]
    fn a_blocking_waiter_woken_at_its_deadline_is_refused_and_takes_nothing() {
        let slot=Slot::new();
        let held=slot.try_take().unwrap();
        let at=Instant::now()+Duration::from_millis(50);
        let waiter={let slot=slot.clone();std::thread::spawn(move || slot.take(Some(at)).map(drop))};
        // The waiter cannot run again while this holds the lock, so the slot
        // is given back exactly when the waiter's deadline has passed.
        let mut taken=parked_lock(&slot);
        std::thread::sleep(at.saturating_duration_since(Instant::now()));
        // Given back by hand under the lock `held` would wait on.
        *taken=false;slot.freed.notify_all();drop(taken);std::mem::forget(held);
        assert_eq!(waiter.join().unwrap().map_err(|error|error.to_string()),Err(BUSY.to_string()));
        assert!(slot.try_take().is_some(),"the refused waiter took the slot");
    }
    #[tokio::test]
    async fn an_awaited_waiter_woken_at_its_deadline_is_refused_and_takes_nothing() {
        let slot=Slot::new();
        let held=slot.try_take().unwrap();
        let at=Instant::now()+Duration::from_millis(50);
        let waiter=tokio::spawn({let slot=slot.clone();async move {slot.take_async(Some(at)).await.map(drop)}});
        while slot.parked.load(std::sync::atomic::Ordering::SeqCst)==0 {tokio::task::yield_now().await;}
        // The waiter is polled again only once this test awaits, by which
        // time its deadline has passed and the slot is free.
        std::thread::sleep(at.saturating_duration_since(Instant::now()));
        drop(held);
        assert_eq!(waiter.await.unwrap().map_err(|error|error.to_string()),Err(BUSY.to_string()));
        assert!(slot.try_take().is_some(),"the refused waiter took the slot");
    }
}
```

<a name="chunk-busy-backend-retry"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#busy-backend-retry`</sub>

```rust {#busy-backend-retry file="tests/standalone.rs"}
#[tokio::test]
async fn timed_out_backend_stays_pending_while_next_source_reaches_healthy_sink() {
    use std::sync::Condvar;
    struct Slow { view: MemorySink, gate: Arc<(Mutex<bool>,Condvar)> }
    impl FactSink for Slow {
        fn replace(&mut self, entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
            let mut ready = self.gate.0.lock().unwrap();
            while !*ready { ready = self.gate.1.wait(ready).unwrap(); }
            self.view.replace(entity,facts,cause)
        }
        fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> { self.view.retract(facts,cause) }
        fn retains_history(&self)->bool { false }
    }
    for reverse in [false,true] {
        let root = tempfile::tempdir().unwrap();
        let scratch = tempfile::tempdir().unwrap();
        let state_path = scratch.path().join("state");
        let slow = MemorySink::default(); let healthy = MemorySink::default();
        let gate = Arc::new((Mutex::new(false),Condvar::new()));
        let mut list = vec![
            Backend::new("slow",Slow {view:slow.clone(),gate:gate.clone()}).with_delivery_grace(std::time::Duration::from_millis(20)),
            // The fan-out budget is the longest grace. The gated sink times
            // out at any budget; the healthy one must fit inside it under load.
            Backend::new("healthy",healthy.clone()).with_delivery_grace(std::time::Duration::from_secs(2)),
        ];
        if reverse {list.reverse();}
        let backends = Mutex::new(list);
        for (name,text) in [("a.txt","urn:a=A"),("b.txt","urn:b=B")] {
            let path=root.path().join(name); std::fs::write(&path,text).unwrap();
            lifecycle::apply_path_change(&Lines,&path,&state_path,&backends).await.unwrap();
        }
        let pending = x0k_folio_ingest::checkpoint::load_state(&state_path).unwrap();
        assert_eq!(healthy.facts().len(),2);
        assert!(pending.files.values().all(|file| file.acked_by.contains("healthy") && !file.acked_by.contains("slow")));
        *gate.0.lock().unwrap()=true;gate.1.notify_all();
        let deadline=std::time::Instant::now()+std::time::Duration::from_secs(3);
        while slow.facts().is_empty() && std::time::Instant::now()<deadline {std::thread::yield_now();}
        assert_eq!(slow.facts().len(),1,"busy backend queued a second source");
        drop(backends);
        let restarted=Mutex::new(vec![Backend::new("slow",slow.clone()),Backend::new("healthy",healthy.clone())]);
        lifecycle::reconcile(&mut Lines,root.path(),&state_path,&restarted,None).await.unwrap();
        assert_eq!(slow.facts().len(),2);
        let caught_up=x0k_folio_ingest::checkpoint::load_state(&state_path).unwrap();
        assert!(caught_up.files.values().all(|file|file.acked_by.len()==2));
    }
}
```

A delivery that gives up on a write leaves the worker holding it, and the
next call on that backend follows at once: here a direct sink call, whose
deadline is the thirty-second ceiling. It waits for the held write and then
runs, after it. A direct sink call blocks the thread it is made on for as
long as it waits, so a caller on an async runtime makes it inside
`spawn_blocking`. It can never wait on the runtime it parks: the blocking
path refuses an async backend, and a blocking backend's worker is its own
thread.

<a name="chunk-overrun-then-direct-call"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#overrun-then-direct-call`</sub>

```rust {#overrun-then-direct-call file="tests/standalone.rs"}
#[tokio::test]
async fn a_direct_sink_call_after_an_overrun_delivery_waits_for_the_held_write() {
    struct Overrun { view: MemorySink, order: Arc<Mutex<Vec<String>>>, first: AtomicBool }
    impl FactSink for Overrun {
        fn replace(&mut self, entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
            // The first write outlasts the grace below ten times over.
            if self.first.swap(false,Ordering::SeqCst) { std::thread::sleep(std::time::Duration::from_secs(1)); }
            self.order.lock().unwrap().push(entity.to_string());
            self.view.replace(entity,facts,cause)
        }
        fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> { self.view.retract(facts,cause) }
        fn retains_history(&self)->bool { false }
    }
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state_path = scratch.path().join("state");
    let order = Arc::new(Mutex::new(Vec::new()));
    let backends = Mutex::new(vec![
        Backend::new("slow",Overrun {view:MemorySink::default(),order:order.clone(),first:AtomicBool::new(true)})
            .with_delivery_grace(std::time::Duration::from_millis(100)),
    ]);
    let path=root.path().join("a.txt"); std::fs::write(&path,"urn:a=A").unwrap();
    lifecycle::apply_path_change(&Lines,&path,&state_path,&backends).await.unwrap();
    let abandoned = x0k_folio_ingest::checkpoint::load_state(&state_path).unwrap();
    assert!(abandoned.files.values().all(|file| !file.acked_by.contains("slow")),
        "the delivery gave up on the overrun write");
    let direct = FactEntry {entity:"urn:direct".into(),predicate:"urn:label".into(),
        value:FactValue::Text("D".into()),cause:Some("direct".into())};
    // A direct sink call blocks its thread, so it runs off the runtime's.
    let applied = tokio::task::spawn_blocking(move ||
        backends.lock().unwrap()[0].sink_mut().replace("urn:direct",&[direct],"direct")).await.unwrap();
    assert_eq!(applied.map_err(|error| error.to_string()),Ok(1));
    assert_eq!(*order.lock().unwrap(),vec!["urn:a".to_string(),"urn:direct".to_string()],
        "the held write ran first");
}
```

The same sink under the batch policy is the other half of that test, and it
is the one that pins what a bounded wait costs a closed collection. A sink
slower than the grace does not simply report one source late: the abandoned
write keeps the worker, and the *second* source's wait for it runs out first,
so it is refused before it starts,
and a collection of any size lands with nothing acknowledged. Waiting for
quiescence acknowledges both.

<a name="chunk-quiescent-backend-batch"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#quiescent-backend-batch`</sub>

```rust {#quiescent-backend-batch file="tests/standalone.rs"}
#[tokio::test]
async fn a_backend_slower_than_any_grace_still_acknowledges_every_source_when_waiting() {
    // The Backstage/jj ingest collapse, 2026-09-22: fifteen typed ADRs
    // ending with sixteen pending sources, acknowledged_sources 0 and an
    // empty database, because one source crossed the grace and left the
    // worker busy for every source after it.
    struct Slow { view: MemorySink, delay: std::time::Duration }
    impl FactSink for Slow {
        fn replace(&mut self, entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
            std::thread::sleep(self.delay);
            self.view.replace(entity,facts,cause)
        }
        fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> { self.view.retract(facts,cause) }
        fn retains_history(&self)->bool { false }
    }

    // Bounded: slower than the grace, so the first source is abandoned and
    // the busy worker refuses the rest.
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state_path = scratch.path().join("state");
    let view = MemorySink::default();
    let bounded = Mutex::new(vec![
        Backend::new("slow", Slow { view: view.clone(), delay: std::time::Duration::from_millis(120) })
            .with_delivery_grace(std::time::Duration::from_millis(20)),
    ]);
    for (name,text) in [("a.txt","urn:a=A"),("b.txt","urn:b=B"),("c.txt","urn:c=C")] {
        let path=root.path().join(name); std::fs::write(&path,text).unwrap();
        lifecycle::apply_path_change(&Lines,&path,&state_path,&bounded).await.unwrap();
    }
    let abandoned = x0k_folio_ingest::checkpoint::load_state(&state_path).unwrap();
    assert!(abandoned.files.values().all(|file| !file.acked_by.contains("slow")),
        "a grace shorter than the write acknowledges nothing");

    // Waiting: the same sink, the same delay, every source acknowledged.
    let root = tempfile::tempdir().unwrap();
    let scratch = tempfile::tempdir().unwrap();
    let state_path = scratch.path().join("state");
    let view = MemorySink::default();
    let waiting = Mutex::new(vec![
        Backend::new("slow", Slow { view: view.clone(), delay: std::time::Duration::from_millis(120) })
            .waiting_for_quiescence(),
    ]);
    for (name,text) in [("a.txt","urn:a=A"),("b.txt","urn:b=B"),("c.txt","urn:c=C")] {
        let path=root.path().join(name); std::fs::write(&path,text).unwrap();
        lifecycle::apply_path_change(&Lines,&path,&state_path,&waiting).await.unwrap();
    }
    let settled = x0k_folio_ingest::checkpoint::load_state(&state_path).unwrap();
    assert_eq!(settled.files.len(), 3);
    assert!(settled.files.values().all(|file| file.acked_by.contains("slow")),
        "waiting for the backend acknowledges every source");
    assert_eq!(view.facts().len(), 3);
}
```

The direct paths — `replace_document`, `replace_document_with_prior`,
`retract_document`, and a call on `Backend::sink` — take the same policy.
They once did not: each waited a fixed thirty seconds whatever the backend
had been told, so a quiescent backend whose write outlasted that was
abandoned on exactly the clock it had been configured not to have. The
write below takes longer than those thirty seconds, which makes this the
slowest test in the crate, and it has to: a sink any faster cannot tell a
thirty-second cap from no cap. The time bound is the other half of the
claim — the call returns when the store goes quiet, not a grace period
after it.

<a name="chunk-quiescent-direct-paths"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#quiescent-direct-paths`</sub>

```rust {#quiescent-direct-paths file="tests/standalone.rs"}
#[test]
fn a_closed_ingest_through_the_direct_paths_waits_for_the_store_not_a_clock() {
    struct Slow { view: MemorySink, delay: std::time::Duration }
    impl FactSink for Slow {
        fn replace(&mut self, entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
            std::thread::sleep(self.delay);
            self.view.replace(entity,facts,cause)
        }
        fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> { self.view.retract(facts,cause) }
        fn retains_history(&self)->bool { false }
    }
    // Longer than the thirty seconds the direct paths used to allow.
    let delay = std::time::Duration::from_secs(31);
    let view = MemorySink::default();
    let mut backends = vec![
        Backend::new("slow", Slow { view: view.clone(), delay }).waiting_for_quiescence(),
    ];
    let fact = FactEntry::new("urn:a", "urn:label", FactValue::Text("A".into()));
    let batches = vec![("urn:a".to_string(), vec![fact])];
    let started = std::time::Instant::now();
    let fan_out = x0k_folio_ingest::backend::replace_document(
        &mut backends, &std::collections::BTreeSet::new(), &batches, None, "file-content:a");
    let elapsed = started.elapsed();
    assert!(fan_out.acked.contains("slow"),
        "a quiescent backend's write was abandoned after {elapsed:.1?}, before the store went quiet");
    assert!(elapsed < delay + std::time::Duration::from_secs(5),
        "a {delay:?} write took {elapsed:.1?}: the call waited past the store going quiet");
    assert_eq!(view.facts().len(), 1);
}
```

## Store identity is part of an acknowledgement

The coordinator probes named stores before reusing scan acknowledgements.
An identity change discards only that store's old possible footprint and
replays the current projection. A failed identity read, or loss of an identity
once known, removes its acknowledgement and preserves recovery state. The
identity is checked again at delivery; scan skipping uses the identities read
at the beginning of that pass, not an atomic corpus-wide store snapshot.
Identity probes receive the first third of the overall delivery grace; legacy
reads may use the second third. The remainder stays available for healthy
source writes even when a sibling hangs while reporting its identity.

<a name="chunk-incarnation-regression"></a><sub>[`tests/standalone.rs`](../../crates/x0k-folio-ingest/tests/standalone.rs) · `#incarnation-regression`</sub>

```rust {#incarnation-regression file="tests/standalone.rs"}
#[tokio::test]
async fn identity_failure_and_loss_do_not_reuse_acks_and_new_store_replays_only_itself() {
    use std::sync::atomic::AtomicUsize;
    struct Identified { mode:Arc<AtomicUsize>,writes:Arc<AtomicUsize>,view:MemorySink }
    impl FactSink for Identified {
        fn retains_history(&self)->bool {false}
        fn incarnation(&mut self)->Result<Option<String>> {
            match self.mode.load(Ordering::SeqCst) {
                1=>anyhow::bail!("identity unavailable"),
                2=>Ok(None),
                3=>Ok(Some("new-store".into())),
                _=>Ok(Some("initial-store".into())),
            }
        }
        fn replace(&mut self,entity:&str,facts:&[FactEntry],cause:&str)->Result<usize> {
            self.writes.fetch_add(1,Ordering::SeqCst);
            self.view.replace(entity,facts,cause)
        }
        fn retract(&mut self,facts:&[FactEntry],cause:&str)->Result<usize> {self.view.retract(facts,cause)}
    }
    for reverse in [false,true] {
        let root=tempfile::tempdir().unwrap();
        let checkpoint_dir=tempfile::tempdir().unwrap();
        let checkpoint=checkpoint_dir.path().join("state");
        let source=root.path().join("source.txt");
        std::fs::write(&source,"urn:source=unchanged").unwrap();
        let mode=Arc::new(AtomicUsize::new(0));
        let writes=Arc::new(AtomicUsize::new(0));
        let healthy=Arc::new(AtomicUsize::new(0));
        let mut list=vec![
            Backend::new("replaceable",Identified {mode:mode.clone(),writes:writes.clone(),view:MemorySink::default()}),
            Backend::new("healthy",Identified {mode:Arc::new(AtomicUsize::new(0)),writes:healthy.clone(),view:MemorySink::default()})];
        if reverse {list.reverse();}
        let backends=Mutex::new(list);
        lifecycle::reconcile(&mut Lines,root.path(),&checkpoint,&backends,None).await.unwrap();
        for failed in [1,2] {
            mode.store(failed,Ordering::SeqCst);
            lifecycle::reconcile(&mut Lines,root.path(),&checkpoint,&backends,None).await.unwrap();
            let state=x0k_folio_ingest::checkpoint::load_state(&checkpoint).unwrap();
            assert_eq!(state.files[source.to_str().unwrap()].acked_by.iter().cloned().collect::<Vec<_>>(),vec!["healthy"]);
            assert_eq!(writes.load(Ordering::SeqCst),1);
        }
        mode.store(3,Ordering::SeqCst);
        lifecycle::reconcile(&mut Lines,root.path(),&checkpoint,&backends,None).await.unwrap();
        assert_eq!(writes.load(Ordering::SeqCst),2);
        assert_eq!(healthy.load(Ordering::SeqCst),1);
        let state=x0k_folio_ingest::checkpoint::load_state(&checkpoint).unwrap();
        assert_eq!(state.files[source.to_str().unwrap()].acked_by.len(),2);
        assert_eq!(state.recovery[source.to_str().unwrap()].revisions["replaceable"].incarnation.as_deref(),Some("new-store"));
    }
}
#[tokio::test]
async fn blocked_identity_reserves_time_for_healthy_source_acknowledgement() {
    struct BlockedIdentity(std::sync::mpsc::Receiver<()>);
    impl FactSink for BlockedIdentity {
        fn incarnation(&mut self)->Result<Option<String>> {
            self.0.recv().map_err(|_|anyhow::anyhow!("identity released"))?;
            Ok(Some("blocked".into()))
        }
        fn replace(&mut self,_:&str,_:&[FactEntry],_:&str)->Result<usize> {Ok(0)}
        fn retract(&mut self,_:&[FactEntry],_:&str)->Result<usize> {Ok(0)}
        fn retains_history(&self)->bool {false}
    }
    for reverse in [false,true] {
        let (release,blocked)=std::sync::mpsc::channel();
        let healthy=MemorySink::default();
        // The fan-out budget is the longest grace. The blocked sink times
        // out at any budget; the healthy one must fit inside it under load.
        let mut list=vec![
            Backend::new("blocked",BlockedIdentity(blocked)).with_delivery_grace(std::time::Duration::from_millis(90)),
            Backend::new("healthy",healthy.clone()).with_delivery_grace(std::time::Duration::from_secs(2)),
        ];
        if reverse {list.reverse();}
        let backends=Mutex::new(list);
        let scratch=tempfile::tempdir().unwrap();
        let mut state=lifecycle::IngesterState::default();
        for source in ["urn:first","urn:second"] {
            let desired=Lines.project(Path::new("source.txt"),format!("{source}=value").as_bytes(),"revision").unwrap().unwrap();
            lifecycle::deliver(&mut state,&scratch.path().join("state"),source,&backends,Some(&desired)).await.unwrap();
            assert_eq!(state.files[source].acked_by.iter().cloned().collect::<Vec<_>>(),vec!["healthy"]);
        }
        assert_eq!(healthy.facts().len(),2);
        drop(release);
    }
}

```
