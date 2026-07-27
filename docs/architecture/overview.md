---
title: Architecture Overview
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Architecture Overview

PlatformOne uses a local-first architecture.

```text
GitHub repositories
  -> CI validation
  -> GitOps desired state
  -> Laptop Kubernetes
  -> Homelab later
  -> Ephemeral AWS validation when needed
```

## Target Layers

- Organisation and governance
- Source control and repository ownership
- Infrastructure as Code
- Kubernetes platform
- GitOps and progressive delivery
- Observability
- Security
- Cost governance
- Documentation and evidence

## Status

The architecture is designed at target-state level. The active implementation is in Stage 1: documentation foundation.

