---
type: "Operations Guide"
title: "OpenWiki automation"
description: "Local OpenWiki generation, review, and separate native Wiki publication for this profile repository."
tags: ["openwiki", "local-workflow", "documentation", "operations"]
---

# OpenWiki automation

This repository has no application build, deployment service, scheduled CI job, or PR publication flow. OpenWiki generation is local-only. The temporary CLI-created `.github/workflows/openwiki-update.yml`, when present during startup, is generated output and is removed; it is not repository source or a supported publication mechanism.

## Local lifecycle

`openwiki/INSTRUCTIONS.md` defines the local contract: use `OPENWIKI_PROVIDER=openai-chatgpt` and `OPENWIKI_MODEL_ID=gpt-5.6-luna` with saved subscription authentication; run `openwiki code --init --print` initially and `--update` subsequently. Stop if provider, model, or authentication is unavailable. Do not install hooks or automatic infrastructure. Review generated Wiki pages before publication, and keep changes in the main checkout uncommitted.

The documentation working set lives under `openwiki/`. The instruction file is user-authored control metadata and must be preserved; it is not application behavior. The tracked repository source currently consists of `README.md`, which remains authoritative for profile content.

```mermaid
flowchart LR
  Source["README.md and local instructions"] --> Generate["local OpenWiki generation"]
  Generate --> Review["review Wiki pages"]
  Review --> Commit["commit reviewed Wiki changes"]
  Commit --> Push["push native Wiki repository"]
```

*Local generation and review precede a separate reviewed commit and push to the native GitHub Wiki repository.*

## Publication boundary

After reviewing the generated pages, publish them by committing and pushing the Wiki repository separately. Do not commit generated Wiki changes to the main source checkout, and do not describe or install scheduled Actions, credentials, hooks, or pull-request automation for this local-only setup.

## Failure and validation boundaries

Provider, model, or authentication failures are an explicit stop condition. This repository has no application test suite. Validation is therefore limited to reviewing the Markdown diff, checking internal links and Mermaid syntax where used, and opening changed external URLs in the profile README. Do not run application builds, schema migrations, API tests, deployment checks, workflow validation, or broad CI checks: no such source-backed system exists here.
