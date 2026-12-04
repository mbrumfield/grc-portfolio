Municipal Data Warehouse: GRC Program Package
=============================================

A governance, risk, and compliance package for a **fictional** municipal data
warehouse, built using NIST SP 800-53 Rev 5, NIST SP 800-60, and FIPS 199.

Summary
-------

This capstone delivers a cybersecurity Governance, Risk, and Compliance (GRC)
package for a fictional municipal data warehouse operated by the city's
Information Technology (IT) Department under a Data Governance Board. The
warehouse centralizes departmental datasets to break down silos and support
data-driven decisions. I authored four security policies, categorized the system
under FIPS 199 and NIST SP 800-60, mapped controls to NIST SP 800-53 Rev 5,
assessed risk in Compyl, and presented remediation recommendations to an
executive audience.

Scope
-----

* <strong>System:</strong> Municipal data warehouse (fictional)
* <strong>Categorization:</strong> High per FIPS 199 and determined by the High
  Water Mark principle.
  * Confidentiality = Moderate
  * Integrity = High
  * Availability = Moderate
* <strong>Frameworks:</strong> NIST SP 800-53 Rev 5, NIST SP 800-60, FIPS 199
* <strong>Tools:</strong> Compyl (risk assessment)

Contents
--------

| Area                                               | What's inside                                                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [System categorization](01-system-categorization/) | Information types, impact levels, rationale                                                 |
| [Policies](02-policies/)                           | Security Awareness and Training, Asset Management, Data Classification, Business Continuity |
| [Control Assessment](03-controls/)                    | Simulated assessment of 65 NIST SP 800-53 Rev 5 controls, with responses and sample evidence                                                    |
| [Risk assessment](04-risk/)                        | Risk register, summary, treatment                                                           |
| [Presentation](05-presentation/)                   | Executive overview and the case for operationalization                                      |

Key Takeaways
-------------

* The data warehouse is a high-integrity system that will support the city with
  making data-driven decisions.
* Top risk: Accounts of terminated employees remain active in the warehouse,
  allowing unauthorized access to, or alteration of, high-integrity data.
  (Likelihood: Possible / Impact: Major / Complexity: Medium / Effort: Medium)
  * Recommended control: AC-2(1) Automated System Account Management.
* Operationalizing this system requires:
  * Procuring a solution to automate and link the human resources information
    system (HRIS) to the data warehouse access.
  * Procure an automated discovery tool for an accurate system component
    inventory.

What I'd Do Differently
-----------------------

In hindsight, I would define the municipal data warehouse’s architecture and
data flows upfront. For example, I would establish departmental extract,
transform, and load (ETL) processes to on-premises SQL Server and business
intelligence (BI) reporting. Doing this early would streamline NIST SP 800-53
control scoping and help identify technical evidence.

Disclaimer
----------

This is a fictional scenario created for demonstration purposes. No real
organization or data is represented.

Original working files:
[MBrumfield\_GRCPortfolio](https://drive.google.com/drive/folders/1STDGvDlV4-0JtTshAB9LhS_IFMJn0QLy?usp=sharing)
