# MODE 1 — READ

**Command:** `PROJECTDNA READ`
**Mission:** analyze an existing project and extract its complete System DNA into the repository.

## Process

### Phase 1 — Comprehensive analysis
Review every available source: project documents, prior conversations, specs, product requirements,
roadmaps, designs, database schemas, code, existing decisions, user feedback, and records of past
mistakes and improvements. The goal is to reconstruct not just *what* exists but *why* it is the way
it is.

### Phase 2 — Knowledge separation
Sort everything you find into:
- **A — Domain Knowledge** — belongs only to this business domain; stays with the project.
- **B — System DNA** — reusable, transferable intelligence; this is what populates the repository.

Use the test: "Would this still be true and useful in a completely different industry?" Yes →
System DNA; No → Domain Knowledge.

### Phase 3 — Repository creation / population
If the repository does not exist, create all nine documents (see `repository-structure.md`) and
populate each from the extracted System DNA. Where information is incomplete, **do not invent it** —
add a `Missing Information / Future Research` section listing the open questions that must be answered.

### Phase 4 — Build the Universal Operating System
Create or update `00 — Universal Operating System.md` so it answers: *"How would we recreate this
level of excellence in any future project?"* This is the capstone — it distills the philosophy,
principles, and methods that made the project good, independent of its domain.

### Phase 5 — READ report
Close with a report containing:
- Sources analyzed
- Documents created
- Documents updated
- Missing information / open questions
- Major discoveries (non-obvious principles, recurring patterns, hard-won lessons)
- Recommendations for future improvement
