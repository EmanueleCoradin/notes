---
title: "Heavy-ion underlying-event density (rho)"
description: "Jet-area median background density in PbPb collisions, its CMSSW and HiForest implementation, and the event-average rho used in Z+jet analysis."
tags:
  - physics
  - heavy-ion
  - jet-physics
  - cms
  - cmssw
date: 2026-12-01
draft: false
---

# Heavy-ion underlying-event density (rho)

> [!WARNING] AI-generated content — review pending
> This note is based on inspection of committed source code, not a validation of newly produced ROOT files. The interpretation and implementation should be reviewed before use in a physics measurement.

## Physical meaning

In a PbPb collision, a hard scattering occurs together with a large underlying event. Soft particles can contribute transverse momentum to a reconstructed jet independently of its initiating hard parton. The quantity $\rho$ characterizes the typical transverse-momentum density of this background in the pseudorapidity–azimuth plane.

For a region of effective area $A$ in $(\eta,\phi)$, the simplest area-based approximation is

$$
p_{\mathrm{T,background}}\simeq \rho A.
$$

Jet area is dimensionless (area in angular coordinates), so $\rho$ is conventionally expressed in GeV per unit area. It is not a thermodynamic energy density, a particle multiplicity, or a direct measurement of parton energy loss. The approximation describes the average background; local fluctuations and azimuthal anisotropies can remain. It also does not imply that the analysis jets are corrected by subtracting $\rho A$ directly: constituent subtraction and other reconstruction/calibration procedures have their own implementations.

In heavy-ion events the density can vary with pseudorapidity and collision centrality. More central collisions generally have larger soft-particle activity and therefore larger $\rho$. A median over soft jet candidates provides a robust estimator less sensitive to a few hard jets than an arithmetic mean of their transverse momenta.

## Computation in CMSSW

The implementation inspected here is the Run 3 HiForest configuration in CMSSW_13_2_13. The development source is pinned to commit `2f61590f8e1863bd525c65d40ae9a552e0d80059`; the original Trieste analysis is pinned separately to `24818506602796f751e8665cd31aca601e06f1cb`.

### 1. Cluster PF candidates into kT jets

