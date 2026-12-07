# B3. Risk Management

> **In plain words:** This page covers what could go wrong and what we'll do about it. Things that *might* happen (risks) are scored for how likely they are and how serious they would be, and each has an owner and an action plan. Things that have *already* gone wrong (issues) are tracked separately. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

This is the team's risk and issue register (Confluence *Document 06 – Risk and Issue Register*). It covers the Smallholder App, Collector App and Factory Portal. **Risks** (uncertain future events), **issues** (problems that have already happened) and **assumptions** are kept separately so each is handled the right way.

---

## B3.1 Status note classification (N1–N10)

| Note | Summary | Classification | Reasoning | Carried to |
|---|---|---|---|---|
| N1 | Bank hasn't shared API documentation for bulk payment files | **Issue** | It has already happened and is blocking the payment integration design | I01; risk R08 |
| N2 | Most collectors are *believed* to own a suitable Android phone | **Assumption** | A belief, not verified; treated as true for planning until a device survey confirms it | AS-07; risk R02 |
| N3 | Ratnapura signal may drop completely in the monsoon | **Risk** | A future, uncertain event; addressed by Phase 2 offline sync before the Ratnapura rollout | SYN-01/02; risk R01 |
| N4 | The Galle factory manager has missed both requirements workshops | **Issue** | It has already happened; Galle requirements may be incomplete | I02 |
| N5 | The MD expects most smallholders to move from cash to bank within a year | **Assumption** | An expectation, not a decision; both payment methods are supported until it is validated | Risk R09 |
| N6 | The union says collectors will refuse any app that tracks location | **Risk** | A stated position that could become refusal to adopt; handled by excluding continuous GPS | Scope item 16; Q-12 |
| N7 | The Bluetooth scale vendor has only tested with recent Android versions | **Risk** | Scales may fail on collectors' devices; handled by keeping Bluetooth out until approved | Scope item 14; Q-08 |
| N8 | The Tea Board may change the return format next year | **Risk** | A possible future change causing report rework | Risk R07 |
| N9 | Our only offline-first developer has been approached by another company | **Risk** | Possible loss of a key skill; not yet an issue because the developer hasn't left | Risk R06 |
| N10 | SMS charges weren't included in the approved budget | **Risk** | Cost overrun if SMS were assumed; handled by excluding SMS from scope | Scope item 15; risk R10 |

**Result:** 6 risks · 2 issues · 2 assumptions. Several notes were handled by a **scope decision** rather than only a mitigation (N6 → no GPS, N7 → no Bluetooth until approved, N10 → no SMS).

---

## B3.2 Risk assessment criteria

**Risk score = Probability × Impact**, each scored on a five-level scale.

| Score | Probability | Impact |
|---|---|---|
| 1 – Very Low | Very unlikely | Negligible effect on objectives |
| 2 – Low | Unlikely | Minor disruption, easily managed |
| 3 – Medium | May occur | Noticeable effect on delivery or operations |
| 4 – High | Likely | Significant effect on cost, schedule, quality or adoption |
| 5 – Very High | Almost certain | Severe; may threaten a major objective |

| Score | Priority zone | Required attention |
|---|---|---|
| 1–4 | Low | Monitor in regular reviews |
| 5–9 | Medium | Plan and monitor responses |
| 10–16 | High | Prioritise mitigation; review regularly |
| 17–25 | Critical | Immediate attention from project leadership |

### Heat map

| Probability ↓ / Impact → | 1 Very Low | 2 Low | 3 Medium | 4 High | 5 Very High |
|---|---|---|---|---|---|
| **5 Very High** | · | · | · | · | · |
| **4 High** | · | · | R10 | R05, R08 | R01 |
| **3 Medium** | · | · | R07, R09 | R02, R04, R06 | R03 |
| **2 Low** | · | · | · | · | · |
| **1 Very Low** | · | · | · | · | · |

---

## B3.3 Risk register

**10 risks** · Critical 1 · High 7 · Medium 2. A filterable copy is in [Risk_Register.csv](Risk_Register.csv).

