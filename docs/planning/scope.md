# Akansof PlatformOne Scope

**Document status:** Draft  
**Project:** Akansof PlatformOne  
**Organisation:** Akansof  
**Document owner:** Akansof PlatformOne  
**Related charter:** `project-charter.md`  
**Last reviewed:** 2026-07-27  

---

## 1. Purpose of This Document

This document defines the boundaries of Akansof PlatformOne.

It states:

- What the project will deliver
- Which users, systems and environments it will support
- What is required for the initial capstone
- What may be added later
- What is outside the project
- Which responsibilities belong to PlatformOne
- Which responsibilities remain with product teams
- How scope changes will be evaluated

The project charter explains why PlatformOne exists. This document defines how far the project extends.

---

## 2. Scope Statement

Akansof PlatformOne will design, implement, document and demonstrate a local-first internal developer platform for a simulated multi-team software organisation.

The platform will provide reusable foundations for:

- Source-control governance
- Infrastructure as Code
- Kubernetes application hosting
- Continuous integration
- GitOps deployment
- Controlled release promotion
- Observability
- Security guardrails
- Secrets integration
- Reliability engineering
- Backup and recovery
- Cost governance
- Developer documentation
- Public technical-portfolio evidence

The initial implementation will run primarily on a laptop using local Kubernetes. Selected capabilities will later run persistently in a homelab and will be validated selectively in AWS using short-lived, cost-controlled demonstrations.

The project includes realistic open-source enterprise applications to exercise different operational, security, reliability and platform-engineering requirements.

---

## 3. Scope Boundaries

PlatformOne has four major scope layers:

```text
Organisation and governance
        ↓
Shared platform capabilities
        ↓
Product onboarding and operations
        ↓
Portfolio documentation and evidence
```

The project does not require every target-state capability to be running at the same time.

The target architecture may be broader than the initial physical implementation.

---

# 4. In-Scope Organisation and Governance

## 4.1 Akansof organisational model

The project includes a simulated organisational model containing:

- Akansof as the company
- PlatformOne as the internal platform product
- PlatformOne as the shared platform team
- Product teams responsible for business applications
- Security and reliability responsibilities
- Lightweight client-project ownership
- Public portfolio access for recruiters and technical reviewers

## 4.2 GitHub organisation

The project includes the design and gradual implementation of:

- One GitHub organisation: `akansof-org`
- Organisation profile documentation
- GitHub Teams
- Repository naming standards
- Repository visibility rules
- CODEOWNERS
- Pull-request templates
- Issue templates
- Branch protection or rulesets
- GitHub Environments
- Reusable GitHub Actions workflows
- Public recruiter-facing repositories
- Private repositories where sensitive or unfinished work requires restriction

## 4.3 Ownership and governance

The project includes:

- Platform and product ownership boundaries
- Repository ownership
- Namespace ownership
- Environment ownership
- Runbook ownership
- Alert ownership
- Cost-centre ownership
- Architecture Decision Records
- Documentation review expectations
- Security exception records
- Incident and postmortem ownership

---

# 5. In-Scope Laptop Workspace

The project includes an organised laptop workspace rooted at:

```text
~/akansof/
```

The workspace will include areas for:

- Programme planning
- Documentation repositories
- PlatformOne repositories
- Infrastructure repositories
- Product repositories
- Internal systems
- Reliability and performance laboratories
- Evidence
- Shared tools and scripts
- Runtime-generated files
- Downloads and upstream source
- Archived work

The root directory will not be one large Git repository.

Each repository will retain its own Git history and remote.

A VS Code workspace file may be used to open only the repositories relevant to the current milestone.

---

# 6. In-Scope Documentation

The project includes a documentation-as-code system using Markdown.

## 6.1 Programme documents

The following programme-level documents are in scope:

- `project-charter.md`
- `scope.md`
- `success-criteria.md`
- `non-goals.md`
- `glossary.md`
- Master architecture plan
- SRE career roadmap
- Learning-aligned portfolio
- Zero-cost build strategy
- Organisation structure plan
- Documentation plan
- Implementation action roadmap

## 6.2 Platform documentation

The project includes documentation for:

- Organisation and ownership
- Architecture
- Repository structure
- Laptop environment
- Homelab environment
- AWS target design
- Terraform
- Kubernetes standards
- CI/CD
- GitOps
- Progressive delivery
- Observability
- Security
- Secrets
- Cost governance
- SRE practices
- Platform operations
- Developer onboarding
- Troubleshooting
- Runbooks
- Architecture decisions
- Current status and roadmap

