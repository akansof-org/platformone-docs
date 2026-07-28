---
title: Reusable Workflow Strategy
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Reusable Workflow Strategy

The organisation `.github` repository is the home for reusable workflow entry points. Individual repositories keep small local workflows that call those shared workflows.

## Initial Workflows

| Workflow | Purpose | Caller repositories |
| --- | --- | --- |
| `reusable-markdown-check.yml` | Validate Markdown and documentation structure. | `.github`, `platformone-docs`, architecture, SRE, observability, security docs |
| `reusable-terraform-check.yml` | Run Terraform format and validation checks. | Terraform modules and live repositories |
| `reusable-yaml-check.yml` | Validate YAML syntax and common configuration files. | GitOps, workflows, cluster bootstrap |
| `reusable-security-check.yml` | Placeholder for secret scanning, dependency review, and policy checks. | All repositories |

## Design Rules

- Reusable workflows expose stable inputs and avoid repository-specific assumptions.
- Caller workflows stay short and readable.
- Security-sensitive jobs use least-privilege `permissions`.
- Workflows start as placeholders and become enforced checks only after they are reliable.
- Required checks are added to branch protection after the workflow has passed on the default branch.

## Example Caller

```yaml
name: Markdown Check

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  markdown:
    uses: akansof-org/.github/.github/workflows/reusable-markdown-check.yml@main
```

