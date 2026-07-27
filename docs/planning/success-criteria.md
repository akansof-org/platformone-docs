# Akansof PlatformOne Success Criteria

**Document status:** Draft  
**Project:** Akansof PlatformOne  
**Organisation:** Akansof  
**Document owner:** Akansof PlatformOne  
**Related documents:** `project-charter.md`, `scope.md`  
**Last reviewed:** 2026-07-27  

---

## 1. Purpose

This document defines how success will be measured for Akansof PlatformOne.

It converts the project charter and scope into observable, testable and evidence-backed outcomes.

The project is not successful merely because tools are installed or workloads appear healthy. Success requires that the platform can be:

- Understood
- Recreated
- Used
- Tested
- Operated
- Recovered
- Documented
- Demonstrated
- Explained honestly

---

## 2. Success Model

PlatformOne success is measured across five dimensions:

```text
Understanding
    +
Implementation
    +
Operational proof
    +
Documentation
    +
Narration
```

A capability is incomplete when one or more of these dimensions is missing.

Examples:

- Installation without understanding is incomplete.
- Configuration without testing is incomplete.
- Testing without evidence is incomplete.
- Evidence without documentation is difficult to use.
- Work that cannot be explained confidently is not portfolio-ready.

---

## 3. Status Definitions

Every major capability must use one of the following status labels.

| Status | Meaning |
|---|---|
| Planned | The capability is listed but no research or implementation has begun |
| Researched | Official sources and alternatives have been reviewed |
| Designed | Architecture, ownership and decisions are documented |
| Implemented | The capability works in at least one intended environment |
| Tested | Normal operation has been verified |
| Failure-tested | A relevant failure has been introduced and recovered |
| Demonstrated | Reproducible evidence or a demo exists |
| Portfolio-ready | Public documentation is polished, sanitised and reviewed |

A capability must not be described publicly at a higher status than the available evidence supports.

---

## 4. Overall Project Success

Akansof PlatformOne will be considered successful when all of the following are true:

- The project purpose, scope, ownership and non-goals are documented.
- The Akansof organisation and repository structure is clear.
- The laptop environment can be recreated from version-controlled sources.
- At least one flagship application follows the complete PlatformOne onboarding path.
- Application deployment is GitOps-managed.
- Platform and product ownership are visible.
- Observability supports diagnosis using metrics, logs and traces.
- At least one meaningful SLO and alert exist.
- At least one controlled incident has been detected, mitigated and documented.
- At least one stateful workload has a tested backup and restore process.
- Security controls are integrated into normal delivery.
- Cost controls and cost evidence exist.
- At least one selected AWS capability has been validated safely.
- Public documentation clearly distinguishes planned and completed work.
- A recruiter or engineer can understand the project without private guidance.
- The project can be explained from business purpose through architecture, operation, failure and recovery.

---

# 5. Governance and Project-Control Criteria

## 5.1 Required documents

Success requires completed and reviewed versions of:

- `project-charter.md`
- `scope.md`
- `success-criteria.md`
- `non-goals.md`
- `glossary.md`
- Implementation action roadmap
- Organisation structure plan
- Documentation plan
- Architecture Decision Record index

## 5.2 Acceptance criteria

- Each document has an owner.
- Each document has a status.
- Each document has a review date.
- Related documents link to each other.
- Conflicting decisions are resolved or recorded.
- Major architectural decisions have ADRs.
- Current work is separated from future target-state work.
- Scope changes follow a documented process.

## 5.3 Evidence

- Published Markdown files
- ADR index
- Current-status page
- Milestone review records
- Git history showing review and revision

---

# 6. Organisation and Ownership Criteria

## 6.1 GitHub organisation

Success requires:

- `akansof-org` is created or fully designed if creation is temporarily blocked.
- The organisation profile explains Akansof and PlatformOne.
- Initial GitHub Teams are defined.
- Repository naming follows the agreed prefixes.
- Public and private repository rules are documented.
- Foundation repositories are created.
- CODEOWNERS exists where ownership review is required.
- Pull-request standards are documented.
- Reusable workflow ownership is clear.

## 6.2 Ownership traceability

For every active product or platform component, a reviewer must be able to identify:

- Owning team
- Source repository
- Deployment configuration
- Runtime namespace
- Documentation
- Dashboard
- Alert owner
- Runbook
- Cost centre

## 6.3 Evidence

