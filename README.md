# PrimeTradeAI_assignment

Brief analysis project containing market data and a Jupyter notebook for exploration.

## Project Structure

- `analysis.ipynb` — main Jupyter notebook with data exploration and analysis.
- `data/` — CSV data files used by the notebook:
  - `fear_greed_index.csv`
  - `historical_data.csv`
- `notebooks/` — additional notebooks (if any).

## Data

- `fear_greed_index.csv`: Fear & Greed index time series used as a sentiment feature.
- `historical_data.csv`: Historical market data (price, volume, timestamps) used for analysis.

## Requirements

Install dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

## Usage

1. Create or activate a Python environment (recommended: `python -m venv .venv`).
2. Install dependencies (see above).
3. Launch Jupyter and open `analysis.ipynb`:

```bash
jupyter notebook analysis.ipynb
# or
jupyter lab
```

The notebook contains step-by-step exploration and visualization. Re-run cells to reproduce the figures and results.

## Notes

- If additional packages are required by the notebook, add them to `requirements.txt` and re-install.
- No license specified. Contact the project author for reuse terms.
