# Canonical HTML: one true serialization

```turtle folio:document
implementation:folio\/html-canonical a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The chokepoint every HTML body passes before it is stored: idempotent normalization, alphabetical attributes, an explicit whitespace policy, and behaviour-bearing markup removed whole." ;
    x0k:concerns "folio", "html", "canonicalization", "normalization", "security" ;
    x0k:cites architecture:editing-transactions,
        implementation:folio\/colophon,
        implementation:folio\/structural,
        implementation:folio\/canonical-patch ;
    x0k:implements design:body-format-isomorphism,
        design:programmable-text-editing ;
    folio:tangleCrate "crates/x0k-folio" ;
    folio:tangleRoot "src/html_canonical.rs" .
```

A folio document may carry an HTML body (`x0k:bodyFormat "html"` in the
header — see [`colophon.md`](colophon.md)). The moment HTML enters a
substrate built on text CRDTs and version control, a problem appears
that markdown never had: HTML has *many* serializations of the same
document. `<br>` and `<br/>`, attribute order, whitespace runs between
tags — all render identically and all diff differently. Store HTML
verbatim and every write churns bytes that mean nothing, the Loro
round-trip drifts, and — the sharper edge — a drive-by `<script>` rides
in with the noise.

The cure is a **canonical form**: this module is the single chokepoint
every HTML body passes through before it is written to Loro or the
working tree. `normalize_html` promises four invariants:

- **Idempotence** — `normalize_html(normalize_html(x)) ==
  normalize_html(x)`. This is the CRDT-facing guarantee: a canonical
  body re-normalized is byte-identical, so writes converge instead of
  ping-ponging.
- **Stable attribute order** — alphabetical by qualified name.
- **A whitespace policy** — preserved verbatim inside `<pre>`/`<code>`,
  collapsed to single spaces elsewhere, no leading/trailing whitespace
  inside non-preformatted blocks.
- **Behavior stripping** — `<script>`, `<form>`, `<input>`, `<iframe>`,
  `<object>`, `<embed>` removed whole; `on*` handlers and inline
  `style` dropped; `javascript:` hrefs dropped. A folio body is
  presentational prose. SVG survives untouched-in-structure (it is
  presentational, not behavioral); themes style via class, which is why
  inline `style` is not sacred.

Parsing is html5ever driving an `RcDom`, fragment-mode rooted at
`<body>` so callers can hand over a bare `<p>...</p>` without a full
`<html>` shell. Serialization is hand-rolled: html5ever's own serializer
does not let us reorder attributes, choose void-element syntax, or
apply the whitespace policy, and the canonical form *is* those choices.

On top of the canonical form sits a small mutation vocabulary
(`CanonicalPatch`), because the editing surfaces need to change a
canonical body without ever handing an editor raw serialized tags. The
carried thread continues here: when a themed HTML rendering of a
decision document is edited in place, the edit arrives as "replace this
visible text span" or "set this attribute" against canonical addresses
— never as string surgery on markup.

<a name="chunk-module-doc"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#module-doc`</sub>

```rust {#module-doc}
//! Canonical HTML normalizer for folio HTML bodies.
//!
//! HTML is an opt-in alternate body format on folio documents
//! (`x0k:bodyFormat "html"`). Storing HTML verbatim would let formatting
//! noise (attribute order, optional slashes on void elements, whitespace
//! runs, drive-by `<script>` insertions) drift the file across writes and
//! break the Loro round-trip. This module is the single chokepoint: every
//! HTML body is run through `normalize_html` before it is written to
//! Loro / the working tree.
//!
//! `normalize_html` returns a canonical form with these invariants:
//!
//! - **Idempotent**: `normalize_html(normalize_html(x)) == normalize_html(x)`
//!   for all valid HTML inputs.
//! - **Stable attribute order**: attributes on each element are sorted
//!   alphabetically by qualified name.
//! - **Whitespace policy**: preserved inside `<pre>` and `<code>`;
//!   collapsed to a single space between text-flow elements elsewhere; no
//!   leading or trailing whitespace inside non-pre blocks.
//! - **Void elements**: written without trailing slash
//!   (`<br>`, not `<br/>`). Standard HTML void element set.
//! - **Behavior stripping**: `<script>`, `<form>`, `<input>`, `<iframe>`,
//!   `<object>`, `<embed>` are removed (element and contents). `on*`
//!   event-handler attributes are dropped. Inline `style` attributes are
//!   dropped (themes apply CSS via class). `href` values starting with
//!   `javascript:` are dropped.
//! - **SVG preserved**: `<svg>` and its descendants are presentational,
//!   not behavioral; their content is normalized (whitespace, attribute
//!   order) but no elements are stripped.

use html5ever::driver::{parse_fragment, ParseOpts};
use html5ever::tendril::TendrilSink;
use html5ever::tree_builder::TreeBuilderOpts;
use html5ever::{ns, LocalName, QualName};
use markup5ever_rcdom::{Handle, Node, NodeData, RcDom};
use std::collections::{BTreeMap, HashSet};

pub use crate::canonical_patch::{
    CanonicalHtmlPatch, CanonicalPatch, CanonicalPatchError, CanonicalTextPoint,
};
```

The three policy sets, as data. Keeping them as `const` slices (rather
than inline matches) makes the security surface reviewable at a glance:

<a name="chunk-policy-sets"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#policy-sets`</sub>

```rust {#policy-sets}
/// Elements removed entirely (open tag, content, close tag) on normalize.
/// These carry behavior or external resource semantics inappropriate for a
/// folio body.
const STRIPPED_ELEMENTS: &[&str] = &["script", "form", "input", "iframe", "object", "embed"];

/// HTML void elements (per the WHATWG spec). Emitted as `<tag ...>` with
/// no trailing slash and no closing tag.
const VOID_ELEMENTS: &[&str] = &[
    "area", "base", "br", "col", "embed", "hr", "img", "input", "keygen", "link", "meta", "param",
    "source", "track", "wbr",
];

/// Tags inside which whitespace is preserved verbatim (no collapse, no
/// trim). Standard HTML pre-formatted contexts.
const PRESERVE_WHITESPACE_ELEMENTS: &[&str] = &["pre", "code"];

/// Storage canonicalization and live editing share structure/attribute rules.
/// Editing preserves decoded text whitespace; it does not select a storage format.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum HtmlTextPolicy {
    Canonical,
    Editing,
}

/// Normalize an HTML body string into the canonical form documented at the
/// module level. Idempotent and self-contained — does not consult the
/// envelope or filesystem.
pub fn normalize_html(input: &str) -> String {
    HtmlTextPolicy::Canonical.normalize_html(input)
}

impl HtmlTextPolicy {
    pub fn normalize_html(self, input: &str) -> String {
        let dom = parse_body_fragment(input);

        serialize_body_fragment(&dom, input.len(), self)
    }
}
```

## Addressing into a canonical body

Editing needs coordinates, and the coordinates are not this module's to
define. The patch vocabulary — `CanonicalPatch`, its `CanonicalTextPoint`
addresses, and `CanonicalPatchError` — lives in
[`canonical-patch.md`](canonical-patch.md), because the same grammar
spans markdown bodies: an editor that says "replace the visible text of
`/p[1]/strong[1]`" must not care which dialect the body is stored in. A
point names an element by a rooted path of `tag[index]` segments
(`/article[1]/p[2]`), a run by ordinal among that element's direct text
children, and a position by byte offset into the decoded run. The
addresses are meaningful against the policy's decoded text. Canonical helpers
retain their storage normalization. `HtmlTextPolicy::Editing` keeps decoded
whitespace and existing inline presentation in the live draft, using the same
parser, structural addresses and patch implementation. Storage normalization
still strips inline styles; event-handler and script filtering applies to both.

This module re-exports the vocabulary under its own name so HTML-side
callers (the renderer-lockstep overlay) see one coherent surface;
`CanonicalHtmlPatch` is the alias those callers spell.

## The space between two words

Alice types `idea`, a space, then `arrives`. Canonicalizing after each key
would remove the space before its following word exists. The retained editor
therefore chooses `HtmlTextPolicy::Editing` for reads, patches and text diffs.
Her trailing space remains part of the draft and Backspace removes that space.
An empty composition editor also needs its inline minimum height: stripping
that presentation while mounting removes the box in which a first caret can
land. `html_empty_composer_accepts_real_pointer_and_first_input` pins this
boundary. The editing projection keeps those styles through text patches;
the canonical storage projection retains its own filtering contract.
The `prose_typing_keeps_spaces_and_a_renderer_owned_caret` mounted regression
pins the input boundary; the renderer maps the preserved text to its own layout.

This is a text policy, not a new serializer or persistence engine. Both paths
strip the same behavior-bearing markup and escape literal text. HTML parsing
still decodes entities and normalizes source line endings. The free canonical
helpers and the storage owner's format remain unchanged; a live draft is not
proof that a save adapter preserves its whitespace.

## The patch API

`apply_canonical_patches` normalizes, parses, applies attribute patches
first (they cannot invalidate text addresses), then text patches, and
re-serializes canonically — so the output of an edit is by construction
in canonical form, and the attribute filter runs on patched values too
(you cannot patch `onclick` back in through the API).

<a name="chunk-apply-patches"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#apply-patches`</sub>

```rust {#apply-patches}
/// Apply canonical HTML patches, attributes first, and return a canonical
/// serialization of the same DOM structure.
pub fn apply_canonical_patches(
    input: &str,
    patches: &[CanonicalPatch],
) -> Result<String, CanonicalPatchError> {
    HtmlTextPolicy::Canonical.apply_patches(input, patches)
}

impl HtmlTextPolicy {
    pub fn apply_patches(self,
        input: &str,
        patches: &[CanonicalPatch],
    ) -> Result<String, CanonicalPatchError> {
        let canonical = self.normalize_html(input);
        let dom = parse_body_fragment(&canonical);

        for patch in patches
            .iter()
            .filter(|patch| matches!(patch, CanonicalPatch::SetAttribute { .. }))
        {
            apply_attribute_patch(&dom, patch)?;
        }
        for patch in patches
            .iter()
            .filter(|patch| matches!(patch, CanonicalPatch::ReplaceVisibleText { .. }))
        {
            apply_text_patch(&dom, patch)?;
        }

        Ok(serialize_body_fragment(&dom, canonical.len(), self))
    }
}

/// Return the decoded contents of one canonical direct text run.
pub fn canonical_text_run(
    input: &str,
    point: &CanonicalTextPoint,
) -> Result<String, CanonicalPatchError> {
    HtmlTextPolicy::Canonical.text_run(input, point)
}

impl HtmlTextPolicy {
    pub fn text_run(self,
        input: &str,
        point: &CanonicalTextPoint,
    ) -> Result<String, CanonicalPatchError> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let index = find_text_run_index(&runs, point)?;
        Ok(text_run_contents(&runs[index]))
    }
}

/// Serialize only the canonical children of an element.
///
/// Hosts use this to remove deterministic rendering chrome without parsing
/// HTML as text. The returned fragment follows the same policy as
/// [`normalize_html`].
pub fn canonical_element_inner_html(
    input: &str,
    element: &str,
) -> Result<String, CanonicalPatchError> {
    HtmlTextPolicy::Canonical.element_inner_html(input, element)
}

impl HtmlTextPolicy {
    /// Resolve one nonempty identity; duplicate IDs are not an address.
    pub fn unique_element_id(self, input: &str, id: &str) -> Option<String> {
        if id.is_empty() { return None; }
        let dom = parse_body_fragment(&self.normalize_html(input));
        let mut found = text_projection(&dom).into_iter()
            .filter(|(_, attrs, _, _)| attrs.get("id").is_some_and(|value| value == id));
        let (path, _, _, _) = found.next()?;
        found.next().is_none().then_some(path)
    }

    /// Read presentation metadata at an address in this source reading.
    pub fn element_attributes(self, input: &str, element: &str) -> Result<BTreeMap<String, String>, CanonicalPatchError> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let node = find_element(&dom, element)
            .ok_or_else(|| CanonicalPatchError::ElementNotFound(element.to_owned()))?;
        let NodeData::Element { attrs, .. } = &node.data else { unreachable!() };
        let attributes = attrs.borrow().iter().map(|attr| (qualified_attr_name(attr), attr.value.to_string())).collect();
        Ok(attributes)
    }

    /// Decode a literal text region, refusing nested markup instead of flattening it.
    pub fn literal_element_text(self, input: &str, element: &str) -> Result<String, CanonicalPatchError> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let node = find_element(&dom, element)
            .ok_or_else(|| CanonicalPatchError::ElementNotFound(element.to_owned()))?;
        let mut text = String::new();
        for child in node.children.borrow().iter() {
            let NodeData::Text { contents } = &child.data else {
                return Err(CanonicalPatchError::InvalidFolio("literal text region contains markup".into()));
            };
            text.push_str(&contents.borrow());
        }
        Ok(text)
    }
}

impl HtmlTextPolicy {
    pub fn element_inner_html(self,
        input: &str,
        element: &str,
    ) -> Result<String, CanonicalPatchError> {
        let canonical = self.normalize_html(input);
        let dom = parse_body_fragment(&canonical);
        let node = find_element(&dom, element)
            .ok_or_else(|| CanonicalPatchError::ElementNotFound(element.to_string()))?;
        let stripped: HashSet<&'static str> = STRIPPED_ELEMENTS.iter().copied().collect();
        let void: HashSet<&'static str> = VOID_ELEMENTS.iter().copied().collect();
        let preserve: HashSet<&'static str> = PRESERVE_WHITESPACE_ELEMENTS.iter().copied().collect();
        let ctx = SerializeCtx {
            stripped: &stripped,
            void: &void,
            preserve: &preserve,
            preserve_all: self == Self::Editing,
            keep_styles: self == Self::Editing,
        };
        let mut out = String::with_capacity(canonical.len());
        for child in node.children.borrow().iter() {
            serialize_inline(&mut out, child, &ctx, ctx.preserve_all, None);
        }
        while !ctx.preserve_all && (out.ends_with(' ') || out.ends_with('\t')) {
            out.pop();
        }
        Ok(out)
    }
}

/// Put two canonical text points in document order and validate their UTF-8
/// offsets against the current canonical body.
pub fn order_canonical_text_points(
    input: &str,
    a: &CanonicalTextPoint,
    b: &CanonicalTextPoint,
) -> Result<(CanonicalTextPoint, CanonicalTextPoint), CanonicalPatchError> {
    HtmlTextPolicy::Canonical.order_points(input, a, b)
}

impl HtmlTextPolicy {
    pub fn order_points(self,
        input: &str,
        a: &CanonicalTextPoint,
        b: &CanonicalTextPoint,
    ) -> Result<(CanonicalTextPoint, CanonicalTextPoint), CanonicalPatchError> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let a_index = find_text_run_index(&runs, a)?;
        let b_index = find_text_run_index(&runs, b)?;
        validate_text_offset(&runs[a_index], a.byte_offset)?;
        validate_text_offset(&runs[b_index], b.byte_offset)?;
        if (a_index, a.byte_offset) <= (b_index, b.byte_offset) {
            Ok((a.clone(), b.clone()))
        } else {
            Ok((b.clone(), a.clone()))
        }
    }
}

/// Read decoded visible text across a canonical span without exposing tag
/// serialization to the caller.
pub fn canonical_text_in_range(
    input: &str,
    a: &CanonicalTextPoint,
    b: &CanonicalTextPoint,
) -> Result<String, CanonicalPatchError> {
    HtmlTextPolicy::Canonical.text_in_range(input, a, b)
}

impl HtmlTextPolicy {
    pub fn text_in_range(self,
        input: &str,
        a: &CanonicalTextPoint,
        b: &CanonicalTextPoint,
    ) -> Result<String, CanonicalPatchError> {
        self.read_text_range(input, a, b, false)
    }

    /// Copy exact object source while retaining displayed coordinates for editing.
    pub fn source_text_in_range(self, input: &str, a: &CanonicalTextPoint,
        b: &CanonicalTextPoint) -> Result<String, CanonicalPatchError>
    {
        self.read_text_range(input, a, b, true)
    }

    fn read_text_range(self, input: &str, a: &CanonicalTextPoint,
        b: &CanonicalTextPoint, source_objects: bool) -> Result<String, CanonicalPatchError>
    {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let a_index = find_text_run_index(&runs, a)?;
        let b_index = find_text_run_index(&runs, b)?;
        validate_text_offset(&runs[a_index], a.byte_offset)?;
        validate_text_offset(&runs[b_index], b.byte_offset)?;
        let ((start_index, start_offset), (end_index, end_offset)) =
            if (a_index, a.byte_offset) <= (b_index, b.byte_offset) {
                ((a_index, a.byte_offset), (b_index, b.byte_offset))
            } else {
                ((b_index, b.byte_offset), (a_index, a.byte_offset))
            };
        let mut text = String::new();
        for (index, run) in runs.iter().enumerate().take(end_index + 1).skip(start_index) {
            let contents = text_run_contents(run);
            let start = if index == start_index { start_offset } else { 0 };
            let end = if index == end_index { end_offset } else { contents.len() };
            let slice = &contents[start..end];
            if source_objects {
                text.push_str(&source_text_slice(&dom, run, slice)?);
            } else { text.push_str(slice); }
        }
        Ok(text)
    }
}
```

