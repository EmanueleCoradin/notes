---
title: "2026-12-01 — Dielectron MC foresting"
description: "Prepare a reduced 2023 PbPb MC production with both electron energy-calibration prescriptions and define the first dielectron validation steps."
tags:
  - research-log
  - cms
  - heavy-ion
  - hiforest
  - electrons
  - crab
date: 2026-12-01
draft: false
---

# Dielectron MC foresting — 2026-12-01

> [!WARNING] AI-generated content — review pending
> This log consolidates the day's discussion, reported local observations, DAS summaries and inspected Git commits. The author should review it before publication. Configuration inspection is not equivalent to executing the final production.

## Research question

How should the 2023 PbPb MC forests be produced for the dielectron extension of the Z+jet analysis, while retaining the ability to study the effect of electron energy corrections on the reconstructed Z and the lepton selection?

At the time of this log, the immediate goal was a pilot production covering approximately 10% of the nominal signal and selected background samples, followed by a first data/MC comparison of the dielectron invariant mass. The reference dimuon analysis remains unchanged.

## Context and hypothesis

The upstream 2023 heavy-ion lepton configuration uses corrected electrons in DATA, whereas the corresponding MC configuration constructs a corrected collection but leaves the connection to the heavy-ion electron producer commented out. The reason for this asymmetry is not established by the upstream change alone.

Instead of committing to a single MC correction prescription before validation, store both versions in the same forest. This permits an event-by-event comparison without duplicating tracks, jets or event-level reconstruction. In particular, energy calibration can change not only the reconstructed electron momentum, but also the electron identification and isolation decisions.

### Energy correction and identification

The upstream correction payloads contain centrality- and detector-region-dependent scale and smearing parameters. The MC uses `SS2023PbPbMC.dat`; the DATA configuration uses `SSHIRun2023A.dat`. The correction producer preserves the original transverse momentum and ECAL energy as user floats.

Inspection of the electron information producer indicates that:

- The heavy-ion MVA ID uses the raw ECAL energy, when available, for its inverse-energy–momentum input, but other inputs such as H/E can still depend on calibration.
- The MVA isolation inputs include relative isolation quantities divided by the current electron pT, and the MVA ID score. Thus applying calibration before computing isolation can legitimately change the score and working-point decision.
- The local comparison of the two electron trees confirmed that the MVA isolation scores are not identical. No quantitative efficiency or working-point migration study was completed.

The score difference is not by itself evidence of a bug. The correct production prescription must be established against the training and scale-factor derivation conventions.

