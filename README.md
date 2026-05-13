# 🛡️ Safe-Route: A Dynamic Framework for Crime Prediction and Anomaly Detection

> An AI-powered personal safety assistant for women that combines predictive route safety analysis using historical crime and accident data with real-time anomaly detection using smartphone sensors.

---

## 👩‍💻 Project Info

| Field | Details |
|---|---|
| **Project Title** | Safe-Route: A Dynamic Framework for Crime Prediction and Anomaly Detection |
| **Type** | Minor Project |
| **Domain** | Artificial Intelligence, Mobile Computing, Public Safety |
| **Target Users** | Women traveling alone in Indian cities |
| **Status** | 🔄 In Progress — Phase 3 Complete |

---

## 🎯 Objectives

- Predict the safest route between two locations using historical crime and accident data
- Detect real-time anomalies (falls, struggles, distress sounds) using smartphone sensors
- Trigger automatic emergency alerts (SMS + siren) when danger is detected
- Provide an easy-to-use Android application for everyday safety

---

## 🏗️ System Architecture

```
Safe-Route
├── Route Safety Module
│   ├── Crime Data Analysis (NCRB India)
│   ├── Accident Data Analysis (MoRTH India)
│   ├── Hotspot Identification (K-Means + DBSCAN)
│   └── Route Optimization (Dijkstra / A*)
│
└── Anomaly Detection Module
    ├── Motion Detection (LSTM on HAR sensor data)
    ├── Audio Detection (CNN on MFCC features)
    ├── Decision Fusion (combined confidence threshold)
    └── Emergency Response (SMS + siren + recording)
```

---

## 🧰 Technologies & Frameworks

### Programming Languages
| Language | Purpose |
|---|---|
| Python 3.10 | Data preprocessing, ML model development |
| Kotlin / Java | Android application development |
| XML | Android UI layouts |

### Machine Learning & Deep Learning
| Library | Version | Purpose |
|---|---|---|
| TensorFlow | 2.21.0 | Deep learning framework |
| Keras | 2.21.0 | High-level neural network API |
| scikit-learn | 1.7.2 | K-Means, DBSCAN, evaluation metrics |
| NumPy | 2.2.6 | Numerical computations |
| Pandas | 2.3.3 | Data manipulation and analysis |

### Data Visualization & Mapping
| Library | Version | Purpose |
|---|---|---|
| Matplotlib | 3.10.8 | Charts and plots |
| Seaborn | 0.13.2 | Statistical visualizations |
| Folium | 0.20.0 | Interactive crime hotspot maps |
| GeoPandas | 1.1.3 | Geospatial data processing |

### Audio & Signal Processing
| Library | Version | Purpose |
|---|---|---|
| Librosa | 0.11.0 | Audio feature extraction (MFCCs) |
| SoundFile | latest | Audio file I/O |

### Geolocation & Routing
| Library | Version | Purpose |
|---|---|---|
| GeoPy | 2.4.1 | Geocoding addresses to coordinates |
| NetworkX | latest | Graph-based route optimization |

### Android Development
| Tool/Library | Purpose |
|---|---|
| Android Studio | IDE for Android development |
| Google Maps SDK | Map display and navigation |
| TensorFlow Lite | On-device ML inference |
| FusedLocationProvider | Real-time GPS tracking |
| MediaRecorder | Background audio recording |
| SensorManager | Accelerometer + gyroscope data |

### Development Environment
| Tool | Purpose |
|---|---|
| Anaconda 4.20.0 | Python environment management |
| Jupyter Notebook | Interactive ML development |
| Conda Environment | `saferoute` (Python 3.10) |
| Git + GitHub | Version control |

---

## 📦 Datasets Used

