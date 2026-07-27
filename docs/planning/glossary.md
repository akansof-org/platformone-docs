# Akansof PlatformOne Glossary

**Document status:** Draft  
**Project:** Akansof PlatformOne  
**Organisation:** Akansof  
**Document owner:** Akansof PlatformOne  
**Related documents:** `project-charter.md`, `scope.md`, `success-criteria.md`, `non-goals.md`  
**Last reviewed:** 2026-07-27  

---

## 1. Purpose

This glossary defines the terms used throughout Akansof PlatformOne documentation.

The definitions are written for this project. They explain how each term is used within Akansof rather than attempting to replace official product documentation or industry standards.

Where a term has a broader industry meaning, the definition focuses on the interpretation that applies to PlatformOne.

---

## 2. Naming Conventions

### Akansof

The simulated multi-team software organisation that owns PlatformOne and the product portfolio.

### Akansof Org

A descriptive name for the overall Akansof organisational model.

### `akansof-org`

The intended GitHub organisation containing PlatformOne, product, client-project and public portfolio repositories.

### PlatformOne

Akansof’s internal developer platform. PlatformOne provides shared infrastructure, delivery, security, observability, reliability, cost and developer-experience capabilities.

### PlatformOne team

The team responsible for building, operating and improving the shared platform.

### Product team

A team responsible for an application’s business logic, product configuration, releases, product SLOs, product runbooks and product incidents.

### Security function

The team or simulated responsibility responsible for security standards, threat modelling, vulnerability management, policy review and security incident support.

### SRE function

The shared reliability responsibility covering SLOs, alerting, incidents, postmortems, recovery, performance, capacity and toil reduction.

### Client-project team

A lightweight team or assigned developer group responsible for smaller client applications or websites.

---

# 3. Project Governance Terms

### Project charter

The document that defines why PlatformOne exists, its purpose, users, ownership model, objectives and guiding principles.

### Scope

The documented boundary describing what the PlatformOne project will deliver and support.

### Non-goal

An item deliberately excluded from the current project or milestone. A non-goal may become future scope through a documented decision.

### Success criterion

A measurable condition that must be satisfied before a capability or milestone can be considered complete.

### Deliverable

A document, system, configuration, test result, demonstration or other output produced by the project.

### Milestone

A meaningful stage of work with a defined objective, evidence requirements and completion gate.

### Completion gate

The conditions that must be satisfied before progressing to the next implementation stage.

### Target state

The intended long-term architecture or operating model.

### Active state

The components and environments that currently exist and are operating.

### Initial implementation

The smallest useful version of the platform required to demonstrate the core approach.

### Portfolio-ready

A status indicating that a capability is implemented, tested, documented, sanitised and suitable for public technical review.

### Planned

A status indicating that an item is intended but work has not begun.

### Researched

A status indicating that official references, alternatives and key questions have been reviewed.

### Designed

A status indicating that architecture, ownership and decisions are documented.

### Implemented

A status indicating that the capability works in at least one intended environment.

### Tested

A status indicating that normal operation has been verified.

### Failure-tested

A status indicating that a relevant failure has been introduced and recovery has been demonstrated.

### Demonstrated

A status indicating that reproducible evidence or a recorded demonstration exists.

### Architecture Decision Record

A version-controlled document recording an important architecture decision, the context, alternatives, trade-offs and consequences.

### ADR

The abbreviation for Architecture Decision Record.

### Scope change

A proposed addition, removal or alteration to the approved project boundary.

### Project owner

The person accountable for the overall project direction and outcomes.

### Document owner

The team or individual responsible for maintaining a document.

### Reviewer

A person or team responsible for evaluating the accuracy or suitability of a change.

### Governance

The rules, ownership structures, approvals and review processes used to guide the platform.

### Guardrail

A policy or technical control that limits unsafe, non-compliant or excessively costly actions without dictating every implementation detail.

### Exception

A documented, approved and time-limited deviation from a standard or policy.

---

# 4. Platform Engineering Terms

### Internal developer platform

A shared platform built for internal engineering teams that provides reusable capabilities for building, deploying and operating software.

### Platform as a product

The practice of treating the platform as a product with users, requirements, feedback, ownership and measurable outcomes.

### Paved road

A supported and recommended way for teams to complete a common engineering task.

### Golden path

A highly automated paved road that guides users through a preferred workflow such as creating and deploying a service.

### Self-service

A platform capability that lets a user complete an approved task without waiting for manual platform-team intervention.

### Developer experience

The quality of the workflows, documentation, tooling and feedback experienced by developers using PlatformOne.

### Platform capability

A reusable function offered by PlatformOne, such as GitOps deployment, observability, secrets integration or namespace creation.

### Platform contract

The minimum technical and operational requirements an application must satisfy to be onboarded onto PlatformOne.

### Application onboarding

The process of bringing an application under PlatformOne standards for ownership, CI, deployment, security, observability, reliability and documentation.

### Service catalogue

A searchable inventory of systems, components, resources, owners and documentation.

### Backstage

The intended internal developer portal for the PlatformOne service catalogue, TechDocs and selected software templates.

### TechDocs

Backstage’s documentation-as-code capability for publishing documentation associated with catalogue entities.

### Software template

A Backstage template that creates standardised repositories, configuration or documentation for a supported workflow.

### Platform adoption

The extent to which product teams use PlatformOne capabilities and follow its supported standards.

### Toil

Manual, repetitive, automatable operational work that provides limited lasting value and grows with service demand.

---

# 5. Repository and Source-Control Terms

### Repository

A version-controlled Git project containing source code, configuration, documentation or automation.

