---
title: "2026-12-02 — DY forest storage comparison"
description: "Compare the measured storage footprint of the dual-electron DY pilot with the nominal Trieste dimuon DY production."
tags:
  - research-log
  - cms
  - heavy-ion
  - hiforest
  - storage
date: 2026-12-02
draft: false
---

# DY forest storage comparison — 2026-12-02

## Objective

Quantify the storage footprint of the 2023 PbPb dielectron DY pilot with corrected and uncorrected electrons stored in the same forest, relative to the existing nominal Trieste dimuon DY production. This comparison informs the decision to scale up the pilot.

## Setup and methodology

Both productions use the 2023 PbPb embedded DYto2L-2Jets MC sample. The electron pilot requests 194 of the 1942 input MiniAOD files, with one file per job. Its configuration is pinned to [commit 2f61590](https://github.com/EmanueleCoradin/cmssw/commit/2f61590f8e1863bd525c65d40ae9a552e0d80059).

The reference production was located using the nominal DY entry in [MC_samples.h, line 33](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/analyze/MC_samples.h#L33). The comparison uses the nominal dimuon forests, not the separate generator-level production.

Storage was measured directly on the INFN Trieste EOS system using `xrdfs ls -l`. For the electron pilot, 191 output ROOT files were listed in the first numbered CRAB output directory. For the reference, the numbered subdirectories were enumerated and the sizes of all ROOT files were summed. File sizes are expressed in decimal GB (10^9 bytes), rather than GiB. Private storage paths are omitted.

The reference measurement can be reproduced with the following command after defining the EOS endpoint and the reference production directory locally:

~~~bash
xrdfs "$EOS" ls "$REF" \
    | grep -E '/000[0-9]+$' \
    | while read -r DIR; do
        xrdfs "$EOS" ls -l "$DIR"
      done \
    | awk '$NF ~ /\.root$/ {s+=$4; n++}
           END {
               printf "Files: %d\n", n
               printf "Total size: %.2f GB\n", s/1e9
               printf "10%% size: %.2f GB\n", s/1e10
           }'
~~~

## Observations

| Quantity | Dielectron pilot | Dimuon reference |
| --- | ---: | ---: |
| Output ROOT files measured | 191 | 1942 |
| Total measured size (GB) | 247.48 | 2524.40 |
| Mean size per output file (GB) | 1.2957 | 1.2999 |
| Size normalized to 194 output files (GB) | 251.37 | 252.18 |

Exactly 10% of the measured reference storage is 252.44 GB. Extrapolating the electron pilot from 191 completed files to its intended 194 files gives 251.37 GB. Normalizing both productions to the same number of files gives a relative difference of approximately -0.32% for the electron pilot. The corresponding full-production electron estimate is approximately 2.52 TB, compared with the measured 2.524 TB of the dimuon reference.

The electron DY task had 191/194 jobs finished at the time of measurement. The three remaining jobs (61, 186, 187) failed with recoverable stage-out error 60324 and an I/O error when closing a transferred file. This does not establish a reconstruction failure or an overload of the destination storage. The TT and WW pilot jobs were reported completed.

## Interpretation

The measured mean output size per file is practically identical between the two productions. This is encouraging: retaining both electron calibration variants has not led to a larger observed aggregate storage footprint per input-file-equivalent at this pilot scale.

The configurations are not identical, however. The reference source specifies one jet radius (R = 0.2) and a dimuon HLT, vertex and loose invariant-mass skim, whereas the electron production retains three jet radii (R = 0.2, 0.3, 0.4), two electron trees, and no corresponding lepton-pair skim. Muon and photon processing are disabled in the electron configuration. The actual correspondence of the reference output files to every setting in the pinned reference configuration has not been independently established.

## Limitations and next steps

- The comparison is based on output file counts and total bytes, not on matched MiniAOD inputs or retained event counts. File-size distributions and event multiplicities can differ.
- The electron full-production size is an extrapolation from the available pilot, not a measurement.
- Equal aggregate size does not establish equal bytes per retained event, tree-level storage efficiency or equivalent physics content.
- Check ROOT file integrity, event counts and per-tree compressed sizes if a more detailed comparison is needed. The unskimmed dimuon generator configuration is another useful reference if its corresponding production can be located.
- Recheck the pilot footprint after recovering the three missing jobs. The current result supports continuing with the analysis rather than introducing further branch reductions solely on storage grounds.

## References

- [Electron pilot configuration](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/forest_miniAOD_run3_MC_leptons.py)
- [Nominal dimuon foresting configuration](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/crabJobs/forest_miniAOD_run3_MC_ZMM.py)
- [Unskimmed dimuon generator configuration](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/crabJobs/forest_miniAOD_run3_MC_ZMM_Gen.py)
- EOS directory summaries and CRAB status supplied by the author on 2026-12-02.
