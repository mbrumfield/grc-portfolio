# Control Assessment: Implementation Statements and Sample Evidence

*Fictional scenario for demonstration purposes.*

This page documents a simulated control assessment of the City of Municipality's municipal data warehouse, completed in **Compyl**, a governance, risk, and compliance (GRC) platform. For each selected NIST SP 800-53 Rev 5 control, I identified the control as it exists in the environment, wrote a response describing *how* it is implemented, and listed the sample evidence an auditor would request to verify it.

## Assignment

Simulate a risk assessment or audit of the system. From the NIST SP 800-53 Rev 5 control catalog loaded in Compyl, choose 65 controls relevant to the system, then for each one:

1. Identify the control as **in place** and provide a **response** that explains the implementation specifically enough to be tested.
2. List **sample evidence** that would demonstrate the control is operating.

The system was categorized **High** (see [01-system-categorization](../01-system-categorization/)), and the baseline selection control (PL-10) documents the use of the **NIST SP 800-53 Rev 5 High baseline**.

## Approach

- **Tied each response to the system.** Responses reference the actual environment: SQL Server, ETL jobs from Oracle source systems, the CMDB, a SIEM, a privileged access management (PAM) solution, and named City roles such as the IT Director, CIO, and Data Governance Board.
- **Defined the organization-defined parameters.** Where a control leaves values to the organization, the response commits to a specific one (for example, three invalid logon attempts in 30 minutes for AC-7, and a 48-hour recovery time objective in MA-6).
- **Aligned with the policies.** Responses reference and build on the [policies](../02-policies/) and the [risk assessment](../04-risk/).
- **Chose evidence that is realistic.** Each evidence item is an artifact an assessor would ask to see, such as a configuration screenshot, log excerpt, signed approval, or policy extract.

*Evidence is listed by name to show what would be collected. The artifacts themselves are not included in this repository.*

## Summary: 65 controls across 20 families

| Family | Controls |
| ------ | -------: |
| AC: Access Control | 3 |
| AT: Awareness and Training | 2 |
| AU: Audit and Accountability | 3 |
| CA: Assessment, Authorization, and Monitoring | 3 |
| CM: Configuration Management | 3 |
| CP: Contingency Planning | 3 |
| IA: Identification and Authentication | 3 |
| IR: Incident Response | 3 |
| MA: Maintenance | 4 |
| MP: Media Protection | 2 |
| PE: Physical and Environmental Protection | 4 |
| PL: Planning | 3 |
| PM: Program Management | 5 |
| PS: Personnel Security | 3 |
| PT: PII Processing and Transparency | 3 |
| RA: Risk Assessment | 4 |
| SA: System and Services Acquisition | 5 |
| SC: System and Communications Protection | 4 |
| SI: System and Information Integrity | 3 |
| SR: Supply Chain Risk Management | 2 |
| **Total** | **65** |

## Index

| Control | Title | Family |
| ------- | ----- | ------ |
| AC-5 | Separation of Duties | Access Control |
| AC-7 | Unsuccessful Logon Attempts | Access Control |
| AC-8 | System Use Notification | Access Control |
| AT-2 | Literacy Training and Awareness | Awareness and Training |
| AT-4 | Training Records | Awareness and Training |
| AU-6 | Audit Record Review, Analysis, and Reporting | Audit and Accountability |
| AU-8 | Time Stamps | Audit and Accountability |
| AU-11 | Audit Record Retention | Audit and Accountability |
| CA-3 | Information Exchange | Assessment, Authorization, and Monitoring |
| CA-6 | Authorization | Assessment, Authorization, and Monitoring |
| CA-7 | Continuous Monitoring | Assessment, Authorization, and Monitoring |
| CM-2 | Baseline Configuration | Configuration Management |
| CM-5 | Access Restrictions for Change | Configuration Management |
| CM-10 | Software Usage Restrictions | Configuration Management |
| CP-6 | Alternate Storage Site | Contingency Planning |
| CP-8 | Telecommunications Services | Contingency Planning |
| CP-9 | System Backup | Contingency Planning |
| IA-2 | Identification and Authentication (Organizational Users) | Identification and Authentication |
| IA-5(18) | Authenticator Management | Password Managers | Identification and Authentication |
| IA-6 | Authentication Feedback | Identification and Authentication |
| IR-4 | Incident Handling | Incident Response |
| IR-5 | Incident Monitoring | Incident Response |
| IR-6 | Incident Reporting | Incident Response |
| MA-2 | Controlled Maintenance | Maintenance |
| MA-3 | Maintenance Tools | Maintenance |
| MA-3(5) | Maintenance Tools | Execution with Privilege | Maintenance |
| MA-6 | Timely Maintenance | Maintenance |
| MP-4 | Media Storage | Media Protection |
| MP-6 | Media Sanitization | Media Protection |
| PE-6 | Monitoring Physical Access | Physical and Environmental Protection |
| PE-8 | Visitor Access Records | Physical and Environmental Protection |
| PE-10 | Emergency Shutoff | Physical and Environmental Protection |
| PE-15 | Water Damage Protection | Physical and Environmental Protection |
| PL-4 | Rules of Behavior | Planning |
| PL-10 | Baseline Selection | Planning |
| PL-11 | Baseline Tailoring | Planning |
| PM-2 | Information Security Program Leadership Role | Program Management |
| PM-5 | System Inventory | Program Management |
| PM-6 | Measures of Performance | Program Management |
| PM-12 | Insider Threat Program | Program Management |
| PM-14 | Testing, Training, and Monitoring | Program Management |
| PS-3 | Personnel Screening | Personnel Security |
| PS-4 | Personnel Termination | Personnel Security |
| PS-6 | Access Agreements | Personnel Security |
| PT-2 | Authority to Process Personally Identifiable Information | PII Processing and Transparency |
| PT-3 | Personally Identifiable Information Processing Purposes | PII Processing and Transparency |
| PT-7 | Specific Categories of Personally Identifiable Information | PII Processing and Transparency |
| RA-2 | Security Categorization | Risk Assessment |
| RA-3 | Risk Assessment | Risk Assessment |
| RA-5(2) | Vulnerability Monitoring and Scanning | Update Vulnerabilities to Be Scanned | Risk Assessment |
| RA-7 | Risk Response | Risk Assessment |
| SA-4 | Acquisition Process | System and Services Acquisition |
| SA-4(12) | Acquisition Process | Data Ownership | System and Services Acquisition |
| SA-8(14) | Security and Privacy Engineering Principles | Least Privilege | System and Services Acquisition |
| SA-8(20) | Security and Privacy Engineering Principles | Secure Metadata Management | System and Services Acquisition |
| SA-8(33) | Security and Privacy Engineering Principles | Minimization | System and Services Acquisition |
| SC-5(3) | Denial-of-service Protection | Detection and Monitoring | System and Communications Protection |
| SC-7 | Boundary Protection | System and Communications Protection |
| SC-13 | Cryptographic Protection | System and Communications Protection |
| SC-43 | Usage Restrictions | System and Communications Protection |
| SI-2(5) | Flaw Remediation | Automatic Software and Firmware Updates | System and Information Integrity |
| SI-7 | Software, Firmware, and Information Integrity | System and Information Integrity |
| SI-11 | Error Handling | System and Information Integrity |
| SR-3(1) | Supply Chain Controls and Processes | Diverse Supply Base | Supply Chain Risk Management |
| SR-6 | Supplier Assessments and Reviews | Supply Chain Risk Management |