### Monorepo

A single repository containing multiple related applications, services or components.

### Multi-repository model

An organisational approach where systems are separated into repositories according to ownership, lifecycle or domain boundaries.

### Repository prefix

A standard naming prefix such as `platformone-`, `finvault-` or `shopease-` that communicates ownership and purpose.

### Foundation repository

A repository created early to support core PlatformOne capabilities.

### Product repository

A repository owned primarily by a product team.

### Platform repository

A repository owned primarily by PlatformOne.

### Upstream repository

The original source repository of an imported open-source application.

### Fork

A separate copy of an upstream repository that can contain Akansof-specific changes.

### Mirror

A synchronised copy of an upstream repository, generally used to preserve or distribute source without maintaining an independent development history.

### Immutable reference

A reference that does not change, such as a commit SHA or container-image digest.

### CODEOWNERS

A GitHub file that maps files or directories to the teams or users responsible for review.

### Branch protection

Rules that restrict how branches may be changed.

### GitHub ruleset

A set of GitHub rules applied to branches or tags to enforce review, status checks or other controls.

### Pull request

A proposed repository change submitted for review and validation.

### Reusable workflow

A GitHub Actions workflow designed to be called by workflows in multiple repositories.

### GitHub Environment

A GitHub deployment boundary that can define approvals, secrets and deployment restrictions for environments such as development or production.

### Outside collaborator

A GitHub user granted access to selected organisation repositories without becoming a full organisation member.

### Organisation profile

The public GitHub page describing the purpose and repositories of `akansof-org`.

---

# 6. Laptop Workspace Terms

### Workspace root

The top-level `~/akansof/` directory that organises local repositories, documents, evidence and runtime files.

### `workspace.code-workspace`

A VS Code workspace configuration file that opens selected repositories together in one editor window.

### Runtime directory

A local folder containing generated or environment-specific files such as kubeconfigs, test data, local backups or registry data.

### Source document

A planning or reference document used to guide the project.

### Evidence directory

The local area where test results, reports, screenshots, recordings and other proof are organised.

### Archive

A folder for retired repositories, old experiments and historical evidence that should remain accessible but is no longer active.

### Working source of truth

The authoritative version of a document or configuration actively maintained by the project.

---

# 7. Environment Terms

### Environment

A logically separated runtime target such as laptop, homelab, development, staging, production or AWS demo.

### Laptop environment

The primary local environment used for development, research, testing, failure exercises and documentation.

### Homelab

A personally operated local infrastructure environment intended for persistent services, multi-node experiments and recovery testing.

### AWS demo environment

A short-lived AWS environment created for a specific validation or demonstration and destroyed afterwards.

### Development

An environment intended for active implementation and early validation.

### Staging

A production-like environment used for release validation before promotion.

### Production

The environment intended to serve real users. Within this capstone, production is generally simulated or target-state unless explicitly stated.

### Production-like

An environment designed to model selected production controls without claiming full production maturity.

### Ephemeral

Created temporarily for a task and removed afterwards.

### Persistent

Expected to remain available across work sessions.

### Local first

The principle that capabilities should be implemented and understood locally before using paid cloud infrastructure.

### Cloud-ready

Designed so that the architecture can map to cloud services without claiming that it currently runs there.

### Target environment

The environment for which a specific configuration or design is intended.

### Environment parity

The degree to which multiple environments use the same deployment contract, configuration structure and operational expectations.

---

# 8. Container Terms

### Container

An isolated application process packaged with its runtime dependencies.

### Container image

An immutable filesystem and metadata package used to create containers.

### Image layer

A reusable filesystem layer that forms part of a container image.

### Container registry

A service that stores and distributes container images.

### Local registry

A registry running on or near the laptop or homelab for local image distribution.

### Amazon ECR

Amazon Elastic Container Registry, the intended AWS container registry.

### Image tag

A human-readable label attached to a container image.

### Image digest

A content-addressed immutable identifier for a container image.

### Immutable tag

A tag intended to reference one image version permanently.

### `latest`

A mutable image tag that PlatformOne does not rely on for controlled releases.

### Multi-stage build

A Docker build pattern that uses separate build and runtime stages to reduce final image size and unnecessary dependencies.

### SBOM

Software Bill of Materials: a machine-readable inventory of software components and dependencies.

### Image signing

The process of cryptographically signing a container image so its origin and integrity can be verified.

### Container scan

A vulnerability or configuration scan performed against a container image.

---

# 9. Kubernetes Terms

### Kubernetes

The container-orchestration platform used by PlatformOne.

### Cluster

A Kubernetes control plane and its worker nodes.

### Control plane

The Kubernetes components responsible for cluster state, scheduling and API management.

### Node

A machine or container that runs Kubernetes workloads.

### Pod

The smallest deployable Kubernetes unit, containing one or more containers.

### Deployment

A Kubernetes controller that manages stateless replicated pods.

### StatefulSet

A Kubernetes controller for stateful workloads requiring stable identity or storage.

### DaemonSet

A Kubernetes controller that runs a pod on selected cluster nodes.

### Job

A Kubernetes workload that runs to completion.

### CronJob

A Kubernetes controller that creates Jobs on a schedule.

### Service

A stable network endpoint for a group of pods.

### Ingress

A Kubernetes resource that defines external HTTP or HTTPS routing to services.

### Ingress controller

The component that implements Ingress routing.

### Namespace

A logical Kubernetes boundary used to organise and isolate resources.

### ResourceQuota

A namespace-level limit on aggregate resource usage or object counts.

### LimitRange

A namespace policy that sets or constrains resource requests and limits for individual workloads.

