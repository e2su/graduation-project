# EdgeGuard — AI-Powered Intrusion Detection System

EdgeGuard is an edge-deployed network intrusion detection system (IDS) that combines machine learning with real-time packet inspection. Built on a Raspberry Pi 5, it uses a Random Forest classifier trained on the CICIDS2017 dataset alongside Snort 3 to detect and score network threats, with results visualized through a Flask web dashboard.

---

## Features

- Real-time network traffic capture and analysis using Snort 3
- Random Forest classifier trained on the CICIDS2017 dataset
- Risk scoring engine that quantifies threat severity
- Flask-based web dashboard for live monitoring and alerts
- Lightweight deployment on Raspberry Pi 5 (Ubuntu)

---

## System Architecture

```
Network Traffic
      │
      ▼
   Snort 3  ──────────────────────────────►  Alert Logs
      │
      ▼
 Packet Parser
      │
      ▼
 Feature Extractor
      │
      ▼
 Random Forest Model  ──►  Risk Score
      │
      ▼
 Flask Dashboard
```

---

## Tech Stack

| Component        | Technology                        |
|------------------|-----------------------------------|
| Hardware         | Raspberry Pi 5 (Ubuntu 24.04)     |
| IDS Engine       | Snort 3                           |
| ML Framework     | scikit-learn (Random Forest)      |
| Dataset          | CICIDS2017                        |
| Backend          | Python, Flask                     |
| Frontend         | HTML, CSS, JavaScript             |

---

## Dataset

The model is trained on the **CICIDS2017** (Canadian Institute for Cybersecurity Intrusion Detection Evaluation Dataset 2017), which contains labeled network traffic for various attack types including:

- DoS / DDoS
- Port Scans
- Brute Force
- Web Attacks
- Infiltration

---

## ML Pipeline

1. Merge and clean CICIDS2017 CSV files
2. Feature selection and preprocessing
3. Train Random Forest classifier
4. Evaluate model (accuracy, precision, recall, F1)
5. Export model for inference on device

---

## Installation

### Prerequisites

- Raspberry Pi 5 running Ubuntu 24.04
- Python 3.10+
- Snort 3 installed and configured

### Setup

```bash
# Clone the repository
git clone https://github.com/e2su/EdgeGuard.git
cd EdgeGuard

# Install Python dependencies
pip install -r requirements.txt

# Run the Flask dashboard
python app.py
```

---

## Project Structure

```
EdgeGuard/
├── model/
│   ├── train.py          # ML training pipeline
│   ├── predict.py        # Inference logic
│   └── model.pkl         # Trained Random Forest model
├── snort/
│   └── snort.conf        # Snort 3 configuration
├── app/
│   ├── app.py            # Flask application
│   └── templates/        # Dashboard HTML templates
├── data/
│   └── preprocessing.py  # CICIDS2017 data processing
├── requirements.txt
└── README.md
```

---

## Results

| Metric    | Score  |
|-----------|--------|
| Accuracy  | —      |
| Precision | —      |
| Recall    | —      |
| F1 Score  | —      |

> Fill in your evaluation results after final model testing.

---

## Author

**Khalid Alghanemy**  
Computer Engineering Graduate — King Khalid University  
GitHub: [github.com/e2su](https://github.com/e2su)

---

## License

This project is for academic purposes. All rights reserved.
