# aem.js — Detailed Report

`scripts/aem.js` is the shared Edge Delivery Services (EDS / "Franklin")
runtime library. Where `scripts.js` is the *project-specific* orchestration
layer, `aem.js` is the (mostly boilerplate, platform-standard) toolkit of
primitives it's built on: RUM instrumentation, block/section lifecycle
management, DOM decoration helpers, and resource-loading utilities. It ends
by exporting all of these for `scripts.js` (and individual blocks) to import.

---

## 1. RUM instrumentation — `sampleRUM` (lines 14-94)

Already covered in depth in [scripts.js.report.md](scripts.js.report.md)
§7, but in summary: `sampleRUM(checkpoint, data)` is both a callable
function and a namespace object. On first call it:

- Decides whether this visitor is "sampled" (`isSelected`), based on a
  `weight` (1-in-1, if `?rum=on`, else 1-in-100).
- Stores per-session RUM state on `window.hlx.rum`.
- If sampled: attaches global `error`/`unhandledrejection` listeners that
  themselves report through `sampleRUM('error', ...)`, sets up
  `sampleRUM.sendPing` (beacons a JSON payload to `.rum/<weight>` via
  `navigator.sendBeacon`), sends the initial `'top'` ping, and defines
  `sampleRUM.enhance` (injects the `helix-rum-enhancer` script) — auto-firing
  it unless `window.hlx.RUM_MANUAL_ENHANCE` is set.
- On every call (sampled or not), it dispatches a `rum` `CustomEvent` on
  `document` — letting any other code listen for RUM checkpoints without
  coupling to this module.
- The whole body is wrapped in `try/catch` — RUM must never be able to break
  the page it's instrumenting.

---

## 2. Bootstrap — `setup()` / `init()` (lines 96-124)

```js
function setup() {
  window.hlx = window.hlx || {};
  window.hlx.RUM_MASK_URL = 'full';
  window.hlx.RUM_MANUAL_ENHANCE = true;
  window.hlx.codeBasePath = '';
  window.hlx.lighthouse = new URLSearchParams(window.location.search).get('lighthouse') === 'on';

  const scriptEl = document.querySelector('script[src$="/scripts/scripts.js"]');
  if (scriptEl) {
    try {
      [window.hlx.codeBasePath] = new URL(scriptEl.src).pathname.split('/scripts/scripts.js');
    } catch (error) {
      console.log(error);
    }
  }
}

function init() {
  setup();
  sampleRUM();
}

init();
```

- `setup()` initializes the global `window.hlx` config object:
  - `RUM_MASK_URL = 'full'` — tells the RUM enhancer to record full URLs
    rather than masking paths.
  - `RUM_MANUAL_ENHANCE = true` — suppresses `sampleRUM`'s automatic
    enhancer injection (see §1) so the project can call
    `sampleRUM.enhance()` manually at the right moment (done in
    `scripts.js`).
  - `codeBasePath` — derived from the `<script src="…/scripts/scripts.js">`
    tag's own URL, so all later asset paths (`${window.hlx.codeBasePath}/blocks/...`,
    `/styles/...`, etc.) resolve correctly even if the site is mounted under
    a sub-path or loaded from a different origin (e.g. CDN).
  - `lighthouse` — flags whether the page was loaded with `?lighthouse=on`,
    letting other code adjust behavior for Lighthouse audits if needed.
- `init()` runs `setup()` then fires the first `sampleRUM()` call (the
  `'top'` checkpoint) — and it's invoked immediately at module-evaluation
  time (line 671: `init();`), i.e. as soon as `aem.js` is imported, before
  `scripts.js`'s own logic runs. This guarantees `window.hlx` exists early.

---

## 3. String utilities

### `toClassName(name)` (lines 126-139)

```js
function toClassName(name) {
  return typeof name === 'string'
    ? name.toLowerCase().replace(/[^0-9a-z]/gi, '-').replace(/-+/g, '-').replace(/^-|-$/g, '')
    : '';
}
```

Turns arbitrary authored text (e.g. a section-metadata key, a style name)
into a safe CSS class token: lowercases, replaces any non-alphanumeric run
with a single hyphen, and trims leading/trailing hyphens. Non-strings become
`''` rather than throwing.

### `toCamelCase(name)` (lines 141-148)

```js
function toCamelCase(name) {
  return toClassName(name).replace(/-([a-z])/g, (g) => g[1].toUpperCase());
}
```

Builds on `toClassName`, then collapses `-x` sequences into uppercase `X` —
used to turn e.g. `"grid layout"` into `gridLayout` for `dataset` property
names (`element.dataset.gridLayout`).