---

## AC: Access Control

### AC-5: Separation of Duties

**Status:** In Place

**Implementation statement**

The City of Municipality separates the duties of the Database Administrator (DBA) and the Data Owner to ensure that no single individual can create accounts and approve access to data sets within the data warehouse.

**Sample evidence**

- Role-Based Access Control Matrix
- Screenshot of approval log
- Quarterly review memo signed by the IT Director

### AC-7: Unsuccessful Logon Attempts

**Status:** In Place

**Implementation statement**

Enforce a limit of 3 consecutive invalid logon attempts by a user during a 30-minute period before locking the account until released by an administrator from the IT Department.

**Sample evidence**

- Screenshot of the SQL Server Security Policy
- Screenshot of the Windows Group Policy Object (GPO)
- Sample Helpdesk Ticket

### AC-8: System Use Notification

**Status:** In Place

**Implementation statement**

The City of Municipality displays a system use notification in the form of a warning banner before granting access to the data warehouse. The message notifies to users that the system is for authorized use only, activity is monitored/logged/subject to audit, and use of the system indicates consent to monitoring and recording. The banner remains on the screen until the user acknowledges the conditions and logs in.

**Sample evidence**

- Login screen screenshot
- Access control policy

---

## AT: Awareness and Training

### AT-2: Literacy Training and Awareness

**Status:** In Place

**Implementation statement**

The City of Municipality provides foundational security and awareness training to all personnel requiring access to the data warehouse as part of initial onboarding and occurs annually afterwards or following a major security incident. The curriculum covers fundamental security topics, phishing, social engineering, and specific handling requirements for high-integrity data and personally identifiable information (PII) stored within the data warehouse. The training content is updated annually and after major security incidents. Lessons learned from incidents or breaches are conducted in workshops for personnel.

**Sample evidence**

- Security training policy
- Learning management system (LMS) course outline/syllabus

### AT-4: Training Records

**Status:** In Place

**Implementation statement**

The City of Municipality maintains records of the completion of the Mandatory Annual Data Classification and Personally Identifiable Information (PII) Handling Training for all users (Data Owners, City employees). The specific training module content is retained for a minimum of three years.

**Sample evidence**

- Training completion report (PDF or CSV)
- Training curriculum documentation (outline, slides, etc.)

---

## AU: Audit and Accountability

### AU-6: Audit Record Review, Analysis, and Reporting

**Status:** In Place

**Implementation statement**

The organization conducts regular reviews and analyses of all data warehouse administrative audit logs, failed access attempts, and SELECT/INSERT/UPDATE/DELETE queries targeting PII-containing tables. Upon detecting any suspicious activity, the organization promptly reports it to the IT Director and the Data Governance Board within 4 hours.

**Sample evidence**

- Security Information and Event Management (SIEM) alert policy
- Monthly audit report
- Excerpt from the City's Incident Response Plan (IRP)

### AU-8: Time Stamps

**Status:** In Place

**Implementation statement**

