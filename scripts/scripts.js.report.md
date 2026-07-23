# scripts.js — Detailed Report

`scripts/scripts.js` is the main entry point for this Adobe Edge Delivery
Services (EDS / "Franklin") project. It bootstraps the page in three
performance-oriented phases (eager, lazy, delayed) and wires up a handful of
site-wide behaviors (hero block synthesis, section decoration, modal
autolinking, font loading, sidekick, and RUM instrumentation).

It imports its core building blocks from [`aem.js`](aem.js), the
platform runtime shared by all EDS projects.

---

## 1. Imports (lines 1-18)

```js
import {
  buildBlock, loadHeader, loadFooter, decorateButtons, decorateIcons,
  decorateBlocks, decorateTemplateAndTheme, getMetadata, waitForFirstImage,
  loadSection, loadSections, loadCSS, sampleRUM, readBlockConfig,
  toClassName, toCamelCase,
} from './aem.js';
```

These are the framework primitives from `aem.js`:

| Import | Purpose |
|---|---|
| `buildBlock` | Creates a synthetic block element (used for the auto-generated hero) |
| `loadHeader` / `loadFooter` | Fetches and decorates `header`/`footer` fragments |
| `decorateButtons` / `decorateIcons` / `decorateBlocks` | Standard DOM decoration passes |
| `decorateTemplateAndTheme` | Applies `template-*` / `theme-*` classes from metadata |
| `getMetadata` | Reads a `<meta>` tag value by name |
| `waitForFirstImage` | Blocks LCP-critical rendering until the first image is decoded |
| `loadSection` / `loadSections` | Loads one section or all sections (fetches nested blocks) |
| `loadCSS` | Injects a `<link rel="stylesheet">` and resolves when loaded |
| `sampleRUM` | Real User Monitoring pinger (see §7) |
| `readBlockConfig` | Parses a block's key/value config rows into an object |
| `toClassName` / `toCamelCase` | String utilities for turning content text into CSS-safe tokens |

---

## 2. Auto-blocking: `buildHeroBlock` / `buildAutoBlocks` (lines 20-33, 58-69)

```js
function buildHeroBlock(main) {
  const h1 = main.querySelector('h1');
  const picture = main.querySelector('picture');
  if (h1 && picture && (h1.compareDocumentPosition(picture) & Node.DOCUMENT_POSITION_PRECEDING)) {
    const section = document.createElement('div');
    section.append(buildBlock('hero', { elems: [picture, h1] }));
    main.prepend(section);
  }
}
```

- Looks for the first `<h1>` and first `<picture>` in `<main>`.
- `compareDocumentPosition(picture) & DOCUMENT_POSITION_PRECEDING` checks
  whether the `<picture>` appears **before** the `<h1>` in the DOM — i.e., an
  author put an image above the title.
- If so, it synthesizes a `hero` block combining both, and prepends a new
  section containing it to `<main>`, so page-authors don't have to build the
  hero manually — it's inferred from content shape.

```js
function buildAutoBlocks(main) {
  try {
    if (!main.querySelector('.hero')) buildHeroBlock(main);
  } catch (error) {
    console.error('Auto Blocking failed', error);
  }
}
```

Guards against re-running if a `.hero` block already exists (e.g. authored
explicitly), and swallows/logs errors so a failure here never breaks the rest
of the page.

---

## 3. Font loading: `loadFonts` (lines 35-45)

```js
async function loadFonts() {
  await loadCSS(`${window.hlx.codeBasePath}/styles/fonts.css`);
  try {
    if (!window.location.hostname.includes('localhost')) sessionStorage.setItem('fonts-loaded', 'true');
  } catch (e) {
    // do nothing
  }
}
```

- Loads `styles/fonts.css`.
- Sets a `sessionStorage` flag (`fonts-loaded`) so that on subsequent
  navigations within the same session, fonts are treated as already primed
  (see §6, `loadEager`, where this flag lets fonts load earlier without
  waiting for the "desktop" viewport heuristic). Skipped on `localhost` to
  avoid caching quirks during local dev.
- Wrapped in `try/catch` because `sessionStorage` can throw in some privacy
  modes (e.g. Safari private browsing).