## 6.3 Product documentation

Each active product will receive an appropriate documentation pack containing:

- Product overview
- Upstream attribution
- Ownership
- Architecture
- Dependencies
- Deployment
- Rollback
- Critical user journeys
- SLI and SLO information
- Dashboards and alerts
- Runbooks
- Backup and recovery
- Security summary
- Cost summary
- Incident and postmortem records
- Evidence links
- Current implementation status

## 6.4 Public portfolio documentation

The project includes a sanitised public documentation layer for:

- Recruiters
- Hiring managers
- Engineers
- Portfolio reviewers

This layer will include:

- A clear start page
- A five-minute overview
- A technical deep dive
- Architecture diagrams
- Product case studies
- Skills-to-evidence mapping
- Demonstration links
- Repository links
- Current versus planned status

---

# 7. In-Scope Local Platform Foundation

## 7.1 Local Kubernetes

The initial platform will use local Kubernetes on the laptop.

The current intended approach is:

- k3d as the main daily local cluster
- kind later for disposable CI-based Kubernetes integration tests

The project includes:

- Reproducible cluster creation
- Reproducible cluster deletion
- Local container-registry integration
- Ingress
- Local DNS or hostname strategy
- Local storage
- Resource profiles
- Cluster-health checks
- Cluster rebuild exercises
- Resource-usage measurement

## 7.2 Kubernetes governance

The project includes standards for:

- Namespaces
- Labels and annotations
- ResourceQuota
- LimitRange
- RBAC
- NetworkPolicy
- Pod security or admission controls
- Resource requests and limits
- Service accounts
- Ingress
- Storage
- Environment separation
- Cost labels
- Ownership metadata

## 7.3 Platform bootstrap

The minimum platform foundation may include:

- Ingress controller
- Certificate management
- Metrics Server
- Kyverno
- Argo CD
- Required namespaces
- Required Custom Resource Definitions
- Root GitOps bootstrap
- Local registry integration

Additional platform services will be introduced only when their use case is active.

---

# 8. In-Scope Infrastructure as Code

The project includes Terraform-based infrastructure design and validation.

## 8.1 Terraform modules

Reusable modules may include:

- AWS organisation structures
- Organisational units
- Account baselines
- Budgets
- GitHub OIDC
- IAM roles
- VPCs
- Subnets
- ECR
- EKS
- EKS add-ons
- Storage
- RDS
- Redis
- S3
- DNS
- Certificates
- Static hosting
- Logging
- Security services

Not every module must be deployed during the initial implementation.

## 8.2 Terraform live environments

The project includes the design of:

- Global organisation configuration
- Management account configuration
- Security tooling
- Log archive
- Shared services
- Platform sandbox
- Product environments
- Client-project environments
- AWS demonstration environments

## 8.3 Terraform validation

The project includes:

- Formatting
- Validation
- Linting
- Policy scanning
- Security scanning
- Plan generation
- Cost estimation
- Module testing where practical
- State-structure design
- Backend design
- Apply approval patterns
- Destruction and cleanup processes

---

# 9. In-Scope AWS Target Architecture

The project includes the design of a target multi-account AWS organisation.

## 9.1 Target account model

The target design may include:

- Management account
- Security Tooling account
- Log Archive account
- Shared Services account
- Platform Sandbox account
- Product non-production accounts
- Product production accounts
- Client-project accounts
- Suspended or quarantine organisational unit

## 9.2 AWS governance

The project includes design or selected validation for:

- AWS Organizations
- Organisational units
- Service Control Policies
- IAM Identity Center
- Permission sets
- Cross-account roles
- GitHub Actions OIDC
- Budgets
- Cost-allocation tags
- Account baselines
- Region restrictions
- Logging and security boundaries

## 9.3 AWS service validation

Selected short-lived demonstrations may include:

- IAM and STS
- GitHub Actions OIDC
- ECR
- S3
- Secrets Manager
- RDS backup or restore
- Route 53 where necessary
- Short-lived EKS

AWS validation will use the smallest useful scenario.

Not all target accounts or services must be physically active.

---

# 10. In-Scope CI/CD and GitOps

## 10.1 Continuous integration

The project includes reusable CI patterns for:

- Application builds
- Unit tests
- Integration tests
- Container builds
- Container scanning
- SBOM generation
- Image signing where practical
- Helm validation
- Kubernetes policy validation
- Terraform validation
- Terraform security scanning
- Terraform plan generation
- Cost estimation
- Documentation validation
- Smoke testing
- Release creation

