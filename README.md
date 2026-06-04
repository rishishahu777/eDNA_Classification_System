# 🧬 eDNA Classification System

AI-Powered Environmental DNA Analysis and Classification Platform

Developed by Team AGNI

---

## 📖 Overview

The eDNA Classification System is an AI-driven biological analysis platform that classifies environmental DNA (eDNA) sequences into biological classes using Machine Learning.

The system leverages DNA sequence processing, k-mer feature extraction, and XGBoost classification to identify organisms from environmental samples. It also includes a graphical user interface, role-based access control, audit logging, automated PDF report generation, and optional blockchain integration for tamper-proof prediction records.

This platform is designed for biodiversity monitoring, ecological research, environmental assessment, and bio-surveillance applications.

---

# 🎯 Key Features

### 🧬 DNA Sequence Classification
- Environmental DNA sequence analysis
- Multi-class biological classification
- Confidence-based organism prediction
- Unknown species detection

### 🤖 Machine Learning Powered
- XGBoost Classification Model
- K-mer Feature Extraction
- Automated Data Cleaning Pipeline
- Confidence Score Calculation

### 🖥️ Interactive GUI
- User-friendly PyQt6 interface
- Prediction dashboard
- Analytics visualization
- Real-time classification results

### 🔐 Role-Based Access Control
- Admin Access
- Scientist Access
- Viewer Access

### 📊 Reporting & Analytics
- Automatic PDF report generation
- Prediction history tracking
- Audit logs
- Statistical analysis dashboard

### ⛓️ Blockchain Integration
- Prediction hash generation
- Immutable blockchain logging
- Tamper-proof record verification
- Ethereum Sepolia testnet support

### 🗄️ Database Support
- SQLite audit logging
- User management
- Classification history storage

---

# 🏗️ Project Structure

```text
eDNA_Classification_System/
│
├── README.md
│
├── eDNA Sequencing/
│
│   ├── Dataset/
│   │   └── Sample_10000.csv
│   │
│   ├── Frontend/
│   │   └── gui.py
│   │
│   ├── ML model/
│   │   └── main.py
│   │
│   └── eDNA_Report/
│       └── eDNA_Report_*.pdf
│
└── Supporting Files
```

---

# ⚙️ System Workflow

```text
Environmental Sample
          ↓
DNA Sequencing
          ↓
DNA Sequence Cleaning
          ↓
K-mer Feature Extraction
          ↓
XGBoost Classification
          ↓
Confidence Evaluation
          ↓
Known / Unknown Organism Detection
          ↓
Result Storage
          ↓
PDF Report Generation
          ↓
Optional Blockchain Logging
```

---

# 🧠 Machine Learning Pipeline

The system uses an XGBoost-based classification model trained on environmental DNA datasets.

### Step 1: DNA Cleaning

Invalid characters are removed from DNA sequences.

Example:

Input:

ATCGXX12ATCG

Output:

ATCGATCG

---

### Step 2: K-mer Generation

DNA sequences are converted into k-mer frequency vectors.

Example:

DNA:

ATCGATCG

4-mers:

ATCG
TCGA
CGAT
GATC
ATCG

---

### Step 3: Feature Vector Creation

K-mer counts are transformed into numerical features suitable for machine learning.

---

### Step 4: XGBoost Classification

The trained model predicts the biological class associated with the DNA sequence.

Output Example:

```text
Prediction: Actinopterygii
Confidence: 92%
```

---

### Step 5: Unknown Species Detection

If prediction confidence falls below the threshold:

```text
Confidence < 70%
```

The organism is classified as:

```text
UNKNOWN ORGANISM
```

This helps reduce false-positive predictions.

---

# ⛓️ Blockchain Usage

One of the unique features of this project is blockchain-based prediction verification.

## Why Blockchain?

Scientific records should remain:

- Secure
- Verifiable
- Immutable
- Tamper Resistant

To achieve this, prediction records can be logged onto the Ethereum blockchain.

---

## Blockchain Workflow

```text
DNA Sequence
      ↓
Generate SHA-256 Hash
      ↓
Run Classification
      ↓
Generate Prediction
      ↓
Store Prediction Hash
      ↓
Log Record to Blockchain
```

---

## Stored Blockchain Data

The blockchain stores:

- DNA Sequence Hash
- Predicted Class
- Confidence Score
- Timestamp

This ensures that prediction results cannot be modified without detection.

---

## Blockchain Technologies

- Ethereum Sepolia Testnet
- Web3.py
- Smart Contract Interaction
- SHA-256 Hashing

---

# 🛠️ Tech Stack

## Programming Language

- Python

## Machine Learning

- XGBoost
- Scikit-Learn
- NumPy
- Pandas

## GUI Development

- PyQt6

## Database

- SQLite

## Blockchain

- Ethereum
- Web3.py

## Reporting

- ReportLab

---

# 📂 Dataset Format

CSV Format:

```csv
sequence,class,genus
ATCGATCGATCG,Actinopterygii,Danio
CGTAGCTAGCTA,Mammalia,Homo
```

Columns:

| Column | Description |
|----------|-------------|
| sequence | DNA Sequence |
| class | Biological Class |
| genus | Organism Genus |

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/your-username/eDNA_Classification_System.git
cd eDNA_Classification_System
```

## Install Dependencies

```bash
pip install pandas numpy scikit-learn xgboost pyqt6 reportlab web3
```

## Run Machine Learning Model

```bash
python main.py
```

## Launch GUI

```bash
python gui.py
```

---

# 🔑 Default Credentials

| Role | Username | Password |
|--------|-----------|------------|
| Admin | admin | admin123 |
| Scientist | scientist | scientist123 |
| Viewer | viewer | viewer123 |

---

# 🌍 Applications

- Biodiversity Monitoring
- Wildlife Conservation
- Environmental Impact Assessment
- Marine Ecosystem Monitoring
- Freshwater Ecosystem Analysis
- Agricultural Bio-Surveillance
- Research Laboratories
- Ecological Studies

---

# 🔮 Future Improvements

- Deep Learning-Based Classification
- Real-Time DNA Sequence Streaming
- Cloud-Based Deployment
- Multi-Chain Blockchain Support
- Species Recommendation System
- Advanced Visualization Dashboard
- REST API Integration

---

# 👨‍💻 Team AGNI

An AI-powered biological intelligence platform combining Machine Learning, Environmental DNA Analysis, and Blockchain Technology for next-generation ecological monitoring.

---

## ⭐ If you found this project useful, consider giving it a star!
