# B1. Scope, MVP and Work Breakdown Structure

> **In plain words:** This page sets the boundaries of the project: what we will deliver, what we won't, and why. It explains the two-stage plan (Matara pilot first, then full rollout), the trade-offs we recommended to the client, and how the whole project breaks down into smaller pieces of work. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

---

## B1.1 Scope Statement

> Design, build, test and introduce a connected collection and payment solution for LeafLine Tea Factories, **beginning with an online Matara pilot within four months**. The first release covers supplier and route records, online collection recording, lorry/load traceability, approved quality and deduction processing, supplier visibility, monthly rates, payments, advances, statements, reports, roles and audit history. **The following four months extend the solution to Galle and Ratnapura and add offline recording and synchronisation, and complaint handling.** The target is all three factories live within eight months, subject to approved readiness criteria.

| Question | Answer |
|---|---|
| What are we delivering? | A smallholder app, a collector app and a factory web portal on a shared, role-secured database |
| Why? | To rebuild smallholder trust in LeafLine's numbers, reverse the ~8% fall in intake, and give management a daily view of every route |
| Who is it for? | Smallholders, collectors, leaf officers, clerks and Accounts, the Finance Head, factory managers and the MD |
| Where? | Matara first (Phase 1), then Galle and Ratnapura (Phase 2), including low-signal rural routes |
| What limits us? | **USD 110,000 is a ceiling, not a spending target**; pilot in 4 months, all factories in 8; bank, Bluetooth and Tea Board dependencies; the union's position on tracking |

**Boundary:** the system supports green-leaf collection and the related supplier payment processes. It does not replace tea manufacturing, auction operations, general accounting/ERP, payroll or bank core systems. Integration is limited to interfaces approved after technical, security and cost review.

---

## B1.2 In / Out / Boundaries

**Product scope** = what the system does. **Project scope** = the work needed to deliver it.

| # | Scope item | Classification | Type | Boundary / justification |
|---|---|---|---|---|
| 1 | Matara supplier records and access | In (Phase 1) | Product | Agreed fields; more than one pickup point per smallholder |
| 2 | Matara routes and collection points | In (Phase 1) | Product | Route list and point sequence from the Matara Manager (Q-04, Q-11) |
| 3 | Online collector weight capture and history | In (Phase 1) | Product | Manual entry is the baseline; needs a connection in Phase 1 |
| 4 | Lorry/load records and handover controls | In (Phase 1) | Product | Capacity and handover rules to confirm (Q-04) |
| 5 | Factory quality inspection and approved load-level deduction | In (Phase 1) | Product | Current load-level rule is the baseline; allocation and rounding need approval (Q-02, Q-03) |
| 6 | Smallholder daily visibility and estimated earnings | In (Phase 1) | Product | Estimates clearly labelled until the rate is published |
| 7 | Monthly rate, payment run, statement and reconciliation | In (Phase 1) | Product | Finance-approved rate and approval controls |
| 8 | Advance request, eligibility and repayment tracking | Boundary | Product | **In**, but the six-month / 60% rule must be approved by the Finance Head first (Q-06) |
| 9 | In-app and push notifications | In (Phase 1) | Product | Event list and push service cost to confirm (Q-10) |
| 10 | Management reports and current Tea Board return | In (Phase 1) | Product | Current approved format; configurable mapping if the format changes (N8) |
| 11 | Offline save and sync | **Phase 2** | Product | Before the Galle and Ratnapura rollout; needs a backup offline developer (N3, N9) |
| 12 | Complaint / dispute submission and tracking | **Phase 2** | Product | Workflow, roles and service levels to be confirmed |
| 13 | Full bank API automation | Out (until approved) | Product | **Why out:** bank documentation hasn't been shared (N1); payments are recorded first, with a manual bank-file fallback |
| 14 | Bluetooth scale integration | Out (until approved) | Product | **Why out:** only tested on recent Android versions (N7); cost unconfirmed |
| 15 | SMS notifications | Out | Product | **Why out:** SMS charges weren't in the approved budget (N10); not added without formal change approval |
| 16 | Continuous live GPS tracking | Out | Product | **Why out:** the client only needs to know whether a point was visited (Q7), and the union will refuse a tracking app (N6) |
| 17 | Automated photo/video quality decisions | Out | Product | **Why out:** human quality approval remains necessary; it may be reviewed later as a separate proposal |
| 18 | Tea manufacturing, auction sales, warehouse stock, payroll | Out | Product | **Why out:** outside green-leaf collection and supplier payments |
| 19 | Data preparation and migration | In (limited) | Project | Clean supplier, route, point, lorry and opening-balance data, with reconciliation |
| 20 | Training, pilot support and rollout | In | Project | Matara training and go-live; Galle and Ratnapura readiness in Phase 2 |
| 21 | Union consultation and change management | In | Project | Agree the visit-confirmation approach without GPS (Q-12) |

