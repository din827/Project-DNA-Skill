# PROJECT DNA OS — a Claude Code skill

**Turn project *experience* into reusable, transferable knowledge — and learn across projects to build
wisdom for the next one.**

PROJECT DNA OS is a global Claude Code skill (v4). It doesn't just record *what* a project contains —
it captures **why** decisions were made, **which** principles produced quality, and **which lessons
generalize** beyond a single product. Then it lets you transfer that intelligence into new projects.

---

## The core idea: three levels of knowledge

Keeping these separated is the whole discipline — mix them and you get useless trivia, un-transferable
domain notes, or false universals.

| Level | What it is | Where it lives |
|-------|------------|----------------|
| **L1 — Domain Knowledge** | Industry-specific facts of one project (inventory products, clinic patients…) | that project's Domain Repository — never transferred unless asked |
| **L2 — PROJECT DNA** | One product's *reusable* intelligence: philosophy, architecture principles, methodology, data standards, UX, AI strategy, lessons | that project's `PROJECT_DNA/` |
| **L3 — GLOBAL DNA INTELLIGENCE** | *Universal* wisdom distilled from **many** projects: proven patterns, anti-patterns, cross-project principles | `~/.claude/GLOBAL_DNA_INTELLIGENCE/` (org-wide, outside any project) |

Classification test for any new insight: *"Would this still be true in a completely different
industry?"* No → L1. Tied to this product → L2. True across multiple products → L3.

---

## The five modes

| Mode | Command | Use it to… |
|------|---------|------------|
| **READ** | `/project-dna:read` | Extract a project's PROJECT DNA (L2) into a `PROJECT_DNA/` repository (first time) |
| **UPDATE** | `/project-dna:update` | Fold new decisions / features / lessons into the repository (ongoing) |
| **APPLY** | `/project-dna:apply` | Start a *new* project combining Global wisdom → reference DNA → new-domain needs |
| **CHECK** | `/project-dna:check` | Validate a proposed decision against the DNA → score 0–100 + Approve/Reject |
| **EVOLVE** | `/project-dna:evolve` | Distill universal wisdom across many projects into GLOBAL DNA INTELLIGENCE |

You can also invoke the skill directly with `/project-dna <MODE>` or just describe the intent in your
own words ("write down why we built it this way so a new project can reuse it") — it self-selects.

Natural lifecycle: **READ** once → **UPDATE** as you go → **CHECK** before big decisions →
**APPLY** for a new project → **EVOLVE** once you have 2+ projects.

---

## What's in this repo

```
.
├── skill/        ← the skill — installs to ~/.claude/skills/project-dna/
│   ├── SKILL.md
│   └── references/   (repository-structure, global-repository-structure, mode-read/update/apply/check/evolve)
├── commands/     ← 5 slash-commands — install to ~/.claude/commands/project-dna/
├── INSTALL.md    ← detailed install (ask-Claude + manual, Windows/macOS/Linux)
└── README.md     ← this file
```

---

## Install

**Quickest — ask Claude Code** (with this repo cloned/pulled):

> Install the project-dna skill from this repo: copy `skill/` to `~/.claude/skills/project-dna/`
> and `commands/` to `~/.claude/commands/project-dna/` (create folders if missing, overwrite if they
> exist). Then confirm `/project-dna` and `/project-dna:read` are available.

**Manual** — see [INSTALL.md](INSTALL.md) for copy commands on Windows / macOS / Linux.

After install, type `/` in Claude Code: you'll see `/project-dna` plus
`/project-dna:read | update | apply | check | evolve`. (A fresh session may be needed to register them.)

---

## Design principles the skill follows

- **Never invent facts** — missing info becomes a documented `Missing Information / Future Research` gap.
- **Preserve history** — decisions are layered, never erased; a changed one is marked `Deprecated` with a reason.
- **Sources for universals** — every L3 (global) insight keeps its source projects + a confidence level.
- **Route knowledge correctly** — each insight lands in the right document for its level and topic.

> Built with Claude Code. The skill is general-purpose and works on any project, in any industry.
