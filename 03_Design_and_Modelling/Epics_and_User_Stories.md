# A3.6 Epics and User Stories

> **In plain words:** The work is organised in Jira into five large themes (epics). Each theme is broken into user stories: short descriptions of what a user needs and why. Every story lists what the user enters, what the system records automatically, the buttons on the screen, and the test conditions it must pass ("Given … when … then …"). Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

The epics and stories are maintained in the team's Jira Scrum project (**SCRUM**: *Leafline*). This page reproduces them with their components, acceptance criteria, labels and planned sprint. Each story carries the project note *"proposed requirement – confirm business rules with the client before treating them as approved"*.

| Epic | Key | Epic owner | Goal | Stories |
|---|---|---|---|---|
| Requirement Analysis and Design | SCRUM-5 | Chamith (PM) | Analysis and solution-design work for Sprints 1–3 | SCRUM-1, 23–25, 34–36 (tasks) |
| Smallholder Management | SCRUM-6 | **Adheesha Rathnasinghe** | Maintain accurate, accessible smallholder records across the three factories; restrict personal and banking data by role | SCRUM-10, 11, 12 |
| Green Leaf Collection | SCRUM-7 | Senema Kodikara | Capture accurate supplier-level weights at collection points and make collection information available promptly | SCRUM-13, 14, 15, 29, 32, 33 |
| Quality Inspection and Deduction Management | SCRUM-8 | Nethmi Piyasiri | Make quality inspections and deductions traceable and easier to explain to suppliers | SCRUM-16, 17, 18 |
| Payment and Advance Management | SCRUM-9 | Samadhi Kodithuwakku | Improve accuracy and transparency of monthly earnings, advances and statements | SCRUM-19, 20, 21, 22, 30, 31 |

**Component tags:** `Smallholder App` · `Collector App` · `Factory Portal`. SCRUM-6 covers a master data entity end to end: **create** (SCRUM-10), **view and list** (SCRUM-11), **update and deactivate** (SCRUM-12).

---

## Epic SCRUM-6: Smallholder Management

### SCRUM-10: Register a smallholder · `Factory Portal` · Sprint 4
> As a **factory clerk**, I want to **register a smallholder** so that **the factory can maintain an accurate supplier record**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Full name, contact number, address/village, preferred language, assigned factory, route/collection point, bank details if applicable and approved | Unique supplier ID, created date/time, created-by user, record status | Save · Cancel · Clear Form |

- **Given** a clerk has entered all mandatory valid details, **when** the clerk selects Save, **then** the system creates a supplier record with a unique supplier ID and displays a success confirmation.
- **Given** a mandatory field is missing or the contact number is invalid, **when** the clerk selects Save, **then** the system highlights the invalid fields and does not create the record.

### SCRUM-11: Search and view smallholder profiles · `Factory Portal` · Sprint 4
> As an **authorised factory user**, I want to **search and view smallholder profiles** so that **I can quickly verify supplier details**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Supplier ID, name, contact number, factory, route, active/inactive filter | Search timestamp and current user (audit); profile data from the supplier record | Search · Clear Filters · View Profile |

- **Given** a user has permission to view supplier records, **when** they search using a valid supplier ID or other supported filter, **then** matching records are displayed.
- **Given** no records match, **when** the search is submitted, **then** a clear no-results message is shown and the user can clear or change the filters.

### SCRUM-12: Update or deactivate a smallholder record · `Factory Portal` · Sprint 4
> As an **authorised factory clerk**, I want to **update or deactivate a smallholder record** so that **supplier information stays current without losing historical records**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Updated contact/address/language/route details; a reason when deactivating | Last-updated date/time, updated-by user, previous values in audit history, active/inactive status | Edit · Save Changes · Deactivate · Cancel |

- **Given** an authorised user edits a record with valid details, **when** Save Changes is selected, **then** the updates are saved with who changed them and when.
- **Given** a record is selected for deactivation, **when** a valid reason is entered and Deactivate is confirmed, **then** the record becomes inactive while its collection and payment history stays available.

---

## Epic SCRUM-7: Green Leaf Collection

### SCRUM-13: Record green leaf weight for a smallholder (base story) · `Collector App` · Sprint 5
> As a **collector**, I want to **record the green leaf weight for each smallholder** so that **each supplier's delivered quantity is captured accurately**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Supplier ID/selection, measured weight, collection point, optional exception note | Collection record ID, date/time, collector ID, assigned route, factory, device/sync status | Select Supplier · Enter Weight · Save · Confirm · Next Supplier |

