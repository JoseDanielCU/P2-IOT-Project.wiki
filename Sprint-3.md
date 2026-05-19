# Business Case (Project Viability) - Sprint 3
 
## Technical Viability Analysis
 
EnergyHub has demonstrated full technical viability across its three development sprints. The platform was built using proven, industry-standard technologies and all core modules are implemented, tested, and deployed.
 
| Dimension | Evidence |
|-----------|----------|
| Frontend | Next.js application with dynamic routing, role-based page access, and interactive data visualizations — fully functional |
| Backend | FastAPI REST API with JWT authentication, PostgreSQL integration, and AI forecasting endpoints — deployed and operational |
| AI Module | Forecasting model integrated into the `/api/predictions` endpoint and surfaced through the UI with predicted vs. actual comparison |
| DevOps | Dockerized multi-service architecture with `docker-compose` for development and production environments |
| CI/CD | GitHub Actions pipeline with automated linting, static analysis, and merge gate policies |
| Deployment | Application successfully deployed on a public cloud and accessible via internet |
 
The system architecture is modular and scalable: adding new communities, users, or data sources does not require structural changes. Containerization ensures portability across cloud providers.
 
## Operational Viability Analysis
 
The platform addresses a real and growing need within the energy sector, supported by favorable market conditions and strong regulatory alignment in Colombia. Resolution CREG 101 072 (2025) formally enables collective energy generation and virtual user aggregation, providing a direct legal foundation for the platform's operation. At the same time, over 18,000 communities in Colombia expressed interest in renewable energy solutions in 2024, and the global P2P energy trading market is projected to reach $10.38 billion by 2034.
 
Usability testing confirmed that target users can navigate the platform without prior training, which reduces adoption friction significantly. The codebase follows established naming standards and static analysis practices, and is fully documented, reducing long-term maintenance risk. Infrastructure costs are estimated at approximately $150,000 COP per month for cloud hosting, which is viable under a community-supported or subscription-based model.
 
## Cost-Benefit Analysis
 
| | Cost | Benefit |
|-|------|---------|
| Development (MVP) | ~120 person-hours across 3 sprints | Fully functional platform with monitoring, forecasting, alerts, and marketplace foundation |
| Cloud infrastructure | ~$150,000 COP/month | Publicly accessible application, scalable to multiple communities |
| Opportunity | Time investment from 5-person team | Replicable solution applicable to 20,000+ target communities in Colombia alone |
 
The cost of operating the platform is low relative to the economic value it can generate for communities through energy surplus monetization and deficit reduction.
 
## Conclusion
 
EnergyHub is both technically and operationally viable as a final product. The platform successfully delivers its core value proposition: enabling energy communities to monitor production and consumption in real time, anticipate energy imbalances through AI-powered forecasting, and configure proactive alerts — all through an accessible and hardware-independent web interface.
 
The regulatory environment in Colombia actively supports platforms of this nature, the market opportunity is significant and growing, and the technical architecture is proven, maintainable, and scalable. The internal energy marketplace, while not fully completed in Sprint 3, is the natural next step and does not affect the viability of the current MVP.
 
The project concludes Sprint 3 as a functional, deployed, and documented product ready for real-world use by energy communities.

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

# User Manual

# App Deployment