# 1. Business Description
## 1.1 Business Overview
This project focuses on the development of a web-based platform for energy communities, designed to support the monitoring, management, and exchange of energy between households and small-scale producers.

The platform addresses the growing need for digital tools in decentralized energy systems, where renewable energy sources such as solar power introduce variability in production and consumption. By combining real-time data visualization with forecasting capabilities, the system enables users to make informed decisions and optimize energy distribution within the community.

The project is developed in an academic and research-oriented context, supported by methodologies related to design engineering, innovation, and sustainable technologies.

### Background
The development of this project is influenced by research environments focused on innovation and technological development, particularly in areas such as renewable energy, modeling, and system design.

These research contexts emphasize the integration of engineering solutions with real-world needs, especially in sustainability and efficient resource management. This background supports the creation of platforms that not only provide technical functionality but also contribute to broader social and environmental goals.


## 1.2 Mission and Vision
### Mission
To develop an accessible and intelligent platform that enables energy communities to efficiently monitor, manage, and exchange energy through real-time data and predictive analytics.

### Vision
To contribute to the development of smart and sustainable energy systems by providing scalable digital solutions that support decentralized energy management and improve community-level decision-making.

### Core Values
- Teamwork
- Product Quality
- Respect
- Social responsability
- Empathy
- Excellence

# 2. Market Analysis
## 2.1 Market Research

The global energy sector is undergoing a massive shift. In 2025, energy investments exceeded $3.3 trillion, with $2.2 trillion dedicated to clean technologies. Within this transition, the P2P energy trading market is a high-growth standout, valued at $556.2 million in 2024 and projected to reach $10.38 billion by 2034. This surge is driven by the mass adoption of distributed solar, smart meters, and IoT infrastructure.

Regional Context:

Latin America: Renewable investments are expected to top $20 billion in 2025, with renewables making up 68% of the region's capacity.

Colombia: The regulatory climate is ideal. The 2022–2026 National Development Plan aims to create 20,000 energy communities. Furthermore, Resolution CREG 101 072 (2025) now permits collective generation and virtual user aggregation, paving the way for 1 GW of new renewable capacity.

## 2.2 Market Segmentation

We categorize our target market across three dimensions:

Geography: Primarily Colombia and LatAm, where 19 new projects in 2025 will add 2,550 MW of capacity. We also eye North American and European markets as mature secondary targets.

Community Type:

Residential: Rooftop solar owners with energy surpluses.

Mixed (Prosumers): Users fluctuating between surplus and deficit.

Community Managers: Entities balancing group energy loads.

Tech Readiness: * High-Tech: Communities with existing smart meters and IoT.

Standard: Communities using simulated or historical data for forecasting.

## 2.3 Target Customers

The platform serves three primary profiles:

Prosumer Households: The core users. They own solar panels and seek to lower bills through local trading. In Colombia, programs like Colombia Solar have already enabled thousands of families to eliminate electricity costs, generating billions in annual savings.

Key Motive: Economic savings and energy independence.

Community Administrators: Managers of residential complexes or cooperatives. With over 18,000 communities in Colombia expressing interest in renewable solutions in 2024, there is a massive demand for aggregate monitoring and anomaly detection tools.

Key Motive: Optimizing community balance and reducing grid reliance.

Environmentally Conscious Early Adopters: Households or small businesses without solar panels who want to purchase local green energy.

Key Motive: Sustainability and accessing cheaper renewable energy.

# 3. Product or Service

## 3.1 Product / Service Description

The proposed solution is a **web-based platform designed for energy communities** that enables households, small-scale renewable energy producers, and community administrators to **monitor, manage, and exchange energy within a local network**.

The platform provides an intuitive dashboard where users can visualize **real-time data about energy production and consumption**, particularly from renewable sources such as solar panels. Through this interface, users can better understand their energy behavior, track generation levels, and identify periods of surplus or deficit.

A key feature of the system is the **possibility of peer-to-peer (P2P) energy exchange**, allowing households that generate excess energy to share or trade it with other members of the community. This promotes a more efficient use of locally generated renewable energy and reduces dependence on the traditional power grid.

Additionally, the platform integrates **predictive analytics and forecasting tools** that analyze historical and current data to estimate future energy production and consumption. These insights help users and community managers make informed decisions about energy distribution and usage.

Community administrators also have access to management tools that allow them to **monitor aggregated energy data, detect anomalies, and optimize energy flows across the community**.

Overall, the platform addresses the challenges of decentralized energy systems by providing a digital solution that improves transparency, efficiency, and coordination in community-level energy management.

## 3.2 Value Proposition

The platform delivers value by providing **a digital infrastructure that enables energy communities to efficiently manage and exchange renewable energy**.

Unlike traditional energy management systems that focus on centralized grids or individual households, this solution is designed specifically to support **community-based energy ecosystems**, where multiple users interact, produce, and consume energy collaboratively.

The key benefits offered to users include:

* **Real-time monitoring of energy production and consumption**, allowing households to better understand and control their energy usage.
* **Peer-to-peer energy trading**, enabling users with surplus renewable energy to share or sell it within their community.
* **Predictive analytics**, helping users anticipate energy demand and generation variability.
* **Community-level energy management tools**, allowing administrators to oversee and optimize energy distribution.
* **Support for sustainable energy adoption**, encouraging the use of renewable sources and reducing reliance on traditional energy providers.

