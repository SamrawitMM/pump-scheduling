# Green Pump Scheduling

Water utilities use a lot of electricity to pump drinking water into storage tanks. In Germany, electricity is cheaper and greener at some hours than others. This project decides, every day, when each pump should run, so the tanks stay safely full while cost and CO₂ go down. Every decision comes with a plain-language reason for the control-room operator.

It uses real German electricity prices, solar data and weather forecasts, and tests every plan on a simulated water network. It does not control real pumps.

**Status:** Week 1 of 22, setup and learning.

## Team

| Role | Owns | Name |
| --- | --- | --- |
| R1 + R2 Data & Simulation | Data, database, simulated water network, safety check | |
| R3 Machine Learning | Demand and solar forecasts | |
| R4 Optimization | Pump scheduler and its explanations | |
| R5 Platform | API, dashboard, GitHub setup, deployment | |
