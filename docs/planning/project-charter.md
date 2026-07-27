# Akansof PlatformOne Project Charter

**Document status:** Draft  
**Project:** Akansof PlatformOne  
**Organisation:** Akansof  
**Project owner:** PlatformOne  
**Document owner:** Akansof PlatformOne  
**Last reviewed:** 2026-07-27  

---

## 1. Project Summary

Akansof is a multi-team software organisation that builds and operates internal products, client systems and lightweight application projects.

PlatformOne is Akansof’s internal developer platform. It provides the shared engineering foundation that product and client teams use to build, test, deploy, observe, secure and operate software consistently.

PlatformOne is not a single application. It is a collection of shared platform capabilities, standards, automation, documentation and operational practices designed to reduce repeated setup work while preserving clear product ownership.

The platform will be developed locally first, moved to a persistent homelab when suitable hardware is available, and validated selectively in AWS through controlled, short-lived demonstrations. The target architecture will remain cloud-ready without requiring continuous cloud expenditure.

---

## 2. Purpose

The purpose of PlatformOne is to create a consistent and reusable engineering foundation for Akansof.

The project will establish shared approaches for:

- Source-control organisation and repository governance
- Infrastructure as Code
- Kubernetes application hosting
- Continuous integration and delivery
- GitOps deployment and environment promotion
- Application and platform observability
- Security controls and policy enforcement
- Secrets management
- Reliability engineering
- Incident response and recovery
- Cost allocation and cost governance
- Developer onboarding and self-service
- Technical documentation and operational reference

PlatformOne should make it easier for Akansof teams to deliver software without requiring each team to design its own infrastructure, pipelines, security model and operational standards from the beginning.

---

## 3. Project Vision

PlatformOne will become a dependable internal platform that enables Akansof teams to deliver and operate software through documented, secure, observable and cost-conscious paved roads.

A product team should be able to onboard an application, deploy it through GitOps, observe its health, respond to failure, recover its state and understand its operating cost without rebuilding the same platform capabilities independently.

---

## 4. Problem Statement

Without a shared platform, each product or client project may develop its own:

- Repository conventions
- Build and deployment workflows
- Kubernetes configuration
- Infrastructure modules
- Access-control patterns
- Monitoring and alerting
- Security controls
- Backup procedures
- Incident processes
- Cost-management practices
- Documentation structure

This duplication creates inconsistency, increases operational effort, makes security and cost harder to govern, and makes systems more difficult to understand and support.

PlatformOne will address this by providing shared standards and reusable capabilities while keeping application and business ownership with product teams.

---

## 5. Platform Users

The primary users of PlatformOne are:

### Product teams

Teams responsible for Akansof-owned products and industry-focused applications.

They use PlatformOne to:

- Build and validate application changes
- Deploy applications
- Promote releases
- Access environments
- View dashboards, logs and traces
- Follow operational runbooks
- Manage product-specific configuration
- Respond to product incidents

### Client-project developers

Developers responsible for smaller client applications and websites.

They use lightweight PlatformOne capabilities appropriate to the size and operational needs of each project.

### PlatformOne team

The team responsible for building, operating and improving the shared platform.

### Security and reliability functions

These functions use PlatformOne standards, policies, telemetry and evidence to support secure and reliable operation across the organisation.

### Portfolio reviewers and recruiters

Public, sanitised documentation and evidence will allow external reviewers to understand the architecture, implementation decisions, operational practices and demonstrated engineering skills.

Recruiters are not operational users of the platform and will not require private organisation access.

---

## 6. Ownership Model

### PlatformOne owns

- Shared cloud and local platform foundations
- AWS organisation and account design
- Reusable Terraform modules
- Kubernetes platform standards
- Cluster bootstrap and shared controllers
- Reusable CI workflows
- GitOps standards and shared configuration
- Progressive-delivery patterns
- Shared observability services
- Platform security guardrails
- Secrets-integration patterns
- Cost-allocation standards
- Developer onboarding templates
- Platform documentation
- Platform runbooks
- Shared-platform incident response

### Product teams own

