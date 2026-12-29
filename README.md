# SIDE-cosmo

**The seven columns.** The check matrix of the Hamming code of length 7 has as its columns the seven nonzero triples of bits, which are the seven quadratic fields written by their exponents of −1, 2 and 3. This kernel compiles the property of those columns that the papers use.

## What this kernel proves, and how to check it

Each statement is a theorem at tag `v0.3.1`. Build at the tag, open the file at the line, and run `#print axioms` on the name.

| Statement | Declaration | File and line | Standing |
|---|---|---|---|
| The seven columns of the Hamming parity-check matrix are distinct and nonzero. | `knill_laflamme_t1` | `SIDECosmo/SteaneExemplar.lean` :69 | derived |

**The paper.** *The Third Identity Element of Arithmetic* cites it (row I10). Deposited at Zenodo; the monograph's record for all versions is 10.5281/zenodo.19675355.

**The kernel's other files** belong to the programme's work on formation counts beyond number theory, whose papers are in preparation.

## Build and history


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

- [SIDE-kernel](https://github.com/psinary-sketch/SIDE-kernel) — the kernel of the catalogue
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