The data warehouse utilizes internal system clocks that are synchronized with the City's authoritative Network Time Protocol (NTP) server to generate timestamps. All audit records must record time measurements to the nearest second and must use Coordinated Universal Time (UTC), with the local time offset noted in the configuration, to ensure a unified and forensically accurate time standard.

**Sample evidence**

- Screenshot of Network Time Protocol (NTP) synchronization setting (e.g. Windows Time Service - W32Time)
- Proof of SQL log Coordinated Universal Time (UTC) format (e.g. Microsoft SQL Server audit log)
- Data warehouse system hardening checklist signed by the IT Director containing the time synchronization section

### AU-11: Audit Record Retention

**Status:** In Place

**Implementation statement**

The City of Municipality retains records for a minimum of three (3) years in accordance with the city's records retention schedule and regulatory requirements. The records are stored and encrypted at rest and in transit to support integrity, confidentiality, and availability to support the investigations of security incidents and compliance audits.

**Sample evidence**

- Audit retention policy
- Audit record archives

---

## CA: Assessment, Authorization, and Monitoring

### CA-3: Information Exchange

**Status:** In Place

**Implementation statement**

The City of Municipality approves and manages the exchange of information between the system and external systems using interconnection security agreements (ISAs). The agreements define the technical interface, encryption requirements, and specific roles authorized to initiate data transfers. The ISAs are reviewed and updated annually.

**Sample evidence**

- Sample interconnection security agreements (ISA)
- Privacy plan

### CA-6: Authorization

**Status:** In Place

**Implementation statement**

The City of Municipality assigns the City Manager as the authorizing official for the data warehouse. This senior official ensures that all inherited common controls are accepted before commencing operations. This authorization is formally documented by the City Manager in the Authorization to Operate (ATO), which is updated annually following a comprehensive security assessment.

**Sample evidence**

- Authorizing Official (AO) memo
- Most recent Authorization to Operate (ATO) letter
- Risk acceptance document (signed by the City Manager)

### CA-7: Continuous Monitoring

**Status:** In Place

**Implementation statement**

The City of Municipality implements a system-level continuous monitoring system that includes:

- **a.** Monitoring system integrity through daily database integrity checksums and weekly vulnerability scans

- **b.** Conducting ongoing assessment of control effectiveness quarterly

- **c and d.** Ongoing control assessments are performed in accordance with the continuous monitoring strategy. This includes vulnerability scanners, configuration management tools, and security information and event management (SIEM) systems

- **e.** Correlating data from the SIEM against vulnerability scan results to detect trends

- **f.** Triggering a formal Incident Response (IR) procedure for any failed integrity checks or high-severity vulnerabilities

- **g.** Reporting the security and privacy status of the MDW to the Authorizing Official (City Manager) and the Data Governance Board quarterly

**Sample evidence**

- Continuous monitoring strategy document
- Quarterly security status report (most recent)
- Database integrity check script log

---

## CM: Configuration Management

### CM-2: Baseline Configuration

**Status:** In Place

**Implementation statement**

The City of Municipality develops, documents, and maintains a current baseline configuration of the data warehouse, including the operating system, database schema, and all other scheduled extract, transform, and load (ETL) jobs under the configuration control using the Configuration Management Database (CMDB). The baseline is reviewed and updated quarterly or immediately after an installation, upgrade, or modification of a database or ETL process.

**Sample evidence**

- Baseline configuration document
- Configuration Management Database (CMDB) screenshot
- Quarterly review report (approved by the IT Director)

### CM-5: Access Restrictions for Change

**Status:** In Place

**Implementation statement**

The organization defines, documents, approves, and enforces physical and logical access restrictions associated with all changes to the data warehouse, ensuring that only personnel assigned to System Administrator roles have the necessary permissions to deploy or modify the production database schemas, operating system, or ETL configurations.

**Sample evidence**

- Change management procedure document
- Access request ticket example

### CM-10: Software Usage Restrictions

**Status:** In Place

**Implementation statement**

The City of Municipality identifies and prohibits the use of unauthorized software on the data warehouse production servers. Authorized personnel must use all software and associated documentation in accordance with applicable contract agreements, license terms, and copyright laws. The City tracks and monitors the use of software and associated documentation protected by quantity licenses to prevent unauthorized copying, installation, or distribution. Also, peer-to-peer file sharing is controlled and documented to ensure that such capabilities are not employed for the unauthorized distribution, display, performance, or reproduction of copyrighted works or other prohibited content.

**Sample evidence**

- Software usage restrictions list
- Configuration management plan

---

## CP: Contingency Planning

### CP-6: Alternate Storage Site

**Status:** In Place

**Implementation statement**

The City of Municipality established a cloud-based repository as the alternate storage site for all data warehouse backup information. The organization ensures the alternate storage site provides equivalent controls to the primary site, including AES-256 encryption-at-rest and strict, independent access control lists (ACLs) that restrict access only to designated restoration service accounts.

**Sample evidence**

- Cloud storage agreement
- Cloud access policy
- Backup validation log

### CP-8: Telecommunications Services

**Status:** In Place

**Implementation statement**

The City of Municipality implements primary and alternative telecommunications services to support the data warehouse. This includes a diverse set of internet service providers (ISPs). If there is an occurrence of a primary link failure, the system fails over to the alternative provider to maintain data functionality and analyst access.

**Sample evidence**

