# Aurora Telemetry — Notebook Testbed

A small Jupyter-notebook-first data-science repo used as a parsed fixture for StormBoard's
notebook ingestion (Spec 177). Mirrors the classic notebook-to-production-pipeline
modernization case:

- `notebooks/01 Data Ingest.ipynb` — script-style notebook (top-level statements only,
  IPython magics + shell escapes), no defs
- `notebooks/feature_engineering.ipynb` — a class + a module-level function
- `notebooks/model_training.ipynb` — inheritance + cross-notebook import + async method
- `docs/summary.ipynb` — markdown-only (no code cells)

Not part of `StormBoard.slnx` — consumed by `JupyterTestbedIntegrationTests`.