## 10.2 GitOps

Argo CD is in scope as the primary GitOps engine.

The project includes:

- AppProjects
- Applications
- ApplicationSets
- Root applications
- Repository and destination restrictions
- Environment-specific values
- Drift detection
- Reconciliation
- Sync policies
- Failure handling
- Rollback documentation
- GitOps ownership boundaries

## 10.3 Progressive delivery

Kargo is in scope after the basic GitOps path is stable.

The project may include:

- Warehouses
- Freight
- Development stages
- Staging stages
- Production stages
- Promotion policies
- Verification
- Manual production approval
- Traceable image promotion
- Rollback targets

The initial platform does not require complex progressive-delivery strategies before the first reliable GitOps deployment exists.

---

# 11. In-Scope Observability

The project includes an open-source observability foundation.

The intended baseline includes:

- OpenTelemetry
- Prometheus
- Grafana
- Loki
- Alertmanager
- Tempo when distributed tracing becomes active

The project includes:

- Platform dashboards
- Product dashboards
- Metrics
- Logs
- Traces
- Recording rules
- Alert rules
- Alert routing
- Service ownership
- Retention decisions
- Telemetry labels
- Correlation between metrics, logs and traces
- Synthetic monitoring where useful
- Resource-usage visibility

Observability will be introduced gradually to remain suitable for laptop capacity.

---

# 12. In-Scope Reliability Engineering

The project includes practical SRE activities aligned with:

- Linux and systems
- Networking
- Cloud computing
- Containers and Kubernetes
- Observability
- Infrastructure as Code
- GitOps
- CI/CD
- Reliability engineering
- Performance
- Scalability
- Cost
- Platform engineering

## 12.1 Reliability practices

The project includes:

- Critical user journeys
- SLIs
- SLOs
- Error budgets
- Symptom-based alerts
- Runbooks
- Incident records
- Blameless postmortems
- Toil identification
- Toil reduction
- Failure-mode analysis
- Controlled failure testing
- Backup and restore
- Disaster recovery
- Capacity planning
- Performance testing
- Reliability reviews

## 12.2 Failure exercises

The project includes deliberate, safe failures such as:

- Pod failure
- Dependency failure
- Bad release
- GitOps sync failure
- Resource exhaustion
- Database connection pressure
- Backup and restore
- Migration failure
- Secret failure
- Worker failure
- Scheduler failure
- Kafka consumer lag
- Poison messages
- Network restriction
- Policy violation
- Node failure in the homelab
- AWS cleanup failure detection

---

# 13. In-Scope Security and DevSecOps

The project includes security throughout the software-delivery lifecycle.

## 13.1 Source and CI security

The project may include:

- Secret scanning
- Dependency scanning
- Container scanning
- Infrastructure scanning
- SBOM generation
- Image signing
- Policy tests
- Vulnerability triage
- Security exception handling

## 13.2 Kubernetes security

The project includes:

- RBAC
- Service-account controls
- Default-deny networking
- Required resource settings
- Non-root policies where appropriate
- Privileged-container restrictions
- Approved image registries
- Immutable image-tag expectations
- Public-load-balancer restrictions
- Namespace isolation
- Admission-policy testing

## 13.3 Product security

Active products may include:

- Threat models
- Data classification
- Secrets design
- Access-control matrices
- Audit-event requirements
- Network boundaries
- Security runbooks
- Vulnerability-management records
- Policy exceptions

Only synthetic application data will be used.

---

# 14. In-Scope Secrets Management

The project includes different secret approaches for each environment.

## Laptop

- SOPS with age
- Generated development secrets
- Environment examples without real values
- Local secret-integration experiments

## Homelab

- SOPS
- External Secrets Operator
- Optional additional secret backend only when justified

## AWS

- AWS Secrets Manager
- External Secrets Operator
- Product- and environment-scoped paths
- Least-privilege IAM
- Selected rotation exercises

Secrets will not be stored in Git.

---

# 15. In-Scope Cost Governance

Cost management is in scope even when workloads run locally.

The project includes:

- AWS Budgets
- Cost-allocation tags
- Kubernetes cost labels
- Terraform cost estimation
- Local resource-use measurement
- Product cost models
- Shared-platform cost allocation
- Cost reports
- Cost anomaly runbooks
- Expiry tags
- AWS cleanup automation
- AWS destruction checklists
- Local, homelab and AWS cost comparison
- Unit-cost experiments where meaningful

The project does not require a paid cost-management platform.

