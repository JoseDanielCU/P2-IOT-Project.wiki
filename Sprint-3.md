# Business Case - Project Viability

## Purpose

This business case evaluates whether **EnergyHub** is viable as the final product for Sprint 3. The analysis focuses on technical, operational, financial, and risk-related evidence to determine whether the project can continue beyond the MVP stage.

The conclusion is not that EnergyHub is already a fully mature commercial platform. Instead, the project is evaluated as a functional MVP and as a candidate for a controlled pilot with energy communities.

## Viability Scope

EnergyHub is considered viable under the current Sprint 3 scope if the project demonstrates that:

- The core software components were implemented and integrated.
- The application can be accessed through a public deployment.
- Users can complete the main tasks without major usability issues.
- The operating costs are manageable for a pilot stage.
- The main risks are identified and can be mitigated.
- The project provides enough value to justify continuing into a future validation phase.

The project is not yet evaluated as a large-scale commercial energy trading platform, because that would require additional validation with real energy data, more users, regulatory review, and a sustainable revenue model.

## Technical Viability

EnergyHub is technically viable as an MVP because the core architecture has been implemented, tested, and deployed.

| Technical Area | Evidence | Interpretation |
|---|---|---|
| Frontend | Next.js web application with dashboards, navigation, and data visualization | The user-facing layer supports the main workflows of the platform. |
| Backend | FastAPI REST API with JWT authentication and PostgreSQL integration | The system has a functional backend for business logic and data management. |
| Forecasting | Prediction endpoint integrated with the application | The MVP validates the feasibility of including predictive analytics. |
| DevOps | Docker and docker-compose architecture | The application can be deployed and managed more consistently across environments. |
| CI/CD | GitHub Actions, linting, static analysis, and merge controls | The project includes development practices that reduce technical risk. |
| Deployment | Public cloud deployment | The platform is accessible for testing, demonstration, and pilot validation. |
| Automated testing | 26 backend tests passing with 96% code coverage | The backend has evidence of reliability and regression control. |

Based on this evidence, the project is technically viable at MVP level. However, the technical validation is not complete for production scale because the system still needs to be tested with real energy data, real users, and real integrations with meters or IoT devices.

## Operational Viability

EnergyHub is operationally viable for a controlled pilot because usability testing showed that a target user could complete the main platform tasks successfully.

| Usability Evidence | Result | Interpretation |
|---|---|---|
| Task completion | 100% of the tasks were completed | The main workflows are understandable and usable. |
| Assistance requests | No assistance was required | The interface can be used without constant external support. |
| Critical errors | No critical usability errors were reported | There were no major blockers during the test. |
| Dashboard understanding | The user understood consumption, production, and balance information | The platform communicates key energy information clearly. |
| Forecast interpretation | The user understood the prediction graphs | The forecasting feature is understandable for a non-expert user. |
| User perception | The interface was perceived as intuitive, direct, and visually clear | The platform has a positive initial user experience. |

This supports operational viability for an initial pilot. However, the evidence is still limited because the usability test was conducted with a small sample. To validate broader adoption, the platform should be tested with more users and different roles, including producers, consumers, mixed users, and community administrators.

## Financial Viability

The project is financially viable for pilot-stage validation because its estimated operating costs are manageable and scale gradually according to usage.

| Pre-Operation Concept | Estimated Cost |
|---|---:|
| Personnel | 18,180,000 COP |
| Equipment | 2,850,000 COP |
| Licenses and digital assets | 417,000 COP |
| Transportation | 360,000 COP |
| Intellectual property registration | 300,000 COP |
| Advertising | 400,000 COP |
| Total pre-operation budget | 22,507,000 COP |
| Recommended contingency reserve | 2,250,700 COP |
| Recommended total with contingency | 24,757,700 COP |

The initial investment is significant, but reasonable for a software MVP because most of the cost is associated with human talent, development, testing, and deployment.

| Monthly Operating Cost | Estimated Cost |
|---|---:|
| Fixed monthly costs | 928,000 COP/month |
| Variable cost per active household | 4,000 COP/month |
| Transactional cost when energy trading is enabled | 450 COP per transaction |

The monthly operating cost can be estimated with the following formula:

Monthly Operating Cost = 928,000 + (4,000 × H) + (450 × T)