- GitHub organisation profile
- Team map
- Repository catalogue
- CODEOWNERS files
- Access matrix
- Backstage ownership entries when available

---

# 7. Laptop Workspace Criteria

Success requires:

- The Akansof workspace is organised under `~/akansof/`.
- Repositories are grouped by purpose.
- The root folder is not one large Git repository.
- Temporary and generated files are outside source repositories.
- Runtime files and backups are separated from code.
- Major folders contain short README files.
- A VS Code workspace can open only the current milestone repositories.
- Sensitive material is not committed.
- Archived work is clearly separated from active work.

## Evidence

- Workspace tree
- Root README
- Example `workspace.code-workspace`
- Secret-scan result
- Repository inventory

---

# 8. Documentation Success Criteria

## 8.1 Discoverability

A reader must be able to find:

- What PlatformOne is
- Who owns it
- Current status
- Architecture
- Active products
- Repositories
- Implementation roadmap
- Runbooks
- SLOs
- Evidence
- Demos

## 8.2 Documentation quality

Each active repository must have:

- Purpose
- Status
- Ownership
- Local setup
- Validation
- Deployment
- Operations
- Security
- Cost
- Documentation links
- Upstream attribution where relevant

## 8.3 Documentation as code

Success requires:

- Markdown linting
- Broken-link checking
- Static-site build validation
- Secret scanning
- Review metadata for significant documents
- Version-controlled diagram sources
- No unexplained screenshots
- No duplicate source-of-truth documents

## 8.4 Evidence

- Published documentation site
- Passing documentation CI
- Repository README audit
- Broken-link report
- Documentation health report

---

# 9. Local Kubernetes Criteria

## 9.1 Reproducibility

Success requires:

- The k3d cluster can be created from documented sources.
- The cluster can be deleted completely.
- The cluster can be rebuilt without relying on hidden manual changes.
- Local registry integration works.
- Ingress works.
- Local storage works.
- Cluster health can be checked.
- Resource profiles are documented.

## 9.2 Understanding

You must be able to explain:

- Why k3d was selected
- How k3d differs from kind
- How the local cluster is networked
- How images reach the cluster
- How ingress reaches services
- Where persistent data is stored
- Which parts differ from EKS

## 9.3 Failure proof

At least one cluster-level failure must be tested, such as:

- Cluster deletion and rebuild
- Node removal
- Registry unavailability
- Storage failure
- Ingress failure

## 9.4 Evidence

- Creation log
- Rebuild report
- Architecture diagram
- Resource baseline
- Failure-test report
- Demo or transcript

---

# 10. Kubernetes Governance Criteria

Every active product namespace must have:

- Product label
- Environment label
- Owner label
- Cost-centre label
- ResourceQuota
- LimitRange
- RBAC
- Default-deny NetworkPolicy
- Approved ingress and egress rules
- Security admission baseline
- Observability discovery
- GitOps ownership metadata

## Policy success

At least one unsafe configuration must be:

- Detected
- Blocked or reported
- Explained
- Corrected
- Captured as evidence

## Evidence

- Namespace manifest
- Policy test
- RBAC review
- Network-policy test
- Resource-governance report

---

# 11. Infrastructure-as-Code Criteria

## 11.1 Terraform module quality

Each active module must have:

- Clear purpose
- Inputs
- Outputs
- Example usage
- Validation
- Formatting
- Security scan
- Cost considerations
- Ownership
- Versioning approach

## 11.2 Live configuration quality

Success requires:

- Environment separation
- State separation
- Backend design
- No committed state files
- No committed secrets
- Plan review
- Apply approval model
- Destruction procedure
- Cost estimate where supported

## 11.3 Evidence

- Passing Terraform validation
- Plan output
- Security scan
- Cost estimate
- Module test
- ADR for state structure
- Cleanup report for applied resources

---

# 12. AWS Architecture Criteria

The AWS target design must clearly define:

- Organisation root
- Organisational units
- Account purposes
- Management-account restrictions
- Security Tooling account
- Log Archive account
- Shared Services account
- Platform Sandbox account
- Product account boundaries
- IAM Identity Center groups
- Permission sets
- GitHub OIDC roles
- Tagging
- Budgets
- Region policy
- Network strategy
- Terraform state strategy

## Success does not require

- Every account to be created
- Every service to run
- Permanent EKS
- Full paid security-service activation