- Primary and alternative telecommunications service agreements
- Contingency plan document

### CP-9: System Backup

**Status:** In Place

**Implementation statement**

The organization conducts daily full backups of user-level information for the data warehouse and system-level information (database configuration, OS image), consistent with a 24-hour recovery point objective (RPO). System documentation, including the Security Plan and Contingency Plan, is backed up on a monthly basis. All backup information is protected with AES-256 encryption and verified using data integrity checksums upon completion to guarantee confidentiality, integrity, and availability.

**Sample evidence**

- Backup schedule document
- Integrity verification log
- Annual restoration test plan and report

---

## IA: Identification and Authentication

### IA-2: Identification and Authentication (Organizational Users)

**Status:** In Place

**Implementation statement**

The City of Municipality uniquely identifies and authenticates all organizational users, administrative processes (e.g., service accounts), and external data synchronization applications before authorizing access to the data warehouse.

**Sample evidence**

- Active Directory (AD) user policy
- Service account inventory

### IA-5(18): Authenticator Management | Password Managers

**Status:** In Place

**Implementation statement**

The organization employs an enterprise password vault, centrally managed by IT Security, to generate, store, and manage complex passwords for all MDW administrative and non-human service accounts. Access to the enterprise password vault is protected by Multi-Factor Authentication (MFA) and is strictly audited. This ensures that passwords are AES-256 encrypted at rest and masked during use, thereby preventing direct human access to the production credentials.

**Sample evidence**

- Enterprise password vault configuration screenshot
- IT security policy (enterprise password vault excerpt)

### IA-6: Authentication Feedback

**Status:** In Place

**Implementation statement**

The City of Municipality's data warehouse obscures authenticator feedback during the authentication process such as logging in. When a user types their password into the data warehouse portal or administrative console, the characters are masked with asterisks or dots to prevent the viewing of credentials with methods such as shoulder surfing.

**Sample evidence**

- Screenshot of the login screen
- System configuration settings

---

## IR: Incident Response

### IR-4: Incident Handling

**Status:** In Place

**Implementation statement**

The City of Municipality implements an incident handling capability for the data warehouse that strictly follows the NIST-defined lifecycle (Preparation, Detection & Analysis, Containment, Eradication, and Recovery). Incident handling activities are coordinated with contingency plan and disaster recovery procedures by the City departments to validate the continuity of essential services. The City ensures that lessons learned from every High-Risk incident are incorporated into updated incident response (IR) procedures and training within 30 days of incident closure, maintaining rigorous and predictable handling standards.

**Sample evidence**

- Incident Response Plan (IRP) for the data warehouse
- Incident case record template
- Documentation of updates to procedure
- Lessons learned document (e.g., After Action Report (AAR))

### IR-5: Incident Monitoring

**Status:** In Place

**Implementation statement**

The City of Municipality tracks and documents security incidents by monitoring system logs, network traffic, and integrity alerts in real time. Upon the detection of a confirmed incident, the organization preserves all relevant evidence (e.g. full disk images and audit logs) for a minimum of 90 days for forensic analysis and root cause analysis.

**Sample evidence**

- SIEM dashboard screenshot
- Incident response policy

### IR-6: Incident Reporting

**Status:** In Place

**Implementation statement**

The City of Municipality requires all personnel to report suspected incidents affecting the data warehouse to the IT Helpdesk or Security Operations Center (SOC) within 30 minutes of detection. Confirmed incidents involving High-Risk Data (PII, Financials) must be reported to the CIO, Data Governance Board, and City Legal Counsel within 1 hour to ensure compliance with state breach notification laws.

**Sample evidence**

- Incident reporting procedure policy
- Automated alert configuration (from service desk ticket)
- Breach notification contact list

---

## MA: Maintenance

### MA-2: Controlled Maintenance

**Status:** In Place

**Implementation statement**

The City of Municipality manages data warehouse maintenance with the following:

- **a.** Scheduling and reviewing maintenance records according to vendor specifications.

- **b.** Approving and monitoring all on-site and remote activities.

- **c.** Requiring the approval from the IT Director for component removals for off-site repair.

- **d.** Sanitizing equipment to remove all PII and configuration data prior to off-site removal.

- **e.** Verifying that security controls are functioning properly after maintenance.

- **f.** Maintaining records that include date, technician name, tools used, and description of work performed.

**Sample evidence**

- Maintenance log book
- Maintenance policy

### MA-3: Maintenance Tools

**Status:** In Place

**Implementation statement**

The City of Municipality approves, controls, and monitors the use of system maintenance tools on the data warehouse by limiting the usage to a defined allowlist of approved tools. The maintenance tools must be inspected for malicious code before integrating with the data warehouse. The City reviews and updates the approved maintenance tools list annually or immediately following a cybersecurity incident.

**Sample evidence**

- Approved maintenance tools inventory
- Maintenance tool inspection log
- Excerpt for the system maintenance policy

### MA-3(5): Maintenance Tools | Execution with Privilege

**Status:** In Place

**Implementation statement**

The City of Municipality approves, controls, and monitors the use of maintenance tools that execute with increased privilege such as administrator or root access on the data warehouse. All related tools are required to be launched with the Privileged Access Management (PAM) solution, which records the session and logs the executed commands. The IT Security Team reviews the logs monthly or  immediately after an alert from the SIEM tool related to an unauthorized elevated tool usage.