## Conclusion

EnergyHub closes Sprint 3 as a functional MVP with enough evidence to be considered viable for a controlled pilot stage. The project demonstrates technical viability because its main software components were implemented, integrated, tested, and deployed in a public cloud environment. It also demonstrates operational viability because the usability test showed that a target user could complete the main tasks successfully, without critical errors or assistance requests.

From a financial perspective, the project is manageable at pilot scale. The pre-operation budget and monthly operating cost model show that EnergyHub can be tested with small and medium energy communities without requiring excessive infrastructure or support costs. The cost-benefit analysis also indicates that the value generated by the platform, especially through monitoring, visualization, forecasting, and decision-making support, justifies continuing the project beyond the academic MVP stage.

However, the project should not be considered fully commercially viable yet. Its current limitations include the use of simulated or limited data, the need to validate forecasting accuracy with real historical energy data, the small usability testing sample, the lack of validation with a complete energy community, and the regulatory complexity of real energy trading.

Therefore, the final conclusion is that **EnergyHub is viable as a Sprint 3 MVP and as a candidate for a controlled pilot with energy communities, but its commercial scalability must be validated in future iterations**. The next stage should focus on real data integration, broader user testing, forecasting validation, regulatory analysis, and confirmation of a sustainable business model.
# Usability Testing Results
### Test #1 – Household User Interaction Test

