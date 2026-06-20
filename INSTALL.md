# Install — PROJECT DNA OS skill

This repo is a complete, portable copy of the **project-dna** skill (v4) + its 5 slash-commands.

```
skill/        → installs to ~/.claude/skills/project-dna/
commands/     → installs to ~/.claude/commands/project-dna/
```

After install you get the `/project-dna` skill (READ/UPDATE/APPLY/CHECK/EVOLVE) **plus** five grouped
commands in the `/` menu: `/project-dna:read`, `:update`, `:apply`, `:check`, `:evolve`.

## Option A — ask Claude to do it (easiest)
With this repo cloned/pulled, paste to Claude Code:

> Install the project-dna skill from this repo: copy `skill/` to `~/.claude/skills/project-dna/`
> and `commands/` to `~/.claude/commands/project-dna/` (create the folders if missing, overwrite if
> they exist). Then confirm `/project-dna` and `/project-dna:read` are available.

## Option B — manual copy

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\project-dna","$env:USERPROFILE\.claude\commands\project-dna" | Out-Null
Copy-Item "skill\*"    "$env:USERPROFILE\.claude\skills\project-dna\"   -Recurse -Force
Copy-Item "commands\*" "$env:USERPROFILE\.claude\commands\project-dna\" -Recurse -Force
```

**macOS / Linux (bash):**
```bash
mkdir -p ~/.claude/skills/project-dna ~/.claude/commands/project-dna
cp -r skill/.    ~/.claude/skills/project-dna/
cp -r commands/. ~/.claude/commands/project-dna/
```

## Verify
Type `/` in Claude Code — you should see `/project-dna` and
`/project-dna:read|update|apply|check|evolve`. A fresh Claude Code session may be needed for new
skills/commands to register.

## Notes
- The skill is **global** — once installed it works in every project, not tied to any repo.
- The **GLOBAL DNA INTELLIGENCE** repository (written during `EVOLVE`) lives at
  `~/.claude/GLOBAL_DNA_INTELLIGENCE/`, outside any project repo. Each machine builds its own; sync it
  separately if you want shared cross-machine wisdom.
