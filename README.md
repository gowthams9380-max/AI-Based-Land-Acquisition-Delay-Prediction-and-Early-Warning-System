# LandGuard AI
### AI-Based Land Acquisition Delay Prediction & Statutory Early Warning System for Indian Infrastructure Projects

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5+-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)](https://leafletjs.com)

---

## 1. Project Overview
**LandGuard AI** is a production-grade, GovTech AI platform designed to predict the probability of land acquisition delays in Indian infrastructure projects (Highways, Railways, Metros, Industrial corridors) under the **Right to Fair Compensation and Transparency in Land Acquisition, Rehabilitation and Resettlement Act (RFCTLARR 2013)** and the **National Highways Act 1956**.

### Key Capabilities
- **Calibrated ML Delay Predictor**: Calculates delay probability (0% - 100%) and risk tiers (**Low**, **Medium**, **High**) with **92.6% test accuracy** and **0.979 ROC-AUC**.
- **Statutory Early Warning Alerts**: Flags high-risk judicial injunctions (High Court Article 226 stays, Supreme Court SLPs, Section 64 reference challenges) and parcel fragmentation bottlenecks.
- **4D Geo-Spatial Satellite Engine**: Real GPS geocoding via OpenStreetMap Nominatim and live Overpass satellite queries with high-precision offline cache fallback.
- **Interactive National Map**: Interactive Leaflet map displaying infrastructure corridors across India with color-coded pulsing risk pins.
- **Historical CAG & MoRTH Analytics**: Filterable records archive with stage-wise delay rates and CSV export.
- **Administrative Control**: Corridor CRUD management, dataset inventory, and background ML retraining.

---

## 2. Technology Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Recharts, Leaflet, React-Leaflet, Lucide Icons, Vite.
- **Backend**: Python 3.14, FastAPI, REST API, SQLAlchemy ORM, Pydantic v2, PyJWT, Passlib (PBKDF2).
- **Database**: PostgreSQL with automatic plug-and-play SQLite fallback for zero-dependency local setup.
- **Machine Learning**: Scikit-Learn Random Forest Classifier, Pandas, NumPy, Joblib.
- **GIS / Geo-Spatial**: OpenStreetMap Nominatim & Overpass API with Pan-India cached hubs.

---

## 3. Project Directory Structure

```
├── backend/
│   ├── main.py                  # FastAPI application entrypoint & lifespan
│   ├── config.py                # Environment configuration & JWT secrets
│   ├── database.py              # PostgreSQL & SQLite session engine
│   ├── models.py                # SQLAlchemy ORM models (Users, Projects, etc.)
│   ├── schemas.py               # Pydantic v2 validation models
│   ├── auth.py                  # JWT auth, password hashing & dependencies
│   ├── seed.py                  # Database seeder (60 corridors & admin user)
│   ├── routes/
│   │   ├── auth_routes.py       # Login, Register, Profile
│   │   ├── dashboard_routes.py  # Portfolio summary & risk charts
│   │   ├── prediction_routes.py # AI prediction & geo-triangulation
│   │   ├── geographic_routes.py # Map coordinates & states catalog
│   │   ├── historical_routes.py # Historical records & CSV export
│   │   └── admin_routes.py      # Project CRUD, datasets, retrain
│   ├── services/
│   │   └── geospatial_engine.py # 4D Geo-Spatial Satellite & Cache Engine
│   └── tests/
│       └── test_api.py          # Complete unit test suite (9 tests)
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── layout/          # Navbar & Sidebar
│   │   │   ├── dashboard/       # DashboardModule
│   │   │   ├── prediction/      # PredictionModule (Form & Timeline)
│   │   │   ├── map/             # GeographicModule (Leaflet)
│   │   │   ├── historical/      # HistoricalModule (Table & Export)
│   │   │   ├── admin/           # AdminModule (CRUD & Retrain)
│   │   │   └── auth/            # LoginModal
│   │   ├── services/api.ts      # REST API client
│   │   ├── types/index.ts       # TypeScript interfaces
│   │   ├── App.tsx              # Root application router
│   │   └── main.tsx             # DOM mount
│   ├── package.json
│   └── vite.config.ts
│
├── ml/
│   ├── train_pipeline.py        # Model training & test set evaluation
│   ├── predictor.py             # Inference engine & early warning rules
│   └── models/                  # Serialized .joblib & evaluation metrics
│
├── datasets/
│   ├── generate_dataset.py      # Benchmark generator (2,500 records)
│   ├── metadata.json            # Ethical transparency documentation
│   ├── land_acquisition_train.csv
│   └── land_acquisition_test.csv
│
├── documentation/
│   ├── ARCHITECTURE.md          # Full system architecture diagram
│   ├── API_DOCUMENTATION.md     # OpenAPI REST endpoints reference
│   ├── ML_METHODOLOGY.md        # RFCTLARR delay modeling methodology
│   └── DATABASE_SCHEMA.md       # Relational database DDL schema
│
├── requirements.txt
├── package.json
├── .env.example
└── README.md
```

---

## 4. Quick Start & Setup Instructions

### Prerequisites
- Python 3.10+ (Tested on Python 3.14)
- Node.js 18+ & npm

### Step 1: Install Python Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Initialize Database & Seed Benchmark Data
```bash
python -m backend.seed
```

### Step 3: Run the FastAPI Backend Server
```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```
The API documentation will be available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Step 4: Run the React Frontend Development Server
In a separate terminal:
```bash
cd frontend
npm run dev
```
Open your browser at `http://localhost:5173`.

---

## 5. Official Login Credentials (Seeded)

| Role | Email | Password | Access Level |
| :--- | :--- | :--- | :--- |
| **Admin Officer** | `admin@landguard.gov.in` | `AdminLandGuard#2026` | Full Control (Project CRUD, Retraining, Audits) |
| **Revenue Officer** | `officer@landguard.gov.in` | `Officer#2026` | Standard (Predict, Map Explore, Export Records) |

*(Credentials can be auto-filled by clicking the Demo Buttons in the login modal)*

---

## 6. Running Tests
Execute the backend test suite:
```bash
python -u -m unittest backend/tests/test_api.py
```
*(All 9 tests pass with 100% assertions covering auth, database, ML inference, geospatial triangulation, and analytics)*

---

## 7. Deploying on Render (Standalone 4D Geospatial HTTP Server)

LandGuard AI's standalone Python HTTP server (`scripts/geospatial_4d_predictor.py`) is pre-configured for one-click cloud hosting on **Render** using `ThreadingHTTPServer`, `0.0.0.0` host binding, and the dynamic `PORT` environment variable (`int(os.environ.get("PORT", 8000))`).

### Render Web Service Configuration

1. Push this repository to GitHub/GitLab.
2. In the [Render Dashboard](https://dashboard.render.com), select **New + → Web Service** and connect your repository.
3. Configure the service settings:
   - **Runtime**: `Python 3`
   - **Build Command**:
     ```bash
     pip install -r requirements.txt
     ```
   - **Start Command**:
     ```bash
     python scripts/geospatial_4d_predictor.py
     ```
4. Click **Create Web Service**. Render installs dependencies (`shapely`, `pyproj`, etc.) during the build phase, injects the `PORT` environment variable automatically, and exposes your live HTTPS URL.

### Endpoints Exposed
- `GET /` — Interactive Leaflet Satellite Map, Authentication Gate & 4D Valuation Dashboard
- `GET /geocode?q=...` (and `/api/geocode?q=...`) — Pan-India Omni-Geocoder (Places, POIs & Direct Coordinates)
- `POST /analyze` (and `/api/analyze`) — Strict 150m UTM Buffer Infrastructure & Valuation Analysis
- `GET /api/health` — Cloud health check endpoint

### Local Test Run
```bash
pip install -r requirements.txt
PORT=8080 python scripts/geospatial_4d_predictor.py
```
Then open `http://localhost:8080` in your browser (or omit `PORT` to run on the default port `8000`).

---

## 8. Ethical Disclosure
> **Statutory Data Disclosure**: The training benchmarks (`land_acquisition_train.csv`) are an empirically calibrated simulation derived from published CAG infrastructure audits, MoRTH annual reports, and RFCTLARR Act 2013 statutory timelines. They are clearly identified as benchmark models and must not be cited as confidential field revenue papers without independent District Collector verification.
