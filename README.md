# Connectome-Constrained Flight Control

Tensor-network compression of the *Drosophila* flight circuit for neuromorphic deployment.

## What this is

A multi-phase research program investigating whether a trained, compressed model of the fruit fly's actual flight circuitry — built directly on the FlyWire connectome — can control a flapping-wing vehicle better than a conventional controller.

**Core questions:**
1. Does the fly's biological wiring provide a measurable inductive bias for flight-control tasks over random architectures? (falsification-first: this is tested before anything else is built on it)
2. How far can tensor-train decomposition compress the trained circuit, benchmarked honestly against pruning, SVD, and raw sparse storage?
3. Do quantum optimization methods (QAOA) offer any advantage on the neuron-ordering problem that governs tensor-train efficiency? (spoiler: probably not yet — the rigorous benchmark is the point)
4. Can the resulting controller match or beat a tuned PID on hover and gust rejection under validated flapping-wing aerodynamics?

## Status

🚧 **Phase 0 — Fundamentals & toolchain setup** (started Aug 2026)

| Phase | Description | Status |
|---|---|---|
| 0 | Fundamentals bootcamp + toolchain | In progress |
| 1a | Optic-lobe replication sanity check | Planned (Oct 2026) |
| 1b | Connectome-vs-random falsification test | Planned (Nov 2026) |
| 1c | Full flight-circuit model | Planned (Dec 2026) |
| 2 | Tensor-train compression study | Planned (2027) |
| 3 | Quantum ordering benchmark (QAOA) | Planned (Summer 2027) |
| 4 | Flapping-wing simulation head-to-head | Planned |
| 5 | Crazyflie hardware deployment | Planned |

## Repo structure

- `PROJECT_STATE.md` — living project state and decision log
- `notes/` — compiled concept notesheets
- `phase0_fundamentals/` — bootcamp exercises and toolchain verification
- `phase1_connectome_model/` — connectome extraction, SNN construction, training
- `phase2_compression/` — tensor-train decomposition and baselines

## Key references

- Lappalainen et al., *Connectome-constrained networks predict neural activity across the fly visual system*, Nature (2024)
- FlyWire whole-brain connectome (Princeton) — flywire.ai
- Dickinson, Lehmann & Sane, *Wing rotation and the aerodynamic basis of insect flight*, Science (1999)

---
*Neil S. — University of Washington, Interdisciplinary Honors Program*
