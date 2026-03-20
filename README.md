# 🚦 AI-Based Traffic Stress Analysis System
### College Mini Project | Python + Flask + HTML/CSS/JS

---

## 📌 Project Overview

This system uses **AI algorithms** to analyze urban traffic data and compute:
- **Vehicle Density / Congestion** — utilization rate per road segment
- **Road Stress Index** — pavement fatigue based on vehicle load & surface type
- **Driver Stress Levels** — psychological stress from congestion & peak hours
- **Peak Hour Patterns** — 24-hour traffic simulation with weather effects

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11 + Flask |
| Frontend | HTML5 + CSS3 + Vanilla JS |
| Charts | Chart.js 4.x |
| AI Engine | Rule-based + Weighted formula models |
| Data Input | REST API + CSV Upload |

---

## 📁 Project Structure

```
traffic-stress-analysis/
├── backend/
│   └── app.py              # Flask server + AI analysis engine
├── frontend/
│   └── templates/
│       └── index.html      # Full dashboard UI
├── data/
│   └── sample_traffic_data.csv
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Start the server
```bash
cd backend
python app.py
```

### 3. Open in browser
```
http://localhost:5000
```

---

## 🧠 AI Models Used

### 1. Road Stress (Pavement Fatigue) Model
Based on **AASHTO Pavement Design** principles:
```
road_stress = (utilization^1.4 × 100) × surface_factor × load_factor × length_factor
```
- `surface_factor`: concrete=0.7, asphalt=1.0, worn=1.4, old_concrete=1.6
- `load_factor`: (axle_load/8.0)^4 — 4th power law

### 2. Driver Stress Model
```
driver_stress = (congestion_stress + time_stress + noise_stress) × weather_factor
```
- Peak hour adds 30 points of psychological load
- Weather multiplier: rain=1.3, fog=1.5, heavy rain=1.7

### 3. Congestion Classification
| Utilization | Status |
|-------------|--------|
| < 30% | Free Flow |
| 30–55% | Moderate |
| 55–75% | Heavy |
| 75–90% | Severe |
| > 90% | Gridlock |

---

## 📊 Features

- ✅ **Live Simulation** — adjust hour (0–23) and weather conditions
- ✅ **Road Table** — 8 real road segments with stress bars
- ✅ **24h Line Chart** — per-segment vehicle + stress trend
- ✅ **Stress Heatmap** — all segments × all hours
- ✅ **Bar Chart** — road vs driver stress comparison
- ✅ **AI Insights Panel** — actionable recommendations
- ✅ **CSV Upload** — analyze your own traffic data

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/simulate?hour=8&weather=clear` | Run traffic simulation |
| GET | `/api/hourly?segment=R1&weather=rain` | 24-hour pattern for a segment |
| GET | `/api/heatmap?weather=fog` | Stress heatmap matrix |
| POST | `/api/upload_data` | Upload CSV traffic data |
| POST | `/api/ai_analysis` | Get AI insights & recommendations |

---

## 👨‍💻 Team / Author

- Mini Project — B.Tech / BCA / MCA
- Subject: Artificial Intelligence / Data Analytics
- Academic Year: 2025–26
"# TRAFFIC-STRESS-ANALYSIS" 
