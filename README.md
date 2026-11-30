# Global 360 Assignment 

This repository contains a claims data analysis notebook backed by DuckDB. 

## Setup

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/).
2. Clone the repository and enter its directory:

   ```sh
   git clone https://github.com/kamareee/global-360-assignment.git
   cd global-360-assignment
   ```

3. Sync the project dependencies:

   ```sh
   uv sync
   ```

   This creates the project environment and installs the pinned dependencies, including DuckDB and JupyterLab. DuckDB runs embedded; no separate database server is needed.

## Run the notebook

Start JupyterLab with the analysis notebook:

```sh
uv run jupyter lab src/analysis.ipynb
```

In JupyterLab, run the notebook cells from top to bottom. The notebook loads its CSV inputs from the repository's `data/` directory, so keep that folder in place.

### AI usage note
- Gemini Neon (AI Assistant): Used as a collaborative tool to accelerate exploratory data profiling, draft DuckDB validation SQL queries, and improve stakeholder documentation.
- Local Execution Environment (DuckDB + Jupyter + uv): Every query, row count, and anomaly cited in this submission was executed and verified locally against the five supplied CSV files inside a reproducible Jupyter notebook.

