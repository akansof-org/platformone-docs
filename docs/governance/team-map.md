---
title: GitHub Team Map
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# GitHub Team Map

This map defines the initial GitHub teams for the Akansof PlatformOne foundation.

| Team | GitHub slug | Purpose | Default repository role |
| --- | --- | --- | --- |
| PlatformOne | `platformone` | Owns platform architecture, automation, developer experience, and shared platform repositories. | Maintain |
| Security | `security` | Reviews security-sensitive infrastructure, controls, policy, and evidence. | Triage or Maintain by repository |
| SRE | `sre` | Owns reliability standards, observability, operations readiness, and incident practices. | Triage or Maintain by repository |
| ShopEase | `shopease` | Initial product team used to validate PlatformOne patterns against a product context. | Read or Triage by repository |

## Operating Rules

- Teams are granted access through GitHub teams, not individual users, except for emergency owner access.
- Repository administration is limited to organisation owners and delegated maintainers.
- At least one owning team must appear in `CODEOWNERS` for every active repository.
- Security-sensitive paths require the Security team as a reviewer.
- Operational runbooks, SLOs, incident docs, and observability changes require SRE visibility.

## Naming

Team slugs use lowercase kebab-case where needed. The initial team slugs are expected to be:

- `@akansof-org/platformone`
- `@akansof-org/security`
- `@akansof-org/sre`
- `@akansof-org/shopease`

