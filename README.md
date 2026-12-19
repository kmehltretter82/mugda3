# Mugda3

**Agent-first dependent type theory and proof assistant for verified programs.**

> **Status:** charter phase (P0), started 2026-12-19. There is no code yet. See
> [PLAN.md](PLAN.md) for the design decisions, phases and exit criteria.

## What it aims to provide

- **Automatic termination and productivity.** Sized types with size inference
  and size-change search, plus coinductive types defined by observations, so
  users write no termination measures for common recursion patterns.
- **A small, published kernel checked twice.** A reference checker in Lean 4
  with a soundness proof, and an independent second checker in Rust. A release
  requires both to agree on every exported proof.
- **Classical axioms that are provably safe.** An observational type theory
  with an impredicative, proof-irrelevant sort of propositions, which has a
  standard set-theoretic model. Classical axioms are opt-in and tracked.
- **Caches that cannot go stale.** Every cached result is keyed by the content
  of everything it depends on.
- **Resource bounds without escape clauses.** Cost contracts carried through
  extraction, and a WebAssembly backend run with a stack size derived from a
  proved bound.
- **Built for AI agents.** Tactics are terms with no hidden goal state,
  definitions are opaque by default, and the tool offers an MCP server,
  immutable snapshots for parallel search, locked theorem statements, and
  contract mutation tests.

## Relation to Mugda and Mugda2

Mugda3 is a new system. It shares no code with
[Mugda](https://github.com/kmehltretter82/mugda), a 2007 dependently typed
language with sized types and size-change termination, or with
[Mugda2](https://github.com/kmehltretter82/mugda2), its Lean 4 successor. It
carries over their lessons and their known soundness exploits as regression
tests.

## License

Mugda3 is released under the [Apache License 2.0](LICENSE), copyright © 2026 Karl Mehltretter.
