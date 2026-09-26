---
type: "Reference"
title: "Home"
description: "Entry point for the stanley50z profile repository wiki and its OpenWiki publication process."
tags: ["repository", "profile", "openwiki"]
---

# stanley50z repository wiki

This is a small GitHub profile repository. Its public content is the profile README, which identifies Sida Cheng's interests in embedded hardware, AI tools, and the OS Keyboard project. OpenWiki pages are generated and reviewed locally; they are published by a separate reviewed commit and push to the native Wiki repository.

Start with [Quickstart](quickstart), then use [Profile](profile) for the public-facing content and [Automation](automation) for local OpenWiki generation and reviewed Wiki publication.

## Repository shape

There is no application source, package manifest, runtime service, schema, API, or test suite in the current checkout. The meaningful tracked content change surface is [`README.md`](https://github.com/stanley50z/stanley50z/blob/main/README.md); local Wiki guidance is in `openwiki/INSTRUCTIONS.md`.

## Source of truth

The README is authoritative for the profile's public content. `openwiki/INSTRUCTIONS.md` defines the local-only documentation workflow and publication boundary; it is control metadata, not application behavior.
