# Business Case - Sprint 2

## 4. Finance

### 4.1 Methodology and assumptions

This budget was built based on:

- Functional scope implemented and in progress in the repository (web MVP with authentication, profile, energy dashboard, data import/export, CI/CD, and security).
- Project backlog (20 user stories visible on the board, with 6 closed and 14 open at the cutoff date).
- Academic context: team of Systems Engineering students (7th semester, EAFIT), with optimized costs and intensive use of free/education tools.
- Market references for cloud infrastructure and database (Render, DigitalOcean, Supabase).
- Exchange rate used for conversion: **1 USD = 3,580.17 COP** (query from Apr-15-2026).

Pre-operation horizon considered: build cycle up to MVP V2 and preparation of the initial pilot.

---

### 4.2 Pre-Operation Budget

#### 4.2.1 Global summary (requested table)

| ITEMS | UNIT | UNIT COST (COP) | QUANTITY | SUBTOTAL (COP) |
|---|---:|---:|---:|---:|
| PERSONNEL | pre-operation package | 18,180,000 | 1 | 18,180,000 |
| EQUIPMENT | pre-operation package | 2,850,000 | 1 | 2,850,000 |
| LICENSES DIGITAL ASSETS | pre-operation package | 417,000 | 1 | 417,000 |
| TRANSPORTATION | pre-operation package | 360,000 | 1 | 360,000 |
| INTELLECTUAL PROPERTY REGISTRATION | pre-operation package | 300,000 | 1 | 300,000 |
| ADVERTISING | pre-operation package | 400,000 | 1 | 400,000 |
| **TOTAL** |  |  |  | **22,507,000** |

> Professional recommendation: add a 10% contingency reserve (2,250,700 COP), for a recommended total of **24,757,700 COP**.

#### 4.2.2 Detail by item

**Personnel (18,180,000 COP)**

| Profile | Reference rate (COP/h) | Estimated hours | Subtotal (COP) |
|---|---:|---:|---:|
| Scrum Master / Dev | 22,000 | 180 | 3,960,000 |
| Backend Developer | 22,000 | 180 | 3,960,000 |
| Frontend Developer | 22,000 | 180 | 3,960,000 |
| Data Engineer | 22,000 | 150 | 3,300,000 |
| QA / Tester | 20,000 | 150 | 3,000,000 |
| **Total** |  | **840** | **18,180,000** |

**Equipment (2,850,000 COP)**

| Concept | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---:|---:|---:|
| Team laptops depreciation | 350,000 | 5 | 1,750,000 |
| IoT kits / meters for testing (or lab equivalents) | 450,000 | 2 | 900,000 |
| Supporting physical storage/backup | 200,000 | 1 | 200,000 |
| **Total** |  |  | **2,850,000** |

**Licenses and digital assets (417,000 COP)**

| Concept | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---:|---:|---:|
| Annual domain (.com) | 57,000 | 1 | 57,000 |
| Hosting and DB for pre-operative testing | 120,000 | 2 months | 240,000 |
| Collaborative/design tools (non-student contingency plan) | 120,000 | 1 | 120,000 |
| **Total** |  |  | **417,000** |

**Transportation (360,000 COP)**

| Concept | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---:|---:|---:|
| In-person work meetings | 4,000 | 60 trips | 240,000 |
| Scoping/validation visits | 6,000 | 20 trips | 120,000 |
| **Total** |  |  | **360,000** |

**Intellectual property registration (300,000 COP)**

| Concept | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---:|---:|---:|
| Software registration (DNDA) | 0 | 1 | 0 |
| Legal/documentary support for registration process | 300,000 | 1 | 300,000 |
| **Total** |  |  | **300,000** |

**Advertising (400,000 COP)**

| Concept | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---:|---:|---:|
| Digital ads to recruit for pilot | 250,000 | 1 | 250,000 |
| Outreach material and academic demo | 150,000 | 1 | 150,000 |
| **Total** |  |  | **400,000** |

#### 4.2.3 Budget distribution chart

```mermaid
pie showData
    title Pre-operation budget distribution (COP)
    "Personnel" : 18180000
    "Equipment" : 2850000
    "Licenses digital assets" : 417000
    "Transportation" : 360000
    "Intellectual property" : 300000
    "Advertising" : 400000
```

---

### 4.3 Operations Budget

#### 4.3.1 Monthly fixed costs

| Item | Monthly value (COP) |
|---|---:|
| Cloud infrastructure (app + DB + base backups) | 180,000 |
| Domain, DNS, and certificates | 8,000 |
| Observability and operational security | 40,000 |
| Technical maintenance (20 h/month) | 440,000 |
| Functional support (8 h/month) | 160,000 |
| Operational coordination (4 h/month) | 100,000 |
| **TOTAL MONTHLY FIXED COSTS** | **928,000** |

#### 4.3.2 Variable costs

| Item | Value per unit or client |
|---|---:|
| Incremental data ingestion and storage | 1,200 COP per active household / month |
| Incremental API egress and consumption | 900 COP per active household / month |
| Notifications and alerts | 700 COP per active household / month |
| Variable support / incremental onboarding | 1,200 COP per active household / month |
| Transactional cost (when real trading is enabled) | 450 COP per transaction |

