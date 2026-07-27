# Akansof PlatformOne Non-Goals

**Document status:** Draft  
**Project:** Akansof PlatformOne  
**Organisation:** Akansof  
**Document owner:** Akansof PlatformOne  
**Related documents:** `project-charter.md`, `scope.md`, `success-criteria.md`  
**Last reviewed:** 2026-07-27  

---

## 1. Purpose

This document defines what Akansof PlatformOne is deliberately not trying to achieve.

The purpose of these non-goals is to:

- Prevent uncontrolled scope growth
- Protect the learning sequence
- Avoid unnecessary cost
- Keep the platform understandable
- Separate the capstone implementation from the long-term target architecture
- Prevent misleading claims
- Make trade-offs explicit
- Help determine when a proposed tool, product or feature should be deferred

A non-goal is not necessarily a bad idea.

It means the item is not required for the current PlatformOne project or milestone.

Some non-goals may become future goals through a documented scope change and Architecture Decision Record.

---

## 2. Core Non-Goal

PlatformOne is not intended to imitate the size, staffing, budget or operational complexity of a large real-world enterprise.

It is a structured learning and portfolio environment that demonstrates sound platform-engineering and SRE principles at an affordable scale.

The project will model enterprise boundaries and practices without pretending that every target-state component is operating at full production scale.

---

# 3. Company and Organisational Non-Goals

PlatformOne will not attempt to create a legally or commercially operating company.

The project will not include:

- Legal incorporation
- Real company registration
- Real payroll
- Real employment contracts
- Real customer contracts
- Real procurement
- Real financial reporting
- Real corporate taxation
- Real legal compliance departments
- Real production support staffing
- Real human-resources administration
- Formal executive governance
- A real 24-hour on-call organisation

The simulated Akansof organisation exists to provide realistic engineering ownership and governance boundaries.

---

# 4. Staffing Non-Goals

The project will not require a real person for every simulated team or role.

It will not attempt to maintain:

- A fully staffed PlatformOne team
- Separate permanent security, SRE and FinOps departments
- Full product teams for every application
- A real service desk
- A real incident-command rotation
- A real operations centre
- Dedicated database administrators for every product
- Dedicated network teams
- Dedicated audit personnel

Team names and ownership structures are used to model how a larger organisation would operate.

The project owner may perform several simulated roles while clearly documenting which role is being represented.

---

# 5. Production-Service Non-Goals

PlatformOne will not operate real production services for paying customers.

The project will not:

- Promise contractual availability
- Publish real customer-facing SLAs
- Process real financial transactions
- Store real patient records
- Store real employee information
- Store real client-confidential information
- Handle real payment-card data
- Provide real emergency or medical services
- Operate systems whose failure could cause real-world harm
- Claim production certification
- Claim independent security approval
- Claim regulatory approval

All business data used by the project must be synthetic or safely generated for testing.

---

# 6. Compliance Non-Goals

The project will not claim formal compliance with:

- PCI DSS
- HIPAA
- GDPR certification
- SOC 1
- SOC 2
- ISO 27001
- ISO 22301
- FedRAMP
- Financial-services regulatory requirements
- Healthcare regulatory requirements
- Telecom regulatory requirements

The project may study and model selected controls inspired by these frameworks.

That work must be described as:

- A simulation
- A design exercise
- A control demonstration
- A threat-modelling exercise
- A learning activity

It must not be described as certification or formal compliance.

---

# 7. Application-Development Non-Goals

PlatformOne is not primarily an application-development project.

The project will not attempt to:

- Rewrite major upstream applications
- Build complete replacements for selected open-source products
- Implement every upstream feature
- Become the primary maintainer of upstream projects
- Create custom business logic without a platform-learning reason
- Artificially split monoliths into microservices
- Redesign applications solely to make the architecture appear more complex
- Maintain long-lived unsupported forks without justification
- Create polished customer-facing user interfaces for every application

Application changes should support:

- Deployment
- Integration
- Reliability
- Security
- Observability
- Performance
- Recovery
- Platform onboarding

The focus remains on how applications are delivered and operated.

---

# 8. Upstream Ownership Non-Goals

Akansof will not claim authorship of upstream open-source applications.

The project will not imply that Akansof created:

- Google Online Boutique
- Apache Fineract
- ERPNext
- OpenMRS
- Fleetbase
- ThingsBoard
- Moodle
- OpenProject
- SuiteCRM
- Frappe HR
- Mojaloop
- Open5GS
- OpenTelemetry Demo
- DeathStarBench
- Chaos Mesh
- Any other imported upstream project

Akansof-owned work may include:

- Architecture
- Packaging
- Configuration
- CI/CD
- Kubernetes deployment
- GitOps
- Integrations
- Security
- Observability
- Backup and recovery
- Reliability exercises
- Cost modelling
- Documentation

All upstream projects must be attributed.

---

# 9. Tool-Collection Non-Goals

PlatformOne will not become a collection of installed tools without a coherent user experience.

The project will not add a tool merely because:

- It is popular
- It appears in a job description
- It is considered modern
- Another platform uses it
- It produces an attractive screenshot
- It increases the number of technologies listed on a CV

A new tool must have:

- A documented problem
- A named user
- A clear owner
- A defined integration point
- An operational model
- A failure model
- A security assessment
- A cost assessment
- A removal plan
- An evidence goal

Tools without these elements remain outside the active scope.

---

# 10. Simultaneous-Runtime Non-Goals

The project will not run the complete portfolio continuously.

The laptop and homelab are not expected to run all of the following at once:

- Every product
- Every internal organisational system
- Every reliability laboratory
- Every observability component
- Kafka
- Backstage
- Multiple databases
- Multiple production-like environments
- Every optional platform controller

The project will use workload profiles and selective activation.

Applications may be:

- Started for a milestone
- Tested
- Demonstrated
- Stopped
- Archived until needed again

Running fewer systems well is preferred to running many systems poorly.

---

# 11. Laptop Non-Goals

The laptop environment is not intended to reproduce AWS exactly.

The project will not require the laptop to provide:

- AWS-managed control planes
- Real Availability Zones
- Real AWS IAM
- Real AWS load balancers
- Real AWS networking
- Real RDS behaviour
- Real EBS failure characteristics
- Real cloud autoscaling
- Real cross-region recovery
- Enterprise hardware redundancy

The laptop will provide a functionally useful development and failure-testing environment.

Differences from AWS must be documented rather than hidden.

---

# 12. Homelab Non-Goals

The homelab will not be treated as an actual public cloud.

It will not be expected to provide:

- Cloud-provider durability guarantees
- Unlimited capacity
- Managed control planes
- Real multi-region separation
- Real Availability Zones
- Enterprise storage arrays
- Carrier-grade networking
- Commercial support
- Formal production uptime
- Public administrative access

The homelab will be used for persistent operation, multi-node learning, recovery exercises and demonstrations.

---

# 13. AWS Spending Non-Goals

The project will not maintain cloud resources solely to make the portfolio appear more impressive.

It will not intentionally keep running:

- Permanent EKS clusters
- Idle EC2 instances
- Unused RDS databases
- Unused NAT Gateways
- Unused load balancers
- Unattached EBS volumes
- Unnecessary Elastic IP addresses
- Large CloudWatch log groups
- Persistent Kafka clusters
- Duplicate environments
- Expensive security services without a defined exercise
- Resources without owners
- Resources without expiry dates
- Resources without teardown procedures

AWS use must be:

- Purposeful
- Budgeted
- Time-limited where possible
- Documented
- Destroyed when no longer required
- Reviewed after execution

---

# 14. Full AWS-Landing-Zone Non-Goals

The project will design a target AWS organisation, but the first implementation does not require:

- Every AWS account to be created
- Every organisational unit to be active
- Full AWS Control Tower adoption
- Every Service Control Policy to be enforced
- Every security service to be enabled
- Complete centralised logging across many active accounts
- Dedicated production accounts for every product
- Dedicated EKS clusters for every product
- Full enterprise network connectivity

The logical design may exist before the physical environment.

---

# 15. Multi-Cloud Non-Goals

The initial implementation will not support multiple cloud providers.

The project will not actively deploy to:

- Microsoft Azure
- Google Cloud Platform
- Oracle Cloud
- DigitalOcean
- Other public-cloud providers

Multi-cloud concepts may be discussed, but AWS remains the selected cloud target for validation.

Kubernetes portability does not mean all cloud-specific infrastructure is automatically portable.

---

# 16. Multi-Region Non-Goals

The initial implementation will not operate an active multi-region platform.

It will not require:

- Active-active traffic
- Global database replication
- Cross-region Kafka replication
- Global load balancing
- Real regional failover
- Multi-region EKS
- Real geographical disaster recovery
- Global data-residency controls

Multi-region architecture may be designed later as an advanced exercise.

A single-region lab design must not be presented as multi-region resilience.

---

# 17. Availability Non-Goals

The project does not aim for zero failures.

It will not:

- Promise 100% availability
- Treat all failures as unacceptable
- Hide controlled failures from portfolio evidence
- Create arbitrary high SLOs without measurement
- Claim production availability from short lab tests
- Treat pod health as proof of user availability

The project aims to demonstrate:

- Useful measurement
- Appropriate objectives
- Fast detection
- Safe mitigation
- Recovery
- Learning
- Continuous improvement

---

# 18. Scale Non-Goals

The project will not attempt to prove internet-scale performance.

It will not claim:

- Millions of real users
- Global transaction volume
- Carrier-grade throughput
- Production banking scale
- National healthcare scale
- Utility-provider scale
- Guaranteed benchmark performance
- Capacity beyond tested conditions

Performance tests should remain suitable for available laptop, homelab and AWS budgets.

All results must state the test environment and limitations.

---

# 19. Kubernetes Complexity Non-Goals

The project will not add Kubernetes complexity without a demonstrated need.

The initial implementation does not require:

- Multiple permanent clusters
- Cluster federation
- Service mesh
- Crossplane
- Custom Kubernetes operators
- Complex custom resources
- Multi-cluster service discovery
- Advanced network overlays
- GPU scheduling
- Virtual clusters
- Custom schedulers
- Large production node pools

These may be added only when they address a specific learning or product requirement.

---

# 20. Service-Mesh Non-Goals

A service mesh is not part of the initial platform baseline.

The project will not initially require:

- Istio
- Linkerd
- Consul service mesh
- mTLS through a mesh
- Mesh-based traffic splitting
- Mesh-based observability
- Mesh gateways

Service-mesh adoption must be justified against:

- Operational complexity
- Resource cost
- Existing ingress and network-policy capabilities
- Application requirements
- Learning value

---

# 21. Kafka Non-Goals

Kafka is not required for every product.

The project will not:

- Add Kafka to applications that do not need event streaming
- Replace simple synchronous communication without justification
- Run a production-sized Kafka cluster on the laptop
- Use unlimited topic retention
- Expose Kafka publicly without a requirement
- Claim exactly-once business processing without proof
- Ignore consumer idempotency
- Treat Kafka as a generic queue for every task

Kafka will be introduced when TransRoute or another documented integration requires it.

---

# 22. Backstage Non-Goals

Backstage is not required before basic platform standards are stable.

The initial Backstage implementation will not aim to provide:

- A large custom plugin ecosystem
- A complete enterprise service-management platform
- A replacement for every engineering tool
- Automatic creation of every possible resource
- Complex approval workflows
- Full identity integration across a real workforce
- A polished commercial portal
- Self-service without guardrails

The first Backstage goal is discoverability, ownership, documentation and one useful golden path.

---

# 23. GitOps Non-Goals

