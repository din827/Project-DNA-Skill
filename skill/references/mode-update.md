# MODE 2 — UPDATE

**Command:** `PROJECTDNA UPDATE`
**Mission:** continuously evolve the PROJECT DNA REPOSITORY as the project grows, without losing any
prior knowledge.

## Process

1. **Read the entire existing repository** so every change is made with full awareness of prior
   decisions, principles, and history.
2. **Analyze all new project information** since the last update. Identify: new decisions · new
   features · architectural changes · data changes · UX improvements · AI enhancements · problems
   discovered · lessons learned.
3. **Update the appropriate DNA documents** — route each insight to its home (see the routing rules
   in `SKILL.md`). Keep documents synchronized with each other.
4. **For every major change, append to both** `07 — Decision Memory.md` (a full decision entry) **and**
   `08 — Evolution Log.md` (previous state → new state, reason, impact, lessons).
5. **Preserve all previous knowledge.** Never delete history. When a decision is superseded, mark the
   old entry `Deprecated` and add the new one with date, reason, new decision, and expected impact —
   both stay visible.
6. **Generate an UPDATE report:** updated documents · new decisions · new risks · new opportunities ·
   recommended future actions.

## Note on cadence
UPDATE is meant to be run regularly — ideally after any meaningful change (new decision, shipped
feature, discovered lesson). The value compounds: a repository updated little-and-often stays
trustworthy; one updated rarely drifts out of sync with reality.
