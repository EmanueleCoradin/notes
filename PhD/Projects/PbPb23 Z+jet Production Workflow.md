---
title: "PbPb23 Z+jet Production Workflow"
description: "Current operational guide for 2023 PbPb dielectron foresting, input validation, parallel analysis and data/MC comparison."
tags:
  - cms
  - heavy-ion
  - z-jet
  - crab
  - root
date: 2026-12-17
draft: false
---

# PbPb23 Z+jet Production Workflow

This is the current operational recipe for the PbPb 2023 corrected-electron channel. Dated research logs record earlier configurations and benchmarks; they are not the current submission instructions. The original dimuon workflow remains documented in [[Computing/Trieste Z+jet Analysis Workflow|Trieste Z+jet Analysis Workflow]].

> [!NOTE] Revision and scope
> Commands and defaults were checked against [development revision 3423667](https://github.com/EmanueleCoradin/cmssw/commit/34236676d660707aa6bd90ff2d9f8c4c05fe53d5) on 2026-12-17. This is a technical production recipe, not a fully validated physics measurement. The complete automated workflow and CRAB layout migration were not independently executed in this documentation review.

## 1. Foresting

Use CMSSW `CMSSW_13_2_13`, `el8_amd64_gcc11`, in the EL8 environment. See [[Computing/HiForest Setup|HiForest Setup]]. Check the checkout revision, CRAB credentials, available resources and existing task status before starting anything; commands are not a request to resubmit completed campaigns.

~~~bash
cd "$CMSSW_BASE/src/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet"
source /cvmfs/cms.cern.ch/common/crab-setup.sh
mkdir -p logs
~~~

### Data

The v3 campaign uses the single-electron trigger configuration and the 32 HIPhysicsRawPrime partitions. Choose an inclusive Prime range that actually needs processing (for example 5–11):

~~~bash
nohup python3 -u submit_data_sequential.py --first-prime 5 --last-prime 11 \
    > logs/submit_data_5_11.log 2>&1 < /dev/null &
~~~

Without range arguments the driver covers Prime0–31. It monitors existing task directories, locks each requested Prime, allows a running/transferring tail of up to 10% under its scheduler checks, and overlaps at most two partitions before deferred retries. Do not start overlapping ranges.

### Monte Carlo

The generalized driver handles `DY`, `DYto2Tau`, `TT`, `singleT`, `singleTbar`, `WminusToEminusNu`, `WminusToMuminusNu`, `WplusToEplusNu` and `WplusToMuplusNu`. It uses a persistent sorted file manifest and defaults to 100 input files per task for a new campaign. Diboson samples are not part of this driver; use their dedicated configurations only after checking existing tasks.

~~~bash
# Inspect/create the manifest without submitting jobs:
python3 submit_mc_sequential.py --sample singleT --prepare-only

# Example: resume from partition 001 (0-based and inclusive):
nohup python3 -u submit_mc_sequential.py --sample singleT --first-part 1 \
    > logs/submit_mc_singlet_full.log 2>&1 < /dev/null &
tail -f logs/submit_mc_singlet_full.log
~~~

Omit `--first-part` for partition 000, use `--last-part` for an inclusive end index. The default tail threshold is 10% (running or transferring), poll interval is 600 s and the driver performs one deferred retry round. Unlike the data driver, older MC tails can drain concurrently. Preserve the existing `.*_mc_full_manifest.json` files, task directories and lock files; do not change the partition size of a running or previously started campaign or start a second driver for the same campaign. Use a different log name if an earlier log must be retained.

Sources: [data driver](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/submit_data_sequential.py), [MC driver](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/submit_mc_sequential.py), [data config](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/crab_data_leptons.py).

### Local directories

On the checked development revision the CRAB task directories remain immediately under `crabJobs_zjet/`; the `logs/` directory in the examples is simply a shell redirection destination. [CMSSW PR #15](https://github.com/EmanueleCoradin/cmssw/pull/15) proposes moving task directories into `tasks/`, with legacy-path lookup. Until merged and tested, keep the existing task locations. Before migrating, stop the drivers, preserve manifests, check for collisions and inspect recovery configurations: the Prime13 recovery config still references a top-level `failedLumis.json` path. Never remove task state or lock files just to tidy the directory. Moving local projects does not move remote forest outputs.

## 2. Prepare and validate the analysis manifests

~~~bash
cd "$CMSSW_BASE/src/HeavyIonsAnalysis/Configuration/test/analyze"
~~~

The automated workflow expects these two lists in `samples/`:

| Input | Default manifest |
| --- | --- |
| Data (v3, single-electron HLT) | `samples_PbPb23_DATA_full_v3.txt` |
| DY MC (basket-validated) | `DY_full_basket_validated.txt` |

Do not concatenate forests with differing HLT branch schemas. For data, the reported local solution was to group files with identical schemas, merge separately by group, then check tree entry counts in each output. Keep the unmerged inputs and verify coverage and event identifiers separately; matching entry counts alone do not prove alignment. See [[Research Logs/2026-12-08 Electron trigger selection investigation|trigger investigation]].

For new or recovered inputs, use the [forest validator](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/analyze/validateForest.C) instead of the earlier individual validation macros. The following example assumes separately prepared candidate lists; use a new output prefix on each run to avoid overwriting lists.

~~~bash
root -l -b -q 'validateForest.C("samples/dy_candidates.txt","samples/dy_check",true,true)'
root -l -b -q 'validateForest.C("samples/data_candidates.txt","samples/data_check",false,false)'
~~~

It writes `<prefix>_basket_validated.txt` and `<prefix>_basket_failed.txt`. It checks ROOT open/recovery status, required tree and branch entry counts, and readability of their baskets. The third argument (`isMC`) enables the generator weight check; the fourth (`requireGenJets`) enables generator-jet checks for MC. This validator specifically requires the corrected electron tree and `HLT_HIEle20Gsf_v10`; it is not a generic muon or arbitrary-era validator. Review failures, verify event identities/coverage and provenance, and only then promote a validated list to a workflow manifest. For MC, there is no need to merge all the input HiForests just to accelerate the analysis.

## 3. Run the full Data/DY workflow

From the analysis directory after `cmsenv`, with the input lists and remote access ready:

~~~bash
nohup /usr/bin/time -p bash run_PbPb23_Zee.sh \
    > full_Zee_workflow.log 2>&1 < /dev/null &
tail -f full_Zee_workflow.log
~~~

No list arguments are needed with the checked-in defaults. `bash run_PbPb23_Zee.sh --help` shows optional DATA/DY list arguments and environment overrides. Both DY passes use 32 independent ROOT processes and 32 disjoint shards by default; DATA uses one worker and one shard. Reduce `JOBS` and `SHARDS` if the site resource policy or available memory requires it. For a different data list, supply its appropriate certified recorded luminosity via `LUMI_PB`; the default luminosity and cross-section/nuclear-scaling inputs must be reviewed before physics use.

The [workflow script](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/analyze/run_PbPb23_Zee.sh) runs these stages automatically:

1. Analyze data and unweighted DY; preserve snapshots of their respective manifests throughout the run.
2. Derive rho and vertex-z weights from `MassSelection`, before Z pT and jet selections. The [standard weight derivation](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/analyze/weights_MC/derive_weights_Zll.C) uses the centrality-inclusive rho MC source, makes separate 0–30% and 30–80% payloads, and derives vz shape weights after rho weighting within each class. No separate centrality weighting is used; 80–100% has unity correction.
3. Rerun DY using the same snapshot with the new weights. The [parallel wrapper](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/analyze/run_parallel_Zll.py) and [finalizer](https://github.com/EmanueleCoradin/cmssw/blob/34236676d660707aa6bd90ff2d9f8c4c05fe53d5/HeavyIonsAnalysis/Configuration/test/analyze/finalize_parallel_Zll.py) validate shard coverage and outputs, merge histograms, preserve constant metadata and recalculate efficiencies.
4. Create `stack_raw.root`, `stack_yield_matched.root` and `stack_rhoVzWeighted.root`. The yield-matched stack scales the raw MC to the weighted MC class yields at `MassSelection` for comparison only; it does not alter the raw analysis file.

Outputs, manifest snapshots/checksums, stage logs and shard artifacts are retained in a unique directory under `production_runs/`. Check the final completion message and inspect stage logs and ROOT outputs; a process exit alone is not a physics validation. Use `EXPORT_PDF=1` if PDFs are needed. Do not overwrite or mix outputs across runs.

## 4. Normalization inputs and generator cross sections

As of 2026-12-18, [the normalization registry](https://github.com/EmanueleCoradin/cmssw/blob/6a5fe50a5742f99be658ea1a0924fafe2f82c9ff/HeavyIonsAnalysis/Configuration/test/analyze/normalization.tsv) is the common source of the dielectron workflow defaults and the Zll named stack profiles. The table stores luminosities in pb^-1, per-sample NN cross sections in pb, statistical uncertainties where available, and provenance/status. A `reference_only` entry (e.g. values inherited from the pinned Trieste reference) or a `pending` entry is not an adopted cross section and is rejected by the registry lookups. The legacy Prime012 luminosities remain explicitly estimated; the full v10 electron recorded luminosity is 0.001648488076 pb^-1, subject to checking the actual analyzed certified coverage. Inclusive A² = 43264 is a scaling assumption, not a centrality-dependent correction.

The [workflow](https://github.com/EmanueleCoradin/cmssw/blob/6a5fe50a5742f99be658ea1a0924fafe2f82c9ff/HeavyIonsAnalysis/Configuration/test/analyze/run_PbPb23_Zee.sh) still accepts explicit `LUMI_PB`, `XSEC_PB` and `NUCLEAR_SCALING` overrides. It snapshots and hashes the registry alongside the data and MC manifests, and records the effective inputs in `run.txt`. Explicit-argument stack invocations continue to accept numeric inputs; the older dimuon analyzer and its reference sample table are unchanged.

### Full DY generator cross-section verification (2026-12-18)

Dataset: `/DYto2L-2Jets_MLL-50_TuneCP5_5p36TeV_amcatnloFXFX-pythia8/HINPbPbSpring23MiniAOD-132X_mcRun3_2023_realistic_HI_v9-v3/MINIAODSIM`.

The reported `GenXSecAnalyzer` run on the original MiniAODSIM dataset in CMSSW_13_2_13 processed 29,444,782 events; the user-provided summary gave:

| Quantity | Result |
| --- | ---: |
| Before matching | 3270 ± 1.710 pb |
| After matching and filter | 1999 ± 1.122 pb |
| Filter efficiency | 1.000 |
| Negative event-weight fraction | 0.1335 |
| Wall time | 8891.26 s |

The final cross section is adopted as the nominal generator normalization. Its quoted uncertainty is statistical, not a theoretical cross-section uncertainty. The earlier 20-file estimate (2000 ± 4.160 pb) is consistent. The origin of the pinned Trieste value 2040 pb has not been verified. This is a generator metadata calculation, not a validation of data/MC agreement.

To reproduce, query the full dataset with DAS, retain the sorted manifest, and use the standard [GenXSecAnalyzer configuration](https://github.com/cms-sw/genproductions/blob/master/Utilities/calculateXSectionAndFilterEfficiency/genXsec_cfg.py), with all manifest entries as the PoolSource fileNames list (read from the file inside the Python configuration, rather than passing thousands of paths as one command-line argument), maxEvents=-1, and skipBadFiles=False. Retain the manifest and full output log. Use original MiniAODSIM inputs, not HiForest outputs. The independent computation has not been rerun in this documentation review.

The stack reads the inclusive generator-weight denominator from each analyzed MC sample's metadata. A change to the cross section or luminosity requires only restacking existing analysis outputs, not rerunning event analysis or deriving the rho/vz weights again. Do not mix the normalization of different physical samples before applying their individual scale factors. For diboson and other backgrounds, determine the per-dataset cross sections before adopting their entries in the registry.

## 5. Before interpreting the comparisons

- Check the selected trigger, input coverage, generator-weight sums, metadata, negative weights and normalization inputs.
- Inspect weight support and closure; validate mass-stage and later-stage distributions separately. The current correction is preliminary, not a substitute for electron efficiency/trigger scale factors or a background treatment.
- Retain the exact version, manifest hashes and weight provenance. Check serial/parallel equivalence on representative weighted inputs; automated consistency checks cannot establish event uniqueness or physics correctness.
- The current shell driver is data plus DY signal, not the complete background, unfolding or systematic-uncertainty workflow.

For historical I/O measurements, low-level commands and technical validation, see [[Research Logs/2026-12-17 Parallel Z+jet ROOT analysis and I-O optimization|Parallel Z+jet ROOT analysis and I/O optimization]]. For the initial MC foresting decisions, see [[Research Logs/2026-12-01 Dielectron MC foresting|Dielectron MC foresting]].
