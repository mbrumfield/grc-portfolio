04 – Risk Identification
========================

A control assessment answers <em>"what protections are in place?"</em> Risk
identification asks the harder follow-up: <em>"where are they missing, manual,
or fragile, and what could go wrong as a result?"</em> This step turns gaps in
the assessment into documented risks, each with a rating, a decision, and a plan
to reduce it.

Assignment
----------

Review the current assessment of the municipal data warehouse, identify
**gaps**, and document each as a risk. Every risk needed a mitigation plan.

I identified **four risks**, one more than the three the assignment required,
because each one pointed to a distinct weakness I thought worth documenting.

Why risk identification matters
-------------------------------

* <strong>It converts findings into decisions.</strong> A gap on a checklist is
  a finding. A risk with a likelihood, impact, owner, and treatment decision is
  something leadership can act on and fund.
* <strong>It prioritizes limited resources.</strong> Rating each risk shows
  which gaps need attention first and which can wait.
* <strong>It makes treatment measurable.</strong> Estimating the residual risk
  after mitigation lets the organization judge whether a plan is worth its cost.
* <strong>It supports the case for operationalization.</strong> The mitigations
  here, such as an HRIS-to-warehouse access workflow and an automated discovery
  tool, are the concrete investments the project presentation asks leadership to
  approve.

Approach
--------

For each risk, I documented:

1. **The control** it relates to in NIST SP 800-53 Rev 5.
2. **A risk statement** in "if... then..." form, naming the cause and the
   consequence.
3. **Possible outcomes** if the risk occurs.
4. **Ratings** for likelihood, impact, and the complexity and effort of fixing
   it.
5. **A risk decision** (all four are *Mitigate*) and the **estimated residual
   risk** once the plan is complete.
6. **A mitigation plan** with specific, testable actions.

Risks identified
----------------

| \# | Risk                                                                               | Control | Likelihood | Impact | Residual |
| -- | ---------------------------------------------------------------------------------- | ------- | ---------- | ------ | -------- |
| 1  | Data mining re-identifies residents or exposes non-public information              | AC-23   | Possible   | Severe | 20%      |
| 2  | Reliance on a single source of security information leaves new exploits undetected | SI-22   | Likely     | Major  | 20%      |
| 3  | Terminated employees and contractors retain access to city data                    | AC-2(1) | Likely     | Major  | 20%      |
| 4  | Incomplete component inventory enables shadow IT and unpatched systems             | CM-8    | Possible   | Major  | 10%      |

Files
-----

| File                 | Description                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------- |
| [risks.md](risks.md) | The full risk register: risk statements, outcomes, ratings, decisions, and mitigation plans |

Related work
------------

* The [system categorization](../01-system-categorization/) established
  integrity as the highest-impact objective, which is why account misuse and
  unauthorized change rate so highly here.
* The [policies](../02-policies/) and [control responses](../03-controls/) show
  the protections these risks build on.

<em>Fictional scenario for demonstration purposes.</em>

[Back to the project overview](../README.md)
