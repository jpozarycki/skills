# `DESIGN.html` — visual-showcase recipe

Reference for the `/to-design` skill. Describes how to build the self-contained companion to `DESIGN.md`. The HTML must reflect the *actual* tokens detected in the repo — never hardcode brand-specific values.

## Constraints

- **Self-contained**: one file. No build step. Inline `<style>` + inline `<script>` only.
- **Token-driven**: every visible color, size, radius, and shadow uses a CSS custom property defined in a single `:root` block. Outside that block, no hex / rgb / oklch literals.
- **Brand-agnostic structure**: section layout is fixed; content is filled from detection.
- **Offline-tolerant**: load Google Fonts only if the repo actually uses those families. Otherwise use system stacks. The page must render acceptably with no network.
- **Print-OK**: include a `@media print` rule that hides the palette switcher and removes the background grain.
- **Accessibility-default**: `prefers-reduced-motion`, visible focus outline, semantic landmarks (`<nav>`, `<header>`, `<section>`, `<footer>`).

## File skeleton

```html
<!DOCTYPE html>
<html lang="<detected-lang or en>" data-palette="<default-palette-name>">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title><BRAND> — Design System</title>
<!-- Google Fonts <link> ONLY if detected fonts require them -->
<style>
  /* 1 · TOKENS — mirror DESIGN.md §2-§5 verbatim */
  :root,
  [data-palette="<default-palette-name>"] { /* ... */ }
  /* additional [data-palette="…"] blocks if multiple palettes detected */

  :root {
    /* type, layout, radii, shadows, motion */
  }

  /* 2 · BASE */
  /* 3 · LAYOUT primitives (.shell, .sec-frame, .sec-head) */
  /* 4 · NAV + palette switcher */
  /* 5 · BUTTONS (only if detected) */
  /* 6 · FIELDS  (only if detected) */
  /* 7 · CARDS, PLAN/PRICE, CITATION, PULSE — only if detected */
  /* 8 · SHOWCASE-ONLY chrome: swatches, type-grid, spacing-row, radius-row, shadow-row, dont-grid */
  /* 9 · prefers-reduced-motion */
  /* 10 · @media print */
</style>
</head>
<body>
  <nav class="nav">… brand wordmark + palette switcher (omit switcher if only 1 palette) …</nav>
  <header class="ds-hero">… brand name, tagline, tech-stack badges …</header>

  <section class="sec-frame"><!-- 01 COLOR -->
    <div class="shell">
      <div class="sec-head">
        <div class="sec-num"><span class="num">01</span> COLOR</div>
        <h2 class="sec-title">Palette stacks</h2>
        <p class="sec-sub">One sub-block per detected palette. Token roles in DESIGN.md §2.</p>
      </div>
      <div class="palette-stack">
        <!-- one .palette-block per palette stack -->
      </div>
    </div>
  </section>

  <section class="sec-frame"><!-- 02 TYPE -->
    <!-- font specimens (one per detected family) + type ramp using detected sizes -->
  </section>

  <section class="sec-frame"><!-- 03 LAYOUT -->
    <!-- spacing scale, radius row, shadow row -->
  </section>

  <section class="sec-frame"><!-- 04 COMPONENTS -->
    <!-- one .comp card per detected primitive -->
  </section>

  <section class="sec-frame"><!-- 05 DON'TS -->
    <!-- mirror DESIGN.md §9 as a visual grid -->
  </section>

  <footer class="ds-foot">
    Detected from <BRAND-from-package.json> · <ISO-date>
  </footer>

  <script>
    // palette switcher — only if multiple palettes
    const buttons = document.querySelectorAll('.palette-switch button[data-set]');
    buttons.forEach(btn => btn.addEventListener('click', () => {
      document.documentElement.dataset.palette = btn.dataset.set;
      buttons.forEach(b => b.classList.toggle('active', b === btn));
    }));
  </script>
</body>
</html>
```

## Required section components

### Hero

```html
<header class="ds-hero">
  <div class="shell">
    <span class="eyebrow">DESIGN SYSTEM</span>
    <h1>{{Brand name}} <em>design</em>.</h1>
    <p class="lead">{{description from package.json or README}}</p>
    <div class="ds-meta">
      <span>Stack <strong>{{framework}}</strong></span>
      <span>Styling <strong>{{styling system}}</strong></span>
      <span>Tokens <strong>{{token source path}}</strong></span>
      <span>Updated <strong>{{ISO date}}</strong></span>
    </div>
  </div>
</header>
```

### Palette block

```html
<article class="palette-block" data-palette="{{id}}">
  <div class="palette-head">
    <div class="name"><span class="id">{{roman-numeral}}</span>{{Display name}}</div>
    <div class="role">{{DEFAULT · BRAND or variant role}}</div>
  </div>
  <div class="swatches">
    <!-- one .sw per token in the palette -->
    <div class="sw" style="background:{{value}};color:{{contrast}}">
      <span class="tok">{{token-name}}</span>
      <span class="val">{{value}}</span>
    </div>
  </div>
</article>
```

Inline `style` is the *only* permitted use of literal colour values outside `:root` — and only to set the swatch's own background so its name is visible. Everything else uses `var(--*)`.

### Type ramp row

