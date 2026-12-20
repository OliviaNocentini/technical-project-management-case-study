# Telecommunications Backbone Network Deployment: Project Planning Case Study

**Predictive planning of a national backbone network upgrade: charter, WBS, RACI, effort and cost baseline, critical-path schedule and risk register.**

Final project of the Master in Project Management · 24ORE Business School · six-person team · November 2025 – February 2026

![Project on a page](assets/project-overview.png)

## Overview

A national telecommunications operator's backbone network is fragmented and obsolete. It cannot meet growing demand and must comply with new EU cybersecurity requirements. Acting as the vendor's project management team, the group planned the upgrade: new equipment at Points of Presence and data centres, decommissioning of legacy equipment, and a night-time migration of the network management system. The plan had to fit a fixed end date with penalties and a €1M budget ceiling.

| Planning baseline | Value |
|---|---|
| Duration | 271 working days, 01/01/2026 – 14/01/2027 |
| Scope | 3 phases · 9 work packages · 27 activities · 9 functional teams |
| Effort | 1,873 hours (234 person-days) |
| Cost baseline | €874,600 (labour €374,600 + hardware €500,000) |
| Total estimate | €974,600 including €100,000 contingency, within the €1,000,000 ceiling |
| Critical path | 22 of 27 activities |
| Risks | 10 identified, 7 high priority |

Charter, constraints and contractual milestones: [docs/project-charter.md](docs/project-charter.md)

## Scope

The work breaks down into three phases, each ending at a formal client decision: design acceptance, client acceptance and project closure.

![Work breakdown structure](assets/work-breakdown-structure.png)

## Responsibilities (RACI)

The RACI matrix maps the 27 activities to the nine functional teams. Every activity has exactly one accountable team.

![RACI matrix](assets/raci-matrix.png)

## Schedule

The team scheduled the activities in GanttProject on a Monday–Friday calendar with finish-to-start dependencies. Physical implementation is the longest stretch: installation, decommissioning and commissioning run in parallel for 66 working days.

![Gantt chart with critical path](assets/gantt-chart.png)

## Budget

Effort is estimated in hours per team for each activity. Labour is costed at a blended €200/h, and €500,000 of hardware is booked on procurement (activity 2.1.3).

| Cost element | Amount |
|---|---|
| Labour (1,873 h × €200/h) | €374,600 |
| Hardware | €500,000 |
| **Cost baseline** | **€874,600** |
| Contingency reserve | €100,000 |
| **Total estimate** | **€974,600** |
| Budget ceiling | €1,000,000 |

![Cost baseline by quarter](assets/cost-baseline.png)

![Effort and cost by team and work package](assets/effort-and-cost-breakdown.png)

## Risks

The risk register lists ten risks, each written as cause → risk → effect and scored for probability (P) and impact (I) on a 1–9 scale. The highest are problems during testing (R6) and technical problems during systems migration (R3); the plan includes a dedicated activity (3.1.2) for mitigating known migration risks.

| ID | Risk | Cause | Effect | P | I | P×I | Priority |
|---|---|---|---|---|---|---|---|
| R1 | Adverse weather prevents access to client sites | Adverse weather events may occur | Delay to implementation and re-planning of activities | 3 | 7 | 21 | Medium |
| R2 | Injury during on-site activities | Work involves ladders, electrical connectors and specialist equipment | A replacement specialist must be found: higher staff cost and schedule delay | 3 | 7 | 21 | Medium |
| R3 | Technical problems during systems migration | Migration complexity, incompatibilities or incorrect configurations | Delay to implementation and re-planning of activities | 5 | 9 | 45 | High |
| R4 | Non-functioning parts during implementation | Supply defects, configuration/installation errors or non-conforming components | Delay to implementation and re-planning of activities | 3 | 9 | 27 | High |
| R5 | Delay in site-access permits | Slow authorisation process, incomplete documentation or misaligned contacts | Possible extra cost to obtain new permits | 5 | 7 | 35 | High |
| R6 | Problems during the testing phase | Testing may reveal bugs, instability or cases not covered by the test plan | Go-live may slip; corrections, delay and re-planning required | 7 | 9 | 63 | High |
| R7 | Delay in equipment delivery | Logistics chain and supplier may miss delivery dates | Installation and implementation slip; re-planning required | 5 | 7 | 35 | High |
| R8 | Contract-signature deadline missed | Signature may require legal reviews and additional internal approvals | Project start and/or orders slip, causing overall delay | 3 | 7 | 21 | Medium |
| R9 | Problems during product conformity verification | Verification may reveal technical or documentation gaps against requirements | Acceptance postponed; rework, delay and re-planning required | 5 | 7 | 35 | High |
| R10 | Accidental damage to existing equipment during installation or decommissioning | Work takes place close to live equipment in complex operational spaces | Service interruptions and restoration work: delay and possible penalties/costs | 5 | 7 | 35 | High |

## Hybrid Challenge

In a separate course exercise, the team re-expressed work package 2.1 Deployment Preparation with agile techniques ([docs/hybrid-challenge.md](docs/hybrid-challenge.md)):

- [Vision board](docs/hybrid-challenge.md#vision-board)
- [Product backlog](docs/hybrid-challenge.md#product-backlog) with user stories
- [Team charter](docs/hybrid-challenge.md#team-charter)
- [Retrospective](docs/hybrid-challenge.md#retrospective)

## Repository contents

| Folder | Contents |
|---|---|
| [docs/](docs/) | Project charter · Hybrid Challenge artefacts |
| [deliverables/](deliverables/) | Excel workbooks: WBS, RACI matrix, schedule, budget, risk register |
| [presentation/](presentation/) | 8-slide summary deck (PowerPoint and PDF) |
| [assets/](assets/) | Charts used in this page |

## Context

Final project of the Master in Project Management at 24ORE Business School (November 2025 – February 2026), carried out by a six-person team; I contributed technical input alongside one other member. The client and vendor are fictional.
