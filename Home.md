## Project Overview
This project consists of porting an existing mobile application into a web application for energy communities. The platform allows households and companies to monitor their energy production and consumption and to trade energy within the community.

In addition, the system includes a forecasting module that predicts future energy consumption and production using collected data. These predictions support decision-making and improve energy distribution between households with energy surplus and households with energy deficit.

## Tecnologies

### Frontend
- React/next.js
- TailwindsCSS
- Websockets
- Chart.js
### Backend
- Node.js o Python FastApi
- JWT Auth
- API Rest
### Base de Datos
- PostgreSQL

### Predicción y Datos
- Python
- Pandas/ Numpy
- AI Agent
### Despliegue
- Docker

## Core Features

### Users and Communities 
- User registration and login.
- Profile management.
- User-to-Communities association.
- Role support:
  - Producer 
  - Consumer 
  - Community administrator

### Energy Management
- Energy production tracking (kWh).
- Energy consumption tracking (kWh).
- Automatic calculation of:
  - Surplus energy
  - Energy deficit
  - Net energy balance

### Internal Energy Market
- Manual or automatic publishing of available surplus energy.
- Energy purchasing by deficit households.
- Transaction history.
- Price and availability visualization.

### Real-Time Dashboard
- Total community production.
- Total community consumption.
- Energy available for sale.
- Communities with deficit.
- Communities with surplus.
- Daily, weekly, and monthly averages and metrics.

### Intelligent Forecasting
- Communities consumption forecasting.
- Communities  production forecasting.
- Net energy balance prediction.
- Predicted vs actual comparison.
- Alerts such as:
  - "A deficit is expected tomorrow"
  - "High surplus is expected"
  - "It is recommended to buy energy now"

