# System Categorization: Municipal Data Warehouse

*Fictional scenario for demonstration purposes. Categorization follows
[FIPS 199](https://doi.org/10.6028/NIST.FIPS.199) and
[NIST SP 800-60](https://doi.org/10.6028/NIST.SP.800-60v1r1).*

## Organization and System Identification

- **Organization:** City of Municipality (local government agency, fictional)
- **System:** Centralized municipal data warehouse
- **Management and oversight:** Managed by the IT Department; overseen by the
  Data Governance Board
- **Platform:** Microsoft SQL Server, updated on a schedule from the city's
  Oracle production systems to reduce traffic to the production environment

**Purpose:** Provide a central location for city departments to share
datasets, break down silos, support informed decision-making, and maintain a
central repository of municipal data.

### Information Handled

The warehouse contains data from multiple city departments:

- Financial records
- Human resources data
- Public works information
- Public safety data
- Planning and zoning records
- Community service data

Some data is publicly available under the city's open data policy. Restricted
datasets containing personally identifiable information (PII) or sensitive
personnel records are protected.

## Security Categorization

**SC (municipal data warehouse) = {(confidentiality, Moderate), (integrity,
High), (availability, Moderate)}**

| Security Objective | Impact   | Summary Justification                                                                                  |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------ |
| Confidentiality    | Moderate | Most data is open, but PII, personnel records, and public safety data require protection.              |
| Integrity          | **High** | City leaders rely on accurate data for budgeting, public safety planning, and community services.      |
| Availability       | Moderate | Not a real-time operational system; core city functions continue through departmental systems.         |

**Overall system categorization: High**, determined by the high-water mark
principle.

## Rationale

### Confidentiality: Moderate

Most datasets are publicly available under the city's open data policy, while
specific information requires protection, including personnel files, law
enforcement records, and PII. Unauthorized disclosure could cause a serious
adverse effect on individuals and public trust, but not a catastrophic failure
of city operations.

### Integrity: High

The accuracy and trustworthiness of the data are vital because city leaders
rely on the warehouse for budgeting, public safety planning, and community
services. Unauthorized modification could cause severe or catastrophic adverse
effects, such as misallocation of funds or compromised emergency response.

### Availability: Moderate

The warehouse is not the primary source of operational data. Its unavailability
would delay cross-departmental collaboration, reporting, dashboards, and
analytics, causing a serious adverse effect on efficiency and transparency.
Core city functions could continue through departmental systems.

## Information Types

| Area                             | Data                                                          |
| -------------------------------- | ------------------------------------------------------------- |
| Administrative and financial     | Budgeting, payroll, procurement, fiscal management            |
| Human resources                  | Employee information, training records, staffing allocation (may contain PII) |
| Public safety and emergency      | Incident reports, call logs, community safety statistics      |
| Infrastructure and planning      | Zoning, permits, inspections, utilities, public works         |
| Community and social services    | Housing, health programs, community development              |
| Technology and operational       | IT system logs, metadata, governance records                  |

## Conclusion

The categorization highlights the importance of maintaining accurate and
trustworthy municipal data while balancing open data initiatives against the
need for appropriate safeguards for sensitive information.

## References

- National Institute of Standards and Technology. (2004). *Standards for
  security categorization of federal information and information systems*
  (FIPS PUB 199). U.S. Department of Commerce.
  https://doi.org/10.6028/NIST.FIPS.199
- National Institute of Standards and Technology. (2008). *Guide for mapping
  types of information and information systems to security categories*
  (NIST SP 800-60, Vol. I, Rev. 1). U.S. Department of Commerce.
  https://doi.org/10.6028/NIST.SP.800-60v1r1
- National Institute of Standards and Technology. (2008). *Guide for mapping
  types of information and information systems to security categories:
  Appendices* (NIST SP 800-60, Vol. II, Rev. 1). U.S. Department of Commerce.
  https://doi.org/10.6028/NIST.SP.800-60v2r1