---

## 4. Modal autolinking: `autolinkModals` (lines 47-56)

```js
function autolinkModals(doc) {
  doc.addEventListener('click', async (e) => {
    const origin = e.target.closest('a');
    if (origin && origin.href && origin.href.includes('/modals/')) {
      e.preventDefault();
      const { openModal } = await import(`${window.hlx.codeBasePath}/blocks/modal/modal.js`);
      openModal(origin.href);
    }
  });
}
```

- Delegated click handler on the whole document.
- Any link whose `href` contains `/modals/` is intercepted: default
  navigation is prevented, the `modal` block's JS is lazily `import()`-ed
  (code-split — only loaded if a modal link is actually clicked), and
  `openModal()` opens the target page's content in a modal dialog instead of
  navigating to it.

---

## 5. Section decoration: `decorateSections` (lines 71-121)

Runs once per top-level `<div>` child of `<main>` (each such div is a
"section" in EDS terms). For each section:

1. **Wrapper grouping** (lines 76-95) — walks the section's direct children
   and groups consecutive non-block markup into `default-content-wrapper`
   divs, while `richtext` elements get unwrapped (class stripped) and merged
   into the same default-content wrapper. Actual block `<div>`s each get
   their own wrapper. This produces the standard EDS section DOM shape:
   alternating content wrappers and block wrappers.
2. **Section setup** (lines 99-101) — adds the `section` class, sets
   `data-section-status="initialized"` (a state machine flag later flipped
   to `loaded` by `loadSection`/`loadSections` in `aem.js`), and hides the
   section (`display: none`) until it's actually loaded — this avoids
   flash-of-unstyled-content and layout shift.
3. **Section metadata** (lines 103-119) — if the section contains a
   `div.section-metadata` block (an authoring convention for per-section
   config), parses it with `readBlockConfig` and applies each key as either:
   - `style` → one or more CSS classes added to the section (comma-separated
     list, each run through `toClassName`), or
   - any other key → a `data-*` attribute on the section (`toCamelCase`'d),
     letting authors drive section-level styling/behavior from the page
     content itself. The metadata block is then removed from the DOM.

---

## 6. Page-level orchestration

### `decorateMain` (lines 123-135)

```js
export function decorateMain(main) {
  decorateButtons(main);
  decorateIcons(main);
  buildAutoBlocks(main);
  decorateSections(main);
  decorateBlocks(main);
}
```

The single entry point that turns raw authored HTML inside `<main>` into the
fully decorated EDS DOM: buttons → icons → auto-blocks (hero) → sections →
blocks. Order matters — auto-blocking must happen before section
decoration so the synthesized hero section is wrapped/classed correctly, and
block decoration happens last so it operates on the final section structure.

### `loadEager(doc)` (lines 137-164)

```js
async function loadEager(doc) {
  doc.documentElement.lang = 'en';
  decorateTemplateAndTheme();
  if (getMetadata('breadcrumbs').toLowerCase() === 'true') {
    doc.body.dataset.breadcrumbs = true;
  }
  const main = doc.querySelector('main');
  if (main) {
    decorateMain(main);
    doc.body.classList.add('appear');
    await loadSection(main.querySelector('.section'), waitForFirstImage);
  }

  sampleRUM.enhance();

  try {
    if (window.innerWidth >= 900 || sessionStorage.getItem('fonts-loaded')) {
      loadFonts();
    }
  } catch (e) {
    // do nothing
  }
}
```

Everything required to reach a good First Contentful Paint / Largest
Contentful Paint as fast as possible:

- Sets document language.
- Applies template/theme classes and the `breadcrumbs` metadata flag.
- Decorates `<main>`, reveals the body (`appear` class — presumably tied to a
  CSS rule that fades content in / removes a loading skeleton), then loads
  **only the first section**, waiting for its first image to decode before
  resolving — this is the LCP-critical path.
- Calls `sampleRUM.enhance()` (see §7 below) — deferred RUM enhancer
  injection.
- Conditionally kicks off font loading immediately if the viewport looks
  like desktop (`innerWidth >= 900`, used as a rough proxy for a fast
  connection) or if fonts were already loaded earlier this session. On
  narrower/mobile viewports without the session flag, font loading is instead
  left to `loadLazy` (line 184), deprioritizing it behind more critical
  content on likely-slower connections.

### `loadLazy(doc)` (lines 166-185)

```js
async function loadLazy(doc) {
  autolinkModals(doc);
  const main = doc.querySelector('main');
  await loadSections(main);
  const { hash } = window.location;
  const element = hash ? doc.getElementById(hash.substring(1)) : false;
  if (hash && element) element.scrollIntoView();
  loadHeader(doc.querySelector('header'));
  loadFooter(doc.querySelector('footer'));
  loadCSS(`${window.hlx.codeBasePath}/styles/lazy-styles.css`);
  loadFonts();
}
```

Everything else needed for full interactivity, but not blocking initial
paint: wires up modal links, loads all remaining sections, restores scroll
position for a `#hash` deep link (deferred until content exists so the
target element is actually in the DOM), loads header/footer fragments, and
loads secondary CSS + fonts (as a fallback/second attempt beyond the
conditional call in `loadEager`).

### `loadDelayed()` (lines 187-194)

```js
function loadDelayed() {
  window.setTimeout(() => import('./delayed.js'), 3000);
}
```

Fires 3 seconds after this point in execution, importing `delayed.js` — the
place for anything with zero UX impact (e.g. tracking pixels, non-critical
third-party scripts) that authors don't want competing for bandwidth/CPU with
real content.

### `loadSidekick` (lines 196-205)

```js
async function loadSidekick() {
  if (document.querySelector('aem-sidekick')) {
    import('./sidekick.js');
    return;
  }
  document.addEventListener('sidekick-ready', () => {
    import('./sidekick.js');
  });
}
```

The AEM Sidekick is Adobe's in-page authoring/editing toolbar (browser
extension or embedded custom element `<aem-sidekick>`). If it's already
present in the DOM, its integration script is imported immediately;
otherwise the code waits for a `sidekick-ready` event (fired once the
extension injects itself) before importing — avoids loading
sidekick-specific JS for anonymous/production visitors who don't have the
extension.

