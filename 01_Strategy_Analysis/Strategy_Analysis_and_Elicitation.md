# A1. Strategy Analysis and Elicitation

> **In plain words:** Before deciding what to build, we needed to understand the business: how things work today, what is going wrong, why the company wants to change now, and who would benefit. This page also shows how we planned to gather information from each group of people, the questions we asked the client and what changed as a result, the questions still waiting for an answer, and the things we assumed but still had to check. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

This section sets out why the change is happening, before any requirements are written. It covers how we planned to elicit information, how we mapped the problem space, and how every client answer and assumption was logged so it could be traced into requirements, scope and risk.

---

## A1.1 Current State, Future State and Business Need

### Current state

LeafLine runs three factories (Galle, Matara, Ratnapura). It works with about 6,000 smallholders and 48 contracted collectors, and collects about 2 million kg of green leaf a month across 14–18 routes per factory and 40–60 collection points per route.

- Collectors weigh leaf with hand-held spring scales and write the weight in the **passbook** and the **route book**.
- A leaf officer inspects each lorry load and records **one deduction percentage for the whole load**. That percentage is applied to every smallholder on the lorry.
- Clerks retype route books into **Excel** at the start of each month.
- The monthly rate is set after the Colombo auction, and Accounts calculates payments using the approved rate.
- Smallholders are paid around the 10th of the next month, **~70% in cash envelopes** and ~30% by bank transfer.
- **Advances and fertiliser credit** are kept in separate manual ledgers.
- **Tea Board** monthly returns are prepared by hand.

Discovery sessions added operational detail the brief did not contain:

- Lorries have a **capacity limit**. When a lorry is full, another lorry or loader may be needed, and a load may be **handed over between collectors**. Route records and responsibility must stay clear when this happens.
- At the factory the lorry passes the **weighbridge** before the unloading bay. Which weight is official for payment (collector scale, weighbridge or both) is still open.
- Quality checks may cover **leaf standard** (e.g. two leaves and a bud), **moisture** (measured by machine) and **leaf damage %**.
- A proposed **advance rule** came up: eligibility based on the previous **six months of supply** and a limit of **60%** of an income basis, with **Finance Head approval**. This is not yet an approved rule.

### Main problems

| Problem | Effect on the business |
|---|---|
| Weights are recorded in two handwritten places | Passbook and route book can differ, and disputes are hard to investigate |
| Quality deduction is not visible to each smallholder | Smallholders cannot see how their accepted weight was calculated |
| Earnings are not visible during the month | Smallholders only see the final amount when they are paid |
| Clerks re-enter paper records into Excel | Extra work, delays and typing errors |
| Skipped collection points are not reported | Leaf may be lost, and smallholders don't know a route was missed |
| Advances and fertiliser credit are kept separately | Balances are hard to reconcile with monthly payments |
| Most payments are cash | Cash handling and reconciliation need manual controls |
| Reports are prepared manually | Management has little daily visibility, and Tea Board reporting takes effort |
| Routes, points, lorry capacity and handovers aren't consistently defined | Hard to know which point was visited or missed, or who is responsible for a load |
| No complaint channel | Smallholders have no clear way to raise and follow an issue |

**Business outcome:** green leaf intake is down **about 8%** this year, and some smallholders are selling to a competing factory.

### Business need and drivers for change

LeafLine needs **one connected platform** that makes collection, quality deductions, earnings and payments accurate and visible across all three factories.

| Driver | Evidence from the scenario |
|---|---|
| Top-down / strategic | The MD wants smallholders to trust the company's records and wants to see what's happening on every route without waiting for month end |
| Bottom-up / operational | Collectors, leaf officers and clerks rely on paper and manual re-entry. Disputes and missed collections disrupt daily work |
| Middle management | Factory managers need consistent information on collection performance, quality and payments |
| External | Smallholders can move to competitors. The Tea Board requires monthly returns. The bank, notification provider and scale vendor create integration dependencies |

### Future state

