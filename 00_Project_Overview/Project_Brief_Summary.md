# Project Brief Summary

> **In plain words:** This page sums up the bootcamp brief: who the client is, how they work today, what they want, the budget and deadlines, and the warning notes we were given at the start. It also shows where each required piece of work can be found in this repository. Unfamiliar terms are explained in the [glossary](../GLOSSARY.md).

**Project:** LeafLine Smallholder Connect: digitising green leaf collection and payments for a tea factory group
**Client (case study):** LeafLine Tea Factories (Pvt) Ltd, Sri Lanka
**Engagement type:** PM / BA 3.0 bootcamp final assessment. This was a group-based, timed, client-facing simulation.
**Assessment date:** 7 November 2026
**Our role:** The delivery team of a software company that has just won the LeafLine project

> LeafLine is a fictional case study written for the assessment. The "client" was played live by mentors acting as the Managing Director and the Matara Factory Manager. They answered only the questions we asked them, in character. Nothing that wasn't written in the brief was given to us unless we found it out by asking.

---

## 1. Business context

| Item | Detail |
|---|---|
| Organisation | Family-owned group running three low-country tea factories in **Galle, Matara and Ratnapura** |
| Suppliers | About **6,000 registered smallholders**, most owning less than two acres |
| Volume | About **2 million kg of green leaf per month** |
| Collection | About **48 contracted collectors** who own their lorries. Each factory has **14–18 routes**, and each route has **40–60 roadside collection points** |
| Business trigger | Green leaf intake down **about 8% this year**. Some smallholders are selling to a competitor that pays slightly more per kilo |

## 2. How things work today (as-is)

- Collectors weigh leaf with **hand-held spring scales** and write the weight in two places: the smallholder's passbook and the collector's route book.
- At the factory, a leaf officer inspects each **lorry load** and applies **one percentage deduction to the whole lorry**. Every smallholder on that load loses the same percentage.
- The green leaf rate is set **once a month, after the Colombo tea auction**. Smallholders are paid around the **10th of the following month**.
- **Three clerks per factory** retype the route books into **Excel** during the first week of every month.
- Cash advances and fertiliser credit are kept in a **separate ledger**.
- About **70% of smallholders are paid in cash envelopes**. The other 30% are paid by bank deposit.
- Monthly **Sri Lanka Tea Board** purchase returns are prepared by hand.

## 3. The vision

> *"I want every smallholder to trust our numbers, and I want to know what is happening on every route without waiting for month end."* (Managing Director, project sponsor)

| Component | Expected capability |
|---|---|
| Smallholder mobile app | Same-day weight and deduction for every collection, running monthly earnings and advances, monthly statement, advance and fertiliser requests, complaints |
| Collector mobile app | Record each smallholder's weight at the collection point, follow the route, send a confirmation, **work without mobile signal** |
| Factory web portal | Quality deductions, smallholder, route and advance management, monthly payment run, cross-factory reporting |

## 4. Constraints

| Constraint | Value |
|---|---|
| Phase 1 budget | **USD 110,000**, covering all three factories |
| Matara pilot | Live within **4 months** |
| All factories | Live within **8 months** |

**Rate card provided (USD per day):** Project Manager 180 · Business Analyst 160 · UI/UX Designer 140 · Senior Mobile Developer 170 · Mobile Developer 120 · Backend Developer 140 · QA Engineer 110 · DevOps Engineer (can be part-time) 150

## 5. Project status notes (input to risk management)

| # | Note |
|---|---|
| N1 | The bank has not yet shared its API documentation for bulk payment files. |
| N2 | Most collectors are *believed* to own an Android phone that can run the app. |
| N3 | Mobile signal on several Ratnapura routes may drop completely during the monsoon. |
| N4 | The Galle factory manager has missed both requirements workshops scheduled so far. |
| N5 | The MD expects most smallholders to move from cash to bank transfers within the first year. |
| N6 | The collectors' union says collectors will refuse any app that tracks their location. |
| N7 | The Bluetooth scale vendor has only tested with recent Android versions. |
| N8 | The Tea Board may change the format of the monthly return next year. |
| N9 | Our only developer with offline-first experience has been approached by another company. |
| N10 | SMS charges were not included when the budget was approved. |

