# Valiant Stock Pitch

Analysis, valuation model and pitch materials.

## Layout

| Folder | Contents |
| --- | --- |
| `data/raw/` | Downloaded source data (not committed) |
| `data/processed/` | Cleaned data used by the model |
| `notebooks/` | Exploratory analysis |
| `src/` | Reusable Python (data pulls, charts, deck builder) |
| `models/` | Excel valuation models (DCF, comps) |
| `deck/` | Pitch deck (.pptx) |
| `reports/` | Written report (.docx / PDF) |

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Environment variables

- `SEC_USER_AGENT`: contact string required by SEC EDGAR, e.g. `Valiant Stock Pitch <you@example.com>`
- `FRED_API_KEY`: optional, for macro data from FRED

Keep keys in a local `.env` (ignored by git), never in code.
