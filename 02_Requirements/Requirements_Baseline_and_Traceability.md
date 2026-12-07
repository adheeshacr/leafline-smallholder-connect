# A2. Requirements Baseline and Traceability

> **In plain words:** This page lists what the system must do, as 30 numbered statements. Each has a priority, a delivery stage, a source, and a link to the matching Jira task. It also covers the information the system must store, the quality standards it must meet, the business rules that need written approval before anything is built, and how each requirement will be tested. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

This is the requirements baseline maintained in the team's Confluence workspace (*Document 02 – Requirements and Traceability*). Each requirement has an ID, a MoSCoW priority, a release phase and a source, and is linked to its Jira work item where one exists.

**Summary:** 30 functional requirements · Must 25 · Should 4 · Could 1 · Phase 1 (Matara pilot) 27 · Phase 2 (rollout) 3. A filterable copy is in [Requirements_Baseline.csv](Requirements_Baseline.csv).

> The assessment-day version had per-requirement data and non-functional columns. It is kept as an appendix: [Detailed_RTM_Assessment_Version.md](Detailed_RTM_Assessment_Version.md).

---

## 1. Functional requirements

| ID | Area | Requirement | MoSCoW | Release | Notes / source | Jira |
|---|---|---|---|---|---|---|
| SUP-01 | Supplier records | The system shall create and maintain a unique record for each smallholder. | Must | Phase 1 | Current supplier records | SCRUM-10, 11, 12 |
| RTE-01 | Routes and points | The system shall allow authorised staff to create routes and assign collection points. | Must | Phase 1 | Routes still to be confirmed (Q-04) | SCRUM-10 |
| RTE-02 | Routes and points | The collector app shall show the collector's assigned daily route and collection points. | Must | Phase 1 | Client meeting notes | SCRUM-13 |
| RTE-03 | Routes and points | The collector app shall record a collection point as visited or skipped, with a reason where required. | Should | Phase 1 | Missed-collection problem; no live GPS (Q7, Q-12) | SCRUM-29 |
| LRY-01 | Lorry and load | The system shall store each lorry's registration and maximum load capacity. | Must | Phase 1 | Capacity must be known to manage full loads | – |
| LRY-02 | Lorry and load | The system shall link each collection record to its lorry load and retain its route details. | Must | Phase 1 | Route records must not be mixed | SCRUM-13, 16 |
| LRY-03 | Lorry and load | The system should record load handovers between collectors: who handed over, who received, and when. | Should | Phase 1 | Client meeting notes; process to confirm (Q-04) | – |
| COL-02 | Collection | The system shall record the date, time, collector, route, point, smallholder and lorry load for each collection. | Must | Phase 1 | Traceability | SCRUM-13, 15 |
| SYN-01 | Offline sync | The collector app shall save collection records on the device when there is no signal. | Must | **Phase 2** | Weak signal (N3); planned for the all-factory rollout | SCRUM-14 |
| SYN-02 | Offline sync | The app shall sync saved records when the connection returns and prevent duplicate records. | Must | **Phase 2** | Test retry, app restart and repeated sync | SCRUM-14 |
| QLT-01 | Quality | The quality module shall record the inspection result for each lorry load. | Must | Phase 1 | Quality checker module | SCRUM-16 |
| QLT-02 | Quality | The quality module shall record leaf-standard, moisture and damage results. | Must | Phase 1 | Exact measures and units to confirm (Q-03) | SCRUM-16 |
| QLT-03 | Quality | The system shall record the approved load-level deduction and link it to the suppliers contributing to that load. | Must | Phase 1 | Keep the current load-level rule unless the client changes it (Q4) | SCRUM-17 |
| QLT-04 | Quality | The system shall show each smallholder how the approved load deduction affects their accepted quantity. | Must | Phase 1 | Calculation and rounding need approval (Q-02, Q-03) | SCRUM-15, 17 |
| PAY-01 | Payments | The system shall store the approved monthly rate and the date it becomes effective. | Must | Phase 1 | Rate set after the Colombo auction; formula and approver to confirm (Q-05) | SCRUM-19 |
| PAY-02 | Payments | The system shall calculate estimated earnings using approved quantities and the approved rate. | Must | Phase 1 | Estimates clearly labelled versus final payment | SCRUM-20 |
| PAY-03 | Payments | The system shall prepare a monthly payment statement for each smallholder. | Must | Phase 1 | Show quantity, rate, deductions and net amount | SCRUM-22 |
| PAY-04 | Payments | The system shall record payment method, payment date, amount and reference. | Must | Phase 1 | Cash, voucher or bank transfer; final list to confirm (Q-07) | SCRUM-30 |
| ADV-01 | Advances | The system shall allow a smallholder to submit an advance request. | Must | Phase 1 | Smallholder app | SCRUM-21 |
| ADV-02 | Advances | The system shall show the previous six months of supply used for eligibility checking. | Must | Phase 1 | Eligibility basis to confirm (Q-06) | SCRUM-21 |
| ADV-03 | Advances | The system shall calculate the advance limit using the approved income basis and approved percentage. | Must | Phase 1 | 60% was mentioned; not approved (Q-06) | SCRUM-21 |
| ADV-04 | Advances | The system shall require Finance Head approval before an advance is paid. | Must | Phase 1 | Client meeting notes | SCRUM-21 |
| ADV-05 | Advances | The system shall record the bank transfer and link the advance to the smallholder account. | Must | Phase 1 | Bank API access not confirmed (N1) | SCRUM-21 |
| ADV-06 | Advances | The system shall track repayments and prevent the same advance amount being deducted twice. | Must | Phase 1 | Important financial control | SCRUM-20, 21 |
| CMP-01 | Complaints | The smallholder app shall allow a smallholder to submit a complaint and view its status. | Must | **Phase 2** | Planned for Phase 2; not in the Matara pilot | SCRUM-18 |
| NOT-01 | Notifications | The system shall send approved collection and payment updates through the selected channel. | Should | Phase 1 | In-app and push only; SMS excluded | SCRUM-33 |
| NOT-02 | Notifications | The system should alert the right users through in-app and push notifications when a scheduled collection is not recorded. | Should | Phase 1 | Define when a collection counts as missed | – |
| NOT-03 | Notifications | The system could let users choose notification types and frequency. | Could | Phase 1 | Confirm preferences and channel limits (Q-10) | – |
| RPT-01 | Reporting | The portal shall show daily collection totals by factory, route and collector. | Must | Phase 1 | Management visibility | SCRUM-32 |
| RPT-02 | Reporting | The system shall prepare the current Tea Board return using the approved template. | Must | Phase 1 | Template may change (N8); confirm with the Tea Board | SCRUM-31 |

