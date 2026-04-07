# devcontext

One source of truth for AI coding rules and design specs across every editor and team.

Write your rules once in `.devcontext/`, then sync to:
- **Cursor** → `.cursorrules`
- **Claude Code** → `CLAUDE.md`
- **Windsurf** → `.windsurfrules`
- **GitHub Copilot** → `.github/copilot-instructions.md`
- **Design tokens** → `design-tokens.json`
- **Team summary** → `DEVCONTEXT.md`

## Quick start

```bash
# Scaffold .devcontext/ with starter files
devcontext init

# Edit the files, then sync all outputs
devcontext sync

# Watch for changes and auto-sync
devcontext watch
```

## Source format

Each section is a Markdown file in `.devcontext/`. Filenames starting with numbers control sort order.

```
.devcontext/
  config.yaml          ← global settings (optional)
  01-identity.md
  02-style.md
  03-patterns.md
  04-testing.md
  05-avoid.md
  design/
    tokens.md          ← compiled to design-tokens.json
    components.md
```

**Section file** (Markdown + frontmatter):

```markdown
---
title: Code Style
targets: [cursor, claude, windsurf, copilot]
---

- Use TypeScript strict mode
- Prefer named exports
```

**`config.yaml`** (optional):

```yaml
name: "My Project"
defaultTargets: [cursor, claude, windsurf, copilot]
```

### Frontmatter fields

| Field | Description | Default |
|---|---|---|
| `title` | Display name in output | Derived from filename |
| `targets` | Which outputs include this section | `defaultTargets` from config |
| `order` | Explicit sort position | Numeric filename prefix |

### Output targets

| Target | Output file |
|---|---|
| `cursor` | `.cursorrules` |
| `claude` | `CLAUDE.md` |
| `windsurf` | `.windsurfrules` |
| `copilot` | `.github/copilot-instructions.md` |
| `tokens` | `design-tokens.json` |
| `summary` | `DEVCONTEXT.md` |

## CLI reference

```bash
devcontext init                        # scaffold .devcontext/
devcontext sync                        # build all outputs
devcontext sync --only cursor,claude   # specific targets only
devcontext sync --dry-run              # preview without writing
devcontext watch                       # watch and auto-sync
devcontext check                       # validate source files
```

## Team workflow

One developer sets up `.devcontext/` and commits it to the repo. Everyone else gets the rules automatically.

**New team member:**
```bash
git clone <repo>
npm install        # runs devcontext sync automatically via prepare script
```

**Staying in sync while developing:**
```bash
devcontext watch   # re-syncs whenever any .devcontext/ file changes
```

**Git hook (alternative to watch):**

Add to `.husky/pre-commit` or `.git/hooks/pre-commit`:

```bash
#!/bin/sh
npx devcontext sync
git add .cursorrules CLAUDE.md .windsurfrules .github/copilot-instructions.md design-tokens.json DEVCONTEXT.md
```

## Design tokens

Sections with `targets: [tokens]` are compiled to `design-tokens.json`. Write token values as `- key: value` lines:

```markdown
---
title: Design Tokens
targets: [tokens, summary]
---

- color-primary: #005FFF
- color-background: #FFFFFF
- spacing-unit: 8px
```

Output:

```json
{
  "_generated": "2026-04-06",
  "color-primary": "#005FFF",
  "color-background": "#FFFFFF",
  "spacing-unit": "8px"
}
```

## Backward compatibility

Projects using the old single-file `devcontext.yaml` format continue to work. `devcontext sync` and `devcontext check` detect which format is present automatically.

## Zero dependencies

Pure Node.js, no `npm install` required for the tool itself. Works with Node 18+.
