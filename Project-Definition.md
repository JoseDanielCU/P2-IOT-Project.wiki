### Problem Description and Software Solution
Energy communities are collaborative systems where households can produce, consume, and exchange energy locally, typically using renewable sources such as solar panels. In these communities, some households generate more energy than they need (surplus), while others do not generate enough to cover their consumption (deficit).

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
| Juan Jose Vargas| [email@eafit.edu.co] | N/A |
| Arturo Arias Murgueytio | [afmurgueya@eafit.edu.co] | N/A |
| Samuel Gutierrez Jaramillo | [sgutierr28@eafit.edu.co] | N/A  |

> Note: Roles may overlap depending on the team organization.
#### Target Audience
The system is designed to be used by the following types of users:

- **ProducerS**  
  Households that generate more energy than they consume. Their main goal is to sell surplus energy to the community.

- **ConsumerS**  
  Households that generate less energy than they consume. Their main goal is to purchase energy from the community to cover their deficit.

- **Mixed**  
  Households that sometimes produce surplus and sometimes experience deficit depending on time and conditions.

- **Community administrators (optional)**  
  Users responsible for monitoring community metrics, managing the system, and ensuring correct operation of the platform.

#### Context and External Systems
The platform is expected to interact with:
- **Web browsers** (desktop and mobile) for user access.
- **Database systems** for storing user data, energy records, and transactions.
- **Forecasting and analytics services** to generate predictions.
- **Optional IoT or smart meter sources** (simulated in this project if real devices are not available).