```html
<div class="type-row">
  <div class="type-meta">
    <span class="k">{{Style name}}</span>
    {{family}} · <code>--token</code> · {{size}} · line {{lh}} · ls {{ls}}
  </div>
  <div class="t-{{style-class}}">{{sample copy — use the brand or a neutral pangram}}</div>
</div>
```

### Spacing / radius / shadow

Render the detected spacing scale as `.spacing-row` (token · bar · value), the detected radius scale as `.radius-cell` (one cell per radius), and detected shadows as `.shadow-cell` (one per shadow). Skip whole groups that were not detected.

### Component card

```html
<article class="comp">
  <div class="comp-title">
    <span>{{Component name UPPERCASE}}</span>
    <span class="role">{{.class-name found in repo}}</span>
  </div>
  <div class="comp-stage">
    <!-- live instance(s) -->
  </div>
</article>
```

Use the actual classes from the repo. If the repo uses Tailwind-only with no semantic class, render the primitive with the Tailwind utility chain found in code and note it under `.role`.

### Don'ts grid

```html
<div class="dont-grid">
  <div class="dont"><span class="x">×</span>{{universal don't}}</div>
  <div class="dont"><span class="x">×</span>{{repo-derived don't}}</div>
</div>
```

The list must match `DESIGN.md §9` exactly.

## Universal CSS that may live in the showcase

These are *showcase chrome* rules — they style the documentation page itself and do not need to come from detected tokens. Always include them:

```css
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  font-family: var(--font-sans, ui-sans-serif, system-ui, sans-serif);
  font-size: 17px; line-height: 1.55;
  background: var(--bg, #fff); color: var(--fg, #111);
  -webkit-font-smoothing: antialiased;
}
.shell { max-width: var(--max, 1280px); margin: 0 auto; padding: 0 var(--gutter, 32px); }
.sec-frame { padding: clamp(48px, 9vw, 128px) 0; border-top: 1px solid var(--rule, rgba(0,0,0,.12)); position: relative; }
.sec-head { display: grid; grid-template-columns: 80px 1fr; gap: 32px; margin-bottom: 48px; align-items: baseline; }
.sec-num { font-family: var(--font-mono, ui-monospace, monospace); font-size: 11px; letter-spacing: .18em; text-transform: uppercase; color: var(--fg-3, #777); }
.sec-num .num { color: var(--accent, currentColor); margin-right: 8px; }
.sec-title { font-family: var(--font-serif, var(--font-sans, ui-sans-serif)); font-size: clamp(28px, 3vw, 40px); letter-spacing: -.025em; line-height: 1.05; }
.sec-sub { grid-column: 2; margin-top: 12px; max-width: 62ch; color: var(--fg-2, #555); }
@media (max-width: 720px) { .sec-head { grid-template-columns: 1fr; } .sec-sub { grid-column: 1; } }

button:focus-visible, a:focus-visible, input:focus-visible {
  outline: 2px solid var(--fg, currentColor); outline-offset: 2px;
}
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
@media print {
  body { background: #fff !important; }
  .nav, .palette-switch { display: none; }
  .sec-frame { break-inside: avoid; }
}
```

`var(--token, fallback)` is intentional so the page degrades gracefully if a token is missing from the detected set.

## Palette switcher

Render only if **multiple** palette stacks were detected (e.g. light + dark, or several brand variants):

```html
<div class="palette-switch" role="tablist" aria-label="Palette">
  <button data-set="<id-1>" class="active">{{Display name 1}}</button>
  <button data-set="<id-2>">{{Display name 2}}</button>
  <!-- ... -->
</div>
```

```js
const buttons = document.querySelectorAll('.palette-switch button[data-set]');
buttons.forEach(btn => btn.addEventListener('click', () => {
  document.documentElement.dataset.palette = btn.dataset.set;
  buttons.forEach(b => b.classList.toggle('active', b === btn));
}));
```

Bind the same selector pattern the repo uses — `data-theme`, `data-palette`, `.dark`/`.light` class swap. Whatever the runtime convention is, mirror it.

## Anti-patterns

- ❌ Hardcoding "Concorda" / "Acme" / any brand name into the skeleton. The skill is brand-agnostic; the brand comes from detection.
- ❌ Embedding a fixed palette like `#0E1B3A` outside the `:root` block.
- ❌ Inventing components the repo does not actually have. Each `.comp` card must correspond to a real class / file.
- ❌ Long Polish or other-language sample copy unless the repo's content is in that language. Default to short English.
- ❌ Linking to Google Fonts for families that are not in the repo.
- ❌ A palette switcher when only one palette exists.
- ❌ Adding decorative imagery, gradients, or animations beyond what is documented in the detected system.

## Validation checklist

- [ ] Page renders standalone with `file://` (no dev server needed).
- [ ] Every visible swatch has a token name and a value below it.
- [ ] Type specimens use the detected fonts (or system fallback).
- [ ] Spacing/radius/shadow visuals match `DESIGN.md`.
- [ ] Each component card maps to an actual file or utility in the repo.
- [ ] Switching palettes (if any) re-tints the whole document including nav.
- [ ] Focus outline visible on every interactive element.
- [ ] No console errors.
- [ ] Lighthouse accessibility score ≥ 95 (manual quick-check).