| Solution component | Main capabilities |
|---|---|
| **Smallholder mobile app** | Daily gross weight, deduction % and reason, net accepted weight, estimated running earnings, outstanding advances, monthly statements, and advance requests. Complaint submission and tracking come in Phase 2 |
| **Collector mobile app** | Assigned route and collection points, record each smallholder's weight, mark a point visited or skipped with a reason, issue an in-app confirmation. **Phase 1 (Matara pilot) is online-only.** Offline save and sync come in Phase 2, before the all-factory rollout |
| **Factory web portal** | Manage smallholders, routes, points, collectors and lorries; record weighbridge and load information; record quality inspection and load-level deductions; manage rates, advances and fertiliser credit; prepare, review and approve payment runs; produce operational and Tea Board reports |

**Release baseline (agreed in the team's Confluence workspace):**

| Phase | Window | Content |
|---|---|---|
| Phase 1: Matara pilot | First 4 months | Online-only collection, load and quality records, smallholder visibility, rates, payments, advances, statements, reports, roles and audit |
| Phase 2: Galle and Ratnapura rollout | Following 4 months | Offline save and sync, complaint and dispute handling, rollout to the other two factories |
| Excluded | – | SMS notifications, continuous GPS tracking; bank API and Bluetooth scales only after approval |

### Expected stakeholder value

| Stakeholder | Expected value |
|---|---|
| Managing Director | Visibility across factories, records people trust, better decisions |
| Factory managers | Daily route and collection status, fewer disputes, better control of local operations |
| Leaf officers | Clear inspection and deduction records with a traceable reason and approval history |
| Clerks and Accounts | Less re-entry, consistent balances, controlled payment runs, easier reporting |
| Collectors | Simpler weight entry, route information, offline working |
| Smallholders | Same-day collection information, visible deductions, estimated earnings, monthly statements |
| Tea Board | More accurate and consistent monthly purchase returns |

### Capability changes

- **Process:** replace paper capture and manual Excel re-entry with digital collection and payment records.
- **People:** train collectors, leaf officers, clerks, Accounts, managers and smallholder representatives.
- **Technology:** two mobile apps, a factory web portal and a central database with role-based access and audit history.
- **Information:** shared records for smallholders, routes, collections, quality deductions, rates, advances, payments and reports.

---

## A1.2 Elicitation Plan

The plan combines **qualitative** techniques (to understand decisions, exceptions and concerns) with **quantitative** techniques (to measure volume, frequency, device access and connectivity). One-to-one interviews are used for decision-makers and sensitive topics. Workshops are used where a shared process view is needed.

| Stakeholder | Technique | Type | Why this technique / what we expect to learn | When |
|---|---|---|---|---|
| Managing Director | Interview; decision workshop | Qualitative | Business goals, success measures, scope priorities, budget, governance and approval authority | Initiation, then fortnightly |
| Matara Factory Manager | Interview; process workshop; observation; prototype review | Qualitative | Pilot routes, collection and payment steps, local exceptions, user roles, pilot acceptance criteria | Discovery and throughout the pilot |
| Galle Factory Manager | Short structured interview; follow-up workshop; async questionnaire if needed | Qualitative | Factory differences, rollout readiness, follow-up on missed workshops. *Low attendance must not be read as low interest* | Early discovery, before Galle design sign-off |
| Ratnapura Factory Manager | Interview; route observation; connectivity review | Qualitative + quantitative | Weak-signal areas, language needs (Tamil routes), route variations, offline acceptance criteria | Discovery, before rollout |
| Leaf officers | Interview; observation; sample inspection review; prototype test | Qualitative | How quality is assessed, who records and approves deductions, reason codes, overrides, dispute handling | Discovery and design |
| Clerks and Accounts | Task analysis; document review; calculation walkthrough; UAT | Qualitative + quantitative | Existing Excel and ledger fields, monthly calculation, advance and fertiliser reconciliation, payment approvals, reporting | Discovery, design and UAT |
| Collectors | Field observation; short survey; usability test | Qualitative + quantitative | Route workflow, scale use, phone and device access, offline needs, arrival confirmation, privacy concerns | Discovery and pilot preparation |
| Collectors' union representative | Consultation meeting; privacy impact discussion | Qualitative | Acceptable route and visit confirmation, data collection boundaries, access and retention | Before collector tracking requirements are approved |
| Smallholders | Interviews; simple survey; prototype testing | Qualitative + quantitative | Language, smartphone access, digital literacy, preferred channel, trust and statement needs | Discovery and pilot |
| Sri Lanka Tea Board | Regulatory and document review; confirmation meeting | Qualitative | Current return format, mandatory fields, submission timing, how format changes are notified | Before reporting design |
| Partner bank | Technical workshop; API and document review | Qualitative + technical | API availability, bulk payment format, security, test environment, failed payment handling, fees | Before committing to the integration |
| Bluetooth scale vendor | Compatibility review; device test | Technical | Supported Android versions, pairing, data format, device cost and support | Only if scale integration is approved |
| SMS / push provider | Service review; pricing confirmation | Technical + quantitative | Channels, cost, volume limits, support | Before notification scope and budget sign-off |
| Delivery team | Backlog refinement; technical spikes; design review | Qualitative + technical | Architecture, dependencies, estimates, risks, test strategy, release readiness | Throughout |

### Discovery activity plan and sequence

| Activity | Participants / source | Information to collect | Output / evidence |
|---|---|---|---|
| Document and record review | Project brief, passbooks, route books, Excel sheets, payment and advance records | Current fields, calculations, reports, exceptions, hand-offs | Document inventory, field list, questions |
| Process interviews and walkthroughs | Matara Factory Manager, leaf officers, clerks, Accounts | Collection, weighbridge, inspection, deductions, rate, payment and advance processes | Validated as-is steps, roles and exceptions |
| Field observation | Collectors, smallholder representatives, union representative | Route sequence, point visits, weighing, device use, connectivity, privacy | Observation notes and user needs |
| Focused rule workshops | Quality Lead, Finance Head, factory managers, BA | Quality thresholds, deduction allocation, official weight, advance eligibility, approvals, repayment | Decision log and worked examples |
| Prototype and requirements review | Smallholders, collectors, office users, QA, UI/UX, developers | Screen comprehension, data visibility, usability, acceptance criteria | Feedback log, revised requirements, sign-off |
| External confirmation | Bank, Sri Lanka Tea Board, notification provider | Bank file/API constraints, Tea Board format, push service limits and cost | External dependency register |

**Sequence:** review records → interview and observe → map the current process → log questions and assumptions → validate the proposed process → approve requirements and scope. Matara is the Phase 1 focus; Galle and Ratnapura input is required before the Phase 2 rollout.

---

## A1.3 Discovery Mind Map and Stakeholder Identification

![Requirements mind map](diagrams/requirements_mind_map.png)

*Requirements mind map (draft v0.1). Phase 1 branches sit around the centre; Phase 2 and excluded items are separated at the bottom; orange text marks items pending client confirmation.*

| Main branch | Sub-areas to explore |
|---|---|
| 1. Smallholder management | Registration; identity and contact details; multiple collection points; language; payment preference; status; access and support |
| 2. Green leaf collection | Factories; routes; collection runs; collection points; collector assignment; weight capture; confirmation; skipped points; offline sync |
| 3. Quality management | Lorry-load inspection; deduction %; reason code; evidence or photo if approved; per-smallholder net weight; override; review; dispute |
| 4. Payments and advances | Monthly rate; estimated earnings; final earnings; advances; fertiliser credit; repayment; payment run; cash or bank; statement |
| 5. Communication and support | App notifications; complaints; status updates; training; language; users without smartphones |
| 6. Factory operations | User roles; approvals; audit trail; data correction; route coverage; factory-specific configuration |
| 7. Reporting and compliance | Daily, weekly and monthly dashboards; route coverage; supplier balances; payment reports; Tea Board monthly returns |

### Stakeholder identification

| Internal to LeafLine | External to LeafLine |
|---|---|
| Managing Director / sponsor | Smallholders |
| Galle, Matara and Ratnapura factory managers | Contracted collectors |
| Leaf officers | Collectors' union representative |
| Office clerks and Accounts team | Sri Lanka Tea Board |
| | Partner bank, SMS gateway provider, Bluetooth scale vendor |
| | Software delivery team (our company) |

---

## A1.4 Clarifying Questions and Assumptions

### Prepared question bank

Before each client session we drafted questions grouped by topic, so that time with the "client" went on the issues that would change the design. Examples:

| Topic | Hidden issue we wanted to surface |
|---|---|
| Weight recording | Will collectors keep spring scales or get Bluetooth scales? What happens if a scale fails? Who is responsible for a wrong weight? |
| Quality deductions | Is the deduction always per lorry, or can it differ by supplier? Who decides, who approves, can it be changed after posting? |
| Monthly earnings | How can running earnings be shown before the auction rate is known: an estimate or a confirmed figure? |
| Route tracking and privacy | Does the client really need live GPS, or is a visit confirmation enough, given the union's objection? |
| Cash vs bank | Will cash continue during the pilot? What happens when a bank transfer fails? |
| Offline working | Can a full day be recorded offline? How are duplicates prevented when a record is uploaded twice? |
| Advances and credit | Limits, approvers, several open advances at once, how repayments are deducted |
| Notifications and language | Sinhala, Tamil, English? SMS or push? Who pays for SMS? Users without smartphones? |

### Question log: answers captured from the client

| # | Question | Asked to | Answer received | What it changed |
|---|---|---|---|---|
| Q1 | What data is captured when registering a smallholder? | Matara Factory Manager | Name, NIC, address, Grama Niladhari division, collection point, route, contact numbers | Initial smallholder data fields (SUP-01). Still to confirm: mandatory fields, unique ID and privacy rules |
| Q2 | How is an owner with several pickup points handled? | Matara Factory Manager | A smallholder can have two pickup locations, and this is acceptable | One smallholder can have more than one pickup point (data model rule) |
| Q3 | Is there an exclusive supply agreement? | Matara Factory Manager | No. Smallholders are not legally bound to sell only to LeafLine | No exclusivity assumed. Active/inactive status with history kept (SCRUM-12) |
| Q4 | How is the quality deduction calculated? | Matara Factory Manager | At the loading bay the leaf officer checks the load and records a variable % for the load. Each smallholder on it is cut by the same % | Deduction modelled at load level and linked to contributing suppliers (QLT-01, QLT-03). The allocation method stays open (Q-02) |
| Q5 | Should the accepted quantity be visible to the smallholder? | Matara Factory Manager | Yes. Not being able to see the penalty is the pain point, and the aim is transparency | Show each smallholder how the load deduction affects their accepted quantity (QLT-04) |
| Q6 | Are both SMS and push notifications needed? | Matara Factory Manager | The team may decide which is more appropriate | In-app and push only; SMS excluded from scope (NOT-01 to NOT-03, risk R10) |
| Q7 | Is live GPS tracking of collectors needed? | Matara Factory Manager | No. The factory only needs to know whether the collector arrived at each point | Continuous GPS out of scope. Visited/skipped status instead (RTE-03); confirmation method agreed with the union (Q-12) |
| Q8 | How should complaints and advance requests work, and who approves them? | Matara Factory Manager | A basic view for the smallholder is enough. The team can decide the detail | Advance request in Phase 1 (ADV-01); complaints moved to Phase 2 (CMP-01) |

### Open question register

These questions were not settled with the client. Each has an owner and stays **Open** until an authorised stakeholder answers it; the answer is then recorded with the person's name and the date. Nothing here is treated as an approved rule.

| ID | Question to validate | Owner to confirm | Status |
|---|---|---|---|
| Q-01 | Which weight is official for payment: collector scale, factory weighbridge, or an agreed reconciliation? | Matara Manager / Finance | Open |
| Q-02 | How is a load-level quality deduction allocated to each smallholder in that load? | Quality Lead | Open |
| Q-03 | What quality criteria, units, thresholds, rounding and approval roles apply? | Quality Lead | Open |
| Q-04 | How are routes, collection points, lorry capacity, overflow and collector handovers defined? | Factory Managers | Open |
| Q-05 | What is the approved monthly rate process and effective date? | Finance Head | Open |
| Q-06 | What is the exact advance eligibility formula, 60% basis, approval path and repayment order? | Finance Head | Open |
| Q-07 | Which payment methods stay available during the pilot, and what reconciliation evidence is required? | Finance Head | Open |
| Q-08 | Which Android versions, devices and scale models must be supported? | Technical Lead / collector representatives | Open |
| Q-09 | What data and layout does the current Tea Board return require? | Tea Board liaison | Open |
| Q-10 | Which in-app and push notification events are essential, and what service limits and costs apply? | Business Owner / Technical Lead | Open |
| Q-11 | Which Matara routes and suppliers are in the pilot, and what are the agreed success measures? | Sponsor / Matara Manager | Open |
| Q-12 | What point-visit confirmation is acceptable to the collectors' union without continuous GPS tracking? | Union Representative / PM | Open |

Figures mentioned in discovery, such as a **10% deduction**, **100% / 95% / 90% acceptance** levels, **Rs. 50 per kg** and a **60% advance limit**, are recorded as *examples to confirm*, not as rules.

### Assumption register

| ID | Assumption (not yet a confirmed fact) | How it will be validated | When / owner |
|---|---|---|---|
| AS-01 | Matara is the first pilot factory, as stated in the brief | Confirm sponsor approval and pilot routes | Initiation / PM |
| AS-02 | A smallholder may be linked to more than one collection point | Confirm Q2 and test the profile model with factory staff | Requirements / BA |
| AS-03 | A load-level deduction is shared across the suppliers on that load, using a client-approved calculation | Confirm with the Quality Lead and get signed-off worked examples (Q-02) | Before quality design sign-off / BA |
| AS-04 | The previous month's approved rate can be used to show *estimated* running earnings until the current rate is final | Confirm the calculation approach and label it clearly as an estimate | Before earnings design / Accounts |
| AS-05 | Continuous GPS is not required, and a collection-point arrival confirmation is enough | Confirm with the MD and the union rep, and agree what data is captured and how long it is kept | Before collector app design / PM |
| AS-06 | Offline recording and later sync are needed for low-signal routes. They are scheduled for Phase 2, so the Matara pilot routes must have workable connectivity | Confirm pilot routes and signal (Q-11); field tests; agree offline duration and conflict rules for Phase 2 | Before pilot route sign-off / PM, Tech Lead |
| AS-07 | Collector devices are Android phones meeting a minimum version | Device survey and OS version testing | Before build / Tech Lead |
| AS-08 | Smallholders without smartphones will use an assisted-access method at the factory or collection point | User survey and agreed operational process | Before pilot / BA |
| AS-09 | In-app and push notifications are the only channels; SMS is excluded from the agreed scope | Confirm push volume and cost (Q-10) and an alternative for users without smartphones | Before notification scope freeze / PM |
| AS-10 | Only agreed master data and outstanding balances will be migrated | Inventory the Excel files and ledgers, and approve the migration period | Before data migration / Accounts |
| AS-11 | Bank payment integration is conditional until API documents are provided | API docs, technical workshop, sandbox access | Before integration commitment / Tech Lead |
| AS-12 | Bluetooth scale integration is optional until compatibility and funding are confirmed | Vendor test across representative Android devices | Before procurement / Tech Lead |
| AS-13 | Factory process differences can be handled through configuration, not separate systems | Compare workflows at all three factories | Discovery / BA |
| AS-14 | Tea Board reporting can use the current format, with a configurable mapping if it changes | Get the current template and confirm the change process | Before reporting sign-off / BA |
| AS-15 | A collection run groups a route's activity for the day, and each collection is uniquely linked to a run and a point | Validate the ERD and duplicate prevention with collectors and the factory | Before database sign-off / BA, Tech Lead |
| AS-16 | The six-month supply history and 60% limit are *proposed* advance checks, not approved rules | Finance Head workshop with worked examples (Q-06) | Before advance build / BA |
