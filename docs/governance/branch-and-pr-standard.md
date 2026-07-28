---
title: Branch and Pull Request Standard
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# Branch and Pull Request Standard

## Branches

- `main` is the protected default branch.
- Work branches should use `type/short-description`, for example `docs/repository-catalogue` or `infra/bootstrap-kind`.
- Long-lived environment branches are avoided unless a repository has a documented release model.
- Force pushes to `main` are disabled.
- Deleting `main` is disabled.

## Pull Requests

Every pull request should include:

- What changed.
- Why the change is needed.
- How it was validated.
- Risk, rollback, or follow-up notes where relevant.
- Linked issue, ADR, roadmap item, or evidence record when one exists.

## Required Reviews

- At least one approving review is required before merge.
- `CODEOWNERS` review is required for owned paths.
- Security approval is required for authentication, authorization, secrets, network exposure, infrastructure policy, and sensitive data handling.
- SRE approval is required for alerts, SLOs, incident workflows, production operations, and reliability-critical changes.

## Status Checks

Initial required checks should be lightweight:

- Markdown validation for documentation repositories.
- Terraform formatting and validation for Terraform repositories.
- YAML validation for GitOps and workflow-heavy repositories.
- Secret scanning on all repositories.

## Merge Policy

- Squash merge is the default.
- Merge commits may be used for release branches only when the repository documents that model.
- Pull request titles should be written as useful changelog entries.

## Initial Ruleset

Apply a repository ruleset to `main` with:

- Require pull request before merge.
- Require approvals.
- Require review from Code Owners.
- Require status checks once the repository has a validation workflow.
- Block force pushes.
- Block deletions.
- Require conversation resolution.

