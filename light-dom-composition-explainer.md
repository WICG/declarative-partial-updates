# Explainer: Light-DOM Composition (`slotroot`)

> **Status:** Early Conceptualization / Draft Explainer
> **Related Discussions:** [WICG/webcomponents#909](https://github.com/WICG/webcomponents/issues/909) ("open-stylable" Shadow Roots), [#1052](https://github.com/WICG/webcomponents/issues/1052) (open-stylable user stories), [#1049](https://github.com/WICG/webcomponents/issues/1049) (Shadow DOM opt-in feature flags), [#889](https://github.com/WICG/webcomponents/issues/889) (`::slotted()` combinators), [#1081](https://github.com/WICG/webcomponents/issues/1081) (`connectedCallback` timing)

---

## Summary

Today, `<slot>`-based composition on the web platform is inseparably coupled to **Shadow DOM** and its separate, encapsulated DOM tree. Authors who want `<slot>` projection—live distribution of children into a layout/chrome structure with fallback content—without style, DOM, event, form, ARIA, or selection encapsulation have no native primitive.

This explainer proposes **Light-DOM Composition** via a global **`slotroot`** attribute paired with **purely opt-in composed-tree APIs**:

1. **`slotroot` forks only the flat tree** (which governs rendering, the accessibility tree, CSS inheritance, and flat-tree platform features), leaving the DOM tree completely intact.
2. **Regular DOM accessors, CSS selectors, events, and `Range`s are 100% unaffected.**
3. **Opt-in additive APIs**—`:composed(...)` in CSS, `{ composed: true }` on `addEventListener`, unified `{ composed, shadowRoots }` options across DOM traversal/query and selection methods (aligning with `Selection.getComposedRanges()` and `Document.caretPositionFromPoint()`), and host/slottable helpers (`slotRoot`, `slottables`, `replaceSlottables`)—expose the flat-tree separation explicitly when wanted.

```html
<my-card>
  <div class="card" slotroot>
    <header><slot name="title">Untitled</slot></header>
    <main><slot></slot></main>
    <footer><button>OK</button></footer>
  </div>

  <h1 slot="title">Welcome</h1>
  <p>Thanks for reading my card.</p>
</my-card>
```

---

## Motivation & Problem Statement

### The Bundling Problem

Shadow DOM bundles five distinct capabilities into a single separate-tree primitive:

1. **Composition / Slotting** (flat-tree projection of host children into `<slot>` elements)
2. **Style encapsulation** (upper- and lower-bound CSS scoping)
3. **DOM encapsulation** (`childNodes` hiding, `querySelector` / `id` isolation)
4. **Event boundary** (`target` / `relatedTarget` retargeting, `composed` filtering)
5. **Form, ARIA, focus, and selection boundaries**

For self-contained, third-party widgets (like `<video>` or embeddable controls), this bundle is essential. For **application components, HTML-first sites, and Light-DOM Web Components**, developers frequently want **(1) Composition** while actively fighting **(2)–(5)**.

Over the last decade, the platform has accumulated a growing stack of specs designed to poke holes back through Shadow DOM's boundary:
- **CSS:** `::part()`, `exportparts`, `adoptedStyleSheets`, open-stylable proposals (`#909`), `@sheet`, `@shadow` (`#1053`)
- **Forms:** `ElementInternals`, `formAssociated`
- **ARIA / Labels / Invokers:** `referenceTarget` Phase 1 & Phase 2 (`#1111`), event retargeting (`#1098`)
- **Selection:** `Selection.getComposedRanges()`
- **Events & Focus:** `composed`, `composedPath()`, `delegatesFocus`, `relatedTarget` workarounds
- **Tooling / Deep Linking:** Shadow-piercing test selectors, broken `#fragment` navigation

### Why Shadow DOM Feature Flags Aren't Enough

Proposals to disable encapsulation flags on `ShadowRoot` (e.g., `attachShadow({ mode: 'none' })` in `#1049`) run into structural limits inherent to having a **separate tree**:
- **Cross-boundary CSS combinators:** Browser engines (notably WebKit) have been clear that CSS selectors cannot be evaluated across `TreeScope` boundaries (e.g., `.dark-mode .card button`).
- **`Selection` / `Range`:** A DOM `Range` must live in a single tree; a separate `ShadowRoot` tree inherently splits selection.
- **DOM traversal & `querySelector`:** Either `document.querySelector()` and `parentNode` stop at the boundary (preserving the wall), or they pierce a detached root (breaking fundamental `parentNode` / `childNodes` tree invariants).

### Why Today's Light-DOM Workarounds Fall Short

Developers who abandon Shadow DOM (e.g., Light-DOM Lit, Svelte `shadow: "none"`, Stencil non-shadow mode, Eleventy/WebC, GitHub's `@github/*` custom elements, vanilla HTML-first components) cannot use `<slot>` natively. Wrapping children in JS requires destructively moving nodes (`wrapper.append(...this.childNodes)`), which:
1. **Breaks streaming & `connectedCallback()` timing (`#1081`):** `connectedCallback()` runs at the opening tag before children are parsed, forcing `MutationObserver` or `requestAnimationFrame` hacks.
2. **Disconnects and reconnects children:** Reloads `<iframe>`s, resets `<video>`/`<audio>`, loses focus, restarts CSS animations, and re-fires custom element lifecycle callbacks.
3. **Breaks `parentNode` ownership:** Breaks `my-card > h1` CSS selectors and breaks parent-child tracking in consuming frameworks.
4. **Fails on dynamic updates:** Appending a new child later lands outside the wrapper unless a persistent `MutationObserver` relocates it.

---

## Goals & Non-Goals

### Goals
- Provide **live, declarative `<slot>` composition** (named slots, default slot, fallback content, re-slotting, `slotchange`, `assignedNodes()`) within a single Light-DOM tree.
- Preserve **100% backwards-compatible regular DOM behavior**: `childNodes`, `children`, `parentNode`, `querySelector`, `getElementById`, `<form>`, `<label for>`, ARIA IDREFs, `#hash` navigation, and regular CSS selectors behave identically to normal Light DOM.
- Support **full page CSS**, including global stylesheets, Tailwind/Bootstrap, resets, and descendant combinators (`.dark-mode .card button`), without crossing `TreeScope` boundaries.
- Work **declaratively in HTML with zero JS**, stream cleanly during parsing, and degrade gracefully in non-supporting browsers.
- Offer **symmetric, opt-in composed-tree APIs** for CSS, events, DOM queries, and selection (many of which also benefit Shadow DOM).

### Non-Goals
- **Replacing Shadow DOM for consumer-proof / encapsulated widgets.** Because `[slotroot]` elements live in `host.childNodes`, consumers calling `host.innerHTML = ''` or `host.textContent = ''` *will* overwrite them. `slotroot` is explicitly designed for **cooperative Light-DOM composition**, not untrusted or consumer-proof encapsulation.
- **Piercing `ShadowRoot` boundaries.** All composed-tree APIs proposed here respect `ShadowRoot` encapsulation and stay within the current `TreeScope` (unless an existing Shadow DOM API already permits piercing open roots).
- **Automatic ID scoping.** Internal ARIA relationships in JS components are already handled collision-free by ARIA Element Reflection (`ariaControlsElements`, `ariaLabelledByElements`, etc.); SSR templates handle unique IDs via standard ID generation.

---

## Core Proposal: The `slotroot` Attribute

> **What does "the flat tree" mean here?**
> In web platform specifications ([`css-shadow-1` `#flat-tree`](https://drafts.csswg.org/css-shadow-1/#flat-tree)), the **flat tree** is not merely the visual render/box tree. It is the unified post-slotting tree that governs:
> - **Rendering** (layout, box generation, paint, hit-testing, `innerText`, `offsetParent`, `scrollParent`)
> - **The accessibility tree** (semantic hierarchy exposed to assistive technologies, ARIA containment, excluding unslotted nodes and unused `<slot>` fallbacks)
> - **Styling & interaction** (CSS property/custom-property inheritance, `@container`, `content-visibility`, `:hover`/`:active`/`:focus-within`, `inert` & modal `<dialog>`, `hidden="until-found"`, popover nesting/light-dismiss, sequential focus navigation, view transitions, anchor positioning, scroll-driven animations)
>
> `slotroot` modifies **the flat tree**—nothing in the DOM tree itself changes.

### Syntax & Partitioning Model

`slotroot` is a global enumerated HTML attribute (`""` / `"named"` by default, or `"manual"` for imperative `slot.assign(...)`). Just like `shadowRoot`, **each host has at most one active `slotroot` child**.

For any element `P` that does **not** have a `ShadowRoot` (author or UA):

- If `P` has **no** direct child with the `slotroot` attribute, `P`'s flat-tree children are simply its normal DOM children.
- If `P` has one or more direct children with the `slotroot` attribute, the **first** such child `R` becomes `P`'s active `slotRoot` (analogous to `<summary>` in `<details>` and `<legend>` in `<fieldset>`), partitioning `P`'s direct DOM children into:
  1. **The slot root (`R`)**: `P`'s sole **flat-tree child**.
  2. **Slottables** (all other direct children of `P`, including text nodes and any subsequent `[slotroot]` siblings): omitted as direct flat-tree children of `P`; instead, they are assigned to `<slot>` elements owned by `P` using the standard slot assignment algorithm (`named` or `manual` per `R`'s `slotroot` attribute value). Unassigned slottables do not appear in the flat tree (and therefore are neither rendered nor exposed as nodes in the accessibility tree).

```mermaid
flowchart TD
  subgraph DOM["DOM Tree (Untouched)"]
    direction TB
    hostD["my-card"]
    cardD["div.card (slotroot)"]
    hdrD["header"]
    slotTitleD["slot name=title"]
    mainD["main"]
    slotDefD["slot"]
    h1D["h1 slot=title"]
    pD["p"]

    hostD --> cardD
    hostD --> h1D
    hostD --> pD
    cardD --> hdrD
    cardD --> mainD
    hdrD --> slotTitleD
    mainD --> slotDefD
  end

  subgraph Flat["Flat Tree (Rendering, Accessibility Tree, Inheritance)"]
    direction TB
    hostF["my-card"]
    cardF["div.card (slotroot)"]
    hdrF["header"]
    slotTitleF["slot name=title"]
    mainF["main"]
    slotDefF["slot"]
    h1F["h1 slot=title"]
    pF["p"]

    hostF --> cardF
    cardF --> hdrF
    cardF --> mainF
    hdrF --> slotTitleF
    slotTitleF --> h1F
    mainF --> slotDefF
    slotDefF --> pF
  end
```

### Wrapper-Free Layouts & Manual Slotting

- **Grid / Flex pass-through:** When the host `<my-card>` itself is a grid or flex container and its chrome needs multiple top-level items (`<header>`, `<main>`, `<footer>`), the single `[slotroot]` element can use `display: contents` (or act as the grid/flex container itself):
  ```html
  <my-card style="display: grid; grid-template-rows: auto 1fr auto;">
    <div slotroot style="display: contents;">
      <header><slot name="title">Untitled</slot></header>
      <main><slot></slot></main>
      <footer><button>OK</button></footer>
    </div>

    <h1 slot="title">Welcome</h1>
    <p>Body content.</p>
  </my-card>
  ```
- **Manual slot assignment:** Because each host has a single active `slotroot`, per-host slotting options live cleanly on the attribute itself—`<div slotroot="manual">` enables imperative `slot.assign(...nodes)` just like `attachShadow({ slotAssignment: 'manual' })`, with no cross-sibling conflicts.
- **Engine simplicity:** Having a single active `slotRoot` per host mirrors `ShadowRoot` directly—`P`'s flat-tree children are simply `[P.slotRoot]` (a single pointer on `ElementRareData`, with no sibling-filtering loop in `FlatTreeTraversal`).

### Slot Ownership, Nesting & Acyclicity

For any `<slot>` element `S`:
1. Walk up `S`'s inclusive DOM ancestors (`S`, `S.parentElement`, ...), stopping at any `ShadowRoot`. Let `R` be the first ancestor that is its parent's **active `slotRoot`** (i.e., `R.parentElement?.slotRoot === R`):
   - If such an `R` exists, `S`'s **slot host** is `R.parentElement`.
   - If a `ShadowRoot` is reached first, standard Shadow DOM slotting applies.
   - Otherwise, `S` is inactive (its own fallback children appear in the flat tree as today).

This guarantees two key properties:
- **Acyclicity:** Every `<slot>` owned by `P` lies inside `P.slotRoot`, and can only slot `P`'s other direct children—strictly disjoint subtrees. Cycles in the flat tree are structurally impossible.
- **Multi-level re-slotting:** A `<slot>` placed as a non-`slotRoot` child of an inner host `H` (which has its own `H.slotRoot`) is both owned by the outer host `P` *and* acts as a slottable of `H`, forwarding nodes across nested light-DOM components identically to Shadow DOM.
- **ShadowRoot precedence:** If an element has an author or UA `ShadowRoot` (such as `<details>`, `<select>`, or a shadow-using custom element), the `ShadowRoot` takes precedence and `P.slotRoot` is `null`.

### DOM Tree vs. Flat Tree Reference

| Capability | Tree Used | Behavior with `slotroot` |
|---|---|---|
| `parentNode`, `childNodes`, `children`, `innerHTML`, `textContent` | **DOM tree** | Unchanged |
| `querySelector`, `getElementById`, `contains`, `closest` | **DOM tree** | Unchanged (opt-in `{ composed, shadowRoots }` for flat tree) |
| Regular CSS selectors, combinators, `@scope`, `sibling-index()` | **DOM tree** | Unchanged (opt-in `:composed(...)` for flat tree) |
| `<form>`, `<label for>`, ARIA IDREFs, `#fragment` links | **DOM tree** | Unchanged—works seamlessly across `[slotroot]` |
| Layout, paint, hit-testing, **accessibility tree**, `innerText` | **Flat tree** | Uses `slotRoot` + `<slot>` projection |
| `offsetParent`, `scrollParent`, `checkVisibility()` | **Flat tree** | Layout/CSSOM accessors see `[slotroot]` ancestors |
| CSS inheritance, `@container`, `content-visibility`, `inert`, popovers, `:hover`, `:active`, `:focus-within` | **Flat tree** | Flows through `slotRoot` → `<slot>` → slotted nodes |
| Sequential focus navigation (Tab order) | **Flat tree** *(needs HTML update)* | Follows `slotRoot` + `<slot>` order; unslotted siblings skipped |
| Default `addEventListener` | **DOM tree** | Unchanged, zero retargeting / `relatedTarget` hiding |
| `addEventListener(..., { composed: true })` | **Flat tree** | Fires along flat-tree ancestors inside `slotRoot` |
| `slot.assignedNodes()`, `node.assignedSlot`, `slotchange` | **Flat tree** | Works identically to open Shadow DOM |

### Flat Tree Spec Integration

Updating the platform's canonical [`flat tree`](https://drafts.csswg.org/css-shadow-1/#flat-tree) algorithm in **CSS Shadow (`css-shadow-1`)** requires a single branch right after `shadow host` (so `ShadowRoot` keeps precedence):

- If *pending node* has a non-null `slotRoot`, append `[pending node's slotRoot]` to *pending nodes* with *pending node* as its associated parent.

In **WHATWG DOM**, `#shadow-tree-slots` generalizes slot ownership from `ShadowRoot` to either a `slotRoot` host or a `ShadowRoot`.

Once `#flat-tree` includes `slotRoot`, most platform specifications already delegate to `#flat-tree` and work out of the box:
- **Accessibility tree** (Core-AAM / AccName / browser a11y trees: slotted content appears inside `[slotroot]`'s semantic hierarchy; unslotted siblings and unused `<slot>` fallbacks are excluded from the a11y tree while remaining referenceable for accessible names like `display: none`).
- **HTML:** `inert` & modal `<dialog>` inertness, `hidden="until-found"` ancestor revealing, popover nesting & light-dismiss, scrollable-region focusability, and `innerText`.
- **CSS & CSSOM:** Property inheritance, `@container` queries (`css-conditional-5`), `content-visibility` / containment (`css-contain-2`), `interactivity` (`css-ui-4`), anchor positioning order (`css-anchor-position-1`), scroll-driven animations & `timeline-scope` (`scroll-animations-1`), view transitions & `view-transition-group` (`css-view-transitions-1/2`), scroll markers `:target-before` / `:target-after` (`css-overflow-5`), `:hover` / `:active` / `:focus-within` (`selectors-4`), and `checkVisibility()` (`cssom-view-1`).
- *(Meanwhile, `sibling-index()` / `sibling-count()` in `css-values-5` explicitly operate on the DOM tree, remaining consistent with `:nth-child()`.)*

Four specific spec touchpoints require explicit updates or design decisions:
1. **HTML Sequential Focus Navigation (`focus navigation scope owner`):** HTML currently hardcodes `shadow host` and `shadow root` instead of `#flat-tree`. `associated focus navigation owner` must be extended for `slotRoot` hosts (non-`slotRoot` children → `element.assignedSlot`; `slotRoot` → host), and we must decide whether a `slotRoot` host scopes positive `tabindex` like a shadow host or preserves document-wide `tabindex` order.
2. **DOM Event Dispatch (`get the parent`):** DOM's `get the parent` for slottables currently routes unconditionally through `assignedSlot`. To keep default `addEventListener` strictly DOM-tree, event dispatch must distinguish shadow-assigned slots (always in the default event path) from `slotRoot`-assigned slots (only invoke `{ composed: true }` listeners between `<slot>` and `slotRoot`, without double-visiting the host).
3. **CSSOM-View `offsetParent` & `scrollParent`:** Both walk the flat tree and only filter `closed-shadow-hidden` ancestors, so they will return elements inside `slotRoot` (matching actual layout/scrolling behavior).
4. **UA Shadow Roots & `delegatesFocus`:** Built-in elements with UA shadow roots (e.g., `<details>`, `<select>`) keep precedence over `slotroot`. `delegatesFocus` remains Shadow-DOM-only unless opted in later.

---

## Opt-In Additive APIs

The unifying design rule across HTML, CSS, Events, DOM, and Selection is:

> **Regular APIs stay pure DOM tree. Flat-tree awareness is always explicit via `{ composed: true }`, `:composed(...)`, or `slot*` APIs.**

### 1. CSS: `:composed()`, `@scope` Synergy, and Progressive Enhancement

#### Natural Synergy with `@scope`
Because slotted siblings live *outside* `[slotroot]` in the DOM tree, an implicit `@scope` inside `[slotroot]` automatically scopes component styles to the chrome **without leaking into slotted content**, while page stylesheets still flow freely into both:

```html
<my-card>
  <div class="card" slotroot>
    <style>
      @scope {
        .card { border: 1px solid #ccc; }
        header { background: #eee; } /* Never leaks into slotted <header>s! */
      }
    </style>
    <header><slot name="title"></slot></header>
    <main><slot></slot></main>
  </div>
  <h1 slot="title">Welcome</h1>
</my-card>
```

#### The `:composed(<complex-selector>)` Pseudo-Class
Because normal CSS selectors match the DOM tree, `.card header h1` will not match `<h1 slot="title">`. Rather than introducing same-scope `::slotted()` (which has awkward cascade interactions and cannot match descendants of slotted nodes—see `#889`), we introduce a **`:composed(<complex-selector>)`** pseudo-class evaluated right-to-left against the **flat tree within the current `TreeScope`** (never crossing a `ShadowRoot` boundary):

```css
/* Match <h1> slotted inside <header> of .card: */
:composed(.card header h1) { font-size: 2rem; }

/* Match descendants inside slotted content (solves #889): */
:composed(.card header span.accent) { color: rebeccapurple; }

/* Replace ::slotted() with normal specificity & cascade: */
:composed(slot[name="title"] > h1) { margin: 0; }
:composed(slot[name="icon"] > *) { width: 1em; }
```

Key properties of `:composed(...)`:
- **Single `TreeScope`:** Stops at any `ShadowRoot` boundary, respecting engine architectures that prohibit cross-`TreeScope` selector matching.
- **Specificity:** Same as `:is()` (highest specificity of its matching selector argument).
- **Literal flat tree for `>`:** `<slot>` remains a node in the flat tree (`header h1` and `slot[name="title"] > h1` match; `header > h1` does not, consistent with `display: contents`).
- **Bounded invalidation:** Only rules using `:composed(...)` mark their features in the engine's `RuleFeatureSet` to step through light-DOM `<slot>`s during invalidation (and bypass the DOM-ancestor Bloom filter). Disallowing `:composed()` inside `:has()` prevents cross-tree invalidation blowups.

#### `:slotroot`, `:slotted`, and Zero-JS Progressive Enhancement
- **`:slotroot`** matches an active element acting as a `slotroot` for its parent.
- **`:slotted`** (no-argument pseudo-class) matches a node currently assigned to a `<slot>`.
- These recover `:first-child` ergonomics (`my-card > :nth-child(1 of :not(:slotroot))` or `my-card > :nth-child(1 of :slotted)`) **and** provide clean zero-JS progressive enhancement in older browsers:

```css
/* In browsers without slotroot support, hide the chrome so only light DOM renders: */
@supports not selector(:slotroot) {
  [slotroot] { display: none; }
}
```

### 2. Events: Opt-In `{ composed: true }` Listeners

- **Default `addEventListener`:** Bubbles strictly along the **DOM tree** (`<h1>` → `<my-card>` → `document`). No `event.target` rewriting, no `relatedTarget` hiding, no surprise detours through `[slotroot]`.
- **Opt-in composed listener:**
  ```js
  header.addEventListener('click', (e) => {
    // Fires when clicking <h1> slotted into <header>, with e.target === h1!
  }, { composed: true });
  ```
  - Participates in flat-tree event dispatch (within the same `TreeScope` or across open slots).
  - For boundary events (`mouseenter`/`mouseleave`, `focusin`/`focusout`), `{ composed: true }` evaluates containment in the flat tree without ever hiding `relatedTarget`.

### 3. DOM Accessors, Queries, and Host/Slottable Helpers

#### Host & Slottable Helpers (on `Element` and `ElementInternals`)
```webidl
partial interface Element {
  readonly attribute Element? slotRoot;
  readonly attribute NodeList slottables; // direct children excluding slotRoot
  undefined replaceSlottables((Node or DOMString)... nodes);
  undefined setSlottableHTML(DOMString html); // Sanitizer-integrated variant
};

partial interface ElementInternals {
  readonly attribute Element? slotRoot;
};
```
These give both component authors and consuming frameworks (React, Lit, Vue, HTMX, Idiomorph) a canonical way to inspect and update consumer content without touching `[slotroot]`.

#### Unified `ComposedTreeOptions` (`{ composed, shadowRoots }`) Across DOM & Selection

Existing platform APIs (`Selection.getComposedRanges({ shadowRoots })` and `Document.caretPositionFromPoint(x, y, { shadowRoots })`) already use `sequence<ShadowRoot>` as a capability token for crossing shadow boundaries. Extending that same dictionary across flat-tree DOM traversal and query methods unifies Light-DOM `slotroot` and Shadow DOM under one consistent encapsulation rule:

```webidl
dictionary ComposedTreeOptions {
  boolean composed = false;
  sequence<ShadowRoot> shadowRoots = [];
};
```

- **`{ composed: true }` (empty `shadowRoots`):** Walks **light-DOM `slotroot` flat-tree boundaries only**—guaranteed to stay within the current `TreeScope` (never silently entering an unrelated `ShadowRoot`, even an open one, preserving `getComposedRanges()`'s encapsulation discipline).
- **`{ shadowRoots: [sr1, sr2] }`** *(implies `composed: true`)*: Walks light-DOM `slotroot`s **plus** the explicitly passed `ShadowRoot`s—working uniformly for both **open and closed** shadow roots because holding a `ShadowRoot` reference serves as the capability token.

```js
// Light-DOM slotroot only (guaranteed same TreeScope):
header.contains(h1, { composed: true });          // true
h1.closest('.card', { composed: true });          // <div class="card" slotroot>
header.querySelector('h1', { composed: true });   // <h1 slot="title">
document.createTreeWalker(card, NodeFilter.SHOW_ELEMENT, { composed: true });

// Light-DOM slotroot + specific open or closed ShadowRoots:
root.contains(deepNode, { shadowRoots: [this.#shadow] });
deepNode.closest('.outer', { shadowRoots: [this.#shadow] });
root.querySelectorAll('.item', { shadowRoots: [sr1, sr2] });
document.createTreeWalker(root, NodeFilter.SHOW_ELEMENT, { shadowRoots: [sr1] });
```

| API | `{ composed: true }` (`slotroot` only) | `{ shadowRoots: [sr] }` (`slotroot` + listed ShadowRoots) |
|---|---|---|
| `Selection.getComposedRanges(opts)` *(existing)* | Piecewise flat-order `StaticRange[]` across `slotroot`s | Same + enters listed `shadowRoots` |
| `document.caretPositionFromPoint(x, y, opts)` *(existing)* | Resolves in `slotroot` flat tree | Same + enters listed `shadowRoots` |
| `node.contains(other, opts)` | Flat-tree containment across `slotroot`s | Same + crosses listed `shadowRoots` |
| `el.closest(sel, opts)` | Flat-tree ancestor search across `slotroot`s | Same + walks across listed `shadowRoots` |
| `root.querySelector[All](sel, opts)` | Flat-tree search across `slotroot`s | Same + descends into listed `shadowRoots` |
| `document.createTreeWalker(root, mask, opts)` | Flat-tree traversal across `slotroot`s | Same + enters listed `shadowRoots` |

*Notes:*
- Unlike live CSS rules, `querySelector[All]` and `closest` are one-shot imperative JS calls (no `RuleSet` invalidation cost), so evaluating combinators across explicitly passed `shadowRoots` is bounded to the call itself.
- `addEventListener` intentionally stays at `{ composed: true }` (same-`TreeScope` light-DOM `slotroot` dispatch) rather than taking `shadowRoots`, to avoid weakening Shadow DOM's `composed: false` / event-retargeting boundary (whether `shadowRoots` on `addEventListener` makes sense is left as an open question).

### 4. Selection, Range, and Editing

When a `[slotroot]` wraps content both *before* and *after* a `<slot>`, visual/flat order diverges from DOM order:

```html
<my-card>
  <div slotroot>
    <p id="a">Before</p>
    <slot></slot>
    <p id="b">After</p>
  </div>
  <p id="c">Middle</p>
</my-card>
```

Visual order is `#a → #c → #b`, whereas DOM order is `#a → #b → #c`. A single DOM `Range(#a, #c)` would mistakenly include `#b` (`"Before After Middle"`).

- **`Selection.getComposedRanges()`** (which already returns `sequence<StaticRange>`) returns **piecewise-contiguous DOM `StaticRange`s in visual/flat order**: `[StaticRange(#a), StaticRange(#c)]`.
  - Each `StaticRange` is valid in standard DOM order.
  - Concatenating them yields the exact visual selection (`"Before Middle"`).
- **`InputEvent.getTargetRanges()`** returns the same piecewise flat-order `StaticRange[]` so `beforeinput` and `contenteditable` operate on the visually selected nodes without accidentally mutating `#b`.

---

## Walkthrough Examples

### Example 1: Zero-JS SSR Card with Global CSS / Tailwind + Progressive Enhancement

```html
<style>
  @supports not selector(:slotroot) {
    [slotroot] { display: none; }
  }
</style>

<article class="my-card">
  <div class="rounded-xl border shadow-sm p-4" slotroot>
    <div class="flex items-center justify-between border-b pb-2">
      <slot name="title">Untitled</slot>
      <slot name="badge"></slot>
    </div>
    <div class="prose mt-3">
      <slot></slot>
    </div>
  </div>

  <h2 slot="title" class="text-lg font-bold">Quarterly Report</h2>
  <span slot="badge" class="badge">New</span>
  <p>Revenue grew 18% year-over-year.</p>
</article>
```

- Works with zero JavaScript, full Tailwind/global CSS, and zero FOUC.
- In unsupported browsers, `[slotroot]` hides cleanly and the semantic `<article>` renders its heading, badge, and paragraph directly.

### Example 2: Streaming Light-DOM Custom Element (No `MutationObserver`, No ARIA Hacks)

```html
<template id="disclosure-tpl">
  <div class="disclosure" slotroot>
    <button type="button" aria-expanded="false">
      <slot name="summary">Details</slot>
    </button>
    <div class="panel" hidden>
      <slot></slot>
    </div>
  </div>
</template>

<my-disclosure>
  <span slot="summary">Shipping Policy</span>
  <p>Orders ship within 2 business days.</p>
  <label>ZIP <input name="zip"></label> <!-- Participates natively in outer <form>! -->
</my-disclosure>

<script>
  class MyDisclosure extends HTMLElement {
    connectedCallback() {
      // Runs at opening tag—children parsed afterwards slot automatically while streaming!
      if (!this.slotRoot) {
        const root = document.getElementById('disclosure-tpl').content.cloneNode(true);
        this.prepend(root);
      }

      const btn = this.slotRoot.querySelector('button');
      const panel = this.slotRoot.querySelector('.panel');

      // Collision-free internal ARIA without string IDs:
      btn.ariaControlsElements = [panel];

      // Listen for clicks on <button> OR anything slotted into its <slot name="summary">:
      btn.addEventListener('click', () => {
        const expanded = btn.getAttribute('aria-expanded') === 'true';
        btn.setAttribute('aria-expanded', String(!expanded));
        panel.hidden = expanded;
      }, { composed: true });
    }
  }
  customElements.define('my-disclosure', MyDisclosure);
</script>
```

- `<input name="zip">` submits with an enclosing `<form>` without `ElementInternals` / `formAssociated`.
- Multiple `<my-disclosure>` instances never collide on internal IDs.
- Appending new `<p>` children to `<my-disclosure>` at runtime slots them automatically into `.panel`.

---

## Alternatives Considered

| Approach | Style / Combinators | Forms / ARIA / Selection / Events | Child Contention (`innerHTML` / VDOM) | Engine Complexity |
|---|---|---|---|---|
| **Shadow DOM + Sheet Sharing (`#909`)** | Shared sheets only; no cross-boundary combinators | Still isolated (needs `referenceTarget`, `ElementInternals`, `getComposedRanges`) | **Protected** (separate tree) | Medium (sheet inheritance/cascade) |
| **Shadow DOM Feature Flags (`mode: "none"`, `#1049`)** | Still blocked by `TreeScope` boundary for combinators | Still separate tree (`Range`, `parentNode`, `querySelector` clash) | **Protected** (separate tree) | High (combinatorial flag matrix) |
| **Dedicated element (`<layout>`, `<shell>`, `<compose>`)** | Same as `slotroot` | Same as `slotroot` | Shared (`childNodes`) | Similar to `slotroot`, but forces an extra wrapper node |
| **Userland Light-DOM (`MutationObserver` + moving nodes)** | Works | Breaks `parentNode`, reloads iframes/media, loses focus | Worse (moves consumer nodes out of host!) | None (pushed onto authors/frameworks) |
| **`slotroot` + Opt-in Composed APIs (this proposal)** | **Full page CSS + `@scope` + `:composed()`** | **Full Light-DOM behavior** (no walls) | Shared (`childNodes`; mitigated by `replaceSlottables`) | Medium-High (decouples `SlotAssignment` from `ShadowRoot`) |

### Complementary, Not Mutually Exclusive
`slotroot` and Shadow DOM sheet-sharing (`#909`) serve different ends of the spectrum:
- **Shadow DOM** remains the right tool for encapsulated, consumer-proof, third-party widgets (where consumer `innerHTML` or VDOM reconciliation must never touch internal chrome).
- **`slotroot`** serves cooperative Light-DOM components, HTML-first / SSR islands, and app-level UI where encapsulation is unwanted overhead.

---

## Open Questions & Risks

1. **Attribute & Option Naming (Web Compat):**
   - Because any global attribute that omits non-slotted siblings from the flat tree (rendering and accessibility tree) carries high web-compat risk (e.g., `layout` would break millions of AMP pages), `slotroot` (or alternatives like `slottree`, `slotframe`, `slotview`) must be checked against HTTP Archive for existing usage.
   - Should the opt-in JS option be `{ composed: true }` (matching `composedPath()` and `getComposedRanges()`) or `{ flat: true }` (avoiding overlap with `EventInit.composed`)?
2. **`@scope` + `:composed()` Interaction:**
   - An implicit `<style>@scope { :composed(header h1) { ... } }</style>` inside `[slotroot]` currently excludes `<h1>` because `@scope`'s own scoping check is DOM-tree-based. Should `@scope` support a `composed` modifier (`@scope composed { ... }`), or should `:composed(...)` inside `@scope` evaluate scope containment in the flat tree?
3. **Same-Scope `::slotted()`:**
   - Should `::slotted()` be omitted for `slotroot` (relying entirely on `:composed(slot > ...)`), or also supported for familiarity with Shadow DOM?
4. **Sequential Focus Navigation (`tabindex`) & `addEventListener` with `shadowRoots`:**
   - Should a `slotRoot` host create a scoped `tabindex` group (matching Shadow DOM's `focus navigation scope owner`), or keep document-wide `tabindex` while following flat-tree order?
   - Should `addEventListener` stay limited to `{ composed: true }` (light-DOM `slotroot` only), or also accept `shadowRoots` from `ComposedTreeOptions`?
5. **Engine Implementation Cost:**
   - Decoupling `SlotAssignment` from `ShadowRoot` (`TreeScope`), auditing engine invariants that assume `flat tree ≠ DOM tree ⟺ ShadowRoot`, handling dynamic insertion/removal/toggling of `slotroot`, and verifying piecewise `StaticRange[]` behavior in `contenteditable` need prototyping and feedback from Blink, Gecko, and WebKit engineers.
6. **Strategic Tradeoff:**
   - Since `slotroot` does not eliminate the need for Shadow DOM sheet-sharing in third-party / React-consumed component libraries, does the Light-DOM / HTML-first composition segment justify maintaining a second flat-tree slotting host mechanism in browser engines?

---

## Security, Privacy & Accessibility Considerations

- **Security & Privacy:** `slotroot` operates strictly within a single DOM tree and `TreeScope`, introducing no new cross-origin, cross-frame, or encapsulation-bypass surface. `{ composed: true }` alone never enters any `ShadowRoot`; crossing shadow boundaries via `ComposedTreeOptions.shadowRoots` requires holding an explicit `ShadowRoot` reference, matching the capability-token security model already established by `Selection.getComposedRanges()` and `Document.caretPositionFromPoint()`. `setSlottableHTML()` should integrate with the Sanitizer API (`setHTML()`).
- **Accessibility:** The accessibility tree follows the **flat tree**, so slotted elements appear inside `[slotroot]`'s semantic hierarchy, unslotted siblings and unused `<slot>` fallbacks are omitted from the a11y tree (while remaining referenceable for accessible names, as with `display: none`), and cross-boundary ARIA attributes (`aria-labelledby`, `aria-controls`, `<label for>`) work natively without requiring `referenceTarget`. Authors should still ensure visual reordering via `slotroot` preserves logical reading and focus order.
