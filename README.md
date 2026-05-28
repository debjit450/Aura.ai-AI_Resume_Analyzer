# Aura.ai - AI Resume Analyzer

![React](https://img.shields.io/badge/frontend-React%20%2B%20Vite-185FA5)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-0F6E56)
![Ollama](https://img.shields.io/badge/AI-Ollama-534AB7)
![Local First](https://img.shields.io/badge/privacy-local--first-1D9E75)

**Aura.ai analyzes a resume against a job description, identifies missing requirements, and generates a tailored resume draft without inventing experience.**

Built with a React dashboard, FastAPI analysis engine, local Ollama models, deterministic ATS scoring, evidence retrieval, streamed processing updates, and PDF resume export.

## What It Does

Aura.ai turns a resume and a target job description into a structured compatibility report:

* ATS fit score with a detailed breakdown.
* Matched keywords and missing job requirements.
* Recruiter-style feedback grounded in the uploaded resume.
* Retrieved resume evidence supporting the analysis.
* A tailored resume draft generated only when sufficient evidence exists.
* Downloadable PDF export of the optimized resume.

The system is designed around a simple rule: **improve presentation without fabricating qualifications, achievements, or experience.**

## Demo Flow

1. Paste a target job description.
2. Upload a resume in PDF, DOCX, or TXT format.
3. Watch each analysis stage run in real time.
4. Review ATS score, matched terms, missing requirements, evidence, and recruiter feedback.
5. Generate and download an optimized resume PDF when the evidence gate allows it.

## Core Features

### Resume-to-Job Matching

* Multi-signal ATS scoring across keywords, semantics, structure, measurable impact, and critical requirements.
* Industry-aware evaluation profiles for technology, finance, healthcare, sales, marketing, and general roles.
* Clear visibility into matched terms, missing terms, and critical gaps.

### Evidence-Grounded AI Analysis

* Local Ollama-powered recruiter analysis.
* RAG-style retrieval over resume chunks using embeddings.
* Evidence-backed suggestions grounded in the uploaded resume.
* Structured JSON normalization with safe fallback behavior.

### Safe Resume Optimization

* Generation policy gate that blocks unsupported resume rewrites.
* Fact-preserving optimized drafts based only on available evidence.
* PDF export for approved generated resumes.

### Real-Time Processing Experience

* Streamed analysis pipeline with visible step-by-step progress.
* Resume parsing for PDF, DOCX, and TXT uploads.
* Optional spaCy enrichment for organizations, locations, contact details, and skills.

### Local-First Processing

* Resume files are processed through temporary storage and removed after the request finishes.
* AI inference runs through the configured Ollama server.
* No external LLM API is required for local operation.

## Tech Stack

| Layer               | Technologies                                                    |
| ------------------- | --------------------------------------------------------------- |
| Frontend            | React 18, Vite, Tailwind CSS, Fetch Streams                     |
| Backend             | FastAPI, Uvicorn, Pydantic                                      |
| AI and Retrieval    | Ollama chat models, Ollama embeddings, LangChain text splitters |
| Scoring and NLP     | scikit-learn, NumPy, spaCy                                      |
| Document Processing | pdfplumber, python-docx, fpdf2                                  |

## Architecture

```text
Job Description + Resume Upload
              |
              v
      Resume Parser Layer
      PDF / DOCX / TXT
              |
              v
     Structured Signal Extraction
     Skills / impact / metadata
              |
              v
   ATS Scoring + Requirement Matching
              |
              v
     Resume Evidence Retrieval
       Ollama Embeddings / RAG
              |
              v
     Recruiter-Style AI Analysis
              |
              v
       Generation Policy Gate
        sufficient evidence?
          /            \
        no              yes
        |                |
  Analysis only     Optimized Draft
                         |
                         v
                    PDF Export
```

## Project Structure

```text
.
|-- backend/
|   |-- main.py                         # FastAPI app and streaming pipeline
|   |-- scorer.py                       # ATS and evidence scoring
|   |-- llm_analysis.py                 # Ollama analysis, retrieval, and draft generation
|   |-- parser.py                       # PDF/DOCX/TXT text extraction
|   |-- extractor.py                    # Deterministic and optional spaCy enrichment
|   |-- resume_pdf.py                   # PDF export renderer
|   |-- resume_profile_overrides.py     # Optional local profile configuration loader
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

* Python 3.10+
* Node.js 20.19+ or 22.12+
* Ollama installed and running
* Required Ollama models:

  * Chat model: `alex-recruiter` by default
  * Embedding model: `nomic-embed-text`

Pull the embedding model:

```bash
ollama pull nomic-embed-text
```

When `alex-recruiter` is not available locally, set `OLLAMA_MODEL` to another installed Ollama chat model.

## Local Setup

### 1. Configure the Backend

```bash
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m spacy download en_core_web_sm
Copy-Item .env.example .env
```

### 2. Configure the Frontend

```bash
cd ..\frontend
npm install
Copy-Item .env.example .env.local
```

### 3. Start Ollama

```bash
ollama serve
```

### 4. Run the Backend

```bash
cd backend
.\venv\Scripts\Activate.ps1
uvicorn main:app --reload --env-file .env --host 0.0.0.0 --port 8000
```

### 5. Run the Frontend

In another terminal:

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

### Backend

Backend configuration lives in `backend/.env`.

| Variable       | Default                             | Description                                               |
| -------------- | ----------------------------------- | --------------------------------------------------------- |
| `OLLAMA_HOST`  | `http://localhost:11434`            | Ollama server URL used by chat and embedding clients.     |
| `OLLAMA_MODEL` | `alex-recruiter`                    | Local chat model used for recruiter-style analysis.       |
| `CORS_ORIGINS` | `*` in code; example uses localhost | Comma-separated frontend origins allowed by FastAPI CORS. |

### Frontend

Frontend configuration lives in `frontend/.env.local`.

| Variable               | Default                 | Description                       |
| ---------------------- | ----------------------- | --------------------------------- |
| `VITE_API_URL`         | `http://localhost:8000` | Backend API base URL.             |
| `VITE_REQUEST_TIMEOUT` | `1800000`               | Analysis timeout in milliseconds. |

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

| Field             | Required | Description                                          |
| ----------------- | -------- | ---------------------------------------------------- |
| `job_description` | Yes      | Full target job description.                         |
| `file`            | Yes      | Resume file in PDF, DOCX, or TXT format, up to 5 MB. |

### Streamed Resume Analysis

```http
POST /api/optimize/stream
Content-Type: multipart/form-data
```

Returns newline-delimited JSON events during processing:

| Event      | Description                                                 |
| ---------- | ----------------------------------------------------------- |
| `steps`    | Ordered analysis pipeline stages.                           |
| `progress` | Active, completed, warning, or error status for each stage. |
| `result`   | Final structured analysis payload.                          |
| `error`    | Structured failure message when processing cannot complete. |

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

The analysis endpoints return a structured report consumed by the frontend:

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

## Resume Generation Safety

Aura.ai does not treat resume rewriting as free-form content generation.

Before generating an optimized draft, the system evaluates whether the uploaded resume contains enough evidence to support the target role. When evidence is insufficient, the app returns analysis and recommendations without producing unsupported claims.

This prevents generated resumes from introducing:

* Skills not found in the source resume.
* Unverified experience or responsibilities.
* Invented achievements or metrics.
* Unsupported seniority or domain exposure.

## Privacy

Aura.ai is designed for local-first resume analysis.

* Uploaded resumes are written to a temporary directory for parsing and removed after the request finishes.
* LLM and embedding requests are sent to the configured Ollama server.
* With a local Ollama instance, resume analysis stays within the local environment.
* When Ollama is configured on a remote server, resume text and job descriptions are transmitted to that server.

## Production Considerations

Before exposing Aura.ai to external users:

* Set `CORS_ORIGINS` to the deployed frontend origin instead of `*`.
* Serve FastAPI behind a reverse proxy with HTTPS termination.
* Use a production process manager or managed container platform.
* Keep Ollama on a private network and never expose its port publicly.
* Add authentication before accepting resume uploads.
* Add rate limiting and upload throttling at the proxy or API layer.
* Store uploaded documents only with explicit user consent.
* Ensure logs never record resume contents, credentials, or secrets.
* Monitor latency and memory use, especially during embedding generation.
* Pin Python dependencies through a lock-based dependency workflow.

## Deployment Checklist

* [ ] Build the frontend with `npm run build`.
* [ ] Serve `frontend/dist` through a static host or reverse proxy.
* [ ] Configure `VITE_API_URL` with the production backend URL.
* [ ] Configure backend `CORS_ORIGINS` with the deployed frontend origin.
* [ ] Pull the required Ollama models on the server.
* [ ] Confirm `/api/health` returns a healthy response.
* [ ] Run PDF, DOCX, and TXT upload tests.
* [ ] Confirm optimized resume PDF export works.
* [ ] Verify application logs do not contain resume text or secrets.
* [ ] Add authentication and request limits before public access.

## Local Configuration Overrides

`backend/resume_profile_overrides.py` can load `backend/resume_profile_overrides.json` for local configuration values. The JSON file is ignored by Git because it may contain private contact information.

To enable local overrides:

```bash
cd backend
Copy-Item resume_profile_overrides.example.json resume_profile_overrides.json
```

Replace the sample values with the required local data before running the application.

## Development Commands

### Frontend

```bash
cd frontend
npm run dev
npm run build
npm run preview
```

### Backend

```bash
cd backend
uvicorn main:app --reload --env-file .env
python -m py_compile main.py scorer.py llm_analysis.py parser.py extractor.py resume_pdf.py resume_profile_overrides.py
```

## Troubleshooting

| Problem                                     | Resolution                                                                                |
| ------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Connection failed. Is the server running?` | Start FastAPI on port `8000` and confirm `VITE_API_URL`.                                  |
| Ollama model errors                         | Run `ollama serve`, pull the configured model, and verify `OLLAMA_HOST`.                  |
| Embedding warnings                          | Pull `nomic-embed-text`; deterministic scoring continues to work without embeddings.      |
| spaCy model warning                         | Run `python -m spacy download en_core_web_sm`; enrichment degrades gracefully without it. |
| CORS errors                                 | Add the frontend URL to `CORS_ORIGINS`.                                                   |
| PDF export fails                            | Confirm `fpdf2` is installed from `backend/requirements.txt`.                             |

## Roadmap

* Add automated backend tests for scoring and parser edge cases.
* Add authentication and per-user quotas.
* Add Docker packaging for repeatable deployment.
* Add saved comparison reports with explicit user consent.
* Add CI for frontend build and backend syntax validation.
