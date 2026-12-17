---
title: "2026-12-17 — Parallel Z+jet ROOT analysis and I/O optimization"
description: "Profile remote HiForest reads, validate file-partitioned analysis against a serial reference, and automate safe merging of the resulting histograms."
tags:
  - research-log
  - cms
  - heavy-ion
  - root
  - computing
  - reproducibility
date: 2026-12-17
draft: false
---

# Parallel Z+jet ROOT analysis and I/O optimization — 2026-12-17

> [!WARNING] AI-generated content — review pending
> This log consolidates the terminal measurements and source-code investigation from 16–17 December 2026. The author should review it before publication. The consolidated commands are based on the observed workflow, not an independently rerun reproduction.

> [!NOTE] Current production recipe (2026-12-17)
> The measurements and commands below are retained as historical benchmarks. For the current 32-worker/32-shard automated Data/DY workflow, MassSelection weight derivation, default manifests and stack production, use [[PhD/Projects/PbPb23 Z+jet Production Workflow|PbPb23 Z+jet Production Workflow]]. The newer `validateForest.C` is the structural and basket-readability check for corrected-electron PbPb23 inputs; equal tree counts alone do not establish event alignment.

## Research question and decision

How can the PbPb 2023 Z+jet dielectron analysis be made faster without changing its selections, relaxing the input validation, or duplicating the several-terabyte signal MC HiForest campaign?

A small fraction of serial wall time was spent on CPU computation. The working hypothesis was that overlapping remote reads across independent processes would be more effective than optimizing CPU instructions or merging all original forests. The adopted approach partitions the file manifest, launches independent ROOT processes with identical analysis settings, merges **analysis outputs** with `hadd`, and explicitly restores or recalculates non-additive objects. It does not merge or modify the original HiForests.

The preceding investigation of heterogeneous HLT schemas in merged data reinforced the importance of preserving per-file validation and friend-tree alignment checks.

## Setup and source provenance

- Environment: INFN Trieste CMS farm, EL8 Singularity, CMSSW `CMSSW_13_2_13`, SCRAM architecture `el8_amd64_gcc11`, ROOT `6.26/11`.
- Analyzer: `HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C` on the personal CMSSW development branch `analysis/zjet/CMSSW_13_2_13/development`.
- Input: PbPb 2023 DY signal MC HiForests read remotely from EOS through XRootD. The full **basket-validated manifest used in these tests** contained 1,936 files and 29,349,150 events; this does not establish completeness relative to all CRAB outputs.
- Smaller tests: one earlier 191-file DY sample (2,753,912 events, 247.48 GB stored) and subsequently the first 192 files of the full manifest (2,775,056 events). They are different manifests and should not be equated.
- Cache factor: `ROOT_TTREECACHE_SIZE=1` for the parallel runs. In this ROOT version the setting is a factor for automatic cache sizing, not a byte count. The original environment had `ROOT_TTREECACHE_SIZE=0` and `ROOT_TTREECACHE_PREFILL=0`. The profiling measurements confirmed actual allocated caches when enabled.
- The analysis requires aligned input trees and retains the generator normalization before the trigger and offline selections. The independent processes receive the same trigger, lepton, jet-matching and weight-file settings, differing only in the disjoint input lists and shard output names.

Relevant revisions in the personal fork:

