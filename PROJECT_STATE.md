# PROJECT_STATE.md
**Last updated:** 2026-08-23 (initial version)
**Read this first.** This file is the single source of truth for project continuity across Claude conversations. Update at the end of every substantial session.

---

## What this project is

**Title:** Connectome-Constrained Flight Control: Tensor-Network Compression of the *Drosophila* Flight Circuit for Neuromorphic Deployment

**Thesis:** Can a compressed, trained model of the fly's actual flight circuitry control a flapping-wing vehicle — in simulation, then on real hardware — better than a conventional controller?

**Framing rules (do not violate):**
- Tensor-train/MPS compression is CLASSICAL math (quantum-inspired, not quantum computing). Never claim quantum compression.
- Real quantum hardware appears ONLY in Phase 3 (QAOA benchmark on neuron-ordering QUBO), honestly benchmarked against classical heuristics, expected to lose — the benchmark itself is the deliverable.
- The 100mg insect-scale vehicle is long-horizon vision / future work, NOT a deliverable. Hardware deliverable is a ~30g Crazyflie 2.1.
- Falsification-first: no phase proceeds on an untested foundational assumption.

## Master plan (condensed)

- **Phase 0 — Fundamentals Bootcamp** (Aug–Sep 2026, ~5 weeks): 5 concepts in order: (1) neurons as ODEs / LIF model, (2) synapses, weights, networks-as-matrices, (3) SNN training w/ surrogate gradients + PyTorch/snnTorch, (4) fly flight system neuroanatomy, (5) guided read of Lappalainen et al. 2024. Plus toolchain setup (venv, PyTorch, snnTorch, FlyWire/CAVE access).
- **Phase 1a — Replication sanity check** (Oct 2026, ~4 wks): scoped-down reproduction of Lappalainen-style connectome-constrained optic lobe model on a motion-detection task. Purpose: validate our pipeline on a known-positive result.
- **Phase 1b — FALSIFICATION TEST** (Nov 2026, ~4 wks): connectome wiring vs degree-matched random wiring vs unconstrained network, identical training. **This decides whether the program has a thesis.** If connectome loses cleanly (and 1a passed, ruling out pipeline bugs): invoke salvage plan (Phase 3 becomes standalone quantum project; redesign thesis).
- **Phase 1c — Flight circuit** (Dec 2026–Jan 2027, ~6 wks): extend to central complex, AMMC, descending pathways. Richer sensorimotor tasks. Deliverable: trained connectome-constrained flight controller, clean public repo.
- **Phase 2 — Compression study** (Feb–Apr 2027, ~10 wks): TT decomposition (TensorLy/quimb), bond-dimension sweep, accuracy-vs-size curves. Baselines REQUIRED: magnitude pruning, plain SVD, raw sparse storage (connectome is ~99.7% sparse — TT must beat sparse or we say so). Science garnish: entanglement entropy across neuropil boundaries vs anatomical modularity.
- **Phase 3 — Quantum benchmark** (Summer 2027, ~8 wks): neuron ordering as QUBO; QAOA (Qiskit, IBM hardware) vs simulated annealing vs spectral ordering. Deliverable: hype-free benchmark writeup.
- **Phase 4 — Money experiment** (Junior yr 2027–28, honors thesis track): quasi-steady blade-element aero model (Dickinson/Sane), validated against published force data; connectome SNN vs tuned PID/LQR on hover + gust rejection; hardware-noise robustness study (analog-mismatch-scale weight noise).
- **Phase 5 — Real hardware** (Senior yr 2028–29): Crazyflie 2.1 + flow deck; offboard control over radio first, onboard stretch goal.

## Lab application track (parallel)

- **Wave 1 — mid/late Sep 2026:** email UW professors before fall quarter. Targets: Sawyer Fuller (ME, AIR Lab — RoboFly), Tom Daniel (Bio — insect flight neuromechanics), Steve Brunton (ME — ML for dynamics/control), Bing Brunton (Bio — neural computation), QuantumX-affiliated groups (e.g., Kai-Mei Fu) for quantum-flavored positions. Pitch: existing portfolio (PokerIQ, Portfolio Risk Analyzer, IBM certs) + specific interest in THEIR work. One tailored paragraph per email, never a template. Register with UW Undergraduate Research Program (URP).
- **Wave 2 — Jan 2027:** with Phase 1a–1c on GitHub, the strong application. Also: Mary Gates Research Scholarship, Levinson Emerging Scholars.

## Current status

- **Position:** Infrastructure setup complete (repo + Claude Project + this file). Phase 0 NOT yet started.
- **Next session:** Phase 0, Concept 1 — neurons as ODEs / LIF model. Teaching format below.
- **Toolchain status:** Not yet installed. First build session: venv + PyTorch + snnTorch install, verify with a 10-neuron LIF sim.

## Key decisions log

- 2026-08: Restructured from original "quantum-compressed 100mg MAV" concept after critique: (a) MPS compression is classical, (b) 100mg untethered autonomy violates current power-density physics (~100mW wing power vs μW compute budgets; 200-300V piezo drive electronics exceed weight budget), (c) connectome lacks weights/dynamics → connectome-CONSTRAINED training approach (Lappalainen et al. 2024 as template), (d) MPS→analog ASIC contraction undoes compression at hardware level; low-rank forms are MORE noise-sensitive.
- 2026-08: NeuroMechFly/MuJoCo rejected for flight (no unsteady aero at Re~100-1000); Phase 4 will build blade-element model from insect-flight literature instead.
- 2026-08: Workflow: one conversation per session; state file updated each session; notesheets per concept in notes/; chat=RAM, repo+state file=hard drive.

## Open problems / watch list

- MPS neuron-ordering dependence: "entanglement" measurements are ordering artifacts unless graph layout solved first (this is what Phase 3 addresses; interim: use spectral ordering).
- Phase 1b interpretation rule: negative result only trusted if 1a replication passed (distinguishes "hypothesis false" from "code broken").
- Phase 4 warning sign: if network needs an auxiliary helper controller doing most of the work, biological claim is dead even if vehicle hovers.
- Laptop GPU status unknown → Colab free tier as escape hatch for Phase 1c training.

## Teaching format (Neil's established preferences)

- Bottom-up conceptual instruction, real-world analogies, assume no background per new concept.
- Neil attempts exercises BEFORE seeing solutions. Specific corrections, not full rewrites.
- Compiled notesheet per concept → notes/ folder + Project knowledge.
- Connect new math to known coursework where possible (Math 207 ODEs, Physics 121, CSE 123).