- Application source code
- Business logic
- Product configuration
- Application tests
- Product documentation
- Product release decisions
- Product-specific SLIs and SLOs
- Product dashboards and alerts
- Product runbooks
- Product data and migrations
- Product-level incident response

PlatformOne may support product teams during incidents without assuming ownership of product business logic.

---

## 7. Operating Model

Akansof will use:

- One GitHub organisation: `akansof-org`
- GitHub Teams, repository naming and CODEOWNERS for ownership boundaries
- A domain-oriented multi-repository model
- Kubernetes as the main application platform
- GitOps as the desired-state deployment model
- Infrastructure as Code for cloud and platform resources
- Shared observability, security and cost-governance standards
- A target multi-account AWS organisation
- Laptop-first development
- A future persistent homelab
- Ephemeral AWS validation for AWS-specific skills and demonstrations

The logical enterprise structure may be designed before every physical AWS account or runtime resource is activated.

---

## 8. Project Objectives

PlatformOne will:

1. Establish a clear Akansof organisation, team and repository model.
2. Create a reproducible local Kubernetes platform.
3. Define reusable application-onboarding standards.
4. Implement GitOps-managed application delivery.
5. Establish secure repository, namespace and environment boundaries.
6. Provide metrics, logs, traces, dashboards and alerting.
7. Introduce SLI, SLO, error-budget and incident-management practices.
8. Support backup, restore and disaster-recovery exercises.
9. Provide reusable infrastructure and CI/CD components.
10. Define and enforce cost-allocation standards.
11. Validate selected AWS capabilities without maintaining unnecessary cloud resources.
12. Provide central, searchable documentation.
13. Produce public, sanitised evidence suitable for technical portfolio review.
14. Support multiple application patterns without creating a separate platform for each product.

---

## 9. Initial Delivery Focus

The project will begin with the smallest complete platform path.

The first implementation focus is:

1. Project governance and documentation
2. GitHub organisation and repository structure
3. Laptop Kubernetes environment
4. Minimum platform bootstrap
5. GitOps delivery
6. One flagship application
7. Observability and reliability
8. Stateful recovery
9. Security and cost controls
10. Selected AWS validation
11. Homelab migration
12. Additional products and advanced laboratories

The project will not attempt to run the full application portfolio simultaneously during the early stages.

---

## 10. Environment Strategy

### Laptop

The laptop is the primary environment for:

- Daily development
- Platform experiments
- Application onboarding
- Failure testing
- Rebuild exercises
- Documentation
- Evidence generation

### Homelab

The homelab will become the persistent local environment for:

- Long-running platform services
- Selected applications
- Multi-node experiments
- Backup and recovery
- Recruiter demonstrations

### AWS

AWS will be used for:

- Architecture and Terraform validation
- IAM and GitHub OIDC demonstrations
- ECR integration
- Selected S3, Secrets Manager and database exercises
- Short-lived EKS demonstrations
- Proof that the local platform model maps to AWS

AWS resources must be budgeted, time-limited, documented and destroyed after use unless there is an approved reason to retain them.

---

## 11. Guiding Principles

The project will follow these principles:

### Platform as a product

PlatformOne will be designed around the needs of its users rather than as a collection of installed tools.

### Local first

A component should work locally before it is considered for AWS.

### Git as the source of truth

Version-controlled configuration and documentation should define the intended platform state.

### Clear ownership

Every repository, namespace, service, alert, runbook and cost centre must have an owner.

### Secure by default

Access, secrets, networking and workload policies should start from restrictive baselines.

### Observable by default

Active services should expose sufficient telemetry for health, performance and failure diagnosis.

### Reliability through learning

Failures will be deliberately introduced, diagnosed, recovered and documented.

### Cost awareness from the beginning

Cost will be treated as an architectural and operational signal, not a later optimisation exercise.

### Documentation as part of delivery

A capability is not complete until its operation, ownership, limitations and evidence are documented.

### Honest status reporting

Planned, designed, implemented, tested and demonstrated work will be clearly distinguished.

---

## 12. Key Deliverables

The project is expected to produce:

- Organisation and repository structure
- Architecture diagrams and decisions
- Laptop Kubernetes platform
- Platform bootstrap and namespace standards
- Reusable CI workflows
- GitOps repository and deployment model
- Progressive-delivery model
- Application-onboarding contract
- Core product deployments
- Observability platform
- SLOs, dashboards and alerts
- Runbooks, incidents and postmortems
- Backup and recovery reports
- Security controls and threat models
- Terraform modules and live environment designs
- AWS validation reports
- Cost models and cleanup evidence
- Homelab migration documentation
- Backstage service catalogue and selected golden paths
- Public portfolio site
- Recruiter evidence matrix
- Demonstration scripts and recordings

---

## 13. Success Measures

PlatformOne will be considered successful when:

- A new application can follow a documented onboarding path.
- The platform can be recreated from version-controlled sources.
- Applications are deployed through GitOps rather than unmanaged manual changes.
- Ownership is visible across repositories, namespaces and documentation.
- At least one product has a complete delivery, observability and rollback path.
- At least one stateful product has a tested backup and restore process.
- At least one controlled incident has produced a runbook and postmortem.
- Security and cost checks are integrated into normal delivery.
- AWS-specific capabilities have documented validation evidence.
- AWS demonstration resources can be created and destroyed predictably.
- The same application model can move between laptop, homelab and AWS targets.
- Public documentation clearly separates implemented work from planned work.
- A recruiter or engineer can understand the project without direct guidance.

Detailed, measurable acceptance criteria will be maintained in `success-criteria.md`.

---

## 14. Constraints

The project operates under the following constraints:

- Continuous AWS runtime spending should be avoided.
- The laptop has limited compute, memory and storage.
- The full platform and all applications cannot run simultaneously.
- Open-source applications must be properly attributed.
- Only synthetic data may be used for financial, healthcare and personal records.
- Public documentation must not expose secrets, account IDs or private access details.
- Implementation should prioritise learning and understanding over copying complete solutions.
- Advanced tools should be postponed until they solve a documented problem.
- Production-grade target designs may be broader than the affordable lab implementation.

---

## 15. Assumptions

This charter assumes:

- Akansof remains the canonical organisation name.
- `akansof-org` is the intended GitHub organisation.
- PlatformOne remains the internal platform product.
- Kubernetes remains the main container platform.
- Terraform remains the primary Infrastructure-as-Code tool.
- Argo CD remains the primary GitOps engine.
- Open-source observability remains the initial monitoring strategy.
- The laptop is the initial runtime environment.
- A homelab may be added later.
- AWS is available for controlled validation runs.
- Product teams consume shared PlatformOne standards while retaining product ownership.

Changes to these assumptions should be recorded through Architecture Decision Records.

---

## 16. Governance

Major structural, security, cost or technology decisions must be documented through Architecture Decision Records.

The following require explicit review:

- New paid services
- New permanently running AWS resources
- New core platform tools
- New product onboarding
- Changes to repository ownership
- Changes to production-access models
- Changes to security baselines
- Changes to the GitOps model
- Changes that materially affect cost or recovery

Project status will use the following lifecycle:

- Planned
- Researched
- Designed
- Implemented
- Tested
- Failure-tested
- Demonstrated
- Portfolio-ready

---

## 17. Risks

Initial project risks include:

- Attempting too many tools or applications at once
- Building a tool collection instead of a usable platform
- Creating documentation that duplicates or contradicts source repositories
- Treating healthy pods as proof of operational readiness
- Running unnecessary AWS resources
- Publishing sensitive information
- Losing clarity between upstream application work and Akansof-owned work
- Creating platform standards before understanding workload requirements
- Overloading the laptop
- Claiming capabilities before evidence exists

Risks will be tracked and reviewed throughout implementation.

---

## 18. Related Documents

- `scope.md`
- `success-criteria.md`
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

---

## 19. Charter Approval

This charter becomes active when the following are confirmed:

- Organisation name
- Platform name
- GitHub organisation name
- Initial implementation environment
- Initial flagship application
- Initial repository set
- Documentation location
- Success criteria

### Approval Record

| Role | Name | Decision | Date |
|---|---|---|---|
| Project owner |  | Pending |  |
| Platform owner |  | Pending |  |
| Security reviewer |  | Pending |  |
| Reliability reviewer |  | Pending |  |
