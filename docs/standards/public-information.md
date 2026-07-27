---
title: Public Information Standard
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Public Information Standard

## Purpose

Define what can be published safely in public PlatformOne documentation.

## Public By Default

- High-level architecture
- Sanitised repository structures
- Platform standards
- Product descriptions
- Synthetic incidents
- Sanitised runbooks
- Cost estimates without private billing details
- Demo scripts
- Evidence that does not expose secrets or private access

## Restricted

Do not publish:

- Real AWS account IDs
- Secret values
- Private keys
- State files
- Internal tokens
- Unredacted billing exports
- Personal information
- Real patient, financial, employee or client data
- Active homelab access details
- Security findings that expose an active weakness

Use placeholders such as `<aws-account-id>`, `<region>`, `<domain>` and `<secret-arn>`.