A separate potential issue was identified by static inspection of the energy correction: the sampled multiplicative smearing factor is passed to the function that propagates the ECAL energy uncertainty, where a relative smearing width appears to be expected. In the zero-smearing limit this can produce an anomalously large stored ECAL uncertainty. The E/p combination code uses a separately supplied uncertainty, so an effect on the combined momentum has not been demonstrated. See [investigation issue #2](https://github.com/EmanueleCoradin/cmssw/issues/2). No fix is included in this production.

## Setup and methodology

- CMSSW: `CMSSW_13_2_13`, `el8_amd64_gcc11`, EL8 Singularity.
- Development branch: `analysis/zjet/CMSSW_13_2_13/development` in the personal CMSSW fork.
- Configuration directory: `HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/`.
- Reviewed production revision: `2f61590f8e1863bd525c65d40ae9a552e0d80059`.
- Nominal signal: DYto2L-2Jets, FxFx MadGraph5_aMC@NLO + Pythia8, 5.36 TeV, embedded 2023 PbPb MC.
- Initial backgrounds: TT and WWto2L2Nu, POWHEG + Pythia8, embedded 2023 PbPb MC.

See [[Computing/HiForest Setup|HiForest Setup]] and [[Computing/Trieste Z+jet Analysis Workflow|Trieste Z+jet Analysis Workflow]] for the environment and reference workflow.

### Dual electron chain

Retain the original uncorrected `hiElectrons` collection and its ntuple. Run the existing correction producer once and clone the electron information producer and ntuplizer for the corrected collection. The clone is made after setting the branch whitelist, so both ntuples use the same electron and generator branch selection.

~~~python
process.hiElectronsCorrected = process.hiElectrons.clone(
    electrons = "correctedElectrons"
)

process.ggHiNtuplizerCorrected = process.ggHiNtuplizer.clone(
    electronSrc = "hiElectronsCorrected",
    doPhotons = False
)

process.forest += (
    process.hiElectronsCorrected *
    process.ggHiNtuplizerCorrected
)
~~~

The two tree paths are:

| Tree | Electron collection |
| --- | --- |
| `ggHiNtuplizer/EventTree` | Uncorrected |
| `ggHiNtuplizerCorrected/EventTree` | Corrected |

Both trees retain generator matching and generator-particle information. The generator branches are consequently duplicated between the two ntuples; common event, track, rho and jet trees are not duplicated by this design. Verify tree entry alignment and event identifiers before comparing corresponding electrons. Generator matching can itself depend on reconstructed momentum.

### Reduce unnecessary processing

The muon sequence and muon analyzer are unscheduled, but their configuration definitions are retained for subsequent muon production. Schedule the rho sequence independently, since the heavy-ion electron information producer requires it. Disable photon processing in both local and CRAB configurations and remove the photon branch whitelist entries. Keep the CS jets at R = 0.2, 0.3 and 0.4.

The choice to omit photon branches was checked against the earlier CMS Z+jet measurement at 5.02 TeV (HIN-15-013). The paper describes standard electron reconstruction and does not specify a separate FSR-photon recovery step; the author also checked the corresponding internal analysis documentation and confirmed the absence of explicit FSR recovery. This is distinct from recovery of collinear radiated energy by electron superclusters. The present forests cannot support a later explicit reconstructed-photon recovery study without additional inputs or reforesting.

### Branch selection

The available branches were inspected in the constructor of `ggHiNtuplizer.cc` and compared with the previous whitelist. The final committed whitelist retains 60 names: 4 event fields, 40 electron fields and 16 generator fields (including working-point branches and counts). The previous whitelist had 69 names including 9 photon fields. These counts do not measure storage savings, and some potential branches depend on module flags.

Among the omitted electron quantities are additional track and impact-parameter errors, shower-shape variables, H/E, inverse E/p and track–cluster matching variables. They may be useful for diagnosing calibration or identification changes. The final whitelist was not expanded to include them. Some heavy-ion MVA input quantities are computed inside the producer rather than saved directly. Revisit this decision before full production if the pilot exposes a need for more detailed diagnostics.

### Historical pilot CRAB settings

> [!NOTE] Superseded operational recipe (2026-12-17)
> The settings and commands below describe the pinned pilot configuration only. The full MC campaign now uses the generalized sequential driver; for new submissions or resuming existing partitions, see [[PhD/Projects/PbPb23 Z+jet Production Workflow|PbPb23 Z+jet Production Workflow]]. Do not apply these historical submission commands to the latest development branch.

The pilot uses the same foresting PSet for all three MC samples. File-based splitting with one input file per job is used. Set `totalUnits` explicitly to the requested file count rather than -1, which would process all files. The thread count in the PSet must match the requested CRAB cores.

| Setting | Value |
| --- | --- |
| PSet | `forest_miniAOD_run3_MC_leptons.py` |
| Cores / threads | 2 / 2 |
| Streams | 1 |
| Memory request | 5000 MB |
| Maximum runtime | 1200 min |
| Splitting | FileBased |
| Units per job | 1 |
| PSet maxEvents | -1 |
| Publication | False |

Retrieve the dataset summary with:

~~~bash
dasgoclient --query="summary dataset=$DATASET"
~~~

The two background summaries were obtained during today's session; the DY file count is from the earlier dataset inventory.

| Sample | Dataset files | Dataset events | Requested files | File fraction |
| --- | ---: | ---: | ---: | ---: |
| DYto2L-2Jets | 1942 | 29,444,782 | 194 | 9.99% |
| TT | 679 | 9,977,614 | 68 | 10.01% |
| WWto2L2Nu | 68 | 993,056 | 7 | 10.29% |
| Total | 2689 | 40,415,452 | 269 | — |

The exact input dataset names and request names are in the pinned CRAB scripts. The sample fraction is defined in terms of files, not events; the selected files need not be a random or representative subset.

From the development environment at the pinned pilot revision, the submission commands were:

~~~bash
cd "$CMSSW_BASE/src/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet"
crab submit -c crab_mc_leptons_DYto2L2Jets.py
crab submit -c crab_mc_leptons_TT.py
crab submit -c crab_mc_leptons_WWto2L2Nu.py
~~~

These commands record the intended recipe. The configuration review was completed, but this log does not establish CRAB task IDs, successful submission or completion of the new jobs. Do not resubmit an already active task. Check existing CRAB task directories and status before running them.

## Observations and results

- The local dual-tree test showed differing electron MVA isolation scores.
- The final committed MC PSet was inspected: both electron paths, the rho sequence and all three jet radii are retained; muon and photon processing are disabled.
- The two background configurations use the intended datasets and file counts. The common PSet and CRAB resource settings are consistent.
- The earlier five-file DY foresting test used a different configuration and produced about 5.87 GB for 65,575 entries (approximately 89.6 kB/event). This is only a provisional storage baseline.

### Production scale and storage

Assuming the requested file fractions approximate the event fractions, the three tasks cover roughly 4.04 million events. The earlier DY event-size baseline gives an aggregate output estimate of about 360 GB. The new dual-electron configuration omits muons and photons and duplicates some electron and generator branches, so its actual event size and CPU/memory requirements must be measured.

The 269 jobs may execute at distributed sites, with output transferred to the designated Tier-3 storage. Job count alone does not determine the instantaneous storage load: concurrent stage-out, transfer throughput, available quota and other users matter. Monitor the first pilot before submitting all other backgrounds. Avoid interpreting theoretical network capacity as measured EOS write bandwidth.

## Interpretation and limitations

The pilot design allows controlled comparisons of corrected and uncorrected electrons on the same events, without rerunning the expensive common foresting stages. It does not establish which calibration prescription is physics-correct. A first invariant mass comparison and selection-efficiency study are needed.

The committed configurations were checked statically, not executed remotely during the review. No quantitative comparison of ID or isolation efficiencies, event sizes, runtime, stage-out throughput or final physics yields is available yet. Do not normalize reduced MC using the full generated event count as though all events had been processed: track the sum of generator weights for the processed sample and apply consistent sample cross sections and selection definitions. Verify generator-level flavor definitions before combining inclusive DY with a dedicated DY to tau-tau background.

## Next steps at the time of this log

- [ ] Verify CRAB task status and inspect the first successfully completed outputs for both electron trees, event alignment, branch contents, resource use and compressed size.
- [ ] Confirm the electron energy-calibration, identification and isolation prescriptions with the relevant heavy-ion electron documentation; investigate the separate uncertainty-propagation issue.
- [ ] Extend the existing C++ ROOT TChain/TTreeReader dielectron analyzer incrementally, allowing selection of the corrected or uncorrected tree.
- [ ] Compare the invariant mass and electron pT distributions, including working-point migrations versus centrality, pT and barrel/endcap region.
- [ ] Establish acceptance, ID/isolation and trigger selections, generator-weight normalization and the appropriate luminosity and cross-section convention.
- [ ] Produce the initial data/signal/background invariant mass comparison; expand background foresting after checking resource usage.
- [ ] Keep forest production and analysis development in separate work streams. Defer jet observables and unfolding until the dielectron selection is validated.

## Related notes

- [[Computing/HiForest Output Format|HiForest Output Format]]
- [[Computing/HiForest Setup|HiForest Setup]]
- [[Computing/Trieste Z+jet Analysis Workflow|Trieste Z+jet Analysis Workflow]]
- [[Research Logs/2026-11-25 Reduced-sample Z+jet reproduction|Reduced-sample Z+jet reproduction]]

## References and evidence

- [Upstream lepton configuration update, CmsHI/cmssw PR #437](https://github.com/CmsHI/cmssw/pull/437).
- [Original ggHiNtuplizer implementation](https://github.com/CmsHI/cmssw/blob/f79a8da9e726adf6dfe445996b27657e6450d011/HeavyIonsAnalysis/EGMAnalysis/plugins/ggHiNtuplizer.cc).
- [Dual-electron production commit](https://github.com/EmanueleCoradin/cmssw/commit/d0a2a68b7d2d82778f79bcf9f75004a43528903b).
- [10% signal and threading settings](https://github.com/EmanueleCoradin/cmssw/commit/ae8648c7bb84bea3432d4157ff7b799907a5a8c7).
- [Disable photons in the CRAB PSet](https://github.com/EmanueleCoradin/cmssw/commit/8ec7f8f97cbb8e829220d73715d23cdfa74af023).
- [TT and WW CRAB configurations, pinned final revision](https://github.com/EmanueleCoradin/cmssw/commit/2f61590f8e1863bd525c65d40ae9a552e0d80059).
- CMS, [Study of jet quenching with Z+jet correlations in PbPb and pp collisions at 5.02 TeV](https://arxiv.org/abs/1702.01060), HIN-15-013.
- DAS summaries for TT and WWto2L2Nu and local dual-tree test discussion, 2026-12-01; earlier DY inventory and resource test. Private storage URLs, task logs and internal analysis-note contents are deliberately omitted.
