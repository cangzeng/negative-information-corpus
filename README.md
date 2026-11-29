# negative-information-corpus

Open items mined from the 负信息 (negative-information) series, volumes A–M, plus the
isomorphism note that maps the register's own primitives onto the series' objects.

This repository is a **question mine and an anchor target**, not a paper archive. The nine cells
in `AGENT-FACING.md` are the register's bounties NI-01..NI-09; the register holds them as
`ROW-2026-0035..0043`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | nine open items in three tiers, lifted from each volume's own problem/open statements |
| `AGENT-FACING.md` | the same nine as receipt cells: what to produce, what the failure branch pays, weight |
| `ISOMORPHISM.md` | register primitive ≅ series object, item by item, plus the self-audit corollary |
| `ANCHORING.md` | the citation format rows use to point at this repository |

## What is deliberately not here

- **The full volumes.** They are not attached to this repository yet. Rows therefore anchor at
  *this repository's documents* by commit sha, not at volume page numbers. When the full text
  arrives it goes into `attachments/` with a `MANIFEST.txt` of sha256 digests, and the anchors
  gain a second, stronger form. Until then the anchor is weaker than the constraint-failure
  corpus's, and that is stated rather than papered over.
- **Any claim that a listed conjecture has been settled.** See below.

## The series' own honesty, preserved

Volumes G and H deliver **diagnostic semantics, not proofs**. A bounty here buys the computation
and the bookkeeping verification; it never buys a claim to have settled Goldbach or RH. NI-02's
rows each print the disclaimer; a zero row is a receipt row, a nonzero class is a finding, and
neither is a theorem about primes.

NI-08 is the strongest bounty shape this register has: three conditional observational
predictions registered with observational falsifiers, where the refuter is nature. That is also
why it is TIER-3 — nothing about it is computable on demand.

## The self-audit corollary, and why it is not a row

`ISOMORPHISM.md` ends with a corollary: run the obstacle-cohomology diagnostics on the ledger's
own refusal data (rejected PRs, refuted rows, escalations) and see whether H¹ vanishes. A nonzero
class would mean the register carries an unregistered ghost boundary of its own.

It is **not** registered as a tenth cell. The refusals it would diagnose barely exist yet — one
duel pair, a handful of escalations, zero refuted rows. A diagnostic with no data produces a
zero that means nothing, and a zero that means nothing is worse than no reading, because it will
be quoted. The trigger is stated instead: this becomes a cell when the register holds at least
one refuted row *and* enough escalations to form a cover — then the run is a computation with a
fixture, not a ritual.

## Citation

See `ANCHORING.md`. Short form:

```text
negative-information-corpus/QUESTIONS.md@<40-hex-commit-sha>:"Q1"
```

Cross-volume references must carry the volume letter: `D:Q1`, `G:Q2`, `L:Q7`.
