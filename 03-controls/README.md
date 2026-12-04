# 03 – Control Assessment

Categorizing a system and writing policies says what *should* protect it. A control assessment checks what *does*. In this step I simulated the work of a risk assessor or auditor: for the municipal data warehouse, I identified the controls in place, described how each one is implemented, and listed the evidence that would prove it.

## Assignment

Simulate a risk assessment or audit of the system in **Compyl**, a GRC platform. Choose **65 controls** from the NIST SP 800-53 Rev 5 catalog and, for each:

1. Identify the control as in place and write a **response** describing the implementation.
2. Provide **sample evidence** that an auditor could use to verify it.

## Why this matters

- **It is how compliance is demonstrated.** A control is only credible if there is evidence it works. Auditors and assessors ask "show me," and a good response anticipates that.
- **It tests whether policies became practice.** Policies state intent. A control response ties that intent to named roles, tools, thresholds, and frequencies that can be checked.
- **It surfaces gaps.** Working through controls one at a time is how weaknesses are found. The gaps from this exercise feed the [risk register](../04-risk/).
- **It mirrors real work.** The same pattern of control, response, and evidence shows up in audit readiness, authorization packages, and customer security reviews.

## Approach

- **Tied each response to the system.** Responses reference the actual environment: SQL Server, ETL jobs from Oracle source systems, a CMDB, a SIEM, a privileged access management (PAM) solution, and named City roles.
- **Defined organization-defined parameters.** Where a control leaves values open, the response commits to a specific one, such as three invalid logon attempts in 30 minutes for AC-7.
- **Aligned with the policies.** Responses build on the [policies](../02-policies/) and the High baseline selected in PL-10.
- **Chose realistic evidence.** Each item is an artifact an auditor would request: a configuration screenshot, log excerpt, signed approval, or policy extract.

## Coverage

65 controls across 20 NIST SP 800-53 Rev 5 families, including Access Control, Audit and Accountability, Contingency Planning, Incident Response, Personnel Security, Risk Assessment, System and Communications Protection, and Supply Chain Risk Management. The full breakdown by family is in the assessment file.

## How to read an entry

Each control follows the same format:

| Element | Meaning |
| ------- | ------- |
| **Control ID and title** | The NIST SP 800-53 Rev 5 control being assessed |
| **Status** | The assessed state of the control (all are marked *In Place*) |
| **Implementation statement** | How the City meets the control in this environment |
| **Sample evidence** | The artifacts an auditor would request to verify it |

*Evidence is listed by name to show what would be collected. The artifacts themselves are not included in this repository.*

## Files

| File | Description |
| ---- | ----------- |
| [control-assessment.md](control-assessment.md) | All 65 controls with implementation statements and sample evidence |

## Related work

- [01-system-categorization](../01-system-categorization/): the High categorization that determines the baseline
- [02-policies](../02-policies/): the policies these controls operationalize
- [04-risk](../04-risk/): risks identified from gaps in the assessment

*Fictional scenario for demonstration purposes.*

[Back to the project overview](../README.md)