[HiRecoPFJets_cff.py, lines 59–69](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/RecoHI/HiJetAlgos/python/HiRecoPFJets_cff.py#L59-L69) defines `kt4PFJetsForRho` as a `FastjetJetProducer` with:

| Parameter | Value |
| --- | --- |
| Algorithm | $k_{\mathrm{T}}$ |
| Radius parameter | $R=0.4$ |
| Jet minimum transverse momentum | 0 GeV |
| FastJet area calculation | Enabled |
| Ghost area | 0.005 |

The [HiForest configuration](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/JetAnalysis/python/hiFJRhoAnalyzer_cff.py#L65-L71) changes the input collection to `packedPFCandidates` for MiniAOD. These are estimator jets, not the anti-$k_{\mathrm{T}}$ recoil jets selected for the Z+jet measurement.

### 2. Estimate rho in pseudorapidity intervals

[HiFJRhoProducer.cc, lines 78–168](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/RecoHI/HiJetAlgos/plugins/HiFJRhoProducer.cc#L78-L168) receives the jet collection and produces a vector of background estimates. The finer-bin configuration is [hiFJRhoProducer.py, lines 14–23](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/RecoHI/HiJetAlgos/python/hiFJRhoProducer.py#L14-L23).

The actual algorithm is:

1. Exclude up to the first two encountered jets satisfying $|\eta|<2$ and $p_{\mathrm T}>20$ GeV, and up to the first one satisfying $2<|\eta|<3$ and $p_{\mathrm T}>20$ GeV. This suppresses contamination by hard scatterings; the producer iterates over the input collection rather than explicitly sorting it.
2. Keep the remaining jets within the configured overall eta range and with positive area. Compute $p_{\mathrm T,j}/A_j$ for each accepted jet.
3. For each eta interval $[\eta_i,\eta_{i+1})$, use only jets with axes in $[\eta_i+0.2,\eta_{i+1}-0.2)$. The edge margin is hard-coded to 0.2 in the producer, and is distinct from the jet clustering radius $R=0.4$.
4. Calculate the median of the selected jet densities:

$$
\rho_i=\operatorname{median}_{j\in J_i}\left(\frac{p_{\mathrm T,j}}{A_j}\right).
$$

For an even number of jets, the [median implementation](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/RecoHI/HiJetAlgos/plugins/HiFJRhoProducer.cc#L225-L240) averages the two middle values.

The configured eta edges are

$$
(-5,-4,-3,-2.5,-2,-0.8,0.8,2,2.5,3,4,5),
$$

giving eleven intervals of unequal width. The output vector is initialized to $10^{-6}$; a bin with no accepted jets retains this value. This is a technical default, not a measured physical density.

The producer publishes `mapEtaEdges`, `mapToRho`, `mapToRhoM` and jet diagnostic collections. The mass-density observable $\rho_m$ is separate from the transverse-momentum density.

## Storage in HiForest

The [rhoSequence configuration](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/JetAnalysis/python/hiFJRhoAnalyzer_cff.py#L65-L71) schedules:

```text
packedPFCandidates
  -> kt4PFJetsForRho
  -> hiFJRhoProducerFinerBins
  -> hiFJGridEmptyAreaCalculatorFinerBins
  -> hiFJRhoAnalyzerFinerBins
```

The grid calculator supplies additional corrected density products. However, the `rho` input of [hiFJRhoAnalyzerFinerBins](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/JetAnalysis/python/hiFJRhoAnalyzer_cff.py#L22-L39) is explicitly `hiFJRhoProducerFinerBins:mapToRho`, not one of the corrected products. Flow modulation is disabled in this analyzer configuration.

The analyzer copies the eta intervals and density vectors into its event record ([HiFJRhoAnalyzer.cc, lines 170–179](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/JetAnalysis/src/HiFJRhoAnalyzer.cc#L170-L179)) and creates the tree and branches in [lines 210–230](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/JetAnalysis/src/HiFJRhoAnalyzer.cc#L210-L230).

| ROOT tree | Branch | Meaning |
| --- | --- | --- |
| `hiFJRhoAnalyzerFinerBins/t` | `etaMin`, `etaMax` | Nominal eta interval boundaries |
| Same | `rho` | Raw median transverse-momentum density in each interval |
| Same | `rhom` | Mass-density estimator |
| Same | `rhoCorr`, `rhoCorr1Bin` | Separate corrected density products |
| Same | `ptJets`, `etaJets`, `areaJets` | Accepted estimator jet diagnostics |

The lepton-focused [DATA forest configuration](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/forest_miniAOD_run3_DATA_leptons.py#L115-L120) includes the rho sequence through `muonSequence`, scheduled in the [main forest path](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/forest_miniAOD_run3_DATA_leptons.py#L143-L159). The [MC forest configuration](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/forest_miniAOD_run3_MC_leptons.py#L139-L158) schedules `rhoSequence` directly. Thus the intended density tree is produced independently of whether the lepton channel is electron or muon. Actual files must still be checked.

See [[Computing/HiForest Output Format|HiForest Output Format]] for the organization of event trees and [[Computing/CMS MiniAOD|CMS MiniAOD]] for the upstream format.

## Event-average rho in the Z+jet analysis

The event-average observable is constructed at analysis time rather than read as a precomputed scalar from the rho tree.

The [original dimuon macro](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_ZMM.C#L1326-L1335) and the [current dilepton macro](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L1432-L1441) implement the same calculation:

```cpp
double sum_rho = 0;
double avg_rho = 0;

if (rho) {
  for (unsigned int i = 0; i < rho->GetSize(); i++) {
    if ((*rho)[i] > 0) sum_rho += (*rho)[i];
  }
  if (rho->GetSize() > 0) avg_rho = sum_rho / rho->GetSize();
}
```

For finite values and a nonempty vector,

$$
\langle \rho\rangle_{\mathrm{analysis}}
=\frac{1}{N_\eta}\sum_{i=1}^{N_\eta}\max(\rho_i,0).
$$

Important implementation details:

- Every eta interval receives equal weight despite the unequal widths.
- Nonpositive entries contribute zero to the numerator but are still counted in the denominator.
- Empty producer bins initialized to $10^{-6}$ contribute that small positive value. The average is not normalized by the number of valid bins.
- This is an arithmetic mean of local medians, not the global median of all estimator jets, nor an eta-width-weighted or area-weighted average.
- A missing or empty reader yields zero in this code path; for PbPb validation, missing data should be diagnosed rather than silently interpreted as a physical zero.

For comparison, a width-weighted mean over the nominal eta coverage would be $\sum_i \rho_i\Delta\eta_i/\sum_i\Delta\eta_i$. This is a different observable and is not the definition used here.

### How it is used

In the current full-analysis path:

- [Lines 595–603](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L595-L603): read the rho vector and eta bin edges using `TTreeReaderArray<double>`.
- [Lines 1102–1103](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L1102-L1103): book `h_avg_rho` with 50 bins from 0 to 400 and `h_avg_rho_vs_cen` as a profile against `hiBin` (twice the centrality percentile).
- [Lines 1443–1458](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L1443-L1458): use the event average to look up MC rho weights in the relevant weighting phases.
- [Lines 1661–1697](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L1661-L1697): fill the event-average histogram and profile with the analysis weight after reconstructed-Z selection. The histogram is written by [write_dimuon_histograms](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L2205-L2220); the profile is booked and filled but not written by this helper.
- [Lines 1744–1769](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L1744-L1769): use the local rho in the jet's eta interval for the jet resolution smearing, rather than the event-average rho.

The separate [rho_weight_1.C](https://github.com/cms-ts/cmssw/blob/24818506602796f751e8665cd31aca601e06f1cb/HeavyIonsAnalysis/Configuration/test/analyze/weights_MC/rho_weights_1/rho_weight_1.C#L47-L82) macro reads the data and MC histograms, scales them by reference inclusive integrals, displays the comparison, and constructs a bin-by-bin data/MC weight histogram. It is both a plotting and a reweighting stage; its normalization must not be copied blindly to a differently selected electron sample.

## Implications for the dielectron extension

The rho estimator and averaging definition do not require a change of lepton flavor. What changes is the event population selected by the analysis. Trigger, ID, isolation, kinematic selections and MC weights can alter the rho distributions even when both channels use the same event-level estimator.

The current inclusive mode adds only the lepton tree and returns before the full-analysis rho logic ([chain setup](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L280-L310), [inclusive loop](https://github.com/EmanueleCoradin/cmssw/blob/2f61590f8e1863bd525c65d40ae9a552e0d80059/HeavyIonsAnalysis/Configuration/test/analyze/analyze_HI_TTreeReader_Zll.C#L325-L400)). To extend it, add the finer-bin rho tree as a friend for PbPb files and use a qualified branch name such as `hiFJRhoAnalyzerFinerBins.rho` (with the matching friend name). The electron ntuple also includes a branch named `rho` in the forest configuration; do not assume it represents the same estimator.

For a technical validation, inspect the ROOT tree and branch types, check that the lepton and rho trees have identical event counts and compatible entry ordering, verify the expected eleven intervals and examine the default-bin frequency. The rho tree itself does not store event identifiers, so equal counts alone cannot prove alignment: check the production scheduling and, where possible, independently verify ordering with a controlled sample.

Only after establishing the common observable should selections and channel-specific weighting be introduced for physics comparisons. Preserve the existing dimuon result as a regression reference.

Related: [[Computing/Trieste Z+jet Analysis Workflow|Trieste Z+jet Analysis Workflow]].

## Scope of verification

The source locations and algorithms above were checked against the committed implementations on 2026-12-01. No new forest was produced, no ROOT sample was opened for this note, and the dielectron rho implementation has not been executed or validated here. No unpublished measurement or internal collaboration result is included.