**Sample evidence**

- Privileged tool session log from the PAM solution
- Screenshot of a SIEM alert for unauthorized elevated tool usage

### MA-6: Timely Maintenance

**Status:** In Place

**Implementation statement**

The City of Municipality obtains maintenance support and spare parts for the data warehouse's critical hardware (e.g. servers, storage area network (SAN), network switches) within 4 hours of a failure notification. This timeline allows for the repairing and restoring of the services within the system's 48-hour recovery time objective (RTO). The service level agreements (SLAs) outline to the hardware and software vendors to guarantee timely responses.

**Sample evidence**

- SLA excerpt for vendor response for repairs
- Maintenance support call log to show a vendor responding and correcting the failure

---

## MP: Media Protection

### MP-4: Media Storage

**Status:** In Place

**Implementation statement**

The City of Municipality physically controls and securely stores all digital media containing high-risk data on external hard drives within designated control areas that are fireproof, media safe, and within contracted offsite storage facilities. The City protects these media types with the enforcement of physical access logs, video surveillance, and mandatory encryption (e.g. AES-256) until the media is destroyed or sanitized properly.

**Sample evidence**

- Location log of the high-risk media inventory
- Physical access log for the media

### MP-6: Media Sanitization

**Status:** In Place

**Implementation statement**

The City of Municipality sanitizes all data warehouse system media (e.g. hard disk drives, solid state drives (SSDs), and backup tapes) prior to the disposal or release for reuse using techniques defined in NIST 800-88 Rev 1 (Guidelines for Media Sanitization). Reuse includes media going through a 3-pass cryptographic erase for the purging process. Disposal of media goes through physical destruction (e.g. shredding or incineration) by a certified vendor. A certificate of destruction is required for all media that contained high-risk data.

**Sample evidence**

- Certificate of destruction from a certified vendor
- Internal sanitization log

---

## PE: Physical and Environmental Protection

### PE-6: Monitoring Physical Access

**Status:** In Place

**Implementation statement**

The City of Municipality monitors physical access to the server room that the data warehouse is located continuously, 24/7 via closed-circuit television (CCTV) and motion sensors to detect unauthorized entry. The physical access logs are reviewed weekly and upon the occurrence of security alarms. Findings and investigation results are coordinated with the City's incident response team to ensure that physical breaches are integrated into the security incident handling process.

**Sample evidence**

- Weekly physical access review logs
- CCTV camera map

### PE-8: Visitor Access Records

**Status:** In Place

**Implementation statement**

The City of Municipality maintains visitor access records to the facility where the data warehouse resides (e.g., City Data Center). The records include the visitor's name, organization, date and time of entry/exit, the person visited, and the purpose of the visit. These logs are reviewed weekly by the Facilities Security Officer for any unauthorized or suspicious patterns. Any anomalies in visitor access are reported to the Chief Information Security Officer (CISO) and the IT Director.

**Sample evidence**

- Visitor access record
- Facilities access policy

### PE-10: Emergency Shutoff

**Status:** In Place

**Implementation statement**

The City authorizes physical access to the data center only to personnel that have roles that require them to access the server room (e.g. IT System Administrator, Database Administrator, Facilities Manager, etc.). Physical access authorizations are reviewed and approved by the IT Director every 90 days. Personnel on the list that are terminated or has a change of role has their access immediately revoked.

**Sample evidence**

- Physical access authorization list
- Access control system report from the badge reader system
- Excerpt of the access revocation procedure

### PE-15: Water Damage Protection

**Status:** In Place

**Implementation statement**

The City of Municipality implements water damage protection measures within the data center where the data warehouse server is located for protection against water sources or fire suppression sprinkler pipes above the equipment. The City also utilizes water detection sensors to alert the IT Security Team upon detection. The water damage protection systems and physical infrastructure are inspected quarterly.

**Sample evidence**

- Configuration output of the water detection sensor
- Quarterly inspection log

---

## PL: Planning

### PL-4: Rules of Behavior

**Status:** In Place

**Implementation statement**

The City of Municipality establishes and provides to all users with access to the data warehouse with a set of rules of behavior describing responsibilities for system usage, security, and privacy. The users also receive a documented acknowledgement indicating they understand and agree to abide by the rules before access is authorized. The rules and behaviors are reviewed and updated annually. Users are required to read and re-acknowledge the rules annually and when the rules are significantly revised.

**Sample evidence**

- Documentation of the rules of behavior
- Signed acknowledgement logs

### PL-10: Baseline Selection

**Status:** In Place

**Implementation statement**

The City of Municipality identifies the NIST SP 800-53 Revision 5 High Baseline as the security control baseline for the data warehouse. This is based on the FIPS 199 security categorization using the high-water mark method.

**Sample evidence**

- Security categorization document (see 01-system-categorization)

### PL-11: Baseline Tailoring

**Status:** In Place

**Implementation statement**

The City formally tailors the NIST High Baseline to meet the needs of the warehouse by applying scoping decisions, defining parameter values for the assignments, and adding two supplemental controls to address the specific high integrity risks of the SQL database environment. The controls are documented and approved by the City Manager.

---

## PM: Program Management

### PM-2: Information Security Program Leadership Role