## Evidence

- AWS organisation diagram
- Account catalogue
- IAM model
- Terraform plans
- SCP examples
- Cost notes
- Target-versus-active environment table

---

# 13. CI Success Criteria

Every active application repository must have a CI path that covers the checks appropriate to that repository.

Possible checks include:

- Formatting
- Linting
- Unit tests
- Integration tests
- Container build
- Container scan
- SBOM generation
- Helm validation
- Kubernetes policy validation
- Documentation validation
- Release metadata

## Success requires

- A failing change is rejected.
- A successful change produces traceable output.
- Images use immutable tags.
- CI output identifies the source commit.
- Reusable workflows are used where practical.
- CI permissions follow least privilege.
- Secrets are not stored as long-lived AWS keys.

## Evidence

- Successful pipeline
- Failed pipeline
- Scan output
- Image digest
- Commit-to-image trace
- Reusable workflow link

---

# 14. GitOps Criteria

## 14.1 Desired-state control

Success requires:

- Git is the declared source of truth.
- Argo CD manages the active application.
- AppProject boundaries exist.
- Repository and namespace destinations are restricted.
- Environment values are version-controlled.
- Manual cluster drift is detected.
- Invalid configuration creates visible failure.
- Recovery steps are documented.

## 14.2 Promotion

Before Kargo is considered successful:

- A version can move through defined stages.
- The promoted image is traceable.
- Verification is recorded.
- Production-like promotion requires approval.
- A rollback target is known.

## Evidence

- Argo CD application health
- Drift demonstration
- Failed sync evidence
- Recovery runbook
- Kargo promotion history when active
- Release trace from commit to environment

---

# 15. First Flagship Product Criteria

ShopEase is the initial flagship product unless changed through an ADR.

Success requires:

- Product team and ownership are defined.
- Related repositories exist.
- Upstream source and licence are documented.
- Critical user journey is defined.
- Product architecture is documented.
- CI builds and validates the application.
- Images are immutable and scanned.
- Deployment occurs through GitOps.
- Health checks exist.
- Resource requests and limits exist.
- Network policies exist.
- Observability is active.
- At least one SLO exists.
- At least one alert exists.
- The alert links to a runbook.
- A bad release is tested.
- Rollback is tested.
- An incident and postmortem are documented.
- A recruiter-friendly case study exists.

## Evidence

- Product overview
- Architecture diagram
- CI records
- GitOps records
- Dashboard
- SLO
- Alert
- Runbook
- Incident
- Postmortem
- Rollback evidence
- Demo

---

# 16. Observability Criteria

Success requires coverage of:

- Metrics
- Logs
- Traces
- Dashboards
- Alerts
- Service ownership

## Minimum proof

For at least one critical user journey:

- User impact is measurable.
- A meaningful SLI exists.
- An SLO is documented.
- A dashboard displays relevant signals.
- An alert detects a symptom.
- Logs support diagnosis.
- A trace supports request-path analysis.
- High-cardinality risks are considered.
- Retention is documented.

## Evidence

- Grafana dashboard
- Prometheus query
- Loki query
- Tempo trace
- Alert notification
- Telemetry architecture
- Retention decision

---

# 17. SRE and Reliability Criteria

## 17.1 SLI and SLO

At least one core product must have:

- Defined critical user journey
- Exact SLI
- Measurement source
- SLO target
- Rolling window
- Exclusions
- Error-budget policy
- Burn-rate or equivalent alerting approach
- Review date

## 17.2 Incident response

At least one controlled incident must include:

- Detection
- Severity
- Timeline
- User impact
- Mitigation
- Recovery
- Evidence
- Corrective actions

## 17.3 Postmortem

The postmortem must include:

- Root cause
- Contributing factors
- What went well
- What did not go well
- Where the system was lucky
- Action owners
- Action status
- Reliability learning

## 17.4 Toil

At least one repeated manual task must be:

- Identified
- Measured or described
- Reduced through automation or redesign
- Documented

## Evidence

- SLO document
- Alert
- Incident record
- Postmortem
- Toil register
- Automation change
- Reliability review

---

# 18. Stateful-System Criteria

At least one stateful product must demonstrate:

- Data-store inventory
- Backup scope
- Backup process
- Restore into a clean environment
- Application-level verification
- Measured restore duration
- Stated RPO
- Stated RTO
- Dependency recovery order
- Failure handling
- DR report