---

# 16. In-Scope Developer Experience

The project includes developer-facing paved roads.

## 16.1 Application onboarding contract

An onboarded application should eventually have:

- Repository ownership
- CI workflow
- Container image
- Platform configuration
- Namespace
- GitOps application
- Environment values
- Resource settings
- Security baseline
- Observability
- SLO
- Alert
- Runbook
- Cost labels
- Documentation
- Evidence

## 16.2 Backstage

Backstage is in scope after platform standards become stable.

The initial Backstage scope includes:

- Service catalogue
- Ownership
- TechDocs
- Repository links
- Deployment links
- Dashboard links
- Runbook links
- Selected software templates
- One tested golden path

Complex custom plugins are not part of the initial implementation scope.

---

# 17. In-Scope Product Portfolio

The product portfolio is used to exercise multiple workload patterns.

Products are introduced gradually.

## 17.1 Flagship and core products

### ShopEase Retail

Purpose:

- First complete onboarding path
- Microservices
- CI/CD
- GitOps
- Release promotion
- Distributed tracing
- Autoscaling
- Rollback
- User-journey SLO

### FinVault

Purpose:

- Financial-service reliability
- Database operations
- Auditability
- Security
- Stronger environment separation
- Recovery objectives
- AWS account and RDS design

### MasterMeds

Purpose:

- Stateful application operations
- Databases
- Redis
- Background workers
- Schedulers
- Files
- Backup
- Restore
- Migrations

### CareBridge Health

Purpose:

- Synthetic sensitive data
- Access control
- Threat modelling
- Audit events
- Private access patterns
- Security review

### TransRoute Logistics

Purpose:

- Event-driven integration
- Kafka
- Consumer lag
- Idempotency
- Replay
- Poison-message handling
- Cross-application tracing

### GridSense Energy

Purpose:

- IoT telemetry
- MQTT
- Burst load
- Back-pressure
- Capacity planning
- Storage growth
- Retention
- Unit cost

## 17.2 Internal organisational systems

Potential systems include:

- Akansof Learn
- WorkHub
- SalesHub
- PeopleCore

These are in scope as later onboarding examples, not as simultaneous initial requirements.

## 17.3 Advanced products and laboratories

Potential later projects include:

- NovaPay
- TelcoCore
- OpenTelemetry Demo
- DeathStarBench
- Chaos Mesh
- Reliability Lab
- Performance Lab
- Resilience Lab

These are conditional scope. They will be added only when they address a documented learning gap.

---

# 18. In-Scope Open-Source Application Use

The project includes the use of open-source applications.

For each upstream application, the project will document:

- Project name
- Repository
- Licence
- Version or commit
- Fork, mirror or release strategy
- Akansof changes
- Akansof deployment work
- Akansof security work
- Akansof observability work
- Upgrade strategy
- Contribution-back approach where relevant

The project will not imply authorship of upstream applications.

---

# 19. In-Scope Homelab

A homelab is in scope as a later persistent environment.

The homelab scope may include:

- Hardware inventory
- Network design
- k3s or RKE2 evaluation
- Multi-node Kubernetes
- Local ingress
- Internal DNS
- Persistent storage
- Backup storage
- Private remote access
- GitOps deployment
- Selected long-running platform services
- Selected applications
- Node-failure testing
- Cluster rebuild
- Power and capacity measurement
- Migration from laptop configuration

The homelab is not required before the laptop platform is reproducible.

---

# 20. In-Scope Recruiter Portfolio

The project includes a public, recruiter-friendly presentation layer.

The portfolio will include:

- Akansof and PlatformOne overview
- Organisation diagram
- Architecture diagrams
- Flagship case studies
- Current status
- Selected public repositories
- Skills-to-evidence matrix
- Demonstration scripts and recordings
- Reliability evidence
- Security evidence
- Cost evidence
- AWS validation evidence
- Backup and recovery evidence
- Clear attribution
- Clear distinction between planned and completed work

Recruiters will browse public repositories and documentation without organisation membership.

Temporary read-only access to a private repository may be granted only when a specific technical review requires it.

---

# 21. Initial Capstone Scope

The minimum complete capstone scope is:

## Governance

- Project charter
- Scope
- Success criteria
- Non-goals
- Glossary
- ADR process
- Documentation structure

## GitHub

- Organisation structure
- Initial teams
- Foundation repositories
- CODEOWNERS
- Pull-request standards
- Reusable CI foundations

## Laptop platform