GitOps does not mean every operational action must be forced through Git.

The project will not use GitOps as an excuse to:

- Store secrets in Git
- Delay urgent incident mitigation
- Hide operational commands
- Eliminate all runtime investigation
- Create excessive repository layers
- Create environment branches
- Automatically promote every change to production-like environments
- Give Argo CD unrestricted access to every cluster resource

Emergency changes must be reconciled back into the source of truth and documented.

---

# 24. CI/CD Non-Goals

The project will not build excessively complex pipelines before the application requires them.

It will not require:

- Large build matrices without value
- Expensive tests on every minor documentation change
- Permanent self-hosted cloud runners
- Separate CI products for every repository
- Long-lived AWS credentials
- Automatic production deployment without controls
- Large retained build artefacts
- Pipelines that obscure how software is built

CI should remain understandable, reusable and proportionate.

---

# 25. Observability Non-Goals

The project will not collect every possible signal indefinitely.

It will not:

- Retain all logs permanently
- Collect debug logs by default
- Trace every request at full sampling forever
- Duplicate all telemetry into multiple backends without purpose
- Create dashboards with no operational question
- Alert on every technical metric
- Use high-cardinality labels carelessly
- Publish sensitive data in logs or traces
- Treat telemetry volume as proof of observability

Observability must support specific user journeys, failure modes and decisions.

---

# 26. Alerting Non-Goals

The project will not aim to maximise the number of alerts.

It will not create alerts that:

- Have no owner
- Have no runbook
- Cannot be acted upon
- Represent expected normal behaviour
- Duplicate another alert
- Trigger constantly without response
- Depend only on low-level resource metrics when user symptoms are available
- Require a real 24-hour pager rotation

The goal is useful detection, not alert volume.

---

# 27. SRE Non-Goals

SRE in this project is not a separate operations team that receives every problem.

The project will not use SRE to:

- Remove service ownership from product teams
- Become a ticket queue
- Operate undocumented applications indefinitely
- Accept unlimited manual toil
- Guarantee that failures never occur
- Create SLOs without product journeys
- Produce postmortems only for appearance
- Treat chaos engineering as random breakage
- Separate reliability from product decisions

SRE practices are shared, but product teams remain accountable for their services.

---

# 28. Incident-Management Non-Goals

The project will not simulate unnecessary organisational drama.

It will not require:

- A large incident command structure for every lab failure
- Real paging systems
- Real customer communications
- Formal executive briefings
- Excessive paperwork for small experiments
- Blame-focused root-cause analysis
- Fabricated incident impact

Incident records should be proportionate and truthful.

---

# 29. Disaster-Recovery Non-Goals

The project will not claim disaster recovery merely because backups exist.

It will not:

- Treat untested backups as recovery capability
- Claim an RTO that has not been measured
- Claim an RPO that the backup process cannot achieve
- Require full regional disaster recovery initially
- Store every backup indefinitely
- Keep backup copies in source repositories
- Use real sensitive data in recovery tests

The immediate focus is repeatable restoration and application verification.

---

# 30. Security Non-Goals

The project will not attempt to eliminate all risk.

It will not:

- Claim perfect security
- Claim independent penetration testing
- Publish active vulnerabilities before safe remediation
- Build a full security operations centre
- Enable every paid security service
- Use security tools without triage
- Block all delivery based on low-value findings
- Store secrets in documentation
- Use real regulated data
- Treat scanning as a substitute for threat modelling
- Treat policy as a substitute for secure application design

Security work must remain risk-based and explainable.

---

# 31. Secrets Non-Goals

The project will not create a complex secrets platform before it is required.

It will not:

- Store secrets in Git
- Store real secrets in examples
- Share one broad secret across products
- Run Vault solely for prestige
- Duplicate the same secret unnecessarily
- Expose homelab or AWS credentials publicly
- Treat Kubernetes Secrets as encrypted by default
- Keep long-lived personal AWS access keys for CI

