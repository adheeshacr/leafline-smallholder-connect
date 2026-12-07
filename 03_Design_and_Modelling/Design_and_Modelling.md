# A3. Design and Modelling

> **In plain words:** This page shows how the system will work. It compares the paper process today with the digital process in future, lists the problems the new system fixes, and shows who can do what in the system and who must approve what. It also includes the database design and sketches of the main screens. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

The design covers all three components (**Smallholder App**, **Collector App** and **Factory Portal**) for the **Phase 1 online-only Matara pilot**, and separates out what moves to Phase 2. The diagrams are the team's drafts from the Confluence workspace (*Document 03 – Process and Solution Design*). Items shown in orange on the diagrams are pending client confirmation.

Epics and user stories (A3.6) are in [Epics_and_User_Stories.md](Epics_and_User_Stories.md).

---

## A3.1 As-Is Workflow

![As-is swimlane workflow](diagrams/as_is_workflow_swimlane.png)

Swimlanes: Smallholder · Collector · Factory / Leaf Officer · Office Clerk · Accounts.

| Step | Actor | Activity | Pain point |
|---|---|---|---|
| 1 | Smallholder | Brings green leaf to the roadside collection point | No notice if the lorry is late or the point is skipped |
| 2 | Collector | Identifies the smallholder and weighs the leaf on a spring scale | The reading is not shared digitally |
| 3 | Collector | Writes the weight in the passbook and the daily collection sheet | Two records can differ |
| 4 | Collector | Continues the route and loads the lorry; if full, another lorry or loader may be needed | Capacity and handovers are not tracked |
| 5 | Factory | Lorry passes the weighbridge and goes to the unloading bay | Unclear which weight is official |
| 6 | Leaf officer | Inspects the load (leaf standard, moisture, damage) and sets one load-level deduction | The same % hits every supplier on the load |
| 7 | Office clerk | Retypes route books into Excel and compiles weights and deductions | Manual re-entry, delay and errors |
| 8 | Accounts | Applies the monthly rate after the auction and deducts advances and fertiliser credit | Separate ledgers; risk of double deduction |
| 9 | Accounts | Prepares cash (~70%) or bank (~30%) payments | Manual reconciliation |
| 10 | Smallholder | Receives payment around the 10th of the next month | First sight of deductions is on payday |

**Alternate path:** leaf passes inspection, so no deduction is applied.
**Exception paths:** a route is skipped in heavy rain and nobody is told; the smallholder disputes a weight or deduction and there's no shared record to check.

---

## A3.2 Gap Analysis

★ = root cause that removes most of the pain if it is fixed.

| Gap | Root cause | Business impact | Feels it most |
|---|---|---|---|
| G1: Load deduction is not transparent | ★ Deduction recorded on paper for a full load, not explained per supplier | Disputes, reduced trust, supplier switching | Smallholders, leaf officers |
| G2: Weight records can differ | ★ Weight written in more than one place; no single source of truth | Disputes and manual checking | Smallholders, collectors |
| G3: No running earnings view | Calculation only done monthly after the rate is known | Smallholders can't estimate earnings | Smallholders |
| G4: Manual re-entry | ★ Paper books retyped into Excel | Clerical effort, errors, payment delays | Clerks, Accounts |
| G5: Routes, points and skips not visible | Route and point details aren't consistently maintained; no skip reporting | Lost leaf; hard to know what was visited or missed | Managers, collectors, smallholders |
| G6: Lorry capacity and handover not tracked | No shared digital load record | Delay and unclear responsibility | Collectors, factory |
| G7: Advances are manual | Eligibility and repayment kept in separate records | Wrong or duplicate deductions | Accounts, smallholders |
| G8: Weak cash payment trail | Most payments handled in cash envelopes | Reconciliation and control risk | Accounts, managers |
| G9: No complaint channel | No clear way to raise and follow an issue | Issues stay unresolved | Smallholders |
| G10: Weak signal on routes | Poor mobile coverage on some routes | Records may be delayed or lost without offline support | Collectors, factory |
| G11: Limited management reporting | Data spread across paper and Excel; Tea Board return done by hand | Late decisions, reporting effort | MD, managers, Accounts |

G9 and G10 are closed in **Phase 2** (complaints, offline sync). Phase 1 closes G1–G8 and G11.

---

## A3.3 To-Be Workflow

![To-be swimlane workflow](diagrams/to_be_workflow_swimlane.png)

