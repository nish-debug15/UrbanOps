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
cp .env.example .env          # set JWT_SECRET and MONGO_URI; change PORT if 5000 is taken
npm run seed                  # seeds initial role accounts (uses SEED_* env vars in production)
npm run dev                   # API + Socket.io on http://localhost:5000

# 2. Frontend (new terminal)
cd frontend
npm install
cp .env.example .env.local    # set NEXT_PUBLIC_API_URL=http://localhost:5000
npm run dev                   # http://localhost:3000
```

Other commands (repo root):
- `npm test` — runs all 100 automated backend tests against a dedicated `urbanops_test` database.
- `npm run demo` — runs an end-to-end CLI walkthrough of citizen signup, 100 m deduplication, severity scoring, Kanban dispatch, and stats.

### API Overview

| Method | Path | Access |
|---|---|---|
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

- **No multi-stop routing / VRP solver** in v1 (NP-hard; Kanban dispatching replaces it; OSRM/Google Directions planned for future work).
- **No ward-boundary WebSocket rooms** (Geohash-5 prefixes remove external GeoJSON boundary dependencies).
- **AWS S3 photo uploads & Python YOLO photo masking** are scoped out of v1.

## Team

1RUA24SCS0068 Nishit Patel · 1RUA24SCS0072 Pragun Lal Shrestha · 1RUA24SCS0077 Pranav Adhikari · 1RUA24SCS0118 Unique Bhakta Shrestha · 1RUA24SCS0099 Sameera Simha Jayasimha