### `loadPage` (lines 207-212)

```js
async function loadPage() {
  await loadEager(document);
  await loadLazy(document);
  loadDelayed();
  loadSidekick();
}
```

Sequences the three phases: eager and lazy are awaited in order (lazy won't
start until eager fully resolves), while delayed and sidekick loading are
fired without blocking the returned promise.

---

## 7. RUM enhancement — `sampleRUM.enhance()` (line 154 — the selected line)

`sampleRUM` (defined in `aem.js`) is a function used both as a callable
(`sampleRUM('checkpoint', data)`) and as a namespace — it carries extra
properties/functions hung off itself, a common vanilla-JS pattern for
grouping related helpers without a class.

Relevant excerpt from `aem.js`:

```js
function sampleRUM(checkpoint, data) {
  ...
  sampleRUM.enhance = () => {};                 // default no-op
  if (!window.hlx.rum) {
    ...
    if (isSelected) {                            // this visitor was sampled
      ...
      sampleRUM.enhance = () => {
        const script = document.createElement('script');
        script.src = new URL(
          '.rum/@adobe/helix-rum-enhancer@^2/src/index.js',
          sampleRUM.baseURL,
        ).href;
        document.head.appendChild(script);
      };
      if (!window.hlx.RUM_MANUAL_ENHANCE) {
        sampleRUM.enhance();                     // auto-fire unless suppressed
      }
    }
  }
  ...
}
```

And in `setup()`:

```js
function setup() {
  window.hlx = window.hlx || {};
  window.hlx.RUM_MANUAL_ENHANCE = true;   // <-- suppresses auto-enhance
  ...
}
```

**How it fits together:**

1. `init()` in `aem.js` runs `setup()` (which sets
   `window.hlx.RUM_MANUAL_ENHANCE = true`) then calls `sampleRUM()` once at
   module load — this is the "basic" RUM ping (`checkpoint: 'top'`) sent for
   every sampled visitor.
2. Because `RUM_MANUAL_ENHANCE` is `true`, the automatic
   `sampleRUM.enhance()` call inside `sampleRUM` itself is skipped —
   `sampleRUM.enhance` is defined but not invoked yet.