A named editing region can change its element shape while retaining its source.
`unique_element_id` resolves that identity only when it occurs once; duplicate
IDs cannot authorize a selection transfer to another field.

## Copying the source of a displayed object

An outlined formula has two text boundaries, although its TeX source contains
many characters. A presentation owner marks its wrapper with
`data-x0k-object-source` and puts one U+FFFC token in a direct text child.
Other child elements carry the drawing; their titles and labels do not become
writing runs. Selection coordinates still address the token. Clipboard output
substitutes its exact source, including delimiters and whitespace. Ordinary
`text_in_range` stays literal for comparison and patch admission.

The annotation describes one reading, not authority or durable storage. The
attachment must check that reading and reconcile edits with its source owner.
Syntax recognition and rendering are absent here. Removing the token removes
its source from copied text; replacement text copies literally. An empty wrapper
remains a caret target while the owner prepares the next projection. More than
one token in a wrapper is ambiguous and refused.

<a name="chunk-source-object-text"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#source-object-text`</sub>

```rust {#source-object-text}
/// A projection owner supplies this annotation; drawing descendants are opaque.
pub const OBJECT_SOURCE_ATTRIBUTE: &str = "data-x0k-object-source";
fn object_source(node: &Handle) -> Option<String> {
    let NodeData::Element { attrs, .. } = &node.data else { return None; };
    attrs.borrow().iter().find(|attr| attr.name.local.as_ref() == OBJECT_SOURCE_ATTRIBUTE)
        .map(|attr| attr.value.to_string())
}
```

Only a selected token expands. Unicode boundary checks on the shared range reader
prevent a partial token from supplying a partial TeX expression. Source is decoded
once as an attribute value and returned as text, never parsed as more markup.

<a name="chunk-source-object-text-2"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#source-object-text` · continues</sub>

```rust {#source-object-text}
fn source_text_slice(dom: &RcDom, run: &CanonicalTextRun, slice: &str)
    -> Result<String, CanonicalPatchError>
{
    let Some(element) = find_element(dom, &run.point.element) else { return Ok(slice.into()); };
    let Some(source) = object_source(&element) else { return Ok(slice.into()); };
    let count: usize = element.children.borrow().iter().filter_map(|child|
        if let NodeData::Text { contents } = &child.data { Some(contents.borrow().matches('\u{fffc}').count()) } else { None }).sum();
    if count > 1 || count == 1 && source.is_empty() {
        return Err(CanonicalPatchError::InvalidFolio("ambiguous or empty object source".into()));
    }
    Ok(slice.replace('\u{fffc}', &source))
}
```

The same token can therefore participate in ordinary selection, copy and cut.
The representation does not itself provide painted geometry or a source-reveal
interaction; those belong to the renderer and the attachment respectively.


At an intact object's edge, ordinary insertion belongs to adjacent prose. The
writing codec supplies empty spans where there is no prose yet. We relocate a
collapsed insertion to the immediately neighboring literal run within the same
parent, never into the object marker or across a block boundary. The caller still
checks the destination's editing region. If no such run exists, source reentry
or a structural command is required; refusing preserves both source and caret.

<a name="chunk-source-object-text-3"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#source-object-text` · continues</sub>

```rust {#source-object-text}
impl HtmlTextPolicy {
    /// Resolve ordinary typing at an object edge without changing its marker.
    pub fn text_insertion_point(self,input:&str,point:&CanonicalTextPoint)
        -> Result<CanonicalTextPoint,CanonicalPatchError>
    {
        let dom=parse_body_fragment(&self.normalize_html(input));
        let runs=canonical_text_runs(&dom);let index=find_text_run_index(&runs,point)?;
        validate_text_offset(&runs[index],point.byte_offset)?;
        let node=find_element(&dom,&point.element).ok_or_else(||CanonicalPatchError::ElementNotFound(point.element.clone()))?;
        if object_source(&node).is_none() || text_run_contents(&runs[index])!="\u{fffc}" {return Ok(point.clone());}
        let missing=||CanonicalPatchError::InvalidFolio("the object edge has no adjacent literal insertion run".into());
        let before=point.byte_offset==0;
        let neighbor=if before {index.checked_sub(1)} else {index.checked_add(1)}.and_then(|index|runs.get(index)).ok_or_else(missing)?;
        let parent=point.element.rsplit_once('/').map(|(parent,_)|parent).unwrap_or_default();
        let target=find_element(&dom,&neighbor.point.element).ok_or_else(missing)?;
        let inline_sibling=neighbor.point.element.rsplit_once('/').is_some_and(|(path,_)|path==parent)
            && matches!(&target.data,NodeData::Element {name,..} if matches!(name.local.as_ref(),"span"|"em"|"strong"|"b"|"i"|"u"|"s"|"code"|"a"|"small"|"sub"|"sup"|"mark"));
        if neighbor.point.element!=parent && !inline_sibling {return Err(missing());}
        let text=text_run_contents(neighbor);
        if object_source(&target).is_some() && text.contains('\u{fffc}') {return Err(missing());}
        let mut insertion=neighbor.point.clone();insertion.byte_offset=if before {text.len()} else {0};Ok(insertion)
    }
}
```

## Retaining a live rendering while text changes

An edit to the decision's prose must leave its live illustration running.
We compare the canonical bodies before and after the edit, returning only
changed direct text children. Positions count intervening child elements:
empty text can disappear without moving an inline emphasis element.

<a name="chunk-describe-text-changes"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#describe-text-changes`</sub>

```rust {#describe-text-changes}
/// A direct text child, located between an element's child elements.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CanonicalTextChild {
    pub before_element: usize,
    pub text: String,
}

/// A text-only change; child elements and their attributes stay intact.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CanonicalElementTextChange {
    pub element: String,
    pub child_elements: Vec<String>,
    pub before: Vec<CanonicalTextChild>,
    pub after: Vec<CanonicalTextChild>,
}

```

The entire element structure and attributes must agree. A change outside
text is refused before a renderer sees a transaction. Direct body text has
no retained element identity, so changing or moving it is also refused.
This boundary is a
canonical **body**, not a whole authored page: scripts, page declarations,
and presentation styles cannot round-trip through body normalization.

<a name="chunk-compare-text-projections"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#compare-text-projections`</sub>

```rust {#compare-text-projections}
/// Compare canonical body fragments without confusing serialized markup
/// with decoded text. Reject structural/attribute changes as a whole.
/// This is not a whole-page serializer: page bindings and scripts belong
/// outside the canonical body that owns these text runs.
pub fn canonical_text_changes(before: &str, after: &str) -> Result<Vec<CanonicalElementTextChange>, CanonicalPatchError> {
    HtmlTextPolicy::Canonical.text_changes(before, after)
}

impl HtmlTextPolicy {
    pub fn text_changes(self, before: &str, after: &str) -> Result<Vec<CanonicalElementTextChange>, CanonicalPatchError> {
        if before == after {
            return Ok(Vec::new());
        }
        let before = parse_body_fragment(&self.normalize_html(before));
        let after = parse_body_fragment(&self.normalize_html(after));
        if body_text(&before) != body_text(&after) {
            return Err(CanonicalPatchError::InvalidFolio("direct body text has no retained element identity".into()));
        }
        let before = text_projection(&before);
        let after = text_projection(&after);
        if before.len() != after.len() || before.iter().zip(&after).any(|(a, b)| a.0 != b.0 || a.1 != b.1 || a.2 != b.2) {
            return Err(CanonicalPatchError::InvalidFolio("visible-text edits cannot change element structure or attributes".into()));
        }
        Ok(before.into_iter().zip(after).filter_map(|(a, b)| {
            (a.3 != b.3).then_some(CanonicalElementTextChange {
                element: a.0, child_elements: a.2, before: a.3, after: b.3,
            })
        }).collect())
    }
}

```

The projection retains element paths, attributes, child tags and decoded
text. A renderer checks the old text against its retained nodes before any
mutation, so a guest's concurrent text change cannot be silently overwritten.
Disclosure controls admit only boolean `aria-expanded` changes beside the data
attributes. Opening a menu can retain the document without granting arbitrary
attribute edits or restarting a bound figure.

<a name="chunk-project-text-children"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#project-text-children`</sub>

```rust {#project-text-children}
/// A data or disclosure-state change on an otherwise unchanged canonical element.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CanonicalMetadataChange {
    pub element: String,
    pub name: String,
    pub before: Option<String>,
    pub after: Option<String>,
}

impl HtmlTextPolicy {
    /// Reading/provenance metadata can refresh without replacing the document.
    /// Text and structure remain fixed; only data attributes and boolean disclosure state change.
    pub fn metadata_changes(self, before: &str, after: &str) -> Result<Vec<CanonicalMetadataChange>, CanonicalPatchError> {
        let before = parse_body_fragment(&self.normalize_html(before));
        let after = parse_body_fragment(&self.normalize_html(after));
        if body_text(&before) != body_text(&after) {
            return Err(CanonicalPatchError::InvalidFolio("metadata cannot change body text".into()));
        }
        let before = text_projection(&before);
        let after = text_projection(&after);
        if before.len() != after.len() || before.iter().zip(&after).any(|(a,b)| a.0 != b.0 || a.2 != b.2 || a.3 != b.3) {
            return Err(CanonicalPatchError::InvalidFolio("metadata cannot change text or structure".into()));
        }
        let mut changes = Vec::new();
        for (a,b) in before.into_iter().zip(after) {
            let names: std::collections::BTreeSet<_> = a.1.keys().chain(b.1.keys()).collect();
            for name in names {
                if a.1.get(name) == b.1.get(name) { continue; }
                let disclosure = name == "aria-expanded" && [a.1.get(name),b.1.get(name)]
                    .into_iter().flatten().all(|value| matches!(value.as_str(),"true"|"false"));
                if (!name.starts_with("data-") && !disclosure) || name.contains(':') {
                    return Err(CanonicalPatchError::InvalidFolio("retained metadata requires data attributes or boolean disclosure state".into()));
                }
                changes.push(CanonicalMetadataChange { element:a.0.clone(), name:name.clone(),
                    before:a.1.get(name).cloned(), after:b.1.get(name).cloned() });
            }
        }
        Ok(changes)
    }
}

type TextProjection = (String, BTreeMap<String, String>, Vec<String>, Vec<CanonicalTextChild>);

fn body_text(dom: &RcDom) -> Vec<(usize, String)> {
    let mut text = Vec::new();
    for child in dom.document.children.borrow().iter() {
        if matches!(&child.data, NodeData::Element { name, .. } if name.local.as_ref() == "html") {
            for (index, direct) in child.children.borrow().iter().enumerate() {
                if let NodeData::Text { contents } = &direct.data {
                    text.push((index, contents.borrow().to_string()));
                }
            }
        }
    }
    text
}


fn text_projection(dom: &RcDom) -> Vec<TextProjection> {
    fn collect(node: &Handle, parent: &str, out: &mut Vec<TextProjection>) {
        let mut indexes = BTreeMap::<String, usize>::new();
        for child in node.children.borrow().iter() {
            let NodeData::Element { name, attrs, .. } = &child.data else { continue };
            let tag = name.local.to_string();
            let index = indexes.entry(tag.clone()).or_default();
            *index += 1;
            let path = format!("{parent}/{tag}[{index}]");
            let mut elements = Vec::new();
            let mut text = Vec::new();
            for direct in child.children.borrow().iter() {
                match &direct.data {
                    NodeData::Element { name, .. } => elements.push(name.local.to_string()),
                    NodeData::Text { contents } => text.push(CanonicalTextChild { before_element: elements.len(), text: contents.borrow().to_string() }),
                    _ => {}
                }
            }
            let attrs = attrs.borrow().iter().map(|a| (qualified_attr_name(a), a.value.to_string())).collect();
            out.push((path.clone(), attrs, elements, text));
            collect(child, &path, out);
        }
    }
    let mut out = Vec::new();
    for child in dom.document.children.borrow().iter() {
        if matches!(&child.data, NodeData::Element { name, .. } if name.local.as_ref() == "html") {
            collect(child, "", &mut out);
        }
    }
    out
}
```

## Working within one block of a long page

A year of journal is one page of about a thousand blocks, and a keystroke
changes one of them. Parsing the whole page to place one character costs
the same as parsing a year. The functions above that address one element
can do their work on that element's block alone.

A page's blocks are not always its top-level elements: a markdown page's
rendering sits inside one editable region, `<div contenteditable="true">`.
The blocks are the elements at the first level with more than one element,
going down through each element that is the only one at its level. A
block's work is done on a fragment: the block between the open and close
tags of the elements around it. Its ancestors' attributes are then there
to read (the editable region is one), and a block parses inside the same
elements as in its page. A block serializes the same in the fragment as in
its page: its output starts with `<`, and the collapse of its text starts
again after each `>`. In the fragment each element around the block is
`[1]`, as it is in the page, being the only one at its level; only the
block's own index is spelled differently (`/div[1]/p[57]` in the page,
`/div[1]/p[1]` in the fragment).

The blocks are read from the serialization's bytes, not parsed. That reads
true only for a body this policy wrote: an output of `normalize_html` or
`apply_patches`. A body from elsewhere may parse into other elements than
its tags suggest (a `<div>` inside a `<p>` closes the `<p>`), so a caller
uses these only on what it knows the policy wrote. The bytes of such a
body still refuse to read when they could hold markup in text (a raw-text
element) or do not close what they open, and the caller works on the whole
page.

<a name="chunk-serialized-blocks"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#serialized-blocks`</sub>

