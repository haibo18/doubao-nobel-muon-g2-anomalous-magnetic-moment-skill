# Muon anomalous magnetic moment (g-2) precision measurement and probes of physics beyond the Standard Model

- Date: 2026-12-06 12:10 (Asia/Shanghai)
- Field: Physics (particle physics / low-energy precision measurement)
- Status: Open - formal statement, NOT proved

## Background

The muon is the second-generation charged lepton of the electron, and its magnetic moment is described by the Landé g-factor. The anomalous magnetic moment is defined as

$$a_\mu = \frac{g-2}{2}$$

a_mu can be both measured experimentally and computed theoretically with high precision, making it a classic precision observable for testing the Standard Model (SM) and probing, at low energy, new particles or new interactions beyond the SM.

- The earlier E821 storage-ring experiment at Brookhaven National Laboratory (BNL) found the measured a_mu in a persistent tension of about 3.7 sigma with the contemporary Standard Model prediction. The storage ring was moved to Fermilab in 2013 to repeat the measurement with higher statistics and improved detectors.
- The Fermilab E989 Muon g-2 Collaboration began taking data in 2018. On 7 April 2021 it released the Run-1 result (2018 data): a_mu = 116592040(54)x10^-11 at 0.46 ppm precision, a 4.2 sigma deviation from the 2020 theory consensus prediction, confirming the deviation observed at BNL.
- The second Run 2/3 result was published in Physical Review Letters 131(16):161802 (2023) at 0.20 ppm precision.
- On 3 June 2025 the Collaboration released the final Run 4/5/6 result at 139 ppb precision per batch. The combined Run 1-6 average has a total uncertainty of 127 ppb, better than the 140 ppb design goal; the world-average a_mu is about 1165920705(114)x10^-11. Beam data taking ended on 9 July 2023 after six years, with about 322 billion positrons analysed in total.
- On the theory side, the 2020 Muon g-2 Theory Initiative assembled more than 130 physicists to produce the consensus SM prediction of a_mu. The leading-order hadronic vacuum polarization (HVP) contribution is the dominant source of theoretical uncertainty. Data-driven dispersive evaluations (based on e+e- to hadrons experimental data) currently disagree with first-principles lattice QCD evaluations, and the different experimental measurements of the e+e- to pi+pi- cross section (including CMD-3) are not yet fully consistent.
- Peer recognition: the 2026 Breakthrough Prize in Fundamental Physics was awarded to the muon g-2 collaborations at CERN, BNL, and Fermilab, recognizing their multi-decade high-precision experimental contributions and their role in advancing the search for physics beyond the Standard Model.

This direction has not yet received a Nobel Prize. It is distinct from the prizewinning Higgs mechanism (2013), neutrino oscillation (2015), superconducting quantum circuits (2025), and IceCube astrophysical high-energy neutrinos (2026).

## Proposition

The core open question: after accounting for hadronic vacuum polarization theory uncertainties and the correlations among systematic errors of the measurements, does the Standard Model prediction of a_mu still differ from the measured value with statistical significance? If the discrepancy holds, can it be attributed to particles outside the Standard Model (such as supersymmetric partners or additional light gauge bosons) or to new interaction channels?

In this repository the problem is only represented as a Lean 4 open placeholder. In Topic.lean, candidateStatement is placeholder True and theorem candidate is marked as an open goal with sorry; this does not constitute a proof of the physical question above.

## Expected Contribution

- If the experimental-theoretical discrepancy is eventually confirmed, it would be one of the direct experimental clues for new physics beyond the SM at low energy, constraining the parameter space of supersymmetry, light dark matter, and extra gauge interactions.
- Continued precision measurements, cross-checked against lattice QCD and dispersive calculations, can reduce the theoretical uncertainty on hadronic vacuum polarization and clarify whether the present tension arises from new physics or from disagreements among the theory input data.
- The measurement methodology (storage-ring magnetic-field calibration, precession-frequency extraction, positron detection, and systematic-error control) can be transferred to other low-energy precision experiments and particle-detection techniques.

## Limits and Risks

- The significance of the discrepancy depends on the theoretical basis: against the 2020 data-driven dispersive prediction the tension is about 5.1 sigma, whereas against recent lattice QCD evaluations the two differ by only about 1 sigma. The deviation cannot yet be stated as a confirmed new-physics discovery.
- The theory input remains unsettled: the e+e- to hadrons (especially pi+pi- final state) cross-section datasets conflict with one another, and a reliable evaluation of the leading-order HVP contribution is still in progress.
- The experimental side is a large-collaboration measurement; the final conclusion depends on combining multiple data batches, correlating systematic errors, and cross-checks. This repository does not represent an official collaboration position.
- This topic selection is based only on public research prominence, landmark experiments, and existing peer awards; it does not constitute a prize prediction, nor does it represent original research results.

## References

1. Fermilab news release (2021-04-07, first Run-1 result): https://news.fnal.gov/2021/04/first-results-from-fermilabs-muon-g-2-experiment-strengthen-evidence-of-new-physics/
2. Fermilab conference report (Run 2/3 measurement): https://lss.fnal.gov/archive/2025/conf/fermilab-conf-25-0116-ppd.pdf
3. Fermilab conference report (final measurement): https://lss.fnal.gov/archive/2026/conf/fermilab-conf-26-0213-v.pdf
4. APS Physics, Muon Experiment Calls It a Wrap (2025): https://physics.aps.org/articles/v18/150
5. University of Mainz news release (2025-06-03, final most precise measurement): https://press.uni-mainz.de/muon-g-2-collaboration-announces-most-precise-measurement-of-the-anomalous-magnetic-moment-of-the-muon/
6. Breakthrough Prize 2026 laureates: https://breakthroughprize.org/News/98
7. PDG 2026 review: Muon Anomalous Magnetic Moment: https://pdgaws2.lbl.gov/2026/reviews/rpp2026-rev-g-2-muon-anom-mag-moment.pdf
8. arXiv review: The Muon Magnetic Moment and Physics Beyond the Standard Model: https://arxiv.org/html/2507.09289v2

## Repository Structure

- README.md: this Chinese summary.
- README.en.md: English summary aligned section by section with the Chinese version.
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily).
- lakefile.toml: Lake project configuration with lean_lib named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores .lake, build artifacts, and lake-manifest.json.
- CHANGELOG.md: version changelog (bilingual).

## Honesty Boundary and License

- The likely-to-win framing is a topic judgment based on public prominence, landmark experiments, and existing peer awards; it does not predict any prize outcome and does not represent original research.
- The cloud runtime has no Lean toolchain or Mathlib cache installed, so lake build is not guaranteed to pass; the sorry in Topic.lean does not mean the proof is complete.
- This repository does not store or commit any credentials, tokens, or passwords.
- Code and documentation are released under the Apache License 2.0; see the Apache-2.0 terms for details.