3. This project explicitly calls `sampleRUM.enhance()` itself at
   [scripts.js:154](scripts.js#L154), **after** the eager/LCP-critical
   section has loaded, rather than letting it fire automatically during the
   very first `sampleRUM()` call. This is a deliberate performance
   optimization: injecting and executing the (larger) RUM enhancer script
   during the critical rendering path could compete for main-thread time
   with LCP-critical work, so it's deferred to just after that work
   completes.
4. What `enhance()` actually does: dynamically creates a `<script>` tag
   pointing at `.rum/@adobe/helix-rum-enhancer@^2/src/index.js` (relative to
   `sampleRUM.baseURL`, i.e. `https://rum.hlx.page` by default, or
   `window.RUM_BASE` if set) and appends it to `<head>`. That enhancer script
   is a separate npm package (`@adobe/helix-rum-enhancer`) that adds richer
   RUM checkpoints beyond the basic "top" ping — things like Core Web Vitals
   (LCP/CLS/INP), click tracking, viewblock visibility, form interactions,
   etc.
5. **Safety net:** if this visitor was *not* selected for RUM sampling
   (`isSelected === false`), `sampleRUM.enhance` remains the no-op assigned
   at the top of the function (line 19 of `aem.js`), so calling it at
   `scripts.js:154` is always safe — it either loads the enhancer or does
   nothing, depending on sampling.

**In short:** `sampleRUM.enhance();` is a manually-timed trigger for loading
Adobe's optional RUM-enhancer script, deferred until after the page's
critical content has rendered, so real-user-monitoring instrumentation
doesn't compete with LCP for resources.

---

## 8. UniversalEditor / DA (Document Authoring) integration (lines 214-232)

```js
if (/\.(stage-ue|ue)\.da\.live$/.test(window.location.hostname)) {
  await import(`${window.hlx.codeBasePath}/ue/scripts/ue.js`).then(({ default: ue }) => ue());
}

loadPage();

(function da() {
  const { searchParams } = new URL(window.location.href);
  const lp = searchParams.get('dapreview');
  if (lp) import('https://da.live/scripts/dapreview.js').then((mod) => mod.default(loadPage));
  const exp = searchParams.get('daexperiment');
  if (exp) import('https://da.live/nx/public/plugins/exp/exp.js');
}());
```

- If the page is being served from a `*.ue.da.live` / `*.stage-ue.da.live`
  hostname (Adobe's Universal Editor authoring environment), it loads and
  runs `ue/scripts/ue.js` **before** `loadPage()` — sets up UE-specific
  editing hooks first.
- `loadPage()` then kicks off the normal three-phase load described above.
- An IIFE named `da` checks URL query params:
  - `?dapreview=<url>` → loads Document Authoring's live-preview script and
    hands it `loadPage` as a callback (so DA can re-trigger a full page
    reload/re-render when the author edits content live).
  - `?daexperiment=<...>` → loads a DA experimentation plugin (A/B testing
    integration for content authored in Document Authoring).

Both are opt-in via explicit query params, so they have zero effect on
normal production traffic.

---

## Summary flow diagram

```
module load
  ├─ if hostname matches *.ue.da.live → await import ue.js → run ue()
  ├─ loadPage()
  │    ├─ await loadEager(document)
  │    │    ├─ decorateTemplateAndTheme, breadcrumbs
  │    │    ├─ decorateMain(main): buttons → icons → auto-blocks → sections → blocks
  │    │    ├─ reveal body, load first section (wait for first image)
  │    │    ├─ sampleRUM.enhance()          <-- deferred RUM enhancer injection
  │    │    └─ conditionally loadFonts()
  │    ├─ await loadLazy(document)
  │    │    ├─ autolinkModals, loadSections (rest), restore #hash scroll
  │    │    ├─ loadHeader, loadFooter
  │    │    └─ loadCSS(lazy-styles.css), loadFonts()
  │    ├─ loadDelayed()  → import('./delayed.js') after 3s
  │    └─ loadSidekick() → import('./sidekick.js') when available
  └─ da() IIFE → optional dapreview / daexperiment integrations
```