```rust {#serialized-blocks}
/// One block of a body this policy serialized: its bytes, and the path
/// that names it there (`/div[1]/p[3]`).
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CanonicalBlock {
    pub head: String,
    pub range: std::ops::Range<usize>,
}

/// Elements whose serialized text may hold `<` unescaped.
const RAW_TEXT_ELEMENTS: &[&str] = &["style", "noscript", "xmp", "noembed", "noframes", "plaintext"];

/// Reads the elements of serialized bytes down to `levels` deep, giving
/// each one's depth, tag, index among its parent's children of that tag,
/// bytes, and where its open tag ends, as each closes. `None` when the
/// bytes do not read as a serialization.
fn read_elements(body: &str, levels: usize, mut each: impl FnMut(usize, &str, usize, std::ops::Range<usize>, usize)) -> Option<()> {
    let bytes = body.as_bytes();
    // The tag counts among the children of the element open at each depth.
    let mut counts: Vec<BTreeMap<&str, usize>> = Vec::new();
    // Each open element: its tag, where it starts, where its open tag ends,
    // and its index.
    let mut open: Vec<(&str, usize, usize, usize)> = Vec::new();
    let mut at = 0;
    while let Some(found) = body[at..].find('<') {
        let lt = at + found;
        let (depth, name, start, opened, index) = if bytes.get(lt + 1) == Some(&b'/') {
            let end = lt + 2 + body[lt + 2..].find('>')?;
            let (name, start, opened, index) = open.pop()?;
            if name != &body[lt + 2..end] { return None; }
            at = end + 1;
            counts.truncate(open.len() + 1);
            (open.len(), name, start, opened, index)
        } else {
            let name_end = lt + 1 + body[lt + 1..].find([' ', '>'])?;
            let name = &body[lt + 1..name_end];
            if name.is_empty() || name.starts_with(['!', '?', '/']) || RAW_TEXT_ELEMENTS.contains(&name) { return None; }
            // Attributes are ` key="value"`, and a value holds no `"`.
            let mut cursor = name_end;
            while bytes.get(cursor)? == &b' ' {
                let quote = cursor + body[cursor..].find("=\"")? + 2;
                cursor = quote + body[quote..].find('"')? + 1;
            }
            if bytes.get(cursor)? != &b'>' { return None; }
            at = cursor + 1;
            let depth = open.len();
            let index = if depth < levels {
                if counts.len() <= depth { counts.resize_with(depth + 1, BTreeMap::new); }
                let index = counts[depth].entry(name).or_default();
                *index += 1;
                *index
            } else { 0 };
            if !VOID_ELEMENTS.contains(&name) { open.push((name, lt, at, index)); continue; }
            (depth, name, lt, at, index)
        };
        if depth < levels { each(depth, name, index, start..at, opened); }
    }
    open.is_empty().then_some(())
}

/// A serialized body's blocks, and the open tags of the elements around
/// them, outermost first.
struct Layout {
    around: Vec<(String, std::ops::Range<usize>)>,
    blocks: Vec<(String, usize, std::ops::Range<usize>)>,
}

/// Goes down through each element that is the only one at its level and
/// holds others, to the first level with more than one. One reading sees
/// two levels, which is as deep as a page in one editable region goes.
fn read_layout(body: &str) -> Option<Layout> {
    let mut layout = Layout { around: Vec::new(), blocks: Vec::new() };
    let mut level = 0..body.len();
    loop {
        let (mut tops, mut children) = (Vec::new(), Vec::new());
        read_elements(&body[level.clone()], 2, |depth, name, index, bytes, opened| {
            let element = (name.to_owned(), index, bytes.start + level.start..bytes.end + level.start, opened + level.start);
            if depth == 0 { tops.push(element) } else { children.push(element) }
        })?;
        let block = |elements: Vec<(String, usize, std::ops::Range<usize>, usize)>| elements.into_iter().map(|(name, index, range, _)| (name, index, range)).collect();
        let [(name, _, range, opened)] = tops.as_slice() else { layout.blocks = block(tops); return Some(layout) };
        if VOID_ELEMENTS.contains(&name.as_str()) || children.is_empty() { layout.blocks = block(tops); return Some(layout); }
        layout.around.push((name.clone(), range.start..*opened));
        if children.len() > 1 { layout.blocks = block(children); return Some(layout); }
        // Its one element is alone too: read inside it again.
        level = *opened..range.end - name.len() - 3;
    }
}

impl Layout {
    /// The path of the elements around the blocks (`/div[1]`).
    fn around_path(&self) -> String {
        self.around.iter().map(|(name, _)| format!("/{name}[1]")).collect()
    }
}

impl HtmlTextPolicy {
    /// The blocks of `body`, which this policy serialized, read from its
    /// bytes without parsing it; `None` when they do not read as one.
    pub fn serialized_blocks(self, body: &str) -> Option<Vec<CanonicalBlock>> {
        let layout = read_layout(body)?;
        let around = layout.around_path();
        Some(layout.blocks.into_iter().map(|(name, index, range)| CanonicalBlock { head: format!("{around}/{name}[{index}]"), range }).collect())
    }
}
```

A scope is the block that holds one path, as its fragment, with the path's
two spellings. A caller reads, patches and compares `html()` with local
paths, turns what comes back global, and splices an edited fragment into
the page. The spliced page is what `apply_patches` on the whole page would
have written. A path naming one of the elements around the block is the
same in both spellings, so the editable region found in a fragment is the
page's. An inline element as a block has no scope: the reads around a
caret in an emptied inline element or at an object's edge look at the text
beside it, in its parent, which a fragment does not hold.

<a name="chunk-canonical-scope"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#canonical-scope`</sub>

```rust {#canonical-scope}
/// Elements the reads around a caret treat as inline: their neighbours
/// are their parent's.
const INLINE_ELEMENTS: &[&str] = &["span", "em", "strong", "b", "i", "u", "s", "code", "a", "small", "sub", "sup", "mark"];

/// A body this policy serialized, narrowed to the block that holds one
/// path. Work on `html()` with `local` paths stands for the same work on
/// the whole body.
#[derive(Clone, Debug)]
pub struct CanonicalScope<'a> {
    body: &'a str,
    block: CanonicalBlock,
    local_head: String,
    /// The block between the open and close tags of the elements around it.
    fragment: String,
    open: std::ops::Range<usize>,
}

impl HtmlTextPolicy {
    /// The block of `body`, which this policy serialized, that holds
    /// `element`; `None` when the bytes do not read, no block holds the
    /// path, or the block is an inline element.
    pub fn scope<'a>(self, body: &'a str, element: &str) -> Option<CanonicalScope<'a>> {
        let layout = read_layout(body)?;
        let around = layout.around_path();
        let (name, index, range) = layout.blocks.iter().find(|(name, index, _)| {
            let head = format!("{around}/{name}[{index}]");
            element.strip_prefix(head.as_str()).is_some_and(|rest| rest.is_empty() || rest.starts_with('/'))
        })?;
        if INLINE_ELEMENTS.contains(&name.as_str()) { return None; }
        Some(CanonicalScope::of(body, &layout, name, *index, range.clone()))
    }

    /// Every block of `body`, which this policy serialized, as a scope to
    /// read in, from one reading of its bytes; `None` when they do not read
    /// as one. An inline block is among them: reading in it is the page's
    /// reading, and only an edit needs the text beside it.
    pub fn scopes(self, body: &str) -> Option<Vec<CanonicalScope<'_>>> {
        let layout = read_layout(body)?;
        Some(layout.blocks.iter().map(|(name, index, range)| CanonicalScope::of(body, &layout, name, *index, range.clone())).collect())
    }
}

impl<'a> CanonicalScope<'a> {
    /// The block `name[index]` at `range` of `body`, among `layout`'s blocks.
    fn of(body: &'a str, layout: &Layout, name: &str, index: usize, range: std::ops::Range<usize>) -> Self {
        let around = layout.around_path();
        let opens: String = layout.around.iter().map(|(_, open)| &body[open.clone()]).collect();
        let closes: String = layout.around.iter().rev().map(|(name, _)| format!("</{name}>")).collect();
        CanonicalScope {
            body,
            block: CanonicalBlock { head: format!("{around}/{name}[{index}]"), range: range.clone() },
            local_head: format!("{around}/{name}[1]"),
            fragment: format!("{opens}{}{closes}", &body[range]),
            open: 0..opens.len(),
        }
    }
}

impl CanonicalScope<'_> {
    /// The block between the open and close tags of the elements around it.
    pub fn html(&self) -> &str {
        &self.fragment
    }

    pub fn block(&self) -> &CanonicalBlock {
        &self.block
    }

    /// `path` as the fragment spells it; `None` outside the block.
    pub fn local(&self, path: &str) -> Option<String> {
        rebased(path, &self.block.head, &self.local_head)
    }

    /// A path the fragment spells, as the page spells it.
    pub fn global(&self, path: &str) -> String {
        rebased(path, &self.local_head, &self.block.head).unwrap_or_else(|| path.to_owned())
    }

    pub fn local_point(&self, point: &CanonicalTextPoint) -> Option<CanonicalTextPoint> {
        Some(CanonicalTextPoint::new(self.local(&point.element)?, point.text_run, point.byte_offset))
    }

    pub fn global_point(&self, point: &CanonicalTextPoint) -> CanonicalTextPoint {
        CanonicalTextPoint::new(self.global(&point.element), point.text_run, point.byte_offset)
    }

    /// The page with this block replaced by the block of an edited
    /// `fragment`; `None` when the fragment's elements around the block
    /// changed.
    pub fn splice(&self, fragment: &str) -> Option<String> {
        let closes = &self.fragment[self.open.end + self.block.range.len()..];
        let block = fragment.strip_prefix(&self.fragment[self.open.clone()])?.strip_suffix(closes)?;
        let range = &self.block.range;
        let mut page = String::with_capacity(self.body.len() - range.len() + block.len());
        page.push_str(&self.body[..range.start]);
        page.push_str(block);
        page.push_str(&self.body[range.end..]);
        Some(page)
    }
}
```

Two serialized bodies compare block by block. When both read, name the
same blocks in the same order and agree on every byte outside them, the
blocks whose bytes differ are the change. Only those are parsed and
compared, each in its fragment, and their text changes are named as the
page names them. Otherwise the whole bodies are compared, so a change of
structure is refused exactly as `text_changes` refuses it. A comparison
(`compare_blocks`) keeps both layouts, so a caller that wants the changed
blocks and their text changes reads each body once.

<a name="chunk-serialized-text-changes"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#serialized-text-changes`</sub>

```rust {#serialized-text-changes}
/// How two bodies this policy serialized differ, when they differ only
/// inside the same blocks: both layouts, read once, and which blocks differ.
pub struct BlockComparison<'a> {
    before: &'a str,
    after: &'a str,
    old: Layout,
    new: Layout,
    differ: Vec<usize>,
}

impl HtmlTextPolicy {
    /// Compares two bodies this policy serialized block by block; `None` when
    /// they do not differ only inside the same blocks.
    pub fn compare_blocks<'a>(self, before: &'a str, after: &'a str) -> Option<BlockComparison<'a>> {
        let (old, new) = (read_layout(before)?, read_layout(after)?);
        /// The bytes before the block at `at`, after the one before it.
        fn between<'a>(body: &'a str, layout: &Layout, at: usize) -> &'a str {
            let start = at.checked_sub(1).map_or(0, |previous| layout.blocks[previous].2.end);
            let end = layout.blocks.get(at).map_or(body.len(), |block| block.2.start);
            &body[start..end]
        }
        let aligned = !old.blocks.is_empty() && old.blocks.len() == new.blocks.len()
            && old.blocks.iter().zip(&new.blocks).all(|(a, b)| a.0 == b.0 && a.1 == b.1)
            && (0..=old.blocks.len()).all(|at| between(before, &old, at) == between(after, &new, at));
        let differ = aligned.then(|| (0..old.blocks.len()).filter(|&at| before[old.blocks[at].2.clone()] != after[new.blocks[at].2.clone()]).collect())?;
        Some(BlockComparison { before, after, old, new, differ })
    }

    /// The blocks of two bodies this policy serialized whose bytes differ,
    /// before and after; `None` when the bodies do not differ only inside
    /// the same blocks.
    pub fn changed_blocks(self, before: &str, after: &str) -> Option<Vec<(CanonicalBlock, CanonicalBlock)>> {
        Some(self.compare_blocks(before, after)?.changed())
    }

    /// `text_changes` for two bodies this policy serialized, parsing only
    /// the blocks whose bytes differ.
    pub fn serialized_text_changes(self, before: &str, after: &str) -> Result<Vec<CanonicalElementTextChange>, CanonicalPatchError> {
        match self.compare_blocks(before, after) {
            Some(comparison) => comparison.text_changes(self),
            None => self.text_changes(before, after),
        }
    }
}

impl BlockComparison<'_> {
    /// The blocks whose bytes differ, before and after.
    pub fn changed(&self) -> Vec<(CanonicalBlock, CanonicalBlock)> {
        self.differ.iter().map(|&at| {
            let block = |layout: &Layout| {
                let (name, index, range) = &layout.blocks[at];
                CanonicalBlock { head: format!("{}/{name}[{index}]", layout.around_path()), range: range.clone() }
            };
            (block(&self.old), block(&self.new))
        }).collect()
    }

    /// The text changes, each read in its block's fragment and named as the
    /// page names it.
    pub fn text_changes(&self, policy: HtmlTextPolicy) -> Result<Vec<CanonicalElementTextChange>, CanonicalPatchError> {
        let mut changes = Vec::new();
        for &at in &self.differ {
            let scope = |body, layout: &Layout| {
                let (name, index, range) = &layout.blocks[at];
                CanonicalScope::of(body, layout, name, *index, range.clone())
            };
            let (was, now) = (scope(self.before, &self.old), scope(self.after, &self.new));
            for mut change in policy.text_changes(was.html(), now.html())? {
                change.element = was.global(&change.element);
                changes.push(change);
            }
        }
        Ok(changes)
    }
}
```

The tests hold the block path to the whole-page path on a page with what
a journal holds and the markup a scan must read past: an attribute value
with `<` and `>`, escaped text, a void element, preformatted text, nested
editable regions and SVG; on the same page inside an editable region, as
a markdown page sits; and inside a section in that region, two levels a
reading goes down through. Every text point's block names it as the parse
does, and a character placed, a run read and a region found through its
fragment are what the whole page gives.

<a name="chunk-serialized-blocks-tests"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#serialized-blocks-tests`</sub>

