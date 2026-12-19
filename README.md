# DAX Data Modeling Project (`DAX Data`)

A Power BI Desktop data modeling project focused on **DAX (Data Analysis Expressions)**—including a base data model and a completed final model with implemented DAX calculations.

## What This Project Does

- Provides a hands-on Power BI semantic model for practicing and reviewing core DAX concepts:
  - **Calculated Columns** (e.g., customer attributes, date formatting, relationship-based columns)
  - **Calculated Measures** (e.g., transaction counts, sales, cost, profit, and profit margin)
  - **Filter Context & `CALCULATE`** (modifying filter context with `ALL`, `REMOVEFILTERS`, and conditional filters)
  - **Time Intelligence & Semi-Additive Measures** (YTD, prior-period comparisons, and balance calculations)
  - **Context Transition**
- Includes both the starting model and the completed reference model:
  - **`Attendee Download/DAX Workshop - Data Model.pbix`** — Base data model ready for building DAX columns and measures.
  - **`Attendee Download/DAX Workshop - Data Model_Final.pbix`** — Completed data model with the finished DAX implementation.

## Repository Structure

```text
.
├── Attendee Download/
│   ├── DAX Workshop - Data Model.pbix         # Base Power BI data model
│   └── DAX Workshop - Data Model_Final.pbix   # Completed Power BI data model
├── .gitignore                                 # Excludes secrets, lock files, slides, and code-example text files
└── README.md
```

## Prerequisites

- **OS:** Windows 10 or Windows 11 (required to run Power BI Desktop natively)
- **Software:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (**September 2020** version or later, as the `.pbix` models were created with the September 2020 release)
- **Git** (optional, if cloning from GitHub)

## Setup & How to Start

1. **Clone the repository** (or download it as a ZIP from GitHub):
   ```bash
   git clone https://github.com/shridharepurandare/dax-projects.git
   cd dax-projects
   ```
2. **Start with the base data model**:
   - Launch **Power BI Desktop**.
   - Open `Attendee Download/DAX Workshop - Data Model.pbix`.
   - Switch to **Model view** and **Data/Table view** to inspect the tables and relationships, then add your own calculated columns and measures.
3. **Compare with the final model**:
   - Open `Attendee Download/DAX Workshop - Data Model_Final.pbix` in Power BI Desktop to review the completed DAX measures, calculated columns, and report visuals.

## Notes

- Slides (`.pdf`), standalone code-example text files (`.txt`), temporary Power BI lock files (`~$*.pbix`), and secrets (`.env`, keys, credentials) are excluded via `.gitignore`.