## Success requires

A backup file existing is not enough.

The restored application must be tested for correctness.

## Evidence

- Backup record
- Restore runbook
- Restore log
- Verification result
- Measured RTO
- Achieved RPO statement
- DR test report
- Recovery demo

---

# 19. Security Criteria

## 19.1 Platform security

Success requires:

- Secret scanning
- Container scanning
- Infrastructure scanning
- Admission policy
- RBAC
- Network policy
- Namespace isolation
- Secrets outside Git
- Least-privilege CI access
- Vulnerability-management process

## 19.2 Product security

At least one sensitive-domain product must have:

- Data classification
- Threat model
- Access-control matrix
- Audit-event requirements
- Secret boundaries
- Network boundaries
- Security runbook
- Residual-risk record

## 19.3 Failure proof

At least one unsafe deployment must be blocked or reported.

At least one unauthorised access path must fail.

## Evidence

- Scan results
- Policy violation
- Threat model
- RBAC test
- Network-policy test
- Security exception if used
- Remediation record

---

# 20. Secrets-Management Criteria

Success requires:

- No real secret values in Git.
- Development examples contain placeholders only.
- Secret paths are separated by product and environment.
- Access is scoped.
- Secret injection is documented.
- A missing or expired secret failure is tested.
- Recovery is documented.
- Public documentation contains no active secret references.

## Evidence

- Secret scan
- Sanitised configuration
- Access model
- Failure test
- Rotation or replacement report

---

# 21. Cost-Governance Criteria

Success requires:

- Required AWS tags are defined.
- Required Kubernetes cost labels are defined.
- Terraform cost estimation is integrated where possible.
- Laptop resource use is measured.
- At least one product cost model exists.
- Shared-platform cost allocation is documented.
- AWS resources have expiry or teardown controls.
- AWS cleanup is verified.
- Cost risks are documented.
- Local, homelab and AWS approaches are compared honestly.

## Evidence

- Tagging standard
- Cost estimate
- Local resource report
- Product cost model
- Cleanup checklist
- Destruction evidence
- Actual AWS cost review when available

---

# 22. AWS Validation Criteria

At least one real AWS validation scenario must be completed.

Preferred progression:

1. IAM or STS
2. GitHub OIDC
3. ECR
4. S3
5. Secrets Manager
6. RDS recovery
7. Ephemeral EKS

For each executed scenario, success requires:

- Objective
- Official pricing review
- Cost estimate
- Architecture
- Test plan
- Time limit
- Execution evidence
- Teardown
- Independent cleanup verification
- Cost review
- Lessons
- Production differences

No AWS scenario is complete while paid resources remain unintentionally active.

---

# 23. Homelab Criteria

The homelab is successful when:

- Hardware is inventoried.
- Network design is documented.
- Kubernetes distribution is selected through an ADR.
- Cluster configuration is version-controlled.
- GitOps deploys selected services.
- Storage and backup are documented.
- Private access is used.
- At least one application migrates successfully.
- At least one node or cluster failure is tested.
- Recovery is demonstrated.
- Capacity and electricity use are documented.

The homelab is a later success criterion and is not required for the earliest laptop capstone milestone.

---

# 24. Backstage and Developer-Experience Criteria

Backstage is successful when:

- Active systems are listed.
- Ownership is visible.
- Source repositories are linked.
- Documentation is linked.
- Deployment status is linked.
- Dashboards are linked.
- Runbooks are linked.
- At least one golden path exists.
- A small test service can be onboarded through the path.
- The path reduces manual work.
- Limitations are documented.

Backstage is not successful merely because the user interface loads.

---

# 25. Product-Portfolio Criteria

The project does not require every product to be completed before the first portfolio release.

## Minimum core portfolio

The minimum recruiter-ready portfolio must include:

- ShopEase as a complete flagship application
- One stateful application
- One security-focused application or case study
- One event-driven or performance-focused case study
- One AWS validation report

## Each additional product must add

- A new workload pattern
- A new reliability challenge
- A new security challenge
- A new operational skill
- Or a new business domain

A product should not be added merely to increase repository count.

---

# 26. Open-Source Attribution Criteria

For every upstream application:

- Project name is stated.
- Upstream repository is linked.
- Licence is stated.
- Version or commit is recorded.
- Fork or release strategy is stated.
- Akansof modifications are listed.
- Platform work is distinguished from upstream authorship.
- Upgrade approach is described.

