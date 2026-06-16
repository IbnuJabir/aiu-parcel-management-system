# Requirements Traceability Matrix (RTM)

Project: **AIU Parcel Management System** | Repository: [IbnuJabir/aiu-parcel-management-system](https://github.com/IbnuJabir/aiu-parcel-management-system)

Each requirement below is recorded as a GitHub Issue and labelled with `type:*`, `priority:*` (MoSCoW) and `status:*`. Priorities reproduce the source document's MoSCoW table (§3.3); requirements not listed in that table are shown as “—”.

## Functional Requirements (FRs)

| Req ID | Requirement | MoSCoW Priority | Issue | Status |
|--------|-------------|-----------------|-------|--------|
| FR-01 | The system shall allow parcel room staff to securely log in via a dedicated portal. | Must Have | [#19](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/19) | Approved |
| FR-02 | The system shall enable staff to log incoming parcels by scanning or inputting the courier tracking number. | Should Have | [#20](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/20) | Approved |
| FR-03 | The system shall automatically send a pickup notification to the student's registered AIU email or phone number. | Must Have | [#21](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/21) | Approved |
| FR-04 | The system shall allow staff to update the parcel status from "Stored" to "Collected" upon verifying the student's ID. | — | [#22](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/22) | Approved |
| FR-05 | The system shall maintain an encrypted, searchable digital archive of all collected parcels. | — | [#23](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/23) | Approved |

## Non-Functional Requirements (NFRs)

| Req ID | Requirement | MoSCoW Priority | Issue | Status |
|--------|-------------|-----------------|-------|--------|
| NFR-01 | The system shall mask or encrypt student contact details from the main dashboard to ensure data privacy (Security). | Must Have | [#24](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/24) | Approved |
| NFR-02 | The system must be capable of processing and sending bulk automated notifications during peak delivery hours without lagging (Performance). | — | [#25](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/25) | Approved |
| NFR-03 | The user interface for the administrative dashboard must be highly intuitive, requiring less than 30 minutes of training for new staff (Usability). | Could Have | [#26](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/26) | Approved |

## MoSCoW Prioritization (from §3.3)

| Req ID | Priority | Justification |
|--------|----------|---------------|
| FR-01 | Must Have | Mandatory security boundary to protect the system from unauthorized access. |
| NFR-01 | Must Have | The core ethical driver of the project; PII must be protected to solve the manual logbook privacy issue. |
| FR-03 | Must Have | Core business value; eliminates the need for students to physically crowd the parcel room to check for deliveries. |
| FR-02 | Should Have | Highly improves staff efficiency, but manual entry could suffice if scanner integration is delayed. |
| NFR-03 | Could Have | A clean UI is helpful, but the system can function with a basic layout if development time is constrained. |

> Requirements not prioritized in the source MoSCoW table: FR-04, FR-05, NFR-02.

## Change Management

Requirements are tracked as GitHub Issues with MoSCoW priority and status labels, moved across a Proposed → Approved → In Progress → Implemented workflow, and version-controlled via this repository's Git history.
