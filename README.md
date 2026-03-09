# Data_Analyst

An AI-powered data analysis assistant that allows users to explore datasets using **natural language prompts**.  
The system automatically generates insights, tables, and visualizations from uploaded datasets.

Built with **Python, Streamlit, Pandas, and optional LLM integration via Ollama**.

---

## 🚀 Features

- 📂 Upload datasets (CSV, Excel, JSON)
- 💬 Query your data using natural language
- 📊 Automatic data visualizations
- 📈 Summary statistics and dataset insights
- 🧠 Optional **local LLM integration** for advanced prompts
- 📥 Download analysis results as CSV
- 🔍 Automatic dataset exploration suggestions

---

## 🏗️ System Architecture

The project consists of two main components:

### 1️⃣ Streamlit Frontend (`app.py`)

Responsible for:
- User interface
- File upload
- Prompt input
- Displaying results (tables, text, charts)

Key functionality:
- Interactive dashboard
- Suggested analysis prompts
- Optional LLM-based code generation

---

### 2️⃣ Data Analysis Engine (`analyst.py`)

Handles:

#### Data Loading
Supports multiple formats:

- CSV
- Excel
- JSON

Uses **Pandas** to load datasets dynamically.

#### Prompt Suggestion Engine
Automatically generates analysis suggestions based on:

- numeric columns
- categorical columns
- datetime columns

Examples:

- Dataset summary
- Histogram generation
- Scatter plots
- Correlation analysis
- Anomaly detection

#### Prompt-to-Code Converter
Converts predefined prompts into **executable Python code**.


---

#### Secure Code Execution

Generated Python code is executed in a **restricted environment**.

Supported outputs:

- Text summaries
- DataFrames
- Charts

Results are returned to the Streamlit interface.

---

#### LLM Integration (Optional)

Custom prompts can be handled using a **local LLM via Ollama**.

Example models:
- llama3.1
- mistral
- codellama

The LLM generates Python code that operates directly on the dataset.

---

## 📊 Supported Analyses

The system can automatically perform:

### Dataset Summary
- row and column counts
- missing values
- column types

### Statistical Analysis
- mean
- standard deviation
- quartiles
- distribution analysis

### Visualization
- histograms
- scatter plots
- correlation heatmaps
- time series analysis

### Data Exploration
- top category counts
- sorted datasets
- anomaly detection using **z-score**

---

## 🛠️ Tech Stack

Core technologies used:

- Python
- Streamlit
- Pandas
- NumPy
- Matplotlib

Optional:

- Ollama (local LLM execution)
- DuckDB (optional analytical engine)

---

## 📂 Project Structure