- **Given** a valid supplier is selected and a positive weight is entered, **when** the collector selects Save/Confirm, **then** a collection record is stored, linked to that supplier, route, factory and collection time.
- **Given** the weight is blank, zero or negative, **when** the collector attempts to save, **then** a validation message is shown and the invalid weight is not accepted.

### SCRUM-14: Save collections offline and synchronise later · `Collector App` · **Phase 2**
> As a **collector**, I want to **record collections when the network is unavailable and sync them later** so that **work can continue in areas with poor connectivity**.

Planned for the four months after the pilot, before the all-factory rollout. Must include secure local storage, pending-sync visibility, retry, duplicate prevention and recovery tests. Excluded from Phase 1 acceptance and Sprint 2 scope. Labels: `offline`, `phase-2`.

### SCRUM-15: View collection history and daily weight details · `Smallholder App` · Sprint 5
> As a **smallholder**, I want to **view my collection history and recorded weights** so that **I can check the quantities recorded for my deliveries**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Date range or month filter; optional record selection | Logged-in supplier ID, collection date/time, weight, route/point, record status | View History · Filter · View Details · Clear Filter |

- **Given** a smallholder is signed in, **when** they open Collection History, **then** only their own records are shown with dates and weights.
- **Given** the selected range has no records, **when** the filter is applied, **then** a no-records message is shown and no other supplier's data is displayed.

### SCRUM-29: Mark collection points visited or skipped · `Collector App` · labels `COL-04`, `must`
> As a **collector**, I want to **mark each assigned point as visited or skipped with a reason** so that **the factory can monitor route coverage and respond to missed collections**.

- **Given** a point is not visited, **when** the collector marks it skipped and selects a reason, **then** the status and reason are saved against the run.
- **Given** the collector is offline, **when** the status is saved, **then** it is queued and synced later without duplication *(Phase 2 behaviour)*.
- **Given** the record is synchronised, **when** the factory portal is refreshed, **then** the point status is visible.

### SCRUM-32: Provide daily factory collection dashboard · `Factory Portal` · Sprint 7 · `RPT-01`
> As a **factory manager**, I want to **view daily collection totals by factory, route and collector** so that **I can monitor operations without waiting for month end**.

- **Given** collection records exist, **when** the dashboard opens, **then** totals can be filtered by date, route and collector.
- **Given** offline records have not synced, **when** the dashboard is viewed, **then** pending data is clearly identified and totals are not shown as complete.

### SCRUM-33: Send in-app collection confirmation · `Smallholder App` · Sprint 5 · `NOT-01`
> As a **smallholder**, I want **an in-app confirmation after my leaf weight is recorded** so that **I know the collection was captured**.

- **Given** a collection is saved while online, **when** the record is committed, **then** an in-app confirmation is created.
- **Given** the collector is offline, **when** the record is saved locally, **then** the app shows a saved/pending-sync status and does not falsely show server delivery.

---

## Epic SCRUM-8: Quality Inspection and Deduction Management

### SCRUM-16: Record green leaf quality inspection · `Factory Portal` · Sprint 6
> As a **leaf officer**, I want to **record the quality inspection for an incoming lorry load** so that **findings are documented and traceable**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Lorry/load reference, route, inspection result, quality observations, issue reason/category | Inspection ID, factory, inspector ID, date/time, linked load/route | Create Inspection · Save Draft · Submit Inspection · View Load |

- **Given** a valid load is selected and mandatory details are entered, **when** Submit Inspection is selected, **then** the inspection is saved against the correct load with inspector and timestamp.
- **Given** required information is missing, **when** the user attempts to submit, **then** the missing fields are identified and submission is prevented.

### SCRUM-17: Calculate and record quality deductions · `Factory Portal` · Sprint 6
> As an **authorised leaf officer**, I want to **calculate and record quality deductions with a reason** so that **any reduction in accepted weight is transparent and auditable**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Load reference, supplier or load scope, deduction % or amount, reason, notes | Original weight, deduction quantity, accepted weight, user ID, timestamp, calculation version | Calculate · Preview Deduction · Save · Submit for Review (if approval is confirmed) |

- **Given** a valid load and an allowed deduction % are entered, **when** Calculate is selected, **then** the deduction and accepted weight are calculated with the configured rule and shown before saving.
- **Given** the % is outside the permitted range or the reason is missing, **when** the user attempts to save, **then** the entry is rejected with a validation message.

