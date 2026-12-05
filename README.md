# Resumify AI — Smart Recruitment Platform

Resumify is a full-stack, AI-powered recruitment platform designed to bridge the gap between candidates and recruiters. It uses NLP and Machine Learning to parse resumes, analyze skill gaps, and rank candidates against job descriptions automatically.

## 🚀 Features

### For Candidates
- **Resume Parsing & Analysis:** Upload a PDF/DOCX resume to instantly get an AI breakdown of your skills, weaknesses, and predicted roles.
- **ATS Compatibility Check:** See how well your resume scores against Applicant Tracking Systems.
- **Skill Gap Analysis:** Compare your current skills against your desired career path.
- **Career Trajectory:** Visualize the steps needed to reach senior roles.
- **Smart Job Matching:** Automatically get matched and scored against real jobs posted by recruiters.

### For Recruiters
- **AI Job Description Parser:** Paste a job description and let AI extract the core requirements and skills.
- **Automated Candidate Ranking:** Instantly rank all applicants for a specific job based on a deep semantic match with the JD.
- **Candidate Match Profiles:** View detailed breakdowns of why a candidate matches, their missing skills, and auto-generated interview questions.
- **Blind Mode:** Toggle names off during ranking to reduce unconscious bias.
- **Analytics Dashboard:** Visualize the hiring funnel and most demanded skills across all applicants.

### For Admins
- **User Management:** Activate, suspend, or delete users (both candidates and recruiters).
- **Job Moderation:** Approve, reject, or close job postings to maintain platform quality.
- **Audit Logging:** Every administrative action is automatically logged with timestamps and details.

---

## 🛠️ Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS v4, React Router, Radix UI, Motion, Recharts
- **Backend:** Node.js, Express, PostgreSQL (`pg`), Multer
- **AI Engine:** Python, FastAPI, Uvicorn, Sentence-Transformers (`all-MiniLM-L6-v2`), PyTorch, Scikit-Learn, NLTK, PyPDF2, python-docx
- **Authentication & Security:** JWT, bcryptjs, Role-Based Access Control (RBAC)

---

## 🏗️ Architecture & API Overview

```text
React (Vite) Frontend (:5173)
  │  /api/auth · /api/candidate · /api/recruiter · /api/admin
  ▼
Node.js / Express Backend (:5000) ──► PostgreSQL (resumify)
  │  /api/ai/*
  ▼
Python FastAPI AI Service (:8000) ──► Sentence-Transformers (all-MiniLM-L6-v2) + Scikit-Learn Classifier
```

Key AI service endpoints (`/api/ai/*`):
- **Candidate:** `POST /parse-resume` (PDF/DOCX), `POST /analyze-resume`, `POST /skill-gap`, `POST /ats-check`, `POST /career-path`
- **Recruiter:** `POST /parse-jd`, `POST /rank-candidates`, `POST /candidate-match`, `POST /interview-questions`
- **Health:** `GET /health`

---

## 📦 Project Structure

```text
├── ai-resume-analyzer/   # Python FastAPI AI service (embeddings, classifier, PDF/DOCX parsing) & cached models
├── backend/              # Node.js/Express REST API, JWT/RBAC middleware & PostgreSQL migrations
├── frontend/             # React (Vite + TypeScript) client for Candidate, Recruiter & Admin portals
└── README.md
```

---

## ⚙️ Local Setup Instructions

### 1. Database Setup (PostgreSQL)
Ensure you have PostgreSQL installed and running. Create a database named `resumify`.
Default credentials used in `.env`: user `postgres`, password `postgres`.

### 2. AI Engine Setup (Terminal 1)
```bash
cd ai-resume-analyzer
python -m venv .venv
# Activate venv:
# Windows: .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate

pip install -r requirements.txt
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```
*Runs on `http://localhost:8000` (downloads `all-MiniLM-L6-v2` on first run if not cached; pre-trained classifier artifacts are included in `ai-resume-analyzer/model_cache/`).*

### 3. Backend Setup (Terminal 2)
```bash
cd backend
npm install
```
Create a `backend/.env` file (alternatively, set `DATABASE_URL` for hosted PostgreSQL):
```dotenv
PORT=5000
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=resumify
JWT_SECRET=supersecret123
AI_SERVICE_URL=http://localhost:8000
```
Then run database migrations (creates all tables and seeds the default Admin account) and start the server:
```bash
npm run db:migrate
npm run dev
```
*Runs on `http://localhost:5000`*

### 4. Frontend Setup (Terminal 3)
```bash
cd frontend
npm install
npm run dev
```
*Runs on `http://localhost:5173`*

---

## 🔑 Default Credentials

After running `npm run db:migrate` in the backend, the following admin account is automatically created:
- **Email:** `admin@resumify.com`
- **Password:** `admin123`
- **Login URL:** `http://localhost:5173/admin/login`

To create Candidate or Recruiter accounts, simply use the Sign Up pages on the platform.
