# Agent-native `DESIGN.md` — canonical format

Reference for the `/to-design` skill. Mirrors the Google Stitch / 2026 industry convention for AI-readable design specs.

## Hard rules

- Markdown only. No HTML inside `DESIGN.md` (the visual companion is `DESIGN.html`).
- Sections appear in the order below. Do not add, remove, or re-order top-level sections.
- Every section begins with a one-sentence summary of what it documents.
- Every token reference uses backticks: `` `--bg` ``, `` `text-fg` ``, `` `theme.colors.primary` ``.
- Cite source files inline in parentheses: `(src/styles/tokens.css:14)`.
- Lead with the rule, then the *why*, then the *how to apply* (for principles and don'ts).
- Headers and bullets parse more reliably than dense paragraphs — keep prose tight.

## Section schema

```
# <Brand> — Design System (DESIGN.md)

> One-paragraph orientation. State the source of truth, the visual companion (`DESIGN.html`),
> and how to resolve disagreements (this file wins).

---

## 1. Product & Principles
- **Product.** 2–4 sentences. What the product is and what surfaces it has (marketing, app, blog, …).
- **Tone.** 1 sentence describing voice and visual register.
- **Principles.** 3–7 numbered, rigid statements. Each principle is a rule, not aesthetic.
  Example: "Tokens, not values — reference custom properties, never inline hex."

## 2. Color Tokens

### Token roles
A 2-column table: token → role / common use. Every palette must expose every role.

| Token       | Role                       | Common use            |
|-------------|----------------------------|-----------------------|
| `--bg`      | Page background            | body, full-width sec  |
| `--fg`      | Primary text + ink lines   | body copy, h1–h3      |
| ...         | ...                        | ...                   |

### Palette stacks
One sub-section per palette. State the default explicitly. Use a fenced code block per palette:

```
--bg:        <value>
--fg:        <value>
...
```

If light + dark sets exist, document both. If a palette switcher exists, document the
selector pattern (e.g. `data-palette="navy-amber"`, `.dark`, `[data-theme="forest"]`).

### Semantic colors (if defined)
Success / warning / error / info — token, value, role.

## 3. Typography

### Families
One per row: token, font stack, purpose.

### Scale
Markdown table with columns: Style · Token · Family · Size · Line · Tracking · Class.
Capture clamp() expressions verbatim.

### Color mapping
Bullet list: which `--fg-*` token applies to which type style.

## 4. Layout, Spacing, Radii, Shadows

### Container
Code block with `--max`, `--gutter`, container utility.

### Spacing scale
List of literal pixel anchors or token names — exactly what the repo uses.

### Radii
Table: token → value → use. State the maximum explicitly so agents refuse larger.

### Shadows / elevation
Code block of every shadow definition. State which surfaces are allowed to carry shadow.

## 5. Motion
- Easings (token + cubic-bezier).
- Default durations (per interaction category).
- Reduced-motion baseline (`@media (prefers-reduced-motion: reduce)`).

## 6. Components

One sub-section per primitive found in the repo. Use the *actual* class names. Format:

```
### 6.X <Name> (`.actual-class-name`)

```
<minimal CSS snippet showing the base form>
```

| Variant | Background | Text | Border | Notes |
|---------|------------|------|--------|-------|
| `.variant` | … | … | … | hover behavior |

Hover/focus/active/disabled rules in plain language.
```

Required primitives if found: button, input field, card, navigation, section frame.
Document only what exists.

## 7. Accessibility

- Contrast pairs known to pass on each palette (cite the test).
- Focus visible rule (the literal CSS).
- Hit-target minima.
- Motion reduced-motion behavior.
- Language attribute convention.

## 8. Cross-repo enforcement / Repo enforcement

If monorepo:
- Table of surfaces → stack → token-import entry-point.
- Numbered rules about who owns tokens, import order, package boundaries.

If single repo:
- Import order rule.
- "Tokens live in <path>; do not edit from app code" rule.
- Component-style budget if any.

## 9. Don'ts

Bullet list of prohibitions. Each item starts with `❌`. Mix:
- Universal don'ts (no inline hex, no off-system fonts, no `border-radius` > detected max,
  no gradients unless documented, no parallax, no scroll-jacking, no skeuomorphism).
- Repo-derived don'ts (no SSR if app is CSR-only, no hardcoded brand strings, etc.).

Place this section second-to-last — last position visually anchors agents' refusal logic
(per the Stitch convention: "explicit don'ts cut bad generations dramatically").

## 10. Workflow for adding a component

Numbered list, 4–6 steps:
1. Search `DESIGN.html` for the closest existing primitive.
2. If it exists, reuse the documented class structure — do not duplicate locally.
3. If it doesn't, add spec to `DESIGN.md §6`, ship the CSS in <token source>, mirror new
   tokens in <theme location>, then build the consumer.
4. Verify on every palette stack before merging.
5. Re-run `DESIGN.html` visually — the showcase must include the new primitive so future
   agents discover it.
```

## Field rules

- **Token names** are quoted with backticks. Never paste a raw hex outside §2 palette code blocks.
- **Sources** are cited as relative paths from repo root with line numbers when the token sits at a stable line.
- **Lengths**: §1 ≤ 40 lines; §2 grows with palette count; §6 grows with primitive count. Aim for total document length proportional to actual system complexity. A repo with 8 tokens should not produce 600 lines of `DESIGN.md`.
- **No screenshots**. The companion HTML is the visual reference; markdown stays text-only.
- **No marketing prose**. This file is read by AI agents to generate code, not by humans evaluating the brand.

## How agents should use the output

1. On any UI request in this repo, **read `DESIGN.md` first** (load via Read, not WebFetch).
2. Build with the documented class names + tokens.
3. If the request requires something not in §6, propose extending §6 *before* writing code.
4. Refuse anything in §9 unless the user provides a written waiver.