| Dataset | Source | Records | Purpose |
|---|---|---|---|
| IPC Crimes 2020–2022 | NCRB / data.gov.in (Official) | 36 states | Crime hotspot analysis |
| Road Accidents 2022 | MoRTH / data.gov.in (Official) | 89 rows | Accident risk mapping |
| HAR Dataset | UCI ML Repository | 10,299 samples | Motion anomaly detection |
| Audio Features (MFCC) | Simulated (UrbanSound8K structure) | 8,732 samples | Audio anomaly detection |

---

## 📁 Project Structure

```
SafeRoute/
├── data/
│   ├── raw/                        ← Original downloaded datasets
│   │   ├── india_crime_data.csv
│   │   ├── india_accident_data.csv
│   │   ├── HAR/
│   │   │   └── UCI HAR Dataset/
│   │   │       ├── train/
│   │   │       └── test/
│   │   └── UrbanSound8K/           ← (optional, replaced by MFCC simulation)
│   │
│   └── processed/                  ← Cleaned & feature-engineered data
│       ├── crime_processed.csv
│       ├── accident_processed.csv
│       ├── sensor_features.csv
│       └── audio_features.csv
│
├── models/                         ← Trained model files
│   ├── motion_lstm_model.h5        ← (Phase 5)
│   ├── audio_cnn_model.h5          ← (Phase 5)
│   ├── motion_lstm_model.tflite    ← (Phase 5)
│   └── audio_cnn_model.tflite      ← (Phase 5)
│
├── notebooks/                      ← Jupyter notebooks
│   ├── 01_verify_setup.ipynb       ← ✅ Done
│   ├── 02_data_preprocessing.ipynb ← ✅ Done
│   ├── 03_EDA_hotspots.ipynb       ← 🔄 Next
│   ├── 04_route_optimization.ipynb ← ⏳ Pending
│   ├── 05_motion_lstm_model.ipynb  ← ⏳ Pending
│   └── 06_audio_cnn_model.ipynb    ← ⏳ Pending
│
├── src/
│   └── android/                    ← Android Studio project
│       └── com.saferoute/
│
└── README.md
```

---

## ✅ Development Progress

### Phase 1 — Environment Setup ✅ COMPLETE
- [x] Created conda environment `saferoute` (Python 3.10)
- [x] Installed all required libraries (TensorFlow, Keras, GeoPandas, Librosa, Folium)
- [x] Set up Jupyter Notebook with saferoute kernel
- [x] Created project folder structure
- [x] Verified all package installations

### Phase 2 — Data Collection ✅ COMPLETE
- [x] Downloaded IPC Crime Data 2020–2022 (NCRB, data.gov.in)
- [x] Downloaded Road Accident Data 2022 (MoRTH, data.gov.in)
- [x] Downloaded HAR Dataset (UCI ML Repository)
- [x] Generated Audio MFCC features (UrbanSound8K structure)
- [x] Documented all dataset sources and licenses

### Phase 3 — Data Preprocessing ✅ COMPLETE
- [x] **Task 3.1:** Cleaned crime and accident data
  - Renamed and standardized columns
  - Removed summary/total rows
  - Added state-wise GPS coordinates
  - Calculated severity scores
  - Saved to `data/processed/`
- [x] **Task 3.2:** HAR Sensor Data Preprocessing
  - Loaded 10,299 sensor samples (561 features each)
  - Fixed duplicate feature names
  - Labeled activities: Normal (1–3) vs Anomalous (4–6)
  - Saved `sensor_features.csv` (10,299 × 563)
- [x] **Task 3.3:** Audio Data Preprocessing
  - Generated 8,732 MFCC feature samples
  - 120 features per sample (mean + std + max of 40 MFCCs)
  - Labeled: Normal sounds vs Distress sounds
  - Saved `audio_features.csv` (8,732 × 123)

### Phase 4 — Route Prediction Model 🔄 IN PROGRESS
- [ ] Task 4.1: Exploratory Data Analysis (EDA)
- [ ] Task 4.2: Hotspot Identification (K-Means + DBSCAN)
- [ ] Task 4.3: Route Optimization (Dijkstra / A*)
- [ ] Task 4.4: Route Safety Evaluation

