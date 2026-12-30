
# Hospital Management System — Frontend

A React-based hospital management application providing dedicated interfaces for administrators, doctors and patients.

## Overview

This repository contains the frontend application for the Hospital Management System.

## Technology Stack

- React
- JavaScript
- Vite
- React Router
- Axios
- CSS

## Application Modules

- Administrator Dashboard
- Doctor Dashboard
- Patient Dashboard
- Authentication and Authorization
- Appointment Management
- Patient Management
- Medical Records
- Prescriptions

## Project Structure

```text
src/
├── assets/
├── components/
├── context/
├── hooks/
├── layouts/
├── pages/
├── services/
├── styles/
└── utils/

# NEXUS TECH backend (Flask)

REST API for the NEXUS TECH store: Flask, SQLAlchemy, Flask-Migrate, JWT auth, Marshmallow validation, Swagger UI.

## Run it locally

```bash
cd backend
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                  # then edit the secrets
export FLASK_APP=run.py                               # Windows: set FLASK_APP=run.py
flask db upgrade -d migrations                        # create the tables
flask seed                                            # categories, 17 products, admin, demo customers
python run.py                                         # http://localhost:5000
```

- **Swagger UI:** http://localhost:5000/api/docs  (raw spec: `/api/openapi.json`)
- Click **Authorize** in Swagger and paste an access token from `POST /api/auth/login` to try protected endpoints.
- Development seed accounts: `admin@nexustech.com` / `admin12345`, `ijas1@gmail.com` / `password123`
  (set `SEED_ADMIN_PASSWORD` and `SEED_CUSTOMER_PASSWORD` to choose your own; they are required in production).

## Tests

```bash
pytest -q
```
Tests use an in-memory SQLite database created fresh for every test; your development database is never touched.

## Database

- Development: SQLite by default. Production: set `DATABASE_URL` to PostgreSQL, e.g. `postgresql+psycopg2://user:pass@host:5432/nexus_tech`.
- After changing models: `flask db migrate -d migrations -m "describe change"` then `flask db upgrade -d migrations`.

## Response format

```json
{ "success": true,  "data": { ... }, "meta": { "page": 1, "per_page": 20, "total": 17, "pages": 1 } }
{ "success": false, "error": { "code": "validation_error", "message": "Validation failed", "details": { "price": "..." } } }
```

## Production checklist
Set strong `SECRET_KEY` / `JWT_SECRET_KEY` (the app refuses to start with the placeholders), use PostgreSQL,
set `CORS_ORIGINS` to your real frontend URL, serve behind HTTPS, run with `gunicorn run:app`,
and add email delivery for password resets (currently the token is only logged, or returned in dev/test).

## Live API check (Phase 4)

With the server running against a **development** database:

```bash
API_BASE=http://127.0.0.1:5000 python scripts/live_check.py
```
Runs 28 HTTP-level checks: Swagger/OpenAPI validity, CORS, a full customer journey, the admin authorization matrix,
real multipart image upload, error formats, and a concurrent "last unit in stock" purchase race.
