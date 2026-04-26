

# 🧠💊 AI Medicine Recognition App (OCR + FastAPI + Flutter)

This project is a cloud-ready, AI-powered application that extracts and identifies medicine names from prescription images.

It combines:

* 📱 Flutter (mobile app with camera input)
* 🔍 OCR (text extraction from prescriptions)
* ⚡ FastAPI (backend API)
* 🧠 Python-based NLP (medicine detection logic)

---

# 🚀 Quick Start

## Backend Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn app:app --reload
```

## Frontend Setup

```bash
flutter pub get
flutter run
```

---

# 📁 Project Structure Overview

```
.
├── backend/
│   ├── app.py
│   ├── parser.py
│   └── requirements.txt
│
├── frontend/
│   └── flutter_app/
│
├── utils/
│   └── ocr_utils.py
│
├── data/
│   └── medicine_list.txt
│
└── README.md
```

---

# ⚠️ IMPORTANT: Files You MUST Modify

## 1. 🟡 Medicine List (MANDATORY)

📍 Path: `/data/medicine_list.txt`

### What to change:

* Add more medicine names relevant to your use case

### Why:

* The detection system relies on this list
* Improves accuracy of results

---

## 2. 🟡 Parser Logic

📍 Path: `/backend/parser.py`

### Example:

```python
KNOWN_MEDICINES = [
    "paracetamol",
    "ibuprofen",
    "amoxicillin",
    "azithromycin"
]
```

### You should update:

* Add more medicines
* Improve matching logic (regex / fuzzy matching)

---

## 3. 🟡 OCR Configuration

📍 Path: `/utils/ocr_utils.py`

### Modify:

* OCR engine settings
* Image preprocessing logic

### Why:

* Better OCR = better medicine detection

---

## 4. 🟡 Backend API

📍 Path: `/backend/app.py`

### You may update:

* API routes
* Request/response format
* Integration with ML models or external APIs

---

## 5. 🟡 Flutter Camera Integration

📍 Path: `/frontend/flutter_app/`

### Update:

* Camera permissions
* API endpoint URL

```dart
const String API_URL = "http://127.0.0.1:8000";
```

---

# 🔐 Recommended Improvements (Production)

Before production deployment:

* Use HTTPS instead of localhost
* Add authentication (JWT / OAuth)
* Deploy backend on AWS / GCP
* Use secure storage for API keys
* Add logging & monitoring

---

# 🔄 Manual Setup Required

Some steps are not automated:

## Flutter

* Enable camera permissions (Android/iOS)
* Test on real device

## Backend

* Ensure Python environment is properly configured
* Install OCR dependencies (e.g., Tesseract if used)

---

# 📊 Optional Enhancements

You can extend this system with:

* 🤖 ML model for handwritten prescription recognition
* 🌐 Integration with medical databases (RxNorm alternatives)
* 📊 Dosage and schedule extraction
* ☁️ Cloud deployment (Docker + CI/CD)
* 🧾 Patient history tracking

---

# 🧪 Testing Flow

1. Run backend server
2. Launch Flutter app
3. Capture prescription image
4. Verify:

* OCR extracts text correctly
* Medicines are detected
* Results displayed in app

---

# ⚠️ Disclaimer

This is a **development and educational project**.

* Not suitable for real medical decisions
* Not compliant with healthcare regulations
* Requires validation before any real-world use

---

# 🤝 Contributing

Contributions are welcome.

* Fork the repository
* Create a feature branch
* Submit a pull request

---

# 📄 License

MIT License

---