### Resource request

The CPU or memory amount Kubernetes uses when scheduling a workload.

### Resource limit

The maximum CPU or memory a container is allowed to consume.

### RBAC

Role-Based Access Control: the Kubernetes permissions model based on roles and bindings.

### Service account

A Kubernetes identity used by workloads.

### NetworkPolicy

A Kubernetes resource controlling allowed network communication between pods or external destinations.

### Default deny

A network-policy stance where traffic is blocked unless explicitly allowed.

### StorageClass

A Kubernetes definition describing how persistent storage is provisioned.

### PersistentVolume

A Kubernetes storage resource representing available persistent storage.

### PersistentVolumeClaim

A request by a workload for persistent storage.

### Custom Resource Definition

A Kubernetes extension that adds a new API resource type.

### CRD

The abbreviation for Custom Resource Definition.

### Operator

Software that extends Kubernetes to manage an application or infrastructure using custom resources.

### Admission controller

A Kubernetes component that validates or modifies API requests before resources are stored.

### Pod security

Controls limiting risky pod settings such as privileged execution or root access.

### Namespace baseline

The required labels, policies, quotas, limits, RBAC and observability configuration applied to a namespace.

### Metrics Server

A Kubernetes component that exposes resource metrics used by tools such as the Horizontal Pod Autoscaler.

### HPA

Horizontal Pod Autoscaler: a controller that changes pod replica counts based on metrics.

### Karpenter

A Kubernetes node-provisioning and autoscaling system intended for later AWS use.

---

# 10. Local Kubernetes Terms

### k3s

A lightweight Kubernetes distribution designed for resource-constrained, edge and local environments.

### k3d

A tool that runs k3s clusters inside Docker containers. It is the intended main laptop Kubernetes environment.

### kind

Kubernetes IN Docker: a tool that runs upstream Kubernetes nodes as Docker containers. It is intended for disposable CI integration tests later in the project.

### Disposable cluster

A temporary cluster created for a test and deleted afterwards.

### Cluster profile

A predefined selection of platform services and workloads designed to fit available laptop resources.

### Core profile

The smallest local platform profile containing only essential cluster capabilities.

### Full demo profile

A larger local profile that activates enough services to demonstrate an end-to-end PlatformOne scenario.

---

# 11. Package and Configuration Terms

### Helm

A package manager for Kubernetes applications.

### Helm chart

A versioned package containing Kubernetes templates, default values and metadata.

### Helm values

Configuration supplied to a Helm chart.

### Umbrella chart

A Helm chart that combines multiple dependent charts into one installation.

### Kustomize

A Kubernetes configuration tool that applies overlays and transformations to base manifests.

### Base

The common Kubernetes configuration shared across environments.

### Overlay

A set of environment-specific changes applied to a base configuration.

### Configuration hierarchy

The order in which common, environment and runtime-specific configuration is combined.

### Configuration drift

A difference between the intended version-controlled state and the actual runtime state.

---

# 12. CI/CD Terms

### CI

Continuous Integration: automatically validating and integrating code changes.

### CD

Continuous Delivery or Continuous Deployment, depending on context. In PlatformOne, it primarily refers to preparing and promoting validated releases.

### Pipeline

An automated sequence of build, test, scan, package or deployment activities.

### Build artefact

An output produced by a build, such as a binary, package, image or generated report.

### Smoke test

A small test confirming that essential application behaviour works.

### Integration test

A test verifying interactions between multiple components.

### End-to-end test

A test that follows a complete user or system workflow.

### Release

A versioned software output intended for deployment.

### Promotion

The controlled movement of a validated software version from one environment to another.

### Rollback

Returning an environment to a previously known working version.

### Roll-forward

Fixing a failed release by deploying a newer corrected version.

### Deployment approval

A human or policy decision required before a release enters a protected environment.

### GitHub Actions OIDC

The use of GitHub-issued OpenID Connect tokens to assume AWS roles without storing long-lived AWS access keys.

---

# 13. GitOps Terms

### GitOps

An operating model in which version-controlled Git configuration defines intended runtime state and automated controllers reconcile the environment towards that state.

### Desired state

The configuration that Git declares should exist.

### Actual state

The configuration and resources currently present in the runtime environment.

### Reconciliation

The repeated process of comparing desired state with actual state and correcting differences.

### Drift

A difference between desired and actual state.

### Argo CD

The primary GitOps controller selected for PlatformOne.

### Argo CD Application

A resource defining a source repository, configuration path and deployment destination.

### AppProject

An Argo CD boundary that restricts source repositories, clusters, namespaces and resource types.

### ApplicationSet

An Argo CD resource that generates multiple Applications from a pattern or data source.

### Root application

A top-level Argo CD Application used to bootstrap or manage groups of applications.

### App-of-apps

A pattern in which one Argo CD Application creates or manages other Applications.

### Sync

The process of applying desired Git state to the cluster.

### Auto-sync

An Argo CD configuration that automatically applies detected desired-state changes.

### Sync failure

A condition where Argo CD cannot successfully apply or reconcile the desired state.

### Sync window

A time-based rule controlling when Argo CD may or may not synchronise changes.

### Kargo

The selected progressive-delivery system for promoting releases between environments.

### Warehouse

A Kargo resource that discovers new versions or artefacts.

### Freight

A Kargo record representing a version or collection of deployable artefacts.

### Stage

A Kargo environment or promotion target such as development, staging or production.

### Promotion

A Kargo action that moves Freight into a Stage.

### Verification

A test or check used to confirm that a promoted release is healthy.

---

# 14. Infrastructure-as-Code Terms

