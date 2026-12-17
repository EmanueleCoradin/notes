---
title: "2026-12-08 — Electron trigger selection investigation"
description: "Trigger-specific luminosity, conditional trigger overlap and HiForest merging validation for heavy-ion dielectron analysis."
tags:
  - research-log
  - cms
  - heavy-ion
  - trigger
  - z-jet
date: 2026-12-08
draft: false
---

# Electron trigger selection investigation

## Research question

How should electron triggers be compared before committing to a full heavy-ion dielectron foresting campaign? Can an existing trigger-selected forest provide a useful preliminary cross-check?

## Context and hypothesis

A lower nominal threshold or a dedicated dielectron path does not necessarily maximize the recorded signal yield. Prescales and path availability can outweigh differences in online physics requirements. See [[Computing/Trigger Prescales|Trigger Prescales]].

## Setup and methodology

Use the 2023 PbPb certification JSON on LXPLUS and the BRIL Work Suite. The existing CMSSW environment did not provide brilcalc; the centrally distributed container setup was used successfully.

~~~bash
source /cvmfs/cms-bril.cern.ch/cms-lumi-pog/brilws-docker/brilws-env
# Set JSON to the appropriate certification JSON before querying.
for path in 'HLT_HI*Ele*' 'HLT_HI*Photon*' 'HLT_HIMinimumBias*'; do
    brilcalc lumi -c web -i "$JSON" -u /nb --hltpath "$path"
done
# Example inspection of the configured prescales in one run:
for path in 'HLT_HIEle20Gsf_v*' 'HLT_HIDoubleEle15Gsf_v*'; do
    brilcalc trg --prescale -c web -r 375483 --hltpath "$path"
done
~~~

Electron and minimum-bias luminosity queries were performed. The photon survey and prescale decomposition remain follow-up checks. The recorded column, rather than delivered luminosity, is the appropriate starting point for the comparison. The preliminary queries used the online normalization; final analysis normalization requires confirmation of the recommended normtag.

For a conditional overlap study:

1. Select opposite-sign offline electron pairs with the chosen kinematic and mass requirements.
2. In the sample selected by a reference trigger, read the decision of each candidate trigger. Resolve run-dependent path versions.
3. Count passing and total candidates, separately for inclusive and analysis-specific phase space.
4. Verify event alignment using run, luminosity section and event number; distinguish missing trigger decisions from valid rejections.

For HiForest, read hltanalysis/HltTree, hiEvtAnalyzer/HiTree and the electron EventTree. Individual file processing avoids assuming that dynamically booked HLT/L1 branches can be merged across menus.

## Observations and results

The investigation identified trigger-specific effective luminosity as an important consideration. The single-electron path with nominal 20 GeV threshold (HLT_HIEle20Gsf) merits investigation alongside the double-electron paths. The detailed analysis counts, luminosity-query outputs and measured overlaps are retained outside this public log pending collaboration review.

A technical issue was observed when merging trees with heterogeneous trigger branch schemas: ROOT reported missing top-level branches during TTree::CopyEntries, and entry-count validation revealed an incomplete merged trigger tree. Processing the original forests separately and validating event identifiers bypassed the merge issue. This is a technical validation, not a measurement of absolute trigger efficiency.

### Technical follow-up — 2026-12-17

The later local data preparation resolved the immediate heterogeneous-schema merging problem by grouping files with identical HLT branch schemas and merging each group separately. Matching tree entry counts were reported for the resulting schema-specific files. This is a structural check, not an independent event-identifier alignment or completeness validation. For the current input-list and validation procedure, see [[PhD/Projects/PbPb23 Z+jet Production Workflow|PbPb23 Z+jet Production Workflow]]. The trigger efficiency and luminosity questions below remain distinct from that technical solution.

## Interpretation and limitations

A conditional overlap measures \(P(B\mid A,\mathrm{offline\ selection})\), not \(P(B\mid\mathrm{offline\ selection})\). The reference trigger can bias the denominator, and prescales or common L1 seeds can correlate decisions. The effective luminosity ratio alone is not a prediction of the final yield unless efficiency and acceptance differences are controlled.

The reason for different prescales must be determined from the actual L1/HLT configuration; a shared prescaled L1 seed is a hypothesis, not a verified conclusion.

## Next steps and open questions

- [ ] Inspect L1 and HLT prescales and menu changes; confirm final luminosity normalization and dataset coverage.
- [ ] Study conditional overlap against electron transverse momentum, pseudorapidity, centrality and boson transverse momentum.
- [ ] Check available heavy-ion electron trigger efficiencies and scale factors, or design an independent reference/tag-and-probe measurement.
- [ ] Independently verify event alignment and dataset coverage for the schema-specific merges; consider a uniform schema if a single merged file is needed.
- [ ] Validate an alternative trigger with a small production before processing the full dataset.
- [ ] Retain the original double-electron sample for cross-checks, accounting for shared events.

## Related notes

- [[Computing/Trigger Prescales|Trigger Prescales]]
- [[Computing/HiForest Output Format|HiForest Output Format]]
- [[Computing/HiForest Setup|HiForest Setup]]

## References

- [CMS DAS luminosity exercise](https://cern-cms-das-2023.github.io/short-ex-lumi/setup.html)
- [CMS guide on luminosity calculation](https://opendata.cern.ch/docs/cms-guide-luminosity-calculation)
- [CMS 2023 trigger documentation, heavy-ion section](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideCalAliTrigger2023#Heavy_Ion_Runs)
- [CMS HIN-19-003, Z boson yields and azimuthal anisotropy in PbPb](https://arxiv.org/abs/2103.14089), a relevant published measurement to consult for the electron trigger and efficiency methodology.
