# How the Header (nav + logo) and Footer (with icons) Are Built

This traces the full call chain — starting from `aem.js`'s generic block
machinery, through `scripts.js`'s page bootstrap, into the project's
`blocks/header/header.js` and `blocks/footer/footer.js`, and the shared
`blocks/fragment/fragment.js` helper they both use to pull in authored
content from `/nav` and `/footer` pages.

Nothing header/footer-specific actually lives in `aem.js` — it only provides
the generic "make a block out of an element and load its CSS/JS" machinery.
All of the nav/logo/icon-specific behavior lives in the block folders.

---

## 1. Entry point: `scripts.js` calls `loadHeader` / `loadFooter`

```js
// scripts.js, loadLazy()
loadHeader(doc.querySelector('header'));
loadFooter(doc.querySelector('footer'));
```

This runs during the **lazy** phase (after the eager/LCP-critical content),
against the page's bare `<header>` and `<footer>` elements (which are empty
placeholders in the page shell — there's no authored header/footer content
directly in the page's HTML).

---

## 2. `aem.js`: turning `<header>`/`<footer>` into "blocks"

```js
// aem.js
async function loadHeader(header) {
  const headerBlock = buildBlock('header', '');
  header.append(headerBlock);
  decorateBlock(headerBlock);
  return loadBlock(headerBlock);
}

async function loadFooter(footer) {
  const footerBlock = buildBlock('footer', '');
  footer.append(footerBlock);
  decorateBlock(footerBlock);
  return loadBlock(footerBlock);
}
```

Both functions follow the exact same 3-step pattern — this is why
`<header>`/`<footer>` behave like any other EDS "block" even though nothing
was authored inside them on the page itself:

1. **`buildBlock('header', '')`** ([aem.js:508-532](aem.js#L508-L532)) —
   synthesizes an empty `div.header` block element (a `div.footer` for the
   footer). Since content is `''` (not an array), it's normalized to a
   single empty row/cell: `<div class="header"><div><div></div></div></div>`.
2. **`decorateBlock(headerBlock)`** ([aem.js:575-587](aem.js#L575-L587)) —
   takes the block's first class (`header`/`footer`) as its canonical name,
   adds the generic `.block` class, sets `data-block-name="header"` /
   `data-block-status="initialized"`, wraps any inline text nodes
   (`wrapTextNodes`), and adds `header-wrapper`/`footer-wrapper` classes to
   the parent element for CSS targeting.
3. **`loadBlock(headerBlock)`** ([aem.js:538-569](aem.js#L538-L569)) — the
   generic block loader:
   - Sets `data-block-status = 'loading'`.
   - Concurrently:
     - `loadCSS('${codeBasePath}/blocks/header/header.css')` — loads the
       header's stylesheet.
     - Dynamically `import('${codeBasePath}/blocks/header/header.js')` and,
       since that module has a `default` export, **awaits calling
       `decorate(headerBlock)`** — this is where all the actual nav/logo
       logic happens (§3 below).
   - Awaits both in parallel, then sets `data-block-status = 'loaded'`.

Everything up to this point is 100% generic — `aem.js` has no idea a
"header" contains navigation or a logo. It just knows how to load a named
block's CSS+JS and call its `default` decorate function with the block
element. The header/footer-*specific* logic is entirely inside
`blocks/header/header.js` and `blocks/footer/footer.js`.

---

## 3. `blocks/header/header.js`: building the nav (incl. logo)

### 3.1 Fetching the authored nav content

```js
export default async function decorate(block) {
  const navMeta = getMetadata('nav');
  const navPath = navMeta ? new URL(navMeta, window.location).pathname : '/nav';
  const fragment = await loadFragment(navPath);
  ...
```

- The header's actual content (logo, nav links, tools/search) isn't
  hardcoded in JS — it's **authored content** living at a separate page,
  `/nav` by default (or wherever the page's `nav` metadata points).
- `loadFragment(navPath)` (from `blocks/fragment/fragment.js`, see §5) fetches
  that page's rendered HTML (`/nav.plain.html`), parses it into a detached
  `<main>` element, and runs it through the **same** `decorateMain` pipeline
  used for regular pages (buttons, icons, auto-blocks, sections, blocks) —
  so anything authored on the `/nav` page (buttons, icon spans, etc.) is
  already fully decorated by the time `header.js` gets it back.

### 3.2 Structuring the fetched content into `<nav>`

```js
  block.textContent = '';
  const nav = document.createElement('nav');
  nav.id = 'nav';
  while (fragment.firstElementChild) nav.append(fragment.firstElementChild);

  const classes = ['brand', 'sections', 'tools'];
  classes.forEach((c, i) => {
    const section = nav.children[i];
    if (section) section.classList.add(`nav-${c}`);
  });
```

- The `/nav` document is authored as **three sections** (three top-level
  divs, from `decorateSections`'s section-wrapping). By positional
  convention, the 1st becomes `.nav-brand`, the 2nd `.nav-sections`, the 3rd
  `.nav-tools` — purely based on order, not explicit naming by the author.
- This is exactly where the **logo** lives: the `.nav-brand` section is
  whatever the author put in the first section of `/nav` — typically a
  linked image/logo. It gets no special image handling here; it's just
  whatever HTML (picture/img/link) the author wrote, already decorated by
  the generic pipeline in step 3.1.

### 3.3 Cleaning up the brand (logo) link

```js
  const navBrand = nav.querySelector('.nav-brand');
  const brandLink = navBrand.querySelector('.button');
  if (brandLink) {
    brandLink.className = '';
    brandLink.closest('.button-container').className = '';
  }
```

- Recall `decorateButtons` (called during `decorateMain` in step 3.1) turns
  any standalone link into `.button`/`.button-container` classes. If the
  author wrote the logo as "a paragraph containing only a link" (the
  standard button-authoring pattern), it would otherwise render as a
  styled button. This strips those classes back off so the logo/brand link
  renders as a plain link/logo instead of a button.

### 3.4 Nav sections — dropdowns

```js
  const navSections = nav.querySelector('.nav-sections');
  if (navSections) {
    navSections.querySelectorAll(':scope .default-content-wrapper > ul > li').forEach((navSection) => {
      if (navSection.querySelector('ul')) navSection.classList.add('nav-drop');
      navSection.addEventListener('click', () => {
        if (isDesktop.matches) {
          const expanded = navSection.getAttribute('aria-expanded') === 'true';
          toggleAllNavSections(navSections);
          navSection.setAttribute('aria-expanded', expanded ? 'false' : 'true');
        }
      });
    });
  }
```

- The 2nd `/nav` section is expected to be authored as a nested `<ul>` list
  (top-level nav items, with nested `<ul>`s for dropdown children).
- Any top-level `<li>` that contains its own `<ul>` gets `.nav-drop`
  (marks it as a dropdown trigger).
- A click handler toggles `aria-expanded` on desktop, collapsing any other
  open dropdown first (`toggleAllNavSections`) — accordion-style, only one
  dropdown open at a time.

### 3.5 Tools section — search icon

```js
  const navTools = nav.querySelector('.nav-tools');
  if (navTools) {
    const search = navTools.querySelector('a[href*="search"]');
    if (search && search.textContent === '') {
      search.setAttribute('aria-label', 'Search');
    }
  }
```

- If the 3rd section contains a link to something with "search" in the
  href and no visible text (i.e. it's meant to be an icon-only link), it
  gets an `aria-label="Search"` for accessibility. (The actual `search.svg`
  icon shown next to it comes from an authored `icon-search` span, converted
  to an `<img>` by `decorateIcons` back in step 3.1 — this project has
  [icons/search.svg](../icons/search.svg).)

### 3.6 Hamburger menu (mobile) + responsive toggle logic

```js
  const hamburger = document.createElement('div');
  hamburger.classList.add('nav-hamburger');
  hamburger.innerHTML = `<button type="button" aria-controls="nav" aria-label="Open navigation">
      <span class="nav-hamburger-icon"></span>
    </button>`;
  hamburger.addEventListener('click', () => toggleMenu(nav, navSections));
  nav.prepend(hamburger);
  nav.setAttribute('aria-expanded', 'false');
  toggleMenu(nav, navSections, isDesktop.matches);
  isDesktop.addEventListener('change', () => toggleMenu(nav, navSections, isDesktop.matches));
```

- Unlike the brand/sections/tools (which come from authored content), the
  hamburger button is **hardcoded HTML** created purely in JS — it's pure
  UI chrome, not editable content.
- `toggleMenu` ([header.js:65-104](../blocks/header/header.js#L65-L104)) is the
  central open/close state machine: flips `aria-expanded` on `<nav>`,
  shows/hides all nav sections, updates the hamburger button's
  `aria-label`, locks body scroll (`overflowY: hidden`) while the mobile
  menu is open, and wires up keyboard accessibility (`tabindex` +
  focus-based dropdown opening on desktop only).
- `isDesktop` is a `matchMedia('(min-width: 900px)')` listener — the same
  breakpoint used in `scripts.js`'s `loadEager` as a proxy for
  "fast connection". On viewport resize crossing that breakpoint,
  `toggleMenu` re-runs to reset state (so resizing from mobile→desktop
  doesn't leave the mobile hamburger state stuck).
- Keyboard/escape handling (`closeOnEscape`, `closeOnFocusLost`,
  `openOnKeydown`, `focusNavSection`) round out accessibility: Escape
  closes the open dropdown/menu, focus leaving the nav closes it, and
  Enter/Space on a focused dropdown trigger toggles it open.

### 3.7 Assembling the final DOM + optional breadcrumbs

```js
  const navWrapper = document.createElement('div');
  navWrapper.className = 'nav-wrapper';
  navWrapper.append(nav);
  block.append(navWrapper);

  if (getMetadata('breadcrumbs').toLowerCase() === 'true') {
    navWrapper.append(await buildBreadcrumbs());
  }
}
```

- Wraps the finished `<nav id="nav">` in a `.nav-wrapper` div and appends it
  into the header block.
- If the page has `breadcrumbs: true` metadata (checked in `scripts.js`'s
  `loadEager` too, which sets `doc.body.dataset.breadcrumbs`),
  `buildBreadcrumbs()` ([header.js:146-169](../blocks/header/header.js#L146-L169))
  walks the nav's `<ul>` tree to find the `<li>`/`<a>` chain matching the
  current URL (`buildBreadcrumbsFromNavTree`, lines 117-144), prepends a
  "Home" placeholder (fetched via `fetchPlaceholders()` from `aem.js`), and
  renders an `<ol>` of breadcrumb `<li>`s appended after the nav.

**Summary of the header build:** `aem.js` provides the generic
block-loading scaffolding; `header.js` fetches the `/nav` fragment (which
itself went through the full page-decoration pipeline, including
icon/button decoration), splits it into brand/sections/tools by position,
strips accidental button-styling from the logo link, wires up
dropdown/hamburger/keyboard interactivity, and optionally appends
breadcrumbs.

---

## 4. `blocks/footer/footer.js`: much simpler — no bespoke UI logic

```js
export default async function decorate(block) {
  const footerMeta = getMetadata('footer');
  const footerPath = footerMeta ? new URL(footerMeta, window.location).pathname : '/footer';
  const fragment = await loadFragment(footerPath);

  block.textContent = '';
  const footer = document.createElement('div');
  while (fragment.firstElementChild) footer.append(fragment.firstElementChild);

  block.append(footer);
}
```

- Same fragment-loading pattern as the header: fetches `/footer` (or the
  page's `footer` metadata path) via `loadFragment`, which again runs the
  fetched content through the full `decorateMain` pipeline.
- **This is where footer icons come from:** whatever the author put on the
  `/footer` page — e.g. social-media icon spans authored as
  `:icon-linkedin:` shortcodes (a common EDS authoring convention) — becomes
  `<span class="icon icon-linkedin">` in the parsed HTML, and
  `decorateIcons(main)` (called inside `decorateMain`, which `loadFragment`
  invokes at [fragment.js:36](../blocks/fragment/fragment.js#L36)) converts
  every such span into an `<img>` via `decorateIcon`
  ([aem.js:400-410](aem.js#L400-L410)):
  ```js
  function decorateIcon(span, prefix = '', alt = '') {
    const iconName = Array.from(span.classList).find((c) => c.startsWith('icon-')).substring(5);
    const img = document.createElement('img');
    img.dataset.iconName = iconName;
    img.src = `${window.hlx.codeBasePath}${prefix}/icons/${iconName}.svg`;
    img.alt = alt;
    img.loading = 'lazy';
    span.append(img);
  }
  ```
  i.e. it looks up an SVG at `/icons/<name>.svg` matching the authored icon
  name and appends it as a lazy-loaded `<img>` inside the span. (This
  project currently only ships [icons/search.svg](../icons/search.svg); any
  footer icon spans would need a matching SVG added to `/icons/` to render.)
- Unlike `header.js`, footer.js has **no positional section-splitting, no
  interactivity, no classes added** — it just unwraps the fetched
  fragment's `<main>` children into a plain wrapper `<div>` and appends
  that into the footer block. All of the footer's actual visual structure
  (columns, icon rows, etc.) is expected to come from CSS
  (`blocks/footer/footer.css`) targeting whatever section/block structure
  was authored on the `/footer` page itself — there's no JS-driven DOM
  restructuring like the header's brand/sections/tools split.

---

## 5. `blocks/fragment/fragment.js`: the shared content-fetching helper

Both `header.js` and `footer.js` depend on `loadFragment`:

```js
export async function loadFragment(path) {
  if (path) {
    const resp = await fetch(`${path}.plain.html`);
    if (resp.ok) {
      const main = document.createElement('main');
      main.innerHTML = await resp.text();

      // reset base path for media to fragment base
      const resetAttributeBase = (tag, attr) => {
        main.querySelectorAll(`${tag}[${attr}^="./media_"]`).forEach((elem) => {
          elem[attr] = new URL(elem.getAttribute(attr), new URL(path, window.location)).href;
        });
      };
      resetAttributeBase('img', 'src');
      resetAttributeBase('source', 'srcset');

      decorateMain(main);          // buttons, icons, auto-blocks, sections, blocks
      await loadSections(main);    // actually loads any blocks found (e.g. columns, cards)
      return main;
    }
  }
  return null;
}
```

- Fetches `<path>.plain.html` — EDS serves a stripped-down, unstyled HTML
  rendition of any page at `<path>.plain.html`, which is what makes
  fragments (header/footer/any reusable content block) possible: the
  `/nav` and `/footer` pages are ordinary authored pages, just fetched and
  injected rather than navigated to.
- Fixes up any relative `./media_...` image/source URLs so they resolve
  against the *fragment's* path rather than the current page's path (since
  the HTML was authored/saved relative to `/nav` or `/footer`, not
  wherever it's being embedded).
- Runs `decorateMain(main)` — **the exact same function** `scripts.js` uses
  for the main page content — so nav/footer content gets buttons, icons,
  auto-blocks, and section/block decoration exactly like a normal page.
- `loadSections(main)` (from `aem.js`) then actually loads any real blocks
  that were authored inside the nav/footer content (e.g. if the footer
  has a `columns` or `social-links` block), running their own
  `decorate()`/CSS the same way `loadBlock` does for main-page blocks.
- Returns the fully-built, fully-decorated `<main>` — which is what
  `header.js`/`footer.js` then pick apart (header) or drop in wholesale
  (footer).

---

## End-to-end flow diagram

```
scripts.js: loadLazy()
  ├─ loadHeader(<header>)                         [aem.js]
  │    ├─ buildBlock('header', '')                → <div class="header">…</div>
  │    ├─ decorateBlock(headerBlock)               → adds .block, header-wrapper, wrapTextNodes
  │    └─ loadBlock(headerBlock)
  │         ├─ loadCSS('/blocks/header/header.css')
  │         └─ import('/blocks/header/header.js').decorate(headerBlock)
  │              ├─ loadFragment('/nav')                                    [fragment.js]
  │              │    ├─ fetch('/nav.plain.html')
  │              │    ├─ fix relative media URLs
  │              │    ├─ decorateMain(main): buttons → icons → auto-blocks → sections → blocks
  │              │    └─ loadSections(main)   (loads any real blocks authored in /nav)
  │              ├─ split fragment into .nav-brand / .nav-sections / .nav-tools (by position)
  │              ├─ strip accidental button styling from the brand/logo link
  │              ├─ mark dropdown <li>s as .nav-drop, wire click-to-toggle
  │              ├─ label icon-only search link for a11y
  │              ├─ build hamburger button (hardcoded), wire toggleMenu + resize/keyboard handling
  │              └─ append nav-wrapper (+ optional breadcrumbs) into the header block
  │
  └─ loadFooter(<footer>)                          [aem.js]
       ├─ buildBlock('footer', '')                 → <div class="footer">…</div>
       ├─ decorateBlock(footerBlock)
       └─ loadBlock(footerBlock)
            ├─ loadCSS('/blocks/footer/footer.css')
            └─ import('/blocks/footer/footer.js').decorate(footerBlock)
                 ├─ loadFragment('/footer')                                 [fragment.js]
                 │    └─ (same as above) decorateMain → decorateIcons turns
                 │       authored icon spans into <img src="/icons/<name>.svg">
                 └─ append the fetched, decorated content directly into the footer block
                    (no further restructuring — footer.css drives the layout)
```

**Key takeaway:** `aem.js` never knows what a "header" or "footer" is
semantically — it only knows how to build/decorate/load a generically-named
block and call its `decorate(block)` function. All nav/logo/dropdown/icon
behavior is implemented in `blocks/header/header.js` and
`blocks/footer/footer.js`, which both lean on the shared
`blocks/fragment/fragment.js` to pull in and fully re-decorate authored
content from separate `/nav` and `/footer` pages — reusing the exact same
`decorateMain`/`decorateIcons`/`loadSections` pipeline that builds ordinary
page content.