| Step | Actor / system | Future activity | Closes |
|---|---|---|---|
| 1 | Office staff | Maintain smallholders, routes, collection points, collectors and lorries | G4, G5 |
| 2 | Collector App | Collector selects the assigned daily route | G5 |
| 3 | Collector | At each point, selects the smallholder and enters the weight; the app records time, collector, route, point and load | G2 |
| 4 | Collector App | **Phase 1 is online-only**: a connection is needed to submit. The app warns about missing or repeated data and prevents duplicates | G2 |
| 5 | Collector | When the lorry is full, follows the agreed overflow process; any handover is recorded without mixing route records | G6 |
| 6 | Factory | Records weighbridge information using the approved weighing method | G2 |
| 7 | Leaf officer | Records leaf standard, moisture and damage for the load | G1 |
| 8 | Authorised approver | Confirms the load-level deduction; the system applies it to contributing smallholders using the approved calculation | G1 |
| 9 | Smallholder App | Shows collected quantity, accepted quantity and deduction once records are confirmed | G1, G3 |
| 10 | Accounts | Enters the approved monthly rate; the system prepares estimated and final amounts with each deduction shown separately | G3, G4 |
| 11 | Smallholder / Finance Head | Smallholder requests an advance; the system checks six-month supply and the limit; the Finance Head approves or rejects; the transfer and repayment balance are recorded | G7 |
| 12 | Accounts | Reviews the payment run and confirms payment details | G8 |
| 13 | Smallholder / management | Smallholder views the statement; management views daily collection, route, quality and payment reports | G3, G5, G11 |

**Phase 2 additions:** offline save and sync on the collector app (G10); complaint submission and tracking (G9).

### Business rules captured in design

**Load and route rules**

- Every collection belongs to one smallholder and one collection point, and keeps its route, collector and load reference.
- Lorries have a maximum capacity. Whether the system blocks, warns, or allows a manager-approved exception is still to be confirmed.
- A load handover records the outgoing collector, incoming collector, date/time, load and confirmation from both parties where possible.
- Route information does not change just because a load is handed over.
- Overflow (team proposal): unload at the bay and collect again from the last point, or send a collector whose own route is complete.

**Quality process**

- Inspection recorded against the lorry load, with leaf standard, moisture and damage in agreed units and ranges.
- Record who performed and who approved the inspection.
- Keep the original result and any corrected result with a reason.
- Do not treat the 10%, 100%, 95% or 90% examples as approved rules.

**Advance process**

- Request in the app or through an agreed assisted channel.
- Six-month supply history checked; limit calculated from the approved income basis and percentage.
- Finance Head approves or rejects; if approved, the bank transfer reference is recorded.
- Repayment linked to the advance and deducted from a monthly payment **only once**.

---

## A3.4 Use Case Model and Segregation of Duties

![Use case diagram](diagrams/use_case_diagram.png)

*Use case diagram, Phase 1 Matara online pilot, draft v0.1. 35 use cases (UC-01 to UC-35) grouped by collection and delivery, smallholder self-service, factory review and quality, master data, reporting, administration, notifications, rates and payments, and advances and fertiliser credit. Yellow use cases are in scope but have rules pending client confirmation. Phase 2 and excluded items (offline sync, complaints, collection-point arrival confirmation) are shown separately.*

| Actor | Phase 1 use cases | Phase 2 use cases |
|---|---|---|
| Smallholder | Sign in; view daily collection, deduction and accepted quantity; view estimated earnings, statements and advance balance; request an advance (subject to approved rules) | Submit and track a complaint or dispute |
| Collector | View assigned route; select supplier; record weight; confirm collection; record point visit status | Record collections offline and sync later |
| Leaf officer / quality | Review lorry load; record inspection; record deduction and reason; submit for authorised approval | – |
| Office clerk / Accounts | Maintain supplier data; manage advances and credits; enter the approved rate; prepare and reconcile the payment run; issue statements and reports | – |
| Factory Manager / MD | Review operations and reports; approve authorised business decisions and payment controls | Review wider rollout and Phase 2 readiness |
| System administrator | Manage user accounts, roles and configuration; review audit history | Maintain Phase 2 permissions and support |
| External systems | Notification service (push), Bank / payment institution, Bluetooth scale (optional) | – |

### Segregation of duties

Collection entry, quality inspection, deduction approval, rate entry, payment preparation and payment approval are assigned through an approved role matrix. **A user must not approve their own sensitive financial or quality transaction** unless an explicit, audited exception is approved.

