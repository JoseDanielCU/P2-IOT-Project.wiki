### Problem Description and Software Solution
Energy communities are collaborative systems where Communitiescan produce, consume, and exchange energy locally, typically using renewable sources such as solar panels. In these communities, some generate more energy than they need (surplus), while others do not generate enough to cover their consumption (deficit).

The main challenge is managing these imbalances efficiently, since renewable energy production is variable and demand can change significantly throughout the day. Without a centralized digital platform, the community lacks real-time visibility, structured energy trading, and forecasting tools to support decision-making.

This project proposes a web-based platform (ported from an existing mobile application) that enables:
- Real-time monitoring of household and community energy production and consumption.
- A community-level internal energy trading system (buying and selling surplus energy).
- A forecasting module that predicts future consumption and production using historical data.
- Dashboards and analytics to support energy management and improve the balance between supply and demand.

### Project Team Members and Roles
| Name | Institutional Email | Role |
|------|----------------------|------|
| Jose Daniel Castañeda Urdinola | [jdcastaneu@eafit.edu.co] | N/A |
| Martin Caballero Laverde | [mcaballerl@eafit.edu.co] | N/A |
| Juan Jose Vargas| [jjvargasl@eafit.edu.co] | N/A |
| Arturo Arias Murgueytio | [afmurgueya@eafit.edu.co] | N/A |
| Samuel Gutierrez Jaramillo | [sgutierr28@eafit.edu.co] | N/A  |

> Note: Roles may overlap depending on the team organization.
#### Target Audience
The system is designed to be used by the following types of users:

- **Producers**  
  Communities that generate more energy than they consume. Their main goal is to sell surplus energy to the community.

- **Consumers**  
  Communities that generate less energy than they consume. Their main goal is to purchase energy from the community to cover their deficit.

- **Mixed**  
  Communities that sometimes produce surplus and sometimes experience deficit depending on time and conditions.

- **Community administrators (optional)**  
  Users responsible for monitoring community metrics, managing the system, and ensuring correct operation of the platform.

#### Context and External Systems
The platform is expected to interact with:
- **Web browsers** (desktop and mobile) for user access.
- **Database systems** for storing user data, energy records, and transactions.
- **Forecasting and analytics services** to generate predictions.
- **Optional IoT or smart meter sources** (simulated in this project if real devices are not available).

### Interaction Process (User Flows)
This section describes how each user type interacts with the system.

#### Producer Flow
1. User logs into the platform.
2. User views current production, consumption, and surplus.
3. The system calculates available surplus energy.
4. The user publishes surplus energy for sale (manual or automatic).
5. The system matches surplus with community demand.
6. The user can view trading history and earnings.

#### Consumer Flow
1. User logs into the platform.
2. User views current consumption, production, and deficit.
3. The system calculates required energy.
4. The user requests to purchase energy from the community.
5. The system matches demand with available surplus.
6. The user can view trading history and expenses.

#### Community Administrator Flow 
1. Admin logs into the platform.
2. Admin views community-level dashboards.
3. Admin monitors total surplus/deficit and overall performance.
4. Admin can generate reports and monitor anomalies.

### Interaction Diagram
<img width="1920" height="1080" alt="Diagrama de Flujo" src="https://github.com/user-attachments/assets/661a3b25-6946-48f9-8470-8a4a2a031b72" />