---

## 4. `readBlockConfig(block)` (lines 150-192)

Parses a block's authored DOM (a table-like structure of `key | value` row
pairs, the standard EDS "block config" convention) into a plain object:

- Iterates the block's direct child rows (`:scope > div`).
- For each row, takes column 0 as the key name (via `toClassName`) and
  column 1 as the value, with type-aware extraction:
  - if it contains `<a>` tags → the link `href`(s) (single string or array)
  - else if it contains `<img>` tags → the image `src`(s)
  - else if it contains `<p>` tags → their `textContent`(s)
  - else → the raw `textContent` of the whole cell
- Single matches collapse to a scalar; multiple matches become an array —
  lets authors write either one value or a comma/list of values per row.

Used by `decorateSections` (for `section-metadata` blocks) and available for
any block's own JS to read its authored config the same way.

---

## 5. Resource loading

### `loadCSS(href)` (lines 194-211 — includes your selected line 199)

```js
async function loadCSS(href) {
  return new Promise((resolve, reject) => {
    if (!document.querySelector(`head > link[href="${href}"]`)) {
      const link = document.createElement('link');
      link.rel = 'stylesheet';
      link.href = href;
      link.onload = resolve;
      link.onerror = reject;
      document.head.append(link);
    } else {
      resolve();
    }
  });
}
```

Loads a stylesheet exactly once and returns a promise that settles once it's
applied:

- Checks whether a `<link>` with that exact `href` already exists in
  `<head>` — if so, the CSS is (or will be) already loading/loaded, so it
  just calls **`resolve()`** immediately (your selected line, [aem.js:208](aem.js#L208))
  with no argument, since callers only care *that* it's ready, not any
  return value. This dedup check prevents double-loading the same
  stylesheet if `loadCSS` is called multiple times for the same href (e.g.
  `loadFonts()` is called from both `loadEager` and `loadLazy` in
  `scripts.js`).
- Otherwise it creates a new `<link rel="stylesheet">`, wires
  `link.onload = resolve` / `link.onerror = reject` — so the returned
  promise settles based on the *browser's* actual load/error event for that
  tag — and appends it to `<head>`, which triggers the fetch.
- Being `async` with an explicit `return new Promise(...)` is slightly
  redundant (an `async` function already wraps its return value in a
  promise), but harmless — it just means the outer promise resolves with
  whatever the inner promise resolves with.

### `loadScript(src, attrs)` (lines 213-236)

Same pattern as `loadCSS`, but for non-module `<script>` tags:

- Dedup-checks for an existing `<script src="...">`.
- Otherwise creates the tag, applies any extra attributes passed in `attrs`
  (e.g. `{ defer: true }` — iterated via `for...in`), wires `onload`/`onerror`
  to `resolve`/`reject`, and appends it to `<head>` to trigger loading.

---

## 6. Metadata & images

### `getMetadata(name, doc)` (lines 238-250)

```js
function getMetadata(name, doc = document) {
  const attr = name && name.includes(':') ? 'property' : 'name';
  const meta = [...doc.head.querySelectorAll(`meta[${attr}="${name}"]`)]
    .map((m) => m.content)
    .join(', ');
  return meta || '';
}
```

Reads `<meta name="...">` (or `<meta property="...">` if the name contains a
colon, e.g. Open Graph tags like `og:title`) tag content(s), joining multiple
matches with `, `. Defaults to the current `document` but accepts another
`Document` (useful for reading metadata out of a fetched/parsed fragment).

### `createOptimizedPicture(src, alt, eager, breakpoints)` (lines 252-297)

Builds a responsive `<picture>` element with modern-format (`webp`) sources
plus a same-format fallback, driven by a breakpoints array
(default: `2000px` wide above `600px` viewport, else `750px`):

- For each breakpoint, adds a `<source type="image/webp">` with a
  `srcset` pointing at the AEM image-optimization service
  (`?width=...&format=webply&optimize=medium`).
- For all breakpoints except the last, also adds a fallback `<source>` in
  the image's original format (for browsers that support `<picture>` media
  queries but not webp).
- The final/smallest breakpoint becomes a plain `<img>` (the universal
  fallback for browsers without `<picture>` support at all), with
  `loading="eager"` or `"lazy"` depending on the `eager` flag — used for LCP
  images vs. below-the-fold images.

---

## 7. Template/theme & block decoration

### `decorateTemplateAndTheme()` (lines 299-312)

Reads the `template` and `theme` metadata values and adds each
comma-separated value as a (className-sanitized) class on `<body>` — lets
authors pick a page template/theme purely through page metadata.

### `wrapTextNodes(block)` (lines 314-354)

Ensures every block "cell" (`:scope > div > div`) has its inline content
wrapped in a recognized block-level tag (`P`, `PRE`, `UL`, `OL`, `PICTURE`,
`TABLE`, `H1`-`H6`) rather than being bare text nodes — so CSS written
against `.block p`, `.block picture`, etc. reliably applies. Special case:
if a cell's *only* content is already a bare `<picture>` but there's
additional text alongside it, it still gets re-wrapped in a `<p>` (so the
picture and caption text end up together in one wrapper).

### `decorateButtons(element)` (lines 356-392)

Converts specific authoring patterns into styled buttons:

- Any link where the link text differs from the href, and it isn't itself
  an image link, can become a button.
- A link that is the sole content of its parent `<p>`/`<div>` → `.button`
  (default style).
- A link sole-wrapped in `<strong><p>...</p></strong>` → `.button.primary`
  (bold text signals primary CTA).
- A link sole-wrapped in `<em><p>...</p></em>` → `.button.secondary`
  (italic text signals secondary CTA).
- In each case the containing paragraph also gets `.button-container` so
  layout CSS can target the wrapper.

This is the "hopefully forward compatible button decoration" referenced by
the comment in `scripts.js`'s `decorateMain`.

### `decorateIcon` / `decorateIcons` (lines 394-422)

For any `<span class="icon-*">`, appends an `<img>` pointing at
`${codeBasePath}${prefix}/icons/<name>.svg` (the part of the class after
`icon-` is the icon name), lazy-loaded. `decorateIcons` just applies this to
every `span.icon` under a given container.

### `decorateSections(main)` (lines 424-464)

A near-duplicate of the `decorateSections` in `scripts.js` (that project
overrides/extends this shared version — notably the project's version adds
`richtext` class handling not present here). Wraps a section's children into
content/block wrappers, marks the section as `initialized` and hidden, and
applies `section-metadata` (styles → classes, other keys → `data-*`
attributes), exactly as described in the `scripts.js` report §5.

---

## 8. Placeholders — `fetchPlaceholders(prefix)` (lines 466-501)

Fetches and caches `/placeholders.json` (or `<prefix>/placeholders.json`)
content — a spreadsheet-driven i18n/copy-string table — converting each
`{ Key, Text }` row into `placeholders[toCamelCase(Key)] = Text`. Caches the
result (or the in-flight promise) on `window.placeholders[prefix]` so
concurrent/repeated calls for the same prefix share one fetch instead of
re-requesting. On fetch failure, resolves to `{}` rather than rejecting, so
callers can always safely destructure/read from the result without
try/catch.

---

## 9. Block lifecycle

### `buildBlock(blockName, content)` (lines 503-532)

Constructs a block's DOM from scratch given a 2-D array (or a single
value/object, normalized to `[[content]]`), mirroring the DOM shape blocks
have when authored in a document: an outer `div.<blockName>`, one `div` per
row, one `div` per column/cell. Cell values can be plain strings (set via
`innerHTML +=`) or actual DOM `Element`s (appended directly) — and a column
can be `{ elems: [...] }` to pack multiple values into one cell (this is how
`buildHeroBlock` in `scripts.js` combines the picture + h1 into one hero
cell).

### `loadBlock(block)` (lines 534-569)

Loads a single block's CSS and JS, exactly once, tracked via
`block.dataset.blockStatus`:

- No-ops if status is already `'loading'` or `'loaded'`.
- Sets status to `'loading'`, then concurrently:
  - `loadCSS` for `${codeBasePath}/blocks/<name>/<name>.css`
  - dynamically `import()`s `${codeBasePath}/blocks/<name>/<name>.js` and,
    if it exports a `default` function, awaits calling it with the block
    element (the block's own decoration/behavior hook).
- Awaits both in parallel (`Promise.all`), logs (doesn't throw) on failure,
  and unconditionally sets status to `'loaded'` at the end (even on error —
  so a broken block doesn't get retried forever or block `loadSection`).

### `decorateBlock(block)` / `decorateBlocks(main)` (lines 571-595)

- `decorateBlock`: takes a block's first class as its canonical short name,
  adds the generic `.block` class, sets `data-block-name`/`data-block-status`,
  calls `wrapTextNodes` on it, adds a `<name>-wrapper` class to its parent,
  and a `<name>-container` class to its enclosing `.section` — giving CSS
  multiple specificity levels (block itself, its wrapper, its section) to
  hook into.
- `decorateBlocks`: applies this to every element matching
  `div.section > div > div` — i.e. every block-shaped cell directly under a
  section's wrapper divs.

### `loadHeader(header)` / `loadFooter(footer)` (lines 597-619)

Both follow the same tiny pattern: synthesize a `header`/`footer` block via
`buildBlock`, append it into the given `<header>`/`<footer>` element,
decorate it, then `loadBlock` it (which will `import()`
`blocks/header/header.js` / `blocks/footer/footer.js` respectively). This is
why every EDS project has a `blocks/header/` and `blocks/footer/` folder even
though `<header>`/`<footer>` aren't "blocks" in the authored content.

---

## 10. Section lifecycle

### `waitForFirstImage(section)` (lines 621-636)

```js
async function waitForFirstImage(section) {
  const lcpCandidate = section.querySelector('img');
  await new Promise((resolve) => {
    if (lcpCandidate && !lcpCandidate.complete) {
      lcpCandidate.setAttribute('loading', 'eager');
      lcpCandidate.addEventListener('load', resolve);
      lcpCandidate.addEventListener('error', resolve);
    } else {
      resolve();
    }
  });
}
```

Finds the first `<img>` in a section (the presumed LCP candidate) and, if it
hasn't finished loading yet, forces it to `loading="eager"` (overriding any
lazy-loading) and waits for its `load` *or* `error` event before resolving —
either outcome unblocks rendering, since a broken image shouldn't hang the
page forever. If there's no image, or it's already `complete`, resolves
immediately. This is passed as the `loadCallback` to `loadSection` for the
first section only (see `scripts.js`'s `loadEager`), ensuring the page
doesn't reveal itself until its likely-LCP image is ready.

### `loadSection(section, loadCallback)` (lines 638-656)

Loads every block within one section, in order, then optionally runs a
callback, then marks it visible:

- Skipped entirely if the section's already `loading`/`loaded` (only runs
  when status is falsy or `'initialized'`).
- Sets status to `'loading'`, then `loadBlock`s each `div.block` in the
  section **sequentially** (`for` loop with `await` — deliberately
  serialized, likely to avoid competing network/CPU load among blocks
  within the same section rather than batching all their requests at once).
- Runs the optional `loadCallback(section)` (e.g. `waitForFirstImage`) and
  awaits it.
- Sets status to `'loaded'` and clears the inline `display: none` (restores
  default display), making the section visible.

### `loadSections(element)` (lines 658-669)

Finds every `div.section` under `element` and calls `loadSection` on each,
again sequentially. Used by `scripts.js`'s `loadLazy` to load all sections
after the first (which was already loaded eagerly).

---

## 11. Module-level side effect & exports (lines 671-698)

```js
init();

export {
  buildBlock, createOptimizedPicture, decorateBlock, decorateBlocks,
  decorateButtons, decorateIcons, decorateSections, decorateTemplateAndTheme,
  fetchPlaceholders, getMetadata, loadBlock, loadCSS, loadFooter, loadHeader,
  loadScript, loadSection, loadSections, readBlockConfig, sampleRUM, setup,
  toCamelCase, toClassName, waitForFirstImage, wrapTextNodes,
};
```

- `init()` runs immediately when the module is evaluated (not gated behind
  an export) — this is why `window.hlx` and the first RUM ping exist before
  `scripts.js`'s own top-level code runs, since ES module imports are
  evaluated before the importing module's body.
- The export list makes every primitive above available to `scripts.js` and
  to individual block JS files (`blocks/*/*.js` commonly `import` from
  `../../scripts/aem.js` directly for things like `readBlockConfig`,
  `toClassName`, `createOptimizedPicture`, etc.).
- Note `decorateSections` and `decorateTemplateAndTheme` *are* exported here
  but `scripts.js` defines and uses its own local `decorateSections`
  instead — the project-level file shadows the shared one to add the
  `richtext`-class handling. `decorateTemplateAndTheme`, on the other hand,
  is imported and used as-is.

---

## Summary: what's boilerplate vs. project-specific

Everything in `aem.js` is part of the standard EDS "block/aem.js" contract
shipped by Adobe's project templates — it's rarely edited per-project.
`scripts.js` is where a given project customizes behavior: overriding
`decorateSections`, adding `buildHeroBlock`/`buildAutoBlocks`, deciding when
`sampleRUM.enhance()` fires, adding `autolinkModals`, etc. When comparing
this project against a fresh EDS template, diffing `scripts.js` will surface
the actual customizations, while `aem.js` mostly reflects the platform
version in use.
