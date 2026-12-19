# Mugda3 plan

Status: **P0 (charter)**, 2026-12-19. Durations are planning estimates for one
researcher working with coding agents, not commitments. Nothing in this file is
implemented or proved yet.

## 1. Goal

Mugda3 is a new, agent-first dependent type theory and proof assistant for
verified programs. It is independent of [Mugda2](https://github.com/kmehltretter82/mugda2):
it shares no code and only carries over lessons and adversarial test cases.

It competes with Anthropic's AnTT, the proof assistant inside the
[Rattle research preview](https://github.com/anthropics/rattle), on five points
that AnTT does not address, while adopting what AnTT does well:

| Mugda3 | AnTT (per its README, skill file and threat model, 2026-12-19) |
|---|---|
| Automatic termination and productivity: sized types, size inference, coinduction | "Structural recursion only: add fuel, or `WellFounded.fix`"; `termination_by` is refused; sized types and coinduction not mentioned |
| A small published kernel; two independent checkers must agree before release | `antt check` trusts an unverified fast kernel that "no person has read … line by line"; the Aeneas-verified slow kernel's proof is unpublished and does not cover surrounding code |
| A theory with a known classical model, so LEM and choice are provably safe | Consistency with LEM and choice is "expected" but "has not been proven" |
| Caches that cannot go stale: results keyed by the content of everything they depend on | Has "accepted false statements because of stale files"; the fix is deleting all caches after a library change |
| Resource bounds without an escape clause | The backend theorem "allows a stack overflow at any call" |

Mugda3 does not compete on breadth at the start: no Rust surface syntax, no x86
backend, and no Mathlib-sized library from day one.

The strongest long-term competitor is Lean 4 with its ecosystem (Aeneas,
Mathlib, agent tooling), alongside Verus and Dafny. A separate system is only
justified where these features need kernel changes. Phase P3 has a go/no-go
gate for that reason.

## 2. Foundational decisions

Mugda2 left its equality and recursion foundations open pending experiments,
and its core stalled. Mugda3 fixes them now, each with a written fallback.
Each becomes an architecture decision record in P0.

### D1 — Core theory

- Dependent functions and pairs, inductive families, non-cumulative predicative
  universes.
- An impredicative, definitionally proof-irrelevant sort of propositions.
- Observational equality, giving function and propositional extensionality,
  quotients, and UIP with decidable conversion: Pujet–Tabareau,
  *Impredicative Observational Equality* (POPL 2023); Pujet–Leray–Tabareau,
  *Observational Equality Meets CIC* (TOPLAS 2025).
- No univalence. The standard set-theoretic model justifies classical axioms
  as opt-in, tracked axioms. Staying close to Lean's logic keeps a later Lean
  import bridge realistic.

**Fallback:** minimal intensional identity plus explicit setoids, if the
observational rules interact badly with sizes (see D2).

### D2 — Recursion and corecursion

- The kernel has a native sized fixpoint rule and sized coinductive types
  defined by observations (copatterns). Conversion computes finite observations
  only.
- The elaborator infers sizes, using size-change analysis to find them. The
  kernel checks only explicit size constraints in a decidable fragment.
- No largest size that is smaller than itself: Agda's ∞ < ∞ is inconsistent.
  Parametric quantification over large sizes (van den Berg–Laarakker–Otten,
  FSCD 2026) is a later extension, not part of the first kernel.
- References: Abel–Pientka (JFP 2016), Abel–Vezzosi–Winterhalter (ICFP 2017),
  Cockx–Abel (ICFP 2018).

**Fallback:** elaborate recursion into accessibility proofs that still compute
(*Definitional Proof Irrelevance Made Accessible*, LICS 2026), keeping the kernel
standard.

### D3 — Implementation and checking

- Reference kernel, elaborator and metatheory in Lean 4, with a soundness proof
  of the checker against the declarative typing rules.
- A second checker in Rust, written from the written specification only by a
  separate agent.
- Interactive checking uses one checker; **a release requires both to agree on
  every exported proof**.
- A canonical proof-export format, so third parties can write further checkers.
- Arbitrary-precision integers only in the kernel; nothing can wrap.

### D4 — Caching

Every cached result is keyed by the hashes of the term, its dependencies, the
active axioms, the unfolding sets, the kernel version and the budget policy. A
cache can then never answer for different inputs. CI always also runs a
no-cache check.

### D5 — Execution

1. An interpreter.
2. Extraction to an intermediate language with separate theorems that behaviour
   and cost are preserved.
3. A WebAssembly backend, run with a stack size derived from a proved bound.
   WebAssembly has a formal specification, is portable and sandboxed, and
   verified backends exist (CertiCoq-Wasm, CPP 2025). This answers Rattle's own
   open question about abort-freedom under stack overflow.
4. C and x86 later, if ever.

Reference counting with in-place reuse gives acceptable performance without
unsafe code.

### D6 — Agent interface

Adopted from AnTT:
- tactics are terms; there is no mutable goal state;
- tactics never choose implicit arguments, so elaboration stays predictable;
- definitions are opaque by default and unfold only where a declaration says
  so (controlled unfolding, Gratzer–Sterling–Angiuli–Coquand–Birkedal);
- named holes, a per-declaration step limit, and exit codes for accepted,
  refused, bad call, and limit reached;
- a skill file for agents, versioned with the tool.

Added by Mugda3:
- an MCP server and JSON-RPC interface from the first release;
- immutable snapshots, so agents can explore branches in parallel;
- locked statements: changing a theorem's statement or a contract is a visible
  diff that fails CI unless approved;
- checks that preconditions are satisfiable;
- contract mutation tests: plant a bug, and the proof must fail;
- goal names derived deterministically from program structure.

## 3. What to avoid (AnTT's documented holes)

- Caches that can go stale (handled by D4).
- A trusted source-to-core translation: Rattle's front end "silently
  miscompiles some programs". Mugda3 shows users the elaborated core statement,
  and only core terms are trusted.
- Escape clauses in correctness theorems, such as stack overflow (D5).
- Axioms whose meaning depends on build order or settings; patterns that
  silently bind fresh variables and weaken contracts.
- An unverified default kernel and an unpublished verification proof (D3).
- A single platform target, and an unmaintained status: decide early whether to
  accept outside contributions.

## 4. Lessons carried over from Mugda and Mugda2

- Decide foundations early, with fallbacks, instead of waiting for experiments.
- Start from a written specification and a fresh kernel rather than hardening a
  legacy checker.
- Keep: three-valued results (accepted, rejected, unknown when a budget runs
  out); all-or-nothing declarations; a semantically classified test corpus; an
  axiom audit gate in CI.
- Import the known exploits as permanent regression tests: clause fall-through
  on neutral terms, the nullary empty-type coverage bug, Mugda's `cody_*` and
  `loop_wrapped` cases, and Agda's sized-type paradoxes.
- Re-running a proof on the same kernel is not an independent check.
- Mature kernels still have soundness bugs; Lean fixed two kernel CVEs in
  v4.32.2 in 2026. Keep the kernel small, use two checkers, and fuzz both.
- Agents need grounded context: an external architecture report once analysed
  the wrong codebase. Ship a context bundle with the repository and keep a
  ledger of external claims with their verification status.
- Agents make code volume cheap (CompCert4Lean reports porting a verified C
  compiler to Lean in six weeks with parallel agents). The bottleneck is
  specifications and review, which makes an independent second checker
  affordable.
- Report evidence by kind: proved, tested, measured, and reviewed are not
  interchangeable.

## 5. Phases

| Phase | Scope | Exit criterion |
|---|---|---|
| **P0 Charter** (2–3 weeks) | This plan; ADRs for D1–D6; threat model; kernel specification; claims ledger; 30 agent benchmark tasks with specifications, also written in Lean 4 as a baseline | Specification reviewed; the Lean baseline runs |
| **P1 Kernel and first end-to-end example** (~3 months) | Core without sizes; Lean reference checker; export format; Rust checker; JSON CLI; content-addressed cache; interpreter; small surface syntax with holes; adversarial corpus | 10 benchmark tasks verified and executed; both checkers agree on the whole corpus; checker soundness proved for this fragment |
| **P2 Automatic termination** (~3–4 months) | Sized kernel rule or the accessibility fallback; size inference; coinductive types; bisimulation library | Merge sort, gcd, Ackermann and stream processors accepted with no user-written measures; all known exploits rejected; semantic model written up |
| **P3 Agent workbench** (~2–3 months, overlapping P2) | MCP server; snapshots; term tactics (`rw`, `simp`, `omega`, `decide`, a `grind`-like solver); locked statements; mutation tests; nightly agent benchmark | **Go/no-go:** agents do at least as well as with Lean 4 on the same tasks. Otherwise rebuild the features as a Lean 4 extension |
| **P4 Resources and execution** (~3–4 months) | Cost contracts in the style of Calf/Decalf; intermediate language with behaviour and cost theorems; WebAssembly backend | One program with proved cost and stack bounds runs on WebAssembly, and its theorem has no overflow escape clause |
| **P5 Scale** | Import from Lean 4 (core library first, then parts of Mathlib); LSP; published performance comparison with Lean and AnTT on the same corpus | Published, reproducible numbers |
| **P6 Systems layer** (optional) | Ownership/linear fragment; foreign functions as tracked axioms; C/x86 | — |

## 6. Risks

- **Consistency of the combination.** Sized types, an impredicative proof-irrelevant
  sort and classical axioms together have no published model. Prove a model for
  the P2 fragment before relying on it; the accessibility fallback keeps the
  kernel standard if the model fails.
- **Scope.** A proof assistant is a multi-year effort, and Lean 4 has a large
  ecosystem. The narrow positioning and the P3 gate limit the exposure.
- **Library gap.** Mitigated by the Lean import bridge in P5.
- **Benchmark overfitting.** Keep a held-out task set and add tasks over time.

## 7. Sources

- [Rattle README](https://github.com/anthropics/rattle), [AnTT README](https://github.com/anthropics/rattle/tree/main/antt), [AnTT skill file](https://github.com/anthropics/rattle/blob/main/skills/antt/SKILL.md), [Rattle threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) (read 2026-12-19)
- [Lean v4.32.2 release notes](https://lean-lang.org/doc/reference/stable/releases/v4.32.2/) (kernel soundness fix)
- [Constructing (Co)inductive Types via Large Sizes](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.FSCD.2026.21) (FSCD 2026)
- [Observational Equality Meets CIC](https://pujet.fr/pdf/toplas25_cicobs.pdf) (TOPLAS 2025)
- [CompCert4Lean](https://arxiv.org/abs/2611.21084) (arXiv 2611.21084; only the title has been checked)
