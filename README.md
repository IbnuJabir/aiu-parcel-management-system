# AIU Parcel Management System

Secure digital parcel tracking system for **Albukhary International University (AIU)**.
This repository accompanies a **Requirements Engineering** assignment and demonstrates requirement management and **traceability** using GitHub Issues, labels, and a Requirements Traceability Matrix (RTM).

## Problem
AIU's parcel room relies on a manual paper logbook. It creates queues at peak times and exposes student PII (names, phone numbers, tracking details) to anyone reading the book. This project specifies a secure, digital alternative.

## Objectives
1. Engineer a secure digital parcel tracking system that removes public paper logbooks and protects student data privacy.
2. Improve parcel-room operational efficiency through automated data entry and notifications.
3. Apply ethical requirements-engineering practices (informed consent, transparency, fairness).

## Scope
A web-based admin dashboard for parcel-room staff to log packages, plus automated email/SMS notifications to students. Out of scope: physical hostel delivery and external courier logistics integration.

## Requirements & Traceability
- **10 Functional** and **8 Non-functional** requirements are tracked as [GitHub Issues](https://github.com/IbnuJabir/aiu-parcel-management-system/issues).
- Each issue carries `type:*`, `priority:*` (MoSCoW), and `status:*` labels — see [Labels](https://github.com/IbnuJabir/aiu-parcel-management-system/labels).
- The full matrix lives in **[RTM.md](./RTM.md)**; the detailed spec is in **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

### Requirement index
| Req ID | Requirement | Priority | Issue |
|--------|-------------|----------|-------|
| FR-01 | Staff secure authentication & login | Must | [#1](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/1) |
| FR-02 | Log incoming parcel record | Must | [#2](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/2) |
| FR-03 | Barcode / QR rapid parcel entry | Should | [#3](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/3) |
| FR-04 | Automated email notification on arrival | Must | [#4](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/4) |
| FR-05 | Opt-in SMS notification | Could | [#5](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/5) |
| FR-06 | Parcel status lifecycle tracking | Must | [#6](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/6) |
| FR-07 | Record parcel collection with recipient verification | Must | [#7](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/7) |
| FR-08 | Search & filter parcel inventory dashboard | Should | [#8](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/8) |
| FR-09 | Informed-consent capture for opt-in PII | Must | [#9](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/9) |
| FR-10 | Secure student parcel-status lookup | Should | [#10](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/10) |
| NFR-01 | Security: encrypt PII in transit and at rest | Must | [#11](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/11) |
| NFR-02 | Privacy: no public PII exposure & role-based access | Must | [#12](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/12) |
| NFR-03 | Performance: fast logging and dashboard load | Should | [#13](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/13) |
| NFR-04 | Usability: low staff training overhead | Should | [#14](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/14) |
| NFR-05 | Reliability & availability during operating hours | Should | [#15](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/15) |
| NFR-06 | Scalability for peak parcel volume | Could | [#16](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/16) |
| NFR-07 | Auditability: chain-of-custody log | Should | [#17](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/17) |
| NFR-08 | Compliance with data-protection & consent principles | Must | [#18](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/18) |

## Requirement Management Workflow
Requirements are managed with a multi-tool agile approach:
- **GitHub Issues** — record each requirement with priority/status metadata labels.
- **MoSCoW prioritization** — Must (9), Should (7), Could (2), Won't (0) items across the backlog.
- **Kanban workflow** — Proposed → Approved → In Progress → Implemented.
- **Version control** — requirement documents are versioned via this repository's Git history.

## Ethical Practices
Privacy by design (no public PII exposure), informed consent for any opt-in data (e.g. SMS phone numbers default to opt-in only), transparency with participants, and data minimisation. See requirements FR-09, NFR-02, and NFR-08.

## Stakeholders
- **Students (receivers)** — timely notifications, secure pickup.
- **Parcel room staff (administrators)** — fast entry tools, organized inventory.
- **University security / management (secondary)** — secure chain of custody, reduced loss.