```rust {#serialized-blocks-tests}
#[cfg(test)]
mod serialized_block_tests {
    use super::*;

    #[test]
    fn a_split_replaces_one_block_by_two_and_keeps_the_rest() {
        let before = "<div contenteditable=\"true\"><h2>Day</h2><p>AB</p><p>C</p></div>";
        let after = "<div contenteditable=\"true\"><h2>Day</h2><p>A</p><p>B</p><p>C</p></div>";
        let change = HtmlTextPolicy::Editing.block_list_change(before, after).expect("a change of whole blocks");
        assert_eq!(change.parent, "/div[1]");
        assert_eq!(change.before, ["/div[1]/h2[1]", "/div[1]/p[1]", "/div[1]/p[2]"]);
        let paragraph = |text: &str| CanonicalBlockItem::Insert(CanonicalFragment::Element {
            tag: "p".into(), namespace: "http://www.w3.org/1999/xhtml".into(), attributes: BTreeMap::new(),
            children: vec![CanonicalFragment::Text(text.into())],
        });
        assert_eq!(change.after, [CanonicalBlockItem::Retain("/div[1]/h2[1]".into()), paragraph("A"), paragraph("B"), CanonicalBlockItem::Retain("/div[1]/p[2]".into())]);
        assert_eq!(change.retained_path("/div[1]/p[2]").as_deref(), Some("/div[1]/p[3]"), "a kept block's path follows it");
        assert_eq!(change.retained_path("/div[1]/p[1]"), None, "a replaced block has no path after");
        // The join back, an added block at the end, a block taken out.
        assert!(HtmlTextPolicy::Editing.block_list_change(after, before).is_some());
        let added = "<div contenteditable=\"true\"><h2>Day</h2><p>AB</p><p>C</p><p>D</p></div>";
        let change = HtmlTextPolicy::Editing.block_list_change(before, added).expect("an added block");
        assert_eq!(change.after.len(), 4);
        assert!(HtmlTextPolicy::Editing.block_list_change(added, before).is_some());
    }

    #[test]
    fn a_change_outside_whole_blocks_is_refused() {
        let before = "<div contenteditable=\"true\"><p>A</p><p>B</p></div>";
        assert!(HtmlTextPolicy::Editing.block_list_change(before, before).is_none(), "no change");
        assert!(HtmlTextPolicy::Editing.block_list_change(before, "<div contenteditable=\"false\"><p>A</p><p>C</p></div>").is_none(), "the element around the blocks changed");
        assert!(HtmlTextPolicy::Editing.block_list_change(before, "<div contenteditable=\"true\"><p>A</p>x<p>C</p></div>").is_none(), "text between blocks");
    }

    const PAGE: &str = "<h2 id=\"d1\">Day 1</h2>\n<p>We walked <em>along</em> the river, <a href=\"x0k:a?b=1&amp;c=2\" title=\"a > b < c\">here</a>.</p>\n<ul><li>one</li><li>two <strong>bold</strong></li></ul><hr><p contenteditable=\"true\" data-x0k-entry=\"e1\">Then &lt;tags&gt; in text.</p><pre><code>let x = 1;\n  y</code></pre><div class=\"transclusion\" contenteditable=\"false\"><div contenteditable=\"true\" data-x0k-excerpt=\"x0k:j/e\"><p>Inner</p></div></div><svg viewBox=\"0 0 1 1\"><clipPath id=\"c\"><rect></rect></clipPath></svg><p>Last.</p>";

    /// The page as it is, inside an editable region, and inside a section
    /// inside that region, under both policies, with the path of the
    /// elements around its blocks.
    fn pages() -> Vec<(HtmlTextPolicy, String, &'static str)> {
        let mut pages = Vec::new();
        for policy in [HtmlTextPolicy::Canonical, HtmlTextPolicy::Editing] {
            pages.push((policy, policy.normalize_html(PAGE), ""));
            pages.push((policy, policy.normalize_html(&format!("<div contenteditable=\"true\">{PAGE}</div>")), "/div[1]"));
            pages.push((policy, policy.normalize_html(&format!("<div contenteditable=\"true\"><section>{PAGE}</section></div>")), "/div[1]/section[1]"));
        }
        pages
    }

    #[test]
    fn the_blocks_of_a_serialized_body_are_the_elements_inside_its_lone_wrappers() {
        for (policy, page, around) in pages() {
            let blocks = policy.serialized_blocks(&page).expect("a serialized body reads");
            let expected: Vec<String> = text_projection(&parse_body_fragment(&page)).into_iter().map(|(path, ..)| path)
                .filter(|path| path.rsplit_once('/').is_some_and(|(parent, _)| parent == around)).collect();
            assert_eq!(blocks.iter().map(|block| block.head.clone()).collect::<Vec<_>>(), expected, "{policy:?} in {around:?}");
            let scopes = policy.scopes(&page).expect("a serialized body reads");
            assert_eq!(scopes.iter().map(|scope| scope.block().clone()).collect::<Vec<_>>(), blocks, "one reading gives every block");
            for scope in &scopes {
                assert_eq!(policy.normalize_html(scope.html()), scope.html(), "a block serializes the same in its fragment");
                if let Some(alone) = policy.scope(&page, &scope.block().head) { assert_eq!(alone.html(), scope.html()); }
            }
        }
    }

    #[test]
    fn serialized_text_changes_are_the_whole_page_s_text_changes() {
        for (policy, page, around) in pages() {
            for (point, text) in policy.text_points(&page) {
                let first = text.char_indices().nth(1).map_or(text.len(), |(at, _)| at);
                for (start, end, replacement) in [(text.len(), text.len(), "x"), (0, first, "")] {
                    let at = |offset| CanonicalTextPoint::new(&point.element, point.text_run, offset);
                    let patch = CanonicalPatch::ReplaceVisibleText { start: at(start), end: at(end), replacement: replacement.into() };
                    let Ok(after) = policy.apply_patches(&page, &[patch]) else { continue };
                    assert_eq!(policy.serialized_text_changes(&page, &after), policy.text_changes(&page, &after), "{policy:?} in {around:?} at {point:?}");
                }
            }
            let renamed = page.replacen("id=\"d1\"", "id=\"d2\"", 1);
            assert!(policy.serialized_text_changes(&page, &renamed).is_err(), "an attribute change is refused as the whole page refuses it");
            assert!(policy.changed_blocks(&page, &renamed).is_some_and(|changed| changed.len() == 1), "an attribute inside a block changes that block");
            let last = policy.apply_patches(&page, &[CanonicalPatch::ReplaceVisibleText {
                start: CanonicalTextPoint::new(format!("{around}/p[3]"), 0, 0), end: CanonicalTextPoint::new(format!("{around}/p[3]"), 0, 0), replacement: "x".into(),
            }]).expect("the last paragraph takes a character");
            let changed = policy.changed_blocks(&page, &last).expect("a keystroke changes inside one block");
            assert_eq!(changed.iter().map(|(a, b)| (a.head.as_str(), &last[b.range.clone()])).collect::<Vec<_>>(),
                [(format!("{around}/p[3]").as_str(), "<p>xLast.</p>")], "{policy:?} in {around:?}");
        }
    }

    #[test]
    fn work_in_a_block_is_the_same_work_on_the_page() {
        let mut scoped = 0;
        for (policy, page, around) in pages() {
            for (point, text) in policy.text_points(&page) {
                let Some(scope) = policy.scope(&page, &point.element) else {
                    assert_eq!(point.element, around, "only text outside every block has no scope");
                    continue;
                };
                scoped += 1;
                let local = scope.local_point(&point).expect("the point is in its block");
                assert_eq!(scope.global_point(&local), point);
                let end = CanonicalTextPoint::new(&point.element, point.text_run, text.len());
                let typed = |at: &CanonicalTextPoint| [CanonicalPatch::ReplaceVisibleText { start: at.clone(), end: at.clone(), replacement: "x".into() }];
                let whole = policy.apply_patches(&page, &typed(&end));
                let alone = policy.apply_patches(scope.html(), &typed(&scope.local_point(&end).unwrap()))
                    .map(|fragment| scope.splice(&fragment).expect("the elements around the block are unchanged"));
                assert_eq!(alone, whole, "{policy:?} in {around:?} at {point:?}");
                assert_eq!(policy.text_run(scope.html(), &local), policy.text_run(&page, &point));
                assert_eq!(
                    policy.declared_editing_region(scope.html(), &local, &local).map(|region| region.map(|region| scope.global(&region))),
                    policy.declared_editing_region(&page, &point, &point),
                    "{policy:?} in {around:?} at {point:?}",
                );
            }
        }
        assert!(scoped > 40, "most text points have a block: {scoped}");
    }

    #[test]
    fn bytes_that_do_not_read_as_a_serialized_body_are_refused() {
        let policy = HtmlTextPolicy::Editing;
        assert!(policy.serialized_blocks("<p>open").is_none());
        assert!(policy.serialized_blocks("<p>a</em>").is_none());
        assert!(policy.serialized_blocks("<style>p > a { }</style><p>x</p>").is_none());
        assert!(policy.serialized_blocks("<p>a</p><!-- note -->").is_none());
        assert!(policy.scope("<p>a</p><p>b</p>", "/p[3]").is_none());
        assert!(policy.scope("<em>a</em><em>b</em>", "/em[1]").is_none(), "an inline block has no scope");
        assert_eq!(policy.serialized_blocks("text <p>a</p> more <p>b</p>").map(|blocks| blocks.len()), Some(2));
        assert_eq!(policy.serialized_blocks("<p>only</p>").map(|blocks| blocks.len()), Some(1), "a lone element with no element inside is the block");
    }
}
```

## A page that changed by whole blocks

Enter splits a paragraph of a long page in two, and the page answers with
itself: thousands of blocks, all but one as they were. A host that loads it
again parses, styles and lays out every one of them. Read from its bytes,
the change is small: the blocks at the start and at the end are the same
bytes as before, and between them a run of blocks was replaced by another
(one block by two for a split, two by one for a join, a pair swapped for a
move, a block added or taken out).

`block_list_change` reads both pages' blocks as `serialized_blocks` does,
without parsing them, and keeps the blocks whose bytes match from either
end. Everything else on the page must be the same bytes: the elements
around the blocks, and nothing but the replaced blocks between those kept.
Only the new blocks are parsed, each on its own, into the fragments a host
inserts. A change whose old and new blocks normalize to the same is no
change of blocks, and is refused, so a host keeps what it shows. A kept
block's paths follow it to where it now stands; a path into a replaced block
has none.

<a name="chunk-block-list-change"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#block-list-change`</sub>

```rust {#block-list-change}
/// One block of a page after a change of whole blocks: a block of the page
/// before, kept, or a new one, parsed.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum CanonicalBlockItem {
    Retain(String),
    Insert(CanonicalFragment),
}

/// How a page changed by whole blocks: the element around them, the paths of
/// its blocks before, and its blocks after.
#[derive(Clone, Debug)]
pub struct CanonicalBlockListChange {
    pub parent: String,
    pub before: Vec<String>,
    pub after: Vec<CanonicalBlockItem>,
    /// Each kept block's path before and after.
    kept: Vec<(String, String)>,
}

impl CanonicalBlockListChange {
    /// `path` in the page after the change; `None` inside a replaced block.
    pub fn retained_path(&self, path: &str) -> Option<String> {
        self.kept.iter().find_map(|(old, new)| rebased(path, old, new))
    }
}

/// `path`, which is `from` or names an element inside it, named under `to`
/// instead; `None` for a path outside `from`.
fn rebased(path: &str, from: &str, to: &str) -> Option<String> {
    let rest = path.strip_prefix(from)?;
    (rest.is_empty() || rest.starts_with('/')).then(|| format!("{to}{rest}"))
}

impl HtmlTextPolicy {
    /// Parse one serialized HTML element into a [`CanonicalFragment`] for
    /// incremental child-list insertion.
    pub fn parse_fragment(self, html: &str) -> Option<CanonicalFragment> {
        let dom = parse_body_fragment(html);
        let root = dom
            .document
            .children
            .borrow()
            .iter()
            .find(|node| matches!(&node.data, NodeData::Element { name, .. } if name.local.as_ref() == "html"))?
            .clone();
        let element = root
            .children
            .borrow()
            .iter()
            .find(|child| matches!(child.data, NodeData::Element { .. }))?
            .clone();
        fragment_tree(&element)
    }

    /// How `after` differs from `before`, both serialized by this policy,
    /// when it differs only by a run of whole blocks; `None` otherwise.
    pub fn block_list_change(self, before: &str, after: &str) -> Option<CanonicalBlockListChange> {
        let (old, new) = (read_layout(before)?, read_layout(after)?);
        let around = |body: &str, layout: &Layout| layout.around.iter().map(|(_, range)| body[range.clone()].to_owned()).collect::<Vec<_>>();
        if old.blocks.is_empty() || new.blocks.is_empty() || around(before, &old) != around(after, &new) {
            return None;
        }
        let bytes = |body: &'_ str, layout: &Layout, at: usize| body[layout.blocks[at].2.clone()].to_owned();
        let (n, m) = (old.blocks.len(), new.blocks.len());
        let mut head = 0;
        while head < n && head < m && bytes(before, &old, head) == bytes(after, &new, head) {
            head += 1;
        }
        let mut tail = 0;
        while tail < n - head && tail < m - head && bytes(before, &old, n - 1 - tail) == bytes(after, &new, m - 1 - tail) {
            tail += 1;
        }
        if head == n && head == m {
            return None;
        }
        // Where the replaced run starts and ends, in each page.
        let span = |layout: &Layout, count: usize| {
            let start = if head > 0 { layout.blocks[head - 1].2.end } else { layout.blocks[0].2.start };
            let end = if tail > 0 { layout.blocks[count - tail].2.start } else { layout.blocks[count - 1].2.end };
            start..end.max(start)
        };
        let (was, now) = (span(&old, n), span(&new, m));
        let blocks_only = |layout: &Layout, count: usize, range: &std::ops::Range<usize>| {
            layout.blocks[head..count - tail].iter().map(|(_, _, bytes)| bytes.len()).sum::<usize>() == range.len()
        };
        if before[..was.start] != after[..now.start] || before[was.end..] != after[now.end..]
            || !blocks_only(&old, n, &was) || !blocks_only(&new, m, &now)
            || self.normalize_html(&before[was.clone()]) == self.normalize_html(&after[now.clone()]) {
            return None;
        }
        let parent = old.around_path();
        let path = |name: &str, index: usize| format!("{parent}/{name}[{index}]");
        let mut after_items = Vec::with_capacity(m);
        let mut kept = Vec::new();
        for (at, (name, index, range)) in new.blocks.iter().enumerate() {
            let source = if at < head { Some(at) } else if at >= m - tail { Some(n - (m - at)) } else { None };
            match source {
                Some(from) => {
                    let (old_name, old_index, _) = &old.blocks[from];
                    after_items.push(CanonicalBlockItem::Retain(path(old_name, *old_index)));
                    kept.push((path(old_name, *old_index), path(name, *index)));
                }
                None => {
                    let dom = parse_body_fragment(&after[range.clone()]);
                    let element = find_element(&dom, &format!("/{name}[1]"))?;
                    after_items.push(CanonicalBlockItem::Insert(fragment_tree(&element)?));
                }
            }
        }
        Some(CanonicalBlockListChange {
            before: old.blocks.iter().map(|(name, index, _)| path(name, *index)).collect(),
            parent,
            after: after_items,
            kept,
        })
    }
}
```

## Moving history without moving the writing

A canonical path follows sibling order. Prepending a day therefore changes an
entry's path even though its text and DOM node are unchanged. A keyed child-list
change supplies the correspondence: the retained child's unique HTML ID links
its old and new paths, including all descendant text addresses. Removed children
have no new address.

Only one list may change, and every retained subtree must be identical. Restoring
that parent's original children must reconstruct the complete original fragment;
this excludes simultaneous changes elsewhere. IDs must be unique across each
whole fragment. New trees are parsed data, not executable HTML strings; the
renderer separately admits only its supported inert tags and attributes.

<a name="chunk-keyed-children"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#keyed-children`</sub>

