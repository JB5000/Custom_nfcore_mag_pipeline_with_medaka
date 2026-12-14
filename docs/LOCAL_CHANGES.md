# Local changes over upstream nf-core/mag

This repository is based on the upstream nf-core/mag pipeline. The
upstream release history stays in `CHANGELOG.md`. This file tracks only
the local changes maintained here, so the value added over upstream can
be reviewed without diffing the whole tree.

## Long-read Medaka polishing

- Module: `modules/nf-core/medaka/` (`main.nf`, `meta.yml`,
  `environment.yml`). Medaka builds consensus sequences and variant
  calls from Nanopore sequencing data, and is used here to polish
  long-read assemblies.
- Module test: `modules/nf-core/medaka/tests/main.nf.test`.
- Wiring: `workflows/mag.nf` includes the module as `MEDAKA`. It only
  runs when `params.run_medaka` is set; long reads are then joined
  with the long-read assemblies and passed to the module.

## How to maintain this file

When a local change touches upstream code, add an entry above with the
changed paths and why the change exists. Pure upstream updates do not
need an entry here.
