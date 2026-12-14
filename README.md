# AI-Driven Wildfire Risk Assessment & Air Quality Platform (India)

Daily wildfire risk and air quality for all **676 districts of India**, with the reasons behind each risk score and simple safety guidance. Final-year B.Tech project.

**Live app:** https://wildfire-risk-aqi.vercel.app

## What it does

- **Wildfire risk** for every district, every day, from an XGBoost model (`wildfire_xgb_v3`). Each score comes with its **top 3 risk factors** (TreeSHAP). Districts missing a model input fall back to the Canadian Fire Weather Index (FWI).
- **Active fires** from NASA FIRMS satellite detections (VIIRS NOAA-20/21 and MODIS), matched to districts with PostGIS.
- **Air quality**: current Indian National AQI (CPCB method) from Open-Meteo CAMS data, plus a **1 to 3 day PM2.5 forecast** from a second XGBoost model (`aqi_station_xgb_v3`).
- **Weather and FWI**: ECMWF IFS weather via Open-Meteo, with the full Canadian FWI system (FFMC, DMC, DC, ISI, BUI, FWI) carried over day to day.
- **Preparedness**: NDMA-style safety guidance and emergency numbers.

## Wildfire model results

Test year 2025 (246,740 district-days), single official Kaggle training run:

| Model | ROC-AUC | PR-AUC | F1 |
|---|---|---|---|
| **XGBoost v3** | **0.9232** | **0.8172** | **0.7268** |
| District-month climatology | 0.8889 | 0.7264 | |
| Persistence (fires in last 7 days) | 0.8849 | 0.7316 | |
| FWI only | 0.8003 | 0.5060 | |

Train 2019 to 2023, validation 2024, test 2025. Labels are NASA FIRMS VIIRS vegetation-fire detections. Training and serving use the same feature code (`backend/app/domain/features.py`), so there is no train/serve skew. Full details, limits and disclosures: [docs/MODEL_CARD.md](docs/MODEL_CARD.md).

## Architecture

```
NASA FIRMS ─┐
Open-Meteo ─┼─> ingestion jobs ─> PostgreSQL + PostGIS (Supabase) ─> FastAPI ─> Next.js app
CAMS / CPCB ┘        │                    ▲
                     └─> FWI ─> XGBoost ──┘  (+ TreeSHAP)
```

- **Backend:** FastAPI (Python 3.12), SQLAlchemy, Alembic, APScheduler, slowapi rate limits, deployed on Render.
- **Database:** PostgreSQL 16 + PostGIS, schema `wf`, on Supabase.
- **Scheduled jobs:** GitHub Actions run the daily weather, FWI, risk and AQI-forecast chain (`.github/workflows/pipeline-jobs.yml`).
- **ML:** XGBoost models trained on Kaggle (`ml/`); no synthetic data, metrics come only from training output.
- **Frontend:** Next.js 16, React 19, MapLibre GL, deployed on Vercel.

More: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/API.md](docs/API.md) · [docs/DATASETS.md](docs/DATASETS.md)

## Repository layout

| Folder | What is inside |
|---|---|
| `backend/` | FastAPI app, database models, migrations, data providers, jobs, tests |
| `frontend/` | Next.js web app |
| `ml/` | Dataset builders, Kaggle training scripts |
| `docs/` | Architecture, API, datasets, model card, open issues |

## Run locally

Backend:

```bash
cd backend
docker compose up -d db
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,pipeline]"
cp .env.example .env   # add your own keys
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Data sources

NASA FIRMS · Open-Meteo (ECMWF IFS weather, CAMS air quality) · CPCB via data.gov.in · GADM 4.1 district boundaries · NDMA guidance.

## Disclaimer

Risk scores and AQI forecasts are model estimates for awareness and research. They are not official warnings. Follow local authorities and NDMA advisories in an emergency.

## Author

**Shaikh Fardin** · [GitHub](https://github.com/SrkianFardin25) · [LinkedIn](https://www.linkedin.com/in/shaikh-fardin/) · [Kaggle](https://www.kaggle.com/shaikhfardin05)
