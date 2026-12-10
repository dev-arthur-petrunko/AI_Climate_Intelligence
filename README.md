<div align="center">

# 🌍 Climate Intelligence

**AI-Powered Global Climate Monitoring Dashboard**

*Real-time planetary intelligence — a 3D globe, live satellite data streams and Groq-powered forecasts,
in 7 languages, straight from your browser.*

[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-0.166-white?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.112-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangoli.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=for-the-badge&logo=postgresql)](https://neon.tech/)
[![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA%203.3-FF5D6C?style=for-the-badge&logo=groq)](https://groq.com/)

[**🚀 Live Demo**](https://aiclimateintelligence.vercel.app)
 · 
[**📡 API Docs**](https://ai-climate-intelligence.onrender.com/docs)
 · 
[**📖 Documentation**](TECHNICAL_DOCS.md)

![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?style=flat-square&logo=vercel)
![Render](https://img.shields.io/badge/Deployed_on-Render-86BE44?style=flat-square&logo=render)
![Tests](https://img.shields.io/badge/tests-51%20passed-brightgreen?style=flat-square&logo=pytest)
![Languages](https://img.shields.io/badge/UI-7%20languages-blueviolet?style=flat-square&logo=googletranslate)

</div>

---

## ✨ Overview

**Climate Intelligence** is a mission-control style dashboard for planet Earth. A full-screen
**interactive WebGL globe** is the centerpiece — layered with live climate data, hazard feeds and
AI forecasts that update as you watch. No install. No signup. Open the link and explore.

Built as a production-grade full-stack system: a **Next.js 14** frontend talking to a **FastAPI**
backend that aggregates **45 endpoints** across 15+ scientific data providers (NASA, NOAA, NSIDC,
Copernicus, USGS, Open-Meteo, JPL), persists snapshots to **PostgreSQL (Neon)** and runs scheduled
ingestion via **APScheduler** — all wrapped in a graceful-fallback layer so the dashboard never goes dark.

---

## 🗺️ Interface Tour

<table>
<tr>
<td width="50%">

### 🪐 The 3D Globe
The homepage renders a photoreal Earth suspended in a star field. Drag to rotate, scroll to zoom.
Toggle **9 climate layers** on the fly — temperature, CO₂, methane, wildfires, ice, rainfall,
wind, pollution. Live event markers (NASA FIRMS wildfire hotspots with FRP & confidence, NOAA
cyclones, ocean-sensor points) scale with your zoom, and the atmosphere glows at the horizon.

</td>
<td width="50%">

### 👁️ The AI Analysis Panel
Slides in from the right. Twice daily (09:00 & 17:00 Kyiv) a Groq LLM synthesises today's
climate situation — temperature records, weather extremes, atmospheric signals — in your selected
language. Regenerated on demand with one click.

</td>
</tr>
<tr>
<td>

### 🌌 Space & Asteroids Panel
A left-side console showing the planetary **Kp index**, solar X-ray flux, coronal mass ejections,
a 3-day Kp forecast and near-Earth asteroid approaches for the coming week — with a city picker
for local space-weather context.

</td>
<td>

### 📊 Dashboard
Under the globe, six animated KPI cards, a live global event feed and an AI-generated climate
summary — all fed by the backend's aggregated, near-real-time data layer.

</td>
</tr>
<tr>
<td>

### 📈 Analytics
Forty-plus endpoints distilled into interactive **Plotly** charts: GISTEMP anomaly, CO₂/CH₄/N₂O,
sea ice (both poles), sea level, ocean heat & pH, air quality, three Copernicus drought
indicators, asteroid orbits and significant earthquakes — each with statistical trend analysis
(slopes, R², p-values, z-scores, year-over-year).

</td>
<td>

### 🔮 AI Predictions
Groq-powered forecasts with **probability scores, confidence intervals and risk levels** across
7-day, 30-day, 90-day and 1-year horizons — each grounded in the platform's own live data and
historical trends.

</td>
</tr>
</table>

---

## 🖼️ Screenshots

<div align="center">

| Interactive 3D Globe | AI Predictions | Analytics |
|:---:|:---:|:---:|
| ![3D Globe](photo/1.png) | ![AI Predictions](photo/2.png) | ![Analytics](photo/3.png) |

</div>

---

## 🧭 At a Glance

| | | |
|---|---|---|
| 🌐 **Languages** | 🛰️ **Data providers** | 🧠 **AI engine** |
| English · Ukrainian · German · Polish · French · Italian · Georgian — full UI & AI content | NASA GISTEMP & FIRMS & DONKI · NOAA GML & SWPC & NHC · NSIDC · Copernicus EDO · USGS · JPL · Open-Meteo | Groq `llama-3.3-70b-versatile` — analysis, summaries & predictions |
| 💻 **Backend** | 🎨 **3D engine** | ⚙️ **Infra** |
| FastAPI · Pydantic · httpx · async SQLAlchemy · PostgreSQL (Neon) · Alembic · APScheduler | Three.js · React Three Fiber · Drei · Framer Motion · Plotly.js | Vercel (web) · Render (API) · GitHub Actions-ready |

---

## 📡 API Endpoints

<details>
<summary><b>Core & AI</b> (8)</summary>

| Endpoint | Returns |
|---|---|
| `GET /` | API info & endpoint index |
| `GET /api/health` | Service health probe |
| `GET /api/db-status` | DB connectivity + snapshot status |
| `GET /api/kpi` | Live KPI metrics |
| `GET /api/events` | Current climate events (`lon`, `lat`, type) — fires carry FRP, confidence, satellite & nearest city |
| `GET /api/overview?lat=&lon=` | Aggregated snapshot at any point |
| `GET /api/indicators` | Compiled indicator set |
| `GET /api/sources` | Data-source registry |

</details>

<details>
<summary><b>AI (Groq)</b> (4)</summary>

| Endpoint | Returns |
|---|---|
| `GET /api/predictions` | AI forecasts with probability & risk level |
| `GET /api/predictions/comment` | Data-grounded forecast commentary per language |
| `GET /api/ai-analysis` | Today's analysis (09:00 & 17:00 Kyiv, per language) |
| `GET /api/ai-summary` | AI-generated climate summary |

</details>

<details>
<summary><b>Climate & Ocean</b> (12)</summary>

| Endpoint | Data | Provider |
|---|---|---|
| `/api/weather` | Temp, humidity, wind, pressure | Open-Meteo |
| `/api/marine` | SST, waves | Open-Meteo Marine |
| `/api/gistemp` | Global temp anomaly (1880–) | NASA GISTEMP |
| `/api/co2` | Monthly CO₂ (1958–) | NOAA GML |
| `/api/ch4` | Methane concentration | NOAA GML |
| `/api/n2o` | Nitrous oxide | NOAA GML |
| `/api/sea-ice` | Arctic sea ice extent | NSIDC |
| `/api/sea-ice-south` | Antarctic sea ice | NSIDC |
| `/api/sea-level` | Global mean sea level trend | Church & White + UHSLC |
| `/api/sea-level-psmsl` | Sea level (PSMSL) | PSMSL |
| `/api/ocean-heat` | Ocean heat content (0–2000 m) | NOAA GML |
| `/api/ocean-ph` | Surface pH / acidification | NOAA / OWID |

</details>

<details>
<summary><b>Atmosphere, Hazards & Space</b> (17)</summary>

| Endpoint | Data | Provider |
|---|---|---|
| `/api/air-quality` | AQI, PM2.5/10, ozone, NO₂, CO | Open-Meteo Air Quality |
| `/api/air-quality-openaq` | Global station measurements | OpenAQ v3 |
| `/api/drought/cdi` | Combined Drought Indicator | Copernicus EDO |
| `/api/drought/spi` | Standardized Precipitation Index | Copernicus EDO |
| `/api/drought/grace` | GRACE water-storage anomaly | Copernicus EDO |
| `/api/hurricanes` | Active tropical cyclones | NOAA NHC |
| `/api/fires?days=1` | Wildfire hotspots | NASA FIRMS |
| `/api/earthquakes` | Significant quakes (date-sorted) | USGS |
| `/api/gdacs` | Disaster alerts (floods, volcanoes…) | GDACS |
| `/api/coral-reef` | Coral-bleaching risk | NOAA |
| `/api/eonet` | Unified natural-event feed | NASA EONET |
| `/api/asteroids` | Near-Earth objects (7-day) | JPL SBDB |
| `/api/geomagnetic` | Planetary Kp index | NOAA SWPC |
| `/api/space-weather` | Flares, CMEs, storms | NASA DONKI |
| `/api/solar-flares` · `/api/solar-wind` · `/api/solar-cycle` | Solar activity | NOAA SWPC / NASA |
| `/api/kp-forecast` | 3-day Kp forecast | NOAA SWPC |
| `/api/aurora` | Aurora probability at a point | NOAA SWPC OVATION |
| `/api/schumann` | Schumann resonances | Global Consciousness |

</details>

> Every endpoint is wrapped in a **graceful-fallback layer**: when a provider is unreachable, a key
> is missing or a rate limit hits, the API serves cached / stored / estimated data instead of
> failing — the dashboard never goes dark.

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│  Next.js 14 (Vercel)                                              │
│  ┌───────────────┐  ┌──────────────────┐  ┌─────────────────────┐  │
│  │ 3D Globe       │  │ Dashboard/Charts │  │ Predictions & AI    │  │
│  │ R3F · Drei     │  │ Plotly · KPI     │  │ Groq panels        │  │
│  └───────┬───────┘  └────────┬─────────┘  └──────────┬──────────┘  │
│          └──── fetch(JSON, timeout, dedupe, retry) ──┘            │
└──────────────────────────────┬─────────────────────────────────────┘
                               │  HTTPS · 45 endpoints
┌──────────────────────────────▼─────────────────────────────────────┐
│  FastAPI (Render)                                                  │
│  ┌────────────┐ ┌───────────────┐ ┌────────────┐ ┌───────────────┐  │
│  │ Sync routes │ │ per-key cache │ │ Graceful   │ │ APScheduler   │  │
│  │ (threadpool)│ │ + error TTL   │ │ fallbacks  │ │ snapshots     │  │
│  └────────────┘ └───────────────┘ └────────────┘ └───────────────┘  │
│         15+ providers: NASA · NOAA · NSIDC · Copernicus · USGS …   │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                     ┌─────────▼─────────┐
                     │ PostgreSQL (Neon)  │
                     │ Alembic migrations │
                     └────────────────────┘
```

**Design decisions**

- **Threadpool routes** — blocking I/O endpoints run in FastAPI's threadpool, keeping the event loop free.
- **Per-key locking** — every cached source has its own lock; a thundering herd collapses into one upstream request.
- **Error TTL** — failures are cached briefly, so a down provider is polled gently instead of hammered.
- **In-flight dedupe** — identical frontend requests share one promise; retries are limited to core series only.
- **Layered globe** — labels paint immediately, the ocean/sensor layer streams in behind them.

---

## 🚀 Getting Started

Requires **Node 18+** and **Python 3.10+**. Backend and frontend run independently; the frontend
reads `NEXT_PUBLIC_API_URL` (default `http://localhost:8000`).

<details>
<summary><b>Backend</b></summary>

```bash
cd backend
pip install -r requirements.txt
python main.py          # → http://localhost:8000  · API docs at /docs
```

</details>

<details>
<summary><b>Frontend</b></summary>

```bash
cd frontend
npm install
npm run dev              # → http://localhost:3000
```

</details>

<details>
<summary><b>Environment variables</b> (all optional — sensible fallbacks built in)</summary>

| Key | Purpose |
|---|---|
| `GROQ_API_KEY` / `GROQ_MODEL` | AI analysis & predictions (default `llama-3.3-70b-versatile`) |
| `FIRMS_API_KEY` | NASA FIRMS live wildfire hotspots |
| `NASA_API_KEY` | NASA NeoWs / DONKI services |
| `OPENAQ_API_KEY` | OpenAQ v3 global stations |
| `DATABASE_URL` | Neon Postgres connection string |
| `CORS_ORIGINS` / `PORT` | Deployment tuning (Render) |
| `NEXT_PUBLIC_API_URL` | Frontend → backend base URL |

See [`backend/.env.example`](backend/.env.example) for the full annotated list.

</details>

<details>
<summary><b>Tests & checks</b></summary>

```bash
cd backend && python -m pytest -q      # 51 tests
cd frontend && npx tsc --noEmit        # type-check
cd frontend && npx next lint           # lint
```

</details>

---

## 🗃️ Data Sources

| Domain | Providers |
|---|---|
| Atmosphere | NASA GISTEMP · NOAA GML (CO₂/CH₄/N₂O) · Open-Meteo · OpenAQ |
| Cryosphere | NSIDC (Arctic & Antarctic sea ice) |
| Ocean | Church & White + UHSLC (sea level) · NOAA GML (heat) · OWID (pH) · Open-Meteo Marine |
| Hazards | NASA FIRMS (fires) · USGS (quakes) · NOAA NHC (cyclones) · GDACS · NASA EONET |
| Land | Copernicus EDO (CDI / SPI / GRACE drought) · NOAA coral |
| Space | JPL SBDB (asteroids) · NASA DONKI · NOAA SWPC (Kp, flares, aurora) |
| AI | Groq — `llama-3.3-70b-versatile` |

---

## 🗓️ Roadmap

<details open>
<summary><b>v1.x — shipped</b></summary>

- 3D globe with 9 climate layers + live event markers
- Dashboard: KPI cards, live feed, AI summary
- Interactive analytics with statistical trend analysis
- AI predictions & twice-daily AI analysis panel
- Space weather + asteroid panel
- 7-language support
- Enriched fire tooltips (FRP, confidence, reverse-geocoded city)
- Responsive layout with auto-collapse on mobile
- FastAPI backend — 45 endpoints, threadpool routes, per-key caching, graceful fallbacks
- PostgreSQL snapshots + Alembic migrations
- Render / Vercel deployment configs

</details>

<details>
<summary><b>v2 — next</b></summary>

- MODIS / Sentinel / ERA5 true satellite layers
- Historical playback & regional comparisons
- Report generation (PDF / Excel / PowerPoint)
- WebSocket real-time streams
- Deck.gl big-data overlays

</details>

<details>
<summary><b>v3 — later</b></summary>

- Mobile app
- Advanced model training
- Enterprise risk-assessment toolkit

</details>

---

## 🤝 Contributing

Issues and pull requests are welcome. For local development see
[`AGENTS.md`](AGENTS.md) (project conventions) and [`TECHNICAL_DOCS.md`](TECHNICAL_DOCS.md) (architecture & endpoints).
Found a bug or have an idea? [Open an issue](../../issues).

---

<div align="center">

**Built with 💚 for Earth's future**

*…and a healthy dose of curiosity about the planet we all share.*

[⬆ Back to Top](#-climate-intelligence)

</div>