The secrets approach should match the environment and risk.

---

# 32. Cost-Management Non-Goals

The project will not pursue cost reduction at the expense of all other qualities.

It will not:

- Select unsafe infrastructure solely because it is cheaper
- Present laptop cost as equivalent to production cloud cost
- Ignore reliability when comparing prices
- Ignore engineering time
- Claim exact production cost from a small lab
- Build a complex chargeback system
- Require paid FinOps tools
- Optimise resources before measuring them
- Keep unused resources for convenience

Cost decisions should explain trade-offs with security, reliability and performance.

---

# 33. Documentation Non-Goals

The documentation system will not attempt to duplicate every source file.

It will not:

- Maintain multiple conflicting sources of truth
- Copy full configuration into public documentation
- Publish every private learning note
- Store secrets or active account details
- Create empty documentation trees for inactive products
- Use screenshots as the only evidence
- Generate large documents without review
- Keep outdated diagrams unmarked
- Create one enormous README for the entire platform
- Document planned work as completed work

Documentation should guide readers to the authoritative source.

---

# 34. Recruiter-Portfolio Non-Goals

The public portfolio will not expose private operational access.

It will not require recruiters to:

- Join the GitHub organisation
- Receive write access
- Receive administrative access
- Access active infrastructure
- Receive AWS credentials
- Receive homelab credentials
- Inspect secrets
- Navigate every repository
- Watch long unstructured demonstrations

The portfolio will provide a guided public route through selected repositories, documentation, case studies and evidence.

---

# 35. Evidence Non-Goals

The project will not produce evidence merely for volume.

It will not rely on:

- Screenshots without dates
- Screenshots without environment context
- Screenshots without source links
- Unverifiable claims
- Fabricated incidents
- Fabricated traffic
- Unexplained terminal output
- Videos with no written summary
- Evidence that cannot be linked to a commit or milestone
- Evidence containing private data

A smaller number of strong evidence items is preferred.

---

# 36. Learning Non-Goals

The project will not optimise for completing the platform as quickly as possible.

It will not:

- Copy complete implementations without understanding
- Use automation to avoid learning core concepts
- Skip Linux and networking foundations
- Treat certifications as substitutes for experience
- Add advanced tools before understanding basic operations
- Hide mistakes
- Avoid failure exercises
- Memorise interview scripts without understanding
- Claim knowledge solely from installation

The project is intended to build durable understanding and narration ability.

---

# 37. Certification Non-Goals

The project will not be organised solely around passing certifications.

It may support preparation for:

- AWS certifications
- Kubernetes certifications
- Terraform certification
- Cloud DevOps or SRE certifications

However, it will not:

- Replace hands-on learning with exam memorisation
- Prioritise exam trivia over system understanding
- Claim certification-level expertise without demonstrated work
- Treat certification completion as platform success

---

# 38. Automation Non-Goals

The project will not automate a process before understanding it.

It will not:

- Automate unclear workflows
- Hide critical operations behind scripts with no documentation
- Create one large script that manages the entire platform
- Automate destructive actions without safeguards
- Remove human approval where risk requires it
- Create automation that cannot be tested
- Create automation without ownership
- Preserve manual toil solely to demonstrate effort

Automation should reduce repeated work while preserving understanding.

---

# 39. Repository Non-Goals

The project will not create a repository for every minor concept.

It will not:

- Create empty repositories for future products
- Split tightly coupled configuration unnecessarily
- Create separate repositories for individual Kubernetes objects
- Store unrelated systems in one giant monorepo
- Create permanent forks of every upstream project
- Duplicate documentation repositories
- Use repository count as a maturity measure

Repositories should follow ownership and lifecycle boundaries.

---

# 40. Architecture Non-Goals

The project will not produce architecture diagrams solely for appearance.

It will not:

- Add components that do not exist
- Hide differences between target and active architecture
- Present local Docker networks as AWS VPCs
- Present one laptop as high availability
- Present planned accounts as active
- Present design-only services as implemented
- Create unnecessarily complex diagrams
- Use diagrams with no source files
- Leave diagrams without explanatory text

