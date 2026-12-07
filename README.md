# blow-tech

**Infrastructure & Systems Engineer | Hybrid Infrastructure | Windows & Linux | Microsoft 365 & Azure | Virtualization | IaC & Automation**

---

## About me

Infrastructure and Systems Engineer with 10+ years of experience operating, maintaining and supporting enterprise Windows, Linux and Microsoft 365 environments.

My technical focus includes hybrid infrastructure, identity and access management, virtualization, infrastructure automation, security, monitoring and operational reliability.

I build solutions around repeatability, least privilege, auditability and controlled change management, with particular attention to service availability, data protection and recoverability.

This GitHub portfolio brings together infrastructure lab environments, automation frameworks, administrative toolkits, migration methodologies and technical documentation.

> Engineering philosophy: Automate responsibly. Validate before execution. Design for failure. Always plan for recovery.

---

## Areas of expertise

| Domain | Technologies |
|---|---|
| Windows Infrastructure | Windows Server, Active Directory, DNS, DHCP, GPO, AD CS, DFS, WSUS |
| Microsoft 365 | Exchange Online, Entra ID, Intune, Microsoft Graph |
| Cloud Infrastructure | Microsoft Azure, Az PowerShell, Hybrid Infrastructure |
| Identity & Security | IAM, RBAC, Least Privilege, Access Auditing |
| Virtualization | VMware vSphere, ESXi, vCenter, Hyper-V, Azure Local (Azure Stack HCI) |
| Linux Administration | RHEL, Bash, systemd, SELinux, logrotate |
| High Availability | Failover Clustering, SQL Server FCI, Storage Spaces Direct, iSCSI |
| Infrastructure as Code | Terraform, Ansible |
| Containers & Orchestration | Docker, Kubernetes, Argo CD, Istio |
| Monitoring & Observability | Prometheus, Grafana, Alertmanager |
| Automation & CI/CD | PowerShell, Bash, Git, GitHub Actions |

---

## Featured projects

### [labhandzone-infra](https://github.com/blow-tech/labhandzone-infra)

**Enterprise Infrastructure Lab — Infrastructure as Code**

Terraform and Ansible-based infrastructure lab on VMware vSphere, designed to simulate enterprise infrastructure environments.

- Active Directory forest and domain services.
- SQL Server Failover Cluster Instance using iSCSI storage.
- Windows file services and centralized patch management.
- WSUS with GPO-driven patch rings.
- Automated infrastructure configuration.
- CI-based Terraform validation, Ansible syntax checks, YAML linting and PowerShell template validation.

**Technologies:** Terraform · Ansible · VMware vSphere · Active Directory · SQL Server · GitHub Actions

### [VMware-to-Hyper-migration](https://github.com/blow-tech/VMware-to-Hyper-migration)

**Virtualization Migration & Infrastructure Modernization**

A phase-gated migration methodology for transitioning VMware infrastructure to Hyper-V and Azure Local.

- Infrastructure discovery and assessment.
- Migration readiness and dependency analysis.
- Evidence-based migration checkpoints.
- Backup, restore and rollback requirements.
- Domain controller migration strategy based on rebuilding and replication.
- Post-migration validation and operational handover.

**Technologies:** VMware · PowerCLI · Hyper-V · Azure Local · Ansible · Storage Spaces Direct

### [fleet-monitoring-stack](https://github.com/blow-tech/fleet-monitoring-stack)

**Infrastructure Monitoring & Observability**

A centralized monitoring architecture for RHEL fleets, designed to align monitoring configuration with infrastructure inventory.

- Prometheus metrics collection.
- Grafana dashboards.
- Alertmanager alerting.
- Inventory-driven scrape target generation.
- Docker Compose deployment.
- Kubernetes deployment with GitOps tooling.

**Technologies:** Prometheus · Grafana · Alertmanager · Ansible · Docker · Kubernetes · Argo CD · Istio

### [linux-audit-toolkit](https://github.com/blow-tech/linux-audit-toolkit)

**Linux Infrastructure Auditing & Operational Security**

A read-only auditing framework designed for repeatable Linux infrastructure assessments.

- Filesystem and disk utilization auditing.
- User, group and sudo privilege auditing.
- Permission drift detection.
- Listening port inventory.
- Authentication and brute-force indicator analysis.
- Rotated and compressed log analysis.
- Consistent exit codes for scheduled execution.
- Fleet-wide deployment through an idempotent Ansible role.

**Technologies:** RHEL · Bash · Ansible · systemd · Linux Security

### [powershell-admin-toolkit](https://github.com/blow-tech/powershell-admin-toolkit)

**Windows Server & Microsoft 365 Administration**

A collection of operational automation and reporting tools for Windows infrastructure and Microsoft 365 environments.

- Active Directory lifecycle reporting.
- Exchange Online auditing.
- Entra ID and privileged-role auditing.
- Password-expiry notifications.
- Infrastructure health reporting.
- Microsoft Graph-based inventory.
- Read-only Microsoft 365 reporting toolkit.
- Exchange and Entra sign-in exports.

**Technologies:** PowerShell · Active Directory · Microsoft 365 · Exchange Online · Microsoft Graph · Entra ID

---

## Engineering principles

- **Safety first:** Read-only auditing and discovery wherever possible.
- **Least privilege:** Explicit permissions and scoped administrative access.
- **Idempotency:** Repeatable infrastructure and configuration management.
- **Controlled changes:** Validation, impact assessment and rollback planning.
- **Observability:** Meaningful logging, monitoring and actionable reporting.
- **Recoverability:** Backup verification, restore validation and disaster recovery planning.
- **Security by design:** No hardcoded credentials or environment-specific secrets.
- **Documentation:** Clear prerequisites, usage instructions and operational procedures.
- **Continuous improvement:** Regular code review, maintenance and automated validation.

---

## Professional development

Current areas of technical development:

- Linux Foundation Certified System Administrator (LFCS) — In progress.
- Advanced Linux systems administration and troubleshooting.
- Infrastructure as Code and configuration management.
- Hybrid cloud and identity architecture.
- Virtualization modernization.
- Kubernetes and infrastructure observability.
- Secure enterprise automation.

---

## Security & responsible use

Public repositories are intended for educational, laboratory and professional reference purposes.

- Repositories are sanitized to exclude production credentials, customer data and environment-specific secrets.
- Audit and discovery tools favor read-only operations.
- Administrative and infrastructure changes should be reviewed and validated in a non-production environment before deployment.
- Automation must be adapted to the target environment, permissions model and operational requirements.

---

## Connect with me

- [GitHub Portfolio](https://github.com/blow-tech)
- LinkedIn: Add your professional LinkedIn profile URL here.

---

**Reliable infrastructure. Secure automation. Operational excellence.**
