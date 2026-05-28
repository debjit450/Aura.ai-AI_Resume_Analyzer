# Aura.ai

![React](https://img.shields.io/badge/frontend-React%20%2B%20Vite-185FA5)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-0F6E56)
![Ollama](https://img.shields.io/badge/LLM-Ollama-534AB7)
![Status](https://img.shields.io/badge/status-personal%20project-BA7517)

Aura.ai is a local-first resume intelligence app that compares a resume against a target job description, scores ATS fit, explains the gaps, and generates a fact-preserving optimized resume draft when the uploaded resume contains enough evidence.

The project is built as a personal full-stack AI portfolio project: a FastAPI analysis engine, a React dashboard, local Ollama models, deterministic ATS scoring, RAG-style resume evidence retrieval, and PDF export for the generated resume.

## Demo Flow

1. Paste a full job description.
2. Upload a resume as PDF, DOCX, or TXT.
3. Watch the streamed analysis pipeline run step by step.
4. Review ATS score, matched terms, missing critical terms, recruiter feedback, and supporting evidence.
5. Generate and download an optimized PDF resume when the evidence gate allows it.

## Features

- Multi-signal ATS score with keyword, semantic, structure, impact, and critical requirement components.
- Industry-aware scoring for tech, finance, healthcare, sales, marketing, and default roles.
- Local Ollama-powered recruiter analysis with JSON normalization and safe fallbacks.
- RAG-style resume chunk retrieval using Ollama embeddings.
- Streaming progress endpoint for real-time frontend status updates.
- Resume parsing for PDF, DOCX, and TXT files.
- Optional spaCy enrichment for organizations, locations, email, phone, and skills.
- Fact-preserving resume generation with a policy gate to avoid invented claims.
- PDF export for the optimized resume.
- Local profile override support for personal portfolio demos without committing private data.

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, fetch streams |
| Backend | FastAPI, Uvicorn, Pydantic |
| NLP and scoring | scikit-learn, NumPy, spaCy, LangChain text splitters |
| Documents | pdfplumber, python-docx, fpdf2 |
| Local AI | Ollama chat and embedding models |

## Project Structure

```text
.
|-- backend/
|   |-- main.py                         # FastAPI app and streaming pipeline
|   |-- scorer.py                       # ATS and evidence scoring
|   |-- llm_analysis.py                 # Ollama RAG insight and resume draft logic
|   |-- parser.py                       # PDF/DOCX/TXT text extraction
|   |-- extractor.py                    # Optional deterministic + spaCy enrichment
|   |-- resume_pdf.py                   # PDF export renderer
|   |-- resume_profile_overrides.py     # Optional local profile override loader
|   |-- resume_profile_overrides.example.json
|   |-- requirements.txt
|   `-- .env.example
|-- frontend/
|   |-- src/
|   |   |-- App.jsx
|   |   |-- main.jsx
|   |   `-- index.css
|   |-- package.json
|   |-- vite.config.js
|   `-- .env.example
|-- .gitignore
`-- README.md
```

## Requirements

- Python 3.10+
- Node.js 20.19+ or 22.12+
- Ollama installed and running
- Ollama models:
  - Chat model: `alex-recruiter` by default
  - Embedding model: `nomic-embed-text`

Pull the embedding model:

```bash
ollama pull nomic-embed-text
```

If you do not have a custom `alex-recruiter` model, set `OLLAMA_MODEL` to any local chat model you have installed.

## Local Setup

Clone the repo and configure the backend:

```bash
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m spacy download en_core_web_sm
Copy-Item .env.example .env
```

Configure the frontend:

```bash
cd ..\frontend
npm install
Copy-Item .env.example .env.local
```

Start Ollama:

```bash
ollama serve
```

Run the backend:

```bash
cd backend
.\venv\Scripts\Activate.ps1
uvicorn main:app --reload --env-file .env --host 0.0.0.0 --port 8000
```

Run the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

Backend values live in `backend/.env`:

| Variable | Default | Description |
| --- | --- | --- |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server URL used by chat and embedding clients. |
| `OLLAMA_MODEL` | `alex-recruiter` | Local chat model used for recruiter-style feedback. |
| `CORS_ORIGINS` | `*` in code, example uses localhost | Comma-separated frontend origins allowed by FastAPI CORS. |

Frontend values live in `frontend/.env.local`:

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:8000` | Backend API base URL. |
| `VITE_REQUEST_TIMEOUT` | `1800000` | Analysis timeout in milliseconds. |

## API Reference

### Health Check

```http
GET /api/health
```

Example response:

```json
{
  "status": "healthy",
  "version": "4.0",
  "service": "Aura AI Resume Analysis Engine"
}
```

### Analyze Resume

```http
POST /api/optimize
Content-Type: multipart/form-data
```

Form fields:

| Field | Required | Description |
| --- | --- | --- |
| `job_description` | Yes | Full target job description. |
| `file` | Yes | Resume file. Supports PDF, DOCX, and TXT up to 5 MB. |

### Streamed Analyze Resume

```http
POST /api/optimize/stream
Content-Type: multipart/form-data
```

Returns newline-delimited JSON events:

- `steps`: ordered processing steps
- `progress`: active/done/warning/error status per step
- `result`: final analysis payload
- `error`: structured failure message

### Export Optimized Resume PDF

```http
POST /api/resume/pdf
Content-Type: application/json
```

Request body:

```json
{
  "optimized_resume": {
    "draft": "Generated resume text",
    "structured_resume": {}
  }
}
```

## Response Shape

The analysis endpoints return a large report. The fields used by the UI are:

```json
{
  "score": 72,
  "score_breakdown": [],
  "ats_signals": {
    "matched_terms": [],
    "missing_terms": [],
    "critical_missing_terms": [],
    "exact_evidence": [],
    "retrieved_evidence": [],
    "parseability_risks": [],
    "impact_examples": []
  },
  "ai_insight": {
    "summary": "Recruiter-style summary",
    "missing_skills": [],
    "suggestions": [],
    "breakdown": [],
    "resume_signals": [],
    "rewrite_strategy": []
  },
  "recruiter_verdict": "Proceed / maybe / reject style verdict",
  "weighted_score": 74,
  "confidence_score": 88,
  "seniority_inference": "Mid-level",
  "generation_policy": {
    "can_generate": true,
    "reason": "Resume rewrite is allowed because enough role-relevant evidence exists."
  },
  "optimized_resume": {
    "can_generate": true,
    "draft": "Fact-preserving resume draft",
    "download_pdf_filename": "optimized_resume_tech_advanced.pdf"
  },
  "processing_trace": []
}
```

## Production Notes

This app is designed for private/local analysis. For a real deployment, apply these controls before exposing it publicly:

- Set `CORS_ORIGINS` to the deployed frontend origin instead of `*`.
- Put FastAPI behind a reverse proxy with HTTPS termination.
- Run Uvicorn with a process manager such as Gunicorn/Uvicorn workers on Linux, or a managed container platform.
- Keep Ollama on a private network. Do not expose the Ollama port directly to the internet.
- Add authentication before accepting resumes from real users.
- Add rate limiting and upload throttling at the proxy/API layer.
- Store no uploaded resumes unless a user explicitly opts in. Current processing uses temporary files.
- Send application logs to a managed log sink instead of committing log files.
- Monitor latency and memory usage; embedding every resume chunk can be expensive.
- Pin Python dependencies with a lock workflow before deploying to a regulated environment.

## Deployment Checklist

- [ ] Build frontend with `npm run build`.
- [ ] Serve `frontend/dist` from a static host or reverse proxy.
- [ ] Set `VITE_API_URL` to the production API URL.
- [ ] Set backend `CORS_ORIGINS` to the production frontend URL.
- [ ] Pull required Ollama models on the server.
- [ ] Confirm `/api/health` returns healthy.
- [ ] Run a test PDF, DOCX, and TXT upload.
- [ ] Confirm PDF export works for generated resumes.
- [ ] Verify logs do not include resume contents or secrets.

## Local Profile Overrides

`backend/resume_profile_overrides.py` can load `backend/resume_profile_overrides.json` for personal demos. That JSON file is intentionally ignored because it can contain private contact details.

To use it:

```bash
cd backend
Copy-Item resume_profile_overrides.example.json resume_profile_overrides.json
```

Then replace the sample values with your own local-only profile data.

## Development Commands

Frontend:

```bash
cd frontend
npm run dev
npm run build
npm run preview
```

Backend:

```bash
cd backend
uvicorn main:app --reload --env-file .env
python -m py_compile main.py scorer.py llm_analysis.py parser.py extractor.py resume_pdf.py resume_profile_overrides.py
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Connection failed. Is the server running?` | Start FastAPI on port `8000` and confirm `VITE_API_URL`. |
| Ollama model errors | Run `ollama serve`, pull the configured model, and check `OLLAMA_HOST`. |
| Embedding warnings | Pull `nomic-embed-text`; deterministic scoring still works without embeddings. |
| spaCy model warning | Run `python -m spacy download en_core_web_sm`; enrichment degrades gracefully without it. |
| CORS errors | Add your frontend URL to `CORS_ORIGINS`. |
| PDF export fails | Confirm `fpdf2` is installed from `backend/requirements.txt`. |

## Privacy

Aura.ai is local-first: uploaded resumes are written to a temporary directory for parsing and removed after the request finishes. The LLM calls go to the configured Ollama server. If that server is remote, resume text and job descriptions will be sent there.

## Roadmap

- Add automated backend tests for scoring and parser edge cases.
- Add request authentication and per-user quotas.
- Add Docker packaging for repeatable deployment.
- Add saved comparison reports with explicit user consent.
- Add CI for frontend build and backend syntax checks.
