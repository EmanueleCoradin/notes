---
title: Generalized CRAB MC submission
description: Reusable command for resuming partitioned PbPb23 MC foresting campaigns.
tags:
  - cms
  - crab
  - computing
date: 2026-12-17
draft: false
---

## Resume a campaign

From `HeavyIonsAnalysis/Configuration/test/crabJobs_zjet/` in the configured CMSSW environment:

```bash
source /cvmfs/cms.cern.ch/common/crab-setup.sh

mkdir -p logs

nohup python3 -u submit_mc_sequential.py \
    --sample singleT \
    --first-part 1 \
    > logs/submit_mc_singlet_full.log 2>&1 < /dev/null &
```

This example resumes the single-top campaign from partition 001 (zero-based, inclusive), leaving partition 000 outside the requested range. Existing task directories are monitored rather than resubmitted. The next partition may be released at the default threshold of at most 10% of jobs remaining running or transferring, subject to the scheduler checks; older tails may drain concurrently. Failed jobs are retried after the initial pass.

`nohup` and the background operator allow the driver to continue after shell disconnection; unbuffered Python output is redirected to the log, which is overwritten on launch. Use `tail -f logs/submit_mc_singlet_full.log` to monitor it.

## Campaign compatibility

The generalized driver supports DY, DYto2Tau, TT, singleT, singleTbar, WminusToEminusNu, WminusToMuminusNu, WplusToEplusNu and WplusToMuplusNu. It retains existing request names, manifests, locks, partition indices and configuration-specific environment variables. Preserve the original manifests and CRAB task directories when restarting. Stop any previous driver for the same campaign before launching a replacement.

Use `--prepare-only` to prepare or inspect the partition manifest without submitting jobs. For an existing campaign, do not change its partition size.

## Implementation and validation

- [Generalized driver](https://github.com/EmanueleCoradin/cmssw/commit/06ed2c9e4dc952f13a5500190d3b4ad734a8f45a).
- [Regression tests](https://github.com/EmanueleCoradin/cmssw/commit/02d8845b4b27cda9ba078fa9980dc412b897a4bf).
- [Test mocking correction](https://github.com/EmanueleCoradin/cmssw/commit/61e0bd5291165967599979c080af1e26f262cbfd).

The initial offline run passed 17 of 18 tests; the remaining test exposed a CRAB mocking issue. A test-only correction was committed; the subsequent test result and live execution of the example command have not yet been established.

## Local directory layout

The proposed [CMSSW task-layout change](https://github.com/EmanueleCoradin/cmssw/pull/15) places new CRAB projects under `tasks/` and keeps submission logs under `logs/`. As of 2026-12-17 that PR is open. The command above only needs the generalized driver and a log directory; keep existing CRAB task locations until the layout change has been merged, pulled and tested. The drivers recognize existing top-level projects during migration and reject duplicate project names in both locations. Manifests and locks remain unchanged.

After the layout change is merged, stop local submission drivers, validate the updated offline tests and check recovery paths before moving. In particular, the Prime13 recovery config still references the legacy task directory for its failed-lumisection JSON. Once those dependencies have been addressed, create the directories and move existing local projects and logs without overwriting destinations:

```bash
mkdir -p tasks logs
mv -n -- crab_PbPb23_*/ tasks/
mv -n -- *.log logs/
crab status -d tasks/crab_PbPb23_MC_singleT_v2_full_part001
```

Check for leftover directories or filename collisions and verify CRAB status before restarting. Moving local projects does not move EOS outputs. The relocation and live status check have not yet been validated.
