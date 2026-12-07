# Lessons Learned and Retrospective

> **In plain words:** This page looks back at the project: how the plan improved after the assessment day, what worked well, what I was responsible for as QA Engineer, what is still open, and what I would carry into a real project. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

A short, honest review of the engagement: how the plan changed between the assessment day and the Confluence baseline, what worked, what is still open, and what I would take into a real project as a QA Engineer.

---

## How the plan evolved

On the assessment day (7 Nov 2026) the group report was written quickly in Google Docs. Over the next sprint the team rebuilt it as eight Confluence documents and a Jira backlog. Reviewing the two versions side by side shows real project decisions being revisited.

| Topic | Assessment-day report | Confluence / Jira baseline | Why it changed |
|---|---|---|---|
| Offline sync | Recommended moving it **into** the Matara MVP | Kept in **Phase 2**; the request is recorded as CR-EX01 with Option 1 (retain) recommended | Protects the 4-month pilot; the only offline-capable developer may leave (R06); pilot routes can be chosen with workable signal |
| Complaints | In scope with a basic flow | Phase 2 | Workflow, roles and service levels weren't confirmed |
| Requirements | 39 requirements with per-row data and NFR columns | 30 requirements with release phase, plus separate data, quality and rule sections | Added lorry/load and advance-eligibility requirements found in discovery; organised by release |
| Risk scoring | Single rating per risk | 5-level probability × impact score, priority zones and a separate issue register | A consistent scoring method makes priorities defensible |
| Costing | Percentage split of the budget, 9% contingency | Rate-card model: $95,320 + 12% = $106,758 against a $110k ceiling | The brief's rate card gives a bottom-up forecast; the model also showed how little headroom is left |
| Open questions | Numbered by meeting order | Register Q-01 to Q-12 with owners and status | Questions are tracked until an authorised answer is recorded |

---

## What worked well

| Practice | Why it mattered |
|---|---|
| **Separating facts from examples** | Figures heard in discovery (10% deduction, 60% advance limit, Rs. 50/kg) were logged as *examples to confirm*, so no one builds a disputed financial rule as if it were agreed |
| **Honest delivery status** | Every document states that no features are built yet and Sprint 2 is design-only. No velocity is inferred from analysis sprints |
| **Phase boundaries applied everywhere** | Phase 1 / Phase 2 is applied consistently across requirements, stories, scope, wireframes, the ERD, the risk register and the sprint plan |
| **Scope decisions as risk responses** | N6 → no GPS, N7 → no Bluetooth until approved, N10 → no SMS. Removing a risk's cause is often cheaper than mitigating it |
| **Segregation of duties designed in** | Deductions, rates, advances and payment runs each have separate prepare and approve roles, reflected in the ERD status fields and approver columns |
| **Designing for real users** | Sinhala and Tamil, older smallholders, users without smartphones, estimates labelled "pending", and a clear "record NOT saved" state when offline |

## My contribution as QA Engineer

- **Owned epic SCRUM-6, Smallholder Management.** This is the master-data epic: create, view and list, update and deactivate, with role-restricted access to personal and banking data.
- **Owned SCRUM-35:** review the Phase 1 requirements, workflows and designs for **testability**, and prepare positive and negative acceptance scenarios for supplier records, online collection, load quality and deductions, earnings, payment runs, statements, role-based access and audit history.
- **Co-owned the only Critical risk (R01)** with the PM. Phase 2 features are marked complete only after a demonstration, test cases, a defect list, code review and agreed acceptance checks.
- **Owns the test review** in the communication plan (each test cycle, results and open defects), the **Quality** project control (test results, defects, UAT evidence), and the **verify** step of change control.
- **Assigned to prepare repeatable offline test cases** as part of the R06 key-person mitigation, so offline behaviour can be checked the same way whoever builds it.

## What is still open

| Item | Next step |
|---|---|
| Client answers for Q-01 to Q-12 | Rule workshops with the Quality Lead and Finance Head, using worked examples |
| Story points and velocity | Planning poker on the full backlog; replace the illustrative 25 points per sprint with real data |
| Non-labour costs | Price hosting, licences, Web Developer, bank and push services before the budget baseline |
| Jira dashboard | Configure the designed gadgets as a dashboard for the sponsor |
| Pilot success measures | Agree measurable targets with the sponsor and Matara Manager; don't invent them |

## What I would take into a real project

1. **Test the requirements before the code exists.** Reviewing for testability in the design sprint surfaces the ambiguous rules (official weight, deduction allocation, advance limits) while they are still cheap to fix.
2. **Treat "not built yet" as a risk to manage.** R01 makes sure unbuilt features cannot be reported as done, because completion needs QA evidence.
3. **Write negative scenarios for financial rules first.** Double deductions, recalculating a finalised payment, and seeing another supplier's data are where trust is lost.
4. **Book the hard-to-reach stakeholder early.** The Galle Manager's absence (I02) was predictable; a short one-to-one costs less than late rework.