*Rule to confirm:* the current process applies one % to all suppliers on a lorry. Confirm whether this stays or supplier-specific deductions are needed (Q-02).

### SCRUM-18: Review and resolve a supplier quality dispute · `Factory Portal` · **Phase 2**
> As a **factory manager or authorised officer**, I want to **review and resolve a supplier's quality or deduction complaint** so that **disputes are handled consistently and the outcome is recorded**.

Excluded from the Matara pilot. Intake channels, roles, service expectations, investigation steps, status model and audit requirements must be confirmed first. Labels: `complaints`, `phase-2`.

---

## Epic SCRUM-9: Payment and Advance Management

### SCRUM-19: Maintain the monthly green leaf rate · `Factory Portal` · Sprint 6
> As an **authorised accounts user**, I want to **maintain the monthly rate** so that **earnings are calculated with the approved rate for that month**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Month, rate per kg, effective date, reference/approval note | Created/updated by, date/time, previous rate, status/history | Add Rate · Edit · Save · Confirm/Publish · Cancel |

- **Given** an authorised user enters a valid positive rate for a month, **when** Save is selected, **then** the rate is stored with user and timestamp.
- **Given** a rate already exists for that month, **when** a user tries to add another, **then** the system asks them to update or confirm a permitted revision instead of silently overwriting it.

### SCRUM-20: Calculate monthly smallholder earnings · `Factory Portal` · Sprint 6
> As an **accounts clerk**, I want to **calculate each smallholder's monthly earnings** so that **the amount payable can be reviewed before payment**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Supplier ID, payment month, calculation/preview request | Recorded weight, accepted weight, rate, advance/fertiliser balances, gross amount, adjustments, net amount | Select Supplier · Select Month · Calculate · Preview · Recalculate · Submit for Review |

- **Given** collection records, the rate and approved adjustments are available, **when** Calculate is selected, **then** an itemised calculation is shown for that supplier and month.
- **Given** source data is missing or the calculation is already final, **when** the user calculates or recalculates, **then** the missing data is identified or the permitted review process is required, and history is kept.

### SCRUM-21: Record and manage advances and fertiliser credits · `Factory Portal` · Backlog
> As an **authorised accounts clerk**, I want to **record and manage advances and fertiliser credits** so that **balances are included accurately in monthly settlement**.

| Inputs | Captured automatically | Actions |
|---|---|---|
| Supplier ID, type (advance/fertiliser), amount or quantity, date, reference, notes; approval decision if applicable | Transaction ID, entered-by user, timestamp, balance, status | Add Transaction · Save · Submit for Approval · Approve · Reject · View Ledger |

- **Given** valid supplier and transaction details, **when** Save is selected, **then** the transaction is added to the supplier's ledger and the balance updates.
- **Given** an approval step is configured, **when** an authorised approver approves or rejects, **then** the status updates with approver, decision and timestamp.

### SCRUM-22: View monthly payment statement · `Smallholder App` · Sprint 6
> As a **smallholder**, I want to **view my monthly payment statement** so that **I understand how my final payment was calculated**.

- **Given** a statement has been generated for the signed-in supplier, **when** they select the month, **then** the statement shows the calculation breakdown and payment status.
- **Given** no statement exists for that month, **when** the supplier requests it, **then** a status message is shown and no other supplier's statement is displayed.

### SCRUM-30: Prepare, review and approve the monthly payment run · `Factory Portal` · Sprint 6 · `PAY-04`
> As an **Accounts Officer**, I want to **prepare a monthly payment run for independent review and approval** so that **supplier payments are controlled and traceable**.

- **Given** the month's collection and credit data is available, **when** Accounts prepares the run, **then** totals are calculated and exceptions flagged.
- **Given** the run is prepared, **when** a different authorised user reviews it, **then** the review decision and timestamp are recorded.
- **Given** approval is complete, **when** the run is locked, **then** ordinary users cannot edit it.

### SCRUM-31: Generate monthly Tea Board purchase return · `Factory Portal` · Sprint 7 · `RPT-03`
> As an **authorised clerk**, I want to **generate the monthly purchase return in the current approved format** so that **LeafLine can report to the regulator accurately**.

- **Given** a reporting month is selected, **when** the report is generated, **then** the current approved Tea Board field mapping is used.
- **Given** required data is missing, **when** validation runs, **then** the missing fields are identified before export.
- **Given** the format changes, **when** an authorised administrator updates the mapping, **then** the new template version is retained.