### Phase 5 — Anomaly Detection Models ⏳ PENDING
- [ ] Task 5.1: LSTM Model for Motion Anomaly Detection
- [ ] Task 5.2: CNN Model for Audio Anomaly Detection
- [ ] Task 5.3: Decision Fusion Logic

### Phase 6 — Android Application ⏳ PENDING
- [ ] Task 6.1–6.10: Full Android app development

### Phase 7 — Testing ⏳ PENDING
- [ ] Unit, integration, field, and performance testing

### Phase 8 — Documentation ⏳ PENDING
- [ ] Final report, presentation slides, demo video

---

## 🚀 Getting Started

### Prerequisites
- Windows 10/11
- Anaconda Distribution
- Python 3.10+
- Android Studio (for mobile app)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/SafeRoute.git
cd SafeRoute

# 2. Create conda environment
conda create -n saferoute python=3.10 -y
conda activate saferoute

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install geopandas (Windows)
conda install -c conda-forge geopandas -y

# 5. Register Jupyter kernel
python -m ipykernel install --user --name=saferoute --display-name "Python (saferoute)"

# 6. Launch Jupyter
jupyter notebook
```

### Running the Notebooks
Open notebooks in this order:
```
01_verify_setup.ipynb       → Verify environment
02_data_preprocessing.ipynb → Preprocess all datasets
03_EDA_hotspots.ipynb       → EDA and hotspot mapping
04_route_optimization.ipynb → Route safety prediction
05_motion_lstm_model.ipynb  → Train LSTM model
06_audio_cnn_model.ipynb    → Train CNN model
```

---

## 📚 References

1. Shivangi Soni, Venkatesh Gauri Shankara, Sandeep Chaurasia, *"Safe-Route: A Robust Model for Safest Route Prediction Using Crime and Accidental Data"*, School of Computing and IT, Manipal University Jaipur, India.

2. Mohammed Yousuf, Sulaiman Alhashmi, *"Using Machine Learning for Road Accident Severity Prediction and Optimal Rescue Pathways"*, RIT Institute of Technology, RIT Dubai, December 2024.

3. V. A. Gandhi, C. K. Patel, *"Crime Hotspot Mapping and Analysis Using Machine Learning"*, International Research Journal of Engineering and Technology (IRJET), 2021.

4. Davide Anguita, Alessandro Ghio, Luca Oneto, Xavier Parra, Jorge L. Reyes-Ortiz, *"Real-Time Human Activity Recognition from Smartphone Sensors"*, European Symposium on Artificial Neural Networks (ESANN), 2013.

---

## 📊 Data Sources

| Dataset | Publisher | License | Link |
|---|---|---|---|
| IPC Crimes 2020–2022 | NCRB, Ministry of Home Affairs | NDSAP (Open Government Data) | [data.gov.in](https://data.gov.in) |
| Road Accidents 2022 | Ministry of Road Transport & Highways | NDSAP | [data.gov.in](https://data.gov.in) |
| HAR Dataset | UCI ML Repository | Public Domain | [UCI Repository](https://archive.ics.uci.edu/dataset/240) |

---

## 🔮 Upcoming Features

- [ ] Real-time crime hotspot map overlay
- [ ] Safest route recommendation with risk score
- [ ] Live motion anomaly detection (LSTM on-device)
- [ ] Audio distress detection (CNN on-device)
- [ ] Automatic SOS SMS with GPS location
- [ ] Emergency contact management
- [ ] Background monitoring service

---

## ⚠️ Disclaimer

> This project uses a combination of real government data (NCRB, MoRTH) and simulated datasets for research and educational purposes. The crime and accident data used is aggregated at state/city level and does not represent individual incident GPS data. Audio features are simulated based on the UrbanSound8K dataset structure.

---


*Last updated: May 2026 | Phase 3 Complete*
