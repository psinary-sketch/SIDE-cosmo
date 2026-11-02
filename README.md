# SIDE-cosmo

SIDE-cosmo compiles natural-number arithmetic on a four-component tuple: slot counts for the tuple xi, a wall-squared identity, a strict inequality between visible and total slots, and Fano-incidence arithmetic. Statements at 95d2540:

    theorem xi_total : total_slots xi = 81 (SIDECosmo/FormationPhaseSpace.lean :59)
    theorem xi_visible : visible_slots xi = 4 (SIDECosmo/FormationPhaseSpace.lean :60)
    theorem xi_dark : dark_slots xi = 77 (SIDECosmo/FormationPhaseSpace.lean :61)
    theorem xi_wall_sq : total_slots xi = (stormer_wall xi) ^ 2 (SIDECosmo/FormationPhaseSpace.lean :63)
    theorem dark_sector_exists (f : FormationTuple) (h : f.prim < f.trans) (h3 : f.output > 0) : visible_slots f < total_slots f (SIDECosmo/FormationPhaseSpace.lean :36)

These compute naturals; no ratio is formed, and no statement names a cosmological object, Ω_b, a prediction, the SIDE Exclusion Principle or GL(3,𝔽₂), whose 168 = 24 × 7 stands here as a product of naturals. At this pin the xi statements close by native_decide; at main they close by decide.

## Files

  - Wall² identity (`prim = output → total = wall²`)
  - Dark = 77 = 7 × 11
  - Formation total = 7

- `SIDECosmo/FanoPlane.lean` — 6 theorems
  - 7 points, 7 lines (Fano incidence)
  - 3 lines per point
  - Unique intersection (every pair of lines meets in one point)

## Status

- 23 theorems total
- 0 sorry
- Compiled against Mathlib v4.30.0

## How to build

```bash
git clone https://github.com/psinary-sketch/SIDE-cosmo.git
cd SIDE-cosmo
lake update
lake build
```

First build takes ~30 min (Mathlib dependency).

## Companion repositories

- [SIDE-kernel](https://github.com/psinary-sketch/SIDE-kernel) — RH proof
  (cited by named terminal: the three route terminals at pinned commits, `{propext, Classical.choice, Quot.sound}`, 0 sorry)

## Citation

```bibtex
@software{seale2026sidecosmo,
  author = {Seale, J. York},
  title = {SIDE-cosmo: Formation phase space and dark sector theorem},
  year = {2026},
  url = {https://github.com/psinary-sketch/SIDE-cosmo}
}
```

## License

MIT.

## Author

J. York Seale | ORCID: [0009-0008-7993-0310](https://orcid.org/0009-0008-7993-0310)

**:: → · ← ::**
