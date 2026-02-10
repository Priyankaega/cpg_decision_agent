
---

##  Project Overview

This project builds a Smart Decision Support Agent for a Consumer Packaged Goods (CPG) business using:

* Data Analytics
* Business Simulation
* Agent-based Orchestration
* Structured Testing

The system ingests multi-store, multi-SKU sales data and provides:

* Trend Analysis
* Promotion Impact Simulation
* Price Strategy Evaluation
* Strategic Business Recommendations
* Interactive CLI-based Agent

---
## Project structure
```text
smart-cpg-decision-agent/
│
├── notebooks/
│   │
│   ├── 01_EDA_and_Data_Loading
│   ├── 02_Trend_Anomaly_Detection
│   ├── 03_Scenario_Simulation
│   ├── utils_simulation
│   └── 04_Agent_CLI
│
├── tests/
│   ├── test_data_loader
│   ├── test_tools
│   └── test_agent
│
└── README.md
```

---

##  Architecture

```
Data Layer → Tools Layer → Agent Layer → Testing Layer
```

---

### 🔹 Data Layer

Notebook: `01_EDA_and_Data_Loading`

* Load synthetic multi-store sales data
* Perform exploratory data analysis
* Generate summary insights
* Save curated dataset

---

### 🔹 Analytics Layer

Notebook: `02_Trend_Anomaly_Detection`

* Monthly revenue trends
* Growth rate calculation
* Seasonality analysis
* Basic anomaly detection

---

### 🔹 Simulation Layer

Notebook: `03_Scenario_Simulation`

* Promotion impact simulation
* Price increase simulation
* Revenue elasticity modeling

---

### 🔹 Tool Layer

Notebook: `utils_simulation`

Contains reusable business logic:

* `load_data()`
* `trend_analysis()`
* `simulate_promotion()`
* `simulate_price_hike()`

---

### 🔹 Agent Layer

Notebook: `04_Agent_CLI`

* Loads tool functions
* Routes business queries
* Performs comparison analysis
* Generates structured strategic responses

---

### 🔹 Testing Layer

Folder: `tests/`

Includes:

* `test_data_loader`
* `test_tools`
* `test_agent`

Validates:

* Data availability
* Simulation correctness
* Agent routing logic

---

##  Example Business Questions

* What is the overall sales growth trend?
* Should we run a promotion next quarter?
* What happens if we increase prices by 10%?
* Which strategy is better: promotion or price hike?

---






