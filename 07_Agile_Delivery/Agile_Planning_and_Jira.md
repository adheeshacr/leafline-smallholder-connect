# B4. Agile Planning and Jira Delivery

> **In plain words:** This page shows how the work was planned in Jira: the large themes, the tasks under each, how task sizes are estimated, which tasks belong to which stage, and the plan of two-week work blocks (sprints) leading up to the Matara pilot. It also includes screenshots from Jira. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

Work is planned in the team's **Jira Software** Scrum project (`SCRUM`, board *Leafline*). Requirements, decisions, risks and change requests live in **Confluence**. Each Jira item has an owner, an expected result, test conditions and any dependencies.

> **Delivery status (honest baseline).** No software features have been built. Sprint 1 covered discovery, requirements gathering and knowledge transfer. **Sprint 2 (9–23 Nov 2026) is an analysis and solution-design sprint**, so no feature delivery is claimed and no velocity is inferred from it.

---

## Jira evidence

| Timeline: epics and sprints |
|---|
| ![Jira timeline](jira_evidence/jira_timeline_epics.png) |

| Sprint 2 backlog | Sprint 2 board |
|---|---|
| ![Jira backlog](jira_evidence/jira_backlog_sprint2.png) | ![Jira board](jira_evidence/jira_board_sprint2.png) |

---

## Project structure in Jira

| Epic | Key | Owner | Child items |
|---|---|---|---|
| Requirement Analysis and Design | SCRUM-5 | Chamith (PM) | SCRUM-1, 23, 24, 25, 34, 35, 36 |
| Smallholder Management | SCRUM-6 | Adheesha Rathnasinghe | SCRUM-10, 11, 12, 27, 28 |
| Green Leaf Collection | SCRUM-7 | Senema Kodikara | SCRUM-13, 14, 15, 26, 29, 32, 33 |
| Quality Inspection and Deduction Management | SCRUM-8 | Nethmi Piyasiri | SCRUM-16, 17, 18 |
| Payment and Advance Management | SCRUM-9 | Samadhi Kodithuwakku | SCRUM-19, 20, 21, 22, 30, 31 |

Labels used for filtering: component (`factory-portal`, `collector-app`, `smallholder-app`), domain (`payments`, `quality-management`, `reporting`), release (`phase-1`, `phase-2`, `offline`, `complaints`), requirement IDs (`COL-04`, `PAY-04`, `RPT-01`, `RPT-03`, `NOT-01`) and MoSCoW (`must`).

```mermaid
flowchart LR
    S10["SCRUM-10/11/12<br/>Supplier records"] --> S13["SCRUM-13<br/>Record weight ★ base"]
    S13 --> S15["SCRUM-15<br/>Collection history"]
    S13 --> S33["SCRUM-33<br/>In-app confirmation"]
    S13 --> S29["SCRUM-29<br/>Visited / skipped"]
    S13 --> S16["SCRUM-16<br/>Quality inspection"]
    S16 --> S17["SCRUM-17<br/>Deductions"]
    S17 --> S20["SCRUM-20<br/>Monthly earnings"]
    S19["SCRUM-19<br/>Monthly rate"] --> S20
    S21["SCRUM-21<br/>Advances / credit"] --> S20
    S20 --> S30["SCRUM-30<br/>Payment run"]
    S30 --> S22["SCRUM-22<br/>Statement"]
    S13 --> S32["SCRUM-32<br/>Daily dashboard"]
    S20 --> S31["SCRUM-31<br/>Tea Board return"]
    S13 -.-> S14["SCRUM-14<br/>Offline sync (Phase 2)"]
    S17 -.-> S18["SCRUM-18<br/>Disputes (Phase 2)"]
```

*The dependencies above shaped the sprint order: master data, then collection, then quality, then payments, then reporting. Dotted arrows are Phase 2.*

---

## B4.1 Base Story and Estimation

**Base story:** *As a collector, I want to select a registered smallholder and record the green-leaf weight for the current collection, so that the collection is linked to the correct supplier, route and load and can be used for the supplier's records and payment calculation.* (SCRUM-13)

Acceptance checks:

1. **Given** an authorised collector and an active assigned route, **when** the collector selects an active smallholder and enters a valid weight, **then** the system records supplier, collector, route, point, date/time and weight.
2. **Given** a missing supplier, invalid weight or inactive profile, **when** the collector attempts to save, **then** the record is blocked and the validation error is explained.
3. **Given** a saved collection, **when** an authorised user reviews history, **then** the record and its changes are traceable.

**Suggested reference estimate: 5 story points.** It includes supplier selection, weight validation, route and load details and audit history. It is a Phase 1 online-only story; offline persistence and sync are separate Phase 2 stories.

**Scale:** 1 very small · 2 small · 3 medium · 5 larger or several rules · 8 complex or affects several parts of the system.

**Planning poker process:** each member estimates independently, all reveal together, the highest and lowest explain their reasoning, and the team re-estimates until it agrees on a value or records a range. Points measure relative effort, not hours.

> Story points are not yet entered on the Jira items. The team agreed **not to invent velocity or total points** before estimating together and recording actual capacity.

---

## B4.2 Product Backlog: Release Classification

| Backlog area | Release | Priority | Dependency / note |
|---|---|---|---|
| Supplier profiles and access | Phase 1 | Must | Approved supplier master data and user roles |
| Routes, points and collector assignment | Phase 1 | Must | Matara route list and operating model |
| Online collection recording and history | Phase 1 | Must | Official weight source and validation rules (Q-01) |
| Lorry/load traceability and handover | Phase 1 | Must / Should | Capacity, load and handover rules (Q-04) |
| Quality inspection and deduction calculation | Phase 1 | Must | Approved criteria, calculation and allocation examples (Q-02, Q-03) |
| Daily supplier visibility and estimated earnings | Phase 1 | Must | Accepted quantity and rate-estimation rules |
| Monthly rate, payment run and statements | Phase 1 | Must | Finance-approved rate, reconciliation, approval controls |
| Advance request, approval and repayment | Phase 1 | Must, rules pending | Finance Head approval of eligibility and repayment rules (Q-06) |
| In-app and push notifications | Phase 1 | Should | Approved event list, provider limits and cost (Q-10) |
| Offline save, sync, retry, duplicate prevention | **Phase 2** | Must for wider rollout | Technical design, backup developer, weak-signal tests |
| Complaint submission and tracking | **Phase 2** | Planned | Approved workflow, roles, service expectations |
| SMS notifications | Excluded | Out of scope | Only with formal change approval |

**Spikes:**

- A time-boxed **business and technical spike on load-level deduction allocation and rounding**, using real, anonymised examples approved by the Quality Lead.
- A separate **bank interface feasibility** spike.

Disputed financial rules are not built before approval.

**Technical work that must not be missed:** offline storage and sync design; deduction calculation and rounding; data migration and opening-balance checks; security roles and change history; bank and notification integration checks; Android device and scale compatibility.

---

## B4.3 Sprint Plan and Forecast

Two-week sprints, as planned in Jira:

| Sprint | Dates | State | Sprint goal |
|---|---|---|---|
| Sprint 0 | 24 Oct – 7 Nov 2026 | Closed | Project set-up |
| Sprint 1 | 7 – 21 Nov 2026 | Closed | Discovery, requirements gathering and knowledge transfer; initial analysis and solution design, use cases, ER diagram, workflow refinement and backlog readiness |
| **Sprint 2** | **9 – 23 Nov 2026** | **Active** | Complete analysis and solution design for the Matara online pilot: requirements baseline, as-is/gap/to-be workflows, stakeholder and scope validation, use case catalogue, ER model review, four wireframes, **QA acceptance scenarios** and technical feasibility. No feature development; offline sync and complaints remain Phase 2 |
| Sprint 3 | 23 Nov – 7 Dec 2026 | Planned | Validate and baseline the Phase 1 requirements and design: close discovery gaps, confirm operational rules, finalise workflows, data model, wireframes, acceptance criteria and a prioritised backlog. Unresolved rules stay open |
| Sprint 4 | 7 – 21 Dec 2026 | Planned | Online-only foundations: user access, smallholder and collector records, factory/route/point set-up, initial collection workflow |
| Sprint 5 | 21 Dec 2026 – 4 Jan 2027 | Planned | Collection, weighing and factory intake workflows with validation and audit records; confirm the official-weight source and quality rules first |
| Sprint 6 | 4 – 18 Jan 2027 | Planned | Quality deduction, monthly rate, payment calculation, statement and payment-record workflows; advances only if Finance approves the rules |
| Sprint 7 | 18 Jan – 1 Feb 2027 | Planned | Phase 1 integration and **end-to-end verification**; defect resolution; role-based access, data accuracy, reconciliation, reporting and exception handling |
| Sprint 8 | 1 – 15 Feb 2027 | Planned | **Matara pilot UAT**, training and deployment readiness; stakeholder sign-off, support and rollback arrangements, online-only pilot launch |