| Action | Prepares / enters | Reviews / approves |
|---|---|---|
| Weight entry | Assigned collector | Authorised supervisor (for corrections) |
| Quality inspection and deduction | Factory leaf officer | Authorised quality approver (role to confirm) |
| Monthly rate | Accounts officer | Finance Head / authorised approver |
| Advance | Smallholder request; clerk checks eligibility | Finance Head |
| Payment run | Accounts preparer | Authorised finance approver (a different user) |

---

## A3.5 Entity Relationship Model

![ER diagram v0.2](diagrams/er_diagram_v0.2.png)

*ER diagram (simplified), Phase 1 Matara online pilot, 21 entities, draft v0.2. Grey: users and system; blue: organisation and people; green: collection and quality; orange: rates, payments and credits.*

| Group | Entities |
|---|---|
| Users and security | ROLE, USER_ROLE, APP_USER, AUDIT_LOG, NOTIFICATION |
| Organisation and people | FACTORY, COLLECTION_ROUTE, COLLECTION_POINT, COLLECTOR, SMALLHOLDER |
| Collection and quality | FACTORY_DELIVERY, COLLECTION_RECORD, WEIGHING_RECORD, QUALITY_INSPECTION, QUALITY_DEDUCTION |
| Rates, payments and credits | MONTHLY_RATE, PAYMENT, PAYMENT_DEDUCTION, PAYMENT_TRANSACTION, ADVANCE, FERTILISER_CREDIT |

Key design decisions:

- **`gross_weight_kg` is never changed.** The deduction % comes from the approved inspection and `net_weight_kg` is the accepted quantity, so the smallholder can see how accepted weight was calculated (G1, G2).
- **WEIGHING_RECORD** allows several weighings per collection and records whether each was manual or Bluetooth, so the scale integration can be added later without remodelling.
- **FACTORY_DELIVERY** links collections to the lorry load that is inspected, keeping route and collector on the record (LRY-02).
- **PAYMENT_DEDUCTION** links each payment to a specific advance or fertiliser credit, which enforces "deduct only once" (ADV-06).
- **Status fields** carry the workflow: inspection DRAFT → SUBMITTED → APPROVED; rate DRAFT → APPROVED → PUBLISHED; payment CALCULATED → APPROVED → PAID; transaction PENDING → RECONCILED.
- Complaint is a **Phase 2** entity and is not in this model.

---

## A3.7 Low-Fidelity Wireframes

All wireframes are Phase 1 drafts with placeholder values and numbered annotations. They are designed for older users and Sinhala/Tamil readers: large numeric keypads, plain labels, clear status chips, and estimates clearly marked as pending.

### Wireframe 1: Smallholder App, daily and monthly view and statement

![Smallholder app wireframe](diagrams/wireframe_1_smallholder_app.png)

Daily and monthly toggle; gross, quality deduction and accepted/net weight cards; collections today with "pending factory inspection" status; estimated earnings shown as **"Rate: Pending – published after Colombo auction"**; outstanding advance and fertiliser balances; monthly statement with leaf supplied, amount, recoveries and payment method.

### Wireframe 2: Collector App, route, supplier selection, weight entry and confirmation

![Collector app wireframe](diagrams/wireframe_2_collector_app.png)

Today's route with points in order and progress; supplier search at each point; manual weight entry (Bluetooth shown as a future option) with multiple weighings summed; a confirm screen before submitting. **Phase 1 is online-only:** with no connection the app shows "No connection – record NOT saved" and a Retry button instead of storing data offline.

### Wireframe 3: Factory Portal, quality inspection and approval

![Quality inspection wireframe](diagrams/wireframe_3a_quality_inspection.png)

Leaf officer view: queue of today's loads by status, load details, inspection inputs, deduction lines by reason category, total deduction calculated automatically, and an **impact preview** showing the same % applied to every smallholder record in the load.

![Quality approval wireframe](diagrams/wireframe_3b_quality_approval.png)

Approver view: approval queue, read-only load and deduction lines, impact on smallholders, an Approve or Return-for-correction decision (comment required to return), and an audit trail of every step.

### Wireframe 4: Accounts / Payment Portal, monthly rate and payment run

![Payment portal wireframe](diagrams/wireframe_4_payment_portal.png)

Four panels: (A) monthly rate and payment-run set-up with a readiness checklist; (B) payment-run results with advance and fertiliser recoveries; (C) payment-run review and authorised approval by a different user; (D) payment status, reconciliation and statement generation.
