---
title: Documentation Standard
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Documentation Standard

## Purpose

Define how PlatformOne documentation is written, reviewed and published.

## Mandatory Requirements

- Every significant document MUST have front matter.
- Every document MUST have one primary audience.
- Public documents MUST avoid secrets, account IDs and private access details.
- Planned work MUST NOT be described as implemented.
- Upstream applications MUST be attributed.
- Screenshots MUST include date, environment and explanation.
- Runbooks MUST include verification and rollback steps.

## Guide Types

- Tutorial: learning-oriented walkthrough.
- How-to: task-oriented procedure.
- Reference: factual configuration or command material.
- Explanation: reasoning, trade-offs and concepts.

Do not mix all four styles into one long document.

## Validation

Documentation changes should run Markdown lint, link checks, secret scanning and MkDocs build validation.

