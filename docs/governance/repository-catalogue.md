---
title: Repository Catalogue
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Repository Catalogue

The PlatformOne foundation starts with only the repositories needed to establish the platform operating model.

| Repository | Purpose | Primary owner | Visibility | Status |
| --- | --- | --- | --- | --- |
| `.github` | Organisation profile, default community health files, issue templates, PR template, and reusable workflow entry points. | PlatformOne | Public | Foundation |
| `platformone-docs` | Public-facing and internal-friendly PlatformOne documentation, standards, templates, roadmap, and evidence index. | PlatformOne | Public | Active |
| `platformone-architecture` | Architecture decision records, diagrams, reference architectures, and platform design notes. | PlatformOne | Public | Foundation |
| `platformone-local-lab` | Local development and demo lab for validating PlatformOne workflows before cloud deployment. | PlatformOne | Public | Foundation |
| `platformone-terraform-modules` | Reusable Terraform modules for platform infrastructure. | PlatformOne | Public | Foundation |
| `platformone-terraform-live` | Environment-specific Terraform compositions and state layout. | PlatformOne | Private | Foundation |
| `platformone-cluster-bootstrap` | Cluster bootstrap automation for base Kubernetes platform components. | PlatformOne | Private | Foundation |
| `platformone-gitops` | GitOps configuration, environment overlays, and deployment coordination. | PlatformOne | Private | Foundation |
| `platformone-security` | Security standards, controls, threat models, policy checks, and evidence helpers. | Security | Private | Foundation |
| `platformone-observability` | Observability standards, dashboards, alerts, SLO examples, and telemetry conventions. | SRE | Public | Foundation |
| `platformone-sre` | SRE operating model, runbooks, incident process, reliability reviews, and postmortem examples. | SRE | Public | Foundation |

## Repository Naming

- Foundation repositories use the `platformone-` prefix.
- Names describe the lifecycle boundary, not a technology implementation detail.
- Product repositories should use product names only when the product is active.
- Experimental repositories should include a clear lifecycle marker such as `lab`, `spike`, or `sandbox`.

## Visibility Rules

- Public repositories may contain standards, examples, documentation, reusable modules, and non-sensitive reference implementations.
- Private repositories contain environment-specific infrastructure, deployment state layout, secrets-adjacent configuration, security evidence, and operational details.
- No credentials, tokens, private keys, customer data, production inventory, or sensitive network details are committed to any repository.
- Public repositories must be reviewed for public suitability before first push and before major documentation expansions.

