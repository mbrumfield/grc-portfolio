01 – System Categorization
==========================

Security categorization is the first step in the NIST Risk Management Framework
(RMF). Before any controls are selected, policies are written, or risks are
assessed, an organization has to answer one question: <em>how much would it
matter if this system's information were disclosed, altered, or
unavailable?</em> The answer sets the baseline for everything that follows.

Assignment
----------

For a company of my choosing (real, fictional, or pop culture), I was asked to:

1. Use NIST SP 800-60 to identify a general categorization of the organization
   and its information types.
2. Use FIPS 199 to write the categorization justification, rating
   Confidentiality, Integrity, and Availability and explaining each rating.

I chose a fictional municipal government, the City of Municipality, and
categorized its centralized municipal data warehouse.

Why categorization matters
--------------------------

* <strong>It drives control selection.</strong> The overall impact level
  determines which NIST SP 800-53 control baseline (Low, Moderate, or High)
  applies. An inaccurate categorization means controls that are either too weak
  to protect the system or too costly for what it needs.
* <strong>It forces a business-focused view.</strong> Each rating has to be
  justified by real consequences, such as misallocated budgets or disrupted
  emergency response, not by technical assumptions.
* <strong>It sets priorities.</strong> The high-water mark principle ensures
  that the most sensitive security objective governs the system's overall
  protection.
* <strong>It creates a shared reference.</strong> Every later artifact in this
  repo (policies, control mapping, risk assessment, and presentation) traces
  back to this categorizatio

Full categorization justification
[here](01-system-categorization/system-categorization.md).
