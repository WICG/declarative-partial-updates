# Interleaved HTML streaming (patching)

## Motivation

Streaming of HTML existed from the early days of the web, serving an important purpose for perceived performance when loading long articles etc.
However, it always had the following major constraints:
1. HTML content is streamed in DOM order.
2. After the initial parsing of the document, streaming is no longer enabled.

Use cases like updating an article without refreshing the page, or for streaming the contents of a scrollable container after it is loaded,
are accomplished today by custom JS that uses the DOM APIs, or by JS frameworks that abstract these away.

For example, React streams content out of order by injecting inline `<script>` tags that modify the already parsed DOM.

This proposal introduces partial out-of-order HTML streaming as part of the web platform.

## Declarative patching

Patches are delivered using a `<template>` element with the `for` attribute and target an existing elements in the DOM. These patches require no scripts to apply (are declarative) and can appear in the main response HTML to support out-of-order streaming.

Patches can be be applied later in the page lifecycle using JavaScript, see [interaction with script-initiated patching](#interaction-with-script-initiated-patching).

### Proposed markup

Proposing to introduce processing instructions (PIs) into HTML. Those are already supported in XML and in the DOM spec, and are currently parsed as bogus comments.

All processing instructions (apart from block-listed ones like `<?xml` and `<?xml-stylesheet`) would be parsed as such. A few special "targets" would be used towards marking: `start`, `end`, and `marker`, the latter being a "void".

Example where a placeholder is replaced with actual content:

```html
<section>
  <?start name="gallery">Loading...<?end>
</section>

<template for="gallery">
  Actual gallery content
</template>
```

The processing instructions and everything between them is replaced, so the resulting DOM is:

```html
<section>
  Actual gallery content
</section>
```

The `<?end>` processing instruction is optional, but recommended for clarity. If it is not present, the patch range is assumed to end at the end of the current element.

The `<?end>` processing instruction closes the nearest open `<?start>` processing instruction. This means processing instructions cannot partially overlap (for example, open a, open b, close a, close b) since the `<?end>` would close the nearest open `<?start>`. See also [Nested Patching](#nested-patching) for more considerations here with nested ranges.

To insert at a single point, a single `<?marker>` is used:

```html
<ul>
  <li>first item</li>
  <?marker name="list">
  <li>last item</li>
</ul>

<template for="list">
  <li>middle item</li>
</template>
```

Note: These examples ignore extra white space introduced for simplicity and readability. Developers may need to consider such white space issues in certain circumstances.

A few details about patching:

- Templates with a valid `for` attribute are not attached to the DOM, while templates that don't apply are attached to signal an error (note since templates are hidden by default, templates without a valid `for` will not be visible on the page to the user, but they will be visible in the DOM to the developer).
- `<?end>` does not have a `name` attribute. A `<?start>` processing instruction matches the next unmatched `<?end>` sibling (or the closing of its parent element is no `<?end>` is found).
- If the patching element is not a direct child of `<body>`, the target element has to have a common ancestor with the patching element's parent. The exception for `<body>` is to allow patching of `<head>` markers.
- The patch template has to be in the same tree (shadow) scope as the target element.
- When the template's target is discovered, the content between the markers is removed, but the markers are left in the tree until the template is closed.
- New content is always inserted into the element with the corresponding marker attribute. If the original `<?end>` or `<?marker>` processing instruction is still there, it is inserted before that node. Otherwise, it is appended (effectively, the missing processing instruction is assumed to exist at the end of the element).

### Interleaved patching

An element can be patched multiple times and patches for different elements can be interleaved. This allows for updates to different parts of the document to be interleaved. For example:

```html
<div><?start name="product-carousel">Loading...<?end></div>
<div><?start name="search-results">Loading...<?end></div>
```

In this example, the search results populate in three steps while the product carousel populates in one step in between:

```html
<template for="search-results">
  <p>first result</p>
  <!-- a new marker is added at the end for the following patch -->
  <?marker name="search-results">
</template>

<template for="product-carousel">
  Actual carousel content
</template>

<template for="search-results">
  <p>second result</p>
  <!-- a new marker is added at the end for the following patch -->
  <?marker name="search-results">
</template>

<template for="search-results">
  <p>third result</p>
  <!-- no new marker needed in the last patch (but would be harmless) -->
</template>
```

### Nested patching

Processing can be nested within a single element. In this case the browser will handle matching the `<?end>` processing instruction with the next unmatched `<?start>` processing instruction.

For example, to support processing instructions for "all results" in the previous example and also specific numbered results:

```html
<div>
  <?start name="all-results">
  <?start name="part-one">
  Placeholder content
  <?end>
  <hr>
  <?start name="part-two">
  Placeholder content
  <?end>
  <?end>
</div>
```

Note that, since processing instructions are not DOM elements, they are not technically nested (hence shown without intentaion).

For this reason, a cleaner alternative is to provide nesting with actual DOM elements such as `<div>`s and separate markers:

```html
<div>
  <?start name="all-results">
  <div>
    <?start name="part-one">
    Placeholder content
    <?end>
  </div>
  <hr>
  <div>
    <?start name="part-two">
    Placeholder content
    <?end>
  </div>
  <?end>
</div>
```

Both of these options (nesting processing instructions within the same direct parent element, or use of DOM elements to provide the nesting structure) are supported for nesting.

### Patching into SVG and MathML (foreign content)

`<template for>` can also patch into SVG and MathML targets (specified in [whatwg/html#13389](https://github.com/whatwg/html/pull/13389)). When content patching is prepared, the parser resolves the patch target's namespace (HTML, SVG, or MathML) and parses the `<template>`'s contents in that namespace.

#### SVG example

Tag/attribute case adjustments (`clipPath`, `viewBox`), foreign attributes (`xlink:href`), and CDATA sections work as they do inside `<svg>`:

```html
<svg viewBox="0 0 100 100">
  <?start name="chart-data"><text>Loading...</text><?end>
</svg>

<template for="chart-data">
  <circle cx="10" cy="10" r="5" />
  <clippath id="clip"><rect width="20" height="20" /></clippath>
  <a xlink:href="#details"><text><![CDATA[x < y]]></text></a>
</template>
```

The resulting `<circle>`, `<clipPath>`, `<a>`, `<text>`, and `<rect>` elements are all created in the SVG namespace, with `xlink:href` in the XLink namespace and the CDATA section parsed as text.

#### MathML example

```html
<math>
  <?start name="formula"><mtext>Loading...</mtext><?end>
</math>

<template for="formula">
  <msup><mi>x</mi><mn>2</mn></msup>
  <csymbol definitionurl="http://example.com">f</csymbol>
</template>
```

`<msup>`, `<mi>`, `<mn>`, and `<csymbol>` are created in the MathML namespace, with `definitionurl` adjusted to `definitionURL`.

#### HTML integration points

When the patch target is an SVG HTML integration point (`<foreignObject>`, `<desc>`, or `<title>`), or an element in a namespace other than SVG/MathML, the resolved namespace is the HTML namespace:

```html
<svg>
  <foreignObject width="200" height="100">
    <?marker name="fo-content">
  </foreignObject>
</svg>

<template for="fo-content">
  <p>HTML content inside SVG <code>&lt;foreignObject&gt;</code></p>
</template>
```

#### Safety boundaries and restrictions

To prevent namespace-confusion and mXSS issues:
- **Customized built-in `<template>` elements**: `<template is="..." for="...">` (where `is` names a defined custom element) is disallowed from patching, so script cannot capture a reference to a mid-patching `<template>` with a non-HTML content namespace.
- **Disallowed MathML targets**: MathML `<annotation-xml>` elements and MathML text integration points (`<mi>`, `<mo>`, `<mn>`, `<ms>`, `<mtext>`) are disallowed as patch targets (the `<template>` does not patch and remains in the DOM).
- **Foreign HTML breakout tokens**: HTML breakout tokens (such as `<div>`, `<p>`, `</p>`, `</br>`, or `<font color/face/size>`) are ignored without closing open foreign elements when the nearest foreign content scope marker is a non-HTML `<template>`:
  ```html
  <svg><?marker name="svg-slot"></svg>
  <template for="svg-slot">
    <text>a<p>b</p>c</text>
    <circle r="5" />
  </template>
  <!-- <p> and </p> are ignored; <text> stays open with "abc", and <circle> is patched in SVG -->
  ```
- **Stray end tags**: Foreign end-tag recovery stops at `<template>` boundaries (while still closing `</template>`), so stray end tags like `</svg>` or `</div>` inside a patch cannot close outer elements.

## Marker APIs

The new `<?marker>`, `<?start>`, and `<?end>` nodes would be represented with the `ProcessingInstruction` interface. That interface would receive `getAttribute`, `setAttribute` methods etc. See https://github.com/whatwg/dom/pull/1454.

## Interaction with script-initiated patching

Streaming into an element using script is being pursued [separately](https://github.com/WICG/declarative-partial-updates/blob/main/dynamic-markup-revamped-explainer.md), but will also work with patching.
When `<template for>` appears in the streamed HTML, those patches can apply to descendants of element on which `streamAppendHTMLUnsafe()` was called.

For example:

```html
<!-- load the document shell -->
<div id=container>
  <div>
    <?start name="next-result">
    Loading...
    <?end>
  </div>
</div>
<!-- later, as a response to navigation or a click or anything... -->
<script>
  async function update_results() {
  const writer = container.streamAppendHTMLUnsafe().getWriter();
   await writer.write(`
      <template for="next-result">
        Result 1
        <?marker name="next-result">
      </template>
    `);
   await writer.write(`
      <template for="next-result">
        Result 2
        <?marker name="next-result">
      </template>
    `);
   // Add as many more results streaming in later as you see fit.
  }
</script>
```


## Potential enhancement

### Custom highlights integration

Named ranges created by processing instructions are similar to the named highlights created by the [custom highlights API](https://drafts.csswg.org/css-highlight-api-1/). For declarative highlights, a possible direction is named `<?start>` and `<?end>` processing instructions together with a CSS rule to specify the highlight priority and type.

See https://github.com/w3c/csswg-drafts/issues/13381 for discussion.

Note however that presently, ranges cannot partially overlap while custom highlights can.

## DOM Parts integration

[DOM Parts](https://github.com/WICG/webcomponents/blob/gh-pages/proposals/DOM-Parts.md) could make use of processing instructions to annotate ranges created by the "{{}}" syntax, so that the ranges are represented in the DOM and not just in the `<template>` and JS APIs.

### Avoiding overwriting with identical content

Some content might need to remain unchanged in certain conditions. For example, displaying a chat widget in all pages but the home, but not reloading it between pages.
For this, both the patch and the target element can have a `contentrevision` attribute. If those match, the content is not applied.

### Patch contents from URL

In addition to patching from a stream or interleaved in HTML, `<template for="...">` supports fetching an external fragment via a `src` attribute (along with a `sanitizer` attribute that sanitizes fetched fragments by default). See [Fragment Include (`<template for src>`)](./fragment-include-explainer.md) for full details.

### Avoiding layout shifts and FOUC

Because out-of-order `<template for>` patches stream into containers after surrounding markup may have already painted, authors can combine placeholders inside `<?start name="...">...<?end>`, document-level `<link rel="expect" href="#..." blocking="render">` in `<head>`, and element-scoped [Hide While Loading (`hidden="while-loading"`)](./partial-render-blocking-explainer.md) to avoid layout shifts, half-parsed subtrees, and flashes of unstyled content.

## Alternatives considered

### A `marker` attribute

Having to name the marker as an element attribute on the processing instruction parent element was considered as an mXSS protection, in case downstream sanitizers let processing instructions pass through.
However, as mainstream up to date sanitizers don't let processing instructions through in their default configuration it was felt this was an non-issue.

### Marker pointers on `Element`

The main proposal treats `<?start>` and `<?end>` as two nodes, which can appear in any number and order. Error handling is done when trying to apply a `<template>` patch.

An alternative is that the parser doesn't create `Marker` nodes, but instead sets pointers `element.beforeFirstMarker` and `element.afterLastMarker`. Serializing would insert `<?start>` and `<?end>` at the appropriate places.

The chief downside of this approach is that it requires bookkeeping similar to live `Range` objects.

### `contentmethod` attribute

An earlier proposal that did not have processing instructions used a `contentmethod` attribute to control which nodes are removed and where new nodes are inserted. The `contentname` attribute was used on both `<template>` and the target element to link them.

Example:

```html
<section contentname=gallery>Loading...</section>

<template contentmethod="replace-children">
  <section contentname=gallery>Actual gallery content<section>
</template>
```

These `contentmethod` values could be supported:

- `append` inserts nodes at the end of the element, similar to `element.append(nodes)`.
- `prepend` inserts nodes at the end of the element, similar to `element.prepend(nodes)`.
- `replace-children` replaces any existing child nodes, similar to `element.replaceChildren(nodes)`.
- `replace` replaces the element itself, similar to `element.replaceWith(nodes)`.

Weaknesses of this design are:

- Doesn't support replacing arbitrary ranges of nodes, only an element or all of its children.
- In order to support patching `<title>`, which uses the [RCDATA tokenizer state](https://html.spec.whatwg.org/multipage/parsing.html#rcdata-state), the tag name of the target element must be repeated. This is because switching to the RCDATA (or RAWTEXT) state in a `<template>` element would change how the content is parsed in supporting and non-supporting parsers, which could be a security concern.

These constraint seemed to restrictive for early adopters and frameworks looking at this API - a range of the DOM to be later updated cannot be constrained in advance to an "append"/"prepend"/"replace all" - often this range is an arbitrary range in the DOM defined by the user of the platform/framework.

### Using a new node type

Instead of using processing instructions, one of the alternatives was treating it as a node type, and perhaps allowing something like `<!marker>`.
However, creating a new type can be incompatible with tools and extensions that rely on XML and HTML being roughly compatible in terms of DOM,
and this doesn't add a lot of value on top of the existing concept of `ProcessingInstruction`.

## [Self-Review Questionnaire: Security and Privacy](https://w3c.github.io/security-questionnaire/)

1.  What information does this feature expose,
     and for what purposes?

It does not expose new information.

2.  Do features in your specification expose the minimum amount of information
     necessary to implement the intended functionality?

N/A

03.  Do the features in your specification expose personal information,
     personally-identifiable information (PII), or information derived from
     either?

No

3.  How do the features in your specification deal with sensitive information?

N/A
4.  Does data exposed by your specification carry related but distinct
     information that may not be obvious to users?

No

7.  Do the features in your specification introduce state
     that persists across browsing sessions?

No

9.  Do the features in your specification expose information about the
     underlying platform to origins?

No

11.  Does this specification allow an origin to send data to the underlying
     platform?

No

13.  Do features in this specification enable access to device sensors?

No

14.  Do features in this specification enable new script execution/loading
     mechanisms?

Yes to some extent.
Because this is a new API surface for importing HTML, this imported HTML can have
various ways to execute scripts. This is mitigated by making sure that the new API is implemented in a way that supports the sanitizer, and a new trusted-types enabler will be added for custom sanitation.
In addition, the rules of parsing this HTML are similar to the existing `setHTML` and `setHTMLUnsafe` methods, which already includes various ways of protecting against script execution, e.g. not executing a
script element that was already executed. When patching into SVG or MathML targets, the template contents are parsed in the target's foreign namespace with breakout-token ignoring, `<template>` end-tag boundaries, and restrictions against customized built-in `<template>` elements and MathML `<annotation-xml>` / text integration point targets to prevent namespace-confusion mXSS. Some of these details are discussed in https://github.com/WICG/declarative-partial-updates/issues/40 and https://github.com/whatwg/html/pull/13389.

16.  Do features in this specification allow an origin to access other devices?

No.

17.  Do features in this specification allow an origin some measure of control over
     a user agent's native UI?

No.

19.  What temporary identifiers do the features in this specification create or
     expose to the web?

N/A

20.  How does this specification distinguish between behavior in first-party and
     third-party contexts?

This would be relevant for `<template for src>` (covered in [fragment-include-explainer.md](./fragment-include-explainer.md)), and is out of scope for the inline `<template for>` questionnaire.

21.  How do the features in this specification work in the context of a browser’s
     Private Browsing or Incognito mode?

N/A

22.  Does this specification have both "Security Considerations" and "Privacy
     Considerations" sections?

It is intended to be part of the HTML standard, so yes.

23.  Do features in your specification enable origins to downgrade default
     security protections?

No

24.  What happens when a document that uses your feature is kept alive in BFCache
     (instead of getting destroyed) after navigation, and potentially gets reused
     on future navigations back to the document?

Nothing in particular.

25.  What happens when a document that uses your feature gets disconnected?

Being connected/disconnected doesn't affect this feature atm.

26.  Does your spec define when and how new kinds of errors should be raised?

It will.

28.  Does your feature allow sites to learn about the user's use of assistive technology?

No

29.  What should this questionnaire have asked?

Does this feature allow new ways of changing the DOM/injecting HTML.