**Status:** In Place

**Implementation statement**

The organization designates the Chief Information Officer (CIO) as the senior information security officer who is responsible for managing the City's overall security program and for ensuring the data warehouse maintains compliance with the High Baseline. The CIO is supported by the Data Governance Board (DGB) for decisions related to high-risk data policies and budget allocation for security improvements.

**Sample evidence**

- Organizational chart
- CIO job description
- Delegation memo
- DGB charter

### PM-5: System Inventory

**Status:** In Place

**Implementation statement**

The City develops, documents, and maintains a comprehensive inventory of all components within the data warehouse's authorization boundary. This inventory includes hardware (e.g., server hostnames, IP/MAC addresses), software (e.g., SQL Server version, installed agents), and network components. The inventory is updated immediately upon installation or retirement and formally reconciled against discovery scans monthly.

**Sample evidence**

- Configuration management database (CMDB)
- Report from the network discovery scan
- Hardware asset tagging procedure documentation

### PM-6: Measures of Performance

**Status:** In Place

**Implementation statement**

The City develops and monitors measures of performance for the security of the data warehouse, focusing on the ability to maintain the High Integrity category. The key metrics are: success rate of annual penetration test remediation, time-to-containment (TTC) for High-Risk incidents, and success rate of meeting the 48-hour recovery time objective (RTO) during the annual disaster recovery tests. The metrics are reported to the Data Governance Board (DGB) quarterly.

**Sample evidence**

- DGB report
- Annual penetration test report

### PM-12: Insider Threat Program

**Status:** In Place

**Implementation statement**

The City implements a formal Insider Threat Program focused on the High-Risk data warehouse environment. The program includes mandatory annual training for all personnel with privileged access (e.g. Database Admins, System Admins, etc.) on recognizing insider threat indicators, and monitoring privileged user activity via the privileged access management (PAM) system. This includes unauthorized data queries, large data exports, or attempts to modify production schema.

**Sample evidence**

- Insider threat training records
- Employee manual defining the penalties for misuse of privileged access and reporting of suspicious behavior

### PM-14: Testing, Training, and Monitoring

**Status:** In Place

**Implementation statement**

The City of Municipality conducts an annual tabletop exercise involving the data warehouse stakeholders (e.g. Data Governance Board, IT, Legal) to test the effectiveness of security controls and response procedures. The reviewing of the controls and procedures are reviewed annually to align with the overall risk management strategy and priorities for risk response.

**Sample evidence**

- Tabletop exercise execution audit record
- Information security program plan

---

## PS: Personnel Security

### PS-3: Personnel Screening

**Status:** In Place

**Implementation statement**

The City screens all individuals prior to authorizing access to the data warehouse based on their assigned role. All personnel requiring privileged access are subject to a background check conducted by the HR Department prior to their start date. Non-privileged users are screened via a standard criminal background check. All screening requirements are documented in the hiring process.

**Sample evidence**

- Job description template (e.g. privilege access roles)
- HR screening policy excerpt
- Sample of a completed screening form

### PS-4: Personnel Termination

**Status:** In Place

**Implementation statement**

The City of Municipality implements a formal procedure to terminate system access upon an individual's separation from the City. This procedure requires the immediate revoking of accounts, privileged access to the data warehouse, and physical access credentials on the employee's last day. Involuntary termination revocations are executed before the notification to the employee.

**Sample evidence**

- Offboarding documentation including an employee separation checklist
- Account disablement log sample
- Excerpt for the involuntary termination procedure

### PS-6: Access Agreements

**Status:** In Place

**Implementation statement**

The City of Municipality develops and documents access agreements for the data warehouse, including non-disclosure agreements (NDAs) and acceptable use policies. These agreements are reviewed and updated annually. The City also verifies that the individuals sign the appropriate agreements prior to system access. The individuals must also re-sign the agreements to maintain access annually or whenever the agreements are updated.

**Sample evidence**

- Access agreements
- Documentation of access agreement reviews

---

## PT: PII Processing and Transparency

### PT-2: Authority to Process Personally Identifiable Information

**Status:** In Place

**Implementation statement**

The City of Municipality determines and documents that the Municipal Code Section 4.5: Data Sharing and Aggregation is the organization-defined authority that permits the processing of Personally Identifiable Information (PII) of the data warehouse for data sharing across departments and reports. The data warehouse restricts the processing of PII to authorized purposes by anonymizing or masking data used for general analytics and restricting PII access to personnel approved by the respective data owner.

**Sample evidence**

- Excerpt of Municipal Code Section 4.5
- Data Warehouse Data Use Agreement
- Screenshot of masking/anonymization configuration file from the SQL server

### PT-3: Personally Identifiable Information Processing Purposes

**Status:** In Place

**Implementation statement**

The City of Municipality documents that personally identifiable information (PII) is processed solely for improving municipal service delivery and public safety analytics. The public data warehouse privacy notice describes these purposes. PII is restricted to authorized extract, transform, load (ETL) and reporting jobs. The City also monitors changes in PII processing via quarterly Data Governance Board audits to ensure all changes comply with City Data Privacy Ordinance.

**Sample evidence**

- Data warehouse public privacy notice
- ETL process documentation

### PT-7: Specific Categories of Personally Identifiable Information

**Status:** In Place

