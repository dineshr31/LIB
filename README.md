# Geofencing & Real-Time Alert System — Complete Project Guide (A to Z)

This guide explains every layer of this repository from first principles—from a 10-year-old overview all the way to an architectural and algorithmic deep dive. Every file path, function name, struct, database table, and port referenced below comes directly from the actual code in this repository.

---

## Table of Contents

1. [Level 1: Explain It Like I'm 10 (The Big Picture)](#1-level-1-explain-it-like-im-10-the-big-picture)
2. [Level 2: Beginner Guide (The Building Blocks)](#2-level-2-beginner-guide-the-building-blocks)
   - [Tech Stack Explained Simply](#tech-stack-explained-simply)
   - [Project Directory Structure](#project-directory-structure)
   - [Step-by-Step Journey](#step-by-step-journey-what-happens-when-a-vehicle-enters-a-restricted-zone)
3. [Level 3: Intermediate Developer Guide (How It Actually Works)](#3-level-3-intermediate-developer-guide-how-it-actually-works)
   - [System Architecture](#system-architecture)
   - [File-by-File Code Walkthrough](#file-by-file-code-walkthrough)
   - [Data & State Flow](#data--state-flow)
   - [Configuration & Setup Guide](#configuration--setup-guide)
4. [Level 4: Advanced Engineering Deep Dive](#4-level-4-advanced-engineering-deep-dive)
   - [Core Logic & Algorithms](#core-logic--algorithms)
   - [Design Patterns & Architectural Decisions](#design-patterns--architectural-decisions)
   - [Error Handling, Edge Cases & Security](#error-handling-edge-cases--security)
   - [Bottlenecks & Future Improvements](#bottlenecks--future-improvements)
5. [Quick Reference & A-to-Z Glossary](#5-quick-reference--a-to-z-glossary)

---

## 1. Level 1: Explain It Like I'm 10 (The Big Picture)

### What Does This Project Do?

Imagine you run a delivery company with trucks and vans driving around a city. You want to draw invisible **"fences"** on a map around important places—like:

- **Delivery Zone** — where drivers are supposed to drop off packages.
- **Restricted Zone** — a dangerous or private area where trucks must **never** go.
- **Toll Zone** — where trucks pay a road fee.
- **Customer Area** — where VIP customers live.

This project is a live control-room website and brain that:

1. Lets you draw those invisible fences (**geofences**) on a real map.
2. Lets you register vehicles (trucks, cars, vans) and see them on the map.
3. Watches every vehicle's GPS location in real time (either when you click on the map to move a truck, or when the built-in simulator drives them along real streets).
4. Immediately rings an alarm (a pop-up toast + live alert feed) the moment a vehicle crosses **into** or **out of** a fence you are watching.
5. Writes every crossing into a permanent logbook so you can look back at the history later.

### The Real-World Analogy: The Security Guard at an Airport

Think of this whole system like a modern airport control room:

1. **The Map Table (Frontend — React + Leaflet):** The big glass table in the control room. On it, you draw colored chalk lines around runways, baggage areas, and "NO ENTRY" zones, and watch little trucks move across the table in real time.
2. **The Dispatcher (Backend — Go API Server):** Whenever a truck radios in its GPS position (*"I am at latitude X, longitude Y!"*), the Dispatcher receives the message, checks the rulebook, and asks the Map Expert if that spot is inside any chalk lines.
3. **The Map Expert (Database — PostgreSQL + PostGIS):** Has a giant filing cabinet **and** a super-fast geometry ruler. It remembers every fence shape, every truck, where each truck was 5 seconds ago, and every rule. In a fraction of a millisecond, it answers: *"Yes! Truck #1 just stepped INSIDE the Restricted Zone!"*
4. **The Intercom / Loudspeaker (WebSockets):** Instead of the control-room screen asking *"Any news?"* every second, the Dispatcher keeps a live intercom open. The instant a truck crosses a line, the Dispatcher shouts: *"ALERT! Truck KA-01-AB-1234 ENTERED Airside Restricted Zone!"* Every open browser tab hears it immediately.
5. **The Test Driver (Simulator):** If you don't have real trucks driving around right now, you can flip a switch (**Auto Sim**) and a robot driver drives your vehicles along real city roads in and out of your fences so you can watch the alarms work.

---

## 2. Level 2: Beginner Guide (The Building Blocks)

### Tech Stack Explained Simply

#### Backend (The Brain & API)
| Technology | Role in This Project |
| :--- | :--- |
| **Go (Golang) 1.21** | Fast, compiled language used for the REST API server, demo seeder, and fleet simulator. Handles many concurrent connections (goroutines) with very low memory. |
| **`github.com/gorilla/mux`** | URL router matching incoming HTTP requests (e.g., `POST /geofences`, `GET /vehicles/location/veh_1`) to the right Go handler. |
| **`github.com/gorilla/websocket`** | Upgrades HTTP connections into persistent two-way WebSocket channels (`/ws/alerts` and `/ws/locations`) for real-time server push. |
| **`github.com/lib/pq`** | PostgreSQL database driver for Go's `database/sql`, allowing Go to run SQL and PostGIS queries. |
| **`github.com/rs/cors`** | Cross-Origin Resource Sharing middleware so the frontend (e.g., `localhost:3002` or Vercel) can call the backend API without browser blocks. |
| **`golang.org/x/time/rate`** | Token-bucket rate limiter preventing any single client IP from flooding `POST /vehicles/location`. |
| **`log/slog`** | Go standard library structured JSON logger for clean debugging in Docker containers. |

#### Database (Memory & Spatial Math)
| Technology | Role in This Project |
| :--- | :--- |
| **PostgreSQL 16** | Relational database storing geofences, vehicles, GPS locations, alert rules, and violation history. |
| **PostGIS 3.4** | Geospatial extension adding `Polygon`/`Point` geometry types, `ST_Contains`, and GIST spatial indexes for fast point-in-polygon queries inside the DB. |

#### Frontend (The Interactive Dashboard)
| Technology | Role in This Project |
| :--- | :--- |
| **React 18** | Component-based UI library (`MapView`, `VehiclePanel`, `AlertPanel`, `ViolationHistory`) that updates automatically on WebSocket events. |
| **Vite 5** | Fast frontend bundler and local dev server for JSX and CSS. |
| **Tailwind CSS 3** | Utility-first CSS framework (`bg-slate-900`, `rounded-xl`, `backdrop-blur-md`) styling the entire UI. |
| **Leaflet & React-Leaflet 4** | Interactive map rendering OpenStreetMap, CARTO Dark, and Esri Satellite tiles, polygon geofences, dashed trails, and custom directional vehicle icons. |
| **`lucide-react`** | Clean, lightweight SVG icon set (trucks, bells, filters, map pins). |
| **`react-hot-toast`** | Non-blocking toast pop-ups for API feedback and live WebSocket alerts. |

#### External APIs & Infrastructure
| Technology | Role in This Project |
| :--- | :--- |
| **OpenStreetMap / CARTO / Esri** | Map tile servers providing background map imagery in Leaflet. |
| **OSRM (`router.project-osrm.org`)** | Open Source Routing Machine used by `simulator/main.go` to snap patrol waypoints onto real drivable city streets. |
| **Docker & Docker Compose** | Packages PostGIS, Go backend, Nginx + React frontend, and Go simulator into isolated containers started with one command. |
| **Nginx (`nginx:alpine`)** | Serves the compiled React SPA and reverse-proxies REST API and WebSocket (`/ws/*`) traffic to `backend:8080`. |

---

### Project Directory Structure

```text
a3/
├── .gitignore                        # Excludes node_modules/, dist/, .env, *.exe, logs
├── docker-compose.yml                # Defines 4 services: postgis, backend, frontend, simulator
├── README.md                         # Project documentation & complete A-to-Z guide
├── README11.md                       # Supplemental project summary notes
├── SETUP.md                          # Setup instructions, curl examples, E2E test script
│
├── scripts/
│   └── demo.sh                       # Checks /health, runs seeder, verifies /geofences & /vehicles
│
├── backend/
│   ├── Dockerfile                    # Multi-stage build: compiles /app/server and /app/seed
│   ├── go.mod                        # Go module definition & dependencies
│   ├── go.sum                        # Dependency checksums
│   ├── main.go                       # Server entrypoint, routes, CORS, rate limit, graceful shutdown
│   ├── cmd/
│   │   └── seed/
│   │       └── main.go               # CLI tool to seed 3 geofences, 3 vehicles, and alert rules
│   ├── db/
│   │   └── database.go               # Connects to Postgres, enables PostGIS, creates tables/indexes
│   ├── geo/
│   │   ├── geo.go                    # Validation (lat/lng, polygon), WKT builder, state diff, matcher
│   │   └── geo_test.go               # Unit tests for geo.go functions
│   ├── models/
│   │   └── models.go                 # Go structs with JSON tags matching the strict API contract
│   ├── middleware/
│   │   ├── ratelimit.go              # Per-IP token-bucket rate limiter middleware
│   │   └── ratelimit_test.go         # Unit tests for 200 OK vs 429 Too Many Requests
│   ├── websocket/
│   │   └── hub.go                    # GlobalHub (/ws/alerts) and LocationHub (/ws/locations)
│   └── handlers/
│       ├── helpers.go                # writeJSON and writeError HTTP response helpers
│       ├── geofences.go              # POST /geofences and GET /geofences handlers
│       ├── geofences_test.go         # HTTP validation tests for CreateGeofence
│       ├── vehicles.go               # POST /vehicles and GET /vehicles handlers
│       ├── location.go               # Transactional POST /vehicles/location & GET /vehicles/location/{id}
│       ├── alerts.go                 # POST /alerts/configure and GET /alerts handlers
│       ├── violations.go             # GET /violations/history with dynamic SQL filters & pagination
│       └── simulation.go             # GET /simulation and POST /simulation atomic toggle
│
├── simulator/
│   ├── Dockerfile                    # Multi-stage build for /app/simulator
│   ├── go.mod                        # Zero-external-dependency Go module for simulator
│   └── main.go                       # Polls /simulation, fetches OSRM street routes, posts GPS ticks
│
└── frontend/
    ├── .dockerignore                 # Excludes node_modules and dist from Docker build context
    ├── Dockerfile                    # Builds Vite bundle in node:20-alpine, serves with nginx:alpine
    ├── nginx.conf                    # SPA fallback + reverse proxy for REST endpoints and /ws/*
    ├── index.html                    # HTML shell loading Leaflet CSS from CDN and /src/main.jsx
    ├── package.json                  # Frontend dependencies and npm scripts
    ├── postcss.config.js             # PostCSS pipeline with Tailwind and Autoprefixer
    ├── tailwind.config.js            # Tailwind content paths
    ├── vite.config.js                # Local dev server (port 5173) with proxy to localhost:8080
    └── src/
        ├── main.jsx                  # Mounts <App /> into #root
        ├── index.css                 # Tailwind directives + .leaflet-container full-height rule
        ├── api.js                    # Fetch wrappers for all REST endpoints + getWsUrl()
        ├── App.jsx                   # Top bar, tabs, WebSocket listeners, slide-over alert drawer
        └── components/
            ├── MapView.jsx           # Full-bleed map, glass dock, polygon draw, HUD, zone inspector
            ├── GeofenceForm.jsx      # Modal to name, categorize, and save a drawn polygon
            ├── VehiclePanel.jsx      # Fleet KPIs, search/filter, vehicle registration & inspection
            ├── AlertPanel.jsx        # Multi-geofence alert rule builder, rules table, live feed
            └── ViolationHistory.jsx  # SVG analytics, time presets, filters, pagination, CSV export
```

---

### Step-by-Step Journey: What Happens When a Vehicle Enters a Restricted Zone?

1. **Page Load:** The user opens `http://localhost:3002`. Nginx serves `index.html` and the React bundle. `App.jsx` loads all existing geofences, vehicles, and alert rules, and opens two WebSockets: `/ws/alerts` and `/ws/locations`.
2. **Manual Move:** In `MapView.jsx`, the user switches Tracking Mode to **Manual**, clicks a vehicle (e.g., `KA-01-AB-1234` / `veh_1`) in the Fleet list, and clicks inside a red Restricted Zone polygon on the map.
3. **API Request:** `MapView.jsx` calls `updateVehicleLocation()` in `api.js`, sending `POST /vehicles/location` with `{ vehicle_id, latitude, longitude, timestamp }`.
4. **Proxy & Rate Limit:** Nginx forwards `POST /vehicles/location` to `backend:8080`. The rate limiter (`middleware/ratelimit.go`) confirms this IP hasn't exceeded `30 req/s` (burst `60`).
5. **Spatial Check:** `UpdateVehicleLocation()` in `handlers/location.go` starts a PostgreSQL transaction (`BeginTx`), saves the GPS point into `vehicle_locations`, and runs PostGIS `ST_Contains()` to find all geofences containing that point.
6. **State Diffing:** It reads the vehicle's previous state from `vehicle_geofence_state` (previously `is_inside = false`) and compares it with the current containment list via `geo.DiffGeofenceStates()`, detecting an `entry` transition.
7. **Persistence & Rule Matching:** Inside the same transaction, it upserts `vehicle_geofence_state` to `is_inside = true`, inserts a new record into `violations`, and queries `alert_rules` to see if an active rule monitors that zone and vehicle.
8. **Commit & Broadcast:** `tx.Commit()` succeeds. Two background goroutines run immediately:
   - `ws.BroadcastAlert()` pushes the alert JSON to `GlobalHub` (`/ws/alerts`).
   - `ws.BroadcastLocation()` pushes the new position to `LocationHub` (`/ws/locations`).
   - Meanwhile, the HTTP response returns immediately with `time_ns`.
9. **Live UI Alarm:** `App.jsx` receives the `/ws/alerts` message, pops a red toast notification (*"RESTRICTED ZONE ALERT: KA-01-AB-1234 ENTRY ..."*), and appends it to the Map's floating Live Alert Stream, the Stream drawer, and the Alerts tab feed.

---

## 3. Level 3: Intermediate Developer Guide (How It Actually Works)

### System Architecture

```text
+---------------------+           +-----------------------------------------+
|   Browser Client    |           |            Docker Network               |
|  React 18 + Leaflet |           |                                         |
+----------+----------+           |  +-----------------------------------+  |
           |                      |  |  frontend (nginx:alpine)          |  |
           | HTTP :3002           |  |  - Serves /usr/share/nginx/html   |  |
           +--------------------->|  |  - Proxies /geofences, /vehicles, |  |
           | WS :3002/ws/alerts   |  |    /alerts, /violations,          |  |
           | WS :3002/ws/locations|  |    /simulation, /ws/*             |  |
           |                      |  +-----------------+-----------------+  |
           |                      |                    |                    |
           |                      |                    v HTTP/WS :8080      |
           |                      |  +-----------------------------------+  |
           |                      |  |  backend (Go /app/server)         |  |
           |                      |  |  - gorilla/mux + rs/cors          |  |
           |                      |  |  - RateLimiter (POST /location)   |  |
           |                      |  |  - GlobalHub   (/ws/alerts)       |  |
           |                      |  |  - LocationHub (/ws/locations)    |  |
           |                      |  +--------+------------------+-------+  |
           |                      |           ^                  |          |
           |   GET /simulation    |           |                  | SQL +    |
           |   POST /location     |  +--------+--------+         | PostGIS  |
           |                      |  | simulator       |         v          |
           |                      |  | (Go binary)     |  +--------------+  |
           |                      |  +--------+--------+  | postgis      |  |
           |                      |           |           | PG16+PostGIS |  |
           |                      |           v           | Port :5433   |  |
           |                      |  OSRM Public API      +--------------+  |
           |                      |  (router.project-osrm.org)              |
           +----------------------+-----------------------------------------+
```

---

### File-by-File Code Walkthrough

#### A. Infrastructure & Root Files

- **`docker-compose.yml`**:
  - `postgis`: Runs `postgis/postgis:16-3.4`, exposes `5433:5432`, persists data in named volume `pgdata`, and runs a `pg_isready -U postgres -d geofence_db` healthcheck every 5s.
  - `backend`: Built from `./backend`, exposes `8082:8080`, depends on `postgis` (`condition: service_healthy`), and receives DB connection env vars.
  - `frontend`: Built from `./frontend`, exposes `3002:80`, depends on `backend`.
  - `simulator`: Built from `./simulator`, receives `API_URL=http://backend:8080` and `INTERVAL_MS=2000`, depends on `backend`.
- **`frontend/nginx.conf`**:
  - Serves the React SPA (`try_files $uri $uri/ /index.html;`) on port 80.
  - Reverse-proxies `/geofences`, `/vehicles`, `/alerts`, `/violations`, and `/simulation` to `http://backend:8080`.
  - Proxies `/ws` with `proxy_http_version 1.1`, `Upgrade`, `Connection "upgrade"`, and `proxy_read_timeout 86400` so WebSockets remain open 24 hours.

#### B. Backend (`/backend`)

- **`backend/main.go`**:
  - Configures `slog.NewJSONHandler` as the default structured logger.
  - Reads DB env vars (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) and calls `db.InitDB(connStr)`.
  - Initializes `middleware.NewRateLimiter(rateLimit, rateBurst)` via `LOCATION_RATE_LIMIT` (default `30`) and `LOCATION_RATE_BURST` (default `60`).
  - Registers all REST and WebSocket routes on `mux.NewRouter()`:
    - `GET /health`
    - `POST /geofences`, `GET /geofences`
    - `POST /vehicles`, `GET /vehicles`
    - `POST /vehicles/location` (wrapped with `locationLimiter.Middleware`)
    - `GET /vehicles/location/{vehicle_id}`
    - `POST /alerts/configure`, `GET /alerts`
    - `GET /violations/history`
    - `GET /ws/alerts`, `GET /ws/locations`
    - `GET /simulation`, `POST /simulation`
  - Wraps the router with `cors.AllowAll().Handler(r)`, starts an `http.Server` (`ReadHeaderTimeout: 10s`), and listens for `SIGINT`/`SIGTERM` for a 10-second graceful shutdown.
- **`backend/db/database.go`**:
  - `InitDB(connStr)`: Opens `sql.Open("postgres", connStr)`, pings the DB, runs `CREATE EXTENSION IF NOT EXISTS postgis`, creates 6 tables (`geofences`, `vehicles`, `vehicle_locations`, `vehicle_geofence_state`, `alert_rules`, `violations`), and creates 4 indexes (`idx_geofences_boundary`, `idx_vehicle_locations_point`, `idx_vehicle_locations_vehicle_id`, `idx_violations_vehicle_geofence`).
  - `GetDB() *sql.DB`: Returns the shared connection pool.
- **`backend/models/models.go`**:
  - Defines JSON-serializable structs: `Geofence`, `Vehicle`, `LocationUpdate`, `CurrentGeofence`, `AlertRule`, `Violation`, and `WebSocketAlert` (with nested `Vehicle`, `Geofence`, and `Location` structs).
- **`backend/geo/geo.go`** *(tested by `geo_test.go`)*:
  - `ValidateCategory(category)`: Checks against `ValidCategories` (`delivery_zone`, `restricted_zone`, `toll_zone`, `customer_area`).
  - `ValidateLatLng(lat, lng)`: Rejects `NaN`/`Inf` and enforces `lat` in `[-90, 90]`, `lng` in `[-180, 180]`.
  - `ValidatePolygon(coords)`: Enforces `>= 4` points, 2-element `[lat, lng]` pairs, closed ring (`first == last`), and `>= 3` distinct vertices.
  - `ToWKT(coords)`: Formats `"POLYGON((lng lat, ...))"`, swapping API `[lat, lng]` to PostGIS `(lng, lat)`.
  - `DiffGeofenceStates(previousState, currentIDs)`: Pure function returning `(entries []int, exits []int)`.
  - `MatchesAlertRule(...)`: Pure helper verifying geofence ID, optional vehicle ID, and event type (`both` or exact match).
- **`backend/middleware/ratelimit.go`** *(tested by `ratelimit_test.go`)*:
  - `RateLimiter`: Mutex-protected `visitors` map keyed by client IP using `rate.NewLimiter(rps, burst)`.
  - `cleanupLoop()`: Evicts IPs unseen for `> 10 minutes` every 5 minutes.
  - `Middleware(next)`: Returns HTTP `429` JSON `{"error":"rate limit exceeded","time_ns":"..."}` when `Allow()` returns false.
- **`backend/websocket/hub.go`**:
  - Defines `hub` struct (`clients`, `broadcast`, `register`, `unregister`, `mu sync.RWMutex`).
  - `init()` starts two singleton hubs: `GlobalHub` (`/ws/alerts`, buffer `256`) and `LocationHub` (`/ws/locations`, buffer `512`).
  - `HandleWebSocket` and `HandleLocationWebSocket` upgrade HTTP connections (`CheckOrigin: true`) and spawn a reader goroutine to detect disconnects cleanly.
  - `BroadcastAlert` and `BroadcastLocation` marshal payloads to JSON and push to the respective hub's `broadcast` channel.
- **`backend/handlers/`**:
  - `helpers.go`: `writeJSON(w, status, data)` and `writeError(w, status, message)`.
  - `geofences.go` *(tested by `geofences_test.go`)*: `CreateGeofence` validates input, converts to WKT, inserts into `geofences` with `ST_GeomFromText($4, 4326)` and JSONB, returns `geo_<id>` + `time_ns`. `GetGeofences` supports `?category=`.
  - `vehicles.go`: `CreateVehicle` validates fields and inserts into `vehicles` (`veh_<id>`). `GetVehicles` lists all vehicles ordered by `created_at DESC`.
  - `location.go`: `parseVehicleID(raw)` strips optional `"veh_"` prefix. `UpdateVehicleLocation` executes the full transactional GPS save, `ST_Contains`, state diff, violation insert, alert query, commit, and async WS broadcasts. `GetVehicleLocation` returns the latest location and containing geofences.
  - `alerts.go`: `ConfigureAlert` validates and inserts into `alert_rules` (`alert_<id>`). `GetAlerts` joins `geofences` and left-joins `vehicles` with optional filters.
  - `violations.go`: `GetViolationHistory` dynamically builds `WHERE` clauses for `vehicle_id`, `geofence_id`, `start_date`, `end_date`, `event_type`, and `category`, counts `total_count`, and applies `LIMIT` (default `50`, max `500`) + `OFFSET`.
  - `simulation.go`: Uses `atomic.Bool` (`simulationEnabled`) for lock-free `GET /simulation` and `POST /simulation`.
- **`backend/cmd/seed/main.go`**:
  - Standalone CLI built into `/app/seed`. Posts 3 sample geofences (Indiranagar Delivery Zone, Airside Restricted Zone, MG Road Customer Area), 3 vehicles, and 3 wildcard alert rules (`both`).

#### C. Simulator (`/simulator`)

- **`simulator/main.go`**:
  - Polls `GET /simulation` every `INTERVAL_MS` (default `2000ms`). Skips posting when disabled so manual clicks aren't overwritten.
  - Refreshes `/vehicles` and `/geofences` every 15 seconds.
  - `buildWaypoints(vehicleIndex, geofences)` computes outside -> inside -> outside patrol loops.
  - `fetchOSRMRoute()` queries `https://router.project-osrm.org/route/v1/driving/...` to snap waypoints onto real streets (with direct-waypoint fallback if OSRM is unreachable).
  - `resamplePath(raw, stepMeters)` interpolates points using `haversineMeters()` so each tick advances ~35 meters smoothly.

#### D. Frontend (`/frontend`)

- **`frontend/src/api.js`**: Uses `VITE_API_URL` if set, otherwise `""` (relative paths for Nginx/Vite proxy). Exports `getWsUrl(path)` and async wrappers for every REST endpoint.
- **`frontend/src/App.jsx`**: Manages global state (`activeTab`, `geofences`, `vehicles`, `vehicleLocations`, `vehicleTrails` up to 20 points per vehicle, `selectedVehicleId`, `alerts`, `liveAlerts`, `wsConnected`, `simulationEnabled`, `drawerOpen`), auto-reconnecting WebSockets (`/ws/alerts` and `/ws/locations`), header, tabs, and slide-over Stream drawer.
- **`frontend/src/components/MapView.jsx`**: Full-bleed `MapContainer`, `MapClickHandler`, `MapFocusController`, collapsible glassmorphic left Control Dock, top-right HUD (`time_ns` badge + Street/Dark/Satellite switcher), directional `L.divIcon` markers rotated by `computeBearingDeg` (pulsing red in restricted zones), Geofence Click Inspector, and Selected Vehicle Telemetry HUD.
- **`frontend/src/components/GeofenceForm.jsx`**: Modal overlay that auto-closes `points` (`[...points, points[0]]`) and calls `createGeofence`.
- **`frontend/src/components/VehiclePanel.jsx`**: Fleet KPI cards, search & vehicle-type filter, registration form, vehicles table, and click-to-inspect details card.
- **`frontend/src/components/AlertPanel.jsx`**: Multi-geofence checklist (`Select All` / `Clear`), optional vehicle selector, `entry|exit|both` selector (calls `configureAlert` in parallel), Live Alerts Feed, and Active Alert Rules table.
- **`frontend/src/components/ViolationHistory.jsx`**: Pure-SVG Entry/Exit split bar and 8-bucket timeline chart, quick time presets (`1h`, `24h`, `7d`, `All`), filters, pagination, and CSV export.

---

### Data & State Flow

1. **Database Persistence (PostgreSQL + PostGIS):**
   - `geofences` stores both `boundary` (for spatial queries) and `coordinates_json` (for fast JSON serialization).
   - `vehicle_locations` is an append-only GPS log.
   - `vehicle_geofence_state` acts as a state cache: `(vehicle_id, geofence_id) -> is_inside`.
   - `violations` records every detected `entry` / `exit` crossing.
2. **Client State (React):**
   - `App.jsx` fetches initial snapshots via REST on mount, then applies incremental real-time updates from `/ws/locations` and `/ws/alerts`.
   - `ViolationHistory.jsx` fetches paginated slices directly from `GET /violations/history` whenever filters or `page` change.

---

### Configuration & Setup Guide

#### 1. Prerequisites
- **Docker & Docker Compose v2+** (recommended for containerized execution)
- *Optional for local development:* Go 1.21+, Node.js 20+, PostgreSQL 16 + PostGIS 3.4

#### 2. Run with Docker Compose
```bash
docker compose up --build -d
```

| Service | Local URL / Address | Notes |
| :--- | :--- | :--- |
| **Frontend UI** | `http://localhost:3002` | Nginx + React SPA |
| **Backend API** | `http://localhost:8082` | Healthcheck: `http://localhost:8082/health` |
| **PostGIS DB** | `localhost:5433` | User: `postgres`, Pass: `postgres`, DB: `geofence_db` |

#### 3. Seed Demo Data
```bash
docker compose exec backend /app/seed --api http://localhost:8080
```

#### 4. Environment Variables

| Component | Variables & Defaults |
| :--- | :--- |
| **Backend** | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `PORT` (`8080`), `LOCATION_RATE_LIMIT` (`30`), `LOCATION_RATE_BURST` (`60`) |
| **Simulator** | `API_URL` (`http://backend:8080`), `INTERVAL_MS` (`2000`), `STEP_METERS` (`35`) |
| **Frontend** *(build-time, optional)* | `VITE_API_URL`, `VITE_WS_URL` |

---

## 4. Level 4: Advanced Engineering Deep Dive

### Core Logic & Algorithms

#### 1. PostGIS Spatial Containment & Coordinate Swapping (`backend/geo/geo.go`)
- **Why swap?** Leaflet and the JSON API use `[latitude, longitude]` (`Y, X`), whereas PostGIS follows OGC planar order `(X, Y) = (longitude, latitude)`.
- **`CreateGeofence`**: `geo.ToWKT(g.Coordinates)` builds `"POLYGON((lng0 lat0, lng1 lat1, ...))"` and inserts `ST_GeomFromText($4, 4326)`.
- **`UpdateVehicleLocation`**: Runs `ST_Contains(g.boundary, ST_SetSRID(ST_MakePoint(lng, lat), 4326))`. Because `boundary` has a GIST index (`idx_geofences_boundary`), PostgreSQL first filters by bounding-box overlap (`&&`) in the R-tree before running exact point-in-polygon math on candidate rows.

#### 2. Transactional State-Transition Diffing (`handlers/location.go` + `geo/geo.go`)
- **Problem:** Sending 100 GPS pings while inside a zone must **not** fire 100 `"entry"` alerts—only boundary crossings should trigger events.
- **Algorithm (`geo.DiffGeofenceStates(previousState, currentIDs)`):**
  - Build `currentSet` from `currentIDs` returned by `ST_Contains`.
  - For each `gID` in `currentIDs`: if `!previousState[gID]`, append to `entries`.
  - For each `gID, wasInside` in `previousState`: if `wasInside && !currentSet[gID]`, append to `exits`.
- **Concurrency Safety:** The entire pipeline (location insert -> `ST_Contains` -> read previous state -> upsert new state -> insert violations -> query alert rules) runs inside `tx, err := db.GetDB().BeginTx(r.Context(), nil)`. `rows.Close()` and `prevRows.Close()` are called explicitly before reusing `tx`. WebSocket broadcasts happen **only after `tx.Commit()` succeeds** so clients never see rolled-back events.

#### 3. Concurrent WebSocket Hubs (`backend/websocket/hub.go`)
- Two isolated hubs (`GlobalHub` for `/ws/alerts`, `LocationHub` for `/ws/locations`) keep strict alert subscribers free from raw GPS noise.
- Each hub runs an event loop (`Run()`) multiplexing `register`, `unregister`, and buffered `broadcast` channels, with `sync.RWMutex` protecting `clients`.
- Each client spawns a lightweight reader goroutine (`conn.ReadMessage()`) to detect TCP/WS close frames and trigger `h.unregister <- conn`.
- Broadcasts run via `go ws.BroadcastAlert(...)` and `go ws.BroadcastLocation(...)` so slow WebSocket writes never add latency to `POST /vehicles/location`'s HTTP response or `time_ns`.

#### 4. OSRM Road-Following Simulator (`simulator/main.go`)
- `buildWaypoints(vehicleIndex, geofences)` computes each geofence's bounding box and places outside waypoints at `center +/- 1.1 * span` at an angle varied by `vehicleIndex * (pi / 3)` so multiple vehicles approach from different directions.
- `fetchOSRMRoute` calls OSRM (`overview=full&geometries=geojson`) to snap waypoints onto real street geometry.
- `resamplePath` walks each road segment, measures geodesic distance via `haversineMeters`, and subdivides into uniform ~35m steps for smooth turns at real intersections.

---

### Design Patterns & Architectural Decisions

- **Dual Storage in `geofences` (`boundary` GEOMETRY + `coordinates_json` JSONB):** Trades a few hundred bytes of extra disk per polygon for zero WKT/GeoJSON parsing overhead on `GET /geofences` and full GIST-indexed speed on `ST_Contains`.
- **Relative Paths + Nginx Reverse Proxy (`nginx.conf` + `api.js`):** Avoids hardcoding `http://localhost:8080` in the frontend bundle so LAN sharing (`http://<LAN-IP>:3002`) and tunnels (`cloudflared` / `ngrok`) work without rebuilding, while still supporting `VITE_API_URL` for split deployments (e.g., Vercel + Render).
- **Pure-SVG Analytics & Custom DivIcons:** Eliminates heavy charting libraries while keeping the History timeline and directional map icons fast and responsive.

---

### Error Handling, Edge Cases & Security

- **Input Validation:** `geo.ValidatePolygon` rejects `< 4` points, non-2-element pairs, `NaN`/`Inf`, out-of-bounds WGS84 coordinates, unclosed rings (`first != last`), and degenerate polygons (`< 3` distinct vertices). `parseVehicleID` / `parseGeofenceID` accept both prefixed (`veh_1`, `geo_1`) and bare integer (`1`) IDs.
- **Rate Limiting:** `POST /vehicles/location` is protected by a per-IP token-bucket limiter (`30 req/s`, burst `60`) with periodic visitor-map cleanup to prevent memory leaks.
- **Current Security Posture:**
  - `cors.AllowAll()` and WebSocket `CheckOrigin: true` are enabled for local/assessment convenience.
  - Endpoints are currently unauthenticated (no JWT/API-key middleware yet).
  - `db/database.go` uses `sslmode=disable` (appropriate for internal Docker networks; cloud Postgres may require `sslmode=require`).
  - All SQL queries use parameterized placeholders (`$1`, `$2`, ...) to prevent SQL injection.

---

### Bottlenecks & Future Improvements

1. **Single-Node In-Memory WebSocket Hub:** Scaling to multiple backend replicas behind a load balancer requires backing `GlobalHub` and `LocationHub` with **Redis Pub/Sub**.
2. **Synchronous DB Writes on `POST /vehicles/location`:** At 10,000+ GPS pings/sec, synchronous Postgres transactions become a bottleneck. Fix: ingest into **Kafka / NATS / Redis Streams**, pre-filter polygons in memory with an R-tree or H3 grid, and partition `vehicle_locations` with **TimescaleDB**.
3. **Pagination on List Endpoints:** `GET /violations/history` is paginated (`limit`/`offset`/`total_count`), whereas `GET /geofences`, `GET /vehicles`, and `GET /alerts` still return all rows.
4. **Error Response `time_ns`:** Success responses include `time_ns`, while `handlers/helpers.go` `writeError` currently omits `time_ns` on 4xx/5xx responses.

---

## 5. Quick Reference & A-to-Z Glossary

### Common Commands

| Task | Command |
| :--- | :--- |
| **Start all services** | `docker compose up --build -d` |
| **Stop all services** | `docker compose down` |
| **Stop & wipe database** | `docker compose down -v` |
| **Seed demo data** | `docker compose exec backend /app/seed --api http://localhost:8080` |
| **View backend logs** | `docker compose logs -f backend` |
| **View simulator logs** | `docker compose logs -f simulator` |
| **Check API health** | `curl http://localhost:8082/health` |
| **Run Go tests (Docker)** | `docker run --rm -v c:/Projects/a3/backend:/app -w /app golang:1.21-alpine go test -v ./...` |
| **Run Go vet** | `cd backend && go vet ./...` |

---

### Common Errors & Fixes

1. **`container name already in use`:** Solved by omitting hardcoded `container_name` in `docker-compose.yml` so Docker Compose namespaces containers as `a3-*`.
2. **Port `3000` / `8080` / `5432` already allocated:** `docker-compose.yml` maps host ports to `3002` (frontend), `8082` (backend), and `5433` (postgis).
3. **Local Windows `npm run build` or `go test` blocked by Application Control:** Run builds and tests inside Linux Docker containers (`docker compose up --build` or `docker run --rm ... golang:1.21-alpine go test ./...`).
4. **Other laptop on Wi-Fi sees "Offline":** Allow inbound TCP port `3002` in Windows Defender Firewall, verify your IPv4 address via `ipconfig`, and hard-refresh (`Ctrl + Shift + R`).
5. **Simulator overwrites manual vehicle clicks:** Switch Tracking Mode from **Auto Sim** to **Manual** in the Map Control Dock.

---

### A-to-Z Glossary

| Term | Definition |
| :--- | :--- |
| **ACID Transaction** | A database unit of work (`BeginTx`/`Commit`) that succeeds completely or rolls back completely, preventing partial updates or race conditions. |
| **CORS** | Cross-Origin Resource Sharing; HTTP headers allowing a browser page on one origin to call an API on another. |
| **GIST Index** | Generalized Search Tree; the spatial R-tree index used by PostGIS to accelerate bounding-box and containment queries. |
| **Goroutine** | A lightweight concurrent execution thread managed by the Go runtime. |
| **Haversine** | Formula calculating the great-circle distance between two latitude/longitude points on a sphere (Earth). |
| **JSONB** | PostgreSQL's binary JSON column type, used to store raw polygon coordinate arrays alongside PostGIS geometry. |
| **OSRM** | Open Source Routing Machine; public routing engine used by the simulator to snap waypoints onto real drivable roads. |
| **PostGIS** | Spatial database extender for PostgreSQL adding geometry types (`Polygon`, `Point`) and functions (`ST_Contains`). |
| **Reverse Proxy** | A server (Nginx here) sitting in front of the backend that forwards client requests transparently. |
| **SRID 4326** | Spatial Reference System Identifier for WGS84 (standard GPS latitude/longitude in degrees). |
| **ST_Contains** | PostGIS spatial predicate returning true if a polygon geometry completely contains a point geometry. |
| **Token Bucket** | Rate-limiting algorithm allowing short bursts up to a capacity while enforcing a steady-state request-per-second cap. |
| **WebSocket** | Full-duplex persistent TCP protocol (upgraded from HTTP via `101 Switching Protocols`) enabling real-time server push. |
| **WKT** | Well-Known Text; human-readable geometry string format such as `POLYGON((lng lat, ...))` consumed by `ST_GeomFromText`. |