| ID | Risk | Category | Probability | Impact | Score | Priority zone | Response | Mitigation and contingency | Owner |
|---|---|---|---|---|---|---|---|---|---|
| R01 | Complaint management and offline saving/synchronisation are planned Phase 2 features. Neither is built yet or included in the Matara pilot. | Technical | 4 – High | 5 – Very High | 20 | Critical | Reduce | Request a demonstration, test cases, defect list and code review. Mark complete only after agreed acceptance checks pass. | QA + PM |
| R05 | Smallholders may not have smartphones or strong digital skills. | User adoption | 4 – High | 4 – High | 16 | High | Reduce | Test with different users, use simple language, provide an assisted or alternative channel. | UI/UX Designer / BA |
| R08 | Bank API documents have not been shared. | External / integration | 4 – High | 4 – High | 16 | High | Reduce | Request documents and test access early; keep a safe manual bank-file or recorded-transfer fallback, subject to Finance approval. | PM + Backend Development Lead |
| R03 | Collectors manually enter weights from hand-held spring scales. Wrong readings or typing errors could cause inaccurate records and payment disputes. | Operational | 3 – Medium | 5 – Very High | 15 | High | Reduce | Clear weight-entry screens, validation, confirmation, and auditable corrections with a dispute process. | BA + Mobile Development Lead |
| R02 | Collectors may not all have supported Android phones. | Technical / Operational | 3 – Medium | 4 – High | 12 | High | Reduce | Survey devices before the pilot; test minimum supported models; agree a replacement or assisted process. | PM / Mobile Development Lead |
| R04 | Poor-quality existing records may cause inaccurate farmer, route or payment data during migration. | Data | 3 – Medium | 4 – High | 12 | High | Reduce | Identify required records and the migration period, validate data, reconcile imports, get staff approval. | Data Migration Lead / Office Accounts Lead |
| R06 | The developer who knows offline mode has received an offer from another company. | Resource | 3 – Medium | 4 – High | 12 | High | Reduce | Discuss retention and availability now; pair a second developer; document design, set-up, sync rules and known defects; code review and handover; at least two people able to support offline work; backup delivery plan. | Project Manager |
| R10 | Push notification costs or delivery limits may affect budget or timely delivery. SMS is excluded from scope. | Financial / operational | 4 – High | 3 – Medium | 12 | High | Reduce | Confirm push requirements, volume and pricing; keep SMS out of scope. | PM / Finance Lead |
| R07 | The Tea Board return format may change next year. | External / regulatory | 3 – Medium | 3 – Medium | 9 | Medium | Reduce | Get the current template and design report fields so they can change without altering collection records. | BA / Factory Accounts Lead |
| R09 | Low digital adoption or continued cash preference may prevent expected benefits and bank-transfer targets. | Business / adoption | 3 – Medium | 3 – Medium | 9 | Medium | Reduce | Explain benefits and demonstrate; keep a practical cash process during transition; monitor usage, feedback and payment preferences before changing payment methods. | PM / Factory Managers |

> **R01 is the only Critical risk.** It exists to stop unbuilt features being reported as delivered. **QA and the PM jointly own it**: Phase 2 items are only marked complete after a demonstration, test cases, a defect list and a code review, with agreed acceptance checks passed.

---

## B3.4 Issue register

| ID | Existing issue | Source | Impact | Required action | Owner | Status |
|---|---|---|---|---|---|---|
| I01 | The bank hasn't shared API documentation for bulk payment files | N1 | Payment integration design is waiting; integration schedule may slip | Contact the bank, request documents and an expected date; track as a dependency | PM / Backend Development Lead | Open |
| I02 | The Galle factory manager has missed both requirements workshops | N4 | Galle requirements may be incomplete, raising the chance of wrong assumptions in development and rollout | Arrange a follow-up meeting; record outstanding requirements; get confirmation before the Galle rollout | PM / BA | Open |

---

## B3.5 Immediate actions for the offline developer risk (R06)

1. The PM speaks with the developer to understand likely availability and transition risk.
2. Identify a second developer who can take over the offline work.
3. Run paired sessions on local storage, sync queue, retry, duplicate prevention and error recovery.
4. Document architecture, set-up steps, test data, known issues and release steps in the team space.
5. **QA prepares repeatable offline test cases and keeps the evidence.**
6. Review the risk at every team meeting until two developers can independently support the feature.

