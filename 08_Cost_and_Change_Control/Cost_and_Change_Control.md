# B5. Team and Agile Costing · B6. Change Control

> **In plain words:** This page works out what the project will cost, using each role's daily rate and how much of their time is needed, and compares it with the USD 110,000 limit. It also explains how requests to change the plan are handled, with a full worked example. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

Source: Confluence *Document 08 – Team, Budget and Change Control* (status: draft, pending resource, budget and client approval).

| | |
|---|---|
| Budget ceiling | **USD 110,000**, the maximum available, not a spending target |
| Phase 1 | Matara pilot, within 4 months |
| Phase 2 | Galle and Ratnapura rollout, within the following 4 months |
| Methodology | Agile Scrum: Jira for backlog and sprints, Confluence for requirements, decisions, risks and change requests |

---

## B5.1 Team and Agile ceremonies

| Activity | Frequency | Responsible |
|---|---|---|
| Daily Scrum | Daily | PM / Scrum team |
| Sprint planning | Every 2 weeks | PM / team |
| Sprint review | Every sprint | Team / stakeholders |
| Sprint retrospective | Every sprint | Scrum team |
| Requirements review | As required | BA / stakeholders |
| Risk review | Weekly | PM |
| Budget review | Every sprint | PM |
| Sponsor progress review | Every 2 weeks | PM / sponsor |

**Resource continuity (offline specialist risk, R06):** confirm the specialist's availability and handover date; assign a backup developer; run knowledge-transfer sessions; document offline storage, sync queues, retry logic, conflict handling and duplicate prevention; keep code review and technical documentation; **prepare repeatable offline sync test cases**; review the risk throughout Phase 2 planning. Offline sync must be implemented and tested in Phase 2 **before** the wider rollout.

---

## B5.2 Role-based cost estimate

**Formula:** Role cost = Daily rate × Allocation % × Working days.

**Assumptions:** 10 working days per sprint · Phase 1 ≈ 8 sprints (80 days) · Phase 2 ≈ 8 sprints (80 days) · allocations are proposed and need confirmation · **12% contingency** for this forecast · actuals to be reconciled with Jira and Finance records.

| Role | Daily rate (USD) | Phase 1 allocation | Phase 1 cost | Phase 2 allocation | Phase 2 cost |
|---|---:|---:|---:|---:|---:|
| Project Manager | 180 | 50% | 7,200 | 35% | 5,040 |
| Business Analyst | 160 | 75% | 9,600 | 40% | 5,120 |
| UI/UX Designer | 140 | 50% | 5,600 | 20% | 2,240 |
| **QA Engineer** | 110 | **75%** | 6,600 | **70%** | 6,160 |
| Senior Mobile Developer | 170 | 50% | 6,800 | 25% | 3,400 |
| Mobile Developer | 120 | 100% | 9,600 | 60% | 5,760 |
| Backend Developer | 140 | 100% | 11,200 | 50% | 5,600 |
| DevOps Engineer | 150 | 25% | 3,000 | 20% | 2,400 |
| **Total** | | | **59,600** | | **35,720** |

QA keeps a 70% allocation in Phase 2, in line with the offline sync, complaint and two-factory rollout testing in that phase.

### Cost per day, per sprint and per story point

| | Phase 1: Matara | Phase 2: wider rollout |
|---|---:|---:|
| Team cost per day | $745.00 | $446.50 |
| Cost per sprint (10 days) | $7,450 | $4,465 |
| Equivalent sprints | 8 | 8 |
| Total resource cost | $59,600 | $35,720 |
| Illustrative velocity | 25 pts / sprint | 25 pts / sprint |
| **Cost per story point** | **$298.00** | **$178.60** |

Cost per story point = sprint cost ÷ completed story points. The 25-point velocity is illustrative; the real figure is calculated once sprint spend and completed points are recorded.

### Forecast vs budget

| Component | USD |
|---|---:|
| Phase 1 resource cost | 59,600.00 |
| Phase 2 resource cost | 35,720.00 |
| **Total estimated resource cost** | **95,320.00** |
| Contingency, 12% of resource cost | 11,438.40 |
| **Resource forecast including contingency** | **106,758.40** |
| Budget ceiling | 110,000.00 |
| **Unallocated headroom before other costs** | **3,241.60** |

**Interpretation and recommendation.** The forecast fits under the ceiling, but with only **$3,241.60** of headroom, and that is before costs that are still unpriced: a Web Developer (no rate on the rate card), hosting and infrastructure, database and security services, software licences, bank API integration, push notification services, data migration effort, training and travel, and support and deployment. **This is therefore not yet the complete budget.** The PM must get estimates for these items and agree a single costing method and contingency with the sponsor before the cost baseline is approved. If the full forecast goes over the ceiling, the sponsor decides whether to fund it, reduce scope or re-phase.

> An earlier draft split the budget by percentage with a 9% contingency. The team replaced it with this rate-card model, and noted that the two contingency figures must not be combined.

### Budget monitoring

Approved cost baseline → record actual usage → compare actual vs budget **every sprint** → estimate cost to complete → monitor contingency use → escalate forecast overruns → assess the cost of change requests → update forecasts → keep cost and approval records.

