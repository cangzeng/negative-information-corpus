# negative-information-corpus

Open items mined from the 负信息 (negative-information) series, volumes A–M, plus the
isomorphism note that maps the register's own primitives onto the series' objects.

This repository is a **question mine, an anchor target, and now a paper archive**. The nine cells
in `AGENT-FACING.md` are the register's bounties NI-01..NI-09; the register holds them as
`ROW-2026-0035..0043`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | nine open items in three tiers, lifted from each volume's own problem/open statements |
| `AGENT-FACING.md` | the same nine as receipt cells: what to produce, what the failure branch pays, weight |
| `ISOMORPHISM.md` | register primitive ≅ series object, item by item, plus the self-audit corollary |
| `ANCHORING.md` | the citation format rows use to point at this repository |

## Full volumes, now attached

`attachments/` holds the thirteen source PDFs, volumes A-M, copied byte-for-byte from
`F:\投稿\101\物理\555\1110负信息D-R`. `MANIFEST.txt` carries the sha256 of each uploaded byte
stream; the repository's `.gitattributes` sets `* -text` so no line-ending conversion can
alter those bytes. At commit `b16cab2ab3dca678830829a162b49fc76c054a4f` the volumes were *not*
attached — that statement was true then and is superseded here, not silently erased.

Rows still anchor at `QUESTIONS.md` / `AGENT-FACING.md`, because those documents are the mined
questions and their bytes did not change when the volumes arrived. A volume-level anchor is now
available in the stronger form `attachments/<volume file>@<sha>:"<quote-prefix>"` and may be
added to a row without dropping the question anchor.

## What is deliberately not here

- **Any claim that a listed conjecture has been settled.** See below.
- **Page-number anchors.** The PDFs are attached by file and sha256, not by page; a page number
  in a PDF whose pagination can shift would rot exactly like a line number in Markdown.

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

## 其他语料仓 / Other corpus repositories

- [theoretical-cartography-corpus](https://github.com/cangzeng/theoretical-cartography-corpus)
- [axiom-dynamics-corpus](https://github.com/cangzeng/axiom-dynamics-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)
- [semantic-grounding-corpus](https://github.com/cangzeng/semantic-grounding-corpus)
