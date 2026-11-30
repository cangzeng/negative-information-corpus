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
4. **Two forms, one direction of strengthening.** The question anchor points at
   `QUESTIONS.md` / `AGENT-FACING.md`. Since the volumes arrived in `attachments/`, a row may
   add a second, volume-level anchor of the form
   `attachments/<volume file>@<sha>:"<quote-prefix>"`, with the volume letter preserved.
   Adding is allowed; replacing the weaker anchor with a stronger one is allowed; silently
   dropping an anchor is not. `MANIFEST.txt` binds each attached file to its sha256.
5. **A row that cites nothing is not citing this repository.** Empty `source_anchor` is a
   registration defect, not a stylistic choice.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the *question* is filed here. It does not prove the question
is the volume's own open item — that claim rests on the mining pass and on `translation_debt`
inside each row. This corpus can now point at the exact PDF by sha256, but not at a page: the
quote-prefix is the locator. The difference is recorded rather than smoothed over.
