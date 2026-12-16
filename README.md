# 🎢 Amusement Park Operations Simulation Using Simio

<p align="center">
  <strong>Operations Analytics | Discrete-Event Simulation | Simio</strong>
</p>

---

## 🎡 Project Overview

This project involves developing a discrete-event simulation model of an amusement park using **Simio** to analyze customer movement, waiting times, attraction utilization, and customer satisfaction.

The simulation models customer interactions with different attractions, including the Roller Coaster, Ferris Wheel, Arcade, Concessions, Carnival Games, and Bathrooms.

A special focus is placed on the **Big Board**, which serves as the central decision-making point that directs customer flow throughout the park based on customer preferences, previous visits, and remaining time.

The project also investigates how Fast Pass availability influences waiting times and customer satisfaction compared to Regular customers.

## 🎯 Project Objectives

- Develop a simulation model representing amusement park operations.
- Analyze customer movement across different attractions.
- Model customer behavior and decision-making using process logic.
- Compare waiting times between Fast Pass and Regular customers.
- Evaluate the impact of different Fast Pass customer percentages on overall customer satisfaction.
- Recommend an appropriate Fast Pass issuance limit based on simulation results.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Simio | Discrete-event simulation and process modeling |
| Simulation Experiments | Scenario analysis and performance evaluation |

## 🏗️ Model Development

The amusement park simulation consists of several interconnected components:

**1. Customer Arrival**
- Customers enter the amusement park based on a time-varying arrival rate defined through a rate table.
- Customers are classified as Fast Pass or Regular customers using a customer data table.

**2. Big Board – Customer Decision-Making**

The Big Board acts as the central routing mechanism of the amusement park.

It determines customer destinations based on:
- Remaining time in the park.
- Arcade preferences.
- Previous visits to Concessions.
- Maximum permitted bathroom visits.

A random discrete selection function is used to determine the next destination from the available attractions.

**3. Attractions and Facilities**

The simulation includes:
- Roller Coaster
- Ferris Wheel
- Arcade
- Concessions
- Carnival Games
- Bathrooms

Each attraction is modeled with specific processing times, capacities, and queue constraints.

**4. Queue Management and Priority Processing**

- Fast Pass customers receive priority over Regular customers at the Roller Coaster and Ferris Wheel.
- Queue capacities and processing times are incorporated into the model.
- Customer waiting times are recorded to evaluate service performance.

**5. Customer Satisfaction Tracking**

Customer satisfaction is evaluated using a 10-minute waiting-time threshold for the Roller Coaster and Ferris Wheel.

## 📊 Simulation Experiments & Analysis

Simulation experiments were conducted by varying the percentage of Fast Pass customers from **5% to 50%, in increments of 5%**.

The analysis focused on:

- Average waiting times for Fast Pass and Regular customers.
- Maximum waiting times for both customer categories.
- Average number of Fast Pass and Regular customers in the park.
- Waiting times at the Roller Coaster and Ferris Wheel.
- Average bathroom queue length and waiting time.
- Customer satisfaction under different Fast Pass percentages.

## 🔍 Key Findings

- Regular customers generally experience longer waiting times than Fast Pass customers, particularly at the Roller Coaster.
- The Fast Pass advantage is more pronounced at the Roller Coaster because of its relatively lower throughput compared to the Ferris Wheel.
- As the percentage of Fast Pass customers increases, waiting times increase for both customer categories.
- Fast Pass customers experience considerably lower maximum waiting times than Regular customers.
- The average bathroom queue consists of approximately 2–3 customers, with an average waiting time of around 2 minutes.

## 💡 Managerial Recommendations

Based on the simulation experiments:

- A maximum Fast Pass issuance limit of **20%** is recommended to maintain Fast Pass customer satisfaction above 60% while keeping overall customer satisfaction above 65%.
- A **5% Fast Pass limit** produces the most favorable outcome from an overall customer satisfaction perspective.

These findings demonstrate the trade-off between Fast Pass availability, queue management, and customer satisfaction.

## 📄 Project Documentation

The complete project report provides detailed documentation of the simulation model, including:

- Amusement park simulation layout.
- Simio model development and process logic.
- Customer routing and queue management.
- Attraction properties and resource configurations.
- Fast Pass vs. Regular customer waiting-time analysis.
- Simulation experiment results.
- Managerial recommendations.

**[📘 View Complete Project Report (PDF)](Project_Report.pdf)**

## 📁 Repository Structure

```text
amusement-park-simulation/
│
├── README.md
├── Amusement_Park.spfx
└── Project_Report.pdf
```

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Developing discrete-event simulation models.
- Modeling complex customer flows and decision-making processes.
- Implementing queue management and priority-based service systems.
- Conducting simulation experiments and scenario analysis.
- Interpreting simulation results to support operational decision-making.

---

**Course:** POM 5410 – Operations Analytics  
**Simulation Software:** Simio



