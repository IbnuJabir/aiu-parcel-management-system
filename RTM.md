# Requirements Traceability Matrix (RTM)

Project: **AIU Parcel Management System** &nbsp;|&nbsp; Repository: [IbnuJabir/aiu-parcel-management-system](https://github.com/IbnuJabir/aiu-parcel-management-system)

This matrix provides bi-directional traceability between elicited stakeholder needs, the specified requirements, their MoSCoW priority, the GitHub Issue that tracks each requirement, and its current workflow status. Each requirement is recorded as a GitHub Issue with `type`, `priority`, and `status` labels.

## Legend

- **Source** — originating stakeholder(s) / elicitation activity (see report §2).
- **Origin** — report section or objective the requirement derives from.
- **Priority** — MoSCoW classification (Must / Should / Could / Won't).
- **Issue** — GitHub Issue tracking the requirement.
- **Status** — current workflow state (Proposed / Approved / In&nbsp;Progress / Implemented).

## Functional Requirements

| Req ID | Requirement | Source | Origin | Priority | Issue | Status |
|--------|-------------|--------|--------|----------|-------|--------|
| FR-01 | Staff secure authentication & login | Staff, Security | Obj. 1 | Must | [#1](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/1) | Approved |
| FR-02 | Log incoming parcel record | Parcel Room Staff | §1.1 / §1.3 | Must | [#2](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/2) | Approved |
| FR-03 | Barcode / QR rapid parcel entry | Parcel Room Staff | §2.1 | Should | [#3](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/3) | Proposed |
| FR-04 | Automated email notification on arrival | Students | Obj. 2 | Must | [#4](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/4) | Approved |
| FR-05 | Opt-in SMS notification | Students | §5.1 | Could | [#5](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/5) | Proposed |
| FR-06 | Parcel status lifecycle tracking | Staff, Security | §2.2 | Must | [#6](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/6) | Approved |
| FR-07 | Record parcel collection with recipient verification | Security | §2.2 | Must | [#7](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/7) | Approved |
| FR-08 | Search & filter parcel inventory dashboard | Parcel Room Staff | §2.2 | Should | [#8](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/8) | Proposed |
| FR-09 | Informed-consent capture for opt-in PII | Students, Ethics | §2.3 / §5.1 | Must | [#9](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/9) | Approved |
| FR-10 | Secure student parcel-status lookup | Students | Obj. 1 | Should | [#10](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/10) | Proposed |

## Non-Functional Requirements

| Req ID | Requirement | Source | Origin | Priority | Issue | Status |
|--------|-------------|--------|--------|----------|-------|--------|
| NFR-01 | Security: encrypt PII in transit and at rest | University Security | Obj. 1 / §5.2 | Must | [#11](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/11) | Approved |
| NFR-02 | Privacy: no public PII exposure & role-based access | Students, Ethics | §1.1 / §5.2 | Must | [#12](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/12) | Approved |
| NFR-03 | Performance: fast logging and dashboard load | Parcel Room Staff | §1.1 | Should | [#13](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/13) | Proposed |
| NFR-04 | Usability: low staff training overhead | Parcel Room Staff | §2.1 | Should | [#14](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/14) | Proposed |
| NFR-05 | Reliability & availability during operating hours | All stakeholders | Ops | Should | [#15](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/15) | Proposed |
| NFR-06 | Scalability for peak parcel volume | Parcel Room Staff | §1.1 | Could | [#16](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/16) | Proposed |
| NFR-07 | Auditability: chain-of-custody log | University Security | §2.2 | Should | [#17](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/17) | Proposed |
| NFR-08 | Compliance with data-protection & consent principles | Ethics / Compliance | §2.3 / §5.2 | Must | [#18](https://github.com/IbnuJabir/aiu-parcel-management-system/issues/18) | Approved |

## MoSCoW Prioritization Summary

| Priority | Count | Requirements |
|----------|-------|--------------|
| Must have | 9 | FR-01, FR-02, FR-04, FR-06, FR-07, FR-09, NFR-01, NFR-02, NFR-08 |
| Should have | 7 | FR-03, FR-08, FR-10, NFR-03, NFR-04, NFR-05, NFR-07 |
| Could have | 2 | FR-05, NFR-06 |
| Won't have | 0 | — |

> Change management: requirements are proposed and triaged as GitHub Issues, prioritized with MoSCoW labels, and moved across a Trello-style workflow (Proposed → Approved → In Progress → Implemented). Document versions are controlled via this repository's Git history.