**Reference variable cost per active household:** **4,000 COP/month**

#### 4.3.3 Monthly operating cost model

Recommended formula:

\[
Monthly Operating Cost = 928,000 + (4,000 \times H) + (450 \times T)
\]

Where:

- \(H\) = active households per month.
- \(T\) = energy transactions per month (if applicable).

Example scenarios:

| Scenario | H (households) | T (transactions) | Estimated monthly cost (COP) |
|---|---:|---:|---:|
| Small pilot | 50 | 100 | 1,173,000 |
| Medium pilot | 100 | 300 | 1,463,000 |
| Expanded pilot | 200 | 700 | 2,043,000 |

```mermaid
pie showData
    title Monthly fixed costs composition (COP)
    "Technical maintenance" : 440000
    "Functional support" : 160000
    "Coordination" : 100000
    "Base cloud" : 180000
    "Observability and security" : 40000
    "Domain and DNS" : 8000
```

---

### 4.4 Infrastructure alternatives comparison (reference)

> This comparison is only for the base technical infrastructure layer (excluding human talent).

| Alternative | Composition | USD/month approx. | COP/month approx. |
|---|---|---:|---:|
| A. Minimum student setup | Render Starter ($7) + Render Postgres Basic-256MB ($6) | 13 | 46,542 |
| B. Recommended pilot | Render Standard ($25) + Render Postgres Basic-1GB ($19) | 44 | 157,527 |
| C. Initial scalable setup | DigitalOcean 2vCPU/4GB ($24) + Supabase Pro ($25) | 49 | 175,428 |

**Recommendation for Sprint 2 and early validation:** Alternative **B**, due to its balance between stability, operational simplicity, and cost.

---

### 4.5 Decision notes for the Business Case

- The highest pre-operation economic load is **personnel** (approx. 80.8%), consistent with a software product developed by a specialized human team.
- Infrastructure cost is low compared to human talent, which favors rapid iteration in a university context.
- The backlog still has a high development load (open user stories in AI and Community), so it is recommended to keep the contingency reserve and review this budget at the end of Sprint 3.
- This budget is calibrated for an **academic MVP that can be professionalized**, not for nationwide massive deployment.

---

### 4.6 Reference sources used

- Project repository (code + workflows + security + docker).
- Project wiki (Sprint 0/1, architecture, quality, backlog).
- Backlog board in GitHub Projects (Project #9).
- Infrastructure reference pricing:
  - Render pricing
  - DigitalOcean Droplets pricing
  - Supabase pricing
- USD/COP exchange rate queried via public API (Apr-15-2026).

# Risks
## Inventory of risks
## Probability and Impact Matrix
## RACI Matrix
## Mitigation Strategies

# Usability Testing Protocol

### Objective
The purpose of this usability testing plan is to evaluate how effectively end users can interact with the web platform for energy communities. The tests aim to identify usability issues, validate design decisions, and ensure that users can complete key tasks efficiently and intuitively.

---

## Target Users
The usability tests will be conducted with representative users of the system, including:
- Producer households
- Consumer households
- Mixed users (both producer and consumer)

---

## Test Methodology
- Type: Moderated usability testing (remote or in-person)
- Stage: Prototype / early functional version
- Execution: Planned for Sprint 3
- Tools: Web browser, screen recording, optional video call tools

---

## Tasks

The following tasks represent realistic user goals within the system:

### Task 1: User Login
- The user logs into the platform using their credentials.

### Task 2: View Energy Dashboard
- The user navigates to the dashboard and identifies:
  - Current energy consumption
  - Current energy production
  - Net energy balance

### Task 3: Identify Energy Status
- The user determines whether their household has:
  - Surplus energy
  - Energy deficit

### Task 4: Publish Surplus Energy
- The user publishes available surplus energy for sale in the community.

### Task 5: Purchase Energy
- The user identifies available energy and completes a purchase transaction.

### Task 6: View Forecast Data
- The user accesses forecasting information and interprets:
  - Predicted consumption
  - Predicted production

---

### Task Validation
- Tasks are written in clear and understandable language.
- Tasks represent real user objectives within the platform.
- Tasks are aligned with the core functionalities of the system.

---

## Hypotheses

The following hypotheses are based on design assumptions:

- H1: Users will be able to log in without confusion or assistance.
- H2: Users will correctly interpret dashboard data (production, consumption, balance).
- H3: Users will be able to identify whether they have surplus or deficit energy.
- H4: Users will successfully publish or purchase energy without errors.
- H5: Users will understand and correctly interpret forecasting information.
- H6: The overall system will be perceived as intuitive and easy to use.

---

## Research Questions

- Can users complete the main tasks without assistance?
- Do users understand the energy-related information presented in the dashboard?
- Are users able to navigate the platform efficiently?
- Do users understand the concept of energy trading within the system?
- Do users find the forecasting information useful for decision-making?

---

## Evaluation Criteria

The usability evaluation will be based on measurable criteria:

- Task completion rate (%)
- Time on task (seconds/minutes)
- Number of errors per task
- Number of assistance requests
- User satisfaction (measured through a post-test questionnaire, e.g., Likert scale)

---

## Notes
- The execution of this protocol will take place in Sprint 3.
- Results will be analyzed to identify usability issues and improve the system design.


