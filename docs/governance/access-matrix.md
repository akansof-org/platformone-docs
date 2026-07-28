---
title: Access Matrix
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Access Matrix

Access is granted to teams. Individual exceptions should be temporary, documented, and removed after the need has passed.

| Repository | PlatformOne | Security | SRE | ShopEase |
| --- | --- | --- | --- | --- |
| `.github` | Maintain | Triage | Triage | Read |
| `platformone-docs` | Maintain | Triage | Triage | Read |
| `platformone-architecture` | Maintain | Triage | Triage | Read |
| `platformone-local-lab` | Maintain | Triage | Maintain | Read |
| `platformone-terraform-modules` | Maintain | Triage | Triage | Read |
| `platformone-terraform-live` | Maintain | Maintain | Triage | No access |
| `platformone-cluster-bootstrap` | Maintain | Maintain | Triage | No access |
| `platformone-gitops` | Maintain | Triage | Maintain | No access |
| `platformone-security` | Triage | Maintain | Triage | No access |
| `platformone-observability` | Triage | Triage | Maintain | Read |
| `platformone-sre` | Triage | Triage | Maintain | Read |

## Role Meanings

| Role | Meaning |
| --- | --- |
| Read | Can view and clone the repository. |
| Triage | Can manage issues and pull requests without pushing code. |
| Maintain | Can manage repository settings that do not require administration and can merge approved work. |
| Admin | Reserved for organisation owners and exceptional delegated repository administrators. |
| No access | No default team access. |

