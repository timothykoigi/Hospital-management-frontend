# NEXUS TECH

Electronics store. React + Tailwind frontend (`frontend/`), Flask + PostgreSQL/SQLite API (`backend/`), connected over REST with JWT login.

## Run everything locally (two terminals)

**1. API**
```bash
cd backend
python -m venv venv && source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                   # edit the secrets
export FLASK_APP=run.py                                # Windows: set FLASK_APP=run.py
flask db upgrade -d migrations
flask seed                                             # 17 products, admin + demo customers
python run.py                                          # http://localhost:5000  (Swagger: /api/docs)
```

**2. Website**
```bash
cd frontend
npm install
cp .env.example .env                                   # VITE_API_BASE_URL=http://localhost:5000/api
npm run dev                                            # http://localhost:5173
```

Development logins created by `flask seed`: admin `admin@nexustech.com` / `admin12345`, customer `ijas1@gmail.com` / `password123`.
(Set `SEED_ADMIN_PASSWORD` / `SEED_CUSTOMER_PASSWORD` in `backend/.env` to choose your own.)

## Tests

| What | Command | Needs |
|---|---|---|
| API (83 tests) | `cd backend && pytest -q` | nothing (in-memory database) |
| Website components (39 tests, API mocked) | `cd frontend && npm test` | nothing |
| Website + real API end to end (18 tests) | `PYTHON=/path/to/backend/venv/bin/python ./scripts/run_integration.sh` | backend dependencies installed |
| Live HTTP check of a running API | `RATELIMIT_ENABLED=false` on the dev server, then `python backend/scripts/live_check.py` | a running dev server (it creates ~15 test accounts, which the login limiter would otherwise block) |
| API tests on PostgreSQL | `TEST_DATABASE_URL=postgresql+psycopg2://user:pass@host/emptydb pytest -q` (in `backend/`) | an empty PostgreSQL database |
| Everything on PostgreSQL, no install needed | `pip install pgserver`, then `python scripts/with_embedded_postgres.py mydb bash -c 'TEST_DATABASE_URL="$PG_URL" pytest -q'` | a throw-away embedded PostgreSQL (development only) |
| Code style (frontend) | `cd frontend && npm run lint` | nothing |

The integration script starts its own Flask server on a temporary database, runs the real React screens against it, then cleans up.

## How the pieces fit
- Guests can browse, and keep a cart and wishlist in their browser. Logging in merges them into the account.
- Logged-in customers use the server cart and wishlist. Checkout totals are always calculated by the API.
- `/admin` is for administrators only; the API enforces this on every request, the website just hides the screens.
- Login, registration and password reset are rate limited per IP address (see `backend/.env.example`).
- `flask seed` also attaches product photos from `backend/seed_images/` to the products.

See `REVIEW.md` for the final review: what was verified, what was fixed, and the known limitations.
