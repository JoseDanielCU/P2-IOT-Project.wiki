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

# 5. Risks

## Risk Inventory

| Code | Risk | Description |
|------|------|-------------|
| R1 | Hosting infrastructure failure | The server where the platform is deployed experiences unplanned outages or interruptions, affecting system availability for users. |
| R2 | Loss or corruption of energy data | A database failure or error in the data ingestion process generates inconsistencies in household consumption and production records. |
| R3 | Low user adoption | Members of the energy community do not familiarize themselves with the platform or find it difficult to use, reducing the real impact of the product. |
| R4 | Sprint deliverable non-compliance | One or more team members fail to complete the user stories committed within the sprint timeframe, generating technical debt. |
| R5 | Authentication security vulnerabilities | Flaws in the authentication system expose user accounts to unauthorized access, compromising personal data and energy transactions. |
| R6 | Inaccuracy in forecasting models | The forecasting module generates consumption or production estimates with a high margin of error, leading to incorrect decisions in the energy market. |
| R7 | Dependency on unvalidated simulated data | Without real smart meters, simulated data may not faithfully represent actual energy behavior, affecting the system's credibility. |

---

## Probability and Impact Matrix

| Code | Risk | Probability | Impact | Risk Level |
|------|------|-------------|--------|------------|
| R1 | Hosting infrastructure failure | Possible | Critical | **High** |
| R2 | Loss or corruption of energy data | Unlikely | Catastrophic | **High** |
| R3 | Low user adoption | Very Likely | Moderate | **Moderate** |
| R4 | Sprint deliverable non-compliance | Possible | Moderate | **Moderate** |
| R5 | Authentication security vulnerabilities | Unlikely | Critical | **Moderate** |
| R6 | Inaccuracy in forecasting models | Possible | Moderate | **Moderate** |
| R7 | Dependency on unvalidated simulated data | Very Likely | Marginal | **Low** |

Matrix layout:

|  | Negligible | Marginal | Moderate | Critical | Catastrophic |
|---|---|---|---|---|---|
| **Certain** | | | | | |
| **Very Likely** | | R7 | R3 | | |
| **Possible** | | | R4, R6 | R1 | |
| **Unlikely** | | | | R5 | R2 |
| **Rare** | | | | | |

---

## RACI Matrix

Roles: Product Owner (PO), Scrum Master (SM), Frontend Developer (FE), Backend Developer (BE), Data Engineer (DE), Tester (QA).

| Risk Management Activity | PO | SM | FE | BE | DE | QA |
|---|---|---|---|---|---|---|
| 1. Identify risks | A | R | C | C | C | C |
| 2. Analyze probability and impact | I | A | C | C | C | R |
| 3. Prioritize risks | A | R | I | I | I | C |
| 4. Define mitigation strategies | A | R | C | C | C | C |
| 5. Monitor risks during the sprint | I | A | R | R | R | R |
| 6. Escalate critical risks | A | R | I | I | I | I |
| 7. Document and report risks | I | R | I | I | I | A |

---

## Mitigation Strategies

**R1 – Hosting infrastructure failure**
Set up real-time monitoring alerts for server status. In the event of an outage, activate a backup environment or notify users of the estimated restoration time. It is recommended to review the hosting provider's service level agreements (SLA) before moving the platform to production.

**R2 – Loss or corruption of energy data**
Establish an automatic database backup policy with a minimum daily frequency. Implement validations in the data ingestion pipeline to detect inconsistent records before they are stored.

**R3 – Low user adoption**
Design the interface prioritizing simplicity and clarity in data visualization. Plan usability testing sessions with real users during Sprint 3 to identify friction points and make adjustments before launch.

**R4 – Sprint deliverable non-compliance**
Hold short but consistent daily standups to identify blockers early. If a user story cannot be completed, escalate it to the Scrum Master within the first two days of the sprint to reassess the scope in time.

**R5 – Authentication security vulnerabilities**
Implement authentication using secure standards (JWT tokens with expiration, mandatory HTTPS). Run static security analysis on every pull request and review dependencies using vulnerability scanning tools already documented in Sprint 1.

**R6 – Inaccuracy in forecasting models**
Validate forecasting models using clear metrics (e.g., RMSE or MAE) on available historical data. Communicate to the user within the platform the approximate margin of error of the predictions, to avoid decisions based on figures presented as exact.

**R7 – Dependency on unvalidated simulated data**
Clearly document the assumptions used for data simulation and ensure they are consistent with real energy consumption patterns in Colombia. Design the system so that the data source can be easily replaced by real smart meters in the future, without requiring structural changes to the platform.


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



# Automated Software Testing

## Objective

The project implements an automated testing strategy to ensure backend quality, reliability, and security. These tests complement manual testing by validating business logic, data integrity, and critical security requirements, while manual testing focuses on usability and user experience.

---

## Current Status

- **26 automated tests implemented and passing**
- **96% code coverage**
- Execution time: approximately 9.5 seconds

---

## Test Coverage

The automated test suite validates the following completed user stories:

| User Story | Module | Tests |
|-----------|--------|------:|
| HU-WEB-01 – User Login | Authentication | 2 |
| HU-WEB-02 – User Registration | Authentication | 4 |
| HU-WEB-03 – Energy Dashboard | Energy Service | 11 |
| HU-WEB-06 – User Profile Management | Authentication | 2 |
| HU-COM-04 – Security and Data Protection | Global | 3 |

---

## Testing Strategy

The suite combines multiple testing approaches:

- **Unit Tests:** Validate isolated business logic and database operations.
- **Integration Tests:** Verify interactions between modules and data isolation.
- **Scenario Tests:** Cover happy paths, alternative flows, and edge cases.
- **Property Tests:** Ensure critical invariants such as password security and data integrity.

---

## Example Automated Test

```python
def test_create_energy_data_with_zero_values(
    self,
    test_db: Session,
    test_user: User,
    cleanup_db
):
    """Test creation with zero production values."""
    
    # Arrange
    energy_data = EnergyDataCreate(
        energy_produced_kwh=0.0,
        energy_consumed_kwh=50.0,
    )

    # Act
    created_data = create_energy_data(
        test_db,
        test_user.id,
        energy_data
    )

    # Assert
    assert created_data.energy_produced_kwh == 0.0
````

This test verifies that the system correctly handles valid edge cases where a household produces no energy during a given period, such as cloudy days or nighttime operation.

---

## Key Validated Features

### Authentication

* User login with valid credentials
* Rejection of unregistered users
* New user registration
* Duplicate email prevention
* Secure password hashing with bcrypt

### User Profile

* Successful profile updates
* Preservation of immutable fields such as user ID and password hash

### Energy Dashboard

* Energy record creation
* Support for zero-value records
* Daily production, consumption, and net balance calculations
* Historical queries
* 7-day and custom-range chart generation
* Correct handling of negative energy balances

### Security

* Complete isolation of energy data between users
* Protection against unauthorized data access

---

## Complementarity with Manual Testing

Automated testing focuses on:

* Business rules
* Data consistency
* Security controls
* Regression prevention
* Edge cases

Manual testing focuses on:

* Usability
* Accessibility
* Responsive design
* End-to-end workflows
* User satisfaction

---

## Tools Used

* **Framework:** Pytest
* **Database:** SQLite (in-memory)
* **Coverage:** Pytest-Cov


---

## Conclusion

The automated testing strategy provides strong confidence in the backend's reliability and security. All completed user stories are covered by multiple automated tests, ensuring safe deployments and early detection of regressions.

Para ver más información, consulta la [[Documentación completa]].
