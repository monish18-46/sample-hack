🛡️ AI-Powered Scam Message Detector

🚀 Overview

This project is a hybrid scam detection system that analyzes text messages and identifies potential fraud using both rule-based logic and AI.

It supports multiple languages, detects suspicious patterns, and provides explainable results such as risk score, highlighted keywords, and extracted entities.

---

✨ Features

- 🌐 Multilingual Support (English, Hindi, Tamil, Telugu, Kannada, Malayalam)
- 🔄 Automatic Translation to English
- 🧠 AI-Based Detection using Naive Bayes
- ⚠️ Rule-Based Risk Scoring
- 🎯 Keyword Highlighting
- 🔍 Entity Extraction:
  - UPI IDs
  - Links
  - Amounts
- 📊 Risk Score & Confidence Level
- 📌 Explainable Output (Reasons for detection)

---

🧠 How It Works

1. Detects the language of the input message
2. Translates it to English
3. Runs:
   - Rule-based analysis
   - AI model prediction
4. Combines both results
5. Extracts important entities (UPI, links, amounts)

---

🛠️ Tech Stack

- Python
- scikit-learn
- pandas
- langdetect
- deep-translator

---

📦 Installation

pip install scikit-learn pandas langdetect deep-translator

---

▶️ Usage

python scam_detector.py

Enter a message:

Enter message: Your account is blocked, click http://fake.com now

---

📊 Sample Output

Label        : FRAUD
Risk Score   : 75
AI Label     : SCAM
AI Confidence: 0.91

Highlighted Message:
Your [ACCOUNT] is [BLOCKED], [CLICK] http://fake.com now

---

🎯 Use Cases

- Phishing SMS detection
- Banking fraud alerts
- WhatsApp scam detection
- Cybersecurity awareness tools

🏆 Hackathon Pitch

A hybrid AI + rule-based system that detects scam messages across multiple languages with explainable outputs, improving user awareness and fraud prevention.

--

👨‍💻 Author

Your Name
