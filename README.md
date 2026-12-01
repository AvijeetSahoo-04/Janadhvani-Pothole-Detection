# Janadhvani – AI Road Health & Pothole Detection System

**Timeline:** December 2025  
**Author:** Avijeet Sahoo ([GitHub](https://github.com/AvijeetSahoo-04))  
**Tech Stack:** Python, YOLOv8 (Roboflow Inference API), Flask, SQLite, Leaflet.js, ReportLab, HTML5/CSS3

**Janadhvani** is an AI-assisted road-health monitoring and civic reporting platform that detects potholes from live camera streams or road imagery using a custom-trained **YOLOv8** model, estimates defect severity and relative depth, plots GPS-tagged incidents onto an interactive **Leaflet.js** map backed by **SQLite**, and generates standardized **Road Health Complaint PDF Reports** for municipal maintenance workflows.

## System Architecture

[Live Camera / Road Image + Browser GPS]
                   │
                   ▼
 [YOLOv8 Detection (Roboflow REST API)] ──► Bounding Box Area, Confidence, Severity & Depth
                   │
                   ▼
      [Flask Backend (`app.py`)]        ──► Logs Incident Records in SQLite (`potholes.db`)
                   │
          ┌────────┴────────┐
          ▼                 ▼
[Leaflet Incident Map]  [PDF Generator (`report.py`)]
  (`/api/potholes`)       ──► Municipal Complaint Report (.pdf)


## Key Features

* **Live Road Surface Analyzer (`/detect`):** Captures road frames directly via browser camera APIs with real-time GPS coordinates and runs inference through a custom YOLOv8 model (`pothole-detection-orxff-ak0bb`) hosted on Roboflow.
* **Area-Based Severity & Depth Classification:** Categorizes each detected pothole by bounding-box area (`Low` for `< 3000 px²`, `Medium` for `< 8000 px²`, `High` for `>= 8000 px²`) alongside a normalized depth index.
* **Interactive Incident Map (`/api/potholes`):** Persists GPS-tagged detections in SQLite (`potholes.db`) and renders color-coded severity markers (`Red` = High, `Orange` = Medium, `Green` = Low) on a live Leaflet.js map.
* **One-Click Municipal PDF Report (`/generate-report`):** Uses ReportLab (`report.py`) to compile route details (`Source` to `Destination`), severity breakdowns, overall road condition ratings (`CRITICAL`, `MODERATE`, or `GOOD`), and a tabular log of detected potholes into a downloadable PDF complaint report.


## API & Application Endpoints

| Method | Endpoint | Description |
| :---   | :---     | :--- |
| `GET`  | `/`      | Renders the main landing page (`home.html`) |
| `GET`  | `/detect-page` | Renders the live camera analyzer and Leaflet incident map (`detect.html`)   |
| `POST` | `/detect` | Runs YOLOv8 inference on uploaded road images and logs detections to SQLite   |
| `GET`  | `/api/potholes` | Returns stored pothole coordinates and severity levels as JSON for map visualization |
| `GET`  | `/report` | Renders the route complaint submission form (`report_form.html`) |
| `POST` | `/generate-report` | Generates and downloads the formatted `road_health_complaint_report.pdf` |

## My Contributions

* Engineered the **Flask web backend (`app.py`)** handling multipart image uploads, Roboflow REST API integration, severity/depth scoring logic, and REST endpoints.
* Built the **automated PDF report generator (`report.py`)** using ReportLab to format route metadata, color-coded road health summaries, and paginated incident tables into official complaint documents.
* Designed the **SQLite persistence schema (`potholes.db`)** with automatic database initialization and JSON map data APIs.
* Developed the **responsive frontend UI (`templates/`, `static/css/style.css`, `static/js/map.js`)** integrating browser geolocation, camera capture, and interactive Leaflet.js incident mapping.


## Repository Structure

Janadhvani-Pothole-Detection/
├── app.py                                # Flask server, YOLOv8 API inference & SQLite logging
├── report.py                             # Automated ReportLab PDF complaint report generator
├── templates/
│   ├── home.html                         # Landing page & system workflow overview
│   ├── detect.html                       # Live camera capture & Leaflet.js incident map
│   └── report_form.html                  # Municipal route report submission form
├── static/
│   ├── css/
│   │   └── style.css                     # Responsive dark-theme styling & animations
│   └── js/
│       └── map.js                        # Leaflet.js map initialization & marker plotting
├── uploads/                              # Runtime upload directory (.gitkeep tracked)
├── samples/
│   └── road_health_complaint_report.pdf  # Sample generated municipal complaint report
├── screenshots/                          # Application UI and PDF output screenshots
├── requirements.txt                      # Python dependencies
├── .env.example                          # Environment variable template
├── .gitignore
└── README.md

## Local Setup & Execution

1. **Clone the repository**
   git clone https://github.com/AvijeetSahoo-04/Janadhvani-Pothole-Detection.git
   cd Janadhvani-Pothole-Detection


2. **Create and activate a virtual environment**
   # Windows PowerShell
   python -m venv venv
   .\venv\Scripts\Activate.ps1


3. **Install dependencies**

   pip install -r requirements.txt
 

4. **Configure environment variables**
  
   cp .env.example .env
 
   Open `.env` and add your `ROBOFLOW_API_KEY`.

5. **Run the Flask server**
  
   python app.py
  
   Open `http://127.0.0.1:5000` in your browser to run pothole detection and generate road-health complaint PDFs.

## Sample Output

* **Sample Generated PDF Report:** [`samples/road_health_complaint_report.pdf`](samples/road_health_complaint_report.pdf)
