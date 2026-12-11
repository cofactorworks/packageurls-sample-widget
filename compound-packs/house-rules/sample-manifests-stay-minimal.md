---
title: Sample manifests stay minimal, valid, and centered on package identity
applies_when:
  - adding or changing a package-manager manifest or sample source file
  - reviewing fixture data for a language ecosystem
tags: [fixtures, package-managers, manifests]
---

Each ecosystem file is fixture data for package identity and manager-specific shape, not a product implementation.
Keep files small, declarative, and representative of the package manager they name.
Do not add dependencies, build scripts, generated artifacts, credentials, or network-specific mutable data unless a task explicitly requires that manager behavior.
Preserve intentional inconsistencies that exercise edge cases, such as the Poetry name in `pyproject.toml`, unless the task is to change that fixture behavior.