| Change | Commit |
| --- | --- |
| Deep event-loop, ROOT read and cache profiling | [`9843962`](https://github.com/EmanueleCoradin/cmssw/commit/9843962c88d5a2c5706c7d07aaaf8c114731c320) |
| Fixed generator-weight histogram axis | [`ac79be7`](https://github.com/EmanueleCoradin/cmssw/commit/ac79be7e077452693732a53369278b171a60673d) |
| Automated parallel wrapper and finalizer | [`106b5ee`](https://github.com/EmanueleCoradin/cmssw/commit/106b5ee648d7ae1fa943886ac600924ce532194d) |

Private storage paths, full XRootD URLs, manifests, raw logs, event identifiers, weight-histogram contents and physics distributions are not reproduced here.

## 1. Diagnose the serial performance

### Cache-disabled and cache-enabled tests

The 191-file DY test showed a substantial decrease in ROOT read-call count when enabling the cache. The two runs had different event-weight configurations, so this is not a controlled cache-only comparison.

| Quantity | Cache disabled | Cache enabled |
| --- | ---: | ---: |
| Input validation | 38.44 s | 31.93 s |
| Event loop wall | 502.13 s | 312.24 s |
| Event loop process CPU | 47.11 s | 36.19 s |
| ROOT read calls | 75,431 | 12,191 |
| ROOT bytes read (decimal MB) | 923.88 | 934.20 |
| Mean bytes per ROOT read call | 12,248 | 76,630 |
| Shell wall | 549.859 s | 352.983 s |

All eight inspected tree caches were present at all 191 file-end snapshots when enabled; the observed individual buffer sizes were approximately 30–47 MB. This supported investigating read latency and cache behavior rather than increasing cache capacity indiscriminately. ROOT read-call counters are not a direct count of network requests.

### Full serial DY baseline

The full 1,936-file run used caching, no external event weights and the generator-level jet-matching diagnostic. It processed 29,349,150 events.

| Quantity | Observed value |
| --- | ---: |
| Input validation | 382.283 s |
| Event loop wall | 4,193.89 s |
| Event loop CPU | 374.028 s |
| Event loop CPU / wall | 8.92% |
| Time in first-entry `Next()` calls | 399.543 s |
| Time in other `Next()` calls | 25.584 s |
| Outside `Next()` (body + profiling) | 3,768.76 s |
| ROOT bytes read | 14.267 GB |
| ROOT read calls | 123,877 |
| Shell wall | 4,585.33 s (76.42 min) |
| Shell user / system CPU | 396.58 / 18.47 s |

Much of the event-loop wall time was not process CPU time. Because `TTreeReader` accesses branches lazily, timing `Next()` alone does not capture all I/O. Wall minus process CPU is **not** a direct measurement of I/O wait. The low CPU fraction, remote-read context and improvement when reading concurrently are consistent with a latency-dominated workload. The earlier repeated `TNetXNGFile::ReadKeys` warning was not resolved by these measurements; basket validation and normal input checks remain necessary.

## 2. Establish that file-level parallelism is effective

The first controlled concurrency test used exactly the same 192 input files with identical physics settings (no external event weights, jet matching enabled). Sixteen groups of twelve files were processed with independent ROOT invocations. The timing test preceded the fixed generator-weight histogram change discussed below.

| Quantity | Serial | 16 parallel processes |
| --- | ---: | ---: |
| Input files | 192 | 192 |
| Events processed | 2,775,056 | 2,775,056 |
| Shell wall | 395.87 s | 43.171 s |
| Shell user CPU | 41.24 s | 164.934 s |
| Shell system CPU | 3.04 s | 34.554 s |
| End-to-end throughput | 7,010 events/s | 64,281 events/s |

Measured wall-time speedup: $395.87/43.171 \simeq 9.17$. Parallel efficiency relative to ideal 16-way scaling: approximately 57%. All 16 jobs completed. The summed user and system CPU time divided by wall time was approximately 4.62 CPU cores on average in the parallel run; this is aggregate process CPU usage, not the number of threads allocated or a measured machine-wide CPU load.

Raffaele's pinned reference workflow also uses independent ROOT processes, but parallelizes **systematic variations**, not disjoint input files within one analysis. The PbPb `do_analyze_syst.sh` launches 20 background jobs and waits for them. The script does not invoke HTCondor and does not establish which machine or allocation was used to execute it. See the [reference wrapper](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/analyze/do_analyze_syst.sh#L23-L79).

## 3. Correctly combine the analysis outputs

A naive `hadd` is insufficient because not all ROOT objects represent additive quantities.

- Ordinary `TH1D`, `TH2D` and `TH3D` histograms are additive for disjoint samples, including their squared-weight errors.
- Generator normalization counts and sums are additive. Preserve the denominator from **all** processed events, not only trigger-passing events.
- Configuration parameters such as collision energy and the corrected-electron or jet-matching flags are not additive. ROOT's default numerical `TParameter` merge mode is addition; a 16-way merge demonstrably changed the 5.36 TeV metadata value to 85.76 and the two unit flags to 16. The MC `isData=0` flag remained zero only by coincidence.
- `sampleName` and `inputFileList` must describe the full sample, not the last shard. In the raw merge these described the last shard.
- Selection lists are ordered descriptions to be retained once, after checking equality across shards. All 155 differed from the serial version after the raw merge.
- Efficiency ratios must be recalculated from the **merged** passing and total histograms, rather than summing or averaging ratios. The finalizer reproduces the analyzer's existing `TH1::Divide(pass, total, 1., 1., "B")` operation. This preserves the serial convention, not a new physics/statistical justification of the binomial error prescription for signed weighted events.

### Fix the generator-weight diagnostic binning

The original `Metadata/h_gen_weight` was booked with 400 bins from -2 to 2 and a dynamically extendable x axis. Among the 16 benchmark shards, 13 had final bounds [-8194, 8190] and 3 had [-8190, 8194]. Although widths were equal, the edges were offset by 4, preventing an exact common-bin sum from the stored histograms. ROOT's histogram merge requires compatible axes.

Commit `ac79be7` replaces the dynamic booking with fixed edges:

```cpp
h_gen_weight.SetBins(20000, -10000.0, 10000.0);
```

This produces identical edges across shards and unit-width bins over the chosen range. Weights outside that range are retained in underflow/overflow bins; the independently accumulated scalar normalization is unchanged. Check the flow bins for other MC samples, whose generator-weight scales may differ.

### Regression after the fix

The serial reference and all 16 shards were regenerated with the fixed axis. The first plain `hadd` of these outputs gave 1,235 matching additive histograms, but 96 different efficiency histograms and 155 different selection lists, as anticipated. The numerical configuration and provenance issues above were observed directly. The difference in `sumGenWeights2` between serial and merged accumulation was about $2\times10^{-11}$ relative, consistent with floating-point summation order.

The standalone `finalize_parallel_Zll.py` was then run on the raw merged file and the original shard outputs. The final regression comparison reported:

| Object category | Matching objects |
| --- | ---: |
| Additive histograms | 1,235 |
| Efficiency histograms | 96 |
| Metadata | 22 |
| Selection lists | 155 |
| **Total** | **1,508** |
| Differences | **0** |

The comparison checked path/class inventories, histogram axes including labels, entries, bin contents and errors (including flow bins), ordered selection strings and numerical or textual metadata. The intentional new sample name was checked against its expected value. Floating-point comparisons used relative tolerance `1e-10` and absolute tolerance `1e-7`; integer metadata were exact. This is numerical equivalence of the tested ROOT outputs, not bitwise equivalence or validation of a physics measurement. It does not establish equivalence for all other analyzer configurations.

## 4. Reproducible automated procedure

Run in the configured analysis directory; the wrapper and finalizer are tracked together in the personal CMSSW fork at `106b5ee`. Verify the local revision, required proxy/storage access, free memory and permitted concurrent process count before running. The tests used the local UI-machine workflow, not an HTCondor submission. Confirm current local resource-use policy before increasing concurrency; avoid running multiple large workflows without a global concurrency limit.

```bash
cd "$CMSSW_BASE/src/HeavyIonsAnalysis/Configuration/test/analyze"
git log -1 --oneline
root-config --version
nproc
free -h
uptime
```

The wrapper requires distinct, nonempty input paths and defaults to one group per concurrent worker, split contiguously by file count (not by event count). It chooses unique shard output names, retaining the original sample type semantics. It checks each process exit status, completion log, ROOT integrity and event-count/provenance metadata. It calls `hadd` without `-k`, so failed inputs cannot silently be skipped. The finalizer verifies that the shard manifests exactly partition the full list, checks the object inventories and additive parameters, confirms constant metadata and selection lists across shards, restores them, and recomputes efficiencies from merged numerator and denominator histograms. It writes a new final ROOT file without overwriting an existing one. No serial reference is required in production.

### Reduced-sample reproduction

The original controlled test was performed manually with 16 disjoint jobs and a serial reference. The following recipe uses the committed automated wrapper to reproduce the same partition and configuration; this consolidated reduced-sample invocation has not itself been rerun. Use unique sample names if outputs already exist.

```bash
LIST=samples/DY_full_basket_validated.txt
mkdir -p benchmark_DY
head -n 192 "$LIST" > benchmark_DY/input.txt
wc -l benchmark_DY/input.txt
sort benchmark_DY/input.txt | uniq -d

export ROOT_TTREECACHE_SIZE=1
/usr/bin/time -p root -l -b -q \
  'analyze_HI_TTreeReader_Zll.C("PbPb23","signal_DY_benchmark_fixed_serial","electron","benchmark_DY/input.txt",true,"",true,false,true)'

python3 run_parallel_Zll.py \
  --collision PbPb23 \
  --sample-name signal_DY_benchmark_fixed_P16 \
  --lepton electron \
  --input-list benchmark_DY/input.txt \
  --corrected-electrons --study-jet-matching --jobs 16
```

Check output equality using the regression criteria above (object schema and axes, every content/error including flow bins, entries, metadata and selection text). Verify intended sample-name differences rather than treating them as physics differences. For weighted regressions use identical fixed weight files and analyzer settings for both executions. The finalizer's checks do not replace a serial-versus-parallel regression.

### Historical full-DY benchmark: PtSelection rho/vz weights

The following earlier configuration was actually executed successfully with 24 independent ROOT processes. It is not the MassSelection production default. The relative filenames refer to the author's locally prepared input manifest and masked weight files, with no confidential contents included here. The two reweighting files correspond to the 0–30% and 30–80% classes at Z pT selection; the analyzer applies unity event correction in 80–100% and the same exclusive-class event weights in 0–100%. The original trigger, corrected-electron and jet-matching settings are retained.

```bash
LIST=samples/DY_full_basket_validated.txt
W0=weights_rho_vz_fullDY_PtSelection_Cen0_30_masked.root
W1=weights_rho_vz_fullDY_PtSelection_Cen30_80_masked.root

nohup /usr/bin/time -p python3 run_parallel_Zll.py \
  --collision PbPb23 \
  --sample-name signal_DY_v2_full_IDIso \
  --lepton electron \
  --input-list "$LIST" \
  --corrected-electrons \
  --study-jet-matching \
  --weight-file-cen0-30 "$W0" \
  --weight-file-cen30-80 "$W1" \
  --jobs 24 \
  > analyze_DY_full_rhoVzWeightedByCentrality_parallel24.log 2>&1 < /dev/null &

tail -f analyze_DY_full_rhoVzWeightedByCentrality_parallel24.log
```

The wrapper sets the cache factor to 1 by default. It retains a unique run directory under `parallel_runs/` with `lists/`, `logs/`, `shards/`, `run.json` (configuration and commands), and `merged_raw.root`. The default final output follows the usual analyzer naming convention:

```text
inclusive_PbPb23_signal_DY_v2_full_IDIso_electron_corrected_HLT_rhoVzWeightedByCentrality_jetMatching.root
```

If a serial file with that name already exists, preserve it and specify a distinct `--output` before launch. The wrapper retains intermediates for debugging and reproducibility; review storage usage and only remove them deliberately after validation. If any shard fails, no merge is performed. Do not circumvent validation by passing `hadd -k` or discarding failed shards. A shard with no events passing a required trigger (or no nonempty accepted input) can fail the existing analyzer; regroup such inputs or investigate explicitly rather than changing the selection.

## 5. Observed full-production results

On 2026-12-17 the full weighted run reported:

| Quantity | Value |
| --- | ---: |
| Validated input files | 1,936 |
| Successful shards | 24 |
| Events processed | 29,349,150 |
| Additive parameters validated | 9 |
| Constant metadata restored | 23 |
| Selection lists restored | 155 |
| Efficiencies recalculated | 96 |
| Wrapper wall time (processing + validation + merge + finalization) | 269.85 s |
| Shell wall time | 270.53 s (4.51 min) |
| Aggregate user / system CPU | 724.95 / 84.08 s |

Shell throughput was approximately 108,487 events/s. Aggregate CPU usage corresponded to about 2.99 fully utilized cores on average across the 24 processes. The earlier full serial baseline was 76.42 minutes, so the observed end-to-end wall-time ratio is about 16.95. **This is not a controlled 24-way speedup:** the weighted production run and the earlier serial full run used different event-weight configurations, and load/caching conditions may differ. The controlled 16-process reduced-sample result remains the stronger scaling measurement.

The original HiForests remain on EOS; the procedure reads them in parallel and combines only analysis-level outputs. There was no need to run an expensive full-DY HiForest merge solely to improve this analysis runtime.

## Limitations and next steps

- [ ] Repeat the serial/parallel regression with the same centrality-dependent weights as the full production, including efficiencies and signed-weight error treatment. The full weighted run passed automated structural checks, but was not compared bin by bin against a weighted serial reference in this investigation.
- [ ] Test representative data, dimuon and background configurations before claiming general applicability. Verify input integrity, coverage, HLT schema and alignment independently; neither the wrapper nor manifest partition check proves event-level uniqueness across the source files.
- [ ] Inspect generator-weight underflow/overflow for differently scaled MC samples; change the fixed axis consistently across shards if needed.
- [ ] Check the farm usage policy and measure scaling under comparable storage/cache conditions. The 24-process success is workload- and site-specific, not a recommendation to assume unlimited parallelism. Benchmark 8/16/24 workers on the same input and weight configuration if a true scaling curve is needed.
- [ ] Retain exact manifests, weight-file provenance, commit IDs, and logs privately. The public log contains technical timing and structural regression results, not unpublished physics yields, distributions or CMS-internal material.

## Related notes

- [[Computing/Trieste Z+jet Analysis Workflow|Trieste Z+jet Analysis Workflow]] — original dimuon reference workflow.
- [[Computing/INFN Trieste Computing Farm|INFN Trieste Computing Farm]] — environment, storage and batch-pool context.
- [[Computing/HiForest Output Format|HiForest Output Format]] — input trees and friend alignment.
- [[Research Logs/2026-11-25 Reduced-sample Z+jet reproduction|Earlier reduced-sample reproduction]].

## References and evidence

- [Main Zll macro at the automation commit](https://github.com/EmanueleCoradin/cmssw/blob/106b5ee648d7ae1fa943886ac600924ce532194d/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C).
- [Parallel execution wrapper](https://github.com/EmanueleCoradin/cmssw/blob/106b5ee648d7ae1fa943886ac600924ce532194d/HeavyIonsAnalysis/Configuration/test/analyze/run_parallel_Zll.py).
- [Merged-output finalizer](https://github.com/EmanueleCoradin/cmssw/blob/106b5ee648d7ae1fa943886ac600924ce532194d/HeavyIonsAnalysis/Configuration/test/analyze/finalize_parallel_Zll.py).
- [ROOT 6.26 `TTree` implementation](https://root.cern/doc/v626/TTree_8cxx_source.html), [histogram merging and arithmetic](https://root.cern/doc/v626/classTH1.html), and [numerical metadata merge modes](https://root.cern/doc/v626/TParameter_8h_source.html).
- Local terminal logs from the cache-disabled/enabled tests, the serial and 16-way benchmarks, the regression audit and the 24-way weighted run (summarized above, not committed).