### Infrastructure as Code

The practice of defining infrastructure through version-controlled configuration.

### IaC

The abbreviation for Infrastructure as Code.

### Terraform

The primary Infrastructure-as-Code tool selected for PlatformOne.

### Terraform module

A reusable group of Terraform resources with defined inputs and outputs.

### Terraform live configuration

The environment-specific composition of Terraform modules for real or planned accounts and environments.

### Terraform state

Terraform’s record of managed infrastructure and resource relationships.

### Remote state

Terraform state stored in a shared backend instead of only on a local machine.

### State key

The path or identifier used to separate Terraform state for a specific environment or component.

### State locking

A mechanism preventing conflicting Terraform operations against the same state.

### Terraform plan

A preview of the infrastructure changes Terraform intends to make.

### Terraform apply

The operation that creates, updates or removes infrastructure according to a plan.

### Terraform destroy

The operation that removes infrastructure managed by a Terraform configuration.

### Provider

A Terraform plugin used to interact with a platform such as AWS, GitHub or Kubernetes.

### Backend

The Terraform configuration defining where state is stored.

### Drift detection

The process of identifying differences between Terraform state, configuration and actual infrastructure.

### Infracost

A tool used to estimate the cost impact of Terraform changes.

### Checkov

An Infrastructure-as-Code scanning tool used to identify security and policy issues.

---

# 15. AWS Organisation Terms

### AWS Organization

The account hierarchy and governance boundary used to manage multiple AWS accounts.

### Management account

The AWS account responsible for organisation administration, consolidated billing and organisational policy. Application workloads should not run there.

### Organisational Unit

A logical group of AWS accounts to which governance policies can be applied.

### OU

The abbreviation for Organisational Unit.

### Service Control Policy

An AWS Organizations policy that limits the maximum available permissions in accounts or OUs.

### SCP

The abbreviation for Service Control Policy.

### Security Tooling account

The account intended to centralise selected security services and security automation.

### Log Archive account

The account intended to retain central audit and security logs.

### Shared Services account

The account intended to host shared platform services such as EKS, Argo CD, Kargo, observability or Backstage when activated.

### Platform Sandbox account

An account intended for short-lived platform experiments and AWS validation.

### Product account

An AWS account dedicated to one product or product environment.

### Non-production account

An account containing development, QA, test or staging workloads.

### Production account

An account intended to contain live production workloads.

### Suspended OU

An organisational unit for closed, quarantined or restricted accounts.

### AWS Control Tower

An AWS service for establishing and governing a multi-account landing zone. It is a target-state option, not an initial requirement.

### Landing zone

The governed multi-account cloud foundation containing identity, logging, security and account structures.

### Account vending

The controlled creation and baseline configuration of new AWS accounts.

---

# 16. AWS Identity Terms

### IAM

AWS Identity and Access Management.

### IAM role

An AWS identity with permissions that can be assumed by a trusted user, service or workload.

### IAM Identity Center

The AWS service intended for central human access across multiple AWS accounts.

### Permission set

An IAM Identity Center definition containing permissions assigned to users or groups in target accounts.

### Least privilege

Granting only the permissions required to perform an approved task.

### STS

AWS Security Token Service, which issues temporary credentials.

### OIDC

OpenID Connect, used by GitHub Actions to obtain temporary AWS access.

### Trust policy

An IAM role policy defining which identities are allowed to assume the role.

### Cross-account role

An IAM role in one AWS account that can be assumed from another trusted account or identity.

### Long-lived access key

A persistent AWS credential. PlatformOne avoids these for CI/CD.

---

# 17. AWS Networking Terms

### VPC

Amazon Virtual Private Cloud, the primary network boundary for AWS workloads.

### CIDR

A notation used to define IP-address ranges.

### Public subnet

A subnet whose route table includes a path to an Internet Gateway.

### Private application subnet

A subnet intended for workloads that should not receive direct inbound internet traffic.

### Private data subnet

A subnet intended for databases and other sensitive data services.

### Internet Gateway

An AWS component connecting a VPC to the internet.

### NAT Gateway

An AWS-managed service allowing private-subnet resources to initiate outbound internet traffic. It is a significant cost risk.

### Route table

A set of rules determining where network traffic is sent.

### Security group

A stateful AWS network firewall attached to resources.

### Network ACL

A stateless network filter applied at the subnet boundary.

### VPC endpoint

A private network path from a VPC to supported AWS services.

### Availability Zone

A physically separated location within an AWS region.

### Multi-AZ

An architecture using multiple Availability Zones for improved resilience.

### Cross-AZ traffic

Network traffic moving between Availability Zones, which may incur cost.

### Elastic IP address

A static public IPv4 address in AWS that may create cost when allocated or used.

---

# 18. AWS Service Terms

### Amazon EKS

Amazon Elastic Kubernetes Service, the managed Kubernetes service used for selected AWS validation and target architecture.

### EKS control plane

The AWS-managed Kubernetes API and control-plane components billed per cluster.

### Amazon EC2

AWS virtual machines used for compute.

### EBS

Amazon Elastic Block Store, persistent block storage commonly used by EC2 and EKS.

### EFS

Amazon Elastic File System, a managed shared filesystem.

### Amazon RDS

AWS managed relational database service.

### Amazon S3

AWS object-storage service.

### AWS Secrets Manager

AWS managed storage for secrets.

### Route 53

AWS DNS and domain-routing service.

### ACM

AWS Certificate Manager, used for managed TLS certificates.

### CloudFront

AWS content-delivery network.

### Application Load Balancer