- Reproducible k3d cluster
- Local registry
- Ingress
- Namespace baseline
- Kyverno
- Argo CD
- Basic resource governance

## First product

- ShopEase repositories
- Upstream attribution
- CI
- GitOps deployment
- Health checks
- Resource settings
- Security baseline
- Observability
- SLO
- Alert
- Runbook
- Bad-release test
- Rollback
- Incident and postmortem
- Demo and evidence

## Stateful operations

At least one stateful product must include:

- Backup
- Restore
- RTO measurement
- RPO statement
- Recovery verification
- DR report

## Infrastructure

- Terraform module structure
- Terraform live structure
- Validation
- Security scanning
- Cost estimation
- AWS target design

## AWS

At least one selected AWS validation path must include:

- Cost estimate
- Test plan
- Execution evidence
- Destruction
- Cleanup verification
- Cost review

## Portfolio

- Public start page
- Architecture
- Case study
- Skills-to-evidence matrix
- Repository index
- Demonstration
- Honest status reporting

---

# 22. Later Expansion Scope

The following are approved directions but are not required for the first capstone completion:

- Multiple active product production accounts
- Permanent EKS
- Product-dedicated EKS clusters
- Persistent Kafka
- Full Kargo promotion across every product
- Backstage custom plugins
- Full internal-system portfolio
- NovaPay
- TelcoCore
- Advanced service-mesh work
- Crossplane
- Multi-cluster management
- Multi-region failover
- Managed observability
- Large-scale chaos programmes
- Full organisation-wide paid AWS security services

These may enter active scope through a documented decision.

---

# 23. Out of Scope

The following are outside the current project scope.

## 23.1 Commercial production operations

The project will not:

- Operate a real commercial company
- Serve real paying customers
- Process real financial transactions
- Store real patient records
- Store real employee records
- Provide contractual production SLAs
- Operate a real 24-hour support organisation
- Claim regulatory certification
- Claim compliance certification
- Claim formal production readiness without independent validation

## 23.2 Full application development

The project will not:

- Rewrite major upstream applications from scratch
- Build every business feature
- Replace the upstream product-maintainer community
- Maintain unsupported forks without a learning reason
- Artificially split monolithic upstream applications into microservices

## 23.3 Unlimited cloud infrastructure

The project will not:

- Keep AWS resources running without purpose
- Maintain permanent EKS solely for portfolio appearance
- Create every target AWS account immediately
- Run one EKS cluster per product from the beginning
- Enable every AWS security service by default
- Use expensive managed services without explicit approval
- Maintain continuous cloud spend for convenience

## 23.4 Enterprise organisational overhead

The project will not initially include:

- Real HR processes
- Real legal governance
- Real finance departments
- Real procurement workflows
- Formal audit certification
- Full enterprise change-advisory boards
- Large on-call rotations
- Real staffing across every simulated team

## 23.5 Tool accumulation

The project will not install tools merely because they are popular.

A new tool is outside scope until it has:

- A documented problem
- A named user
- An ownership model
- A test plan
- A failure model
- A cost assessment
- An evidence goal
- A removal plan

## 23.6 Simultaneous full portfolio runtime

The project will not require all products, internal systems and laboratories to run simultaneously on the laptop or homelab.

Resource profiles and selective activation are expected.

---

# 24. PlatformOne Responsibility Boundary

PlatformOne is responsible for shared platform capabilities.

PlatformOne is not responsible for:

- Product feature prioritisation
- Product business logic
- Product data correctness
- Product-specific user acceptance
- Upstream product roadmaps
- Product release approval without product ownership
- Every application-level bug
- Permanent support for undocumented exceptions

Product teams must remain accountable for their services.

---

# 25. Data Scope

The project may use:

- Synthetic customers
- Synthetic financial accounts
- Synthetic transactions
- Synthetic patient records
- Synthetic prescriptions
- Synthetic deliveries
- Synthetic devices
- Synthetic employees
- Synthetic clients
- Generated test telemetry

The project must not use:

- Real patient data
- Real banking credentials
- Real payment-card information
- Real employee records
- Real identity documents
- Real confidential client data
- Unauthorised production datasets

---

# 26. Environment Scope

## Laptop

In scope for all initial research, implementation and testing.

## Homelab

In scope after hardware and networking are available and the laptop implementation is stable.

## AWS

In scope for architecture, Terraform plans and selected real validation.

## Other clouds

Azure and Google Cloud are outside the initial implementation scope.

They may be referenced conceptually but will not be active deployment targets unless the scope is formally changed.

---

# 27. Geography and Availability Scope

