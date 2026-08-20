# ResumeX

**AI-Powered Resume Tooling Platform**

ResumeX is an intelligent career document optimization platform that leverages AI to parse, critique, and restructure resumes against target job descriptions.

---

## 🚀 Features (Roadmap)
- **ATS Parsing Simulator**: Extracts resume content exactly as Applicant Tracking Systems do.
- **Skill Gap Analysis**: Cross-references parsed skills with job description requirements.
- **AI Bullet Generation**: Suggests stronger, metric-driven bullet points using the STAR method.

## ⚙️ Setup Instructions

### Environment Setup
Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

### Backend (Python/FastAPI)
```bash
cd backend
pip install -r requirements.txt
```

### Frontend (React/Vite)
```bash
cd frontend
npm install
npm run dev
```

## 🛡️ Security
- Environment files must not be committed to Git.
- Parsing endpoints use secure, sandboxed environments to prevent arbitrary code execution from malicious PDFs.

## Limitations
- Currently in early development structure.
- PDF parsing relies on standard text extraction which may fail on heavily image-based resumes.
