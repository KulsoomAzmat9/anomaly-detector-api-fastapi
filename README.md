# Live Ultrasonic Anomaly Detection API & Dashboard

A real-time IoT/sensor telemetry microservice built with **FastAPI**, **Pydantic**, and **HTML5 Canvas**. It ingests streaming ultrasonic distance readings (in cm), evaluates deviations from the normal operating baseline (~40–50 cm), and updates a live browser dashboard with real-time visual alerts.

![Live Ultrasonic Anomaly Detection Dashboard](Dashboard%20screenshot.png)

## Key Features
* **Real-Time Sensor Telemetry:** Streams distance readings (`cm`) over time (`s`) to an interactive HTML5 Canvas plot, distinguishing normal baseline readings (blue) from sudden spikes or drops (red).
* **Live Status & Alert Tracking:** Dynamically toggles between `NORMAL` and `ANOMALY DETECTED` states while maintaining a running counter of total detected anomalies.
* **FastAPI & Pydantic Backend:** Validates incoming sensor payloads and exposes lightweight REST endpoints for live polling and historical window retrieval.
* **Automated Stream Simulator:** Includes `test_anomaly.py` to simulate 100 sequential sensor readings and test anomaly detection under live streaming conditions.

## Tech Stack
* **Backend & API:** Python, FastAPI, Uvicorn, Pydantic
* **Frontend Visualization:** HTML5 Canvas, Vanilla JavaScript
* **Testing & Simulation:** Python streaming client (`test_anomaly.py`)

## Quick Start (Windows PowerShell)

1. **Install dependencies:**
```powershell
pip install -r requirements.txt
```

2. **Start the FastAPI server (Window 1):**
```powershell
uvicorn app:app --host 127.0.0.1 --port 8000
```

3. **Run the ultrasonic data simulator (Window 2):**
```powershell
py test_anomaly.py
```

4. **Open the live dashboard:**
   Navigate to `http://localhost:8000/dashboard` in your browser.

## API Endpoints
* `GET /` — Health check (`{"message": "Anomaly Detector API is running"}`)
* `POST /data` — Ingests a new distance reading and returns anomaly evaluation (e.g., `{"x": 1, "y": 45.2, "anomaly": false}`)
* `GET /latest` — Fetches the newest reading for live dashboard polling
* `GET /history` — Returns the rolling window of the last 100 readings
* `GET /dashboard` — Serves the live HTML5 Canvas monitoring interface

## Live Demo

https://github.com/user-attachments/assets/816f9a37-afbf-4db5-88d3-1a2bf6ff4a99

