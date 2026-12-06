# Data Analyst MCP Server

A Python-based MCP (Model Context Protocol) server that automates end-to-end data analysis workflows, from dataset ingestion and cleaning to statistical analysis and Power BI dashboard generation.

## Overview

The Data Analyst MCP Server provides structured tools that allow MCP-compatible clients to interact with datasets and execute data analytics operations.

It automates repetitive data analysis tasks, performs data quality checks, identifies meaningful patterns, recommends dashboard components, and generates Power BI reports programmatically.

## Key Features

- **Dataset Ingestion:** Import and manage CSV and Excel datasets.
- **Data Inspection:** Examine dataset structure, columns, data types, and metadata.
- **Data Cleaning:** Handle missing values, duplicate records, and inconsistent data.
- **Data Quality Assessment:** Evaluate dataset quality and identify potential issues.
- **Statistical Analysis:** Generate descriptive statistics and analyze numerical data.
- **Correlation Analysis:** Identify relationships between numerical variables.
- **Semantic Analysis:** Classify columns into dimensions, measures, identifiers, dates, and other semantic roles.
- **Dashboard Planning:** Automatically recommend KPIs, charts, and slicers based on dataset characteristics.
- **Power BI Integration:** Generate Power BI reports programmatically using the PBIP format.
- **Workflow Automation:** Execute multiple analytics operations through a unified workflow.

## Tech Stack

- **Language:** Python
- **Backend:** FastAPI
- **MCP Framework:** FastMCP
- **Data Processing:** Pandas
- **Validation:** Pydantic
- **Dashboard Generation:** Power BI (PBIP)
- **API Architecture:** REST APIs
- **Version Control:** Git and GitHub

## Architecture

```text
          MCP Client
               |
               v
        FastMCP Server
               |
               v
       Analytics Tools
               |
               v
       Analysis Workflow
               |
       +-------+--------+
       |       |        |
       v       v        v
    Dataset  Cleaning  Profiling
    Loading  Engine    & Quality
       |       |        |
       +-------+--------+
               |
               v
       Statistical Analysis
               |
               v
        Semantic Analysis
               |
               v
        Dashboard Planner
               |
               v
       Power BI Report Builder
               |
               v
        Generated PBIP Report
```

## Example Workflow

A complete analytics workflow can be triggered using a single tool:

```python
analyze_and_build_dashboard(
    dataset_id="your_dataset_id",
    clean=True,
    build_dashboard=True
)
```

The workflow can:

1. Load the selected dataset.
2. Inspect its structure and metadata.
3. Clean and preprocess the data.
4. Generate data quality and statistical insights.
5. Identify semantic roles of columns.
6. Recommend KPIs and visualizations.
7. Build a Power BI report.

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <project-folder>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Server

```bash
python main.py
```

Or, if your FastAPI application exposes an ASGI app:

```bash
uvicorn main:app --reload
```

## Project Structure

```text
Data-Analyst-MCP-Server/
│
├── main.py
├── requirements.txt
├── README.md
│
├── analytics/
│   ├── profiling/
│   ├── cleaning/
│   ├── exploration/
│   └── semantic/
│
├── workflows/
│   └── analysis_workflow.py
│
├── mcp_tools/
│
├── dashboard/
│   ├── planner/
│   └── builder/
│
└── datasets/
```

*Note: Adjust the folder structure above to match the actual repository.*

## Use Cases

- Automating exploratory data analysis.
- Identifying data quality issues.
- Preparing datasets for business intelligence.
- Generating KPIs and dashboard recommendations.
- Building Power BI reports from structured datasets.
- En
