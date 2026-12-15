![ERP Audit Lab](assets/cyber-3d.svg)

![Status](https://img.shields.io/badge/Status-Engagement_planning-21b883?style=for-the-badge) ![Scope](https://img.shields.io/badge/Scope-ITGC%20%7C%20ITAC-173d32?style=for-the-badge)

[Company profile](docs/01-engagement/company-profile.md) · [Engagement letter](docs/01-engagement/engagement-letter.md) · [Evidence plan](docs/01-engagement/scope-and-evidence.md)

# ERP Audit Lab — ITGC, ITAC & Data Analytics

An independent academic simulation of an IT audit engagement for Atlas Distribution SARL, a fictional Moroccan distribution company using Odoo Community and PostgreSQL.

## Objectives
- Assess logical access, change management and IT operations (ITGC).
- Assess purchase-to-pay application controls (ITAC), including segregation of duties and three-way matching.
- Use read-only SQL and Python to identify control exceptions.
- Document evidence, business risks, recommendations and remediation retests.

## Project status
Phase 1: engagement planning. No controls have been tested and no findings are claimed yet.

## Repository layout
| Path | Purpose |
|---|---|
| docs/01-engagement/ | Company profile, engagement letter and scope |
| docs/02-risk-assessment/ | Risk and control matrix |
| docs/03-itgc/ | General control working papers |
| docs/04-itac/ | Application control working papers |
| scripts/ | Audit analytics |
| data/ | Synthetic datasets |
| evidence/ | Sanitized evidence |
| reports/ | Findings and remediation reports |
| tests/ | Analytics validation |

## Roadmap
1. Define engagement and criteria.
2. Deploy an isolated Odoo laboratory and generate synthetic transactions.
3. Map processes and risks.
4. Test ITGC and ITAC design and operation.
5. Automate exception detection and validate results.
6. Report findings and retest remediation.

## References
COBIT 2019 and ISO/IEC 27002:2022 inform the selected criteria; neither certification nor comprehensive compliance is claimed.

## Ethics and limitations
Use only authorized local systems and fictional data. Do not publish credentials, personal data or raw database dumps. This is not a Deloitte engagement or an official assurance opinion.

Author: Ahmed BAKHADDOUR
