# delta-docs — Mirror of DELTA's Sphinx documentation

> **Canonical source:** https://gitlab.ethz.ch/meyernic/delta
>
> This repository is a **best-effort GitHub Pages mirror** of the Sphinx-rendered
> documentation produced by the ETH GitLab CI `pages:` job. The actual source
> code, issues, and merge requests live on ETH GitLab.

## What's here

- The `gh-pages` branch is updated by `scripts/mirror_docs.sh` in the canonical
  repository. Each deploy is an orphan-commit force-push containing the byte-for-byte
  Sphinx HTML artifact from the corresponding `main` pipeline.
- The deploy commit message records the source pipeline ID and source commit SHA.

## Where to file issues / MRs

**Not here.** Please use https://gitlab.ethz.ch/meyernic/delta — issues and MRs
on this mirror are intentionally disabled.

## When mirror and canonical disagree

The artifact at the ETH GitLab project is authoritative. The mirror may lag
by one or more `main` pipelines.