**Forecast:** Matara pilot readiness at the end of **Sprint 8** (mid-February 2027, within the four-month window, with contingency for unresolved dependencies). Phase 2 (offline sync, complaints, Galle and Ratnapura rollout) is planned over about eight further sprints. Forecast capacity is calculated from actual team availability once real velocity is known, leaving room for review, defects, support and stakeholder feedback.

### Sprint 2 task register

| Issue | Task | Owner | Status |
|---|---|---|---|
| SCRUM-1 | Finalise Phase 1 requirements and traceability baseline | Samadhi (BA) | In Progress |
| SCRUM-23 | Prepare actor list and use case catalogue | Samadhi (BA) | In Progress |
| SCRUM-24 | Scope statement preparation | Samadhi (BA) | In Progress |
| SCRUM-25 | Stakeholder identification | Samadhi (BA) | In Progress |
| SCRUM-26 | Complete as-is, gap analysis and to-be workflow | Samadhi (BA) | In Progress |
| SCRUM-27 | Draft ER model and review technical feasibility | Nethmi (Mobile Dev) | In Progress |
| SCRUM-28 | Prepare four low-fidelity wireframes | Senema (UI/UX) | In Progress |
| SCRUM-34 | Review mobile-app technical feasibility for the Matara online pilot | Nethmi (Mobile Dev) | To Do |
| **SCRUM-35** | **Review requirements and prepare QA acceptance scenarios for the Matara pilot** | **Adheesha (QA)** | To Do |
| SCRUM-36 | Coordinate Sprint 2 plan, dependencies and stakeholder approvals | Chamith (PM) | To Do |

Snapshot at last verification: 10 issues · 7 In Progress · 3 To Do · 0 Done.

**SCRUM-35 acceptance criteria (QA task):**

- Key Phase 1 requirements have at least one positive and one negative/exception scenario where relevant.
- Calculation and approval rules needing business confirmation are listed as open questions, not assumed.
- Offline sync and complaint handling are identified as Phase 2 and excluded from the Phase 1 scope.

### Definition of Ready

A clear user or business need; agreed inputs and outputs; acceptance checks; design or sample data where needed; an owner; dependencies; and any open rule clearly identified. **A disputed financial rule is never started as if it were confirmed.**

### Definition of Done

Requirement and acceptance checks met · code reviewed by another team member · relevant functional and regression tests pass · offline and error cases tested where relevant · help text or user instructions updated · **QA evidence recorded** and the business owner accepts the result.

---

## A3.8 Project Dashboard

The team uses the Jira **timeline, backlog and board** (screenshots above) as the project's live view. The dashboard is designed with the gadgets below. It has not yet been configured as a separate Jira dashboard.

| Gadget / filter | Shows | Filter or metric |
|---|---|---|
| Epic progress | Progress across the five epics | Group by epic; To Do / In Progress / Done |
| Sprint health | Committed vs completed in the active sprint | Current sprint; status and completion trend |
| Backlog by release and priority | Phase 1 vs Phase 2; Must / Should / Could | Labels `phase-1`, `phase-2`, `must` |
| Risks and blockers | Dependencies such as the bank API and the offline developer | Labels `risk`, `dependency`, `blocked`; reviewed weekly |
| Work by assignee | Load per team member | Assignee; status |
| Defects / test status | Quality and UAT readiness | Open bugs by priority; test execution status |
| Release progress | Matara pilot readiness, then rollout | Version / release field or milestone labels |
