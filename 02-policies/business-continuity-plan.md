# City of Municipality: Data Warehouse Business Continuity Plan

*Fictional scenario for demonstration purposes. All names and contact details are examples.*

| | |
| --- | --- |
| **System Name** | Municipal Data Warehouse (MDW) |
| **Organization Name** | City of Municipality |
| **Policy Owner** | Data Governance Board, IT Department |
| **Security Categorization** | High (based on FIPS 199 / NIST SP 800-60) |
| **Version** | 1.0 |
| **Date** | October 31, 2025 |

## Executive Summary

This Business Continuity Plan (BCP) outlines the City of Municipality's strategy, procedures, and resources for responding to a significant disruption affecting the Municipal Data Warehouse (MDW). The MDW is classified as a High-Risk system due to the critical role its data integrity plays in budgeting, resource allocation, and public safety decision-making. The goal of this BCP is to ensure the City can continue its essential operations and resume full MDW functionality within established recovery objectives, mitigating adverse impacts to the City's mission and public trust.

## Business Impact Analysis Summary

The Business Impact Analysis (BIA) is the foundational component of the BCP. It links the MDW to the City's mission and defines the maximum acceptable outage.

### Mission/Business Processes Supported by MDW

| Mission/Business Process | Criticality | Impact of MDW Disruption |
| ------------------------ | ----------- | ------------------------ |
| Strategic Decision-Making and Reporting | HIGH | Inability to cross-reference data (e.g., zoning vs. public services) for informed policy and budget decisions. Severe long-term impact on City efficiency and public trust. |
| Compliance and Audit Reporting | HIGH | Failure to provide mandated, consolidated data for state/federal audits (e.g., financial reporting) and internal oversight. High financial and reputational risk. |
| Open Data Public Service | MODERATE | Inability to provide timely updates to publicly available datasets, hindering the City's open data mandate and reducing government transparency. |
| Data Synchronization and Offloading | MODERATE | Increased workload on Oracle production systems due to continuous direct querying, potentially impacting real-time departmental operations. |

### Criticality Determination

| System | Maximum Tolerable Downtime (MTD) | Recovery Time Objective (RTO) | Recovery Point Objective (RPO) |
| ------ | -------------------------------- | ----------------------------- | ------------------------------ |
| MDW | 7 days | 48 hours | 24 hours |

**Rationale:** Due to the scheduled (non-real-time) update nature of the MDW, essential departmental operations continue via source systems. However, audit cycles and critical weekly/monthly reporting require MDW data access within 7 days. The RTO of 48 hours allows for a full rebuild/restore from backup.

## Concept of Operations

The BCP is divided into three distinct phases to manage a disruptive event: Activation and Notification, Recovery, and Reconstitution.

### Roles and Responsibilities

| Role | Responsibility |
| ---- | -------------- |
| Contingency Plan Director (CPD) | The Chief Information Officer (CIO) or delegate. Provides authority, manages overall response, and makes final recovery decisions. |
| Contingency Plan Coordinator (CPC) | The Data Warehouse Manager. Executes the plan, leads the recovery team, and manages communications. |
| Recovery Team | Core IT Department personnel (Database Admins, Network Engineers). Responsible for implementing the Recovery phase procedures. |
| Data Owners / Department Leads | The Data Governance Board members and Department Heads. Provide business process input and validate data integrity post-recovery. |

### Overview of the Three Phases

1. **Activation and Notification:** Initial determination that a disruption has occurred, activation of the BCP, and notification of the recovery team and management.
2. **Recovery:** Immediate actions are taken to restore the MDW to operational status at a designated contingency site or through internal failover, meeting the 48-hour RTO.
3. **Reconstitution:** The MDW environment is restored to normal operating conditions, all checks are validated, and the system is returned to full production status.

## Activation and Notification

### Activation Criteria

The BCP is activated when any MDW disruption is expected to exceed the 4-hour threshold, making it unlikely to meet the 48-hour RTO without formal recovery efforts. Examples include:

- Complete loss of the primary data center hosting the MDW
- Total unrecoverable corruption of the SQL Server databases
- System compromise (e.g., ransomware) requiring a full rebuild

### Notification Procedures

1. **Initial Discovery:** The CPC receives notification of a significant system failure.
2. **CPD Authorization:** The CPC contacts the CPD to confirm BCP activation.
3. **Team Mobilization:** The CPC activates the Recovery Team via a designated conference line and secure group chat, issuing the "MDW Contingency Alert."
4. **Stakeholder Communication:** The CPD (or delegated role) notifies the Data Governance Board and department heads of the outage, providing estimated recovery timelines.

## Recovery

This phase focuses on restoring the MDW environment to meet the 48-hour RTO.

### Backup and Recovery Strategy

| MDW Component | Backup Strategy | Contingency Recovery Strategy |
| ------------- | --------------- | ----------------------------- |
| SQL Database (Data) | Full weekly backups, differential daily backups, transaction log backups every 15 minutes. Backups stored offsite (cloud/secure location). | **Priority 1 (Primary):** Restore the latest full backup and transaction logs to a warm standby server cluster at the secondary disaster recovery site. |
| Operating System/Applications | Standard virtual machine (VM) snapshot and image backups. | **Priority 2 (Secondary):** Deploy the latest MDW application image onto the restored VMs/cluster. |
| Network and Connectivity | Documented configuration (IPs, firewall rules, VLANs) for failover. | **Priority 3 (Tertiary):** Update DNS and firewall rules to point all departmental source systems and user access to the recovery site IP. |

### Recovery Procedures

1. **Secure Site Access:** The Recovery Team confirms secure access to the secondary recovery site.
2. **Hardware/VM Preparation:** Provision necessary virtual machines or physical hardware for the SQL Server instance and application layer.
3. **Data Restore (Meet RPO):** Restore the latest available database backups, prioritizing transactions to meet the 24-hour RPO.
4. **System Configuration:** Reconfigure database connectivity, security groups, and access controls as documented in the System Security Plan (SSP).
5. **Data Validation (Testing):** Data Owners/Department Leads perform critical sanity checks on the recovered data (e.g., checking last-reported budget figures, checking PII record counts).

## Reconstitution

### Transition to Production

1. **System Verification:** The CPC verifies that the recovered MDW is fully functional, secure, and meets all security control requirements (e.g., encryption, 2FA, logging).
2. **Source System Synchronization:** Resume the scheduled data synchronization feeds from the Oracle production systems to the recovered MDW instance.
3. **Final Approval:** The CPD authorizes the return to normal operation.
4. **Deactivation:** The BCP is formally deactivated.

### Lessons Learned

Within 30 days of the incident, the CPD and CPC will conduct a "Lessons Learned" review with all involved parties to document:

- Timeline accuracy and recovery objective achievement
- Areas where the plan failed or caused confusion
- Updates required for this BCP and the Disaster Recovery Plan (DRP)
- Personnel training needs

## Plan Maintenance

This plan must be reviewed, tested, and updated annually, or whenever a major change is made to the MDW infrastructure, data handling, or City mission processes. The Contingency Plan Coordinator is responsible for plan maintenance.

## Appendix A: Team Contact Information (Example)

| Name | Role | Contact (Office) | Contact (Cell/Emergency) |
| ---- | ---- | ---------------- | ------------------------ |
| Jane Doe | Contingency Plan Director (CIO) | 555-123-4000 | 555-123-4001 |
| John Smith | Contingency Plan Coordinator (MDW Manager) | 555-123-4002 | 555-123-4003 |
