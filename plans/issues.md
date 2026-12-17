# Issues: the gap register + open decisions

Cross-cutting material: mechanisms the ladder assumes but no
phase designs, and questions that are not any single gate's to
answer. Each row names the trigger - we answer it when we get
there, not before.

Gate-status questions live in the ladder:
[gates/](./gates/).

| Gap / open question | Bites | Answered by | Detail |
|---|---|---|---|
| K3 mechanism: which bonds pair bases, how the duplex releases (the thermal window), and whether adjacent paired nucleotides reach ligation distance - all undesigned or uncalculated | K3.1-K3.4 | the K3 mechanism memo, before K3 starts (it feeds the phase-4 grammar decisions) | [gates/replication.md](./gates/replication.md); phase-0 re-open |
| Turnover mechanisms: decay (UV photolysis is the honest candidate, undeclared) and material feed (no mechanism at all) | K5.2 | the turnover memo, before K5 | [gates/selection.md](./gates/selection.md); phase-0 re-open |
| Perf target re-derivation: ~60 t/s measured at 3.4k atoms in 2D, ~11.7 t/s in 3D, vs spec 13's >500 t/s; whether the E-gates need that target at all is unexamined | phase-3 perf pass | re-derive spec 13 from the E-gates' real requirements before the perf pass; the layout-bundle question decides with it | [stories/phase-3-hardening.md](./stories/phase-3-hardening.md) |
| World shape provisional (slab) pending long-run evidence; layout bundling open pending the perf re-derivation | phases 3-4 | the perf re-derivation | [history/phase-2-3d-port.md](./history/phase-2-3d-port.md), "Decisions this phase owns" |
| K1.4 RE-DERIVATION (found 2026-11-06 by the CI gate matrix, reproducible at the re-density commit and on the restructured tree identically): the re-densified pond CONSUMES its free sprinkle steadily - free atoms 37 at t=10k draining to 6 at t=20k, molecules growing (2-5 bucket 1084 -> 1061, 6-20 17 -> 22, first 21+ cluster) - so the gate's letter (stationary free-atom count over the tail) fails at -29.3%. The re-density commit re-ran the pond gates but not K1.4/K1.5 (a re-validation contract violation now paid). The substrate is not "broken": the pond's free population is collapsing into the cluster distribution - whether the letter needs a longer horizon, a re-derived bar for a lower stationary floor, or accepts a fully-consumed pond is the sitting's own question | K1.4 (and K1.5's seam population feeds on the same sprinkle) | the K1.4 re-derivation sitting, WITH re-validation #3 (the real-water substrate sitting forces the full ladder anyway) | [gates/stability.md](./gates/stability.md); the CI failure log (first catch by the new gate matrix, 2026-11-06) |

## Resolved (kept for the record)

- [x] Non-bonded polarity attraction (bit K2.3-K2.6): RESOLVED
      2026-11-04, IMPLEMENTED AND DORMANT (cohesion_scale 0.0):
      the like-dissolves-like chi well in code + spec 6.6.
      Activation folded into the real-water substrate sitting
      (ADR-0014): the depth re-derives at the new wall
      geometry, and the hydrophobic effect may EMERGE from the
      hydrogen-bond network instead of being imposed.
      [gates/self-assembly.md](./gates/self-assembly.md);
      [docs/build/research/polarity-attraction-memo.md](../docs/build/research/polarity-attraction-memo.md)
- [x] Port re-climb observability (bit phase 2): ANSWERED at
      the port - harness-side statistics, no viewer work.
- [x] The port's NDJSON encoding, coordinate grammar, density,
      observability: DECIDED at the port (NDJSON v:2).
- [x] Dimensionality (ADR-0013): 3D destination, port gated on
      K1.5 - landed 2026-09-08.
- [x] Thermostat (gate K1.1), non-bonded repulsion (F4/K2.1),
      license (MIT), hosting (public GitHub), phase-1 placement:
      all RESOLVED - records in
      [history.md](./history.md).

## Open decisions (owner: nate)

- [ ] the khem-view GUI: desktop vs web, the Rust UI
      framework, the dependency-exception scope for the viewer
      crate, and the data-supply route (a frame event vs save
      files) - all answered by the story's research phase,
      owner-signed ADRs before any crate exists:
      [stories/viewer-gui.md](./stories/viewer-gui.md).
- [ ] first world file name: primordial_pond.kem ("warm little
      pond" is Darwin's phrase for the setting) - open until the
      parser exists.
- [ ] the real-water substrate's final defaults: the sitting
      presents its 6-bar water-likeness table to the owner
      BEFORE the substrate commits (ADR-0014's checkpoint
      contract).