An AWS Layer 7 load balancer often used for HTTP and HTTPS applications.

### CloudWatch

AWS monitoring, logging and metrics service.

### CloudTrail

AWS audit service recording API activity.

### AWS Config

AWS service recording resource configuration and compliance history.

### GuardDuty

AWS threat-detection service.

### Security Hub

AWS security-posture aggregation service.

### IAM Access Analyzer

AWS service for analysing resource access and unintended external access.

### AWS Budgets

AWS service for defining cost or usage thresholds and alerts.

### Cost Explorer

AWS service for analysing historical and forecasted costs.

---

# 19. Secrets Terms

### Secret

Sensitive information such as a password, token, private key or API credential.

### Secret store

A system used to store and control access to secrets.

### External Secrets Operator

A Kubernetes operator that retrieves values from external secret stores and creates Kubernetes Secrets.

### ESO

The abbreviation for External Secrets Operator.

### SOPS

A tool for encrypting structured files while keeping them version-controlled.

### age

A simple encryption tool commonly used with SOPS.

### Kubernetes Secret

A Kubernetes resource used to provide sensitive values to workloads. It is not automatically encrypted simply because it is called a Secret.

### Secret rotation

Replacing a secret and updating consumers safely.

### Secret path

The structured identifier used to locate a secret in a secret store.

---

# 20. Observability Terms

### Observability

The ability to understand a system’s internal state through its external outputs.

### Telemetry

Metrics, logs, traces and related operational data emitted by systems.

### Metric

A numeric time-series measurement.

### Log

A timestamped event record produced by an application or system.

### Trace

A record of a request or transaction as it moves through multiple components.

### Span

A single timed operation within a trace.

### Distributed tracing

Tracing a request across multiple services or processes.

### OpenTelemetry

The standard and tooling used to generate, process and export telemetry.

### OTel

A common abbreviation for OpenTelemetry.

### OpenTelemetry Collector

A service that receives, processes and exports telemetry.

### Prometheus

The metrics collection and query system selected for PlatformOne.

### PromQL

The Prometheus query language.

### Grafana

The visualisation and dashboard platform selected for PlatformOne.

### Loki

The log aggregation system selected for PlatformOne.

### LogQL

The Loki query language.

### Tempo

The distributed tracing backend selected for later use.

### Alertmanager

The Prometheus alert-routing and notification component.

### Dashboard

A collection of visualisations designed to answer specific operational questions.

### Recording rule

A Prometheus rule that precomputes and stores a query result as a new time series.

### Alert rule

A condition evaluated against telemetry that may create an alert.

### Synthetic monitoring

Automated checks that simulate user or system interactions.

### Retention

The period for which telemetry or data is kept.

### Sampling

Recording or exporting only a portion of trace or event data.

### Cardinality

The number of unique label combinations in a metric. Excessive cardinality can cause performance and cost problems.

### Correlation

Linking related metrics, logs and traces using shared identifiers and context.

### Four golden signals

Latency, traffic, errors and saturation.

---

# 21. Reliability and SRE Terms

### Site Reliability Engineering

An engineering approach to operating reliable services through measurement, automation and controlled change.

### SRE

The abbreviation for Site Reliability Engineering or Site Reliability Engineer.

### Reliability

The ability of a service to perform its intended function over time under expected conditions.

### Availability

The proportion of time or requests for which a service is usable.

### Critical user journey

An important end-to-end action whose success matters to users or the business.

### SLI

Service Level Indicator: a measurement of service behaviour that matters to users.

### SLO

Service Level Objective: a target value for an SLI over a defined period.

### SLA

Service Level Agreement: a formal commitment between a provider and customer, often with consequences for failure. PlatformOne does not make real commercial SLAs.

### Error budget

The amount of unreliability permitted by an SLO during its measurement window.

### Burn rate

The rate at which an error budget is being consumed.

### Symptom-based alert

An alert based on user-visible service impact rather than only an internal technical condition.

### Cause-based alert

An alert based on a suspected technical cause, such as high CPU or a failed process.

### Alert fatigue

Reduced responsiveness caused by excessive or low-value alerts.

### Incident

An event that causes or risks meaningful service impact and requires coordinated response.

### Severity

A classification indicating incident impact and urgency.

### Incident commander

The person coordinating an incident response.

### Mitigation

An action that reduces or stops impact without necessarily removing the underlying cause.

### Resolution

The point at which the incident is considered ended.

### Root cause

The underlying condition or combination of conditions that led to an incident.

### Contributing factor

A condition that made an incident more likely, severe or difficult to recover from.

### Postmortem

A structured review of an incident focused on learning and corrective action.

### Blameless postmortem

A postmortem that examines system conditions, decisions and context rather than assigning personal blame.

### Corrective action

A task intended to prevent recurrence or reduce future impact.

### Runbook

A tested operational procedure for diagnosing, mitigating or recovering from a known condition.

### Playbook

A broader response guide that may cover decisions, coordination or multiple runbooks.

### Escalation

Passing an issue to another owner or level of responsibility when defined conditions are met.

### Toil reduction

Removing or automating repetitive operational work.

### Reliability review

A structured evaluation of a service’s SLOs, alerts, failure modes, recovery, capacity and operational readiness.

---

# 22. Recovery and Data Terms

### Backup

A copy of data or system state intended for recovery.

### Restore

The process of rebuilding data or system state from a backup.

### Disaster recovery

The processes and capabilities used to restore service after significant failure.

### DR

The abbreviation for Disaster Recovery.

### RPO

Recovery Point Objective: the maximum acceptable amount of data loss expressed as time.

### RTO

