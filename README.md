
# AI-Powered Phishing URL Detector (Python + Machine Learning)

## 📌 Project Overview
A machine learning cybersecurity project that extracts lexical and structural URL features (URL length, special characters, HTTPS usage, raw IP addresses, and phishing keywords) to classify malicious vs. legitimate websites using a **Random Forest Classifier**.

## 🛠️ Tools & Libraries
* **Language:** Python 3
* **Machine Learning & Data:** `scikit-learn`, `pandas`, `re` (Regular Expressions)
* **Editor:** Visual Studio Code

## 🤖 Live Scan Output
![AI Phishing Scan Results](ai_scan_output.png)

## 🔍 How It Works
1. **Feature Engineering:** Parses URLs into 7 security indicators (`url_length`, `dot_count`, `hyphen_count`, `has_at_symbol`, `uses_https`, `has_ip_address`, `suspicious_words`).
2. **Model Training:** Trains a 100-tree **Random Forest Classifier** to distinguish legitimate domains from phishing lures.
3. **Real-Time Risk Scoring:** Outputs both a binary verdict (`SAFE` vs. `PHISHING ALERT`) and a percentage risk probability score for incoming URLs.

## 📂 Repository Files
* `phishing_detector.py` – Complete feature extraction, model training, and live URL prediction script.
* `ai_scan_output.png` – Terminal execution output demonstrating live phishing detection.
