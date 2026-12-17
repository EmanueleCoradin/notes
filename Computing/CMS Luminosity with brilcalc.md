---
title: "CMS Luminosity with brilcalc"
description: "CMS DAS tutorial and LXPLUS setup for querying recorded and trigger-specific integrated luminosity."
tags:
  - computing
  - cms
  - luminosity
  - triggers
date: 2026-12-08
draft: false
---

# CMS Luminosity with brilcalc

The [CMS DAS Luminosity Short Exercise — Setup](https://cern-cms-das-2023.github.io/short-ex-lumi/setup.html) is a practical reference for the BRIL Work Suite (`brilws`) and its `brilcalc` command-line tool. The exercise also covers [luminosity queries](https://cern-cms-das-2023.github.io/short-ex-lumi/02-using-brilcalc/index.html), normalization tags and data certification.

## Setup on LXPLUS

The tutorial documents a CVMFS-provided container environment on LXPLUS:

```bash
source /cvmfs/cms-bril.cern.ch/cms-lumi-pog/brilws-docker/brilws-env
brilcalc --version
```

If this setup is unavailable, the setup page also describes installation through `brilconda3`.

## Luminosity queries

Set `JSON` to the path to the appropriate certification JSON. For heavy-ion analyses, the following commands report luminosity in inverse nanobarns:

```bash
brilcalc lumi -c web -i "$JSON" -u /nb
brilcalc lumi -c web -i "$JSON" -u /nb --hltpath 'HLT_HI*Ele*'
```

The first command queries certified luminosity; the second queries individual matching trigger paths, including their prescale effects. Compare the recorded luminosity for each path. Do not treat the sum over overlapping trigger paths as the effective luminosity of their logical OR. For an analysis, also verify the processed lumisection coverage, the appropriate normalization tag and the trigger efficiency.

See the [official CMS BRIL documentation](https://cmslumi.web.cern.ch/) for further options.