Recovery Time Objective: the target maximum time to restore service.

### Achieved RPO

The actual recovery point demonstrated during a recovery test.

### Measured RTO

The actual time taken to restore service during a test.

### Point-in-time recovery

Restoring a database to a selected earlier time.

### Application-consistent backup

A backup captured in a way that preserves consistency across related application data and components.

### Recovery order

The sequence in which dependencies and services must be restored.

### Recovery verification

Checks proving that the restored application and data behave correctly.

### Data classification

The process of categorising data according to sensitivity and handling requirements.

### Synthetic data

Artificially generated data used for testing instead of real personal or regulated information.

### Data retention

The period for which data is stored before deletion or archival.

### Data migration

A controlled change to data structures or movement of data between systems.

### Schema migration

A change to a database structure.

### Rollback migration

A procedure for reversing a database schema change when safe and supported.

---

# 23. Performance and Capacity Terms

### Performance

How quickly and efficiently a system completes work.

### Latency

The time taken to complete an operation or request.

### Throughput

The amount of work completed during a period.

### Saturation

The degree to which a resource is fully utilised and unable to accept additional work.

### Bottleneck

The component that most limits system performance or capacity.

### Capacity

The maximum sustainable workload a system can support under defined conditions.

### Capacity planning

Estimating and testing the resources required for expected workload.

### Load test

A controlled test measuring system behaviour under a defined workload.

### Stress test

A test that increases workload until the system reaches or exceeds its limits.

### Soak test

A long-running test used to identify gradual degradation, leaks or storage growth.

### Baseline

An initial measurement used for comparison.

### Safety margin

Additional capacity retained above expected demand.

### Back-pressure

A mechanism or condition that slows producers when downstream systems cannot process work quickly enough.

### Autoscaling

Automatically changing workload or infrastructure capacity based on demand.

### Horizontal scaling

Adding or removing replicas or nodes.

### Vertical scaling

Increasing or decreasing the resources of an existing workload or machine.

### Unit cost

The cost associated with one business or technical unit, such as one order, transaction, device or message.

---

# 24. Security Terms

### DevSecOps

Integrating security practices into development, delivery and operations.

### Threat model

A structured analysis of assets, actors, trust boundaries, threats and controls.

### Asset

Something valuable that requires protection.

### Threat

A potential cause of harm to a system or asset.

### Vulnerability

A weakness that may be exploited.

### Risk

The combination of likelihood and impact associated with a threat.

### Residual risk

Risk remaining after controls are applied.

### Control

A technical, procedural or organisational measure that reduces risk.

### Trust boundary

A point where data or requests move between areas with different trust assumptions.

### Entry point

A location through which a user, system or attacker can interact with a service.

### Attack surface

The collection of reachable entry points and potential exposure paths.

### SAST

Static Application Security Testing: analysing source or compiled code without executing it.

### SCA

Software Composition Analysis: identifying third-party components and known vulnerabilities.

### Secret scanning

Searching source and history for credentials or sensitive values.

### Vulnerability scanning

Checking software, images or infrastructure for known weaknesses.

### Policy as code

Expressing security or governance rules in machine-readable, version-controlled form.

### Kyverno

The Kubernetes policy engine selected for PlatformOne admission and policy validation.

### Trivy

The selected tool for container, filesystem, dependency and configuration scanning.

### Security exception

A documented and approved temporary deviation from a security control.

### Compensating control

An alternative control used to reduce risk when a preferred control cannot be applied.

### Remediation

An action that removes or reduces a vulnerability or risk.

### Audit event

A security-relevant record of an action, access attempt or configuration change.

### Encryption at rest

Protecting stored data through encryption.

### Encryption in transit

Protecting data while it moves across a network.

### mTLS

Mutual TLS, where both communicating parties authenticate with certificates.

---

# 25. Kafka and Event-Streaming Terms

### Event

A record describing something that happened.

### Event-driven architecture

An architecture where components communicate or react through events.

### Apache Kafka

The event-streaming platform selected for relevant PlatformOne workloads.

### Strimzi

A Kubernetes operator for managing Apache Kafka.

### KRaft

Kafka’s internal metadata-management mode that removes the ZooKeeper dependency.

### Broker

A Kafka server that stores and serves records.

### Controller

A Kafka role responsible for cluster metadata and coordination.

### Topic

A named stream of Kafka records.

### Partition

An ordered subdivision of a Kafka topic.

### Offset

A record’s position within a Kafka partition.

### Producer

A component that publishes events to Kafka.

### Consumer

A component that reads events from Kafka.

### Consumer group

A set of consumers that share the work of reading a topic.

### Consumer lag

The difference between the latest available offset and the offset processed by a consumer group.

### Event schema

The defined structure and meaning of an event.

### Schema evolution

Changing an event schema while maintaining acceptable compatibility.

### Idempotency

The property that repeating an operation does not create unintended additional effects.

### At-least-once delivery

A delivery model where a message may be delivered more than once but should not be lost after acknowledgement assumptions are satisfied.

### Exactly-once semantics

A limited technical guarantee that must not be confused with exactly-once business processing.

### Poison message

A message that repeatedly fails processing.

### Dead-letter queue

A separate destination for messages that cannot be processed successfully.

### Replay

Reprocessing previously stored events.

### Retention policy

The rules controlling how long Kafka records remain available.

### Under-replicated partition

A Kafka partition that does not currently have the expected number of healthy replicas.

---

# 26. Cost and FinOps Terms

### FinOps

The practice of bringing engineering, finance and business perspectives together to manage cloud cost and value.

### Cost governance

The standards, ownership, controls and review processes used to manage spending.