The initial physical implementation is single-location and generally single-region.

In scope:

- Single laptop
- Single homelab location
- One primary AWS region
- Multi-AZ production target design
- Disaster-recovery design
- Selected recovery testing

Not initially in scope:

- Active-active multi-region
- Global production traffic management
- Real geographic disaster recovery
- Global compliance residency
- Real 24-hour regional operations

---

# 28. Performance Scope

The project includes:

- Baseline performance measurement
- Selected load tests
- Selected soak tests
- Bottleneck analysis
- Capacity estimates
- Resource tuning
- Autoscaling experiments
- Cost-aware performance decisions

The project does not require:

- Internet-scale traffic
- Vendor-certified benchmarks
- Production capacity guarantees
- Large paid load-generation fleets
- Benchmark claims that exceed tested conditions

All capacity claims must state:

- Environment
- Test profile
- Duration
- Constraints
- Observed bottleneck
- Safety margin
- What was measured versus estimated

---

# 29. Reliability Scope

The project includes reliability practice, not an unrealistic promise of zero failure.

In scope:

- Detecting failures
- Measuring user impact
- Recovering services
- Learning from incidents
- Reducing repeated operational effort
- Testing backups
- Measuring recovery
- Improving platform and product designs

Out of scope:

- Claiming perfect availability
- Claiming production SLO achievement without sufficient observation
- Claiming disaster recovery without a tested restore
- Creating alerts without runbooks
- Calling a system reliable because pods are healthy

---

# 30. Security Scope

The project includes practical security controls and documented risk.

It does not include:

- Penetration-test certification
- Compliance certification
- Formal regulatory sign-off
- Production security warranties
- Storage of real regulated data
- Publication of active secrets or exploit paths
- Paid enterprise-security tools unless separately approved

Security findings may be documented privately until safely remediated or sanitised.

---

# 31. Budget Scope

The project follows a zero-cost-first strategy.

In scope:

- Free and open-source software
- Existing laptop resources
- Existing or future homelab hardware
- Short-lived, approved AWS exercises
- AWS cost alerts
- Resource-expiry controls
- Cost estimates
- Cleanup verification

Out of scope without explicit approval:

- Permanent paid SaaS
- Permanent cloud clusters
- Paid observability platforms
- Paid enterprise GitHub features
- Paid managed Kafka
- Paid managed Kubernetes for continuous use
- Unbounded logging or storage
- Cloud resources without teardown plans

---

# 32. Scope Acceptance Criteria

A scope item becomes active only when it has:

- A clear objective
- A named owner
- A documented user or learning need
- A repository or documentation location
- A planned environment
- A validation method
- An evidence requirement
- A cost assessment
- A security assessment
- A completion gate

A scope item is complete only when:

- It is implemented at the intended level
- Normal operation is tested
- Relevant failure behaviour is tested
- Documentation is updated
- Evidence is captured
- Ownership is visible
- Limitations are stated
- It can be explained without relying on a copied tutorial

---

# 33. Scope Change Process

A proposed scope change should answer:

1. What problem does the change solve?
2. Who benefits from it?
3. Which existing scope item does it affect?
4. Does it replace or duplicate an existing capability?
5. What new operational burden does it create?
6. What security impact does it introduce?
7. What cost does it introduce?
8. What laptop or homelab capacity does it require?
9. What documentation and evidence will it produce?
10. Which current work will be delayed or removed?

Major scope changes require an ADR.

Examples include:

- Adding a new cloud
- Adding a new core product
- Changing the GitOps engine
- Changing the Kubernetes distribution
- Adding permanent AWS infrastructure
- Adding paid SaaS
- Introducing a service mesh
- Introducing multi-region architecture
- Changing product ownership boundaries

---

# 34. Scope Review Cadence

The scope should be reviewed:

- At the end of each major milestone
- Before adding a new product
- Before adding a major platform tool
- Before creating paid AWS resources
- Before homelab migration
- Before publishing major portfolio claims
- When laptop or budget constraints change
- When target-job requirements materially change

The review should identify:

- Items still active
- Items completed
- Items deferred
- Items removed
- Items newly proposed
- Scope risks
- Budget impact
- Documentation impact

---

# 35. Related Documents

- `project-charter.md`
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

# 36. Approval Record

| Role | Name | Decision | Date |
|---|---|---|---|
| Project owner |  | Pending |  |
| Platform owner |  | Pending |  |
| Security reviewer |  | Pending |  |
| Reliability reviewer |  | Pending |  |