```rust {#keyed-children}
/// A parsed inert fragment used only when inserting new keyed children.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum CanonicalFragment {
    Text(String),
    Element { tag: String, namespace: String, attributes: BTreeMap<String,String>, children: Vec<CanonicalFragment> },
}

/// One changed sibling list. Retained children keep their exact source subtree.
#[derive(Clone, Debug)]
pub struct CanonicalChildListChange {
    pub parent: String,
    pub before: Vec<(String,String)>,
    pub after: Vec<(String,String,CanonicalFragment)>,
}

impl CanonicalChildListChange {
    /// Map a canonical text address through its retained keyed subtree.
    pub fn retained_path(&self, path: &str) -> Option<String> {
        for (old,key) in &self.before {
            if path == old || path.starts_with(&format!("{old}/")) {
                let (new,_,_) = self.after.iter().find(|(_,candidate,_)| candidate == key)?;
                return Some(format!("{new}{}",&path[old.len()..]));
            }
        }
        Some(path.into())
    }
}

fn fragment_tree(node: &Handle) -> Option<CanonicalFragment> {
    match &node.data {
        NodeData::Text { contents } => Some(CanonicalFragment::Text(contents.borrow().to_string())),
        NodeData::Element { name,attrs,.. } => Some(CanonicalFragment::Element {
            tag:name.local.to_string(), namespace:name.ns.to_string(),
            attributes:attrs.borrow().iter().map(|a| (qualified_attr_name(a),a.value.to_string())).collect(),
            children:node.children.borrow().iter().map(fragment_tree).collect::<Option<_>>()?,
        }),
        _ => None,
    }
}

fn keyed_children(node: &Handle, parent: &str) -> Option<Vec<(String,String,CanonicalFragment)>> {
    let mut indexes = BTreeMap::<String,usize>::new();
    let mut keys = HashSet::new();
    node.children.borrow().iter().map(|child| {
        let tree = fragment_tree(child)?;
        let CanonicalFragment::Element { tag,attributes,.. } = &tree else { return None };
        let key = attributes.get("id").filter(|key| !key.is_empty())?.clone();
        if !keys.insert(key.clone()) { return None; }
        let index = indexes.entry(tag.clone()).or_default();
        *index += 1;
        Some((format!("{parent}/{tag}[{index}]"),key,tree))
    }).collect()
}

impl HtmlTextPolicy {
    /// Admit exactly one keyed sibling-list change and no other source change.
    /// Ambiguous IDs, text between siblings and modified retained subtrees refuse.
    pub fn keyed_children_change(self, before: &str, after: &str) -> Result<CanonicalChildListChange,CanonicalPatchError> {
        let old_source = self.normalize_html(before);
        let new_source = self.normalize_html(after);
        let old = parse_body_fragment(&old_source);
        let new = parse_body_fragment(&new_source);
        let unique_ids = |dom: &RcDom| {
            let mut seen = HashSet::new();
            text_projection(dom).iter().all(|(_,attrs,_,_)|
                attrs.get("id").is_none_or(|id| !id.is_empty() && seen.insert(id.clone())))
        };
        if old_source != new_source && unique_ids(&old) && unique_ids(&new) {
            for (path,_,_,_) in text_projection(&old) {
                let (Some(a),Some(b)) = (find_element(&old,&path),find_element(&new,&path)) else { continue };
                let (Some(before),Some(after)) = (keyed_children(&a,&path),keyed_children(&b,&path)) else { continue };
                if before.iter().map(|(_,id,_)| id).eq(after.iter().map(|(_,id,_)| id)) { continue; }
                if before.iter().any(|(_,id,tree)| after.iter().any(|(_,next,t)| next == id && t != tree)) { continue; }
                // Replacing just these children must reconstruct the complete old page.
                let saved = b.children.replace(a.children.borrow().clone());
                let restored = serialize_body_fragment(&new,old_source.len(),self);
                b.children.replace(saved);
                if restored == old_source {
                    return Ok(CanonicalChildListChange { parent:path,
                        before:before.into_iter().map(|(path,id,_)| (path,id)).collect(), after });
                }
            }
        }
        Err(CanonicalPatchError::InvalidFolio("source is not one retained keyed child list".into()))
    }
}

```

## Parsing and walking

The fragment parse and the two traversals that back the address scheme.
`canonical_text_runs` walks the element tree minting `tag[index]` paths
(1-based, per-tag sibling counting) and collecting every element's
direct text children in document order; `find_element` walks a path back
down. The two must agree on the path grammar — they are the encoder and
decoder of the same little language. Child traversal interleaves direct text
and descendant elements: in `<p>A<strong>B</strong>C</p>`, the run order is
A, B, C even though A and C share an enclosing element. Range ordering,
copying and replacement all consume this same traversal.

An empty HTML text container retains a virtual run zero at byte zero. The
parser cannot retain a zero-length text node across serialization, so that
run holds its parent until a splice supplies text. It serializes without a
sentinel and cannot invent text inside void elements, SVG or metadata. This
lets deletion and refilling use the same address as ordinary typing.

<a name="chunk-parse-and-walk"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#parse-and-walk`</sub>

```rust {#parse-and-walk}
fn parse_body_fragment(input: &str) -> RcDom {
    let opts = ParseOpts {
        tree_builder: TreeBuilderOpts {
            drop_doctype: true,
            ..Default::default()
        },
        ..Default::default()
    };
    // Parse as a fragment under <body>. This accepts bare body content
    // (`<p>hi</p>`) as well as full documents (`<html>...</html>`).
    let context = QualName::new(None, ns!(html), LocalName::from("body"));
    parse_fragment(RcDom::default(), opts, context, vec![], false).one(input)
}

fn serialize_body_fragment(dom: &RcDom, capacity: usize, policy: HtmlTextPolicy) -> String {
    let mut out = String::with_capacity(capacity);
    // The fragment-parser wraps content in `<html>`; descend into the
    // <html> root and serialize its children.
    let root = &dom.document;
    let children = root.children.borrow();
    let stripped: HashSet<&'static str> = STRIPPED_ELEMENTS.iter().copied().collect();
    let void: HashSet<&'static str> = VOID_ELEMENTS.iter().copied().collect();
    let preserve: HashSet<&'static str> = PRESERVE_WHITESPACE_ELEMENTS.iter().copied().collect();
    let ctx = SerializeCtx {
        stripped: &stripped,
        void: &void,
        preserve: &preserve,
        preserve_all: policy == HtmlTextPolicy::Editing,
        keep_styles: policy == HtmlTextPolicy::Editing,
    };
    for child in children.iter() {
        // The fragment root contains a single <html> node with one
        // <body>-or-similar child holding the actual fragment content.
        serialize_root_child(&mut out, child, &ctx);
    }
    out
}

#[derive(Clone)]
struct CanonicalTextRun {
    point: CanonicalTextPoint,
    handle: Handle,
}

fn canonical_text_runs(dom: &RcDom) -> Vec<CanonicalTextRun> {
    let mut runs = Vec::new();
    for child in dom.document.children.borrow().iter() {
        if matches!(&child.data, NodeData::Element { name, .. } if name.local.as_ref() == "html") {
            collect_element_text_runs(child, "", &mut runs);
        }
    }
    runs
}

fn collect_element_text_runs(node: &Handle, parent_path: &str, out: &mut Vec<CanonicalTextRun>) {
    if !parent_path.is_empty() && empty_text_container(node) {
        out.push(CanonicalTextRun {
            point: CanonicalTextPoint::new(parent_path, 0, 0),
            handle: node.clone(),
        });
    }
    let children = node.children.borrow();
    let object = object_source(node).is_some();
    let mut same_tag_index: BTreeMap<String, usize> = BTreeMap::new();
    let mut text_run = 0usize;
    for child in children.iter() {
        match &child.data {
            NodeData::Text { .. } if !parent_path.is_empty() => {
                out.push(CanonicalTextRun {
                    point: CanonicalTextPoint::new(parent_path, text_run, 0),
                    handle: child.clone(),
                });
                text_run += 1;
            }
            NodeData::Element { name, .. } if !object => {
                let tag = name.local.as_ref().to_string();
                let index = same_tag_index.entry(tag.clone()).or_default();
                *index += 1;
                let path = format!("{parent_path}/{tag}[{index}]");
                collect_element_text_runs(child, &path, out);
            }
            _ => {}
        }
    }
}

fn find_element(dom: &RcDom, wanted: &str) -> Option<Handle> {
    if !wanted.starts_with('/') {
        return None;
    }
    let mut current = dom
        .document
        .children
        .borrow()
        .iter()
        .find(|node| matches!(&node.data, NodeData::Element { name, .. } if name.local.as_ref() == "html"))?
        .clone();

    for raw in wanted.trim_start_matches('/').split('/') {
        let (tag, index) = parse_canonical_segment(raw)?;
        let next = current
            .children
            .borrow()
            .iter()
            .filter(|child| matches!(&child.data, NodeData::Element { name, .. } if name.local.as_ref() == tag))
            .nth(index - 1)?
            .clone();
        current = next;
    }
    Some(current)
}

fn parse_canonical_segment(segment: &str) -> Option<(&str, usize)> {
    let open = segment.rfind('[')?;
    if open == 0 || !segment.ends_with(']') {
        return None;
    }
    let index = segment[open + 1..segment.len() - 1].parse().ok()?;
    (index > 0).then_some((&segment[..open], index))
}
```

## Applying patches

Attribute patching validates the name (no whitespace or quote-breaking
characters), removes any existing attribute of that name, and re-adds
through the same filter the serializer uses — a `SetAttribute` of
`style` or `onclick` is silently a removal. Text patching resolves both
endpoints, normalizes their order, and splices: one run in the simple
case; for a span crossing runs, the start run keeps its head plus the
replacement, interior runs empty, the end run keeps its tail.

<a name="chunk-apply-patch-impls"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#apply-patch-impls`</sub>

```rust {#apply-patch-impls}
fn apply_attribute_patch(dom: &RcDom, patch: &CanonicalPatch) -> Result<(), CanonicalPatchError> {
    let CanonicalPatch::SetAttribute {
        element,
        name,
        value,
    } = patch
    else {
        return Ok(());
    };
    if name.is_empty()
        || name
            .chars()
            .any(|ch| ch.is_ascii_whitespace() || matches!(ch, '"' | '\'' | '<' | '>' | '='))
    {
        return Err(CanonicalPatchError::InvalidAttributeName(name.clone()));
    }
    let node = find_element(dom, element)
        .ok_or_else(|| CanonicalPatchError::ElementNotFound(element.clone()))?;
    let NodeData::Element { attrs, .. } = &node.data else {
        return Err(CanonicalPatchError::ElementNotFound(element.clone()));
    };
    let mut attrs = attrs.borrow_mut();
    attrs.retain(|attr| qualified_attr_name(attr) != *name);
    if let Some(value) = value {
        if attribute_passes_filter(&name.to_ascii_lowercase(), value) {
            attrs.push(html5ever::Attribute {
                name: QualName::new(None, ns!(), LocalName::from(name.as_str())),
                value: value.as_str().into(),
            });
        }
    }
    Ok(())
}

fn apply_text_patch(dom: &RcDom, patch: &CanonicalPatch) -> Result<(), CanonicalPatchError> {
    let CanonicalPatch::ReplaceVisibleText {
        start,
        end,
        replacement,
    } = patch
    else {
        return Ok(());
    };
    let runs = canonical_text_runs(dom);
    let mut start = start;
    let mut end = end;
    let mut start_index = find_text_run_index(&runs, start)?;
    let mut end_index = find_text_run_index(&runs, end)?;
    validate_text_offset(&runs[start_index], start.byte_offset)?;
    validate_text_offset(&runs[end_index], end.byte_offset)?;
    if (start_index, start.byte_offset) > (end_index, end.byte_offset) {
        std::mem::swap(&mut start, &mut end);
        std::mem::swap(&mut start_index, &mut end_index);
    }

    if start_index == end_index {
        replace_text_slice(
            &runs[start_index],
            start.byte_offset,
            end.byte_offset,
            replacement,
        );
        return Ok(());
    }

    let start_len = text_run_contents(&runs[start_index]).len();
    replace_text_slice(
        &runs[start_index],
        start.byte_offset,
        start_len,
        replacement,
    );
    for run in &runs[start_index + 1..end_index] {
        replace_text_slice(run, 0, text_run_contents(run).len(), "");
    }
    replace_text_slice(&runs[end_index], 0, end.byte_offset, "");
    Ok(())
}

fn find_text_run_index(
    runs: &[CanonicalTextRun],
    point: &CanonicalTextPoint,
) -> Result<usize, CanonicalPatchError> {
    runs.iter()
        .position(|run| run.point.element == point.element && run.point.text_run == point.text_run)
        .ok_or_else(|| CanonicalPatchError::TextRunNotFound {
            element: point.element.clone(),
            text_run: point.text_run,
        })
}

fn validate_text_offset(
    run: &CanonicalTextRun,
    byte_offset: usize,
) -> Result<(), CanonicalPatchError> {
    let contents = text_run_contents(run);
    if byte_offset <= contents.len() && contents.is_char_boundary(byte_offset) {
        Ok(())
    } else {
        Err(CanonicalPatchError::InvalidTextOffset {
            element: run.point.element.clone(),
            text_run: run.point.text_run,
            byte_offset,
        })
    }
}

fn text_run_contents(run: &CanonicalTextRun) -> String {
    match &run.handle.data {
        NodeData::Text { contents } => contents.borrow().to_string(),
        _ => String::new(),
    }
}

fn replace_text_slice(run: &CanonicalTextRun, start: usize, end: usize, replacement: &str) {
    let NodeData::Text { contents } = &run.handle.data else {
        if !replacement.is_empty() && empty_text_container(&run.handle) {
            let text = Node::new(NodeData::Text { contents: std::cell::RefCell::new(replacement.into()) });
            text.parent.set(Some(std::rc::Rc::downgrade(&run.handle)));
            run.handle.children.borrow_mut().push(text);
        }
        return;
    };
    let mut next = contents.borrow().to_string();
    next.replace_range(start..end, replacement);
    *contents.borrow_mut() = next.into();
}

fn empty_text_container(node: &Handle) -> bool {
    matches!(&node.data, NodeData::Element { name, .. }
        if name.ns == ns!(html) && matches!(name.local.as_ref(),
            "p" | "h1" | "h2" | "h3" | "h4" | "h5" | "h6" | "div" | "section" |
            "article" | "aside" | "blockquote" | "li" | "dt" | "dd" | "td" | "th" |
            "span" | "a" | "em" | "strong" | "b" | "i" | "u" | "s" | "small" |
            "mark" | "sub" | "sup" | "pre" | "code" | "figcaption"))
        && (node.children.borrow().is_empty() || object_source(node).is_some()
            && node.children.borrow().iter().all(|child| !matches!(child.data, NodeData::Text { .. })))
}
```

## The serializer

The custom serializer is where the canonical form is actually decided,
and it is a recursive walk with two pieces of inherited context: the
policy sets and the preserve-whitespace flag that flips on at
`<pre>`/`<code>`. Comments, doctypes, and processing instructions are
dropped — the body is canonical prose, not a place for embedded
annotations. For a non-preserve element, the trick for edge-trimming is
positional: capture the output length before the children, emit, then
trim the slice in place.

<a name="chunk-serializer"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#serializer`</sub>

