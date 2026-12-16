# 🛡️ Advanced Phishing Website & Email Detection Using Machine Learning

[![Python 3.13](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Model Accuracy](https://img.shields.io/badge/RF_Accuracy-99.57%25-2ed573?style=for-the-badge)](#-machine-learning-evaluation-metrics)
[![Status](https://img.shields.io/badge/Status-Complete_&_Verified-blue?style=for-the-badge)](#)

> **Class 12 (12th Standard) Computer Science Project**  
> **Topic:** Advanced Phishing Website & Email Detection Using Machine Learning  
> **Author:** M. Nanda Krishna ([nandakrishnamaddineni77@gmail.com](mailto:nandakrishnamaddineni77@gmail.com))

---

## 📌 Project Overview

Phishing is one of the most common techniques used to steal passwords, financial data, and personal accounts. Conventional security filters depend heavily on fixed **blocklists**, which often miss newly created malicious websites and clever social-engineering emails.

**Advanced Phishing Website & Email Detection Using Machine Learning** is a practical cybersecurity web application built to go beyond static blocklists using **automated feature analysis and pattern classification**. The platform examines 16 structural and lexical properties of any URL, evaluates email headers and deceptive wording through NLP rules, and scores embedded links in real time to give a clear safety verdict.

---

## ✨ Core Modules & Capabilities

### 1. 🌐 URL & Website Phishing Scanner (Machine Learning Engine)
- **16-Attribute Feature Extractor**: Parses submitted web addresses to inspect domain structure, host irregularities, and hiding techniques.
- **Random Forest Model**: An ensemble classifier achieving **99.57%** validation accuracy.
- **Live Results View**: Shows a Safe or Phishing verdict, a 0–100 risk gauge, model confidence score, and color-coded cards explaining each detected signal.
- **Built-in Sample URLs**: Quick-test buttons for fake PayPal pages, raw IP links, lookalike domains, and trusted websites.

### 2. 📧 Email Phishing & Threat Analyzer (NLP + Link ML)
- **Header Authenticity Check**: Reviews email headers for SPF, DKIM, and DMARC verification status.
- **Sender vs. Reply-To Mismatch**: Flags impersonation attempts when the sender domain differs from the reply address.
- **Language & Urgency Scoring**: Identifies manipulative phrasing such as false urgency, account-lock threats, wire-transfer requests, and credential prompts.
- **Embedded Link Scanning**: Pulls every URL out of the email message and runs it through the ML URL classifier for a combined risk assessment.

### 3. 📊 Model Analytics & Scan History (Class 12 Evaluation View)
- **Model Comparison**: Compares **Random Forest**, **Logistic Regression**, and **Decision Tree** performance side by side.
- **Confusion Matrix & Metrics**: Displays precision, recall, F1-score, and error rates clearly.
- **Feature Importance Chart**: Highlights which URL attributes contribute most to the Random Forest predictions.
- **Audit Log & Export**: Searchable history of previous scans with one-click **CSV download**.

### 4. 🔐 User Login & Session Handling
- Account registration and login backed by SQLite with hashed passwords and token-based session checks.

---

## 🔬 Feature Extraction Engine (16 URL Features)

The feature extraction engine (`server/engine/feature_extractor.py`) inspects 16 key attributes:

| # | Feature Name | Description | Threat Indicator |
|---|--------------|-------------|------------------|
| 1 | **IP Address Usage** | Detects raw IPv4/IPv6 addresses bypassing DNS | High risk |
| 2 | **URL Length** | Categorizes normal (<54), suspicious (54–75), and long (>75) | Concealed redirects |
| 3 | **Shortening Service** | Detects bit.ly, tinyurl, t.co, is.gd, etc. | Masked destinations |
| 4 | **Authentication `@` Symbol** | Checks for `@` symbol causing browser redirection | Basic auth exploits |
| 5 | **Double Slash `//` Redirect** | Flags `//` inside path after protocol (index > 7) | Open redirect trick |
| 6 | **Prefix / Suffix `-`** | Detects hyphens in domain (e.g. `paypal-security.com`) | Lookalike domains |
| 7 | **Subdomain Depth** | Counts nested dots in hostname | Multi-level spoofing |
| 8 | **SSL / Encryption Protocol** | Checks for valid HTTPS vs unencrypted HTTP | Insecure transport |
| 9 | **HTTPS Token in Domain** | Detects `'https'` inside domain text (`https-verify.com`) | Brand deception |
| 10 | **Port Specification** | Flags non-standard ports (e.g. `:8080`, `:8888`) | Ad-hoc phishing hosts |
| 11 | **Suspicious TLD** | Matches against abusive free/low-cost TLDs (`.tk`, `.xyz`, etc.)| Short-lived domains |
| 12 | **Domain Shannon Entropy** | Calculates mathematical randomness of domain string | DGA / Algorithm hosts |
| 13 | **Phishing Keyword Density**| Scans for triggers (`login`, `verify`, `banking`, `secure`) | Credential baiting |
| 14 | **Numeric Digits in Host** | Counts numeric characters in the hostname | Random host strings |
| 15 | **URL Path Depth** | Measures directory complexity of the resource path | Obfuscated structure |
| 16 | **Special Character Count** | Tallies `?`, `=`, `&`, `%`, `_`, `~` in query strings | Token obfuscation |

---

## 🧠 Machine Learning Evaluation Metrics

The classification models were trained and validated on a balanced benchmark dataset of **3,500 samples** representing features from the UCI Phishing Websites Dataset and live PhishTank feeds:

| Algorithm | Accuracy | Precision | Recall | F1-Score | Status |
|-----------|----------|-----------|--------|----------|--------|
| **Random Forest Classifier** | **99.57%** | **99.57%** | **99.57%** | **99.57%** | 🏆 **Production Model** |
| **Logistic Regression** | 99.71% | 99.71% | 99.71% | 99.71% | Evaluated |
| **Decision Tree Classifier** | 97.57% | 97.54% | 97.60% | 97.57% | Evaluated |

### Top Predictive Features (Random Forest Feature Importances)
1. **Phishing Keyword Density** (~18.5% importance)
2. **SSL / Protocol Security** (~15.2% importance)
3. **Subdomain Depth** (~14.1% importance)
4. **Prefix/Suffix `-` in Domain** (~11.4% importance)
5. **URL Length** (~9.8% importance)
6. **Top-Level Domain (TLD) Risk** (~8.6% importance)
7. **Shortening Service Detection** (~7.3% importance)
8. **Domain Shannon Entropy** (~5.7% importance)

---

## 🛠️ Technology Stack

- **Machine Learning & Data Science**:
  - `scikit-learn` — Model training, cross-validation, and inference (Random Forest, Logistic Regression, Decision Tree)
  - `pandas` & `numpy` — Feature vector manipulation and statistical datasets
  - `joblib` — Binary model serialization (`phishing_rf_model.pkl`)
- **Backend & APIs**:
  - `Python 3.13` — Core execution environment
  - `Flask` & `flask-cors` — RESTful API architecture and static file serving
  - `SQLite3` — Relational database for scans, user auth, and threat reports
- **Frontend Architecture**:
  - `HTML5` & `Vanilla CSS3` — Responsive glassmorphism interface with dark-mode palette
  - `JavaScript (ES6+)` — Dynamic asynchronous DOM updates and API clients

---

## 📂 Project Structure

```bash
advanced-Email-phishing-detection-suite/
├── index.html                    # Platform home & 3 core modules overview
├── link-scanner.html             # Machine Learning URL & Website Phishing Detector
├── email-analyzer.html           # Email threat triage & embedded link ML analyzer
├── dashboard.html                # Model evaluation metrics & scan history analytics
├── login.html                    # User authentication (Login / Register)
├── style.css                     # Global UI design system & animations
├── script.js                     # Client-side validation, API communication, triage logic
├── theme.js                      # Dark/Light theme switcher
├── package.json                  # Root npm project launcher
├── .gitignore                    # Git exclusions (.venv, node_modules, secrets, *.db)
├── README.md                     # Project documentation
│
├── media/                        # Custom-generated module card visuals
│
└── server/
    ├── app.py                    # Flask REST API server & static asset host
    ├── database.py               # SQLite schema (users, scans, reported_threats)
    ├── requirements.txt          # Python dependencies specification
    ├── package.json              # Backend script runner
    ├── phishing_database.db      # SQLite database file
    │
    └── ml/
        ├── __init__.py           # ML package initializer
        ├── feature_extractor.py  # 16-Feature extraction engine
        ├── model_trainer.py      # Random Forest trainer, evaluator & predictor
        ├── email_detector.py     # NLP lexical & header security engine
        ├── phishing_rf_model.pkl # Serialized trained Random Forest model
        └── model_metrics.json    # Benchmark evaluation metrics & feature importances
```

---

## 🚀 Quick Start & Installation Guide

### Prerequisites
- [Python 3.10+](https://python.org) installed
- [Node.js](https://nodejs.org) (optional, for `npm start`)
- Git installed

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd advanced-Email-phishing-detection-suite
```

### 2. Set Up Python Virtual Environment
```bash
cd server
python -m venv .venv

# On Windows (PowerShell):
.\.venv\Scripts\activate

# On macOS / Linux:
source .venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

### 3. Run the Application

**Option A: Using npm (from project root or server)**:
```bash
npm start
```

**Option B: Using Python directly**:
```bash
cd server
.\.venv\Scripts\python app.py
```

### 4. Access the Web Application
Open your browser and navigate to:
👉 **[http://localhost:3000](http://localhost:3000)**

**Default Credentials**:
- Username: `admin` | Password: `admin123`
- Username: `student` | Password: `class12_2026`
*(Or click "Register here" on the login screen to create a new user profile)*

---

## 📡 REST API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/predict/url` | Extract 16 features & predict URL legitimacy via ML | Yes (Bearer Token) |
| `POST` | `/api/predict/email` | Comprehensive email NLP triage & embedded link scan | Yes (Bearer Token) |
| `GET`  | `/api/model-info` | Scikit-Learn accuracy, confusion matrix & feature weights | No |
| `GET`  | `/api/history` | Retrieve logged user scan history | Yes (Bearer Token) |
| `POST` | `/api/history` | Log a manual threat scan | Yes (Bearer Token) |
| `POST` | `/api/report` | Submit community threat feedback / false positive | Yes (Bearer Token) |
| `GET`  | `/api/reports` | List community verified threat reports | No |
| `POST` | `/api/auth/register` | Register new user account | No |
| `POST` | `/api/auth/login` | Authenticate credentials and return session token | No |
| `GET`  | `/api/auth/me` | Verify active session status | Yes (Bearer Token) |

---

## 👨‍💻 Author & Acknowledgments

- **Author:** M. Nanda Krishna (Class 12 Student)
- **Email:** [nandakrishnamaddineni77@gmail.com](mailto:nandakrishnamaddineni77@gmail.com)
- **Dataset Reference:** UCI Machine Learning Repository & PhishTank Community Feeds