### Cost allocation

Assigning shared or direct costs to products, teams, environments or cost centres.

### Cost centre

A label identifying the organisational unit responsible for a cost.

### Cost-allocation tag

An AWS tag activated and used for cost reporting.

### Cost label

A Kubernetes label used to associate workloads with a product, environment or owner.

### Fixed cost

A cost that exists even when workload usage is low, such as an hourly cluster control-plane charge.

### Variable cost

A cost that changes with usage, such as storage, data transfer or requests.

### Idle cost

Cost incurred while a resource is running but doing little or no useful work.

### Shared cost

Cost produced by a platform service used by multiple products.

### Chargeback

Directly billing or assigning cost to the consuming team.

### Showback

Reporting costs to teams without directly charging them.

### AWS Budget

A configured AWS threshold for cost or usage alerts.

### Cost anomaly

An unexpected increase or unusual spending pattern.

### Expiry tag

A resource tag indicating when a temporary resource should be reviewed or removed.

### Cleanup verification

An independent check confirming that temporary resources were destroyed.

### Orphaned resource

A resource that remains after the workload or environment that created it is gone.

### OpenCost

An open-source Kubernetes cost-allocation tool.

### Kubecost

A Kubernetes cost-monitoring and allocation platform that may be used later.

---

# 27. Documentation Terms

### Documentation as code

Managing documentation through version control, pull requests, automated checks and static-site generation.

### Source of truth

The authoritative location where information is maintained.

### Public documentation

Sanitised documentation intended for recruiters, engineers and other external readers.

### Internal documentation

Documentation containing operational detail intended for authorised platform or product users.

### Reference documentation

Documentation that provides factual details such as commands, labels, ports or configuration fields.

### Tutorial

A learning-oriented document that guides a reader through a complete experience.

### How-to guide

A task-oriented document explaining how to complete a specific action.

### Explanation document

A document describing concepts, reasoning and trade-offs.

### Runbook documentation

Operational procedures intended to be followed during diagnosis, mitigation or recovery.

### Front matter

Structured metadata placed at the beginning of a Markdown document.

### Documentation health

The measured quality of documentation, including freshness, ownership, broken links and required coverage.

### Broken-link check

An automated validation that detects links that no longer resolve.

### Markdown lint

Automated checking of Markdown format and style.

### Diagram as code

A diagram defined in text, such as Mermaid or PlantUML, so it can be version-controlled.

### C4 model

A hierarchical architecture-visualisation approach using context, container, component and code views.

### System context diagram

A high-level diagram showing a system, its users and external dependencies.

### Container diagram

A diagram showing major deployable applications, services and data stores within a system.

### Deployment diagram

A diagram showing how software components map to runtime infrastructure.

### Data-flow diagram

A diagram showing how data moves through systems and trust boundaries.

---

# 28. Evidence and Portfolio Terms

### Evidence

A verifiable artefact demonstrating that a capability was designed, implemented, tested or operated.

### Evidence ID

A unique identifier assigned to an evidence item.

### Evidence matrix

A table connecting skills or claims to repositories, tests, reports and demonstrations.

### Case study

A structured explanation of a problem, constraints, decisions, implementation, failures, results and lessons.

### Demo

A planned demonstration of a platform or product capability.

### Demo script

A written sequence describing the scenario, steps, expected results and key talking points.

### Recruiter route

A guided sequence through the public portfolio designed for a specific review duration.

### Five-minute tour

A concise portfolio route showing the purpose, architecture, flagship project and strongest evidence.

### Technical deep dive

A longer portfolio route for engineers or hiring managers who want implementation and operational detail.

### Public repository

A GitHub repository visible without organisation membership.

### Private repository

A repository restricted to authorised users.

### Sanitisation

Removing or replacing secrets, account IDs, private network details, personal information and other unsafe content before publication.

### Attribution

Clearly identifying upstream work and distinguishing it from Akansof-owned contributions.

### Narration

The ability to explain the project, decisions, failures and outcomes clearly in speech or writing.

### Portfolio truthfulness

Accurately representing what is planned, designed, implemented, tested and demonstrated.

---

# 29. Product Portfolio Terms

### ShopEase

The retail flagship workload based on Google Online Boutique, used to demonstrate microservices, GitOps, observability, release and rollback practices.

### FinVault

The financial-services workload based on Apache Fineract, used to demonstrate database reliability, auditability, security and recovery.

### MasterMeds

The pharmacy and retail-management workload based on ERPNext, used to demonstrate complex stateful operations, workers, schedulers and recovery.

### CareBridge

The healthcare workload based on OpenMRS, used to demonstrate synthetic sensitive data, access control, auditability and security review.

### TransRoute

The logistics workload based on Fleetbase, used to demonstrate event streaming, Kafka, consumer lag, retries and replay.

### GridSense

The energy and IoT workload based on ThingsBoard, used to demonstrate telemetry, MQTT, burst load, capacity and retention.

### Akansof Learn

The internal learning system based on Moodle.

### WorkHub

The internal project and work-management system based on OpenProject.

### SalesHub

The internal customer-relationship system based on SuiteCRM.

### PeopleCore

The internal people-management system based on Frappe HR.

### NovaPay

An advanced payments workload based on Mojaloop, reserved for later distributed financial-systems study.

### TelcoCore

An advanced telecom laboratory based on Open5GS and UERANSIM.

### Reliability Lab

A dedicated environment for observability, failure and SRE exercises.

### Performance Lab

A dedicated environment for load, saturation and capacity experiments.

### Resilience Lab

A dedicated environment for repeatable chaos and recovery experiments.

