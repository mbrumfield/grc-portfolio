# 02 – Policies

Policies translate a categorization and a set of risks into rules people can follow. With the municipal data warehouse categorized as **High** (see [01-system-categorization](../01-system-categorization/)), I authored four policies that establish the security expectations, responsibilities, and recovery commitments appropriate for that level of impact.

## Why these four

Each policy addresses a different layer of protection for the warehouse:

| Layer | Policy | Question it answers |
| ----- | ------ | ------------------- |
| People | Security Awareness and Training | Do the people with access know how to protect the system, and are privileged roles trained for their specific risks? |
| Assets | IT Asset Management | Do we know what components make up the system, who owns them, and how they are managed from acquisition to disposal? |
| Data | Data Classification | Is data classified by sensitivity, and are handling requirements matched to each level? |
| Resilience | Business Continuity Plan | If the system is disrupted, how quickly can it be restored, by whom, and to what point in time? |

## Policies

### [Security Awareness and Training Policy](security-awareness-training-policy.md)

Defines training for all personnel with access to the warehouse: initial, annual, and event-triggered training, plus quarterly phishing simulations to measure program maturity. It requires specialty training for database administrators, Data Governance Board members, and the incident response team, and covers advanced persistent threats, phishing, and insider threats. Training completion is a condition of continued access.

### [IT Asset Management Policy](asset-management-policy.md)

Establishes accountability for every asset supporting the warehouse, including servers, databases, ETL tools, virtual machines, backups, and documentation. It defines owner and custodian roles, a central asset registry, and requirements for each lifecycle stage: acquisition, deployment, operation, auditing, and retirement.

### [Data Classification Policy](data-classification-policy.md)

Adopts a three-tier model (High, Moderate, and Low Risk) aligned with the FIPS 199 categorization. It sets minimum handling requirements for each tier across access control, encryption, storage and disposal, monitoring, and data sharing. Because the warehouse holds data of mixed sensitivity, the policy applies the high-water mark principle to the system as a whole.

### [Business Continuity Plan](business-continuity-plan.md)

Documents how the City restores the warehouse after a significant disruption. It includes a business impact analysis, recovery objectives (MTD, RTO, and RPO), roles for plan activation, backup and recovery strategies, recovery procedures, reconstitution steps, and a lessons-learned process.

## How the policies connect to the rest of the project

- **Categorization:** The High designation and the integrity emphasis shape the handling requirements and recovery objectives in each policy.
- **Controls:** Each policy supports controls in NIST SP 800-53 Rev 5, including the Awareness and Training (AT), Configuration Management (CM), Risk Assessment (RA), Media Protection (MP), and Contingency Planning (CP) families. See the [control mapping](../03-controls/) for the traceability.
- **Risks:** The policies support the treatment of the risks in the [risk assessment](../04-risk/). For example, the Asset Management policy supports the system component inventory risk (CM-8), and the Security Awareness policy addresses insider threat and data mining risk through specialized training.

## Format note

All four policies follow a consistent structure: purpose, scope, roles and responsibilities, requirements, and enforcement or maintenance. The Business Continuity Plan follows the contingency planning structure from NIST guidance.

*Fictional scenario for demonstration purposes. Names and contact details in these documents are examples.*

[Back to the project overview](../README.md)
