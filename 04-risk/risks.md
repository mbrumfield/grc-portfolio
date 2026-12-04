# Risk Register: City of Municipality Data Warehouse

*Fictional scenario for demonstration purposes.*

This register documents the risks identified for the municipal data warehouse. Each risk is tied to a NIST SP 800-53 Rev 5 control and has a treatment decision, an estimate of the risk remaining after mitigation, and a mitigation plan.

## Summary

| # | Risk | Control | Likelihood | Impact | Complexity | Effort | Decision | Residual risk |
| - | ---- | ------- | ---------- | ------ | ---------- | ------ | -------- | ------------- |
| 1 | [Unauthorized data mining](#1-ac-23--unauthorized-data-mining) | AC-23 | Possible | Severe | High | High | Mitigate | 20% |
| 2 | [Single source of security information](#2-si-22--information-diversity) | SI-22 | Likely | Major | Medium | Medium | Mitigate | 20% |
| 3 | [Manual account management](#3-ac-21--account-management--automated-system-account-management) | AC-2(1) | Likely | Major | Medium | Medium | Mitigate | 20% |
| 4 | [Incomplete system component inventory](#4-cm-8--system-component-inventory) | CM-8 | Possible | Major | Medium | Medium | Mitigate | 10% |

**Complexity** and **Effort** describe how difficult and how resource-intensive the mitigation is. **Residual risk** is the estimated risk remaining after the mitigation plan is carried out.

## Prioritization

- **Risks 2 and 3** carry the highest likelihood (Likely) with Major impact, and their mitigations are Medium in complexity and effort, so they are the best candidates to address first.
- **Risk 1** has the highest impact (Severe), but its mitigation is High in both complexity and effort. It is worth starting early because its training and audit components take time to establish.
- **Risk 4** has the lowest remaining risk after mitigation (10%) and builds directly on the inventory practices already described in the Asset Management policy.

---

## 1. AC-23 – Unauthorized Data Mining

**Risk statement:** If a data scientist conducts data mining on the City of Municipality's data warehouse, then the algorithm may successfully identify an individual or non-public information, creating a threat to the confidentiality of residents.

**Possible outcomes**

1. Linking individuals through data fields
2. Threat of exposing PII
3. Legal and regulatory fines

| Likelihood | Impact | Complexity | Effort | Decision | Residual risk |
| ---------- | ------ | ---------- | ------ | -------- | ------------- |
| Possible | Severe | High | High | Mitigate | 20% |

**Mitigation plan**

1. Develop and deliver mandatory training for all roles related to data science or data analysis, covering privacy risks, re-identification methods, and policy compliance.
2. Conduct an annual audit of at least the three most frequently used algorithms within the data warehouse environment to ensure anonymity and minimal risk to privacy.

---

## 2. SI-22 – Information Diversity

**Risk statement:** If the City's data warehouse relies on a single source for security information, then exploits not yet recognized by that vendor will increase the risk of system compromise.

**Possible outcomes**

1. Attackers use unrecognized exploits to compromise the system and corrupt data

| Likelihood | Impact | Complexity | Effort | Decision | Residual risk |
| ---------- | ------ | ---------- | ------ | -------- | ------------- |
| Likely | Major | Medium | Medium | Mitigate | 20% |

**Mitigation plan**

1. Use a secondary threat intelligence source for the City's security information and event management (SIEM) system.
2. Establish out-of-band alerts to the security operations center (SOC) in case the City's email system is compromised or unavailable.

---

## 3. AC-2(1) – Account Management | Automated System Account Management

**Risk statement:** If there is no automated account management process, then terminated employees or contractors are more likely to retain access to the City's system and municipal data after their legal authorization has ended.

**Possible outcomes**

1. Insider threats
2. Privilege creep
3. Compliance and audit failures

| Likelihood | Impact | Complexity | Effort | Decision | Residual risk |
| ---------- | ------ | ---------- | ------ | -------- | ------------- |
| Likely | Major | Medium | Medium | Mitigate | 20% |

**Mitigation plan**

1. Use the human resources information system (HRIS) as the authoritative source for all user status changes, including hires, transfers, and terminations.
2. Implement an automated workflow, using a software tool, to sync HRIS termination events with the data warehouse access groups.
3. Test and validate the workflow's effectiveness and accuracy in a non-production environment using test accounts, including confirming that non-terminated users do not lose access.
4. Add the process to the City's standard operating procedures, review it quarterly, and update it as needed.

---

## 4. CM-8 – System Component Inventory

**Risk statement:** If the City of Municipality fails to maintain a comprehensive inventory of the data warehouse components, then shadow IT becomes more likely, and attackers could exploit unpatched vulnerabilities to compromise the system.

**Possible outcomes**

1. Shadow IT
2. Successful use of exploits

| Likelihood | Impact | Complexity | Effort | Decision | Residual risk |
| ---------- | ------ | ---------- | ------ | -------- | ------------- |
| Possible | Major | Medium | Medium | Mitigate | 10% |

**Mitigation plan**

1. Update the Configuration Management Database (CMDB) inventory every month.
2. Implement an automated network discovery scanner to identify active IP and MAC addresses communicating on the network. Any address not found in the CMDB is treated as a rogue asset, logged in a service desk ticket, and reviewed.
3. Enforce network access control (NAC) so that only devices in the inventory can communicate with the data warehouse.

---

[Back to the risk identification overview](README.md) | [Back to the project overview](../README.md)