**Implementation statement**

The City of Municipality applies organization-defined processing conditions for High-Risk PII categories stored in the data warehouse. This includes Social Security numbers (SSNs), bank account numbers, and sensitive personnel records. The processing conditions, such as end-to-end encryption and data masking, ensure that the raw values for these types of data are never stored in the data warehouse.

**Sample evidence**

- Data Warehouse data classification policy
- Extract, Transform, Load (ETL) process for high-risk data

---

## RA: Risk Assessment

### RA-2: Security Categorization

**Status:** In Place

**Implementation statement**

The City of Municipality completed a formal security categorization of the data warehouse based on FIPS 199 and NIST 800-60. The categorization results indicate moderate risk for confidentiality and availability, as well as high risk for integrity. The authorization official, City Manager, formally reviewed and approved this security categorization, and the results are recorded in the System Security Plan (SSP).

**Sample evidence**

- Security categorization document (see 01-system-categorization)
- System Security Plan (SSP)
- Approval memo from the City Manager

### RA-3: Risk Assessment

**Status:** In Place

**Implementation statement**

The City of Municipality conducts a risk assessment that identifies data warehouse threats and vulnerabilities, determines the likelihood and magnitude of harm from unauthorized data modification, and evaluates adverse effects on individuals from PII processing. The City also integrates these results with the City-wide Risk Management Strategy, documents results in a formal Risk Assessment Report (RAR), reviews results annually, disseminates findings to the CISO, IT Director, and Data Governance Board, and updates the assessment annually or upon significant changes to the system architecture.

**Sample evidence**

- Risk assessment policy
- Risk register and mitigation plan

### RA-5(2): Vulnerability Monitoring and Scanning | Update Vulnerabilities to Be Scanned

**Status:** In Place

**Implementation statement**

The City of Municipality updates the system vulnerabilities to be scanned by the software used through the vulnerability management plan for the data warehouse on a daily basis. Upon the identification and public reporting of new vulnerabilities related to the data warehouse technology through the Known Exploited Vulnerabilities Catalog (KEV) by the Cybersecurity and Infrastructure Security Agency (CISA).

**Sample evidence**

- Vulnerability management plan
- Screenshot of the configuration of the vulnerability management software
- Sample KEV alert from CISA

### RA-7: Risk Response

**Status:** In Place

**Implementation statement**

The City of Municipality responds to findings from security and privacy assessments, monitoring, and audits in accordance with the Risk Tolerance Policy. High-risk findings must be mitigated within seven (7) calendar days, moderate-risk findings within thirty (30) work days, and low-risk findings within ninety (90) work days. Acceptance of risks must be formally approved by the City Manager and reviewed on a quarterly basis.

**Sample evidence**

- Excerpt of the Risk Tolerance Policy
- Sample log of remediation tracking
- Template for an acceptance of risk document

---

## SA: System and Services Acquisition

### SA-4: Acquisition Process

**Status:** In Place

**Implementation statement**

The City of Municipality includes the following in the data warehouse acquisition contract using standardized City procurement language: (a) Functional requirements for data encryption and integrity; (b) Strength of mechanism requirements for encryption (AES-256 and SHA-256); (c) Assurance requirements for SOC 2 Type II; (d) Specific NIST 800-53 controls; (e) Documentation requirements including software bill of materials (SBOMs) and architecture diagrams; (f) Requirements for protecting such documentation as Confidential/Trade Secret; (g) Descriptions of the City's hybrid-cloud operating environment; (h) Allocation of responsibilities between the City Data Owners and Vendors; and (i) Explicit acceptance criteria based on successful vulnerability scan results.

**Sample evidence**

- Data warehouse request for proposal (RFP) excerpt
- Master service agreements
- Acceptance sign-off

### SA-4(12): Acquisition Process | Data Ownership

**Status:** In Place

**Implementation statement**

The City of Municipality includes requirements for data ownership and usage in all acquisition contracts with service providers that process data in the data warehouse, explicitly stating that all City data remains the property of the City of Municipality. The contracts require that all City data be sanitized from the contractor's system and returned to the City with a certified, encrypted transfer within fifteen (15) business days following contract termination.

**Sample evidence**

- Vendor contract template
- Data decommissioning/return checklist
- Contract termination sample

### SA-8(14): Security and Privacy Engineering Principles | Least Privilege

**Status:** In Place

**Implementation statement**

The City of Municipality implements the security design principle of Least Privilege across all MDW system components, including the SQL Database Engine, Operating System (Windows Server), and ETL Service Accounts. User accounts are segregated into distinct roles, with permissions restricted to the minimum necessary to perform job functions. Service accounts are limited to INSERT and UPDATE functions in testing environments and READ-ONLY in production environments.

**Sample evidence**

- Data Warehouse Role-Based Access Control (RBAC) Matrix

### SA-8(20): Security and Privacy Engineering Principles | Secure Metadata Management

**Status:** In Place

**Implementation statement**

The City of Municipality implements the security design principle of secure metadata management in the data warehouse by classifying columns with personally identifiable information (PII) for financial data using metadata tags (e.g. PII_SSN, FIN_ACCOUNT). Additionally, protecting the integrity of metadata tags involves modifying access to the system owner and database administrator roles only.

**Sample evidence**