```rust {#serializer}
struct SerializeCtx<'a> {
    stripped: &'a HashSet<&'static str>,
    void: &'a HashSet<&'static str>,
    preserve: &'a HashSet<&'static str>,
    preserve_all: bool,
    keep_styles: bool,
}

fn serialize_root_child(out: &mut String, node: &Handle, ctx: &SerializeCtx) {
    match &node.data {
        NodeData::Element { name, .. } if name.local.as_ref() == "html" => {
            // Descend into the fragment wrapper; the wrapper itself isn't
            // emitted.
            for child in node.children.borrow().iter() {
                serialize_inline(out, child, ctx, ctx.preserve_all, None);
            }
        }
        _ => {
            serialize_inline(out, node, ctx, ctx.preserve_all, None);
        }
    }
    // Trim any trailing whitespace at the top level so the canonical form
    // doesn't carry stray spaces. Inner whitespace collapse handles the
    // inside; this only matters when the input ends with a space-textnode.
    while !ctx.preserve_all && (out.ends_with(' ') || out.ends_with('\t')) {
        out.pop();
    }
}

/// Serialize a node. `preserve_ws` is the inherited "are we inside a
/// `<pre>` / `<code>`" flag. `prev_char` is the last character already
/// emitted to `out` inside the current collapse window — used so a
/// space-collapse boundary doesn't insert a leading space at the start
/// of a block.
fn serialize_inline(
    out: &mut String,
    node: &Handle,
    ctx: &SerializeCtx,
    preserve_ws: bool,
    _prev_char: Option<char>,
) {
    match &node.data {
        NodeData::Document => {
            for child in node.children.borrow().iter() {
                serialize_inline(out, child, ctx, preserve_ws, None);
            }
        }
        NodeData::Doctype { .. } => {
            // Doctypes are dropped — body-fragment normalization is
            // doctype-free by design.
        }
        NodeData::Comment { .. } => {
            // Strip HTML comments. They contribute neither rendered
            // content nor structure; the body is canonical prose, not a
            // place for embedded annotations.
        }
        NodeData::Text { contents } => {
            let raw = contents.borrow();
            if preserve_ws {
                for ch in raw.chars() {
                    append_text_character(out, ch);
                }
            } else {
                append_collapsed_text(out, &raw);
            }
        }
        NodeData::Element { name, attrs, .. } => {
            let tag_local: &str = name.local.as_ref();

            if ctx.stripped.contains(tag_local) {
                // Drop the element and all of its content.
                return;
            }

            let next_preserve = preserve_ws || ctx.preserve.contains(tag_local);
            let is_void = ctx.void.contains(tag_local);

            // Write opening tag with filtered + alphabetized attributes.
            out.push('<');
            out.push_str(tag_local);
            let attrs_borrowed = attrs.borrow();
            let mut keep: Vec<(String, String)> = Vec::with_capacity(attrs_borrowed.len());
            for attr in attrs_borrowed.iter() {
                let key = qualified_attr_name(attr);
                let lower = key.to_ascii_lowercase();
                let kept = (ctx.keep_styles && lower == "style")
                    || attribute_passes_filter(&lower, &attr.value);
                if !kept {
                    continue;
                }
                keep.push((key, attr.value.to_string()));
            }
            // Stable alphabetical order on qualified name.
            keep.sort_by(|(a, _), (b, _)| a.cmp(b));
            for (k, v) in keep {
                out.push(' ');
                out.push_str(&k);
                out.push('=');
                out.push('"');
                out.push_str(&escape_attr_value(&v));
                out.push('"');
            }
            out.push('>');

            if is_void {
                // Void elements have no children and no close tag.
                return;
            }

            // Raw-text parsing does not decode entities: escaping here would
            // create a new apparent edit on every editing-projection pass.
            if ctx.preserve_all && matches!(tag_local, "style" | "noscript" | "xmp" | "noembed" | "noframes") {
                for child in node.children.borrow().iter() {
                    if let NodeData::Text { contents } = &child.data { out.push_str(&contents.borrow()); }
                }
            } else if next_preserve {
                for child in node.children.borrow().iter() {
                    serialize_inline(out, child, ctx, true, None);
                }
            } else {
                // Non-preserve: trim leading/trailing whitespace in the
                // contents of this element. We do that by capturing the
                // output position before children, emitting normally, and
                // then trimming the slice in place.
                let start = out.len();
                for child in node.children.borrow().iter() {
                    serialize_inline(out, child, ctx, false, None);
                }
                trim_block_edges(out, start);
            }

            // Closing tag
            out.push_str("</");
            out.push_str(tag_local);
            out.push('>');
        }
        NodeData::ProcessingInstruction { .. } => {
            // Processing instructions don't have a meaningful place in
            // canonical body HTML.
        }
    }
}
```

Whitespace preservation does not make text into markup. Both prose and
preformatted text escape `<`, `>`, and `&`; otherwise a literal `<b>` in a
code example becomes an element when parsed again. The shared character
emitter keeps this rule independent of whitespace collapsing. Attribute-value
context (double-quoted) escapes `&` and `"` separately.

<a name="chunk-text-helpers"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#text-helpers`</sub>

```rust {#text-helpers}
/// Encode a decoded text character without changing its whitespace.
fn append_text_character(out: &mut String, ch: char) {
    match ch {
        '<' => out.push_str("&lt;"),
        '>' => out.push_str("&gt;"),
        '&' => out.push_str("&amp;"),
        '\r' => out.push_str("&#13;"),
        _ => out.push(ch),
    }
}

/// Append `raw` to `out`, collapsing runs of whitespace (ASCII whitespace
/// per HTML spec) into a single space. A leading space is suppressed if
/// `out` already ends with whitespace (or is empty / ends at a tag close
/// that came from a block edge).
fn append_collapsed_text(out: &mut String, raw: &str) {
    let mut prev_is_space = out.ends_with(' ') || out.is_empty() || out.ends_with('>');
    for ch in raw.chars() {
        if ch == ' ' || ch == '\n' || ch == '\r' || ch == '\t' {
            if !prev_is_space {
                out.push(' ');
                prev_is_space = true;
            }
        } else {
            append_text_character(out, ch);
            prev_is_space = false;
        }
    }
}

/// Trim whitespace at the start and end of the slice `out[start..]`. Used to
/// remove leading/trailing whitespace inside a non-preserve element after
/// its children have been emitted.
fn trim_block_edges(out: &mut String, start: usize) {
    // Trim trailing spaces from the back.
    while out.len() > start && (out.ends_with(' ') || out.ends_with('\t')) {
        out.pop();
    }
    // Trim leading spaces from the front. We only need to consider a
    // single leading space because the collapser never emits more than
    // one consecutive whitespace.
    let inner = &out[start..];
    if inner.starts_with(' ') {
        out.remove(start);
    }
}

/// Return the qualified attribute name as it should appear in the
/// serialized output. For non-namespaced attributes this is just the local
/// name. For namespaced attributes (xml:, xlink:, xmlns:) the prefix is
/// preserved so SVG content round-trips.
fn qualified_attr_name(attr: &html5ever::Attribute) -> String {
    let local: &str = attr.name.local.as_ref();
    match attr.name.prefix.as_ref().map(|p| p.as_ref()) {
        Some(prefix) if !prefix.is_empty() => format!("{prefix}:{local}"),
        _ => local.to_string(),
    }
}

/// Decide whether an attribute survives normalization. Drops:
/// - `on*` event handlers.
/// - `style` (inline styles; themes apply CSS via class).
/// - `href` with a `javascript:` scheme value.
fn attribute_passes_filter(lower_key: &str, value: &str) -> bool {
    if lower_key.starts_with("on") {
        return false;
    }
    if lower_key == "style" {
        return false;
    }
    if lower_key == "href" {
        let trimmed = value.trim_start();
        if trimmed.to_ascii_lowercase().starts_with("javascript:") {
            return false;
        }
    }
    true
}

/// Escape a string for safe inclusion as a double-quoted attribute value.
/// HTML attribute escaping is narrower than text-context escaping; only
/// `&` and `"` need rewriting.
fn escape_attr_value(value: &str) -> String {
    let mut out = String::with_capacity(value.len());
    for ch in value.chars() {
        match ch {
            '&' => out.push_str("&amp;"),
        '\r' => out.push_str("&#13;"),
            '"' => out.push_str("&quot;"),
            _ => out.push(ch),
        }
    }
    out
}
```

The `attribute_passes_filter` blocklist deserves its candor: `on*`
catches every event handler but also any future attribute that happens
to start with those letters, and the `javascript:` check does not chase
encodings (`&#106;avascript:` and friends are neutralized earlier
because html5ever decodes entities at parse time, but the filter's
correctness rests on that parse-time behavior, not on the string check
alone). It is a normalizer for cooperating documents with a safety
margin — not a standalone HTML sanitizer, and nothing downstream treats
it as one.

## Tests

The battery leans hardest on idempotence — the invariant everything else
rides on — including a combined stress case exercising reordering, void
shapes, whitespace, and stripping in one input. The rest pin each policy
line by line, plus the inner-HTML extraction round-trip.

An editing projection can surround prose with page-owned raw-text elements.
Inside `style` and scripting-enabled `noscript`, the parser does not decode
entities. The editing serializer therefore copies those text children directly;
escaping them would invent changes on every pass. This keeps a heading edit
from being mistaken for a stylesheet edit. The storage policy is unchanged,
and neither projection grants permission to write a whole authored page.

<a name="chunk-tests"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#tests`</sub>

