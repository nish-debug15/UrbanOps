# UrbanOps

Real-time city infrastructure command center. Extends **UrbanLens** (prior semester's citizen-facing reporting app) with an Express.js + Socket.io backend, 100 m geospatial deduplication, formula-based severity scoring, multi-state regional jurisdiction, 4-tier RBAC, and a role-gated Next.js operations client.

## Problem

UrbanLens lets citizens report issues (potholes, leaks, hazards) via GPS. At scale, the same physical issue gets reported dozens of times, flooding the city's queue with duplicate tickets, no prioritization, no live visibility, and no structured resolution workflow.

## Solution

UrbanOps sits between citizen reports and municipal dispatchers:

1. **Geospatial Deduplication** — incoming reports are checked against existing unresolved issues within 100 m of the same category (`$geoNear` + per-category mutex lock). Unique reporters increment `duplicateCount` instead of creating duplicate tickets.
2. **Severity Scoring & Decay** — each issue is scored via `max(baseWeight, baseWeight + (duplicateCount × 5) − (hoursSinceLastReport × 0.5))`, computed live on read and refreshed by a background decay ticker.
3. **Geohash-5 Live Rooms** — dispatchers receive real-time `issue:created` and `issue:updated` events over Socket.io segmented by their visible map bounding box (`gh:<cell>`), with zero global broadcast overhead.
4. **Kanban Workflow & Audit Trail** — staff transition issues across `Open → Dispatched → Resolved` with conditional conflict checks (`409` on concurrent edits) and per-issue action history.
5. **Multi-State Jurisdiction & 4-Tier RBAC** — `citizen < dispatcher < admin < superadmin`, with automated state resolution via cached OpenStreetMap Nominatim reverse geocoding, expiring single-use State Admin invite tokens, and forced first-login password resets for newly onboarded dispatchers.

## Architecture

```mermaid
flowchart TD
    subgraph Clients["CLIENTS"]
        direction LR
        Admin["Admin dashboard<br>Next.js: role-gated<br>dispatcher live map"]
        Web["Web portal<br>Next.js: citizen report +<br>track"]
        Mobile["Mobile app<br>React Native"]
    end

    subgraph Notes[" "]
        direction TB
        Note1["All clients talk only to the<br>API, never directly to DB,<br>storage, or AI service."]
        Note2["Stretch scope — cut first<br>if behind schedule."]
    end

    API["API LAYER<br>Express.js API server<br><br>Auth — JWT/bcrypt<br>Issue service — CRUD + geospatial dedup<br>Severity engine — weight + decay formula<br>Live update service — Socket.io + geohash rooms<br>Analytics service"]

    subgraph Downstream["DOWNSTREAM"]
        direction LR
        AI["Python masking service<br>YOLO detection + face/<br>plate blurring"]
        Mongo["MongoDB Atlas<br>users, issues, 2dsphere<br>geo index"]
        S3["AWS S3<br>original + masked images"]
    end

    Admin --> API
    Web --> API
    Mobile --> API

    API --> AI
    API --> Mongo
    API --> S3

    %% Styling to match the diagram
    style Admin fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#333
    style Web fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#333
    style Mobile fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#333

    style Note1 fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#333
    style Note2 fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#333

    style API fill:#f3e8ff,stroke:#8b5cf6,stroke-width:2px,color:#333

    style AI fill:#fef2f2,stroke:#ef4444,stroke-width:2px,stroke-dasharray: 5 5,color:#333
    style Mongo fill:#f0fdf4,stroke:#22c55e,stroke-width:2px,color:#333
    style S3 fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#333
```

## Tech Stack

- **Frontend:** React Native (mobile), Next.js (web portal + admin dashboard)
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas (2dsphere geospatial index)
- **Real-time:** Socket.io (geohash-keyed rooms)
- **Storage:** local disk behind a storage module (AWS S3 planned)
- **Photo masking:** Python (FastAPI, YOLO, OpenCV), a separate service in `masking/`
![UrbanOps Production System Architecture](./urbanops-system-design.png)

All web clients talk exclusively to the Express.js REST and Socket.io API — never directly to MongoDB or external services.

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Leaflet + `leaflet.markercluster`, `socket.io-client`
- **Backend:** Node.js 20, Express.js 4, Socket.io 4, Mongoose 8, JWT (`jsonwebtoken`), `bcryptjs`, `ngeohash`, `express-rate-limit`, Nodemailer
- **Database:** MongoDB Atlas (`2dsphere` geospatial index, `geohash` index, compound `{ status, severityScore }` & `{ reporterIds, updatedAt }` indexes, TTL on invites)
- **External Services:** OpenStreetMap Nominatim reverse geocoding (1 req/s serialized queue, cached per Geohash-4 cell)
- **Testing:** Node.js native test runner (`node --test`), **100 automated tests passing across 18 suites**
- **Cloud Deployment:** AWS Amplify (frontend), AWS EC2 `t3.small` + Nginx + Let's Encrypt TLS + PM2 (backend), MongoDB Atlas `ap-south-1` (database)

## Core Modules

| Module | Responsibility |
|---|---|
| Auth service | JWT + bcrypt, role-based access (citizen / dispatcher / admin / superadmin), state jurisdiction, invites, password reset |
| Issue service | CRUD, `$geoNear` + category dedup |
| Severity engine | `baseWeight + (duplicateCount × multiplier) − (hoursSinceLastReport × decayRate)` |
| Live update service | Socket.io, geohash-prefix rooms |
| Analytics service | Daily opened/resolved trends, time to resolve, category and state breakdowns |
| Photo storage | Upload validation and storage behind one module (local disk now, S3-ready) |
| Notifications | Emails reporters when their issue is dispatched or resolved |
| Photo masking | Separate Python service (`masking/`): YOLO finds faces and number plates, which are blurred in a copy of each photo |
| Auth & RBAC (`routes/auth.js`, `config/permissions.js`) | JWT + bcrypt, 4-tier role hierarchy (`citizen`, `dispatcher`, `admin`, `superadmin`), state-admin invite acceptance |
| Issue service (`services/issues.js`) | `$geoNear` 100 m dedup, keyed per-category mutex, Kanban transitions, audit history |
| Severity & decay (`services/severity.js`, `services/decay.js`) | Deterministic severity formula + periodic `updateMany` decay refresh |
| Regions (`services/regions.js`) | Rate-limited Nominatim state resolution cached per Geohash-4 cell (`unassigned` fallback) |
| Invites & Mailer (`services/invites.js`, `services/mailer.js`) | Single-use hashed invite tokens + SMTP / Ethereal email delivery |
| Live update service (`realtime/socket.js`) | Authenticated Socket.io with Geohash-5 bbox rooms and personal citizen rooms |

## Running Locally

Requires Node.js 20+ and MongoDB (local `mongodb://127.0.0.1:27017` or a MongoDB Atlas URI).

```bash
# 1. Backend (repo root)
npm install
cp .env.example .env          # set JWT_SECRET; change PORT if 5000 is taken
npm run seed                  # creates the superadmin, admin and dispatcher accounts below
cp .env.example .env          # set JWT_SECRET and MONGO_URI; change PORT if 5000 is taken
npm run seed                  # seeds initial role accounts (uses SEED_* env vars in production)
npm run dev                   # API + Socket.io on http://localhost:5000

# 2. Frontend (new terminal)
cd frontend
npm install
cp .env.example .env.local    # set NEXT_PUBLIC_API_URL=http://localhost:5000
npm run dev                   # http://localhost:3000
```

Sign in at `http://localhost:3000/login` (accounts created by `npm run seed`):

| Account | Password | Role | Sees |
|---|---|---|---|
| `superadmin@urbanops.local` | `super12345` | Superadmin | Every state; invites state admins; analytics across states |
| `admin@urbanops.local` | `admin12345` | Admin (Karnataka) | Dashboard, Kanban, live map, analytics, manages that state's dispatchers |
| `dispatcher@urbanops.local` | `dispatch12345` | Dispatcher (Karnataka) | Dashboard, Kanban board, live map |
| Register a new account | — | Citizen | Report an issue (with photos), track "My reports" |

These passwords are development defaults; set the `SEED_*` variables before seeding anything that is not your own machine.

### With Docker

```bash
docker compose up --build                                                    # web :3000, api :5000, MongoDB, photo masking
docker compose run --rm -e NODE_ENV=development api node scripts/seed.js     # first run: demo accounts
```

### AWS deployment

Set these values in the EC2 backend `.env`. Replace the API hostname with a DNS
name that points to the EC2 instance (or load balancer) and has a valid TLS
certificate; Amplify must use this same HTTPS API URL.

```dotenv
NODE_ENV=production
MONGO_URI=mongodb://mongo:27017/urbanops
CLIENT_ORIGIN=https://urbanops.amplify.app
APP_URL=https://urbanops.amplify.app
NEXT_PUBLIC_API_URL=https://api.your-domain.example
JWT_SECRET=<generate-a-random-secret>
TRUST_PROXY=1
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=<gmail-address>
SMTP_PASS=<gmail-app-password>
MAIL_FROM="UrbanOps <gmail-address>"
SEED_SUPERADMIN_PASSWORD=<unique-production-password>
```

Set `NEXT_PUBLIC_API_URL` to the public HTTPS API URL in AWS Amplify, then trigger a rebuild.

`docker-compose.yml` is for local demos. Before running it on a server, put a real `JWT_SECRET` in a `.env` file next to it; the fallback value in the file is public.

### Tests

| Command | Where | What it covers |
|---|---|---|
| `npm test` | repo root | API: auth, roles and jurisdiction, dedup, severity, live updates, photos, photo masking (against a stand-in service), notifications, analytics, password reset. Uses a throwaway `urbanops_test` database. |
| `npm run lint`, `npm run build` | `frontend/` | ESLint and a production build (includes type-checking). |
| `docker run --rm urbanops-masker python smoke_test.py` | anywhere | The masking service with its real models: faces in a sample photo are found and are gone afterwards. |
| `npm run test:e2e` | `frontend/` | Browser tests (Playwright) of the main journey: report with a photo → second citizen joins it → dispatch → resolve with a note → citizen sees the outcome → analytics → heatmap → password reset. Starts its own API (port 5055, `urbanops_e2e` database) and web app (port 3100). First time: `npx playwright install chromium`. Stop `npm run dev` in `frontend/` first, as Next.js allows one dev server per folder. |

### Photo masking

Faces and vehicle number plates in report photos are blurred, so bystanders are not identifiable. It is off unless the API has `MASKING_URL`; `docker compose up` switches it on for you.

To use it with `npm run dev`, start the service on its own and add `MASKING_URL=http://127.0.0.1:8000` to `.env`:

```bash
docker build -t urbanops-masker ./masking      # first build downloads PyTorch; takes several minutes
docker run --rm -p 8000:8000 urbanops-masker
```

How it behaves:

- Each uploaded photo is stored twice: the original, and a copy with the detected regions blurred. If nothing is found, no second file is made.
- Citizens only ever receive the blurred copy. Staff see the blurred copy as the thumbnail and can open the original.
- If the service is down or slow, the report is still saved. That photo is kept from citizens until it has a blurred copy; `npm run mask:backfill` makes the missing ones (also for photos uploaded before masking was switched on).
- Detection is a model, not a guarantee: small, distant or turned-away faces and plates can be missed. `MASK_IMGSZ`, `FACE_CONF` and `PLATE_CONF` on the service trade speed for recall.
- Originals stay on disk at their unguessable `/uploads/` address, which is not behind a login.

The detection models are third-party weights under GPL-3.0 (face) and AGPL-3.0 (plates, and the `ultralytics` library); their sources and checksums are in `masking/Dockerfile`. Check those terms before using this outside coursework.

All of these run on every push and pull request (`.github/workflows/ci.yml`). `npm run demo` walks through the dedup/severity flow against a running server.

## Features

**Citizens**
- Report an issue with GPS or a map pin and up to 3 photos (JPEG, PNG or WebP, 5 MB each).
- Before submitting, see open issues within 300 m and add yourself with "I see this too" instead of filing a duplicate.
- Follow each report live in "My reports"; get an email when it is dispatched and when it is resolved, including what was done.
- Reset a forgotten password by email. Installable on a phone's home screen (web app manifest).

**Dispatchers and admins**
- Live dashboard, Kanban board (drag and drop) and ops map with clustered markers or a severity-weighted heatmap.
- Resolving or closing an issue asks for a note, which the reporters see.
- Admins get an analytics page: issues opened and resolved per day, time to resolve, most reported types, and a per-state table for the superadmin.

**Roles** (enforced by the API; the UI only hides what you cannot do)

| Role | Scope | Created by |
|---|---|---|
| Citizen | Own reports | Self-registration |
| Dispatcher | One state: work assigned issues, resolve with a proof photo, or undo a dispatch | Their state admin (temporary password, changed at first sign-in) |
| Admin | One state: assign dispatchers, dispatch issues, close without dispatch, reopen, manage dispatchers, analytics | Invite code from the superadmin |
| Superadmin | All states | `npm run seed` on the server only |

### API overview

All paths are under `/api/v1`. Send `Authorization: Bearer <token>`.

| Method | Path | Access |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Public |
| POST | `/auth/register-admin` | Public, needs an invite code |
| POST | `/auth/forgot-password`, `/auth/reset-password` | Public; reset links work once and expire in 30 minutes |
| GET | `/auth/me` | Signed in |
| POST | `/auth/change-password` | Signed in; invalidates every older token |
| POST | `/issues` | Signed in: submit a report. JSON, or `multipart/form-data` with up to 3 `photos` |
| GET | `/issues/nearby?lat=&lng=&radius=` | Signed in: open issues around a point (public view) |
| POST | `/issues/:id/confirm` | Signed in: "I see this too" |
| GET | `/issues/mine`, `/issues/:id` | Signed in (citizens: only issues they reported, public view) |
| GET | `/issues`, `/issues/stats` | Staff, limited to their state |
| PATCH | `/issues/:id` | Staff: `status`, `assignedTo`, and `note` when resolving |
| GET | `/issues/analytics?days=&tz=&region=` | Admin, superadmin |
| GET | `/users/dispatchers` | Staff: who can be assigned |
| GET, POST, PATCH | `/users`, `/users/staff`, `/users/:id/role`, `/users/:id/reset-password` | Admin (own state), superadmin |
| GET, POST, DELETE | `/invites` | Superadmin |

Report photos are served at `/uploads/<random name>`. Each is `{ original, masked }`; see Photo masking above for who receives which. They are stored on the API server's disk (`UPLOAD_DIR`); `services/storage.js` is the only file that knows that, so moving to S3 means replacing it.

Live updates: connect Socket.io with `auth: { token }`. Staff receive `issue:created` / `issue:updated` for their state, or emit `subscribe` with a `bbox` to narrow to the geohash cells of a map area. Citizens receive updates for issues they reported.
| `GET` | `/api/health` | Public (reports server uptime & MongoDB status) |
| `POST` | `/api/v1/auth/register`, `/api/v1/auth/login`, `/api/v1/auth/accept-invite` | Public |
| `GET` | `/api/v1/auth/me` | Signed in |
| `POST` | `/api/v1/issues` | Signed in: submit report (100 m dedup + severity + state lookup) |
| `GET` | `/api/v1/issues`, `/api/v1/issues/mine`, `/api/v1/issues/:id` | Signed in (state-scoped for staff; public view for citizens) |
| `PATCH` | `/api/v1/issues/:id` | Staff: Kanban status transitions + crew assignment |
| `GET` | `/api/v1/issues/stats` | Staff: state-scoped dashboard metrics |
| `GET/POST/PATCH` | `/api/v1/users` | Admin / Superadmin: state staff management |
| `GET/POST/DELETE` | `/api/v1/invites` | Superadmin: State Admin invite tokens |

Live updates: connect Socket.io with `auth: { token }`; staff emit `subscribe` with a `bbox` and receive `issue:created` / `issue:updated` for Geohash-5 cells in that area only. Citizens receive updates for issues they reported.

## Deployment (AWS + MongoDB Atlas)

- **Frontend:** AWS Amplify (`frontend/` monorepo root, `NEXT_PUBLIC_API_URL` configured at build time)
- **Backend:** AWS EC2 (Ubuntu 24.04, `t3.small`) running `server.js` via PM2 behind Nginx with Let's Encrypt HTTPS/WSS (`TRUST_PROXY=1`)
- **Database:** MongoDB Atlas (AWS `ap-south-1`)

## Explicit Scope Cuts (PRD)

- **No multi-stop routing / VRP solver.** NP-hard, out of scope for a 12–15 week semester project. Kanban board replaces it. Production version would integrate OSRM/Google Directions API.
- **No ward-boundary WebSocket rooms.** Geohash prefix used instead to avoid a GeoJSON boundary-data dependency.
- **Mobile app (React Native) is not in this repository.** The web portal is installable on a phone instead.
- **No multi-stop routing / VRP solver** in v1 (NP-hard; Kanban dispatching replaces it; OSRM/Google Directions planned for future work).
- **No ward-boundary WebSocket rooms** (Geohash-5 prefixes remove external GeoJSON boundary dependencies).
- **AWS S3 photo uploads & Python YOLO photo masking** are scoped out of v1.

## Team

1RUA24SCS0068 Nishit Patel · 1RUA24SCS0072 Pragun Lal Shrestha · 1RUA24SCS0077 Pranav Adhikari · 1RUA24SCS0118 Unique Bhakta Shrestha · 1RUA24SCS0099 Sameera Simha Jayasimha
