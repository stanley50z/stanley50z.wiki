---
type: "Guide"
title: "Quickstart"
description: "Navigate the profile repository, choose the right change surface, and validate documentation or automation changes."
tags: ["quickstart", "navigation", "validation"]
---

# Quickstart

## Map

- [Home](Home) — repository scope and source-of-truth boundaries.
- [Profile](profile) — the public README, its claims, and external project links.
- [Automation](automation) — local OpenWiki generation and reviewed native Wiki publication.

## Task routing

| Intent | Canonical page | Source entrypoint | Focused check | Minimal validation |
|---|---|---|---|---|
| Change the public profile | [Profile](profile) | [`README.md`](https://github.com/stanley50z/stanley50z/blob/main/README.md) | Inspect rendered Markdown and links | Review the README diff and open each changed URL |
| Change wiki generation locally | [Automation](automation) | `openwiki/INSTRUCTIONS.md` | Run the prescribed `openwiki code --init --print` or `--update` command when credentials are available | Review generated Markdown; stop when provider/model/auth is unavailable |
| Publish reviewed Wiki pages | [Automation](automation) | `openwiki/INSTRUCTIONS.md` | Review the Wiki diff and commit | Push the reviewed commit to the native Wiki repository; leave main changes uncommitted |

## Operating boundaries

This checkout has no application runtime or application tests. Do not invent service-level validation. Keep changes focused on the README or reviewed Wiki pages, and preserve the repository's `.git` metadata and `openwiki/INSTRUCTIONS.md`. Main-repository changes remain uncommitted; publish only a separately reviewed commit in the native Wiki repository.

## Backlog

None. The repository is intentionally a profile repository; there are no deferred application domains or APIs to document.
