# Four fixed settings for fermionic negativity on a balanced four-mode cut

**Ali Reza Motavalli** · Independent researcher · [ORCID](https://orcid.org/0009-0002-7640-125X)  
Preprint dated 27 December 2026

*For Zohre*

[Paper](BalancedFour.pdf) · [LaTeX](BalancedFour.tex) · [Lean proofs and verification records](BalancedFour-Lean.zip) · [Proof map](Proof-map.csv) · [Checksums](SHA256SUMS)

## What four settings determine

Fix a partition of eight Majorana axes into two sets of four. In one setting, an orthogonal change of basis is followed by four simultaneous pair measurements. The data consist of all sixteen labelled probabilities. For centered fermionic Gaussian states, a suitable list of four fixed settings determines the natural logarithm of the partial-time-reversal trace norm. Every shorter list fails, even if the basis can mix axes across the cut. The same threshold holds for determinant-one bases.

The [earlier four-setting construction](https://github.com/alirezmota-zo/majorana-measurements/blob/5d98b45ab9b94128cc2cf7f3d4032f5eeec9d02f/MajoranaMeasurements.tex#L370-L467) supplies sufficiency. The [omitted-pair example](https://github.com/alirezmota-zo/fermionic-occupation-recovery/blob/4a7d59085baaaf60f68847d4ab9456690ce870b5/FermionicOccupation.tex#L482-L496) already gives indistinguishable inputs for shorter coordinate lists on this cut. Theorem 1.2 treats arbitrary fixed orthogonal lists. One pair of covariance directions per list works for all sufficiently small positive amplitudes, arbitrarily close to the maximally mixed state.

## Proof coverage

| Location | Coverage |
|---|---|
| Core | 435 project modules and 699 internal imports. The threshold uses 433 modules. Persistent collisions require two more. The records include source hashes, object digests, axiom reports and kernel replays. |
| DirectionalLimits | Three separate modules give the nonzero signed leading coefficient of the gap at order two or four along the fixed directions. |
| Manuscript §10.1 | The Taylor expansion with its remainder and Corollary 10.1, including the risk bounds, are written deductions outside Lean. |

Corollary 10.1 allows feedback, randomization and stopping on fresh independent copies from one fixed menu of at most three settings. All histories and random seeds use that same menu. The bounds depend on the pair. They do not cover newly introduced frames, collective measurements or a uniform separation over designs.

## Checking the files

Run `shasum -a 256 -c SHA256SUMS` in the repository root. Unpack the proof ZIP and keep the two folders together. Start with `Core/README.md` and `Core/TheoremMap.md`. Run `python3 Core/verify_report.py` to check the saved evidence. For the full reconstruction use the pinned Lean 4.34.1 toolchain and Mathlib checkout in a new directory. Then follow `DirectionalLimits/README.md` for the supplement.

The core used warnings as errors. In `DiagonalCARRelation` Lean inferred an index in two Kronecker lemmas. The other 434 modules disabled automatic implicit variables. An explicit-index comparison found matching types, levels and values for all 26 shared declarations under Lean expression comparison.

The manuscript records author contributions and use of OpenAI Codex below the abstract. Contact [armotresearch@gmail.com](mailto:armotresearch@gmail.com).

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