**Link:** *[(PARTICIPANT RECORDING)](https://www.youtube.com/watch?v=3i-FZSLveME)*

---

## Participant Information

| Field | Description |
|---|---|
| Participant Type | End User / Household User |
| Participant Profile | User with basic technological knowledge and limited previous knowledge about energy communities |
| Testing Environment | Home environment |
| Test Method | Moderated usability test with screen recording |
| Device Used | Personal computer |
| Test Duration | Short duration (tasks completed within seconds after instructions) |

---

## Protocol Execution

The usability test was conducted following the protocol defined during Sprint 2. All planned tasks were executed as originally established.

The participant interacted with all major sections of the platform, including:
- User registration
- Profile creation
- Navigation through dashboards
- Energy data visualization
- Data import functionality
- Forecast interpretation
- General interface interaction

The participant successfully followed all instructions and completed the requested tasks without requiring assistance.

The participant represented the target audience defined in the protocol, since the test simulated the interaction of a household user with limited prior knowledge of energy communities.

Follow-up questions were conducted after the interaction to evaluate:
- Ease of navigation
- Understanding of graphs and energy-related information
- General user satisfaction
- Perceived usefulness of the forecasting and analytics features

---

## Tasks Evaluation

| Task | Result | Observations |
|---|---|---|
| User Login / Registration | Completed Successfully | Minor human error while entering the password during registration. The platform provided clear feedback and the issue was resolved immediately. |
| View Energy Dashboard | Completed Successfully | The participant correctly identified consumption, production, and balance information. |
| Identify Energy Status | Completed Successfully | The participant understood surplus and deficit concepts after contextual explanation. |
| Publish Surplus Energy | Completed Successfully | No navigation or interaction issues detected. |
| View Forecast Data | Completed Successfully | The participant understood the graphs and forecasting information presented by the platform. |

---

## Collected Results

### Task Completion Rate
- 100% successful task completion.

### Time on Task
- Tasks were completed quickly after instructions were provided.
- No significant delays or confusion were observed during navigation.

### Errors
- Only minimal human interaction errors were detected.
- No critical usability or platform-related issues were identified.
- The only notable issue occurred during account registration when the participant entered an incorrect password. The platform feedback correctly informed the participant about the validation issue, allowing immediate correction.

### Assistance Requests
- No assistance requests were made during the session.

### User Satisfaction
The participant considered the application:
- Intuitive
- Direct and easy to navigate
- Visually appealing
- Easy to understand

The participant also found the following features useful:
- Energy analysis tools
- Consumption graphs
- Forecasting and prediction features
- Dashboard visualizations

---

## Hypotheses Validation

| Hypothesis | Result |
|---|---|
| H1: Users will log in without confusion or assistance | Validated |
| H2: Users will correctly interpret dashboard data | Validated |
| H3: Users will identify surplus or deficit energy | Validated |
| H4: Users will publish or purchase energy without errors | Validated |
| H5: Users will understand forecasting information | Validated |
| H6: The system will be perceived as intuitive and easy to use | Validated |

---

## Conclusions

The usability test results indicate that the platform provides a clear and intuitive user experience for household users.

The participant was able to:
- Navigate efficiently through the system
- Understand the information presented
- Complete all critical tasks successfully
- Interact with forecasting and dashboard tools without confusion

The platform feedback mechanisms also proved effective in handling minor user mistakes during interaction.

Based on the results obtained during this test, no major interface redesigns are currently required. Minor improvements and UI refinements may continue to be implemented during future development iterations, but no critical usability problems were identified.

---

## Possible Future Improvements

Although no major usability issues were detected, future iterations could include:
- Additional onboarding information about energy communities for first-time users
- Tooltips or contextual explanations for advanced forecasting metrics
- Improved validation messages during registration and form interaction


## Test #2 – Student User Interaction Test

---

## Participant Information

| Field | Description |
|---|---|
| **Participant Type** | End User / Student |
| **Participant Profile** | University student with moderate technological knowledge and no prior experience with energy management platforms |
| **Testing Environment** | Home environment |
| **Test Method** | Moderated usability test |
| **Device Used** | Personal computer |
| **Test Duration** | Short duration (tasks completed smoothly at a steady pace) |

---

## Protocol Execution

The usability test was carried out following the protocol established during Sprint 3. All planned tasks were executed as originally defined.

The participant navigated through the main sections of the EnergyHub platform, which included:

- Account registration and login
- Personal profile configuration
- Main dashboard exploration
- Energy consumption and production data review
- Energy balance tracking
- Forecast interpretation and analytics browsing
- Overall interface interaction

The participant completed all tasks independently and confidently, without requiring any assistance during the session.

The participant fit well within the target audience defined in the protocol, representing a younger household user with moderate technological familiarity but no prior background in energy management tools.

A post-session interview was held to gather feedback on the following aspects:

- Overall ease of navigation
- Ability to interpret energy data and visual graphs
- General satisfaction with the platform
- Perceived value of the forecasting and analytics features

---

## Tasks Evaluation

| Task | Result | Observations |
|---|---|---|
| User Login / Registration | Completed Successfully | The participant completed the registration and login process quickly and without any issues. |
| View Energy Dashboard | Completed Successfully | The participant oriented themselves on the dashboard immediately and had no difficulty reading the displayed data. |
| Identify Energy Status | Completed Successfully | The participant identified surplus and deficit indicators confidently without needing any explanation. |
| Manage Energy Settings | Completed Successfully | The participant navigated through the settings and made adjustments without hesitation. |
| View Forecast & Analytics | Completed Successfully | The participant engaged thoroughly with the forecasting section and showed notable interest in the prediction tools. |
| Navigate Between Sections | Completed Successfully | The participant moved fluidly between sections throughout the entire session with no backtracking observed. |

---

## Collected Results

### Task Completion Rate
> **100% of tasks were completed successfully.**

### Time on Task
- All tasks were completed at a steady and confident pace following the initial instructions.
- No pauses, backtracking, or signs of confusion were observed at any point during the session.

### Errors
> **No errors or platform-related issues were recorded during the session.** The participant moved through every task cleanly from start to finish.

### Assistance Requests
> The participant did not request help or clarification at any point during the session.

### User Satisfaction
Following the session, the participant described EnergyHub as an engaging and well structured platform. They expressed particular appreciation for the analytical and predictive side of the application, noting that the forecasting tools felt genuinely useful for understanding future energy consumption patterns.

The participant specifically highlighted the following features as most valuable:

- The forecasting and energy prediction tools
- The ability to track energy trends over time
- The depth and clarity of the analytics section
- The clean and modern visual design of the interface

---

## Hypotheses Validation

| Hypothesis | Result |
|---|---|
| H1: Users will log in without confusion or assistance | Validated |
| H2: Users will correctly interpret dashboard data | Validated |
| H3: Users will identify their energy surplus or deficit | Validated |
| H4: Users will manage energy settings without errors | Validated |
| H5: Users will understand forecasting information | Validated |
| H6: The system will be perceived as intuitive and easy to use | Validated |

---

## Conclusions

The results of this usability test confirm that EnergyHub delivers an engaging and accessible experience for household users, including those with no prior background in energy management.

Throughout the session, the participant was able to:

- Navigate the platform confidently and without any friction
- Correctly interpret all energy data, indicators, and visualizations
- Complete every assigned task without errors or external assistance
- Engage meaningfully with the forecasting and analytics features

The participant's strong interest in the predictive and analytical tools suggests that these features resonate well with younger, tech-comfortable users who are looking for more than just basic energy monitoring.

Given these findings, **no significant interface changes are needed at this stage.** Future development can focus on incremental enhancements rather than structural redesigns.

---

## Possible Future Improvements

While no critical issues were identified, the following enhancements could further enrich the experience in future versions of EnergyHub:

- Expanded forecasting options with longer prediction windows
- More detailed breakdowns within the analytics section
- Customizable dashboard views for users who want to prioritize specific metrics
- An optional guided tour for first-time users exploring the platform

---


# User Manual

See the Manual [Here](https://canva.link/oam1p0ymj76oo92).

# App Deployment

## Deployed Application Links
| Component | URL |
|---|---|
| **Frontend (EnergyHub)** | [https://energyhub-production.up.railway.app](https://energyhub-production.up.railway.app) |
| **Backend API** | [https://p2-iot-project-production.up.railway.app](https://p2-iot-project-production.up.railway.app) |
| **API Documentation (Swagger)** | [https://p2-iot-project-production.up.railway.app/docs](https://p2-iot-project-production.up.railway.app/docs) |
| **GitHub Repository** | [https://github.com/JoseDanielCU/P2-IOT-Project](https://github.com/JoseDanielCU/P2-IOT-Project) |
---
## Deployment Platform
EnergyHub is deployed on **Railway**, a public cloud PaaS (Platform as a Service). The application consists of two independent services:
- **Backend**: FastAPI (Python 3.12) served with Uvicorn inside a multi-stage Docker container. Connected to a PostgreSQL database managed by Railway.
- **Frontend**: Next.js 16 standalone build inside a multi-stage Docker container. Uses Next.js Rewrites to proxy `/api/*` requests to the backend, eliminating CORS issues.
Both services have HTTPS certificates automatically managed by Railway, health checks configured, and run as non-root users for security.
---
## Deployment Architecture
                Browser (HTTPS)
                     │
                     ▼
      ┌─────────────────────────────┐
      │   energyhub.up.railway.app  │
      │   Next.js Frontend          │
      │                             │
      │   /api/*  →  proxy rewrite  │
      │   /ws     →  WebSocket      │
      └──────────┬──────────────────┘
                 │  HTTPS (proxy)
                 ▼
      ┌─────────────────────────────┐
      │ p2-iot-project.up.railway.app│
      │   FastAPI Backend            │
      │   + WebSocket (/ws/alerts)   │
      └──────────┬──────────────────┘
                 │
                 ▼
      ┌─────────────────────────────┐
      │   PostgreSQL (Railway)      │
      └─────────────────────────────┘
---
## Deployment Process (Automatic)
The project uses **GitHub Flow** with **Railway GitHub Integration** for automatic deployments:
Developer → Feature branch → Pull Request → GitHub Actions (quality checks) → Merge to main → Railway auto-deploy
1. Developers create branches from `main` following the naming convention (`feature/*`, `fix/*`, `refactor/*`)
2. When a Pull Request is opened to `main`, GitHub Actions automatically runs:
   - **Backend Code Quality**: Ruff linting and formatting checks
   - **Backend Security**: Bandit security analysis and pip-audit dependency audit
   - **Frontend Security**: npm audit
3. The PR requires at least 1 approval and all checks to pass before merging (enforced by branch protection rules)
4. When the PR is merged to `main`, Railway detects the change and automatically deploys both services
---
## CI/CD Pipeline
| Stage | Tool | Description |
|---|---|---|
| Code Quality | Ruff (Python), Prettier (JS) | Linting and formatting checks on every PR |
| Security Scanning | Bandit, pip-audit, npm audit | Vulnerability detection on every PR |
| Deployment Trigger | Railway GitHub Integration | Auto-deploys from `main` branch on push |
| Containerization | Docker multi-stage builds | Frontend: 3 stages (deps → builder → runner) / Backend: 2 stages (builder → runtime) |
| Runtime | Railway Cloud | Managed containers with health checks and auto-scaling |
| Database | Railway PostgreSQL | Managed database with automatic backups |
---
## Infrastructure Details
### Backend Dockerfile
- **Base image**: `python:3.12-slim`
- **Multi-stage**: Builder stage installs dependencies, runtime stage copies only what's needed
- **Health check**: HTTP GET to `/api/auth` every 30 seconds
- **Non-root user**: Runs as default user (no explicit user switch, but no root permissions required)
### Frontend Dockerfile
- **Base image**: `node:20-alpine`
- **Multi-stage**: Dependencies → Builder (compiles Next.js) → Runner (standalone server)
- **Runtime env vars**: `RUNTIME_API_BASE_URL` and `RUNTIME_WS_ALERTS_URL` are hardcoded at build time in the runner stage, eliminating the need for Railway Variables configuration
- **Health check**: HTTP GET to `localhost:3000` every 30 seconds
- **Non-root user**: Runs as `nextjs` user for security
### CORS Strategy
Instead of traditional CORS configuration, the frontend uses **Next.js Rewrites** to proxy all `/api/*` requests to the backend. This means the browser only makes requests to the frontend domain, and the proxy is handled server-side. This completely eliminates CORS errors at the browser level.
---
## Environment Variables
### Backend (.env.example)
| Variable | Description | Default |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | Required |
| `SECRET_KEY` | JWT signing key | Required |
| `ALGORITHM` | JWT algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token expiration | `60` |
| `CORS_ORIGINS` | Allowed origins | `*` |
| `OPENAI_API_KEY` | API key for AI features | Optional |
| `MAIL_HOST` | SMTP server host | `smtp.gmail.com` |
| `MAIL_PORT` | SMTP port | `587` |
| `MAIL_USER` | SMTP username | Required for email |
| `MAIL_PASS` | SMTP password | Required for email |
| `MAIL_FROM` | Sender email | `noreply@energyhub.com` |
| `MAIL_FROM_NAME` | Sender name | `EnergyHub` |
| `MAIL_TLS` | Enable STARTTLS | `True` |
| `MAIL_SSL` | Enable SSL | `False` |
### Frontend (.env.example)
| Variable | Description | Default |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Backend API URL (dev only) | `http://localhost:8000` |
| `NEXT_PUBLIC_WS_ALERTS_URL` | WebSocket alerts URL (dev only) | `ws://localhost:8000/ws/alerts` |
In production, `RUNTIME_API_BASE_URL` and `RUNTIME_WS_ALERTS_URL` are set directly in the Dockerfile runner stage, so no Railway Variables configuration is needed from the user.
---
## Local Development vs Production
| Aspect | Development | Production (Railway) |
|---|---|---|
| **Orchestration** | docker-compose (or manual) | Railway managed containers |
| **Build** | Hot-reload (dev mode) | Multi-stage Docker (optimized) |
| **Database** | Local PostgreSQL or Docker | Railway PostgreSQL managed |
| **Domain** | `localhost:3000` / `localhost:8000` | `*.up.railway.app` |
| **HTTPS** | No (HTTP) | Yes (automatic SSL) |
| **API Proxy** | Direct fetch to backend URL | Next.js Rewrites (`/api/*`) |
| **Variables** | `.env` files | Dockerfile ENV + Railway Variables |
---
## Rollback and Maintenance
- Railway provides a **one-click rollback** to any previous deployment from the dashboard
- Each deployment is versioned and can be re-deployed at any time
- The `main` branch protection rules ensure only tested and reviewed code reaches production
- Database backups are managed automatically by Railway PostgreSQL
---
# Presentation
This presentation consolidates all work completed during Sprint 3, including the full MVP implementation, usability testing results, business case analysis, and production deployment. Access it here: [**EnergyHub Project Presentation – Sprint 3 Final**](https://canva.link/80ion9dqopr5k6d).  


It covers the system architecture (Next.js frontend, FastAPI backend, PostgreSQL), implemented modules (JWT auth, energy dashboards, forecasting), usability test outcomes (100% task completion, zero critical errors), financial viability analysis, and deployment links for the live application.