The classification of each note and how it was handled is in [06_Risk_Management](../06_Risk_Management/Risk_Management.md).

## 6. How the project was documented

| Tool | What it holds |
|---|---|
| **Confluence** (team space *LeafLine Smallholder Connect*) | Project index plus 8 documents: 01 Overview and Discovery · 02 Requirements and Traceability · 03 Process and Solution Design · 04 Scope, MVP and Work Plan · 05 Stakeholder and Communication Plan · 06 Risk and Issue Register · 07 Agile Backlog and Sprint Plan · 08 Team, Budget and Change Control |
| **Jira Software** (Scrum project `SCRUM`) | 5 epics, user stories with acceptance criteria, Sprint 2 analysis tasks with owners, Sprints 0–8 with goals and dates |
| **Google Docs** | The group report submitted on the assessment day |

The Confluence and Jira workspace is the **current baseline** and is what this repository follows. Where the assessment-day report differs, the later decision is used and the change is explained (see [Lessons Learned](../10_Lessons_Learned/Lessons_Learned.md)).

**Document rules the team followed:** use the latest approved client answer and record who confirmed it and when · keep assumptions separate from confirmed facts · never treat example figures as approved rules · when a decision changes, update the related requirements, process maps, risks, backlog and test cases.

## 7. Assessment deliverables and where to find them

| # | Deliverable | Brief ref. | Location in this repository |
|---|---|---|---|
| 1 | Current and future state summary | A1.1 | [Strategy Analysis](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#a11-current-state-future-state-and-business-need) |
| 2 | Elicitation plan | A1.2 | [Strategy Analysis](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#a12-elicitation-plan) |
| 3 | Mind map and stakeholder identification | A1.3 | [Strategy Analysis](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#a13-discovery-mind-map-and-stakeholder-identification) |
| 4 | Question log and assumptions | A1.4 | [Strategy Analysis](../01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md#a14-clarifying-questions-and-assumptions) |
| 5 | Requirements traceability | A2.1 | [Requirements Baseline](../02_Requirements/Requirements_Baseline_and_Traceability.md) |
| 6 | As-is and to-be workflows, gap analysis | A3.1–A3.3 | [Design and Modelling](../03_Design_and_Modelling/Design_and_Modelling.md) |
| 7 | Use case and ER diagrams | A3.4–A3.5 | [Design and Modelling](../03_Design_and_Modelling/Design_and_Modelling.md#a34-use-case-model-and-segregation-of-duties) |
| 8 | Epics and user stories | A3.6 | [Epics and User Stories](../03_Design_and_Modelling/Epics_and_User_Stories.md) |
| 9 | Low-fidelity wireframes | A3.7 | [Design and Modelling](../03_Design_and_Modelling/Design_and_Modelling.md#a37-low-fidelity-wireframes) |
| 10 | Project dashboard | A3.8 | [Agile Delivery](../07_Agile_Delivery/Agile_Planning_and_Jira.md#a38-project-dashboard) |
| 11 | Scope statement, in/out/boundaries, MVP and trade-offs | B1.1–B1.3 | [Scope and WBS](../04_Scope_and_WBS/Scope_and_WBS.md) |
| 12 | Work breakdown structure | B1.4 | [Scope and WBS](../04_Scope_and_WBS/Scope_and_WBS.md#b14-work-breakdown-structure-wbs) |
| 13 | Stakeholder register, grid and communication plan | B2 | [Stakeholder Management](../05_Stakeholder_Management/Stakeholder_Management.md) |
| 14 | Status note classification and risk register | B3 | [Risk Management](../06_Risk_Management/Risk_Management.md) |
| 15 | Base story, backlog and sprint plan | B4 | [Agile Delivery](../07_Agile_Delivery/Agile_Planning_and_Jira.md) |
| 16 | Team and cost summary | B5 | [Cost and Change Control](../08_Cost_and_Change_Control/Cost_and_Change_Control.md) |
| 17 | Change request record | B6 | [Cost and Change Control](../08_Cost_and_Change_Control/Cost_and_Change_Control.md#b6-change-control) |
| 18 | Consolidated report | – | [Project Report (PDF)](../09_Final_Report/LeafLine_Smallholder_Connect_Report.pdf) |
