# Cooling-Fan-Replacement-Policy-Monte-Carlo-Simulation
Monte Carlo simulation-based evaluation of cooling fan replacement policies for a data center. Compares replacing a single failed fan vs. replacing all fans using Excel and Python, incorporating failure probabilities, technician delays, downtime, and labor costs.

## Project Overview
This project evaluates maintenance policies for a data center’s critical server cooling system using **Monte Carlo simulation**. The system relies on three identical cooling fans, and a failure of any fan causes a complete server shutdown. Two replacement policies are analyzed to estimate their cost impact when replacing 45 fans.

##  Business Problem
- Fan failures cause server downtime and operational losses  
- Technician arrival times and fan lifetimes are uncertain  
- Management must decide whether to:
  1. Replace only the failed fan (Current Policy)
  2. Replace all three fans when one fails (Proposed Policy)

 ## Methodology

### Policies Simulated
- **Current Policy:** Replace only the failed fan  
- **Proposed Policy:** Replace all three fans upon any failure  

### Cost Components
- Fan cost: $32 per unit  
- Downtime cost: $10 per minute  
- Technician labor cost: $30 per hour  
- Replacement time:
  - 1 fan: 20 minutes  
  - 2 fans: 30 minutes  
  - 3 fans: 40 minutes  

### Random Variables
- Fan lifetime (discrete probability distribution)
- Technician arrival delay (discrete probability distribution)


## Tools Used
- **Excel:** Monte Carlo simulation models  
- **Python:** Automated simulation using random sampling  
- Libraries: `random`, `numpy`, `pandas`

## Key Outputs
- Total maintenance cost under each policy  
- Downtime and labor cost comparison  
- Performance evaluation using KPIs  
- Data-driven recommendation to management  
