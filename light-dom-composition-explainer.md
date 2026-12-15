# Explainer: Light-DOM Composition (`slotroot`)

> **Status:** Early Conceptualization / Draft Explainer
> **Related:** [WICG/webcomponents#909](https://github.com/WICG/webcomponents/issues/909) ("open-stylable"), [#1052](https://github.com/WICG/webcomponents/issues/1052) (user stories), [#1049](https://github.com/WICG/webcomponents/issues/1049) (feature flags), [#889](https://github.com/WICG/webcomponents/issues/889) (`::slotted()` combinators), [#1081](https://github.com/WICG/webcomponents/issues/1081) (`connectedCallback` timing)

---

## Summary

Today, `<slot>` composition is inseparably bundled with Shadow DOM's encapsulated tree. This explainer proposes **Light-DOM Composition** via a global **`slotroot`** attribute and **opt-in composed-tree APIs**:

1. **`slotroot` forks only the [flat tree](https://drafts.csswg.org/css-shadow-1/#flat-tree)** (rendering, accessibility tree, inheritance, and flat-tree interaction)—leaving the DOM tree intact.
2. **Regular DOM accessors, CSS selectors, events, and `Range`s are unchanged.**
3. **Opt-in additive APIs**—CSS `:composed(...)`, `{ composed: true }` on `addEventListener`, unified `{ composed, shadowRoots }` options across DOM/selection APIs, and host/slottable helpers—expose flat-tree separation explicitly when needed.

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

## Motivation

### The Bundling Problem: Composition vs. Encapsulation

Shadow DOM bundles two orthogonal capabilities into one separate-tree primitive:

1. **Composition:** Flat-tree projection of host children into `<slot>` elements with fallback content.
2. **Encapsulation:** A separate DOM tree that isolates styles, DOM (`childNodes`, `querySelector`, `id`), events (`target`/`relatedTarget` retargeting), forms, ARIA, focus, and selection.

Self-contained third-party widgets (e.g., `<video>`) need both. Application components, HTML-first sites, and Light-DOM Web Components often want **composition without encapsulation**—leading to a decade of specs poking holes back through Shadow DOM's boundary (`::part()`, `exportparts`, `adoptedStyleSheets`, `#909` open-stylable, `ElementInternals`, `referenceTarget`, `Selection.getComposedRanges()`, `delegatesFocus`, shadow-piercing test selectors).

### Why Shadow DOM Feature Flags Aren't Enough

Disabling encapsulation flags on `ShadowRoot` (e.g., `mode: "none"` in `#1049`) still leaves a **separate tree**, which inherently blocks:
- **Cross-boundary CSS combinators** (e.g., `.dark-mode .card button`), which engines like WebKit will not evaluate across `TreeScope` boundaries.
- **Single-tree `Selection` / `Range`**, since a DOM `Range` must live in one tree.
- **Transparent `querySelector` / `parentNode`**, which cannot cross a detached root without breaking DOM tree invariants.

### Why Userland Light-DOM Workarounds Fail

Light-DOM components (Lit light DOM, Svelte `shadow: "none"`, Stencil non-shadow, WebC, GitHub's `@github/*` elements, vanilla CEs) cannot use `<slot>` natively. Wrapping children by moving nodes (`wrapper.append(...this.childNodes)`):
- Races HTML streaming (`connectedCallback()` fires at the opening tag before children parse — `#1081`).
- Disconnects/reconnects children (reloading `<iframe>`s, resetting media, losing focus, restarting animations).
- Breaks `parentNode` (breaking `my-card > h1` selectors and consuming frameworks).
- Misses dynamically appended children without persistent `MutationObserver` hacks.

---

## Goals & Non-Goals

**Goals**
- **Empower composition without encapsulation:** Live, declarative `<slot>` composition (named/default slots, fallbacks, re-slotting, `slotchange`, `assignedNodes()`) in Light DOM—no separate tree required.
- **Keep regular DOM untouched:** Zero change to regular DOM accessors, page CSS (including Tailwind/Bootstrap and descendant combinators), `<form>`, `<label for>`, ARIA IDREFs, `#hash` links, or default event dispatch.
- **Work declaratively & progressively:** Zero-JS HTML/SSR support, streaming-safe parsing, and clean degradation in unsupported browsers.
- **Provide opt-in flat-tree APIs:** Explicit CSS (`:composed(...)`) and JS (`{ composed, shadowRoots }`, `slotRoot`/`slottables`) escape hatches when flat-tree awareness is wanted.

**Non-Goals**
- **Adding more encapsulation-breaking features to `ShadowRoot`:** This proposal does *not* weaken Shadow DOM's boundary or add new ways to pierce shadow roots from CSS or DOM. (Where `ComposedTreeOptions.shadowRoots` accepts `ShadowRoot` references, it strictly reuses the capability-token model already shipped in `getComposedRanges()` and `caretPositionFromPoint()`.)
- **Providing encapsulation or consumer-proof `childNodes`:** `[slotroot]` lives in `host.childNodes`, so `host.innerHTML = ''` or `host.textContent = ''` overwrites it. Use Shadow DOM when you want encapsulation.
- **Automatic ID scoping:** Handled orthogonally by ARIA Element Reflection (`ariaControlsElements`, etc.) in JS and standard ID generation in SSR.

---

## Core Proposal: The `slotroot` Attribute

> **What "the flat tree" covers:** Per [`css-shadow-1` `#flat-tree`](https://drafts.csswg.org/css-shadow-1/#flat-tree), the flat tree is not just the visual render tree—it governs **rendering** (layout, paint, hit-testing, `innerText`, `offsetParent`, `scrollParent`), **the accessibility tree** (semantic hierarchy and omission of unslotted nodes / unused fallbacks), and **flat-tree styling & interaction** (CSS inheritance, `@container`, `content-visibility`, `:hover`/`:active`/`:focus-within`, `inert` & modal `<dialog>`, `hidden="until-found"`, popovers, sequential focus navigation, view transitions, anchor positioning, scroll-driven animations). `slotroot` changes *only* the flat tree.

### Syntax & Partitioning Model

`slotroot` is a global boolean HTML attribute. Like `shadowRoot`, **each host has at most one active `slotRoot`**.

For any element `P` without a `ShadowRoot` (author or UA):
- If `P` has no direct `[slotroot]` child, its flat-tree children are its normal DOM children.
- Otherwise, the **first** direct `[slotroot]` child `R` becomes `P.slotRoot` (like `<summary>` in `<details>`), partitioning `P`'s direct children into:
  1. **The slot root (`R`):** `P`'s sole flat-tree child.
  2. **Slottables** (all other direct children of `P`, including text nodes and subsequent `[slotroot]` siblings): omitted as direct flat-tree children of `P` and assigned to `<slot>`s owned by `P`. Unassigned slottables are absent from the flat tree (neither rendered nor exposed as accessibility-tree nodes).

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

- **Wrapper-free grid/flex:** Put `display: contents` on `[slotroot]` when `<my-card>` itself is the grid/flex container.

<details>
<summary><strong>Processing model &amp; flat-tree spec integration</strong></summary>

#### Slot Ownership, Nesting & Precedence
- **Slot ownership:** For any `<slot>` `S`, walk inclusive DOM ancestors (`S`, `S.parentElement`, ...) stopping at any `ShadowRoot`. The first ancestor `R` where `R.parentElement?.slotRoot === R` assigns `S` to host `R.parentElement` (otherwise Shadow DOM rules apply, or `S` is inactive and its fallback children stay in the flat tree).
- **Acyclicity & re-slotting:** Because `S` lives inside `P.slotRoot` and only slots `P`'s other children, cycles are impossible and multi-level re-slotting works identically to Shadow DOM.
- **`ShadowRoot` precedence:** If `P` has an author or UA `ShadowRoot` (`<details>`, `<select>`, etc.), `ShadowRoot` wins and `P.slotRoot` is `null`.

#### DOM Tree vs. Flat Tree Reference

| Capability | Tree | Notes |
|---|---|---|
| `parentNode`, `childNodes`, `children`, `innerHTML`, `textContent` | **DOM** | Unchanged |
| `querySelector`, `getElementById`, `contains`, `closest` | **DOM** | Opt-in `{ composed, shadowRoots }` for flat tree |
| Regular CSS selectors, `@scope`, `sibling-index()` | **DOM** | Opt-in `:composed(...)` for flat tree |
| `<form>`, `<label for>`, ARIA IDREFs, `#fragment` links | **DOM** | Works seamlessly across `[slotroot]` |
| Layout, paint, hit-testing, **accessibility tree**, `innerText` | **Flat** | Uses `slotRoot` + `<slot>` projection |
| `offsetParent`, `scrollParent`, `checkVisibility()` | **Flat** | Layout/CSSOM accessors see `[slotroot]` ancestors |
| Inheritance, `@container`, `content-visibility`, `inert`, popovers, `:hover`/`:active`/`:focus-within`, view transitions, anchors, scroll timelines | **Flat** | Flows through `slotRoot` → `<slot>` → slotted nodes |
| Sequential focus navigation (Tab order) | **Flat** | Follows `slotRoot` + `<slot>` order *(requires HTML update)* |
| Default `addEventListener` | **DOM** | Unchanged; zero `target`/`relatedTarget` retargeting |
| `addEventListener(..., { composed: true })` | **Flat** | Delivers along flat-tree ancestors inside `slotRoot` |
| `slot.assignedNodes()`, `node.assignedSlot`, `slotchange` | **Flat** | Identical to open Shadow DOM |

#### Spec Touchpoints
- **`css-shadow-1` `#flat-tree`:** Add one branch after `shadow host`: if *pending node* has a non-null `slotRoot`, append `[pending node's slotRoot]`.
- **`WHATWG DOM` `#shadow-tree-slots`:** Generalize slot ownership from `ShadowRoot` to either a `slotRoot` host or a `ShadowRoot`.
- **Automatic coverage:** All specs delegating to `#flat-tree`—the accessibility tree, `inert`/modal `<dialog>`, `hidden="until-found"`, popovers, `@container`, `content-visibility`, `interactivity`, anchor positioning, scroll-driven animations, view transitions, scroll markers, `:hover`/`:active`/`:focus-within`, `checkVisibility()`, and `innerText`—work automatically.
- **Explicit updates needed:**
  1. **HTML Sequential Focus Navigation:** `focus navigation scope owner` / `associated focus navigation owner` currently hardcode `shadow host` and must be extended for `slotRoot` hosts.
  2. **DOM Event Dispatch:** `get the parent` must distinguish shadow-assigned slots (always in the default event path) from `slotRoot`-assigned slots (only invoke `{ composed: true }` listeners between `<slot>` and `slotRoot`, never double-visiting the host).
  3. **CSSOM-View:** `offsetParent` and `scrollParent` walk the flat tree and will return elements inside `slotRoot` (matching layout/scrolling).
  4. **UA Shadow Roots & `delegatesFocus`:** UA shadow roots keep precedence; `delegatesFocus` remains Shadow-only.

</details>

---

## Opt-In Additive APIs

> **Rule:** Regular APIs stay pure DOM tree. Flat-tree awareness is always explicit via `:composed(...)`, `{ composed, shadowRoots }`, or `slot*` APIs.

### 1. CSS: `@scope`, `:composed()`, and Progressive Enhancement

**`@scope` synergy:** Because slotted siblings are outside `[slotroot]` in the DOM tree, an implicit `<style>@scope { ... }</style>` inside `[slotroot]` styles component chrome without leaking into slotted content, while page styles apply to both.

**`:composed(<complex-selector>)`:** Evaluated right-to-left against the **flat tree within the current `TreeScope`** (stopping at any `ShadowRoot`). Replaces same-scope `::slotted()` with normal specificity (`:is()`-like) and solves `#889`:

```css
:composed(.card header h1) { font-size: 2rem; }
:composed(.card header span.accent) { color: rebeccapurple; } /* slotted descendants */
:composed(slot[name="title"] > h1) { margin: 0; }             /* direct slotted child */
```

<details>
<summary><strong><code>:composed(...)</code> matching &amp; invalidation details</strong></summary>

- **Single `TreeScope`:** Stops at any `ShadowRoot` boundary; never crosses `TreeScope`s.
- **Specificity:** Same as `:is()` (highest specificity of its matching argument).
- **Literal flat tree for `>`:** `<slot>` remains a node in the flat tree (`slot[name="title"] > h1` and `header h1` match; `header > h1` does not, consistent with `display: contents`).
- **Bounded invalidation:** Only rules using `:composed(...)` step through light-DOM `<slot>` assignments during invalidation (and bypass the DOM-ancestor Bloom filter). Disallow `:composed()` inside `:has()`.

</details>

**`:slotroot` & `:slotted`:** Match an active `slotRoot` and a slotted node respectively, recovering `:first-child` ergonomics (`my-card > :nth-child(1 of :not(:slotroot))`) and zero-JS progressive enhancement:

```css
@supports not selector(:slotroot) {
  [slotroot] { display: none; }
}
```

### 2. Events: `{ composed: true }`

- **Default `addEventListener`:** Pure DOM tree (`<h1>` → `<my-card>` → `document`); no retargeting or `relatedTarget` hiding.
- **`addEventListener(type, fn, { composed: true })`:** Also fires along flat-tree ancestors inside `slotRoot` (e.g., `<header>` hearing clicks on slotted `<h1>`, with `e.target === h1`), and uses flat-tree containment for `mouseenter`/`mouseleave`/`focusin`/`focusout` without hiding `relatedTarget`.

### 3. DOM Accessors & Unified `ComposedTreeOptions`

- **Host & slottable helpers:** `el.slotRoot`, `el.slottables`, `el.replaceSlottables(...)`, `el.setSlottableHTML(...)`, and `internals.slotRoot`.
- **Unified `{ composed, shadowRoots }`:** Following `Selection.getComposedRanges({ shadowRoots })` and `Document.caretPositionFromPoint(x, y, { shadowRoots })`:
  - **`{ composed: true }`** walks **light-DOM `slotroot`s only** (guaranteed same `TreeScope`; never enters unrequested shadow roots).
  - **`{ shadowRoots: [sr1, sr2] }`** *(implies `composed: true`)* walks light-DOM `slotroot`s **plus** those specific open or closed `ShadowRoot`s via capability token.

<details>
<summary><strong>WebIDL &amp; full API matrix</strong></summary>

```webidl
partial interface Element {
  readonly attribute Element? slotRoot;
  readonly attribute NodeList slottables; // direct children excluding slotRoot
  undefined replaceSlottables((Node or DOMString)... nodes);
  undefined setSlottableHTML(DOMString html); // Sanitizer-integrated
};

partial interface ElementInternals {
  readonly attribute Element? slotRoot;
};

dictionary ComposedTreeOptions {
  boolean composed = false;
  sequence<ShadowRoot> shadowRoots = [];
};
```

| API | `{ composed: true }` | `{ shadowRoots: [sr] }` |
|---|---|---|
| `Selection.getComposedRanges(opts)` *(existing)* | Piecewise flat-order `StaticRange[]` across `slotroot`s | + listed `shadowRoots` |
| `document.caretPositionFromPoint(x, y, opts)` *(existing)* | Resolves in `slotroot` flat tree | + listed `shadowRoots` |
| `node.contains(other, opts)` | Flat-tree containment across `slotroot`s | + listed `shadowRoots` |
| `el.closest(sel, opts)` | Flat-tree ancestor match across `slotroot`s | + listed `shadowRoots` |
| `root.querySelector[All](sel, opts)` | Flat-tree search across `slotroot`s | + listed `shadowRoots` |
| `document.createTreeWalker(root, mask, opts)` | Flat-tree traversal across `slotroot`s | + listed `shadowRoots` |

*(Unlike live CSS, `querySelector`/`closest` are one-shot imperative calls with no invalidation overhead. `addEventListener` stays at `{ composed: true }` for `slotroot` rather than piercing `shadowRoots`.)*

</details>

### 4. Selection, Range & Editing

- **`Selection.getComposedRanges()`** returns **piecewise-contiguous DOM `StaticRange[]` in flat-tree order**.
- **`InputEvent.getTargetRanges()`** returns the same piecewise ranges for `beforeinput` / `contenteditable`.

<details>
<summary><strong>Why piecewise <code>StaticRange[]</code> is needed (order inversion)</strong></summary>

When `[slotroot]` wraps content before and after a `<slot>` (`Before` `#a` / `<slot>` → `Middle` `#c` / `After` `#b`), visual/flat order (`#a → #c → #b`) differs from DOM order (`#a → #b → #c`). A single DOM `Range(#a, #c)` would mistakenly capture `#b`; returning `[StaticRange(#a), StaticRange(#c)]` preserves valid DOM ranges while matching the exact visual selection.

</details>

---

## Examples

### Zero-JS SSR Card (Global CSS / Tailwind + Progressive Enhancement)
```html
<style>
  @supports not selector(:slotroot) { [slotroot] { display: none; } }
</style>

<article class="my-card">
  <div class="rounded-xl border p-4" slotroot>
    <div class="flex justify-between border-b pb-2">
      <slot name="title">Untitled</slot>
      <slot name="badge"></slot>
    </div>
    <div class="prose mt-3"><slot></slot></div>
  </div>

  <h2 slot="title" class="text-lg font-bold">Quarterly Report</h2>
  <span slot="badge" class="badge">New</span>
  <p>Revenue grew 18% YoY.</p>
</article>
```

### Streaming Light-DOM Custom Element (No `MutationObserver`, Native `<form>` & ARIA)
```html
<template id="disclosure-tpl">
  <div class="disclosure" slotroot>
    <button type="button" aria-expanded="false"><slot name="summary">Details</slot></button>
    <div class="panel" hidden><slot></slot></div>
  </div>
</template>

<my-disclosure>
  <span slot="summary">Shipping Policy</span>
  <p>Ships in 2 business days.</p>
  <label>ZIP <input name="zip"></label> <!-- Submits natively with outer <form> -->
</my-disclosure>

<script>
  class MyDisclosure extends HTMLElement {
    connectedCallback() {
      // Runs at opening tag; subsequent children auto-slot while streaming
      if (!this.slotRoot) {
        this.prepend(document.getElementById('disclosure-tpl').content.cloneNode(true));
      }
      const btn = this.slotRoot.querySelector('button');
      const panel = this.slotRoot.querySelector('.panel');
      btn.ariaControlsElements = [panel]; // Collision-free ARIA without IDs
      btn.addEventListener('click', () => {
        const open = btn.getAttribute('aria-expanded') === 'true';
        btn.setAttribute('aria-expanded', String(!open));
        panel.hidden = open;
      }, { composed: true });
    }
  }
  customElements.define('my-disclosure', MyDisclosure);
</script>
```

---

## Alternatives Considered

| Approach | CSS / Combinators | Forms / ARIA / Selection / Events | Child Contention (`innerHTML` / VDOM) | Engine Cost |
|---|---|---|---|---|
| **Shadow DOM + Sheet Sharing (`#909`)** | Shared sheets only; no cross-boundary combinators | Isolated (needs `referenceTarget`, `ElementInternals`, `getComposedRanges`) | Protected (separate tree) | Medium |
| **Shadow DOM Feature Flags (`#1049`)** | Blocked by `TreeScope` for combinators | Still separate tree (`Range`, `parentNode`, `querySelector`) | Protected (separate tree) | High |
| **Dedicated element (`<layout>`, `<shell>`)** | Same as `slotroot` | Same as `slotroot` | Shared (`childNodes`) | Similar, forces extra wrapper |
| **Userland Light-DOM (moving nodes)** | Works | Breaks `parentNode`, reloads iframes/media, loses focus | Worse (reparents consumer nodes) | None (author/framework burden) |
| **`slotroot` + Opt-In Composed APIs** | **Full page CSS + `@scope` + `:composed()`** | **Full Light-DOM behavior** | Shared (mitigated by `replaceSlottables`) | Medium-High |

`slotroot` and Shadow DOM sheet-sharing (`#909`) are complementary: Shadow DOM serves encapsulated, consumer-proof widgets; `slotroot` serves cooperative Light-DOM components and HTML-first/SSR UI.

---

## Open Questions

1. **Naming & Web Compat:** Check HTTP Archive for global attribute collisions (`slotroot` vs. `slottree`, `slotframe`, `slotview`). Decide between `{ composed: true }` (matches `composedPath()`/`getComposedRanges()`) and `{ flat: true }` (avoids overlap with `EventInit.composed`).
2. **`@scope` + `:composed()`:** Implicit `@scope` inside `[slotroot]` filters subjects by DOM tree, excluding slotted siblings. Should `@scope` gain a `composed` modifier (`@scope composed`), or should `:composed()` evaluate scope containment in the flat tree?
3. **Same-Scope `::slotted()`:** Omit in favor of `:composed(slot > ...)`, or support both?
4. **Tabindex Scoping & `addEventListener({ shadowRoots })`:** Should a `slotRoot` host scope positive `tabindex` like a shadow host? Should `addEventListener` accept `shadowRoots`?
5. **Engine Cost & Strategy:** Validate the cost of decoupling `SlotAssignment` from `ShadowRoot`, dynamic `slotroot` toggling, and piecewise `StaticRange[]` editing in Blink/Gecko/WebKit—and weigh whether cooperative Light-DOM composition justifies a second flat-tree slotting mechanism alongside Shadow DOM sheet-sharing.

---

## Security, Privacy & Accessibility

- **Security & Privacy:** Operates within one DOM tree/`TreeScope`; `{ composed: true }` never enters `ShadowRoot`s. Crossing shadow boundaries via `shadowRoots` follows the capability-token model of `getComposedRanges()` and `caretPositionFromPoint()`. `setSlottableHTML()` integrates with the Sanitizer API.
- **Accessibility:** The accessibility tree follows the flat tree—slotted content sits inside `[slotroot]`'s semantic hierarchy, unslotted siblings and unused fallbacks are excluded (while still referenceable for accessible names), and cross-boundary ARIA (`aria-labelledby`, `aria-controls`, `<label for>`) works natively without `referenceTarget`.