---

# 30. Business and Service Terms

### Business capability

A function the organisation or product provides, such as retail checkout, loan management or delivery tracking.

### Business process

A sequence of activities that delivers a business outcome.

### User journey

A sequence of actions taken by a user to achieve an outcome.

### Service

A software capability exposed through an interface and owned operationally.

### Component

A logical part of a system that may or may not be independently deployed.

### Dependency

A service, data store or platform component required by another system.

### Shared service

A service used by multiple teams or products and generally owned by PlatformOne.

### Product service

A service owned by a product team.

### Service tier

A classification indicating service importance and expected operational controls.

### Criticality

The degree of business or operational importance assigned to a system.

### Data owner

The team responsible for the meaning, correctness and appropriate handling of data.

### Service owner

The team accountable for the service’s operation and lifecycle.

---

# 31. Operational Terms

### Health check

A test used to determine whether an application is alive or ready to receive traffic.

### Liveness probe

A Kubernetes check used to determine whether a container should be restarted.

### Readiness probe

A Kubernetes check used to determine whether a pod should receive traffic.

### Startup probe

A Kubernetes check used to allow slow-starting applications time to initialise.

### Maintenance

Planned work required to keep a system supported, secure and reliable.

### Change management

The process used to review, approve, implement and verify changes.

### Rollout

The process of deploying a new workload version.

### Deployment failure

A release that cannot become healthy or meet verification requirements.

### Partial failure

A condition where some components or user journeys fail while others remain available.

### Dependency failure

A failure in a required service or resource.

### Resource exhaustion

A condition where CPU, memory, storage, connections or another limited resource is consumed.

### Connection exhaustion

A condition where all available network or database connections are in use.

### Graceful degradation

Continuing to provide reduced functionality when a dependency or component fails.

### Blast radius

The scope of systems, users or data affected by a failure or change.

### Recovery

Restoring the service to an acceptable operational state.

### Verification

Checking that a change, promotion or recovery produced the intended result.

### Operational readiness

The state in which ownership, telemetry, alerts, runbooks, recovery and support expectations are sufficiently defined.

---

# 32. Review and Maintenance Terms

### Last reviewed

The date on which a document or control was most recently evaluated.

### Next review

The planned date for the next evaluation.

### Active

A document or capability currently in use.

### Draft

A document still being developed and not yet approved.

### Proposed

A decision or standard awaiting approval.

### Accepted

An approved decision or standard.

### Deprecated

Still present but discouraged and scheduled for replacement or removal.

### Superseded

Replaced by a newer document or decision.

### Archived

No longer active but retained for historical reference.

### Stale

Potentially outdated and requiring review.

### Review cadence

The planned frequency for evaluating a document, control or capability.

---

# 33. Abbreviations

| Abbreviation | Meaning |
|---|---|
| ACM | AWS Certificate Manager |
| ADR | Architecture Decision Record |
| ALB | Application Load Balancer |
| API | Application Programming Interface |
| AWS | Amazon Web Services |
| CD | Continuous Delivery or Continuous Deployment |
| CI | Continuous Integration |
| CIDR | Classless Inter-Domain Routing |
| CLI | Command-Line Interface |
| CPU | Central Processing Unit |
| CRD | Custom Resource Definition |
| DNS | Domain Name System |
| DR | Disaster Recovery |
| EBS | Elastic Block Store |
| EC2 | Elastic Compute Cloud |
| ECR | Elastic Container Registry |
| EFS | Elastic File System |
| EKS | Elastic Kubernetes Service |
| ESO | External Secrets Operator |
| HPA | Horizontal Pod Autoscaler |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| IaC | Infrastructure as Code |
| IAM | Identity and Access Management |
| IDP | Internal Developer Platform |
| KRaft | Kafka Raft metadata mode |
| mTLS | Mutual Transport Layer Security |
| MQTT | Message Queuing Telemetry Transport |
| NAT | Network Address Translation |
| OIDC | OpenID Connect |
| OTel | OpenTelemetry |
| OU | Organisational Unit |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| RBAC | Role-Based Access Control |
| RDS | Relational Database Service |
| S3 | Simple Storage Service |
| SAST | Static Application Security Testing |
| SBOM | Software Bill of Materials |
| SCA | Software Composition Analysis |
| SCP | Service Control Policy |
| SLA | Service Level Agreement |
| SLI | Service Level Indicator |
| SLO | Service Level Objective |
| SRE | Site Reliability Engineering |
| STS | Security Token Service |
| TLS | Transport Layer Security |
| VPC | Virtual Private Cloud |

---

# 34. Glossary Maintenance Rules

- Add a term when it appears in multiple documents or is important to project understanding.
- Use the same spelling and capitalisation across all documents.
- Prefer the project-specific meaning over a broad textbook definition.
- Link to official documentation from technical reference pages rather than expanding this glossary into a product manual.
- Mark terms as deprecated when the project stops using them.
- Do not silently rename established terms.
- Record major naming changes in an ADR.
- Review the glossary when adding a major tool, product or organisational concept.
- Keep abbreviations defined both in the glossary and on first use in long documents.
- Avoid multiple terms for the same concept unless the distinction is documented.

---

# 35. Related Documents

- `project-charter.md`
- `scope.md`
- `success-criteria.md`
- `non-goals.md`
- `master-architecture-plan.md`
- `sre-career-roadmap.md`
- `learning-aligned-portfolio.md`
- `zero-cost-build-strategy.md`
- `organisation-structure-plan.md`
- `documentation-plan.md`
- `implementation-action-roadmap.md`
- Architecture Decision Record index
