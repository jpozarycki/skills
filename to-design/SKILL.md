---
name: to-design
description: Reverse-engineers the design system of any frontend repository by scanning its styling sources (Tailwind config, CSS custom properties, `@theme` blocks, design-token JSON, component libraries, font imports) and produces two canonical artifacts at the repo root — `DESIGN.md` (agent-native Stitch-format spec) and `DESIGN.html` (self-contained visual showcase). Brand-agnostic at input; infers and surfaces the brand at output from `package.json`, manifest, and content. Use when the user invokes `/to-design`, asks to "document the design system", "create DESIGN.md", "reverse-engineer the styling", "bootstrap design docs", "audit the design tokens", or wants design documentation for an Angular / Next / Astro / Vite / Remix / Nuxt / SvelteKit / SolidStart / Qwik / Vue / React app. Also use to refresh DESIGN docs that have drifted from the actual styles in code.
---

# /to-design

Inspects whatever a frontend repository already uses for styling and emits a canonical, agent-readable design system at the repo root. No assumptions about the brand. No hardcoded palettes. Output mirrors what is actually in the code.

Both artifacts conform to the public **agent-native DESIGN.md format** (Google Stitch / 2026 industry pattern: Principles → Color tokens → Typography → Spacing → Components → Don'ts). See `reference/design-md-format.md` and `reference/showcase-recipe.md` for the structural spec.

## When to use

- User runs `/to-design`.
- User asks to "create / generate / write / bootstrap" a `DESIGN.md` or design-system doc.
- User asks to "document", "audit", "reverse-engineer", "inventory", or "consolidate" the styling.
- A frontend repo is missing documented design rules and the user wants AI agents to follow consistent visuals.
- An existing `DESIGN.md` is stale relative to the actual CSS / Tailwind config.

## When NOT to use

- Backend-only repo (Spring, Rails, Go, Django) with no rendered UI.
- The user wants to *change* the visual language (rebrand, redesign) — that's a brainstorming task, not documentation.
- A current, working `Storybook` / `Zeroheight` / `Figma Tokens` export already documents the system — refresh that instead of duplicating.

## Workflow

Execute in order. Do not skip detection steps even if you "know" the framework.

### 1 · Detect framework and styling stack

Run, in parallel:

```bash
# Framework
test -f package.json && cat package.json | head -200
test -f angular.json && echo "angular"
test -f astro.config.{mjs,ts,js} 2>/dev/null && echo "astro"
test -f next.config.{js,ts,mjs} 2>/dev/null && echo "next"
test -f nuxt.config.{ts,js} 2>/dev/null && echo "nuxt"
test -f vite.config.{ts,js,mjs} 2>/dev/null && echo "vite"
test -f svelte.config.{js,ts} 2>/dev/null && echo "svelte"
test -f remix.config.{js,ts} 2>/dev/null && echo "remix"

# Styling
ls tailwind.config.* postcss.config.* uno.config.* panda.config.* 2>/dev/null
find . -maxdepth 4 -name ".postcssrc*" -not -path "*/node_modules/*" 2>/dev/null
```

Tag the result: e.g. `Angular 21 + Tailwind v4`, `Next 15 + Panda CSS`, `Astro + vanilla CSS`, `Vite + shadcn/ui`.

Component-library hint: grep `package.json` for `@mui/*`, `@chakra-ui/*`, `@mantine/*`, `bootstrap`, `@radix-ui/*`, `lucide-react`, `@shadcn/*`, `daisyui`, `@nextui/*`, `@headlessui/*`.

### 2 · Locate token sources

Scan, in order of priority (stop at the first one found, but record every one that exists):

1. **Workspace token package** — `packages/*tokens*/`, `packages/design-system/`, `libs/tokens/` (monorepo convention).
2. **Tailwind v4 `@theme`** — grep CSS files for `@theme\s*\{`.
3. **Tailwind v3 config** — `tailwind.config.*` → `theme.extend.{colors,fontFamily,spacing,borderRadius,boxShadow,screens}`.
4. **CSS custom properties** — grep for `--[a-z0-9-]+\s*:` inside `:root`, `:host`, `[data-theme*]`, `[data-palette*]`, `.dark`, `.light`.
5. **Style Dictionary / design-tokens.json** — `tokens.json`, `design-tokens.json`, `*.tokens.json`.
6. **CSS-in-JS theme** — `theme.{ts,js}`, `src/theme/`, `lib/theme.ts` (MUI `createTheme`, Chakra `extendTheme`, styled-components `<ThemeProvider>`).
7. **Inline color hex/oklch** in component files (worst case — a sign the repo has no system yet; record top 10 most frequent values).

Useful greps:

```bash
grep -rEn "^\s*--[a-z0-9-]+\s*:" --include="*.css" --include="*.scss" -l 2>/dev/null
grep -rEn "@theme\s*\{" --include="*.css" -l 2>/dev/null
grep -rEn "^\s*'(primary|background|foreground|accent|fg|bg)'\s*:" --include="*.{ts,js,mjs}" -l 2>/dev/null
```

### 3 · Inventory tokens

For every token source found, extract — verbatim, do not invent:

- **Colors** — name + value, AND infer the role (background / foreground / border / accent / semantic-success/warning/error). If light + dark sets exist, capture both.
- **Typography** — font families (with full fallback stacks), size scale, line-heights, weights, letter-spacing, variable-font axes (`opsz`, `wght`, `SOFT`, etc.).
- **Spacing** — every spacing token; identify the base unit (usually 4 or 8) and the scale (linear or geometric).
- **Radii** — every radius value; flag the max (skill writes a "do not exceed" rule).
- **Shadows / elevation** — every shadow definition; cluster into `sm / md / lg / xl` if not already.
- **Motion** — every cubic-bezier / ease definition; default durations.
- **Breakpoints** — every media-query anchor.

If the repo uses oklch / hsl / lch / rgb / hex inconsistently, normalize the *documentation* to whatever the source uses (don't convert). Convert only when the user explicitly asks for a different format.

### 4 · Detect components

Find the canonical primitives so the showcase can render them:

- Buttons — search for `.btn`, `class*="button"`, `<Button`, `cn("inline-flex …")`, `clsx` calls in a file named `button.*`.
- Inputs / fields — same pattern with `input`, `field`, `form-control`.
- Cards — `.card`, `Card.tsx`, `class="rounded-lg border"`.
- Navigation — `nav`, `Header.*`, `AppBar`, `Navbar`.
- Section frames — `<section>` wrappers with consistent padding/borders.
- Icon system — `lucide-react`, `@heroicons/*`, inline SVG sets.

Record the **class names actually used** so the showcase mirrors the real DOM.

### 5 · Infer brand

Brand is output-only; do not invent.

1. `package.json` → `name`, `description`, `author`, `homepage`.
2. `public/manifest.{json,webmanifest}` → `name`, `short_name`, `theme_color`, `background_color`.
3. `public/index.html` / `app/layout.tsx` / Astro / Angular `index.html` → `<title>`, `<meta name="application-name">`, OG tags.
4. `README.md` first H1 + first paragraph.
5. Logo file at `public/logo.*`, `src/assets/logo.*`, `static/favicon.*`.

If multiple candidates conflict, pick the one from `package.json` and surface the others as alternates inside `DESIGN.md §1`.

If nothing is found, label the system `Untitled` and ask the user once for a brand name before writing.

### 6 · Write `DESIGN.md`

Follow the layout in `reference/design-md-format.md` precisely. The 9 sections are mandatory in this order:

1. **Product & Principles** — brand line, tone (1 sentence), 3–5 rigid principles inferred from the actual code.
2. **Color Tokens** — role table → palette stack(s) → semantic colors → dark mode (if found).
3. **Typography** — families, scale, line/letter-spacing, color mapping.
4. **Layout, Spacing, Radii, Shadows** — container, scale, max radius rule.
5. **Motion** — easings + duration defaults.
6. **Components** — one sub-section per primitive found in §4, with the *actual* class names and structural snippets.
7. **Accessibility** — focus rules, motion reduced-motion, contrast pairs known to pass on the detected palette.
8. **Cross-repo enforcement** (if monorepo) or **Repo enforcement** (single repo) — import order, who owns tokens, where new utilities live.
9. **Don'ts** — universal don'ts (no inline hex, no off-system fonts, no `border-radius` beyond detected max) plus repo-specific don'ts derived from existing patterns (e.g. "no SSR in this app", "no client-side fetching from server components").

Then add a final §10 **Workflow** mirroring the spec in `reference/design-md-format.md`.

### 7 · Render `DESIGN.html`

Follow `reference/showcase-recipe.md`. Required sections:

- Sticky nav: detected brand wordmark + palette switcher (only if multiple palette stacks were found).
- Hero: brand name, tagline (from `package.json.description` or README), tech-stack badges (detected framework + styling stack).
- §01 Color — one swatch grid per palette stack. Display each token name + value + role.
- §02 Type — three font specimens (or however many families were found) + the full type ramp using detected sizes.
- §03 Layout — spacing scale visual, radius grid, shadow grid.
- §04 Components — render each detected primitive (button, field, card, plan-card, etc.) using the *actual* class names from the repo when available, falling back to token-driven generic versions when not.
- §05 Don'ts — visual list mirroring `DESIGN.md §9`.
- Footer: "Detected from <repo-name> · <date>".

All values must come from CSS custom properties defined in the page's `:root` block (mirror tokens from §3 inventory). No inline hex outside that block.

If multiple palette stacks were found, wire a small JS switcher that flips `data-palette` / `data-theme` on `<html>`. If only one palette exists, omit the switcher.

Page must work offline-friendly: link Google Fonts only if those families were actually used; otherwise rely on system font stacks.

### 8 · Wire `CLAUDE.md`

For each `CLAUDE.md` found in the repo (root + any subfolder), add or update a "Design system" reference section pointing at the new files:

```md
## Design system

Canonical spec: `DESIGN.md` (rules) + `DESIGN.html` (rendered showcase). Read `DESIGN.md` before introducing or restyling any UI primitive. Tokens live in <detected-source>; do not hardcode hex / px equivalents in components.
```

If no `CLAUDE.md` exists, create one at the repo root with a minimal stub that includes the section above.

### 9 · Verify

- [ ] `DESIGN.html` opens in a browser with no console errors.
- [ ] Every detected palette stack renders.
- [ ] Detected fonts load (or system fallback shows clearly).
- [ ] Spacing / radius / shadow visuals reflect the actual tokens.
- [ ] At least one button-like primitive renders in the showcase.
- [ ] `DESIGN.md` cites only files that exist (`packages/...`, `tailwind.config.*`, etc.).
- [ ] `prefers-reduced-motion` honored in showcase CSS.
- [ ] Brand name in hero matches what was detected (no "Concorda" or other unrelated brand).

Run a final grep:

```bash
grep -E "(concorda|Concorda|navy.amber|Fraunces)" DESIGN.md DESIGN.html
```

Result must be empty unless the scanned repo is actually Concorda.

## Authoring rules

1. **Mirror, don't moralize.** If the repo uses 12 different blues, document all 12 with a "consolidation suggestion" sidebar — don't unilaterally collapse them.
2. **Cite paths.** Every claim in `DESIGN.md` ("primary is `--primary`") must reference the file it came from (`src/styles/tokens.css:14`). Inline these as parenthetical sources.
3. **No invented tokens.** If the scan finds no shadow scale, write "Shadows: not defined in this repo. Recommend adopting an `--shadow-{sm,md,lg}` scale." Do not invent values.
4. **Brand-agnostic phrasing.** Don't write "the Concorda navy" or "the [X] amber" unless that exact phrase appears in the source. Use the detected token name verbatim.
5. **Polite "Don'ts".** Default to universal don'ts (inline hex, ad-hoc fonts) plus repo-derived ones (e.g. detected radius cap). Avoid moralizing about taste.
6. **One source of truth.** After writing, the agent's next reflex on any UI question in this repo is to read `DESIGN.md` first.

## References bundled with this skill

- `reference/design-md-format.md` — canonical section layout and field schema for `DESIGN.md`.
- `reference/showcase-recipe.md` — recipe for building `DESIGN.html`, including the palette switcher pattern and accessibility baseline.

## Research basis (2026)

- **Google Stitch DESIGN.md** — open-sourced agent-native format: Colors → Typography → Spacing → Components → Elevation, with explicit don'ts last.
- **Token-first documentation** principle: every rule references a token name, never raw values.
- **Single-page pattern portfolio** convention: one self-contained HTML page covering every primitive, used to check rendering across browsers and palette modes.
- **Do/Don't pairs** (Magic Patterns, NN/G): explicit prohibitions cut bad agent generations significantly.

## Anti-patterns

- ❌ Bundling a fixed palette ("navy + amber") into output — this skill is brand-agnostic at input.
- ❌ Omitting the actual class names found in the repo and inventing new ones.
- ❌ Writing `DESIGN.md` longer than what the repo actually has — if there's no FAQ pattern, don't document a `.faq-list` class.
- ❌ Treating `DESIGN.html` as ornament. It must visually validate that what's in `DESIGN.md` actually renders.
- ❌ Replacing an existing, accurate `DESIGN.md` without diffing first. If the repo has one already and it matches reality, refresh sections that drifted instead of rewriting.
