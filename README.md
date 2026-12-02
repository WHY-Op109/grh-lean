# GRH for Dirichlet L-functions, in Lean 4

Research artifact. Not maintained and not accepting contributions.

A Lean 4 proof of the Riemann Hypothesis and of the Generalized Riemann
Hypothesis for Dirichlet L-functions, built on Mathlib and using only the
axioms `propext`, `Classical.choice` and `Quot.sound`.

The proof is based on Levent Alpöge's, with Claude (https://alpo.ge/remark.pdf).
This repository is a shorter version, produced in collaboration with my
colleagues at Anthropic, and Claude.

## Two editions

- `grh/`: readable edition, about 300,000 lines. Start at `grh/GUIDE.md`.
- `grh-compact/`: the same five theorems, about 76,000 lines.

Each folder is its own Lake project with its own README.

## Build

Needs Lean v4.35.0 and Mathlib at commit 56a00585. In either folder:

    lake exe cache get
    lake build
    lake env lean scripts/PrintAxioms.lean

A build takes one to two hours on 12 cores with 24 GB of memory (about
85 minutes more if the Mathlib cache is missing).

## Dependency graph and API documentation

GitHub Actions builds `grh/` and publishes the readable edition’s API docs,
dependency graph, and declaration metrics on pushes to `main` and manual runs
from `main`. The explorer links declarations to their API documentation.

The workspace atlas is a star map of every declaration GRH has or needs: about
125,000 stars across GRH, Mathlib, Lean core and the other Lake packages. The
project declarations that `riemannHypothesis` uses form a river that flows to
it. Their order, colours and brightness come from Lean's dependencies alone.
Select a star to see what it uses and what uses it, across packages.

- [Interactive dependency graph](https://why-op109.github.io/grh-lean/)
- [Workspace atlas](https://why-op109.github.io/grh-lean/workspace/)
- [API documentation](https://why-op109.github.io/grh-lean/docs/)
- [Graph data with declaration metrics](https://why-op109.github.io/grh-lean/grh.json)
- [Workspace graph data](https://why-op109.github.io/grh-lean/workspace/grh-workspace.json.gz)

## Status

The proof has passed machine checks only, listed in each folder's README.
No mathematician has read it through, and no paper comes with it.

## License

Apache 2.0, Copyright 2026 Anthropic, PBC. See `LICENSE`, and `NOTICE` and
`ATTRIBUTION.md` in each folder.