Public portfolio language must not imply that Akansof authored the upstream application.

---

# 27. Performance and Capacity Criteria

At least one product must have:

- Baseline test
- Defined workload
- Test environment
- Duration
- Bottleneck analysis
- Resource measurements
- Capacity conclusion
- Safety margin
- Cost implication
- Next experiment

Claims must distinguish:

- Observed result
- Estimated result
- Production recommendation

No benchmark claim may exceed the tested environment or workload.

---

# 28. Recruiter Portfolio Criteria

## 28.1 Public access

Recruiters must be able to access:

- Portfolio start page
- GitHub organisation profile
- PlatformOne overview
- Architecture
- Repository catalogue
- Case studies
- Skills-to-evidence matrix
- Demos
- Current status

without organisation membership.

## 28.2 Five-minute review

Within five minutes, a recruiter should understand:

- What Akansof is
- What PlatformOne is
- What problem it solves
- Your role
- Main technologies
- Flagship product
- Strongest evidence
- Where to go deeper

## 28.3 Technical review

A technical reviewer should be able to trace:

```text
Business problem
  → architecture
  → repository
  → pipeline
  → deployment
  → telemetry
  → incident
  → recovery
  → evidence
```

## 28.4 Public safety

Success requires:

- No secrets
- No active AWS account IDs
- No private IP exposure where unnecessary
- No personal data
- No real regulated data
- No misleading completion claims
- No broken links
- Clear upstream attribution

---

# 29. Narration Criteria

For each major project area, you must be able to give:

## Thirty-second explanation

- Problem
- Decision
- Outcome

## Two-minute explanation

- Problem
- Architecture
- Trade-off
- Evidence

## Ten-minute explanation

- Context
- Alternatives
- Implementation
- Failure
- Recovery
- Security
- Cost
- Production differences
- Lessons

You should be able to answer follow-up questions without reading directly from documentation.

---

# 30. Minimum Viable Platform Success

The minimum viable PlatformOne milestone is complete when:

- Governance documents exist.
- Foundation repositories exist.
- k3d cluster is reproducible.
- Basic namespace and security standards exist.
- Argo CD manages a test workload.
- ShopEase is deployed through GitOps.
- CI builds and scans its images.
- A dashboard exists.
- An SLO exists.
- An alert links to a runbook.
- A controlled failure is recovered.
- An incident and postmortem exist.
- Documentation is navigable.
- Public evidence exists.

---

# 31. Minimum Recruiter-Ready Success

The first recruiter-ready release is complete when:

- Public start page is published.
- Akansof organisation profile is clear.
- PlatformOne architecture is readable.
- ShopEase case study is complete.
- One stateful recovery case study exists.
- One SRE incident case study exists.
- One AWS validation report exists.
- One cost report exists.
- Skills-to-evidence matrix exists.
- Repository index exists.
- Current status is honest.
- At least one short demo exists.
- All public links pass validation.
- Public repositories pass a secret scan.
- An unfamiliar reviewer can navigate the portfolio without help.

---

# 32. Advanced Success Criteria

The following represent later maturity and are not required for the first capstone release:

- Persistent homelab platform
- Kargo across multiple products
- Backstage golden paths
- Kafka operations
- Multiple active product environments
- Product-specific AWS accounts
- Short-lived EKS automation
- Multi-node failure exercises
- Capacity and unit-cost reporting
- Advanced chaos experiments
- Service mesh
- Multi-cluster
- Multi-region design

Each advanced capability must satisfy the same model:

```text
Understand
  → design
  → implement
  → test
  → fail
  → recover
  → document
  → demonstrate
```

---

# 33. Unsuccessful Outcomes

The following do not satisfy the success criteria:

- Tools installed but not used
- Healthy pods with no user-journey validation
- Terraform code that has never been validated
- Backups that have never been restored
- Alerts without runbooks
- Dashboards with no operational purpose
- Screenshots without context
- Repositories with empty or generic READMEs
- Architecture diagrams that do not match implementation
- AWS resources left running accidentally
- Public claims without evidence
- Upstream projects presented as original Akansof applications
- A large tool list with no coherent platform experience
- A demo that cannot be reproduced
- Documentation that only you can navigate
- A system that cannot be explained without a tutorial

---

# 34. Evidence Standards

