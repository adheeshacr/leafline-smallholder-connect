# LeafLine Smallholder Connect: a Business Analysis and Project Management Case Study

![Project](https://img.shields.io/badge/project-BA%20%2F%20PM%20bootcamp%20final%20project-blue)
![Role](https://img.shields.io/badge/my%20role-QA%20Engineer-informational)
![Tools](https://img.shields.io/badge/tools-Jira%20%7C%20Confluence-lightgrey)
![Stage](https://img.shields.io/badge/stage-planning%20and%20design%20complete-brightgreen)

## Introduction

I did this as the **final project of the PM / BA 3.0 Bootcamp** (Project Management and Business Analysis), working in a team of five.

The task was to act as a software company that had just won a contract to build a digital system for a tea company in Sri Lanka. We were not asked to write the software. We were asked to do everything that has to happen **before and around** the building: understand the business, talk to the client, write down what the system must do, design how it will work, and plan the time, money, people and risks needed to deliver it.

The assessment was run like a real client engagement. Our mentors played the client: one as the company's Managing Director, one as the manager of the Matara factory. They only answered the questions we asked, so anything we didn't think to ask, we didn't find out. Part-way through, the "client" also asked for a change to the plan, and we had to work out what that change would cost and recommend what to do.

After the assessment day, the team kept working on it the way a real project team would. We organised all the documents in **Confluence** (a shared team wiki) and planned the work in **Jira** (a tool for planning and tracking tasks). This repository brings all of that together in one place.

My role in the team was **QA Engineer** (quality assurance: making sure what gets built actually works and matches what the client asked for). I also contributed to the business analysis and project management documents, and I put this portfolio together.

> **What the client wanted, in their own words:** *"I want every smallholder to trust our numbers, and I want to know what is happening on every route without waiting for month end."*

---

## The business problem

**LeafLine Tea Factories** (a fictional company created for the bootcamp) runs three tea factories, in Galle, Matara and Ratnapura. It doesn't grow most of its own tea. Instead it buys fresh tea leaves ("green leaf") from about **6,000 small farmers**, called **smallholders**, most of whom own less than two acres.

Every morning, about **48 collectors** drive lorries along set routes. Each route has 40 to 60 roadside stops where farmers bring their bags of leaf. Altogether LeafLine buys about **2 million kilograms of leaf a month**.

Today everything is done on paper:

- The collector weighs each farmer's leaf on a hand-held spring scale and writes the weight in **two places**: the farmer's own book and the collector's book. The two can end up different.
- At the factory, an inspector checks each lorry load. If the leaf is wet or damaged, he cuts a percentage off the whole lorry. **Every farmer on that lorry loses the same percentage**, whether their own leaf was good or not, and they aren't told why.
- At the start of every month, office clerks **retype** all the collectors' books into Excel spreadsheets.
- The price per kilo is only set once a month, after the tea auction in Colombo. Farmers are paid around the 10th of the next month, and **about 70% are paid in cash envelopes**.
- Cash advances and fertiliser bought on credit are kept in a separate notebook and taken off the monthly payment.

**The result:** farmers only find out what they earned, and how much was cut, when they open their envelope. Arguments about weights and cuts are common. Some routes are skipped in heavy rain without anyone telling the factory. Some farmers have started selling to a competing factory, and **LeafLine's leaf supply has dropped by about 8% this year**.

## The proposed solution

A connected digital system called **LeafLine Smallholder Connect**, made up of three parts that share one central database:

| Part | Who uses it | What it does |
|---|---|---|
| **Smallholder app** (mobile) | Farmers | Shows the weight recorded for every delivery on the same day, how much was cut and why, estimated earnings for the month so far, any money owed for advances, and the monthly payment statement. Farmers can also ask for a cash advance |
| **Collector app** (mobile) | Collectors | Shows the day's route and stops in order, lets the collector record each farmer's weight, mark a stop as visited or skipped (with a reason), and send the farmer a confirmation |
| **Factory web portal** | Factory staff and management | Inspectors record quality checks and cuts; office staff manage farmers, routes, prices, advances and the monthly payments; managers see daily reports across all three factories |

### Limits we had to work within

| Limit | Detail |
|---|---|
| Budget | **USD 110,000**, treated as the maximum we may spend, not a target to spend |
| Time | A **pilot** (a first, limited launch) at the Matara factory within **4 months**, and all three factories live within **8 months** |

### How we split the work into two stages

| Stage | When | What's included |
|---|---|---|
| **Phase 1: Matara pilot** | First 4 months | The core system at one factory. The collector app needs a mobile signal to save records in this phase |
| **Phase 2: full rollout** | Following 4 months | Saving records with no signal and sending them later ("offline mode"), a way for farmers to raise complaints, and launch at Galle and Ratnapura |
| **Not included** | – | Text-message (SMS) alerts, because they weren't in the budget, and live GPS tracking of collectors, because the collectors' union said they would refuse to use an app that tracks them |

---

## How we approached the project, step by step

```mermaid
flowchart LR
    A["1. Understand<br/>the business"] --> B["2. Ask the right<br/>questions"] --> C["3. Write down what<br/>the system must do"] --> D["4. Design how<br/>it will work"] --> E["5. Agree what's in<br/>and what's out"] --> F["6. Plan the work<br/>in Jira"] --> G["7. Manage people,<br/>risks, money, changes"]
```

### Step 1: Understand the business

Before writing any requirements, we described how things work today, what is going wrong, why the company wants to change now, and what each group of people should gain from the new system. We also recorded details we only learned by asking, such as lorries filling up mid-route, loads being handed between collectors, and the factory weighbridge (a large scale the whole lorry drives onto).

📄 [Strategy Analysis](01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md)

### Step 2: Ask the right questions

We planned **who to talk to and how**: one-to-one interviews for decision-makers, workshops for shared processes, watching collectors on their routes, short surveys for farmers, and checking existing paper records. We drew a mind map of everything the system needs to cover.

Every answer from the client was written down along with **what it changed** in our plan. Questions the client couldn't answer yet went into a list of **12 open questions**, each with a named person responsible for getting the answer. For example: *"Which weight is official for payment: the collector's scale or the factory weighbridge?"*

We also listed **16 assumptions**: things we were treating as true for planning but still had to check, and how and when we'd check each one. Numbers mentioned in passing, such as a "10% cut" or a "60% advance limit", were recorded as **examples to confirm, not as agreed rules**.

📄 [Strategy Analysis](01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md)

### Step 3: Write down what the system must do

We wrote **30 numbered requirements**: clear sentences such as *"The system shall record the date, time, collector, route, point, smallholder and lorry load for each collection."* Each one has:

- a **priority**: *Must have*, *Should have* or *Could have*;
- the **stage** it belongs to (Phase 1 or Phase 2);
- **where it came from** (which client answer or problem);
- a link to the matching task in Jira.

We also listed what data the system must store, quality standards (for example: security, keeping a history of every change, simple screens in Sinhala and Tamil), and the business rules that **must be approved in writing before anything is built**. Each requirement is traced through to **how it will be tested**.

📄 [Requirements](02_Requirements/Requirements_Baseline_and_Traceability.md)

### Step 4: Design how it will work

- **Process maps** showing every step from the farmer bringing leaf to getting paid, both **today** and **in the future**. Each person or system gets its own horizontal lane so you can see who does what.
- A **list of 11 problems** in today's process, with the cause of each and who suffers most, and which future step fixes it.
- A **diagram of 35 things people can do in the system** (sign in, record a weight, approve a payment, and so on) and who is allowed to do each one.
- **Separation of duties:** the same person can never both prepare and approve sensitive money or quality decisions. For example, one person prepares the monthly payments and a different person approves them.
- A **database design** of 21 tables showing what information is stored and how it connects. A key rule: **the original weight is never overwritten**, so every cut can be traced.
- **Five screen sketches** (wireframes): the farmer's app, the collector's app, the quality inspection screen, the approval screen, and the payments screen. They were designed for older users and for Sinhala and Tamil readers.
- **18 user stories** in Jira. These are short descriptions of what a user needs and why, each with test conditions written as *"Given … when … then …"*.

📄 [Design and Modelling](03_Design_and_Modelling/Design_and_Modelling.md) · [User Stories](03_Design_and_Modelling/Epics_and_User_Stories.md)

### Step 5: Agree what's in and what's out

We wrote a short **scope statement** saying what we will deliver, for whom, where and within what limits. We listed **21 items** as included, excluded, or included with conditions, with a reason for every exclusion. We explained the **trade-offs** we recommended to the client (for example, keeping offline mode for Phase 2 to protect the pilot date). We broke the whole project into **11 main pieces of work**, from project set-up to final handover.

We deliberately **did not invent success targets** for the pilot. Those must be agreed with the client.

📄 [Scope and Work Breakdown](04_Scope_and_WBS/Scope_and_WBS.md)

### Step 6: Plan the work in Jira

We organised the work in **Jira** into **5 large themes** (called *epics*), such as "Smallholder Management" and "Payment and Advance Management", each broken into smaller tasks. The work is planned in **two-week blocks** (called *sprints*). Sprints 0 to 8 are planned with dates and goals, and the Matara pilot is ready at the end of Sprint 8 (mid-February 2027).

We picked one typical task, "record a farmer's leaf weight", as a **reference point**. The team compares every other task to it to judge how big it is. We were honest that **no software has been built yet**: the work so far is analysis and design, so we didn't make up speed or progress figures.

📄 [Agile Planning and Jira](07_Agile_Delivery/Agile_Planning_and_Jira.md)

### Step 7: Manage people, risks, money and changes

- **People:** a list of everyone affected by the project, how much influence and interest each has, how and how often we keep them updated, and who approves which decisions.
- **Risks:** things that *might* go wrong were scored from 1 to 5 for **how likely** they are and **how bad** they would be, and the two scores multiplied. Each risk has an owner and a plan. Problems that have *already* happened (such as the bank not sending its technical documents) are tracked separately as **issues**.
- **Money:** the cost was calculated from the daily rate of each role and how much of each person's time is needed. The result is **$95,320, plus a 12% safety margin = $106,758**, just under the $110,000 limit. That leaves only **$3,241.60** spare before costs that still need prices (hosting, licences and so on), so we flagged that the budget isn't final yet.
- **Changes:** a step-by-step process for handling requests to change the plan. We worked through a full example: the client asking to bring offline mode into the pilot. We set out the impact on scope, cost, time, quality and risk, gave two options, and recommended keeping it in Phase 2.

📄 [People](05_Stakeholder_Management/Stakeholder_Management.md) · [Risks](06_Risk_Management/Risk_Management.md) · [Cost and Changes](08_Cost_and_Change_Control/Cost_and_Change_Control.md)

---

## The most important decisions, and why

| Decision | Why we made it |
|---|---|
| **The first launch at Matara works online only. Offline mode comes in Phase 2.** | It protects the 4-month pilot date. The only developer who knows offline mode may leave for another company. Offline mode must still be built and tested before Ratnapura, where the signal drops in the monsoon |
| **No live GPS tracking.** Collectors just mark each stop as visited or skipped | The client only needs to know whether a stop was visited, and the union said collectors would refuse a tracking app |
| **The original weight is never changed**, and every farmer sees the cut and the final accepted amount | Hidden cuts were the farmers' biggest complaint; a full history lets any dispute be checked |
| **No money rule is built until it is approved in writing** (official weight, how a cut is shared, the advance limit) | A wrong payment rule would destroy the trust the project is meant to build |
| **One person prepares, a different person approves** cuts, prices, advances and payments | Protects against mistakes and fraud, especially with so much cash involved |
| **App notifications only; bank connection and Bluetooth scales only once approved** | Text messages weren't budgeted, the bank hasn't sent its technical documents, and the scales were only tested on newer phones |
| **$110,000 is a ceiling, not a target** | The forecast fits, but with very little room left for costs that aren't priced yet |

---

## My role as QA Engineer

Quality assurance means checking, from the very start, that what will be built can be tested and will do what the client asked. Here is what I was responsible for:

- **The "Smallholder Management" theme (Jira SCRUM-6).** This covers adding a farmer, searching and viewing farmer records, updating them, and deactivating a farmer without losing their history. Personal and bank details are only visible to staff who need them.
- **Reviewing the requirements so they can be tested (Jira SCRUM-35).** Each important requirement needs at least one "it works" test and one "it correctly refuses something wrong" test. This covers farmer records, weight recording, quality cuts, earnings, monthly payments, statements, user permissions and the change history. Any rule the client hasn't confirmed is listed as an open question, not guessed.
- **Sharing ownership of the project's most serious risk (R01)** with the Project Manager. Features planned for later must never be reported as finished until they have been demonstrated, tested, had their faults listed, and passed the agreed checks.
- **Running the test review** after each round of testing, and checking that any approved change does what it was supposed to.
- **Preparing repeatable tests for offline mode**, so it can be checked the same way whoever builds it. This is part of the plan for the risk of losing the offline developer.

## The team

| Name | Role |
|---|---|
| Chamith Dharmarathna | Project Manager: plans the work, time, budget and risks, and reports progress |
| Samadhi Kodithuwakku | Business Analyst: gathers and documents requirements and maps processes |
| Senema Kodikara | UI/UX Designer: designs the screens and checks they are easy to use |
| Nethmi Piyasiri | Mobile Developer: builds the mobile apps and reviews the technical design |
| **Adheesha Rathnasinghe** | **QA Engineer: makes sure everything can be tested and works as agreed** |

---

## A look at some of the work

| Future process: who does what in Phase 1 |
|---|
| ![To-be workflow](03_Design_and_Modelling/diagrams/to_be_workflow_swimlane.png) |

| Database design (21 tables) | Collector app screen sketches |
|---|---|
| ![Database design](03_Design_and_Modelling/diagrams/er_diagram_v0.2.png) | ![Collector app](03_Design_and_Modelling/diagrams/wireframe_2_collector_app.png) |

| Jira: the tasks planned for Sprint 2 |
|---|
| ![Jira backlog](07_Agile_Delivery/jira_evidence/jira_backlog_sprint2.png) |

---

## What's in this repository

| Folder | What you'll find |
|---|---|
| [00_Project_Overview](00_Project_Overview/Project_Brief_Summary.md) | A summary of the brief, the limits, the project status notes, and where each assessment item can be found |
| [01_Strategy_Analysis](01_Strategy_Analysis/Strategy_Analysis_and_Elicitation.md) | Today vs the future, who to talk to and how, the mind map, client answers, open questions and assumptions |
| [02_Requirements](02_Requirements/Requirements_Baseline_and_Traceability.md) | The 30 requirements, data, quality standards, rules awaiting approval, and how each will be tested |
| [03_Design_and_Modelling](03_Design_and_Modelling/Design_and_Modelling.md) | Process maps, problem list, use case diagram, database design, screen sketches and user stories |
| [04_Scope_and_WBS](04_Scope_and_WBS/Scope_and_WBS.md) | What's in and out, the two-phase plan, trade-offs and the breakdown of the work |
| [05_Stakeholder_Management](05_Stakeholder_Management/Stakeholder_Management.md) | Everyone involved, how we keep them informed, and who approves what |
| [06_Risk_Management](06_Risk_Management/Risk_Management.md) | Risks and issues, how they were scored, and what we'll do about each |
| [07_Agile_Delivery](07_Agile_Delivery/Agile_Planning_and_Jira.md) | How the work is organised in Jira, the sprint plan, and Jira screenshots |
| [08_Cost_and_Change_Control](08_Cost_and_Change_Control/Cost_and_Change_Control.md) | The cost forecast and how changes to the plan are handled |
| [09_Final_Report](09_Final_Report/LeafLine_Smallholder_Connect_Report.pdf) | Everything above in one PDF report |
| [10_Lessons_Learned](10_Lessons_Learned/Lessons_Learned.md) | How the plan improved after the assessment day, my contribution, and what's still open |
| [GLOSSARY.md](GLOSSARY.md) | Plain-English explanations of the project terms used in this repository |

## Skills this project shows

| Business analysis | Project management | Quality assurance |
|---|---|---|
| Understanding a business problem and why it matters | Splitting a project into stages and choosing what comes first | Checking that every requirement can be tested |
| Planning who to talk to and asking the right questions | Breaking the work into manageable pieces | Writing pass and fail test conditions |
| Keeping track of open questions and assumptions | Managing people, updates and approvals | Planning tests for tricky cases: no signal, duplicate records, money taken twice |
| Writing clear, numbered requirements and tracing them | Spotting, scoring and planning for risks | Making sure nothing is called "done" without proof |
| Drawing process maps and finding problems | Planning work in Jira in two-week blocks | Checking that approved changes work |
| Designing screens and data for real users | Working out cost from daily rates | Supporting the client's final acceptance testing |

## Please note

LeafLine Tea Factories, its people and its numbers are **made up for the bootcamp**. No real client, personal or financial information is included. The diagrams and screenshots are the team's original work.