```rust {#tests}
#[cfg(test)]
mod tests {
    use super::*;

    fn norm(s: &str) -> String {
        normalize_html(s)
    }

    #[test]
    fn visible_text_extent_excludes_stylesheet_at_the_document_boundary() {
        let p=HtmlTextPolicy::Editing;
        let html="<!doctype html>\r\n<html><head><meta charset=\"utf-8\"><style>body{margin:48px;font:32px Georgia;color:#5d686f}</style></head><body><p>é<em>界</em> 🪝</p><p>Other</p></body></html>\r\n";
        let (start,end)=p.visible_text_extent(html).unwrap();
        assert_eq!(start,CanonicalTextPoint::new("/p[1]",0,0));
        assert_eq!(end,CanonicalTextPoint::new("/p[2]",0,5));
        assert_eq!(p.text_in_range(html,&start,&end).unwrap(),"é界 🪝Other");
        assert!(p.visible_text_extent("<style>p{color:red}</style>").is_none());
        assert!(p.visible_text_extent("<p>one</p><style>p{color:red}</style><p>two</p>").is_none());
    }

    #[test]
    fn visible_text_extent_spans_inline_sibling_and_empty_runs() {
        let p = HtmlTextPolicy::Editing;
        let html = "<p>é<em>界</em> 🪝</p><pre>line\r\n  </pre>";
        let (start,end)=p.visible_text_extent(html).unwrap();
        assert_eq!(start,CanonicalTextPoint::new("/p[1]",0,0));
        assert_eq!(end,CanonicalTextPoint::new("/pre[1]",0,"line\n  ".len()));
        assert_eq!(p.text_in_range(html,&start,&end).unwrap(),"é界 🪝line\n  ");
        assert_eq!(p.visible_text_extent("<p></p>"),Some((
            CanonicalTextPoint::new("/p[1]",0,0),CanonicalTextPoint::new("/p[1]",0,0))));
        let empty="<h2>Date</h2><p><em></em></p><p>Other</p>";
        assert_eq!(p.element_text_extent(empty,"/p[1]").unwrap(),Some((
            CanonicalTextPoint::new("/p[1]/em[1]",0,0),CanonicalTextPoint::new("/p[1]/em[1]",0,0))));
        assert!(p.element_text_extent(empty,"/p[3]").is_err());
        assert_eq!(p.visible_text_extent("<img src=\"picture.png\">"),None);
    }

    #[test]
    fn keyed_history_requires_unique_ids_and_exact_retained_subtrees() {
        let policy = HtmlTextPolicy::Editing;
        let before = r#"<main><section id="a"><p>é 🪝</p></section><section id="b"></section></main>"#;
        let after = before.replace("<main>","<main><section id=\"older\"></section>");
        let change = policy.keyed_children_change(before,&after).unwrap();
        assert_eq!(change.retained_path("/main[1]/section[1]/p[1]"),Some("/main[1]/section[2]/p[1]".into()));
        let removed = policy.keyed_children_change(&after,before).unwrap();
        assert_eq!(removed.retained_path("/main[1]/section[1]"),None);
        assert_eq!(removed.retained_path("/main[1]/section[2]/p[1]"),Some("/main[1]/section[1]/p[1]".into()));
        for unsafe_source in [after.replace("é 🪝","changed"),after.replace("id=\"older\"","id=\"a\""),
            after.replace("<main>","<main class=\"changed\">"),after.replace("<main>","<main>text"),
            format!("{after}<p>outside</p>")] {
            assert!(policy.keyed_children_change(before,&unsafe_source).is_err(),"{unsafe_source}");
        }
        assert!(policy.keyed_children_change(before,before).is_err());
    }

    #[test]
    fn metadata_changes_preserve_exact_text_structure_and_non_metadata_attributes() {
        let policy = HtmlTextPolicy::Editing;
        let before = "<p class=\"entry\" data-reading=\"a\">  é &amp; 🪝\n</p>";
        let after = before.replace("data-reading=\"a\"", "data-reading=\"b\" data-origin=\"agent\"");
        let changes = policy.metadata_changes(before,&after).unwrap();
        assert_eq!(changes.len(),2);
        assert_eq!(changes[1],CanonicalMetadataChange { element:"/p[1]".into(),name:"data-reading".into(),before:Some("a".into()),after:Some("b".into()) });
        let removed = policy.metadata_changes(before,&before.replace(" data-reading=\"a\"", "")).unwrap();
        assert_eq!(removed[0].after,None);
        for changed in [before.replace("entry","other"),before.replace("é","new"),before.replace("</p>","<b></b></p>"),format!("body{before}")] {
            assert!(policy.metadata_changes(before,&changed).is_err(),"{changed}");
        }
        assert!(policy.text_changes(before,&after).is_err(),"metadata is not a text edit");
    }

    #[test]
    fn disclosure_metadata_retains_source_and_refuses_other_attributes() {
        let before = r#"<a href="x0k:menu" aria-expanded="false">+</a>"#;
        let policy = HtmlTextPolicy::Editing;
        let after = before.replace("false","true");
        let changes = policy.metadata_changes(before,&after).unwrap();
        assert_eq!(changes.len(),1);
        assert_eq!(changes[0].name,"aria-expanded");
        for after in [before.replace("false","unknown"),before.replace("x0k:menu","x0k:other"),before.replace("+","−")] {
            assert!(policy.metadata_changes(before,&after).is_err());
        }
    }

    #[test]
    fn editing_keeps_inline_geometry_without_changing_storage_policy() {
        let source = "<p contenteditable=\"plaintext-only\" style=\"min-height:2em;white-space:pre-wrap\"></p>";
        let policy = HtmlTextPolicy::Editing;
        assert_eq!(policy.normalize_html(source), source);
        assert_eq!(normalize_html(source), "<p contenteditable=\"plaintext-only\"></p>");
        let point = CanonicalTextPoint::new("/p[1]", 0, 0);
        let after = policy.apply_patches(source, &[CanonicalPatch::ReplaceVisibleText {
            start: point.clone(), end: point, replacement: "first  界".into(),
        }]).unwrap();
        assert_eq!(after, source.replace("</p>", "first  界</p>"));
        assert_eq!(policy.normalize_html(&after), after);
    }

    #[test]
    fn editing_raw_text_projection_is_stable_while_heading_text_changes() {
        let policy = HtmlTextPolicy::Editing;
        let source = "<style>p > a::before { content: '<&>'; }</style><noscript><p>fallback &amp; text</p></noscript><h1>Words</h1>";
        let projection = policy.normalize_html(source);
        assert_eq!(policy.normalize_html(&projection), projection);
        assert_eq!(projection, source);
        let after = policy.normalize_html(&source.replace("Words", "Changed"));
        let changes = policy.text_changes(source, &after).unwrap();
        assert_eq!(changes.len(), 1);
        assert_eq!(changes[0].element, "/h1[1]");
        assert_eq!(changes[0].after[0].text, "Changed");
    }

    #[test]
    fn editing_policy_preserves_draft_spaces_without_relaxing_attribute_filters() {
        let policy = HtmlTextPolicy::Editing;
        let raw = "<p onclick=\"x()\">  café  &amp; 界 \n</p><script>bad()</script>";
        let expected = "<p>  café  &amp; 界 \n</p>";
        assert_eq!(policy.normalize_html(raw), expected);
        assert_eq!(policy.normalize_html(expected), expected);
        assert_eq!(normalize_html(raw), "<p>café &amp; 界</p>");
        assert_eq!(policy.element_inner_html(raw, "/p[1]").unwrap(), "  café  &amp; 界 \n");
    }

    #[test]
    fn editing_ranges_patches_and_diffs_use_the_same_whitespace_coordinates() {
        let policy = HtmlTextPolicy::Editing;
        let before = "<p>é  <strong>界 </strong> tail  </p>";
        let start = CanonicalTextPoint::new("/p[1]", 0, "é".len());
        let end = CanonicalTextPoint::new("/p[1]/strong[1]", 0, "界 ".len());
        assert_eq!(policy.text_in_range(before, &end, &start).unwrap(), "  界 ");
        assert_eq!(policy.order_points(before, &end, &start).unwrap(), (start.clone(), end.clone()));
        let after = policy.apply_patches(before, &[CanonicalPatch::ReplaceVisibleText {
            start: start.clone(), end, replacement: " <&>  ".into(),
        }]).unwrap();
        assert_eq!(after, "<p>é &lt;&amp;&gt;  <strong></strong> tail  </p>");
        assert_eq!(policy.text_run(&after, &start).unwrap(), "é <&>  ");
        let space_only = policy.text_changes("<p>é</p>", "<p>é </p>").unwrap();
        assert_eq!(space_only.len(), 1);
        assert_eq!(space_only[0].after[0].text, "é ");
        assert!(canonical_text_changes("<p>é</p>", "<p>é </p>").unwrap().is_empty());
    }

    #[test]
    fn mixed_inline_text_ranges_follow_document_order() {
        let html = "<p>A<strong>B</strong>C<em>D</em>E</p>";
        let start = CanonicalTextPoint::new("/p[1]", 0, 0);
        let bold_end = CanonicalTextPoint::new("/p[1]/strong[1]", 0, 1);
        assert_eq!(canonical_text_in_range(html, &start, &bold_end).unwrap(), "AB");
        assert_eq!(canonical_text_in_range(html, &bold_end, &start).unwrap(), "AB");
        let after = apply_canonical_patches(html, &[CanonicalPatch::ReplaceVisibleText {
            start, end: bold_end, replacement: "X".into(),
        }]).unwrap();
        assert_eq!(after, "<p>X<strong></strong>C<em>D</em>E</p>");
    }

    #[test]
    fn idempotent_on_simple_paragraph() {
        let once = norm("<p>hi</p>");
        let twice = norm(&once);
        assert_eq!(once, twice);
    }

    #[test]
    fn idempotent_on_attribute_reorder() {
        // First pass alphabetizes; second pass should preserve order.
        let once = norm("<a id=\"x\" class=\"foo\" href=\"/path\">link</a>");
        let twice = norm(&once);
        assert_eq!(once, twice);
        // Confirm the order is alphabetical: class < href < id
        let class_pos = once.find("class=").expect("class attr");
        let href_pos = once.find("href=").expect("href attr");
        let id_pos = once.find("id=").expect("id attr");
        assert!(class_pos < href_pos && href_pos < id_pos, "got: {once}");
    }

    #[test]
    fn void_element_no_trailing_slash() {
        let out = norm("<p>line<br/>break</p>");
        assert!(out.contains("<br>"));
        assert!(!out.contains("<br/>"));
        assert!(!out.contains("</br>"));
        // And both shapes converge.
        let alt = norm("<p>line<br>break</p>");
        assert_eq!(out, alt);
    }

    #[test]
    fn whitespace_preserved_inside_pre() {
        let raw = "<pre>line one\n  line two\n    line three</pre>";
        let out = norm(raw);
        assert!(out.contains("line one\n  line two\n    line three"));
    }

    #[test]
    fn whitespace_preserved_inside_code() {
        let raw = "<code>  spaced  </code>";
        let out = norm(raw);
        assert!(out.contains("<code>  spaced  </code>"));
    }

    #[test]
    fn preformatted_literal_markup_stays_text_across_normalization() {
        let raw = "<pre><code>  &lt;script&gt;é &amp;amp; 界&lt;/script&gt;\n\t</code></pre>";
        let point = CanonicalTextPoint::new("/pre[1]/code[1]", 0, 0);
        let expected = "  <script>é &amp; 界</script>\n\t";
        assert_eq!(norm(raw), raw);
        assert_eq!(norm(&norm(raw)), raw);
        assert_eq!(canonical_text_run(raw, &point).unwrap(), expected);
    }

    #[test]
    fn sequential_code_input_preserves_spaces_and_literal_syntax() {
        let mut html = "<pre><code></code></pre><p>Keep me.</p>".to_owned();
        let mut literal = String::new();
        for input in ["let", " ", "value", " = ", "<b>", "&amp;", "</b>", "\n", "  ", "é界"] {
            let caret = CanonicalTextPoint::new("/pre[1]/code[1]", 0, literal.len());
            html = apply_canonical_patches(&html, &[CanonicalPatch::ReplaceVisibleText {
                start: caret.clone(), end: caret.clone(), replacement: input.to_owned(),
            }]).unwrap();
            literal.push_str(input);
            assert_eq!(canonical_text_run(&html, &caret).unwrap(), literal, "after {input:?}");
            assert_eq!(norm(&html), html);
            assert!(html.ends_with("<p>Keep me.</p>"));
        }
    }

    #[test]
    fn whitespace_collapsed_outside_pre() {
        let out = norm("<p>a    b\n\n  c</p>");
        assert!(out.contains("<p>a b c</p>"), "got: {out}");
    }

    #[test]
    fn script_element_stripped() {
        let out = norm("<p>before</p><script>alert('xss')</script><p>after</p>");
        assert!(!out.contains("script"));
        assert!(!out.contains("alert"));
        assert!(out.contains("<p>before</p>"));
        assert!(out.contains("<p>after</p>"));
    }

    #[test]
    fn form_and_iframe_stripped() {
        let out = norm("<form action=\"x\"><input/></form><iframe src=\"y\"></iframe><p>kept</p>");
        assert!(!out.contains("form"));
        assert!(!out.contains("iframe"));
        assert!(!out.contains("input"));
        assert!(out.contains("<p>kept</p>"));
    }

    #[test]
    fn object_and_embed_stripped() {
        let out = norm("<object data=\"x\"></object><embed src=\"y\"><p>kept</p>");
        assert!(!out.contains("object"));
        assert!(!out.contains("embed"));
        assert!(out.contains("<p>kept</p>"));
    }

    #[test]
    fn on_event_attributes_stripped_visual_content_intact() {
        let out = norm("<p onclick=\"alert(1)\" onmouseover=\"f()\">hi</p>");
        assert!(!out.contains("onclick"));
        assert!(!out.contains("onmouseover"));
        assert!(!out.contains("alert"));
        assert!(out.contains("<p>hi</p>"));
    }

    #[test]
    fn style_attribute_stripped_visual_content_intact() {
        let out = norm("<p style=\"color: red\">hi</p>");
        assert!(!out.contains("style="));
        assert!(!out.contains("color: red"));
        assert!(out.contains("<p>hi</p>"));
    }

    #[test]
    fn javascript_href_stripped() {
        let out = norm("<a href=\"javascript:alert(1)\">click</a>");
        assert!(!out.contains("javascript:"));
        // The anchor element itself is kept; only the href is dropped.
        assert!(out.contains("<a"));
        assert!(out.contains(">click</a>"));
    }

    #[test]
    fn normal_href_preserved() {
        let out = norm("<a href=\"/path/to/page\">link</a>");
        assert!(out.contains("href=\"/path/to/page\""));
    }

    #[test]
    fn svg_preserved() {
        // SVG is presentational, not behavioral. The element and its
        // children survive normalization.
        let out = norm(r#"<svg viewBox="0 0 10 10"><circle cx="5" cy="5" r="3"></circle></svg>"#);
        assert!(out.contains("svg"));
        assert!(out.contains("circle"));
        assert!(out.contains("viewBox"));
    }

    #[test]
    fn nested_elements_idempotent() {
        let raw = r#"<div class="z" id="a"><p>one</p><p>two<br/>three</p></div>"#;
        let once = norm(raw);
        let twice = norm(&once);
        assert_eq!(once, twice);
    }

    #[test]
    fn full_document_idempotency_battery() {
        // Combined: reordering, void shape, whitespace, behavior stripping
        // — running normalize twice gives the same output.
        let raw = r#"
            <div id="z" class="a">
              <p style="color:red" onclick="x()">  hello   world  </p>
              <pre>  preserved
   indented </pre>
              <br/>
              <a href="javascript:hack()">bad</a>
              <a class="b" href="/ok" id="a">good</a>
              <script>alert(1)</script>
              <form action="x"><input name="y"/></form>
              <svg><circle r="1"></circle></svg>
            </div>
        "#;
        let once = norm(raw);
        let twice = norm(&once);
        assert_eq!(
            once, twice,
            "second pass differed:\nfirst: {once}\nsecond: {twice}"
        );
        // Spot-check invariants.
        assert!(!once.contains("script"));
        assert!(!once.contains("javascript:"));
        assert!(!once.contains("onclick"));
        assert!(!once.contains("style="));
        assert!(once.contains("svg"));
        assert!(once.contains("<br>"));
        assert!(!once.contains("<br/>"));
        // Pre content preserved.
        assert!(once.contains("  preserved\n   indented "));
    }

    #[test]
    fn empty_input_yields_empty_output() {
        assert_eq!(norm(""), "");
    }

    #[test]
    fn plain_text_input_passes_through_collapsed() {
        let out = norm("just   text   here");
        assert_eq!(out.trim(), "just text here");
    }

    #[test]
    fn entity_text_round_trip_escapes_ampersand() {
        // Input has a literal `&` in text — should be escaped to `&amp;`.
        let once = norm("<p>A & B</p>");
        assert!(once.contains("&amp;"));
        let twice = norm(&once);
        assert_eq!(once, twice, "entity escaping must be idempotent");
    }

    #[test]
    fn editing_extent_includes_inline_text_but_not_other_regions() {
        let policy = HtmlTextPolicy::Editing;
        let source = r#"<h2>Date</h2><article contenteditable="true">é<span>界</span></article><p contenteditable="true"></p>"#;
        let at = CanonicalTextPoint::new("/article[1]/span[1]", 0, 0);
        let (start, end) = policy.declared_editing_extent(source, &at).unwrap().unwrap();
        assert_eq!(policy.text_in_range(source, &start, &end).unwrap(), "é界");
        let empty = CanonicalTextPoint::new("/p[1]", 0, 0);
        assert_eq!(policy.declared_editing_extent(source, &empty).unwrap(), Some((empty.clone(),empty)));
        for declaration in ["false", "true"] {
            let guarded = format!("<article contenteditable=\"true\">a<span contenteditable=\"{declaration}\">guarded</span>b</article>");
            assert!(policy.declared_editing_extent(&guarded, &CanonicalTextPoint::new("/article[1]",0,0)).unwrap().is_none());
        }
        assert!(policy.declared_editing_extent(source, &CanonicalTextPoint::new("/h2[1]",0,0)).unwrap().is_none());
        assert!(policy.declared_editing_extent(source, &CanonicalTextPoint::new("/article[1]",0,1)).is_err());
    }

    #[test]
    fn declared_regions_validate_every_run_and_utf8_offset() {
        let html = r#"<h2>Date</h2><article contenteditable="true"><span>é</span><em contenteditable="inherit">idea</em><small contenteditable="false">Saved</small><b>tail</b></article><p contenteditable="plaintext-only"></p>"#;
        let point = |element: &str, offset| CanonicalTextPoint::new(element, 0, offset);
        let region = |a: &str, start, b: &str, end| HtmlTextPolicy::Editing.declared_editing_region(html, &point(a, start), &point(b, end));
        assert_eq!(region("/article[1]/em[1]", 4, "/article[1]/span[1]", 0).unwrap().as_deref(), Some("/article[1]"));
        assert_eq!(region("/article[1]/span[1]", 0, "/article[1]/b[1]", 4).unwrap(), None, "read-only island between editable endpoints");
        assert_eq!(region("/h2[1]", 0, "/h2[1]", 4).unwrap(), None);
        assert_eq!(region("/p[1]", 0, "/p[1]", 0).unwrap().as_deref(), Some("/p[1]"));
        assert_eq!(region("/article[1]/span[1]", 0, "/p[1]", 0).unwrap(), None);
        assert!(region("/article[1]/span[1]", 1, "/article[1]/span[1]", 2).is_err());
        assert!(region("/missing[1]", 0, "/p[1]", 0).is_err());
    }

    #[test]
    fn declared_regions_keep_nested_roots_distinct_even_with_duplicate_ids() {
        let html = r#"<article contenteditable="TRUE" id="same">outer<span contenteditable="" id="same">inner</span>end</article><aside contenteditable="false"><p contenteditable="true">local</p></aside>"#;
        let point = |element: &str, run| CanonicalTextPoint::new(element, run, 0);
        let policy = HtmlTextPolicy::Editing;
        assert_eq!(policy.declared_editing_region(html, &point("/article[1]", 0), &point("/article[1]", 1)).unwrap(), None);
        let inner = point("/article[1]/span[1]", 0);
        assert_eq!(policy.declared_editing_region(html, &inner, &inner).unwrap().as_deref(), Some("/article[1]/span[1]"));
        let local = point("/aside[1]/p[1]", 0);
        assert_eq!(policy.declared_editing_region(html, &local, &local).unwrap().as_deref(), Some("/aside[1]/p[1]"));
    }

    #[test]
    fn literal_regions_decode_text_and_metadata_without_flattening_markup() {
        let policy = HtmlTextPolicy::Editing;
        let source = "<p data-entry='17' data-reading='a&amp;b'>  &lt;code&gt; é\n🪝  </p>";
        assert_eq!(policy.literal_element_text(source, "/p[1]").unwrap(), "  <code> é\n🪝  ");
        assert_eq!(policy.element_attributes(source, "/p[1]").unwrap()["data-reading"], "a&b");
        assert_eq!(policy.literal_element_text("<p></p>", "/p[1]").unwrap(), "");
        assert!(policy.literal_element_text("<p>a<em>b</em></p>", "/p[1]").is_err());
        assert!(policy.element_attributes(source, "/p[2]").is_err());
    }

    #[test]
    fn element_inner_html_preserves_canonical_children() {
        let input = r#"<article data-owner="host"><p class="lead">one <em>two</em></p><p>three</p></article>"#;
        let article = "/article[1]";

        let inner = canonical_element_inner_html(input, article)
            .expect("canonical article should have extractable children");

        assert_eq!(inner, r#"<p class="lead">one <em>two</em></p><p>three</p>"#);
        assert_eq!(norm(&inner), inner);
    }
}
```

Literal entry and composer adapters read text through `literal_element_text`.
It decodes entities and preserves the selected whitespace policy, including an
empty region, but refuses child markup. A future rich projection cannot silently
lose its formatting through a literal adapter. `element_attributes` reads the
metadata from the same source address; it does not establish edit authority.

## Boundaries inside an editable page