Every important evidence item should include:

- Evidence ID
- Date
- Environment
- Product or platform component
- Skill demonstrated
- Repository
- Commit or release
- Description
- Result
- Limitations
- Public or private classification

Preferred evidence types:

- Source code
- Configuration
- Test output
- CI run
- GitOps history
- Dashboard
- Query
- Trace
- Incident record
- Postmortem
- Restore report
- Cost report
- Demo recording
- Written narration

Screenshots alone are supporting evidence, not the primary source of truth.

---

# 35. Review and Sign-Off

## Milestone review

Each major milestone must record:

- Objective
- Criteria evaluated
- Evidence reviewed
- Criteria passed
- Criteria not passed
- Risks
- Exceptions
- Next actions
- Decision to continue, repeat or defer

## Review outcomes

| Outcome | Meaning |
|---|---|
| Pass | All required criteria and evidence are complete |
| Conditional pass | Minor issues remain but do not block progression |
| Repeat | Essential learning or operational proof is missing |
| Deferred | The milestone is intentionally postponed |
| Removed | The item no longer belongs in scope |

---

# 36. Success-Criteria Checklist

## Governance

- [ ] Charter approved
- [ ] Scope approved
- [ ] Non-goals defined
- [ ] Glossary created
- [ ] ADR process active
- [ ] Status model used consistently

## Organisation

- [ ] GitHub organisation established
- [ ] Teams defined
- [ ] Repository catalogue published
- [ ] CODEOWNERS applied
- [ ] Ownership traceable

## Laptop platform

- [ ] Workspace organised
- [ ] k3d cluster reproducible
- [ ] Cluster deletion tested
- [ ] Registry works
- [ ] Ingress works
- [ ] Storage works
- [ ] Resource baseline recorded

## Governance and security

- [ ] Namespace baseline applied
- [ ] RBAC tested
- [ ] Network policy tested
- [ ] Admission policy tested
- [ ] Secrets absent from Git

## Delivery

- [ ] Reusable CI active
- [ ] Images immutable
- [ ] Images scanned
- [ ] Argo CD active
- [ ] Drift tested
- [ ] Failed sync tested
- [ ] Rollback tested

## Product

- [ ] ShopEase onboarded
- [ ] Ownership documented
- [ ] Upstream attributed
- [ ] Architecture documented
- [ ] Deployment documented
- [ ] Demo available

## Observability and SRE

- [ ] Metrics available
- [ ] Logs available
- [ ] Traces available
- [ ] Dashboard available
- [ ] SLO defined
- [ ] Alert tested
- [ ] Runbook tested
- [ ] Incident documented
- [ ] Postmortem completed
- [ ] Toil reduction recorded

## Stateful recovery

- [ ] Backup completed
- [ ] Restore completed
- [ ] Application verified
- [ ] RPO stated
- [ ] RTO measured
- [ ] DR report published

## Infrastructure and AWS

- [ ] Terraform structure exists
- [ ] Validation passes
- [ ] Security scan passes or exceptions documented
- [ ] Cost estimate exists
- [ ] AWS architecture documented
- [ ] Real AWS validation completed
- [ ] AWS cleanup verified

## Cost

- [ ] Tagging standard exists
- [ ] Cost labels exist
- [ ] Product cost model exists
- [ ] Cleanup checklist exists
- [ ] Local versus AWS comparison exists

## Portfolio

- [ ] Public start page
- [ ] Organisation profile
- [ ] Architecture
- [ ] Case study
- [ ] Evidence matrix
- [ ] Repository index
- [ ] Current status
- [ ] Demo
- [ ] No broken links
- [ ] No secrets
- [ ] Independent navigation review completed

---

# 37. Related Documents

- `project-charter.md`
- `scope.md`
- `non-goals.md`
- `glossary.md`
- `master-architecture-plan.md`
- `sre-career-roadmap.md`
- `learning-aligned-portfolio.md`
- `zero-cost-build-strategy.md`
- `organisation-structure-plan.md`
- `documentation-plan.md`
- `implementation-action-roadmap.md`
- Architecture Decision Record index
- Evidence index

---

# 38. Approval Record

| Role | Name | Decision | Date |
|---|---|---|---|
| Project owner |  | Pending |  |
| Platform owner |  | Pending |  |
| Security reviewer |  | Pending |  |
| Reliability reviewer |  | Pending |  |
