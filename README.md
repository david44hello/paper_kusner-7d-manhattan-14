# Kusner's (1983) Conjecture Holds in Seven-Dimensional Manhattan Space: Exact Maximum 14

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/JHEZL.DCRYU  
**Preprint (Zenodo, v3):** https://doi.org/10.5281/zenodo.25811304  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25148247  
**Hexagon Math:** https://hexagonmath.org/2612.01629

## Abstract

In 1983, Robert Kusner asked whether the maximum number of pairwise equidistant points in d-dimensional Manhattan space ℓ₁^d equals 2d, attained by the signed standard basis vectors. Exact answers were established for d ≤ 4 by 2000 and extended to d = 5 and d = 6 in 2026, while recent work has announced superlinear counterexamples in high dimensions, highlighting the question of where the exact low-dimensional threshold lies. We give a computer-assisted proof that the maximum cardinality of an equilateral set in seven-dimensional Manhattan space is 14. Building on coordinate clipping and weighted cut energies, our analytical framework minimizes a gap-weighted finite payment sum over binary direction words to control cross-axis cancellation without a fixed point or pointwise inequalities, and certifies all fifteen-point configurations—grouped by how many points lose length under clipping (0 through 14)—via exact volume partitions and strict upper bounds below 14.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_kusner-7d-manhattan-14/tree/main/lean (checked with Lean 4, lake comparator, and nanoda). This is a partial formalization (`Kusner7D`, 20 declarations, with no custom Lean axioms): 19 unconditional declarations—including the Theorem 1.1 lower bound $e(\ell_1^7) \ge 14$—plus 1 conditional upper-bound reduction (`C19`) resting on the unformalized hypothesis `ExhaustiveRegimeClosure`. The upper bound $e(\ell_1^7) \le 14$ (`ExhaustiveRegimeClosure` and the Tier-1/Tier-2 finite verification packages) is not proved in Lean. Separately, Palomar registry entry [`PALOMAR-2026-12-20-000164`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-20-000164&version=1) covers only the narrower Theorem 3.3 subset at tag [`v2.01`](https://github.com/david44hello/paper_kusner-7d-manhattan-14/tree/v2.01). See [`lean/README.md`](lean/README.md) and [`lean/WHAT_TO_READ.md`](lean/WHAT_TO_READ.md) for the exact scope.

Theorem numbers as in version 3 of the paper.

Blog and proof news: https://mathpreprints.org/u/davegoel/lean/repo/paper_kusner-7d-manhattan-14/

## Contents

- `paper/goel_kusner_7d_v3.pdf`: the paper (v3, 20 pages).
- `paper/goel_kusner_7d_v3.tex`: its LaTeX source.
- `paper/fig1_before_after.pdf, paper/fig2_clipping_envelope.pdf, paper/fig3_closure_exhaustion.pdf`: the figures.
- `lean/`: the Lean 4 formalization.
- The Tier 1 portable verification package (`kusner_7d_tier1_public.tar.zst`, 88.7 MB, 428 files, SHA-256 `a188b93afa5b598e300275473d8c7f75d78cb6d94bf43a49c3b65bbc4fdbae3c`) remains available at GitHub release [`v1.03`](https://github.com/david44hello/paper_kusner-7d-manhattan-14/releases/tag/v1.03); see Appendix C of the paper for the two separately deposited Tier 2 Zenodo archives.
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.
- The Lean 4 files and the documentation of this repository: Copyright (C) Dave Goel 2026–now. Apache License, Version 2.0.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 22:10:07 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982365** (`2026-12-30 22:19:20 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
