---
title: "Trigger Prescales"
description: "How L1 and HLT prescales limit trigger rates and determine the effective integrated luminosity of a selected sample."
tags:
  - cms
  - trigger
  - luminosity
  - experimental-methods
date: 2026-12-08
draft: false
---

# Trigger Prescales

A trigger prescale deliberately reduces the acceptance rate of a trigger path independently of its nominal physics requirements. A prescale factor \(P=10\) retains approximately one out of ten otherwise eligible events; \(P=1\) means no prescaling. Events rejected by one path can still be recorded by another path.

Prescaling is used to keep detector readout, HLT computing and storage rates within their allocated budgets. A lower threshold or looser Level-1 seed can require a larger prescale. Trigger names alone do not determine their rates or prescales.

## Level-1 and HLT

For a path with a single L1 seed and ordinary sequential prescaling, the total prescale is

$$
P_{\mathrm{tot}} = P_{\mathrm{L1}}P_{\mathrm{HLT}}.
$$

Prescale columns can change during a run. Multiple L1 seeds combined with logical conditions require more care; their prescales generally cannot be combined by a simple product.

## Effective integrated luminosity

For a single path, in the simple case above,

$$
\mathcal L_{\mathrm{eff}} = \sum_{\mathrm{LS}\ \mathrm{certified,\ enabled}}
\frac{\mathcal L_{\mathrm{recorded}}^{\mathrm{LS}}}
{P_{\mathrm{tot}}^{\mathrm{LS}}}.
$$

Here LS denotes a luminosity section. Recorded luminosity already accounts for detector deadtime. Trigger availability and actual processed input coverage also matter. Effective luminosity is not the intrinsic efficiency of the trigger's physics selection.

For a signal with cross section \(\sigma\), acceptance \(A\) and reconstruction/selection efficiency \(\epsilon\), the approximate yield is \(N=\mathcal L_{\mathrm{eff}}\sigma A\epsilon\) when the efficiencies can be factored out of the luminosity sum. In general they may depend on kinematics, centrality and running conditions.

For example, two paths with equal physics efficiency and effective luminosities of 0.2 and 1.6 inverse nanobarns differ by a factor of eight in expected signal yield. These are illustrative values, not a CMS measurement.

## Querying prescales and luminosity in CMS

Set up the BRIL Work Suite using the [CMS DAS luminosity exercise](https://cern-cms-das-2023.github.io/short-ex-lumi/setup.html). Set JSON to the appropriate certification file, RUN to a run number and PATH_PATTERN to a trigger family (including version wildcard).

~~~bash
brilcalc lumi -c web -i "$JSON" -u /nb --hltpath "$PATH_PATTERN"
brilcalc trg --prescale -c web -r "$RUN" --hltpath "$PATH_PATTERN"
~~~

The second command reports the active prescale index, HLT prescale, L1 seed logic and L1 prescales where available. For final normalization use the appropriate recommended normtag and the certification intersected with processed coverage. Inspect individual trigger families; do not sum overlapping trigger luminosities to obtain the luminosity of an OR. Disjoint versions of the same path can be summed after checking their coverage.

## Implications for analysis design

Compare effective luminosities before committing to expensive data processing. Verify trigger efficiency and scale factors with an independent reference or suitable tag-and-probe method. An overlap measured in a sample selected by another trigger is conditional on that selection and does not establish absolute efficiency.

## References

- [CMS guide on luminosity calculation and trigger prescales](https://opendata.cern.ch/docs/cms-guide-luminosity-calculation)
- [CMS DAS luminosity short exercise](https://cern-cms-das-2023.github.io/short-ex-lumi/setup.html)
