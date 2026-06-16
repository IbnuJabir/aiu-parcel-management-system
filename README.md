# AIU Parcel Management System

Secure digital parcel tracking system for **Albukhary International University (AIU)**.
This repository accompanies a **Requirements Engineering** assignment and demonstrates requirement management and **traceability** using GitHub Issues, labels, and a Requirements Traceability Matrix (RTM).

## Problem
AIU's parcel room relies on a manual paper logbook, creating queues at peak times and exposing student PII (names, phone numbers, tracking details) to anyone reading it. This project specifies a secure, digital alternative.

## Objectives
1. Engineer a secure digital parcel tracking system that removes public paper logbooks and protects student data privacy.
2. Improve parcel-room operational efficiency through automated data entry and notifications.
3. Apply ethical requirements-engineering practices (informed consent, transparency, fairness).

## Scope
A web-based admin dashboard for parcel-room staff to log packages, plus automated email/SMS notifications to students. Out of scope: physical hostel delivery and external courier logistics integration.

## Requirements & Traceability
The system has **5 functional** and **3 non-functional** requirements, each tracked as a [GitHub Issue](https://github.com/IbnuJabir/aiu-parcel-management-system/issues) with `type:*`, `priority:*` (MoSCoW) and `status:*` labels. The full matrix is in **[RTM.md](./RTM.md)**; the detailed spec is in **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

| Req ID | Requirement | Priority | Issue |
|--------|-------------|----------|-------|
| FR-01 | The system shall allow parcel room staff to securely log in via a dedicated portal. | Must Have | [#19](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/19) |
| FR-02 | The system shall enable staff to log incoming parcels by scanning or inputting the courier tracking number. | Should Have | [#20](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/20) |
| FR-03 | The system shall automatically send a pickup notification to the student's registered AIU email or phone number. | Must Have | [#21](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/21) |
| FR-04 | The system shall allow staff to update the parcel status from "Stored" to "Collected" upon verifying the student's ID. | — | [#22](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/22) |
| FR-05 | The system shall maintain an encrypted, searchable digital archive of all collected parcels. | — | [#23](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/23) |
| NFR-01 | The system shall mask or encrypt student contact details from the main dashboard to ensure data privacy (Security). | Must Have | [#24](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/24) |
| NFR-02 | The system must be capable of processing and sending bulk automated notifications during peak delivery hours without lagging (Performance). | — | [#25](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/25) |
| NFR-03 | The user interface for the administrative dashboard must be highly intuitive, requiring less than 30 minutes of training for new staff (Usability). | Could Have | [#26](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/26) |

## Requirement Management Workflow
- **GitHub Issues** — record each requirement with priority/status metadata labels.
- **MoSCoW prioritization** — see §3.3 in [RTM.md](./RTM.md).
- **Kanban workflow** — Proposed → Approved → In Progress → Implemented.
- **Version control** — requirement documents are versioned via this repository's Git history.

## Stakeholders
- **Students (receivers)** — timely notifications, secure pickup.
- **Parcel room staff (administrators)** — fast entry tools, organized inventory.
- **University security / management (secondary)** — secure chain of custody, reduced loss.
