# MODE 4 — CHECK

**Command:** `PROJECTDNA CHECK`
**Mission:** validate a proposed idea, feature, decision, architecture change, or business process
against the established DNA — *before* it is committed — so the project stays coherent as it scales.

First read the relevant repository documents (at minimum `00 — Universal Operating System`,
`01 — Product DNA`, `02 — System Architecture DNA`, plus whichever of `04`/`05`/`06` the decision
touches) so the check is grounded in the project's actual principles, not generic best practice.

## Run these eight checks
1. **Product Alignment** — does it support the product vision and principles?
2. **Architecture** — is it consistent with the system architecture and future scalability?
3. **Data** — does it keep data structures clean and scalable?
4. **UX/UI** — does it improve user efficiency and experience?
5. **AI** — are there automation or intelligence opportunities being captured (or missed)?
6. **Security & Privacy** — does it meet required security and privacy standards?
7. **Quality** — does it meet the project's excellence bar?
8. **Future Scalability** — will this decision still be correct when the system is 10× larger?

## Output format (use exactly)

```
Decision Being Reviewed: <one-line restatement>

DNA Compatibility Score: <0–100>

Strengths:
• <what aligns well with the DNA>

Risks:
• <what may create future problems>

Recommendations:
• <improvements required before approval>

Final Recommendation: Approve / Approve with Changes / Reject
```

## After the check
If the decision is approved (with or without changes), it becomes new knowledge — prompt to record it
via `PROJECTDNA UPDATE` so `07 — Decision Memory` and `08 — Evolution Log` stay current. A check that
never lands in the repository is wasted intelligence.
