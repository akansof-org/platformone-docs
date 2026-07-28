---
title: CODEOWNERS Examples
owner: platformone
status: draft
classification: public
last_reviewed: 2026-07-27
---

# CODEOWNERS Examples

Every active repository should include `CODEOWNERS` in the repository root or under `.github/CODEOWNERS`.

## Default Platform Repository

```text
* @akansof-org/platformone

/.github/ @akansof-org/platformone
/docs/ @akansof-org/platformone
/README.md @akansof-org/platformone
```

## Terraform Live Repository

```text
* @akansof-org/platformone

/environments/ @akansof-org/platformone @akansof-org/sre
/modules/ @akansof-org/platformone
/policies/ @akansof-org/security
*.tf @akansof-org/platformone
*.tfvars @akansof-org/platformone @akansof-org/security
```

## GitOps Repository

```text
* @akansof-org/platformone

/clusters/ @akansof-org/platformone @akansof-org/sre
/apps/ @akansof-org/platformone
/policies/ @akansof-org/security
/observability/ @akansof-org/sre
```

## Security Repository

```text
* @akansof-org/security

/controls/ @akansof-org/security
/threat-models/ @akansof-org/security
/evidence/ @akansof-org/security @akansof-org/platformone
```

