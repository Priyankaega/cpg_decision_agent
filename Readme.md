
#  GenAI-Powered CPG Decision Support Agent (Databricks + LangChain)

##  Overview

This project implements a **Smart Decision Support Agent** for a **Consumer Packaged Goods (CPG)** business using:

* **Azure Databricks**
* **Delta Lake**
* **PySpark**
* **LangChain (v1.x)**
* **Databricks Foundation Model (`databricks-gpt-oss-120b`)**

The system ingests multi-store sales data, performs analytics and scenario simulations, and uses a GenAI-powered agent to generate executive-level strategic recommendations.

---

##  Objectives

* Ingest multi-store, multi-SKU sales data
* Perform Exploratory Data Analysis (EDA)
* Extract trends, anomalies, and seasonal patterns
* Simulate business scenarios:

  * Promotion impact
  * Price hike impact
  * Supply shortage impact
* Generate executive strategy memos using LLM
* Implement an **Agentic AI loop** with tool usage and memory
* Provide a CLI interface for interaction
* Validate system reliability with structured tests

---

##  Architecture

```
Synthetic Sales Data
        ↓
Delta Table (cpg_sales)
        ↓
EDA & Analytics Tools (Spark)
        ↓
Business Simulation Tools
        ↓
LangChain Tool Layer
        ↓
Databricks Foundation Model (LLM)
        ↓
Agent (Tool Calling + Memory)
        ↓
CLI Interface
```

---

##  Project Structure

```
GenAI_CPG_Agent/
│
├── 01_Data_Ingestion_and_EDA
├── 02_Analytics_Tools
├── 03_Simulation_Tools
├── 04_LLM_Interface
├── 05_LangChain_Agent_Core
├── 06_CLI_Interface
│
└── tests/
    ├── test_data
    ├── test_tools
    └── test_agent
```

---

## Data Layer

* Synthetic dataset (5000 rows)
* Multi-store, multi-SKU structure
* Stored as a **Delta table (`cpg_sales`)**
* Queried using PySpark
* Includes:

  * Store region
  * Category
  * Promotions
  * Inventory
  * Holiday flag
  * Revenue & units sold

---

## EDA Performed

* Date range validation
* Revenue distribution analysis
* Region-wise performance
* Category contribution
* Promotion impact analysis
* Holiday impact analysis
* Monthly trend visualization
* Initial anomaly inspection

---

##  Tool Layer

### 🔹 Analytics Tools

* Trend analysis (monthly growth %)
* Seasonality detection
* Anomaly detection (z-score)

### 🔹 Simulation Tools

* Promotion simulation
* Price hike simulation (elasticity-based)
* Supply shortage simulation

All tools return structured JSON outputs.

---

## GenAI Layer

* Connected to Databricks Foundation Model:

  ```
  databricks-gpt-oss-120b
  ```
* Uses structured prompt engineering
* Converts simulation outputs into:

  * Executive summary
  * Financial interpretation
  * Risk assessment
  * Strategic recommendation
  * Final decision statement

---

## Agent Layer (LangChain 1.x)

* Built using `create_agent()` (LangChain 1.x)
* Uses `@tool` decorators for tool registration
* Implements:

  * Tool calling
  * Multi-step reasoning
  * Conversation memory (chat history)
* Allows dynamic selection of tools based on business query

Example:

* “Compare promotion and price hike strategies”
* Agent calls both tools and synthesizes a strategic comparison

---

## UI Layer

CLI-based conversational interface:

```python
Ask business question (type 'exit' to stop):
```

Maintains conversation history for follow-up queries.

---

## Testing

Layered validation approach:

### test_data

* Validates row count
* Checks schema integrity

### test_tools

* Ensures tool outputs contain correct keys
* Validates expected simulation behavior

### test_agent

* Tests agent response generation
* Verifies multi-tool reasoning
* Ensures non-empty outputs

---

## Example Business Questions

* What is the current sales trend?
* Should we run a promotion next quarter?
* Compare promotion and price hike strategies.
* What happens if supply drops by 20%?
* Generate a strategic recommendation for Q1.

---

## Tech Stack

* Azure Databricks
* Delta Lake
* PySpark
* Pandas
* LangChain 1.x
* Databricks Foundation Models
* Python 3.12

---

## Key Capabilities

✔ Structured analytics
✔ Scenario simulation
✔ LLM-powered executive memo generation
✔ Agentic tool orchestration
✔ Conversational memory
✔ CLI interaction
✔ End-to-end validation

---

## Final Outcome

This project demonstrates a production-style **GenAI + Agentic AI Decision Intelligence System** that combines:

* Structured analytics
* Business simulation
* Tool-based reasoning
* LLM-driven strategic interpretation



