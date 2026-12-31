# wildfire-risk-prediction-system
A diploma project that demonstrates the knowledge gained through out my Bachelor program at Amsterdam Tech.

## Local application

The root application uses the existing 1 km grid and FIRMS data to estimate
seven-day FIRMS detection risk. It is a research prototype, **not an
operational wildfire-warning system or confirmed ignition probability**.

```bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/run_pipeline.py --action ablate --trials 30
.venv/bin/python scripts/run_pipeline.py --action serve-api
.venv/bin/python scripts/run_pipeline.py --action serve-dashboard
```

Train and evaluate a selected model explicitly before prediction; promotion is
subject to the configured quality gates. The historical test period has
previously been inspected. See the [application guide](docs/APPLICATION.md)
and [implementation guide](docs/IMPLEMENTATION.md) for training, weather,
MLflow, limitations and the full local workflow.

The application database, model outputs and environmental data now live at the
repository root.

## FIRMS-only MVP

The first complete workflow is implemented in
[`notebooks/firms_only_end_to_end.ipynb`](notebooks/firms_only_end_to_end.ipynb).
It uses the existing 1 km Bulgaria grid and the historical NASA FIRMS parquet file,
without reorganizing the ingestion folders.

The notebook:

- filters the world FIRMS dataset to Bulgaria;
- assigns detections to the existing EPSG:32635 grid;
- creates daily cell activity and weekly seven-day forecast samples;
- trains a LightGBM model with chronological validation/test splits;
- compares it with a historical baseline;
- tracks parameters and metrics in local MLflow;
- exports a model and a Bulgaria-wide latest risk map.

The target is **future FIRMS detection**, not confirmed fire ignition. FIRMS detects
active observations and may repeat detections for the same fire. The generated risk
scores are relative seven-day detection scores because negative cells are sampled.

## Run

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/firms_only_end_to_end.ipynb
```

Run all cells from top to bottom. Generated artifacts are written to
`outputs/firms_only/`, and local MLflow runs are written to `mlruns/`.

Open the MLflow UI with:

```bash
MLFLOW_TRACKING_URI=file:./mlruns mlflow ui --port 5000
```
