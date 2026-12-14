# Lead Magnet | AI-Powered E-Commerce Customer Intelligence & Lead-Scoring Platform

**An AI-powered Customer Intelligence, Behavioral Lead-Scoring, and Marketing Automation platform for e-commerce.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Flask](https://img.shields.io/badge/Flask-3.1-black)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Vite](https://img.shields.io/badge/Vite-6-646CFF)
![MongoDB](https://img.shields.io/badge/MongoDB-Community%20%7C%20Atlas-47A248)
![XGBoost](https://img.shields.io/badge/XGBoost-3.4-orange)
![Tests](https://img.shields.io/badge/Pytest-746%20passing-brightgreen)

---

## Project Overview

E-commerce storefronts routinely lose high-intent shoppers who browse products, build carts, and leave without purchasing—while store teams lack visibility into which visitors are ready to convert.

**Lead Magnet** addresses this by pairing a full-featured clothing storefront with real-time behavioral telemetry, an XGBoost purchase-intent scoring engine, a customer intelligence admin dashboard, and an automated multi-channel communication pipeline.

Who benefits:
- **E-commerce & growth teams** looking to identify high-intent shoppers (`Hot` / `Warm` / `Cold`), understand conversion funnels, and trigger timely cart-recovery or price-drop outreach.
- **Developers & ML engineers** studying an end-to-end integration of React storefronts, Flask/Socket.IO event streaming, MongoDB feature stores, and serialized ML inference with explainability.

---

## Features

### Storefront (`frontend/user`)
- **120,466-Product Clothing Catalog:** Paginated browsing and filtering by category, gender, brand, and keyword search (`myntra_products` dataset).
- **Customer Authentication & Identity Resolution:** Bcrypt-hashed signup/login with HS256 JWT tokens, plus automatic backfill of prior anonymous `visitor_id` sessions and events upon authentication.
- **Persistent Cart, Wishlist & Checkout:** MongoDB-backed cart quantity management, wishlist toggling, and order placement (Cash on Delivery for local demo) with order history and profile management.
- **Personalized Recommendations:** Post-purchase and Netflix-style product recommendations (`recommendation_service.py`).
- **Behavioral Telemetry & Theme Support:** Automatic session lifecycle tracking (`start`, `event`, `heartbeat`, `end`) and light/dark glassmorphism themes.

### ML Scoring & Intelligence (`backend` + `model`)
- **23-Feature Behavioral Vector:** Aggregates sessions, dwell time, product views, cart/wishlist state, checkout attempts, order spend, and derived ratios in `customer_features`.
- **Real-Time XGBoost Lead Scoring:** Scores conversion probability (`0.0`–`1.0`) and normalized lead score (`0`–`100`), classifying customers into `Cold` (`< 0.35`), `Warm` (`0.35–0.70`), and `Hot` (`>= 0.70`).
- **Heuristic Feature Explainability & Score History:** Deterministic positive/negative feature contribution breakdown (`model_explainability_service.py`) and timestamped `lead_score_history`.

### Marketing Automation & Communications
- **Event & Opportunity Triggers:** Handles registration welcomes, cart abandonment recovery, wishlist reminders, price-drop alerts, and order confirmations.
- **Anti-Spam & Consent Safeguards:** Enforces idempotency keys (`marketing_automation_events`), configurable cooldown windows (default `72h` marketing / `24h` opportunity), and WhatsApp opt-in consent checks.
- **Pluggable Providers:** Safe `DryRunCommunicationProvider` (default, zero external calls) alongside `GmailSMTPProvider`, `BrevoEmailProvider`, `ResendEmailProvider`, `WhatsAppBusinessProvider` (Meta Cloud API + webhook verification), and `MultiChannelProvider`.

### Admin Intelligence Portal (`frontend/admin`)
- **Executive KPIs & Customer Directory:** Searchable, filterable, sortable directory of scored leads with demographic breakdowns.
- **360° Customer Detail Drawer:** Displays customer profile, ML score & explainability, score history timeline, active cart/wishlist, and communication logs.
- **Deep Analytics & Real-Time Feeds:** Funnel Analytics, RFM Segmentation, Revenue Attribution, What-If Lead Score Simulator, and live Socket.IO activity/notification feeds.
- **Local Runtime Safety:** `local_test_launcher.py` and `run_tests.py` enforce loopback MongoDB (`leadmagnet_test`) and `dry_run` communications to prevent accidental writes to production databases or live dispatches.

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **User Frontend** | React 18, Vite 6, React Router DOM 6, Recharts 3, Lucide React, Motion, Canvas Confetti |
| **Admin Frontend** | React 18, Vite 6, React Router DOM 7, Recharts 2, Socket.IO Client 4, Lucide React, Canvas Confetti |
| **Backend** | Python 3.10+, Flask 3.1, Flask-SocketIO 5.6, Flask-Cors 6.0, Eventlet 0.40, Gunicorn 23.0 |
| **Machine Learning** | XGBoost 3.4, Scikit-Learn 1.9, Pandas 3.0, NumPy 2.5, Joblib |
| **Database** | MongoDB (MongoDB Community locally; MongoDB Atlas in production) via PyMongo 4.18 & `certifi` |
| **Authentication & Security** | PyJWT 2.10 (HS256), `bcrypt` 5.0, HMAC-SHA256 webhook verification |
| **APIs & Integrations** | Brevo HTTP API, Resend HTTP API, Gmail SMTP (TLS), Meta WhatsApp Cloud API (`v18.0`+) |
| **Testing & Deployment** | Pytest 9.1, Render (`render.yaml`, `Procfile`), Vercel (`vercel.json`) |

---

## Project Architecture

Lead Magnet uses a decoupled three-tier architecture: two React/Vite SPAs communicate over HTTP REST and WebSockets (`Flask-SocketIO`) with a single Flask API server, which orchestrates MongoDB persistence, XGBoost inference, and marketing dispatch.

```mermaid
graph TB
    UP["User Portal (React + Vite, :3001)"]
    AP["Admin Portal (React + Vite, :3000)"]

    subgraph Backend["Flask + Socket.IO Backend (:5000)"]
        API["REST API & JWT Auth (app.py)"]
        SIO["Flask-SocketIO Real-Time Relay"]
        BES["Behavior Event & Identity Services"]
        CFS["23-Feature Store (customer_feature_service.py)"]
        ML["XGBoost + StandardScaler (ecommerce_model_adapter.py)"]
        MAS["Marketing Automation & Opportunity Engine"]
        AIS["Admin Intelligence, RFM, Funnel, What-If"]
        CP["Communication Provider (dry_run | brevo | resend | gmail_smtp | whatsapp_business)"]
    end

    subgraph DB["MongoDB (leadmagnet / leadmagnet_test)"]
        CORE["user_profiles, sessions, events, cart, wishlist, orders"]
        PROD["myntra_products (120,466 docs)"]
        STATE["customer_features, customer_lead_state, lead_score_history"]
        MKTG["marketing_automation_events, marketing_communications, admin_notifications, campaigns"]
    end

    EXT["External Channels (Brevo / Resend / Gmail SMTP / Meta WhatsApp API)"]

    UP -- "HTTP REST" --> API
    AP -- "HTTP REST + Socket.IO" --> API
    API --> SIO
    API --> BES --> CFS --> ML
    API --> AIS
    MAS --> CP --> EXT
    API --- CORE
    API --- PROD
    API --- STATE
    API --- MKTG
    SIO --> AP
```

- **Frontend ↔ Backend:** Both SPAs read `VITE_API_BASE_URL` (defaulting to `http://127.0.0.1:5000` locally) and attach `Authorization: Bearer <token>` on protected routes. The Admin Portal subscribes to Socket.IO events (`customer_activity`, `cart_update`, `wishlist_update`, `order_placed`, `lead_update`, `admin_notification`) with a 10-second polling fallback.
- **Backend ↔ Database:** `app.py` connects via `PyMongo` using `MONGO_URI` and `MONGO_DB_NAME`, initializes 14 collections, and ensures idempotent indexes on startup.
- **Backend ↔ ML Engine:** On customer actions or session end, `customer_feature_service.py` aggregates the 23-feature behavioral vector, `ecommerce_model_adapter.py` scales and scores it with `model/ecommerce_scaler.pkl` + `model/ecommerce_xgb_model.pkl`, and `customer_lead_state_service.py` persists the updated score and history.
- **External Integrations:** Outbound notifications route through `communication_provider.py`, defaulting to `DryRunCommunicationProvider` unless both a live provider and `ALLOW_REAL_DISPATCH=true` are explicitly configured.

---

## Project Structure

```text
lead-magnet/
├── backend/                          # Flask REST API, Socket.IO server, services & tests
│   ├── app.py                        # Main application entry point, routes, CORS & Socket.IO
│   ├── auth_middleware.py            # JWT verification & admin role decorators
│   ├── behavior_event_service.py     # Telemetry event validation and storage
│   ├── identity_service.py           # Anonymous visitor ID generation & signup/login backfill
│   ├── customer_feature_service.py   # 23-feature behavioral aggregation
│   ├── ecommerce_model_adapter.py    # Active 23-feature XGBoost inference adapter
│   ├── lead_scoring_engine.py        # End-to-end customer rescoring orchestrator
│   ├── customer_lead_state_service.py# Canonical lead score & qualification state store
│   ├── model_explainability_service.py# Heuristic feature contribution explanations
│   ├── marketing_automation_service.py# Triggers, idempotency & cooldown enforcement
│   ├── opportunity_engine.py         # Automated engagement opportunity pipelines
│   ├── price_drop_opportunity_service.py# Price-drop detection & alert triggers
│   ├── communication_provider.py     # Dry-run, Gmail SMTP, Brevo, Resend & WhatsApp providers
│   ├── whatsapp_webhook_service.py   # Meta WhatsApp webhook challenge & HMAC verification
│   ├── admin_intelligence_service.py # Admin overview, lead directory & 360° drawer APIs
│   ├── rfm_service.py                # RFM customer segmentation calculations
│   ├── funnel_analytics_service.py   # Conversion funnel stage metrics
│   ├── retention_service.py          # Retention & churn risk signals
│   ├── revenue_attribution_service.py# Campaign & channel revenue attribution
│   ├── whatif_simulator_service.py   # Synthetic behavioral score simulation
│   ├── recommendation_service.py     # Personalized & post-purchase product recommendations
│   ├── scheduler_service.py          # Standalone/in-process background job scheduler
│   ├── local_test_launcher.py        # Safe isolated local server launcher (loopback + dry-run)
│   ├── seed_clothing_products.py     # Seeds cleaned clothing catalog into MongoDB
│   ├── requirements.txt              # Pinned Python dependencies
│   ├── Procfile                      # Gunicorn + Eventlet process definition
│   ├── render.yaml                   # Render web & scheduler service blueprint
│   └── tests/                        # 81 Pytest modules covering API, ML, isolation & E2E
├── frontend/
│   ├── user/                         # Customer Storefront SPA (React + Vite on :3001)
│   │   ├── src/
│   │   │   ├── components/           # Catalog cards, filters, navbar, recommendations
│   │   │   ├── context/              # Auth, Cart, Wishlist, Tracking & Theme providers
│   │   │   ├── pages/                # Storefront, ProductDetails, Cart, Wishlist, Orders, Profile
│   │   │   └── services/api.js       # User REST API & anonymous tracking client
│   │   ├── package.json
│   │   └── vercel.json               # Vercel SPA rewrite configuration
│   └── admin/                        # Admin Intelligence SPA (React + Vite on :3000)
│       ├── src/
│       │   ├── components/           # KPI cards, CustomerTable, 360° Drawer, Funnel, RFM, What-If
│       │   ├── context/              # AdminAuthContext & ThemeContext
│       │   ├── pages/AdminLogin.jsx  # Admin authentication screen
│       │   └── services/api.js       # Admin Intelligence API client
│       ├── package.json
│       └── vercel.json               # Vercel SPA rewrite configuration
├── model/                            # Serialized ML models, scalers, columns & metadata
│   ├── ecommerce_xgb_model.pkl       # Active 23-feature XGBoost classifier
│   ├── ecommerce_scaler.pkl          # Fitted StandardScaler for active features
│   ├── ecommerce_feature_columns.pkl # Canonical 23-feature column ordering
│   ├── ecommerce_model_metadata.json # Model metrics, thresholds & calibration disclosures
│   └── xgb_model.pkl / scaler.pkl    # Legacy 11-feature demo artifacts
├── data/                             # Datasets (catalog CSV, synthetic ML training CSV, raw leads)
├── scripts/                          # Dataset generation/validation, ML training & catalog scripts
├── docs/                             # Architecture, API, ML, demo & audit documentation
├── notebooks/                        # Data cleaning & EDA notebook (01_cleaning.ipynb)
├── .env.example                      # Complete environment variable template
├── pytest.ini                        # Pytest discovery configuration
└── run_tests.py                      # Safe isolated Pytest runner
```

---

## Prerequisites

- **Python:** 3.10 or higher
- **Node.js & npm:** Node.js 18+ and npm 9+
- **MongoDB:** MongoDB Community 6.x+ running locally on `127.0.0.1:27017` (for local demo/testing), or a MongoDB Atlas cluster (for production)
- **External API Keys (Optional, production only):** Brevo, Resend, Gmail App Password, or Meta WhatsApp Cloud API credentials (not required for local demo mode, which uses `dry_run`)

---

## Installation and Setup

### 1. Clone the repository
```bash
git clone https://github.com/Bharath-S-Gujjar/lead-magnet.git
cd lead-magnet
```

### 2. Set up the Backend
```powershell
# Windows PowerShell (from project root)
python -m venv venv
venv\Scripts\activate
pip install -r backend/requirements.txt
```

```bash
# macOS / Linux (from project root)
python3 -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
```

### 3. Configure Environment Variables
- **For Safe Local Demo (recommended):** No manual `.env` edits are needed when starting via `backend/local_test_launcher.py`; it injects `TESTING=1`, `MONGO_URI=mongodb://127.0.0.1:27017`, `MONGO_DB_NAME=leadmagnet_test`, and `COMMUNICATION_PROVIDER=dry_run`.
- **For Custom / Production Setup:**
  ```powershell
  # Windows
  copy .env.example backend\.env
  ```
  ```bash
  # macOS / Linux
  cp .env.example backend/.env
  ```
  Fill in real values in `backend/.env` (never commit `backend/.env`).

### 4. Start MongoDB & Seed the Product Catalog (first-time local setup)
Ensure `mongod` is running on `127.0.0.1:27017`, verify runtime isolation, and seed the clothing catalog into `leadmagnet_test`:

```powershell
# Windows PowerShell
venv\Scripts\python backend/local_test_launcher.py --check-isolation

$env:TESTING="1"
$env:LOCAL_ONLY_TESTING="1"
$env:MONGO_URI="mongodb://127.0.0.1:27017"
$env:MONGO_DB_NAME="leadmagnet_test"
venv\Scripts\python backend/seed_clothing_products.py
```

### 5. Start the Backend Server
```powershell
# Safe isolated local demo mode (recommended)
venv\Scripts\python backend/local_test_launcher.py --serve --port 5000
```

For production (with `backend/.env` configured):
```bash
gunicorn app:app --worker-class eventlet -w 1 -b 0.0.0.0:$PORT
```

### 6. Start the Frontends (separate terminals)

**User Portal (`http://localhost:3001`):**
```bash
cd frontend/user
npm install
npm run dev
```

**Admin Portal (`http://localhost:3000`):**
```bash
cd frontend/admin
npm install
npm run dev
```

---

## Environment Variables

Templates are provided at [`.env.example`](.env.example) and [`backend/.env.local.example`](backend/.env.local.example).

| Variable | Purpose | Example Placeholder Value |
| :--- | :--- | :--- |
| `FLASK_ENV` | Runtime mode (`development`, `testing`, `production`) | `development` |
| `FLASK_DEBUG` | Enable Flask debug mode (`false` in production) | `false` |
| `PORT` | Backend HTTP port (used in `app.py` / Render) | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/leadmagnet` |
| `MONGO_DB_NAME` | Target MongoDB database name | `leadmagnet` |
| `JWT_SECRET` | HS256 signing key (32+ chars enforced in production) | `your_secure_jwt_secret_key_here` |
| `ADMIN_USERNAME` | Admin portal login username (non-`"admin"` required in prod) | `admin` |
| `ADMIN_PASSWORD` | Admin portal login password | `your_secure_admin_password_here` |
| `FRONTEND_URL` | Comma-separated allowed CORS origins (no `*` in prod) | `http://localhost:3000,http://localhost:3001` |
| `AUTO_SEED_PRODUCTS` | Auto-seed catalog on startup (`false` recommended) | `false` |
| `COMMUNICATION_PROVIDER` | `dry_run`, `gmail_smtp`, `brevo`, `resend`, `whatsapp_business`, or `multi_channel` | `dry_run` |
| `ALLOW_REAL_DISPATCH` | Safety gate blocking live sends unless `true` | `false` |
| `SMTP_HOST` / `SMTP_PORT` | Gmail SMTP server & TLS port | `smtp.gmail.com` / `587` |
| `SMTP_USERNAME` / `SMTP_PASSWORD` / `SMTP_FROM_EMAIL` | Gmail SMTP credentials & sender address | `your_gmail_app_password_here` |
| `BREVO_API_KEY` / `BREVO_FROM_EMAIL` | Brevo HTTP v3 email API credentials | `your_brevo_api_key_here` |
| `RESEND_API_KEY` / `RESEND_FROM_EMAIL` | Resend HTTP email API credentials | `your_resend_api_key_here` |
| `WHATSAPP_API_URL` / `WHATSAPP_GRAPH_VERSION` | Meta Graph API base URL & version | `https://graph.facebook.com/v18.0` |
| `WHATSAPP_API_TOKEN` / `WHATSAPP_PHONE_NUMBER_ID` / `WHATSAPP_BUSINESS_ACCOUNT_ID` | Meta WhatsApp Cloud API credentials | `your_meta_system_user_token_here` |
| `WHATSAPP_APP_SECRET` / `WHATSAPP_WEBHOOK_VERIFY_TOKEN` | Webhook HMAC-SHA256 secret & GET challenge verify token | `your_meta_app_secret_here` |
| `ENABLE_SCHEDULER` | Run in-process scheduler (`false` for multi-worker web) | `false` |
| `SCHEDULER_LOCK_LEASE_SECONDS` | Distributed scheduler lease TTL in seconds | `300` |
| `OPPORTUNITY_COOLDOWN_HOURS` / `MARKETING_COOLDOWN_HOURS` | Anti-spam cooldown windows in hours | `24` / `72` |
| `VITE_API_BASE_URL` | Frontend env var pointing to backend API URL | `http://127.0.0.1:5000` |

---

## Usage Instructions

1. **Verify Backend Health:**
   ```bash
   curl http://127.0.0.1:5000/api/health
   # Expected: {"mongo": true, "success": true}
   ```
2. **Shopper Workflow (`http://localhost:3001`):**
   - Browse the clothing catalog (an anonymous session starts automatically via `POST /api/session/start`).
   - Sign up or log in to link prior anonymous browsing events to your customer profile.
   - View product details, add/update items in Cart, toggle Wishlist items, and complete a local COD checkout (`POST /api/orders`).
3. **Admin Workflow (`http://localhost:3000`):**
   - Sign in on the Admin Login page.
   - **Local demo default credentials** (only when running in local dev/isolated mode without overriding `ADMIN_USERNAME` / `ADMIN_PASSWORD`): username `admin`, password `admin12345`. Change these before any production deployment.
   - Inspect **Overview & Directory**, click any customer to open the **360° Customer Detail Drawer** (lead score, segment, feature contributions, timeline, cart/wishlist, dry-run communications), and explore **Funnel & RFM Intelligence**, **Revenue & Live Feed**, and the **What-If Simulator**.
4. **Full Walkthrough:** See [`docs/demo_guide.md`](docs/demo_guide.md) for a step-by-step demonstration script and cleanup commands.

---

## API Documentation

Base URL: `http://127.0.0.1:5000` (local). All payloads use `application/json`. Protected endpoints require `Authorization: Bearer <jwt>`.

| Method | Endpoint | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Check API & MongoDB connectivity | Public |
| `POST` | `/api/auth/signup` | Register customer & resolve anonymous `visitor_id` | Public |
| `POST` | `/api/auth/login` | Customer login; returns 1-day JWT | Public |
| `POST` | `/api/auth/admin/login` | Admin login (`username`, `password`); returns admin JWT | Public |
| `GET` | `/api/products` | List/filter/paginate products (`category`, `gender`, `brand`, `search`, `page`, `limit`) | Public |
| `GET` | `/api/products/<product_id>` | Retrieve single product details | Public |
| `POST` | `/api/session/start` | Start anonymous or authenticated visitor session | Public |
| `POST` | `/api/session/event` | Log rich behavioral event (`product_view`, `search`, etc.) | Public |
| `POST` | `/api/session/end` | End session, aggregate features & rescore lead | Public |
| `GET` / `POST` / `DELETE` | `/api/cart` | View, add to, or clear shopping cart | Customer / Visitor |
| `PUT` / `DELETE` | `/api/cart/<product_id>` | Update cart item quantity or remove item | Customer / Visitor |
| `GET` / `POST` / `DELETE` | `/api/wishlist` | View, toggle/add, or clear wishlist | Customer / Visitor |
| `POST` / `GET` | `/api/orders` | Create order (checkout) or list customer orders | Customer JWT |
| `GET` | `/api/recommendations` | Fetch personalized product recommendations | Customer / Visitor |
| `GET` | `/api/admin/intelligence/overview` | Executive KPIs, segment counts & conversion metrics | Admin JWT |
| `GET` | `/api/admin/intelligence/leads` | Paginated, filterable, sortable customer intelligence directory | Admin JWT |
| `GET` | `/api/admin/intelligence/customers/<customer_id>/360` | Full 360° customer profile, cart, wishlist & comms | Admin JWT |
| `GET` | `/api/admin/intelligence/customers/<customer_id>/explain` | Heuristic ML feature contribution breakdown | Admin JWT |
| `GET` | `/api/admin/intelligence/funnel` | Multi-stage conversion funnel analytics | Admin JWT |
| `GET` | `/api/admin/intelligence/rfm` | RFM segmentation distribution | Admin JWT |
| `GET` | `/api/admin/intelligence/revenue-attribution` | Revenue attribution across campaigns & touchpoints | Admin JWT |
| `POST` | `/api/admin/intelligence/simulate` | What-If lead score simulator (`feature_overrides`) | Admin JWT |
| `GET` / `POST` | `/api/webhooks/whatsapp` | Meta WhatsApp webhook verification & event ingestion | Meta Signature |

### Example Request & Response (`POST /api/admin/intelligence/simulate`)

Request:
```json
{
  "customer_id": "6accb4864ed927d2f370317d",
  "feature_overrides": {
    "checkout_attempts": 2,
    "cart_value": 2499
  }
}
```

Response (`200 OK`):
```json
{
  "success": true,
  "data": {
    "baseline_score": 42,
    "simulated_score": 84,
    "score_delta": 42,
    "baseline_segment": "Warm",
    "simulated_segment": "Hot"
  }
}
```

Additional endpoint details are documented in [`docs/api.md`](docs/api.md) and [`backend/API_DOCUMENTATION.md`](backend/API_DOCUMENTATION.md).

---

## Testing

The backend test suite uses **Pytest** (`pytest.ini` targets `backend/tests/` across 81 test files) and must be run against the isolated local test database (`leadmagnet_test` on `127.0.0.1:27017`).

```powershell
# Run the full backend test suite safely via run_tests.py (ensures TESTING=1 before imports)
venv\Scripts\python run_tests.py

# Run a single test module
venv\Scripts\python run_tests.py backend/tests/test_db_isolation.py
```

**Frontend Production Build Checks:**
```bash
npm --prefix frontend/user run build
npm --prefix frontend/admin run build
```

**Coverage & Verification Status (per [`docs/FINAL_RELEASE_CHECKLIST.md`](docs/FINAL_RELEASE_CHECKLIST.md)):**
- **746 / 746 backend tests passing**, covering authentication/JWT middleware, runtime database isolation, behavioral event ingestion, 23-feature aggregation, XGBoost scoring & explainability, cart/wishlist/orders, marketing automation & cooldowns, communication providers, WhatsApp webhooks, admin intelligence, and end-to-end customer journeys.
- Both `frontend/user` and `frontend/admin` Vite production builds succeed (`dist/`).

---

## Future Improvements / Roadmap

**Implemented (Current State):** Storefront & 120k+ catalog, JWT auth & anonymous identity resolution, persistent cart/wishlist/orders, 23-feature XGBoost scoring & explainability, multi-channel marketing automation with dry-run safety, and the full Admin Intelligence Portal with Socket.IO live updates.

**Planned / Remaining Work (from [`docs/ml.md`](docs/ml.md) & [`docs/FINAL_RELEASE_CHECKLIST.md`](docs/FINAL_RELEASE_CHECKLIST.md)):**
- **Live Payment Gateway Integration:** Replace the local Cash-on-Delivery checkout path with Razorpay/Stripe payment processing.
- **Empirical ML Model Calibration:** Current `v2.0_ecommerce_xgb` (`calibration_status: "uncalibrated_synthetic"`) is trained on 6,000 synthetic samples; production rollout requires retraining on observed conversion logs with Platt scaling or isotonic calibration.
- **Dedicated Background Scheduler Deployment:** Deploy `backend/scheduler_service.py` as a separate worker in production (`render.yaml` includes a commented worker template) while keeping `ENABLE_SCHEDULER=false` on web workers.
- **Legacy Cleanup (v3.0):** Remove deprecated `/predict`, `/track`, `/api/admin/leads`, and `/api/admin/dashboard` compatibility routes (currently marked with RFC 8594 `Deprecation` headers) and legacy `leads` / `model/xgb_model.pkl` artifacts.

---

## Contributing

1. Fork the repository and create a feature branch from `main`.
2. Ensure all local tests run against the isolated test database via `python run_tests.py` (never against a production or Atlas URI).
3. Verify both frontend production builds (`npm --prefix frontend/user run build` and `npm --prefix frontend/admin run build`).
4. Never commit `.env` files, API keys, or credentials (see `scripts/audit_git_secrets.py`).
5. Open a pull request describing your changes and test results.

---

## Author and Contact

- **Developer:** Bharath S Gujjar
- **GitHub:** [Bharath-S-Gujjar](https://github.com/Bharath-S-Gujjar)
- **Repository:** [https://github.com/Bharath-S-Gujjar/lead-magnet](https://github.com/Bharath-S-Gujjar/lead-magnet)
- **Email:** bharathsgujjar635@gmail.com
