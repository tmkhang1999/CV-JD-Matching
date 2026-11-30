# CV-JD Matching

**CV-JD Matching helps HR shortlist candidates. It ranks CVs against a job description and explains the top ones.**

Built by [Khang Tran](https://tmkhang1999.github.io). [Portfolio](https://tmkhang1999.github.io) &middot; [Projects page](https://tmkhang1999.github.io/projects.html)

<img src="assets/Matchings.png" width="100%" alt="The matching screen: CVs ranked against one job description, with scores."/>

**Figure 1.** The matching screen. One job description is ranked against the uploaded CVs.

## Overview

HR teams read many CVs for each job, and the first pass is slow. This tool reads PDF and Word files and turns each CV or job description into structured fields (skills, languages, years of experience, education). It then scores every CV against the job from two sides. Semantic similarity compares the meaning of the texts, and rule checks test the exact requirements, such as a required language level. Recruiters can change the weights and filter by experience, skills or location. An optional language-model step reranks the top candidates and explains each choice in words.

## What it does

1. **Reads documents.** It extracts text from PDF and Word files and builds structured data with GPT-4o-mini.
2. **Scores with two signals.** It combines embedding similarity (text-embedding-3-small, stored in PostgreSQL with pgvector) with rule checks for languages, required skills, years of experience and education.
3. **Lets recruiters tune the ranking.** Weights are adjustable, and results can be filtered by experience, skills and location.
4. **Explains the top results.** An optional reranking step asks the language model to compare the top candidates and give reasons.

## Screenshots

| Upload | CVs |
| --- | --- |
| ![Upload Files](assets/Upload.png) | ![Uploaded CVs](assets/CVs.png) |

| Matching | Candidate Profile |
| --- | --- |
| ![CV-JD Matching](assets/Matchings.png) | ![Candidate Profile](assets/Profile.png) |

## Working flow

<img src="assets/cvjd-flow.svg" width="100%" alt="Animated flow: CVs and a job post, an LLM extracts fields, embeddings in a meaning space (pgvector), keyword and meaning search, rule checks on skills, languages and experience, a weighted score, an optional LLM rerank with a reason, and a top 10 list."/>

**Figure 2.** How a job description is matched to CVs, step by step.

1. **Upload.** Users upload CVs and job descriptions in the web interface or through the API.
2. **Extraction.** GPT-4o-mini fills a fixed set of fields from each document.
3. **Normalization.** The fields are cleaned and put in one standard form.
4. **Embeddings.** Each document gets embeddings for its overall text, its technical skills and its languages.
5. **Matching.** CVs and job descriptions are scored with the weights and the rule checks.
6. **Reranking (optional).** The language model refines the top results and explains them.

## Quick start

### Prerequisites
- Python 3.11+
- PostgreSQL 15+ with pgvector extension
- OpenAI API key

### 1. Environment Setup
```bash
cd backend
pip install -r requirements.txt
export OPENAI_API_KEY="your-openai-api-key"
export POSTGRES_PASSWORD="your-postgres-password"
export POSTGRES_USER="postgres"
export POSTGRES_HOST="localhost"
export POSTGRES_PORT="5432"
export POSTGRES_DB="cv_jd_matcher"
```

### 2. Database Setup
```bash
# Start PostgreSQL with Docker
docker run -d \
  --name postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=your-password \
  -e POSTGRES_DB=cv_jd_matcher \
  -p 5432:5432 \
  pgvector/pgvector:pg16

# Initialize database tables
python scripts/create_tables.py
```

### 3. Start API Server
```bash
cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8080
```

### 4. Launch Frontend
```bash
cd frontend
python -m http.server 4173
# open http://localhost:4173
```

### 5. Docker Deployment
```bash
docker-compose up --build
```

## API Overview

### Document Management
- `POST /api/v1/cv/` - Upload CV
- `GET /api/v1/cv/` - List all CVs
- `GET /api/v1/cv/{id}` - Get CV details
- `GET /api/v1/cv/{id}/file` - Download original CV file
- `POST /api/v1/jd/` - Upload JD
- `GET /api/v1/jd/` - List all JDs
- `GET /api/v1/jd/{id}` - Get JD details
- `GET /api/v1/jd/{id}/file` - Download original JD file

### Matching & Search
- `POST /api/v1/match/cv/{id}/jds` - Find JDs for CV
- `POST /api/v1/match/jd/{id}/cvs` - Find CVs for JD
- `POST /api/v1/match/cv/{id}/jds/rerank` - LLM reranking of JD matches
- `POST /api/v1/match/jd/{id}/cvs/rerank` - LLM reranking of CV matches

## Tech stack

- **Backend**: FastAPI, SQLAlchemy, PostgreSQL with pgvector, Pydantic
- **AI models**: OpenAI GPT-4o-mini, text-embedding-3-small
- **Frontend**: React (static single-file page)
- **Deployment**: Docker and Docker Compose

## Project layout

- `backend/`: FastAPI service
- `frontend/`: static React UI
- `docker-compose.yml`: runs the whole stack
