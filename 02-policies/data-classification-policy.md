# City of Municipality Data Classification Policy

*Fictional scenario for demonstration purposes.*

| | |
| --- | --- |
| **Version** | 1.0 |
| **Effective Date** | [Insert date] |
| **Policy Owner** | Data Governance Board, Information Technology Department |
| **Review Cycle** | Annually or upon significant changes |

## Introduction and Purpose

The City of Municipality is committed to protecting the confidentiality, integrity, and availability of its information assets. This policy establishes a consistent framework for classifying municipal data to determine the appropriate security controls required for its storage, transmission, and disposal.

The purpose of this policy is to:

- Define the City's data classification levels based on the potential impact of an unauthorized disclosure, modification, or loss of availability.
- Ensure compliance with applicable laws, regulations, and the City's internal open data policy.
- Prescribe minimum security requirements for handling data at each classification level.

## Scope

This policy applies to all City of Municipality employees, contractors, consultants, and any external parties who access, process, transmit, or store City data, irrespective of the storage location or the system used.

This policy specifically governs the municipal data warehouse and all source production systems that feed data into it, including, but not limited to, financial, human resources, public safety, and planning data.

## Data Classification Levels

The City of Municipality adopts a three-tier risk classification model, in alignment with the FIPS 199 / NIST SP 800-60 methodology used for the system categorization, which resulted in a High-Risk designation for the data warehouse. The classification levels below are defined by the potential adverse effect on City operations, public trust, and individuals.

| Classification | Definition | Examples of City Data |
| -------------- | ---------- | --------------------- |
| **High Risk** | Data whose unauthorized disclosure, modification, or destruction would cause a severe or catastrophic adverse effect on City operations, individuals, or public trust. This typically aligns with data classified as High for Integrity and/or High or Moderate for Confidentiality or Availability. | Personally Identifiable Information (PII), sensitive personnel records (e.g., medical, disciplinary), classified/law enforcement records, critical budgeting and financial transactions, emergency response plans |
| **Moderate Risk** | Data whose unauthorized disclosure, modification, or destruction would cause a serious adverse effect on City operations, individuals, or public trust. This typically aligns with data classified as Moderate for all three security objectives (Confidentiality, Integrity, and Availability). | Non-public City contracts, internal planning and zoning records before public release, non-critical City financial data, non-public Human Resources records (e.g., training records) |
| **Low Risk** | Data that is intended for public disclosure, or whose unauthorized disclosure, modification, or destruction would have no or limited adverse impact on the City's mission, safety, finances, or reputation. | Publicly available open datasets, general City directories, non-sensitive public works information, public safety statistics for open data |

## Responsibilities

| Role | Responsibility |
| ---- | -------------- |
| Data Governance Board | Oversight and final determination of data classification; reviews this policy annually. |
| System/Data Owners | Correctly classify the data within their purview according to this policy, and ensure appropriate security controls are in place. |
| IT Department | Implement the technical security controls required to protect the data warehouse and other systems according to the determined classification level. |
| All City Personnel | Handle all City data in accordance with its assigned classification level, and report any suspected security incidents or unauthorized access. |

## Data Handling Requirements (Minimum Security Standards)

The security requirements for any system, including the data warehouse, must be based on the highest risk level of the data it stores (High Water Mark principle). Given the data warehouse's High-Risk designation, the following minimum requirements apply to the system and the data it contains:

| Requirement | High Risk Data | Moderate Risk Data | Low Risk Data |
| ----------- | -------------- | ------------------ | ------------- |
| **Access Control** | Strict need-to-know basis. Mandatory two-factor authentication (2FA) for remote access and elevated privileges. | Limited to authorized City personnel and specific departments. | Accessible by all City personnel; publicly available data may be accessible to the public. |
| **Encryption** | Mandatory full disk encryption at rest (for endpoints) and strong encryption during transmission. | Mandatory encryption during transmission. Recommended encryption at rest. | Encryption recommended for endpoints but not mandatory for transmission of publicly available data. |
| **Storage and Disposal** | Stored only on approved, secured systems (e.g., the Data Warehouse) with strict logging and monitoring. Disposal must follow secure media sanitization standards. | Stored on approved systems. Disposal must follow secure media sanitization standards. | Stored on City systems. Disposal via standard methods is acceptable. |
| **Auditing and Monitoring** | Mandatory logging and regular, prioritized review of access and activity. | Logging and periodic review of access and activity. | Standard system logging and monitoring. |
| **Data Sharing/Transfer** | Requires formal written approval by the Data Governance Board and a Data Use Agreement (DUA) for external transfer. Files must be sent using password protection, a secure file-sharing platform, or a secure web portal. | Requires departmental approval and a DUA for external transfer. | Permitted under the City's Open Data Policy and standard City procedures. |