---

## B1.3 MVP and Trade-offs

**Matara pilot (Phase 1).** Start with agreed Matara routes and a group of smallholders. Include the core collection process, load and quality records, supplier visibility, and the payment and advance controls needed for a safe pilot. **Offline save/sync and complaint management are excluded.** The exact route list and success measures must be approved by the sponsor and the Matara Manager.

**Full rollout (Phase 2).** After the pilot, fix issues and prepare Galle and Ratnapura. Before each factory goes live, check local route differences, languages, devices, signal conditions, staff availability and training needs.

### Trade-offs

| # | Trade-off | Decision | Reason |
|---|---|---|---|
| T1 | Offline sync in the pilot vs. a safer, smaller pilot | Keep offline save and sync **out** of the Matara pilot and deliver it in Phase 2, before the wider rollout | Protects the 4-month date; reduces complexity while the offline developer risk (R06) is addressed; pilot routes are chosen with workable signal |
| T2 | Load-level vs. individual quality scoring | Use the existing load-level deduction rule first | Individual scoring isn't approved and would change a disputed process |
| T3 | Clear information now vs. advanced features | Give smallholders clear information first; add analytics and photo/video checks later if justified | Transparency is the core business problem |
| T4 | Live GPS vs. visit status | No continuous GPS; agreed route and visit status with privacy safeguards | Union objection and client confirmation |
| T5 | Bank API vs. recorded payments | Record cash, voucher and bank payments first; automate only once the API is documented and approved | API documentation not supplied (I01) |

### Pilot success measures

Before the pilot, the sponsor and the Matara Manager must agree **measurable targets** for collection record accuracy, missing or duplicate records, time to prepare the monthly close, reconciliation accuracy, supplier access to daily information, user adoption, critical defect count, and support response. **The team deliberately did not invent target percentages or times.** Offline sync and complaint response measures belong to Phase 2 and are not pilot exit criteria.

---

## B1.4 Work Breakdown Structure (WBS)

The WBS breaks the project down by deliverables and covers project work (governance, migration, training, rollout) as well as the product.

```mermaid
flowchart TD
    P["LeafLine Smallholder Connect"]
    P --> W1["1.0 Project initiation<br/>and governance"]
    P --> W2["2.0 Discovery and<br/>current-state analysis"]
    P --> W3["3.0 Requirements<br/>and validation"]
    P --> W4["4.0 Solution and<br/>UX design"]
    P --> W5["5.0 Phase 1 build<br/>and configuration"]
    P --> W6["6.0 Data preparation<br/>and migration"]
    P --> W7["7.0 Quality assurance<br/>and UAT"]
    P --> W8["8.0 Matara pilot<br/>and support"]
    P --> W9["9.0 Phase 2 offline<br/>and complaints"]
    P --> W10["10.0 Galle and<br/>Ratnapura rollout"]
    P --> W11["11.0 Handover<br/>and closure"]
```

| WBS ID | Work package | Key outputs |
|---|---|---|
| 1.0 | Project initiation and governance | Charter, sponsor, team, budget ceiling, cadence, decision log |
| 2.0 | Discovery and current-state analysis | Interviews, observation, source review, as-is workflow, open questions, assumptions |
| 3.0 | Requirements and validation | Functional, data and NFR catalogue; traceability; business rules; approval evidence |
| 4.0 | Solution and UX design | To-be workflow, use cases, ER model, wireframes, architecture, role matrix |
| 5.0 | Phase 1 build and configuration | Matara supplier, route, online collection, quality, payment, advance, portal and reporting capability |
| 6.0 | Data preparation and migration | Clean supplier, route, point, lorry and opening-balance data, with reconciliation |
| 7.0 | Quality assurance and UAT | Test cases, integration and regression results, UAT sign-off, defect closure |
| 8.0 | Matara pilot and support | Training, go-live checklist, pilot support, measures, lessons learned |
| 9.0 | Phase 2 offline and complaints | Offline local save/sync, duplicate prevention, complaint workflow, testing |
| 10.0 | Galle and Ratnapura rollout | Factory readiness, route configuration, training, deployment, acceptance |
| 11.0 | Handover and closure | Support model, user guidance, technical handover, final reports, closure |

### Dependencies and limits

Bank API documentation not shared · SMS excluded · Bluetooth scales only tested on recent Android · Ratnapura signal may drop in the monsoon · Galle Manager missed workshops · Tea Board format may change · offline developer may leave · union concern about tracking.

### Approval

Scope, pilot routes, success measures, exclusions and changes must be approved by the Managing Director or delegated sponsor and recorded with the date and decision.