---

## 2. Data that must be recorded

| Entity | Data |
|---|---|
| Smallholder | Unique ID, name, contact details, preferred language, Grama Niladhari division, collection point and route, status, payment details where permitted |
| Route and point | Route ID, factory, point ID, location description, status |
| Collection | Smallholder, date/time, weight, collector, route, point, lorry/load, device record ID, sync status |
| Lorry and load | Registration, capacity, load ID, route, collectors, start/end times, total weight |
| Quality | Load ID, inspection date, checker, leaf standard, moisture reading, damage %, deduction %, deduction quantity, approval |
| Advance | Request, six-month supply history, eligibility result, requested and approved amount, approver, transfer reference, repayment balance |
| Payment | Month, approved rate, accepted quantity, gross amount, each deduction, net amount, method, date, reference |
| Complaint *(Phase 2)* | Supplier, type, description, date, assigned team member, status, response, closure date |

## 3. System qualities (non-functional requirements)

| Quality | Requirement |
|---|---|
| Works without signal *(Phase 2)* | The collector can save a full collection record offline and sync it safely later |
| Accuracy | Calculations use approved rules and clear rounding, with checks against duplicate records |
| Security | Users see only what their role needs; bank and payment details are protected |
| History / audit | Changes to weights, deductions, rates, advances and payments show who changed them and when |
| Ease of use | Simple words, clear buttons, readable text, Sinhala and Tamil |
| Availability | Office users can access the service during agreed working hours; targets to be agreed |
| Reporting | Daily reports available quickly enough for factory decisions; response target to confirm |

## 4. Business rules needing written approval

These rules are **not** built as if confirmed. Each is tied to an open question in the [question register](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#open-question-register).

| Rule | Open question |
|---|---|
| Official weight source: collector scale, factory weighbridge, or both | Q-01 |
| Whether the lorry-level deduction is fixed, based on quality bands, or calculated another way | Q-03 |
| Meaning of the 100%, 95% and 90% acceptance examples; whether ~10% deduction is real or an example | Q-03 |
| How a load deduction is shared between smallholders, including rounding and corrections | Q-02 |
| Quality inspection roles, approval limits and dispute handling | Q-03 |
| Monthly rate calculation, effective date and approver (Rs. 50 was mentioned, unconfirmed) | Q-05 |
| Advance six-month calculation, 60% limit, income basis, acknowledgement and repayment order | Q-06 |
| Notification events, delivery, user preferences and push service cost | Q-10 |

## 5. Requirement checks (verification approach)

Every requirement must have a **test case, expected result, test data and named owner**.

- **Phase 2 offline tests:** no signal, weak signal, app close and restart, repeated sync, failed sync, duplicate prevention, correction after sync.
- **Financial tests:** advance approval, partial repayment, full repayment, payment reversal, duplicate-deduction prevention.

## 6. Traceability chain

Business need → requirement → data → acceptance / verification → release phase.

| Business need | Requirement IDs | Key data | Acceptance / verification | Phase |
|---|---|---|---|---|
| Accurate supplier records | SUP-01 | Supplier ID, factory, contact, status | Create, search, update; prevent duplicate active IDs | 1 – Matara |
| Controlled route collection | RTE-01 to RTE-03; COL-02 | Route, point, collector, date/time, supplier, weight | Collection recorded against the correct supplier, route and point; totals and audit history verified | 1 – Matara |
| Traceable load and quality | LRY-01 to LRY-03; QLT-01 to QLT-04 | Lorry, load, gross weight, inspection, deduction, approval | Load records reconcile; deduction calculation verified with signed-off sample cases | 1 – Matara |
| Supplier visibility | QLT-04, PAY-02, PAY-03 | Gross, deduction, accepted/net quantity, estimate, statement | Supplier sees only their own data; figures reconcile to approved records | 1 – Matara |
| Monthly payment and advances | PAY-01 to PAY-04; ADV-01 to ADV-06 | Approved rate, period, accepted quantity, advance balance, method | A sample payment is recalculated independently; approval, deduction order and duplicate prevention tested | 1 – Matara |
| Management and statutory reporting | RPT-01, RPT-02 | Factory, period, route, collection, quality, payment totals | Report totals reconcile to source records and the approved Tea Board template | 1 – Matara |
| Offline collection and later sync | SYN-01, SYN-02 | Local record ID, sync status, timestamp, retry result | Offline capture, restart, retry, duplicate prevention and recovery tested | 2 – rollout |
| Complaint submission and tracking | CMP-01 | Complaint ID, supplier, related collection, status, owner | Submit, assign, update and close a complaint with an audit trail | 2 – rollout |
