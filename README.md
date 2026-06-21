# Smart City Complaint System (CivicPulse)

A full-stack smart-city complaint portal that helps **citizens report issues** and helps **officers/admins triage, deduplicate, and route** complaints using ML.

- **Frontend (React + Tailwind)**: Citizen, Officer, and Admin dashboards
- **Backend (FastAPI)**: REST APIs backed by **Supabase**
- **ML (optional but integrated)**: BiLSTM-based **department routing** and fraud scoring

---

## Repository Layout

- `backend/` – FastAPI backend (Supabase client, API routes)
- `frontend/` – React frontend UI
- `ml_model/` – ML model code and saved model artifacts
- `database/` – SQL schema/data and project docs (ER diagram, sample data, etc.)

---

## How the System Works (High Level)

1. **Citizen** submits a complaint (title + description + location).
2. Backend runs:
   - **AI department prediction** from `ml_model/predict.py`
   - **Fraud scoring** from `ml_model/fraud_detection.py`
   - **Duplicate detection** by comparing the new description against existing complaint descriptions (TF-IDF + cosine similarity)
3. Backend stores the complaint in the `complaints` table with fields like:
   - `predicted_department`
   - `fraud_score`
   - `severity_score`, `priority`
   - `is_duplicate`, `master_complaint_id`
   - `status` (initially `Pending`)
4. **Officer/Admin** dashboards display and allow updating `status`, `priority`, etc.

---

## Backend (FastAPI)

### Requirements
- Python 3.9+

### Install

```bash
cd backend
pip install -r requirements.txt
```

### Supabase configuration
Create `backend/.env`:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_service_role_key
```

The backend validates that both variables exist at startup.

### Run backend

```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

Backend base URL: **http://localhost:8000**

### API Routes

From `backend/app/main.py`, routers are mounted as:

- `POST /auth/register` – create user in `users`
- `POST /auth/login` – fetch user row(s) by email
- `POST /complaints/add` – submit complaint + AI prediction + fraud score + duplicate detection
- `GET /complaints/all` – list all complaints
- `GET /departments/` – list departments
- `GET /` – health/status check
- `PUT /complaints/{complaint_id}` – update complaint fields

### Complaint submission (`POST /complaints/add`)
Request body used by the frontend:

```json
{
  "user_id": "...",
  "title": "...",
  "description": "...",
  "latitude": 12.34,
  "longitude": 56.78
}
```

Server computes/stores:
- `predicted_department` (AI routing)
- `fraud_score`
- duplicate detection outputs: `is_duplicate`, `master_complaint_id`
- `severity_score` → `priority` (High/Medium/Low heuristic)
- `status` defaults to `Pending`

---

## Frontend (React)

### Requirements
- Node.js

### Install & Run

```bash
cd frontend
npm install
npm start
```

Frontend URL: **http://localhost:3000**

### API base URL
The frontend uses:

- `import.meta.env.VITE_API_URL` (fallback: `http://localhost:8000`)

Example `.env` in `frontend/`:

```env
VITE_API_URL=http://localhost:8000
```

---

## ML Model (`ml_model/`)

The ML code used during complaint submission is in:

- `ml_model/predict.py`
  - Loads `bilstm_model.h5`, `tokenizer.pkl`, `label_encoder.pkl`
  - Exposes `predict_department(title, description)`
- `ml_model/fraud_detection.py`
  - Exposes `detect_fraud(description)`

Saved artifacts are expected under `ml_model/models/`.

---

## Database (`database/`)

Included artifacts:
- `database/schema.sql` – schema definition
- `database/sample_data.sql` – sample inserts
- `database/er_diagram.png` – ER diagram
- `database/db_documentation.docx` – documentation

The backend uses Supabase tables (at minimum):
- `users`
- `complaints`
- `departments`

---

## Quick Start (Local)

1. Set up Supabase and create the required tables.
2. Configure backend env:
   - `backend/.env` with `SUPABASE_URL`, `SUPABASE_KEY`
3. Start backend:

```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

4. Start frontend:

```bash
cd frontend
npm install
npm start
```

---

## Important Implementation Notes

- Authentication is simplified: the frontend compares the typed password against the `password_hash` value returned from the backend (no JWT/session is implemented in the shown code).
- Duplicate detection is heuristic (TF-IDF + cosine similarity; threshold currently `0.80`).
- ML inference happens synchronously inside `POST /complaints/add`.

