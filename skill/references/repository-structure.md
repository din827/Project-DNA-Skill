# PROJECT DNA REPOSITORY — structure

The repository is the single source of truth for all transferable knowledge. It contains the nine
documents below. When scaffolding a new repository, create each file with its purpose at the top, the
required section headings, and a `Status: scaffolded — needs input` marker. Populate only from
evidence; record unknowns in a `Missing Information / Future Research` section rather than guessing.

Suggested location: a `PROJECT_DNA/` folder at the project root (or wherever the user keeps project
memory). Keep the numeric prefixes — they define reading order and intent.

---

## 00 — Universal Operating System.md
**Purpose:** the highest-level document describing how the project *thinks*. It should answer: "How
would we recreate this level of excellence in any future project?"
Contains: core philosophy · strategic vision · non-negotiable principles · long-term objectives ·
product values · system-wide rules · development philosophy.

## 01 — Product DNA.md
**Purpose:** the product's identity and strategic direction.
Contains: product vision · mission · target users · user value · core problems solved · product
philosophy · success measurements · product principles · decision-making hierarchy · trade-off rules.

## 02 — System Architecture DNA.md
**Purpose:** the engineering thinking behind the system.
Contains: system layers · module separation · component boundaries · scalability strategy ·
performance principles · security principles · integration strategy · external dependencies · future
expansion guidelines.

## 03 — Feature Development DNA.md
**Purpose:** how ideas become production-ready features.
Contains: problem identification · user-needs analysis · requirement definition · user-journey
planning · workflow design · data requirements · UI planning · AI opportunities · validation process
· Definition of Done · quality checklist.

## 04 — Data Architecture DNA.md
**Purpose:** the philosophy and rules governing all project data.
Contains: entity design principles · entity lifecycle · relationships · data ownership · validation
rules · integrity principles · naming conventions · required vs optional fields · history/audit
tracking · permission rules · privacy & security · data scalability strategy · future expansion rules.

## 05 — UX UI DNA.md
**Purpose:** the user-experience philosophy.
Contains: user personas · user goals · user journeys · interface philosophy · screen-design standards
· navigation principles · workflow optimization · minimum steps to complete tasks · error prevention
· feedback/notification strategy · accessibility standards · mobile & desktop principles · learning
curve considerations.

## 06 — AI Intelligence DNA.md
**Purpose:** how AI is integrated into the product.
Contains: AI vision · assistant roles · automation opportunities · predictive capabilities ·
recommendation engines · decision-support systems · AI limitations · human-approval boundaries ·
confidence & verification rules · data required for AI improvement · future AI opportunities.

## 07 — Decision Memory.md
**Purpose:** permanent memory of important decisions. Append one entry per major decision; never
overwrite. When a decision changes, mark the old entry `Deprecated` and add a new one.
Each entry contains:
- **Decision ID** — unique identifier (e.g. `D-001`)
- **Decision Title** — short description
- **Context** — the problem/situation
- **Alternatives Considered** — other options weighed
- **Reasoning** — why this option won
- **Decision** — the chosen direction
- **Expected Benefits** — short- and long-term
- **Risks** — possible downsides
- **Status** — Active / Deprecated / Under Review
- **Date** — when decided
- **Related Components** — parts of the system affected

## 08 — Evolution Log.md
**Purpose:** the historical evolution of the project.
Each significant change contains: Change ID · Date · Previous state · New state · Reason for change ·
Impact on existing systems · Lessons learned · Future recommendations.

---

## Integrity checklist (run before & after every operation)
- ✓ All nine documents exist
- ✓ Documents are synchronized with each other
- ✓ No critical information silently missing (gaps recorded in `Missing Information / Future Research`)
- ✓ Decisions are cross-linked to the documents they affect
- ✓ Historical changes preserved (nothing deleted)
- ✓ Contradictions identified and flagged