By combining **data analytics, real-time monitoring, and decentralized energy exchange**, the platform empowers communities to reduce costs, increase energy independence, and contribute to a more sustainable energy system.


# 4. Design of Functional Test Cases

Functional testing is used to verify that each feature of the system works according to the requirements defined in the user stories (HU) and system specifications.

Each test case defines the conditions, inputs, execution steps, and expected results used to validate a specific functionality of the system.

The functional tests are linked to the corresponding User Stories (HU) and Control Panel (CP) connections, allowing traceability between requirements, execution, and detected bugs.

---

## 4.1 Test Cases

Each test case follows a structured format to ensure consistency and traceability during execution.

### Test Case Format

| Field | Description |
|--------|------------|
| Test Case ID | Unique identifier (TC-XXX) |
| Related HU | User Story associated with the test |
| Description | Functionality being tested |
| Preconditions | Conditions required before execution |
| Steps | Actions to perform |
| Expected Result | Expected system behavior |
| Actual Result | Result obtained |
| Status | Pass / Fail |
| Bug ID | Bug reported if failed |

---

### TC-001 – User Registration

| Field | Value |
|--------|---------|
| Test Case ID | TC-001 |
| Related HU | HU-01 Register User |
| Description | Verify that a user can register |
| Preconditions | Backend running, database connected |
| Steps | 1. Open register page 2. Enter valid data 3. Click register |
| Expected Result | User created successfully |
| Actual Result | Pending |
| Status | Pending |
| Bug ID | — |

---

### TC-002 – Login with valid credentials

| Field | Value |
|--------|---------|
| Test Case ID | TC-002 |
| Related HU | HU-02 Login |
| Description | Verify login with correct credentials |
| Preconditions | User exists |
| Steps | 1. Open login page 2. Enter email/password 3. Click login |
| Expected Result | User logged in |
| Actual Result | Pending |
| Status | Pending |
| Bug ID | — |

---

### TC-003 – Login with invalid credentials

| Field | Value |
|--------|---------|
| Test Case ID | TC-003 |
| Related HU | HU-02 Login |
| Description | Verify error with wrong password |
| Preconditions | User exists |
| Steps | 1. Open login 2. Enter wrong password |
| Expected Result | Error message displayed |
| Actual Result | Pending |
| Status | Pending |
| Bug ID | — |

---

## 4.2 Testing and Bug Reporting

All functional tests are executed manually during development.

When a test fails, a bug report must be created.

### Bug Report Format

| Field | Description |
|--------|------------|
| Bug ID | Unique identifier |
| Test Case ID | Related test |
| HU | Related user story |
| Description | Error description |
| Steps to reproduce | How to generate the error |
| Expected result | Correct behavior |
| Actual result | Incorrect behavior |
| Status | Open / Fixed / Closed |
| Priority | Low / Medium / High |

---

### Example Bug Report

| Field | Value |
|--------|---------|
| Bug ID | BUG-001 |
| Test Case ID | TC-003 |
| HU | HU-02 Login |
| Description | System allows login with wrong password |
| Steps | Enter wrong password and click login |
| Expected | Error message |
| Actual | Login successful |
| Status | Open |
| Priority | High |

---

## 4.3 Connection / HU-CP-Errors

Each test case is connected to:

- HU → User Story  
- CP → Control Panel / Component  
- Error → Bug detected  

This ensures traceability between requirements and tests.

### Traceability Table

| HU | CP | Test Case | Error | Description |
|-----|-----|-----------|--------|------------|
| HU-01 | CP-Register | TC-001 | — | Register works |
| HU-02 | CP-Login | TC-002 | — | Login correct |
| HU-02 | CP-Login | TC-003 | BUG-001 | Login error |
| HU-03 | CP-IoT | TC-004 | — | Device connected |

---

### Traceability Flow


# 5. Software Quality

## 5.1 Naming Standards
Naming conventions are documented in a dedicated page because they apply to the entire codebase and all future sprints.

- See: [Naming Standards](Naming-Standards)

## 5.2 Static Code Analysis
Static analysis is documented in a dedicated page with tooling choices, strictness rationale, and execution evidence.

- See: [Static Code Analysis](Static-Code-Analysis)

## 5.3 Quality Automation and Governance
The branching strategy and CI/CD quality gates are documented separately because they define team-wide collaboration and delivery rules.

- See: [Git Branching Strategy](Git-Branching-Strategy)
- See: [CI/CD Quality Pipeline and Merge Gates](CI-CD-Quality-Pipeline-and-Merge-Gates)

## 5.4 Security and Vulnerability Analysis
Security scanning and dependency vulnerability management are documented in a dedicated page because they are continuous activities across all sprints.

- See: [Security and Vulnerability Analysis](Security-and-Vulnerability-Analysis)

# Extras
The project includes:
- A defined branching strategy (GitHub Flow)
- A CI pipeline integrated with the repository
- Pull request merge restrictions (green checks + peer approval)
- Security and dependency vulnerability scanning tools
