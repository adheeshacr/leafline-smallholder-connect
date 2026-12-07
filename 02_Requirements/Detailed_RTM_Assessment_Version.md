# Detailed Requirements Matrix (assessment-day version)

> **In plain words:** This is the earlier, more detailed requirements list from the assessment day. It is kept so you can see how the requirements changed over time. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

> **Version note.** This is the detailed matrix the team submitted on the assessment day (7 Nov 2026). It gives every requirement its own data and non-functional columns. It was later superseded by the [requirements baseline](Requirements_Baseline_and_Traceability.md) in the team's Confluence workspace. The main differences: **offline sync (SYN-01/02) and complaints are Phase 2**, not part of the Matara pilot; requirement IDs were reorganised (SUP, RTE, LRY, …); and lorry/load and advance-eligibility requirements were added. The matrix is kept here for its detail and to show how the requirements evolved.

Key areas from the [discovery mind map](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#a13-discovery-mind-map-and-stakeholder-identification) were traced down to numbered requirements. Every ID is referenced later in the user stories, scope, risk register and change request, so a decision can be followed from the client conversation to the backlog.

> **Notes:** MoSCoW shows the *proposed* release priority, not a signed client approval. Performance figures are initial design targets that must be tested and confirmed. A filterable copy is in [Detailed_RTM_Assessment_Version.csv](Detailed_RTM_Assessment_Version.csv).

**Summary:** 39 requirements across 12 areas · Must 32 · Should 5 · Could 2

| ID prefix | Area | Count |
|---|---|---|
| MST | Routes, Smallholder master data | 5 |
| COL | Collection | 6 |
| QLT | Quality | 4 |
| PAY | Earnings, Payment run | 6 |
| ADV | Advances | 4 |
| SHA | Smallholder app | 4 |
| SYN | Offline sync | 3 |
| RPT | Reporting | 3 |
| SEC | Security | 3 |
| NOT | Notifications | 1 |


### Smallholder master data

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| MST-01 | The system shall allow authorised staff to create a smallholder profile. | Supplier ID, name, NIC, address, GN division, phone, language, factory, route, collection points, payment method, status | Unique ID; required-field validation; role-based access | Must | ~6,000 smallholders; client answer Q1 |
| MST-02 | The system shall allow authorised staff to search and filter smallholders. | Name, phone, supplier ID, route, factory, status | Target search response under 3 s for 6,000 profiles | Must | Daily factory administration |
| MST-03 | The system shall support multiple collection points for one smallholder. | Supplier ID, collection point IDs, effective dates | No duplicate active link for the same supplier and point | Must | Client answer Q2 |
| MST-04 | The system shall deactivate a profile without deleting its history. | Status, reason, changed by, changed date | Audit history retained | Must | Historical payments and collections must remain (Q3: no exclusivity) |

### Routes

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| MST-05 | The system shall maintain factories, routes, collection points and collector assignments. | Factory, route, point, sequence, collector, effective dates | Supports 14–18 routes and 40–60 points per route | Must | Three-factory operating model |

### Collection

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| COL-01 | The collector app shall display the assigned route and ordered collection points. | Route, point sequence, assigned collector, run date | Route view available on supported mobile devices | Must | Collector app requirement |
| COL-02 | The collector app shall record a weight for each smallholder at a collection point and run. | Supplier, point, run, gross kg, timestamp, collector, entry method | Prevent duplicate record for same supplier/run/point unless an authorised correction | Must | Digital replacement for route books |
| COL-03 | The system shall send an in-app confirmation after a collection record is saved. | Collection ID, confirmation status, time, channel | When online, confirmation within 1 minute | Must | Builds trust; Q6 supports push/app |
| COL-04 | The collector shall mark a point as visited or skipped and give a reason for a skip. | Run, point, status, reason, time, collector | Portal updated when online; offline status queued | Must | Routes skipped in heavy rain go unreported; Q7 |
| COL-05 | The system shall allow a weight correction with a reason and preserve the original value. | Original kg, corrected kg, reason, user, timestamp | Full audit trail; permission-controlled | Must | Weight disputes and auditability |
| COL-06 | The system may receive weight directly from a supported Bluetooth scale. | Device ID, weight, timestamp, pairing status | Supported devices only; manual entry remains the fallback | Could | N7; vendor compatibility unproven |

### Quality

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| QLT-01 | A leaf officer shall record the quality deduction % for a lorry load with a reason. | Load ID, deduction %, reason code, officer, timestamp, optional photo | Reason mandatory; audit trail | Must | Client answer Q4 |
| QLT-02 | The system shall calculate each linked smallholder's net accepted weight using the load deduction %. | Gross kg, deduction %, net kg, load ID | Calculation reproducible; rounding rule to confirm | Must | Transparency; Q4 and Q5 |
| QLT-03 | The system may allow an authorised exception for an individual supplier if the client approves the rule. | Supplier ID, override %, reason, authoriser | Permission-controlled and audited | Should | Not confirmed; avoid assuming supplier-specific deductions (Q9) |
| QLT-04 | The system shall require manager approval for deductions or changes above an agreed threshold or after posting. | Threshold, approver, decision, timestamp | Segregation of duties | Should | Approval rule to confirm (Q10) |

### Earnings

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| PAY-01 | Accounts shall enter the monthly green leaf rate and an authorised manager shall approve it. | Month, factory, rate LKR/kg, entered by, approved by | Rate changes logged; only the approved rate used for final payment | Must | Rate set after the Colombo auction |
| PAY-02 | The smallholder app shall show estimated running earnings using the previous approved rate until the final rate is approved. | Net kg to date, estimate rate, estimate amount, label | Clearly labelled as an estimate; refreshes after each collection | Must | Assumption AS-04 |
| PAY-03 | The system shall calculate final monthly earnings as net kg × approved rate, less approved advance and fertiliser instalments. | Net kg, approved rate, advances, fertiliser deductions, adjustments | Consistent calculation; totals reconciled before release | Must | Replaces manual Excel calculation |

### Payment run

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| PAY-04 | The system shall support prepare, review, approve and lock steps for a monthly payment run. | Run ID, factory, month, preparer, reviewer, approver, status | Different users for each step; a locked run cannot be edited without a controlled reversal | Must | Proposed control; confirm Q11 |
| PAY-05 | The system shall record the payment method and outcome for cash and bank payments. | Supplier, amount, method, bank reference / cash receipt, status, date | Reconciliation and exception history | Must | 70% cash / 30% bank |
| PAY-06 | The system shall generate a monthly statement for each smallholder. | Gross kg, deductions, net kg, rate, earnings, advances, fertiliser, adjustments, paid amount | Printable and in-app format | Must | Monthly statement requirement |

### Advances

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| ADV-01 | Authorised staff shall record and approve an advance or fertiliser credit. | Type, amount, date, repayment plan, approver, balance | Audit trail; approval required | Must | Separate ledgers today |
| ADV-02 | The system should warn when a requested advance exceeds a configured limit. | Limit, current balance, requested amount | Configurable rule; never auto-approves | Should | Limit not yet confirmed (Q12) |
| ADV-03 | The system shall deduct approved instalments during payment calculation and keep a running balance. | Opening balance, instalment, amount deducted, closing balance | Reconciles to the payment run | Must | Supplier balance visibility |
| ADV-04 | A smallholder may submit an advance or fertiliser request if this feature is approved for release. | Request type, amount, notes, status | A request is not an approval; workflow required | Could | Smallholder request flow needs confirmation (Q8) |

### Smallholder app

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| SHA-01 | The smallholder shall sign in using an approved secure method and select a language. | Phone, OTP/session, language | Simple sign-in; security controls | Must | Proposed login; confirm identity verification |
| SHA-02 | The app shall show daily gross weight, deduction, reason, net weight and collection time. | Collection records | Same-day visibility once the record is synchronised | Must | Transparency objective |
| SHA-03 | The app shall show estimated running earnings and outstanding advances. | Net kg, estimate rate, balance | Estimate clearly distinguished from final payment | Must | Business need |
| SHA-04 | The app shall support Sinhala and Tamil; English may be a third language. | Translations, language preference | Readable fonts and large touch targets; tested with real users | Must | Older users; Tamil-speaking Ratnapura routes (Q17) |

### Offline sync

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| SYN-01 | The collector app shall save collection records locally when there is no signal. | Local record, sync ID, status | Data survives app restart and device reboot; local data protected | Must (pilot) | N3 monsoon connectivity; CR-01 |
| SYN-02 | The app shall synchronise queued records when connectivity returns without creating duplicates. | Sync ID, status, server ID, retry count | Idempotent sync; conflict rule defined and tested | Must (pilot) | Offline-first is a core field requirement |
| SYN-03 | The portal shall show records waiting to synchronise by collector and run. | Pending count, last sync, record IDs | Clear status and error message | Should | Operational monitoring |

### Reporting

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| RPT-01 | The portal shall show daily collection totals by factory, route and collector. | Date, factory, route, collector, kg, count | Target dashboard response under 5 s | Must | MD needs daily visibility |
| RPT-02 | The portal shall show expected versus visited and skipped collection points. | Route, expected points, visited, skipped, reason | Near real time when connected | Should | Missed-route problem |
| RPT-03 | The system shall prepare monthly Tea Board purchase return data in the approved format. | Month, factory, supplier and weight fields required by the current template | Format configurable where practical; validated with the Tea Board | Must | Manual returns today; N8 format may change |

### Security

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| SEC-01 | The system shall assign role-based permissions to collectors, leaf officers, clerks, Accounts, managers and administrators. | User, role, factory scope, permission | Least privilege; separate approval permissions | Must | Sensitive financial and operational records |
| SEC-02 | The system shall record an audit event for changes to weights, deductions, rates, advances and payments. | Old/new value, user, date/time, reason, entity | Audit records cannot be edited by ordinary users | Must | Disputes and payment control |
| SEC-03 | The system shall protect data in transit and sensitive bank details at rest. | Credentials, bank data, session data | Encryption and access controls; retention policy to confirm | Must | Financial data protection |

### Notifications

| Req ID | Functional requirement (system shall...) | Data requirements | Non-functional / control | MoSCoW | Justification / source |
|---|---|---|---|---|---|
| NOT-01 | The system shall send in-app/push notifications for collection confirmations and relevant status updates. | User, event, channel, delivery status | Retry and delivery status; SMS not assumed | Must | Client answer Q6; no SMS budget (N10) |

