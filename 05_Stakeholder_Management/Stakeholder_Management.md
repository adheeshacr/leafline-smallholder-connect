# B2. Stakeholder Management

> **In plain words:** A project only succeeds if the right people are involved at the right time. This page lists everyone affected by the project, how much influence and interest each has, how and how often we keep them informed, who approves which decisions, and how problems are escalated. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

---

## Project team and responsibilities

| Team member | Role | Main responsibilities |
|---|---|---|
| Chamith Dharmarathna | Project Manager | Plan work, manage time and budget, follow up decisions, manage risks, organise meetings, report progress, change control |
| Samadhi Kodithuwakku | Business Analyst | Understand current work, elicit and document requirements, map processes, maintain decisions, validate the solution against business needs |
| Senema Kodikara | UI/UX Designer | User research, low-fidelity wireframes, usability testing, language and accessibility needs |
| Nethmi Piyasiri | Mobile Developer | Smallholder and collector apps, API integration, ER model technical review, Phase 2 offline sync |
| **Adheesha Rathnasinghe** | **QA Engineer** | Test planning, requirements testability review, acceptance scenarios, functional and integration testing (including offline behaviour and payment calculations), defect management, UAT support and release verification |

**Additional roles needed** (allocation and cost to confirm): Senior Mobile Developer / Technical Lead (offline specialist), Backend/API Developer, Web Developer, DevOps/Security Engineer, part-time Database Engineer, plus business roles: Factory Quality Lead, Finance Head, factory UAT representatives, smallholder and collector representatives.

---

## B2.1 Stakeholder Register

| Stakeholder | Type | Interest / impact | Influence | Engagement |
|---|---|---|---|---|
| Managing Director / sponsor | Internal | Business outcomes, budget, scope, factory adoption | High | Manage closely: decision and approval reviews |
| Matara Factory Manager | Internal | Phase 1 pilot operations and readiness | High | Manage closely: frequent process and pilot reviews |
| Galle and Ratnapura Factory Managers | Internal | Local process fit and Phase 2 rollout readiness | High | Manage closely: direct input and written validation before rollout |
| Leaf officers / quality checkers | Internal | Inspection, deductions and approvals | Medium–High | Process walkthroughs, rule validation, UAT |
| Clerks, Accounts and Finance Head | Internal | Rates, advances, payment runs, reconciliation, statements | High | Manage closely: worked examples and approval tests |
| Collectors and union representative | External (contracted) / representative | Daily usability, route work, devices, privacy | Medium–High | Consult early; field observation; open discussion about location data |
| Smallholders | External | Collection visibility, deductions, earnings, payments | Medium | Keep informed; usability testing and pilot feedback |
| Sri Lanka Tea Board | External regulator | Monthly return format and required data | Medium | Keep satisfied: validate the current return format |
| Bank, push provider, scale and moisture-machine suppliers | External | Interface access, service limits, device compatibility, cost | Medium | Keep satisfied: confirm technical and commercial dependencies |

---

## B2.2 Power-Interest Grid

```mermaid
quadrantChart
    title Stakeholder power vs interest (initial assessment)
    x-axis Low interest --> High interest
    y-axis Low power --> High power
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed and involve
    Managing Director: [0.8, 0.93]
    Matara Manager: [0.75, 0.84]
    Finance Head: [0.66, 0.76]
    Galle Manager: [0.58, 0.7]
    Ratnapura Manager: [0.62, 0.64]
    Bank: [0.3, 0.82]
    Tea Board: [0.18, 0.7]
    Senior approvers: [0.36, 0.6]
    Smallholders: [0.85, 0.14]
    Collectors: [0.78, 0.26]
    Union rep: [0.68, 0.4]
    Leaf officers: [0.82, 0.36]
    Clerks and Accounts: [0.72, 0.18]
    Non-pilot factory users: [0.2, 0.2]
```

| Quadrant | Stakeholders | Approach |
|---|---|---|
| **High power / high interest: Manage closely** | Managing Director, Matara Manager, Galle and Ratnapura Managers, Finance Head | Frequent direct engagement, decisions, approvals and escalation |
| **High power / lower day-to-day interest: Keep satisfied** | Bank decision-makers, Tea Board contacts, senior business approvers | Targeted updates and early dependency confirmation |
| **Lower power / high interest: Keep informed and involve** | Smallholders, collectors, union representative, leaf officers, clerks and Accounts users | Workshops, demonstrations, training, feedback and UAT |
| **Lower power / lower interest: Monitor** | Other indirectly affected groups; non-pilot factory users until Phase 2 preparation | Updates at milestones and before rollout |

> Power and interest are initial assessments, not fixed facts. The grid is revisited after stakeholder interviews and when the rollout moves from Matara to Galle and Ratnapura.

### Stakeholders expected to move

| Stakeholder | Expected movement | Why | Action |
|---|---|---|---|
| Galle Factory Manager | Low engagement now → fully engaged | Has missed both workshops (I02), but interest will rise sharply when the Phase 2 Galle rollout affects their staff and routes | Follow-up meeting now; record outstanding requirements; written validation before rollout |
| Bank | Keep satisfied → Manage closely | Involvement grows during bulk-payment integration and testing | Request API documents and test access early (I01) |
| Collectors' union representative | Keep informed → higher influence | Collector app adoption depends on their agreement (N6) | Consult before collector requirements are approved (Q-12) |

---

## B2.3 Communication Plan

| Communication | Audience | Frequency | Owner | Record kept |
|---|---|---|---|---|
| Team stand-up | Project team | Daily / agreed working days | Chamith (PM) | Tasks, blockers, next steps |
| Client progress review | Sponsor and factory managers | Fortnightly | Chamith (PM) | Progress, decisions, risks |
| Requirements workshop | BA, factory staff, collectors, Finance, Quality | As needed in discovery and design | Samadhi (BA) | Questions, answers, approval status |
| Design review | Users, BA, UI/UX, developers | At each major screen or process review | Senema (UI/UX) | Feedback and agreed changes |
| **Test review** | Team and business users | Each test cycle | **Adheesha (QA)** | Test results and open defects |
| Risk review | Project team and sponsor | Weekly; urgent risks immediately | Chamith (PM) | Risk owner, action, status |
| Pilot user update | Matara collectors and smallholders | Before and during the pilot | Factory lead / BA | Training, notices, feedback |

---

## Decisions and escalation

### Approval responsibilities

| Decision area | Approver |
|---|---|
| Major scope and requirement changes | Managing Director / sponsor |
| Budget and timeline changes | Managing Director / sponsor |
| Quality inspection and deduction rules | Factory Quality Lead / authorised approver |
| Monthly green leaf rates | Finance Head / authorised approver |
| Advance requests and payments | Finance Head |
| Monthly payment run approval | Authorised finance approver |
| Matara pilot operational readiness | Matara Factory Manager |
| UAT acceptance | Authorised LeafLine business representatives |
| Technical implementation decisions | IT Technical Lead, within approved scope |

### Escalation process

1. **Identify:** the team member records the issue or decision needed.
2. **Report:** the PM is informed with details and potential impact.
3. **Assess:** the PM works with the BA and the relevant team to evaluate impact and options.
4. **Escalate:** scope, budget, timeline, payment or privacy decisions go to the sponsor.
5. **Approve:** the authorised stakeholder confirms the decision.
6. **Update:** the decision is recorded in Confluence and the related Jira tasks, requirements, risks and plans are updated.

Every workshop or approval records the date, participants, purpose, questions, confirmed answers, decisions, action owner and due date. Stakeholder statements are kept separate from team assumptions.
