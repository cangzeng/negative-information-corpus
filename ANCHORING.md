# ANCHORING.md — how a register row points at this repository

Every row citing this corpus uses one form:

```text
negative-information-corpus/<file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Rules:

1. **The sha is a commit, not a branch.** `main` moves; a citation must not. If the file changes
   later, old rows keep their old sha and stay true.
2. **Quote-prefix, not line number.** Line numbers rot on the first edit; a short verbatim prefix
   (ten to twenty characters) survives and is greppable.
3. **Cross-volume references carry the volume letter:** `D:Q1`, `G:Q2`, `J:Q3`, `H:Q4`, `E:Q5`,
   `J:Q6`, `L:Q7`, `I:Q8`, `K:Q9`. The letters are the series' own volume labels, not this
   repository's ordering — a bare `Q1` is ambiguous the moment a second volume contributes one.
4. **Two forms, one direction of strengthening.** While the full volumes are unattached, the
   anchor points at this repository's `QUESTIONS.md` / `AGENT-FACING.md`. When `attachments/`
   arrives, rows may add a second anchor of the form
   `attachments/<volume file>@<sha>:"<quote-prefix>"`. Adding is allowed; replacing the weaker
   anchor with a stronger one is allowed; silently dropping an anchor is not.
5. **A row that cites nothing is not citing this repository.** Empty `source_anchor` is a
   registration defect, not a stylistic choice.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the *question* is filed here. It does not prove the question
is the volume's own open item — that claim rests on the mining pass and on `translation_debt`
inside each row. The constraint-failure corpus can point at a PDF and a page; this corpus cannot
yet, and the difference is recorded rather than smoothed over.