A journal date and its entry occupy the same HTML document, but only the
entry belongs to the writer. `declared_editing_region` resolves a span to
its nearest `contenteditable` root. Every run in the span must resolve to
the same root, including empty leaves. This excludes a selection across
two entries or across a protected status inside an entry. Invalid attribute
values inherit; `false` stops inheritance, while an explicit inner `true`
starts a separate region. The result is a structural address against this
source reading, not a durable document identifier or a storage capability.
`declared_editing_extent` uses the same boundary for select-all. It keeps the
neighboring entries and date outside the range and refuses an extent interrupted
by a protected or separately editable region. Empty leaves remain valid ranges.

An attachment with the VisibleText scope instead selects the whole canonical
writing-text extent. The first and last decoded writing runs define its
endpoints, including inline descendants, sibling blocks and empty leaves.
Stylesheets, scripts, document titles, templates and SVG descriptions/metadata
cannot supply writing endpoints. A single range interrupted by one of these
islands is refused rather than silently editing it. This is a structural extent,
not a claim to resolve arbitrary CSS visibility. This helper supplies coordinates;
it does not admit an edit or skip protected islands. An attachment
that must protect dates, status or neighboring fields uses the declared-region
boundary above. Source-owner validation still admits or refuses a replacement. When clearing
inline text removes the original direct run, `element_text_extent` supplies a
remaining empty descendant in that same element for the next insertion. It
never borrows a neighboring field to repair the caret. The host checks that
the resulting caret still belongs to the original declared region before
publishing text and selection together; protected or nested content is not
an alternative writing target.

<a name="chunk-declared-editing-region"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#declared-editing-region`</sub>

```rust {#declared-editing-region}
impl HtmlTextPolicy {
    /// Canonical writing extent excludes metadata; callers retain editing authority.
    pub fn visible_text_extent(self, input: &str)
        -> Option<(CanonicalTextPoint, CanonicalTextPoint)>
    {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let writing = |run: &CanonicalTextRun| !run.point.element.split('/').any(|part|
            matches!(part.split('[').next(),Some("style"|"script"|"title"|"template"|"desc"|"metadata")));
        let start=runs.iter().position(writing)?;
        let end=runs.iter().rposition(writing)?;
        // One text range cannot skip a stylesheet or metadata island.
        if runs[start..=end].iter().any(|run| !writing(run)) {return None;}
        let (first,last)=(&runs[start],&runs[end]);
        let mut end = last.point.clone();
        end.byte_offset = text_run_contents(last).len();
        Some((first.point.clone(), end))
    }
    /// Text endpoints inside one retained element, including empty inline leaves.
    pub fn element_text_extent(self, input: &str, element: &str)
        -> Result<Option<(CanonicalTextPoint, CanonicalTextPoint)>, CanonicalPatchError>
    {
        let dom = parse_body_fragment(&self.normalize_html(input));
        find_element(&dom,element).ok_or_else(|| CanonicalPatchError::ElementNotFound(element.into()))?;
        let prefix=format!("{element}/");
        let runs:Vec<_>=canonical_text_runs(&dom).into_iter().filter(|run|
            run.point.element==element || run.point.element.starts_with(&prefix)).collect();
        let (Some(first),Some(last))=(runs.first(),runs.last()) else {return Ok(None)};
        let mut end=last.point.clone();end.byte_offset=text_run_contents(last).len();
        Ok(Some((first.point.clone(),end)))
    }
    /// Every text run's start point and text, in document order, from one parse.
    pub fn text_points(self, input: &str) -> Vec<(CanonicalTextPoint, String)> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        canonical_text_runs(&dom).iter().map(|run| (run.point.clone(), text_run_contents(run))).collect()
    }

}
```

<a name="chunk-declared-editing-region-2"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#declared-editing-region` · continues</sub>

```rust {#declared-editing-region}
impl HtmlTextPolicy {
    /// The full current editing region, or no range when protected/nested
    /// regions interrupt it. A single range cannot skip protected text.
    pub fn declared_editing_extent(self, input: &str, at: &CanonicalTextPoint)
        -> Result<Option<(CanonicalTextPoint, CanonicalTextPoint)>, CanonicalPatchError>
    {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let index = find_text_run_index(&runs, at)?;
        validate_text_offset(&runs[index], at.byte_offset)?;
        let Some(region) = declared_region_at(&dom, &at.element) else { return Ok(None); };
        let prefix = format!("{region}/");
        let scoped: Vec<_> = runs.iter().filter(|run|
            run.point.element == region || run.point.element.starts_with(&prefix)).collect();
        if scoped.iter().any(|run| declared_region_at(&dom, &run.point.element).as_ref() != Some(&region)) {
            return Ok(None);
        }
        let (Some(first), Some(last)) = (scoped.first(), scoped.last()) else { return Ok(None); };
        let mut end = last.point.clone();
        end.byte_offset = text_run_contents(last).len();
        Ok(Some((first.point.clone(), end)))
    }
}

impl HtmlTextPolicy {
    pub fn declared_editing_region(self, input: &str, a: &CanonicalTextPoint, b: &CanonicalTextPoint)
        -> Result<Option<String>, CanonicalPatchError>
    {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let runs = canonical_text_runs(&dom);
        let ai = find_text_run_index(&runs, a)?;
        let bi = find_text_run_index(&runs, b)?;
        validate_text_offset(&runs[ai], a.byte_offset)?;
        validate_text_offset(&runs[bi], b.byte_offset)?;
        let region = declared_region_at(&dom, &runs[ai].point.element);
        if region.is_none() { return Ok(None); }
        for run in &runs[ai.min(bi)..=ai.max(bi)] {
            if declared_region_at(&dom, &run.point.element) != region { return Ok(None); }
        }
        Ok(region)
    }
}

fn declared_region_at(dom: &RcDom, element: &str) -> Option<String> {
    let mut path = element;
    while !path.is_empty() {
        let node = find_element(dom, path)?;
        if let NodeData::Element { attrs, .. } = &node.data {
            if let Some(attr) = attrs.borrow().iter().find(|attr| attr.name.local.as_ref() == "contenteditable") {
                let value = attr.value.as_ref();
                if value.eq_ignore_ascii_case("false") { return None; }
                if value.is_empty() || value.eq_ignore_ascii_case("true") || value.eq_ignore_ascii_case("plaintext-only") {
                    return Some(path.to_owned());
                }
            }
        }
        path = path.rsplit_once('/').map_or("", |(parent, _)| parent);
    }
    None
}
```

<a name="chunk-source-object-tests"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#source-object-tests`</sub>

```rust {#source-object-tests}
#[cfg(test)]
mod source_object_tests {
    use super::*;
    fn point(offset: usize) -> CanonicalTextPoint { CanonicalTextPoint::new("/p[1]/span[1]",0,offset) }
    #[test]
    fn copied_source_is_exact_and_layout_text_stays_literal() {
        let html = "<p><span data-x0k-object-source=\"  &lt;α&gt;&#13;\n&amp;  \">é\u{fffc}界</span></p>";
        let p=HtmlTextPolicy::Editing;
        assert_eq!(p.text_in_range(html,&point(0),&point(8)).unwrap(),"é\u{fffc}界");
        assert_eq!(p.source_text_in_range(html,&point(8),&point(0)).unwrap(),"é  <α>\r\n&  界");
        assert_eq!(p.source_text_in_range(html,&point(0),&point(2)).unwrap(),"é");
        assert_eq!(p.source_text_in_range(html,&point(5),&point(8)).unwrap(),"界");
        for offset in [1,3,4,6,7,9] { assert!(p.source_text_in_range(html,&point(0),&point(offset)).is_err()); }
    }
    #[test]
    fn object_payload_is_opaque_and_clearing_keeps_a_text_target() {
        let html="<p contenteditable=\"true\"><span data-x0k-object-source=\"exact\">\u{fffc}<svg><title>drawing label</title></svg></span></p>";
        let p=HtmlTextPolicy::Editing; let (start,end)=p.declared_editing_extent(html,&point(0)).unwrap().unwrap();
        assert_eq!((start,end),(point(0),point(3)));
        let cleared=p.apply_patches(html,&[CanonicalPatch::ReplaceVisibleText {start:point(0),end:point(3),replacement:String::new()}]).unwrap();
        assert_eq!(p.text_run(&cleared,&point(0)).unwrap(),"");
        assert_eq!(p.source_text_in_range(&cleared,&point(0),&point(0)).unwrap(),"");
        assert!(p.text_run(&cleared,&CanonicalTextPoint::new("/p[1]/span[1]/svg[1]/title[1]",0,0)).is_err());
        let replaced=p.apply_patches(&cleared,&[CanonicalPatch::ReplaceVisibleText {start:point(0),end:point(0),replacement:"界".into()}]).unwrap();
        assert_eq!(p.source_text_in_range(&replaced,&point(0),&point(3)).unwrap(),"界");
        assert!(replaced.contains("drawing label"));
    }
    #[test]
    fn ambiguous_objects_refuse_copy_and_unannotated_tokens_stay_literal() {
        let p=HtmlTextPolicy::Editing;
        for html in ["<p><span data-x0k-object-source=\"exact\">\u{fffc}\u{fffc}</span></p>",
            "<p><span data-x0k-object-source=\"\">\u{fffc}</span></p>"] {
            assert!(p.source_text_in_range(html,&point(0),&point(3)).is_err());
        }
        assert_eq!(p.source_text_in_range("<p><span>\u{fffc}</span></p>",&point(0),&point(3)).unwrap(),"\u{fffc}");
    }
}
```

## Composing the module

## Marked elements

A host can place content of its own inside a page: an excerpt shown in a
transclusion, editable where it stands, is one. It marks the element that
holds it with an attribute. `marked_elements` lists those elements by path,
each with the attribute's value, and `without_marked` gives the page without
them, so the page's own text can be compared and written back as if they
were not there. Paths outside a marked element are the same with or without
it, because a marked element is placed inside an element of the page, never
beside one.

<a name="chunk-marked-elements"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#marked-elements`</sub>

```rust {#marked-elements}
impl HtmlTextPolicy {
    /// Every element carrying `attribute`, by path, with the attribute's
    /// value, in document order. One inside another marked element is not
    /// listed: it belongs to the outer one.
    pub fn marked_elements(self, input: &str, attribute: &str) -> Vec<(String, String)> {
        let dom = parse_body_fragment(&self.normalize_html(input));
        let mut out = Vec::new();
        if let Some(html) = html_root(&dom) { collect_marked(&html, "", attribute, &mut out); }
        out
    }
    /// `input` without every element carrying `attribute`, content and all.
    pub fn without_marked(self, input: &str, attribute: &str) -> String {
        let normalized = self.normalize_html(input);
        let dom = parse_body_fragment(&normalized);
        strip_marked(&dom.document, attribute);
        serialize_body_fragment(&dom, normalized.len(), self)
    }
}

fn html_root(dom: &RcDom) -> Option<Handle> {
    dom.document.children.borrow().iter()
        .find(|node| matches!(&node.data, NodeData::Element { name, .. } if name.local.as_ref() == "html"))
        .cloned()
}

fn marked_value(node: &Handle, attribute: &str) -> Option<String> {
    let NodeData::Element { attrs, .. } = &node.data else { return None };
    let value = attrs.borrow().iter().find(|attr| attr.name.local.as_ref() == attribute).map(|attr| attr.value.to_string());
    value
}

fn collect_marked(node: &Handle, path: &str, attribute: &str, out: &mut Vec<(String, String)>) {
    let mut same_tag_index: BTreeMap<String, usize> = BTreeMap::new();
    for child in node.children.borrow().iter() {
        let NodeData::Element { name, .. } = &child.data else { continue };
        let tag = name.local.as_ref().to_string();
        let index = same_tag_index.entry(tag.clone()).or_default();
        *index += 1;
        let child_path = format!("{path}/{tag}[{index}]");
        match marked_value(child, attribute) {
            Some(value) => out.push((child_path, value)),
            None => collect_marked(child, &child_path, attribute, out),
        }
    }
}

fn strip_marked(node: &Handle, attribute: &str) {
    node.children.borrow_mut().retain(|child| marked_value(child, attribute).is_none());
    for child in node.children.borrow().iter() { strip_marked(child, attribute); }
}

#[cfg(test)]
mod marked_tests {
    use super::*;

    #[test]
    fn marked_elements_are_listed_by_path_and_removed_whole() {
        let page = "<p>Before.</p><div class=\"transclusion\" data-ref=\"x0k:wiki/q\"><div data-x0k-excerpt=\"x0k:wiki/q\"><p>Shown <em>here</em>.</p><div data-x0k-excerpt=\"x0k:wiki/inner\"><p>Deeper.</p></div></div></div><p>After.</p>";
        let policy = HtmlTextPolicy::Editing;
        assert_eq!(policy.marked_elements(page, "data-x0k-excerpt"), vec![("/div[1]/div[1]".to_string(), "x0k:wiki/q".to_string())]);
        let without = policy.without_marked(page, "data-x0k-excerpt");
        assert_eq!(without, policy.normalize_html("<p>Before.</p><div class=\"transclusion\" data-ref=\"x0k:wiki/q\"></div><p>After.</p>"));
        assert_eq!(policy.text_run(page, &CanonicalTextPoint::new("/p[2]", 0, 0)).unwrap(), "After.", "paths outside are unchanged");
    }
}
```

<a name="chunk-root"></a><sub>[`src/html_canonical.rs`](../../crates/x0k-folio/src/html_canonical.rs) · `#root` · assembles [module-doc](#chunk-module-doc) · [policy-sets](#chunk-policy-sets) · [apply-patches](#chunk-apply-patches) · [describe-text-changes](#chunk-describe-text-changes) · [compare-text-projections](#chunk-compare-text-projections) · [project-text-children](#chunk-project-text-children) · [serialized-blocks](#chunk-serialized-blocks) · [canonical-scope](#chunk-canonical-scope) · [serialized-text-changes](#chunk-serialized-text-changes) · [serialized-blocks-tests](#chunk-serialized-blocks-tests) · [block-list-change](#chunk-block-list-change) · [keyed-children](#chunk-keyed-children) · [parse-and-walk](#chunk-parse-and-walk) · [source-object-text](#chunk-source-object-text) · [source-object-tests](#chunk-source-object-tests) · [declared-editing-region](#chunk-declared-editing-region) · [marked-elements](#chunk-marked-elements) · [apply-patch-impls](#chunk-apply-patch-impls) · [serializer](#chunk-serializer) · [text-helpers](#chunk-text-helpers) · [tests](#chunk-tests)</sub>

```rust {#root}
<<module-doc>>

<<policy-sets>>

<<apply-patches>>

<<describe-text-changes>>

<<compare-text-projections>>

<<project-text-children>>

<<serialized-blocks>>

<<canonical-scope>>

<<serialized-text-changes>>

<<serialized-blocks-tests>>

<<block-list-change>>

<<keyed-children>>

<<parse-and-walk>>

<<source-object-text>>

<<source-object-tests>>

<<declared-editing-region>>

<<marked-elements>>

<<apply-patch-impls>>

<<serializer>>

<<text-helpers>>

<<tests>>
```

The genuinely hard part of this module is not any one function — it is
that "canonical" is a *social* contract between four parties: this
serializer, the Loro diff path, the structural parsers, and the themes.
Idempotence makes the contract checkable from inside, and the
idempotency battery is the strongest test in the crate for that reason.
What no test here can check is the fourth party — whether a theme
depends on a serialization detail (say, attribute order) beyond the
promised invariants. The invariants list at the top of the module is
therefore the interface; anything not promised there is free to change.
