# 05 – Presentation: Security Posture Briefing

The final deliverable brings the project together: an executive-level briefing that explains the system's categorization, the controls in place, the risks that remain, and the policy guidelines, then makes the case for whether the system is ready to operate or needs further investment first.

## Assignment

Present the organization and system to the class, explaining:

1. The **categorization**
2. The **controls in place**
3. The **risks** that remain
4. The **policy guidelines**

Then use those four elements to make the case for **operationalizing the system**, or for **more investment in cybersecurity before operation**.

## Audience

I presented this briefing in the Cyversity Fundamentals of GRC course to the class, the instructor, and guest cybersecurity professionals. The framing was an executive audience: the City's leadership and Data Governance Board, who must decide whether the municipal data warehouse is ready to go live.

## The case in brief

The warehouse is categorized **High** because its **integrity** matters most: city leaders rely on its data for budgeting, public safety planning, and community services. The briefing recommends moving toward operation while funding the specific investments that close the gaps identified in the risk assessment:

- An automated workflow linking the HR information system to data warehouse access groups, so terminated users lose access promptly (AC-2(1))
- An automated discovery tool and monthly inventory reconciliation, to prevent shadow IT (CM-8)
- A secondary threat intelligence source and out-of-band alerting, to avoid relying on a single source of security information (SI-22)
- Mandatory privacy and re-identification training and an annual algorithm audit, to reduce data mining risk (AC-23)

## Briefing outline

| Section | What it covers | Where to find the detail |
| ------- | -------------- | ------------------------ |
| Introduction | The City, the data warehouse, and the purpose of the briefing | [Project overview](../README.md) |
| System overview and categorization | System description, information types, and C/I/A impact levels under FIPS 199 and NIST SP 800-60 | [01-system-categorization](../01-system-categorization/) |
| Policies | Security awareness and training, asset management, data classification, and business continuity | [02-policies](../02-policies/) |
| NIST SP 800-53 Rev 5 controls | How selected controls are implemented, with sample evidence | [03-controls](../03-controls/) |
| Risks | The four identified risks, their ratings, and mitigation plans | [04-risk](../04-risk/) |
| Case for operationalization | The recommended investments and the reasoning behind them | This page |
| Conclusion | Summary of the posture and the decision requested | This page |

## Files

| File | Description |
| ---- | ----------- |
| [municipal-data-warehouse-security-posture-briefing.pdf](municipal-data-warehouse-security-posture-briefing.pdf) | The presentation slides (PDF) |

## What this deliverable demonstrates

- **Executive communication:** translating technical findings into a decision for leadership
- **Connecting the pieces:** showing how categorization drives controls, policies, and risk treatment
- **Risk-based recommendations:** supporting an investment request with rated risks and concrete mitigations
- **Presenting to practitioners:** answering questions from working cybersecurity professionals

*Fictional scenario for demonstration purposes.*

[Back to the project overview](../README.md)