- Data Warehouse metadata dictionary
- Screenshot of the technical controls that restrict the UPDATE and DELETE functions

### SA-8(33): Security and Privacy Engineering Principles | Minimization

**Status:** In Place

**Implementation statement**

The City implements the privacy principle of Data Minimization using organization-defined processes in the data warehouse (data scrubbing at ingestion, data aggregation, and time-based deletion). This involves excluding, anonymizing, and archiving personally identifiable information PII.

**Sample evidence**

- Data scrubbing script or configuration

---

## SC: System and Communications Protection

### SC-5(3): Denial-of-service Protection | Detection and Monitoring

**Status:** In Place

**Implementation statement**

The City of Municipality utilizes the security information and event management (SIEM) system and perimeter firewall DDoS mitigation modules to monitor, detect, and analyze DDoS attacks. The City monitors the network latency/throughput, CPU and memory utilization, and database connection pool to prevent denial-of-service (DoS) attacks.

**Sample evidence**

- SIEM alert rule Configuration (DoS)
- Dashboard of performance monitoring
- Firewall mitigation module log

### SC-7: Boundary Protection

**Status:** In Place

**Implementation statement**

The City of Municipality: (a) Monitors and controls communications at the external and internal boundaries of the data warehouse; (b) Employs managed firewalls and an Intrusion Prevention System (IPS) to deny unauthorized traffic; and (c) Restricts the data warehouse to a private subnet that only accepts traffic from the City's authorized analyst jump-boxes and the specific departmental Oracle source servers.

**Sample evidence**

- Network topology diagram
- Firewall rule set export

### SC-13: Cryptographic Protection

**Status:** In Place

**Implementation statement**

The organization implements FIPS-validated cryptography to protect the confidentiality and integrity of High-Risk data within the data warehouse. This includes the use of AES-256 for data-at-rest encryption and TLS 1.3 for all data-in-transit between departmental sources and the warehouse.

**Sample evidence**

- Server encryption configuration
- FIPS compliance memo

### SC-43: Usage Restrictions

**Status:** In Place

**Implementation statement**

The City of Municipality establishes usage restrictions and implementation guidelines for the SQL Server Command Line Interface (sqlcmd) and Bulk Data Export/Import Utilities (BCP) for the data warehouse. The use of these components is restricted to scheduled maintenance windows and requires pre-authorization via an approved Change Control Request (CCR), with all sessions monitored and logged by the Privileged Access Management (PAM) system

**Sample evidence**

- Excerpt for the Data Warehouse Usage Restriction Policy
- Change Control Request (CCR) Log
- PAM System Configuration for commands like sqlcmd.exe or bcp.exe

---

## SI: System and Information Integrity

### SI-2(5): Flaw Remediation | Automatic Software and Firmware Updates

**Status:** In Place

**Implementation statement**

The City of Municipality automatically installs security-relevant software updates to the non-production system components of the data warehouse. This automation includes all critical and high-severity patches for Windows Server OS and installed security agents (Antivirus/EDR). Production servers receive the same patches after a mandatory 7-day testing period in the testing environment via the Configuration Management System.

**Sample evidence**

- Configuration Management System (CMS) Policy
- Automated Patch Log
- Patch Management Procedure

### SI-7: Software, Firmware, and Information Integrity

**Status:** In Place

**Implementation statement**

The City of Municipality employs integrity verification tools to detect unauthorized changes to the data warehouse software and database schema. There is a nightly cryptographic hashing of the critical reference tables. If an unauthorized integrity violation, the system is restored to a known-secured state from protected backups.

**Sample evidence**

- Integrity check script log
- File integrity monitoring alert log

### SI-11: Error Handling

**Status:** In Place

**Implementation statement**

The City of Municipality configures the data warehouse to generate error messages that provide only the necessary information for corrective actions (e.g., reference code) without revealing exploitable details such as source code, SQL queries, or file paths. The data warehouse displays detailed error messages only to organization-defined personnel or roles related to the IT Security Team and Data Warehouse System Administrators.

**Sample evidence**

- Application error handling standard for the Data Warehouse
- Excerpt for the web application configuration file
- SIEM log access control List (ACL)

---

## SR: Supply Chain Risk Management

### SR-3(1): Supply Chain Controls and Processes | Diverse Supply Base

**Status:** In Place

**Implementation statement**

The City of Municipality utilizes a diverse set of sources for the following system components and services supporting the data warehouse, including the database engine, hardware infrastructure, and network security services. The data warehouse is a Microsoft SQL Server database running on a Linux-based container platform, with hardware sourced from Dell Technologies, and network security services provided by a separate, unrelated Firewall/IDS vendor (Palo Alto).

**Sample evidence**

- CMDB snapshot

### SR-6: Supplier Assessments and Reviews

**Status:** In Place

**Implementation statement**

The City of Municipality assesses and reviews the supply chain-related risks associated with all suppliers or contractors providing critical data warehouse system components or managed services. This assessment is performed annually and includes a review of the supplier's SOC 2 Type II report and completion of the City's supply chain risk questionnaire focused on personally identifiable information (PII) handling and system integrity controls. Reviews are immediately conducted upon any major vulnerability disclosure related to the supplier's product line.

**Sample evidence**

- Supplier Risk Management Policy

---

[Back to the project overview](../README.md)