**Headroom = Approved ceiling − Forecast total project cost** (resource + non-labour + committed costs + contingency).

---

## B6. Change Control

Change control protects the four-month pilot, the eight-month rollout and the budget ceiling from uncontrolled scope growth.

### Change request workflow

| Step | Activity | Responsibility |
|---|---|---|
| 1 | Submit change request | Client / stakeholder |
| 2 | Register and clarify | PM / BA |
| 3 | Analyse scope, cost, schedule and risk | BA / developers / **QA** |
| 4 | Identify options and recommendation | Project team |
| 5 | Submit impact analysis for approval | PM |
| 6 | Approve, reject or defer | Authorised sponsor |
| 7 | Update baselines and backlog | PM / BA |
| 8 | Implement the approved change | Development team |
| 9 | **Verify the change against acceptance criteria** | **QA / business users** |
| 10 | Record outcome and close | PM |

### Approval authority

| Change type | Approver |
|---|---|
| Major scope | Managing Director / authorised sponsor |
| Budget ceiling | Authorised sponsor / commercial authority |
| Major schedule | Project sponsor |
| Business rules | Relevant business owner, with sponsor approval |
| Quality deductions | Authorised factory quality approver |
| Payment and advance rules | Authorised finance approver |
| Technical change with no baseline impact | Technical Lead / PM within delegated authority |
| UAT acceptance | Authorised LeafLine business representatives |

### Change request CR-EX01: Include offline collection in the Matara pilot

| Field | Content |
|---|---|
| **ID / title** | CR-EX01: Include offline collection recording in Phase 1 |
| **Requested by** | Hypothetical client request (assessment example); status: example only, not submitted or approved |
| **Reason** | Some collection routes have weak or no signal; offline recording would reduce interruption to field work |
| **Current baseline** | Phase 1 is an online-only Matara pilot. Offline save and sync are scheduled for Phase 2, before the Galle and Ratnapura rollout |
| **Proposed change** | Bring offline recording and sync into the first four-month Matara pilot |

**Impact analysis**

| Area | Impact |
|---|---|
| Scope | Adds offline functionality to the pilot (SYN-01, SYN-02, SCRUM-14) |
| Cost | More development and test effort, to be estimated before approval |
| Schedule | May push back Phase 1 milestones |
| Resources | Needs offline mobile expertise, which is already a key-person risk (R06) |
| Quality | Requires sync, restart, conflict and duplicate-prevention testing |
| Risk | Higher implementation complexity and data-integrity risk |
| Dependencies | Offline storage, APIs, sync rules, technical design |

**Options**

| Option | Description | Trade-off |
|---|---|---|
| **1: Keep offline in Phase 2** | Continue with the online-only Matara pilot | Protects Phase 1 scope and date; less complexity in the pilot; more time for offline design and testing |
| 2: Include offline in Phase 1 | Revise scope; estimate extra resources, cost and testing | Possible cost increase and pilot slip; more integration and regression testing; other priorities pushed back |

**Recommendation: Option 1.** Keep the online-only Matara pilot and deliver offline in Phase 2, unless the authorised sponsor approves a revised baseline after reviewing the impact. Choose pilot routes with workable signal (Q-11).

**Baseline update if Option 2 were approved** (added for completeness): scope (B1.2 item 11 → Phase 1), requirements (SYN-01/02 → Phase 1), Jira (SCRUM-14 into Sprints 4–7 plus an offline spike), sprint plan and pilot date, cost forecast (extra senior mobile and QA effort from contingency), risk register (R01, R06), test scenarios and UAT, and stakeholder communication.

### Change request register

| CR ID | Change / proposal | Type | Impact | Status |
|---|---|---|---|---|
| CR-EX01 | Include offline sync in the Matara pilot | Hypothetical example | Scope, cost, schedule, quality | Example only (Option 1 recommended) |
| CR-01 | Retain offline support in Phase 2 | Existing release-planning record | Phase 2 resource and schedule planning | Sponsor confirmation pending |

### Change decision log fields

Change ID · request date · requester (name and role) · description · affected requirement · impact analysis · recommendation · decision · approved by · decision date · Jira reference · Confluence reference · status (Open / Approved / Rejected / Deferred / Closed).

After approval, the PM and BA update: scope and release classification, requirements and traceability, Jira issues and acceptance criteria, the sprint plan, budget and resources, the risk register, designs and wireframes, **test scenarios and UAT requirements**, and stakeholder communication.

---

## Project controls

| Control area | Monitoring approach | Owner |
|---|---|---|
| Scope | Requirements baseline and change control | PM / BA |
| Schedule | Jira sprint plans and milestones | PM |
| Budget | Actual vs forecast cost | PM |
| **Quality** | **Test results, defects and UAT evidence** | **QA** |
| Risks | Risk and issue reviews | PM |
| Resources | Allocation, availability, knowledge transfer | PM / Technical Lead |
| Stakeholders | Progress reviews and approval records | PM / BA |

**Pending confirmations:** final team assignments · rates and allocations · Web Developer cost · hosting and non-labour costs · final contingency · actual story points and velocity · change approval authority · bank integration scope and cost · Phase 2 delivery capacity · final cost baseline.
