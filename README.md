# eDNA_Classification_System

AI-Powered Environmental DNA Analyzer
Made by Team AGNI

Overview

The eDNA Classification System is a machine learning platform that classifies environmental DNA sequences into biological classes using XGBoost. It includes a secure GUI interface, role-based access control, analytics dashboard, and optional blockchain logging for tamper-proof prediction records.

The system is designed for researchers, environmental monitoring, and biological data analysis.

Features

Multi-class DNA classification using XGBoost

Confidence-based unknown organism detection

Desktop GUI with analytics dashboard

Role-based user access (Admin / Scientist / Viewer)

SQLite database for audit logs and history

Optional blockchain logging for prediction integrity

Automatic PDF report generation

Tech Stack

Python, PyQt6, XGBoost, Pandas, NumPy, SQLite, Web3.py, ReportLab

Installation
git clone https://github.com/your-repo/edna-system
cd edna-system
pip install -r requirements.txt
python main.py

Default Login

Admin: admin / admin123
Scientist: scientist / scientist123
Viewer: viewer / viewer123

Dataset Format

CSV:

sequence , class , genus

Applications

Environmental monitoring, biodiversity analysis, bio-surveillance, research laboratories.
