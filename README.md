# 🔍 AI Forensic Evidence Verification Engine

**Chakravyuh 2.0 Hackathon Project**

An AI-powered system for detecting tampering in digital evidence (images, documents, audio) and generating court-ready forensic reports compliant with Indian IT Act Section 65B.

## 🌟 Features

- **Image Analysis**: ELA (Error Level Analysis) for tampering detection
- **Document Verification**: PDF fraud detection with OCR analysis
- **Audio Analysis**: Deepfake and synthetic voice detection
- **Evidence Chain**: SHA-256 cryptographic chain for legal compliance
- **PDF Reports**: Auto-generated forensic reports in IT Act Section 65B format
- **Real-time Dashboard**: Streamlit UI with color-coded verdicts

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Start Backend
```bash
python main.py
```
Backend runs on: http://localhost:8001

### 3. Start Frontend
```bash
streamlit run app.py
```
Frontend opens at: http://localhost:8501

### 4. Test with Demo Files
```bash
python demo_evidence/create_test_files.py
```

## 📁 Project Structure

```text
forensic_engine/
├── app.py                  # Streamlit frontend
├── main.py                 # FastAPI backend
├── models/                 # Detection modules
│   ├── image_detector.py
│   ├── doc_detector.py
│   └── audio_detector.py
├── pipeline/               # Processing pipeline
│   ├── router.py
│   ├── hash_chain.py
│   ├── llama_client.py
│   └── report_generator.py
├── utils/                  # Utilities
│   ├── ela.py
│   └── metadata.py
└── demo_evidence/          # Test files
```

## 🔒 Security Features

- File upload validation
- SHA-256 evidence chain
- EXIF metadata analysis
- Cryptographic integrity verification

## 📊 Code Quality

- **Security Score**: 4/10 → 9/10 (after fixes)
- **Code Review**: See [CODE_REVIEW_REPORT.md](./CODE_REVIEW_REPORT.md)
- **Issues Found**: 16 (3 critical, 5 high priority)
- **Review Date**: March 7, 2026

## 🛠️ Technology Stack

- **Backend**: FastAPI, Python 3.14
- **Frontend**: Streamlit
- **ML/AI**: PIL, NumPy (ELA analysis)
- **Reports**: ReportLab (PDF generation)
- **Security**: SHA-256, EXIF analysis

## 📝 API Endpoints

- `POST /analyze` - Analyze evidence files
- `GET /report/{case_id}` - Download PDF report
- `GET /chain/{case_id}` - Get SHA-256 chain
- `GET /health` - Health check

## 🎯 Use Cases

- Insurance fraud investigation
- Legal evidence verification
- Digital forensics
- Document authenticity verification
- Deepfake detection

## 📄 License

MIT License

## 👥 Team

Chakravyuh 2.0 Hackathon Team

## 🔗 Links

- **Repository**: https://github.com/vidyasagar55001-dot/aidocumentreview
- **Code Review**: See [CODE_REVIEW_REPORT.md](./CODE_REVIEW_REPORT.md)
- **Setup Guide**: See [CODERABBIT_SETUP_GUIDE.md](./CODERABBIT_SETUP_GUIDE.md)
Testing CodeRabbit review