Every architecture view should state its scope and status.

---

# 41. Data Non-Goals

The project will not use or generate realistic data that could be mistaken for real personal or regulated data without clear lab labelling.

It will not include:

- Real names tied to real records
- Real bank-account details
- Real card data
- Real medical records
- Real prescriptions
- Real employee files
- Real client secrets
- Real production exports
- Real identity documents

Synthetic data should be obviously synthetic where practical.

---

# 42. Client-Project Non-Goals

Small client projects will not be forced onto the full platform stack.

They will not automatically require:

- EKS
- Kafka
- Multiple microservices
- Dedicated product teams
- Dedicated AWS production accounts
- Full observability stacks
- Complex progressive delivery
- Backstage templates
- Large Terraform deployments

Static or simple hosting should be used where appropriate.

---

# 43. Advanced-Technology Non-Goals

The following are not part of the initial delivery baseline:

- Crossplane
- Istio
- Linkerd
- Multi-cluster federation
- Multi-region active-active
- Advanced custom Kubernetes operators
- Managed Kafka
- Paid Datadog deployment
- Full Chaos Mesh programme
- Mojaloop
- Open5GS
- DeathStarBench
- Complex policy engines beyond current needs
- Full internal developer portal customisation

These may be explored after the core platform is demonstrated.

---

# 44. Non-Goals by Initial Milestone

## Governance milestone

Not required:

- Running Kubernetes
- AWS accounts
- Product deployments
- Backstage
- Kafka

## Laptop platform milestone

Not required:

- Permanent homelab
- EKS
- Multi-cluster
- Every product
- Full observability

## First GitOps milestone

Not required:

- Kargo
- Production promotion
- Backstage
- Kafka
- Multi-account AWS

## ShopEase milestone

Not required:

- Every core product
- Real payments
- Internet-scale load
- Permanent AWS hosting

## SRE milestone

Not required:

- Real pager rotation
- Real customer impact
- Large incident organisation
- Perfect SLO achievement

## AWS validation milestone

Not required:

- Permanent AWS runtime
- Full landing zone
- Every target account
- Long-running EKS
- Production data

## Recruiter-ready milestone

Not required:

- Every future product
- Every advanced tool
- A commercial-quality website
- Private repository access
- A perfectly finished long-term roadmap

---

# 45. Criteria for Reconsidering a Non-Goal

A non-goal may become active scope when:

- A current product requires it
- It addresses a documented learning gap
- Existing tools cannot solve the problem adequately
- The operational burden is understood
- The cost is acceptable
- The security impact is understood
- There is sufficient laptop, homelab or AWS capacity
- A responsible owner exists
- A test and failure plan exist
- A documentation and evidence plan exists
- Existing higher-priority milestones will not be undermined

A major change should be recorded through an ADR and reflected in `scope.md`.

---

# 46. Non-Goal Review Questions

Before beginning a new activity, ask:

1. Is this required by the current milestone?
2. Is it listed as a non-goal?
3. What problem would it solve now?
4. Does an existing capability already solve the problem?
5. What work would be delayed?
6. What new maintenance would be created?
7. What would it cost?
8. How would it fail?
9. How would it be removed?
10. What evidence would justify it?

If these questions do not produce a strong reason, defer the activity.

---

# 47. Summary

Akansof PlatformOne is intentionally constrained.

It is not trying to:

- Become a real commercial enterprise
- Operate real regulated systems
- Run every application continuously
- Recreate AWS completely on a laptop
- Maintain expensive cloud infrastructure
- Install every platform tool
- Prove internet-scale performance
- Claim formal compliance
- Eliminate all failure
- Replace product ownership
- Claim upstream work as original work
- Automate without understanding
- Publish evidence without context

The project succeeds by demonstrating a smaller number of coherent capabilities deeply, honestly and repeatably.
