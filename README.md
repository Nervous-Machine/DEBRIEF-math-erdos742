# DEBRIEF-math-erdos742

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #742 (the Murty–Simon conjecture on diameter-2-critical graphs)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let G be a graph on n vertices with diameter 2 such that deleting any edge increases the diameter. Does G have at most the whole part of n squared over 4 edges? The balanced complete bipartite graph reaches that number. Fan checked n up to 24 and n = 26, and Füredi the case of n sufficiently large.

Source: https://www.erdosproblems.com/742 (posed: Murty and Simon, and independently Ore and Plesník (1970s); listed by Erdős).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/742.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `17c8f6e8994ecd4c7b19c584b840ee570dd37ace`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**Sanjana Das and Jacob Fox**, using none stated in the sources this register read, submitted 2026-10 at https://arxiv.org/abs/2610.39032.

The paper claims the edge bound for every n, closing the range between the small cases checked by Fan and the large n covered by Füredi. This register has read the paper's title and its citation in formal-conjectures, not the paper; the method is not summarised here. A Lean development of the statement is registered as PALOMAR-2026-11-01-000011 and linked from formal-conjectures. This register could not reach the registry to record who wrote it or its commit.

Artifacts, pinned:

- an arXiv preprint: arXiv:2610.39032 "A proof of the Murty-Simon conjecture on diameter-2-critical graphs" (published 2026-10, last revised not read)
- a Lean development: https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-01-000011

Status on the problem page as of 2026-12-28: listed as decidable, with a Lean formalisation recorded; two proof claims counted; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos742.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
