# jpozarycki/skills

Agent skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). One folder per skill, each with a `SKILL.md` that the agent loads on demand.

Pattern follows the public Anthropic / Matt-Pocock skill-repo convention so the skills work in any environment that supports the standard `~/.claude/skills/` directory.

---

## Skills in this repo

### [`to-design`](./to-design) · reverse-engineer a frontend repo into a `DESIGN.md` + `DESIGN.html`

Scans whatever a frontend repo already uses for styling — Tailwind config, CSS custom properties, `@theme` blocks, design-token JSON, CSS-in-JS themes, font imports — and produces two canonical artifacts at the repo root:

- **`DESIGN.md`** — agent-native design-system spec in the Google Stitch / 2026 format (Principles → Color tokens → Typography → Layout → Components → Don'ts → Workflow).
- **`DESIGN.html`** — self-contained visual showcase mirroring `DESIGN.md`, with a live palette switcher when multiple palettes are detected.

Brand-agnostic at input: no fonts, palettes, or component classes are baked in. The brand is *inferred at output* from `package.json`, manifest, README, and logo files.

**Triggers** — `/to-design`, "document the design system", "create DESIGN.md", "reverse-engineer the styling", "audit design tokens", "bootstrap design docs", or starting a fresh frontend repo (Angular, Next, Astro, Vite, Remix, Nuxt, SvelteKit, SolidStart, Qwik, Vue, React).

Bundled references:
- `to-design/reference/design-md-format.md` — canonical Stitch-format section schema.
- `to-design/reference/showcase-recipe.md` — token-driven HTML skeleton + accessibility baseline.

---

## Install

### Option A — symlink the whole repo (recommended)

Clone once, symlink each skill folder into `~/.claude/skills/`. Pulling new commits picks up updates automatically.

```bash
git clone https://github.com/jpozarycki/skills.git ~/IdeaProjects/skills
mkdir -p ~/.claude/skills
for d in ~/IdeaProjects/skills/*/; do
  name=$(basename "$d")
  [ "$name" = "node_modules" ] && continue
  ln -sfn "$d" ~/.claude/skills/"$name"
done
```

Verify Claude Code picks them up:

```bash
ls -la ~/.claude/skills/ | grep "^l"
```

### Option B — copy a single skill

```bash
mkdir -p ~/.claude/skills
cp -R ~/IdeaProjects/skills/to-design ~/.claude/skills/
```

No restart needed — Claude Code re-scans the directory on the next message.

### Option C — one-liner (curl)

```bash
mkdir -p ~/.claude/skills && \
  curl -fsSL https://github.com/jpozarycki/skills/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C ~/.claude/skills \
    --exclude='LICENSE' --exclude='README.md' --exclude='.gitignore'
```

---

## Verify a skill is loaded

After install, start a Claude Code session in any directory and run:

```
/to-design
```

If the skill is registered, Claude announces "Using to-design to …" and follows the workflow. If nothing happens, check `~/.claude/skills/to-design/SKILL.md` exists and starts with valid frontmatter (`name:`, `description:`).

---

## Writing a new skill in this repo

1. `mkdir <skill-name>/` at the repo root.
2. Add `SKILL.md` with frontmatter:
   ```md
   ---
   name: skill-name
   description: One sentence what it does. Use when [specific triggers].
   ---
   ```
3. Body: quick start → workflow → references. Keep deterministic checklists; offload deep reference into `<skill-name>/reference/*.md`.
4. The description is the only thing the agent sees when deciding to load the skill — make triggers explicit.
5. Test by symlinking into `~/.claude/skills/` and invoking the skill in a real repo.

See the [Anthropic skill docs](https://docs.anthropic.com/en/docs/claude-code/skills) and Matt Pocock's `write-a-skill` for the format spec.

---

## License

[Apache 2.0](./LICENSE) — fork, adapt, ship. Attribution appreciated, not required.

## Contributing

Issues and PRs welcome at [github.com/jpozarycki/skills](https://github.com/jpozarycki/skills). Skills must be brand-agnostic, idempotent, and verifiable; bundle only references the agent needs to do the job.