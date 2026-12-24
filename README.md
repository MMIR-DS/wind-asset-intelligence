# Wind Asset Intelligence

Anomaly detection and inspection prioritization using the Fraunhofer CARE wind-turbine SCADA benchmark. Analysis and modelling are restricted to Wind Farm A.

**Status: no results yet.** No data audit, models or results are included.

Dataset: https://zenodo.org/records/15846963 (version 6). Follow the dataset citation and license requirements. Keep raw data locally under `data/raw/`; it is ignored by Git.

## Setup

Use Python 3.11 to 3.13. Create and activate a virtual environment, then run:

```sh
python -m pip install -e ".[test]"
python -m pytest
```

The smoke test checks package import only. See `AGENTS.md` for project constraints. Notebooks, SQL and documentation directories are placeholders.
