
---

## 1. System Architecture

### High-level diagram

```mermaid
flowchart TB
  subgraph clients [Clients]
    RN[ReactNative_App]
    Admin[Admin_Web_Dashboard]
  end

  subgraph supabase [Supabase]
    Auth[Auth_Phone_OTP]
    PG[(PostgreSQL_PostGIS)]
    RT[Realtime]
    Storage[Storage_Photos]
    EF[Edge_Functions]
    RLS[Row_Level_Security]
  end

  subgraph external [External Services]
    Mapbox[Mapbox_SDK_API]
    FCM[Firebase_FCM]
    FA[Firebase_Analytics]
  end

  RN --> Auth
  RN --> PG
  RN --> RT
  RN --> Storage
  RN --> EF
  RN --> Mapbox
  RN --> FCM
  RN --> FA

  Admin --> Auth
  Admin --> PG
  Admin --> EF

  Auth --> PG
  EF --> PG
  RLS --> PG
```

### Component responsibilities

| Layer | Technology | Responsibility |
|-------|------------|----------------|
| Mobile | React Native + TypeScript | Discovery map, search, details, crowd reports, reviews, bookmarks, Mapbox navigation deep-link |
| Admin | React (Vite) or Next.js — separate repo or `apps/admin` | CRUD parking spots, moderate crowd reports, seed Chennai data |
| API surface | Supabase PostgREST + RPC + Realtime | CRUD, geo queries, live crowd status on spot detail |
| Business logic | Edge Functions (Deno) | Geo search orchestration, report aggregation, admin-only mutations, analytics ingest |
| Data | PostgreSQL 15+ + PostGIS | Spatial indexes, relational data, materialized occupancy hints |
| Files | Supabase Storage | Parking photos (admin upload; optional user later) |
| Auth | Supabase Auth (phone OTP) | JWT sessions; `profiles` + `user_roles` |
| Maps | Mapbox GL + Directions API | Map tiles, user location, turn-by-turn via external app or in-app |
| Push | FCM via Edge Function or Firebase Admin SDK | Saved-spot alerts (post-MVP hook; schema ready) |
| Analytics | Firebase Analytics + `analytics_events` table | Product metrics + server-side audit |

### Key architectural decisions

1. **Geo queries via PostGIS RPC**, not client-side filtering — meets PRD performance target (&lt;2s nearby search) with `GIST` index on `geography(Point,4326)`.
2. **Crowd intelligence in MVP** = latest report + simple `occupancy_score` (0–100) computed on insert (Edge Function or DB trigger); no ML until Phase 5.
3. **Admin dashboard is a separate web app** sharing the same Supabase project — avoids shipping admin UI in the mobile binary.
4. **Realtime scope (MVP)**: subscribe to `crowd_reports` for a single `parking_spot_id` on detail screen only — limits connection load at 10k users.
5. **Mapbox token** in mobile via env + restricted URL/bundle scopes; never expose service role key on client.

### Authentication flow

```mermaid
sequenceDiagram
  participant App as ReactNative
  participant Auth as SupabaseAuth
  participant DB as PostgreSQL

  App->>Auth: signInWithOtp(phone)
  Auth->>App: SMS OTP
  App->>Auth: verifyOtp
  Auth->>App: JWT access + refresh
  App->>DB: upsert profiles on first login
  Note over DB: RLS uses auth.uid()
```

### Security model (summary)

- **Roles**: `user`, `admin` (stored in `user_roles`; admins assigned manually).
- **RLS**: Public read on active `parking_spots`; authenticated insert on `crowd_reports`, `reviews`, `saved_parking`; users update own `profiles`; admins bypass via `is_admin()` security definer function.
- **Service role**: Edge Functions + admin CI only; never in mobile bundle.
- **Audit**: `analytics_events` + optional `admin_audit_log` for spot mutations.

### Deployment architecture

| Artifact | Host |
|----------|------|
| Supabase project | `ap-south-1` (Mumbai) — lowest latency to Chennai |
| DB migrations | `supabase/migrations/` in repo, applied via Supabase CLI |
| Edge Functions | Supabase Edge (Deno) |
| Mobile | EAS Build (Expo) or bare RN + Fastlane → Play Store / TestFlight |
| Admin web | Vercel or Supabase Hosting |
| Secrets | Supabase Vault + EAS secrets + GitHub Actions env |

---

## 2. PostgreSQL + PostGIS Schema

### Extensions

```sql
create extension if not exists postgis;
create extension if not exists "uuid-ossp";
```

### Enums

```sql
create type parking_type as enum (
  'street', 'lot', 'mall', 'metro', 'railway', 'office', 'residential', 'other'
);
create type vehicle_type as enum ('bike', 'car', 'both');
create type crowd_status as enum (
  'available', 'few_slots', 'full', 'closed', 'unsafe', 'incorrect_info'
);
create type app_role as enum ('user', 'admin');
```

### Core tables

**`profiles`** (1:1 with `auth.users`)

| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | FK → `auth.users(id)` ON DELETE CASCADE |
| display_name | text | |
| phone | text | denormalized from auth |
| avatar_url | text | Storage path |
| preferred_vehicle | vehicle_type | default `both` |
| created_at, updated_at | timestamptz | |

**`user_roles`**

| user_id | role | PK (user_id, role) |

**`parking_spots`**

| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | default `gen_random_uuid()` |
| name | text NOT NULL | |
| description | text | |
| address | text NOT NULL | |
| location | geography(Point,4326) NOT NULL | from lat/lng |
| parking_type | parking_type NOT NULL | |
| vehicle_type | vehicle_type NOT NULL | |
| bike_capacity_estimate | int | check &gt;= 0 |
| car_capacity_estimate | int | check &gt;= 0 |
| operating_hours | jsonb | e.g. `{ "mon": "06:00-22:00", ... }` |
| parking_cost | text | free-form ("₹20/hr") for MVP |
| payment_methods | text[] | |
| covered_parking, cctv_available, security_guard_available, lighting_available | boolean | |
| photos | text[] | Storage URLs |
| average_rating | numeric(3,2) | maintained by trigger |
| review_count | int | maintained by trigger |
| occupancy_score | smallint | 0–100, from latest crowd reports |
| crowd_confidence_score | smallint | 0–100, report count decay |
| is_active | boolean | default true (soft delete) |
| created_by | uuid | admin who created |
| created_at, updated_at | timestamptz | |

Indexes:

```sql
create index parking_spots_location_gix on parking_spots using gist (location);
create index parking_spots_type_idx on parking_spots (parking_type) where is_active;
create index parking_spots_vehicle_idx on parking_spots (vehicle_type) where is_active;
```

**`crowd_reports`**

| Column | Type |
|--------|------|
| id | uuid PK |
| parking_spot_id | uuid FK → parking_spots |
| user_id | uuid FK → profiles |
| status | crowd_status |
| note | text optional |
| created_at | timestamptz |

Index: `(parking_spot_id, created_at desc)` for latest report.

**`reviews`**

| id, parking_spot_id, user_id, rating (1–5), body, created_at, updated_at |
| Unique: `(parking_spot_id, user_id)` — one review per user per spot |

**`saved_parking`**

| user_id, parking_spot_id, created_at | PK (user_id, parking_spot_id) |

**`notifications`**

| id, user_id, title, body, data jsonb, read_at, created_at |

**`analytics_events`**

| id, user_id nullable, event_name, properties jsonb, created_at |

Event names (MVP): `parking_search`, `parking_view`, `navigation_start`, `crowd_report_submit`, `review_submit`, `spot_save`.

**`admin_audit_log`** (recommended)

| id, admin_id, action, entity_type, entity_id, payload jsonb, created_at |

### Spatial RPC (primary search API)

```sql
create or replace function nearby_parking(
  p_lat double precision,
  p_lng double precision,
  p_radius_m integer default 2000,
  p_vehicle vehicle_type default null,
  p_types parking_type[] default null,
  p_limit int default 50
)
returns setof parking_spots
language sql stable
as $$
  select ps.*
  from parking_spots ps
  where ps.is_active
    and st_dwithin(
      ps.location,
      st_setsrid(st_makepoint(p_lng, p_lat), 4326)::geography,
      p_radius_m
    )
    and (p_vehicle is null or ps.vehicle_type in (p_vehicle, 'both'))
    and (p_types is null or ps.parking_type = any(p_types))
  order by ps.location <-> st_setsrid(st_makepoint(p_lng, p_lat), 4326)::geography
  limit p_limit;
$$;
```

### Triggers (MVP)

- On `reviews` INSERT/UPDATE/DELETE → recalc `average_rating`, `review_count` on `parking_spots`.
- On `crowd_reports` INSERT → update `occupancy_score`, `crowd_confidence_score` on parent spot (simple mapping: available=90, few_slots=50, full=10, closed=0, unsafe unchanged).

### Future-ready tables (create empty or defer migrations)

- `owners`, `rental_listings`, `bookings`, `payments`, `verification_documents` — stub in Phase 4 only.

---

## 3. API Specification

Supabase exposes **PostgREST** at `{SUPABASE_URL}/rest/v1`. Mobile uses `@supabase/supabase-js`. Custom logic via **RPC** and **Edge Functions**.

### Auth

| Method | Endpoint | Body / params |
|--------|----------|----------------|
| POST | Supabase Auth `signInWithOtp` | `{ phone, options: { channel: 'sms' } }` |
| POST | `verifyOtp` | `{ phone, token, type: 'sms' }` |
| POST | `signOut` | — |
| GET | `getUser` | JWT in header |

### Profiles

| Op | Table/RPC | Auth | Notes |
|----|-----------|------|-------|
| GET | `profiles?id=eq.{uid}` | User | Own profile |
| PATCH | `profiles` | User | `display_name`, `preferred_vehicle`, `avatar_url` |

### Parking discovery

| Op | RPC / Table | Auth | Request |
|----|-------------|------|---------|
| POST RPC | `nearby_parking` | Optional* | `{ p_lat, p_lng, p_radius_m?, p_vehicle?, p_types?, p_limit? }` |
| GET | `parking_spots?id=eq.{id}` | Public | Single detail |
| GET | `parking_spots` + `ilike` on name/address | Public | Text search: `or=(name.ilike.*q*,address.ilike.*q*)` |

\*Anonymous browse optional; PRD implies login for reports — recommend **require auth** for writes only, allow anonymous read for discovery funnel.

### Crowd reports

| Op | Table | Auth |
|----|-------|------|
| POST | `crowd_reports` | User | `{ parking_spot_id, status, note? }` |
| GET | `crowd_reports?parking_spot_id=eq.{id}&order=created_at.desc&limit=20` | Public |

**Realtime channel**: `postgres_changes` on `crowd_reports` filter `parking_spot_id=eq.{id}`.

### Reviews

| Op | Table | Auth |
|----|-------|------|
| POST | `reviews` | User | `{ parking_spot_id, rating, body? }` |
| GET | `reviews?parking_spot_id=eq.{id}&order=created_at.desc` | Public |
| PATCH | `reviews` | User | own row only (RLS) |

### Saved parking

| Op | Table | Auth |
|----|-------|------|
| POST | `saved_parking` | User | `{ parking_spot_id }` |
| DELETE | `saved_parking?user_id=eq.{uid}&parking_spot_id=eq.{id}` | User |
| GET | `saved_parking` + embed `parking_spots` | User | `select=*,parking_spots(*)` |

### Storage

| Bucket | Path pattern | Policy |
|--------|--------------|--------|
| `parking-photos` | `{spot_id}/{filename}` | Public read; admin write |
| `avatars` | `{user_id}/{filename}` | User read/write own |

Upload: `supabase.storage.from('parking-photos').upload(...)`

### Edge Functions (REST via `/functions/v1/`)

| Function | Method | Auth | Purpose |
|----------|--------|------|---------|
| `submit-crowd-report` | POST | JWT | Rate-limit (e.g. 1 report / spot / 15 min / user), validate spot active |
| `admin-parking` | POST/PATCH/DELETE | JWT + admin | Create/update/deactivate spots with lat/lng → geography |
| `aggregate-analytics` | POST | JWT optional | Batch client events to `analytics_events` |
| `send-notification` | POST | service | FCM (Phase 1.5) |

**Example: admin create spot**

```json
POST /functions/v1/admin-parking
Authorization: Bearer {jwt}
{
  "action": "create",
  "spot": {
    "name": "T Nagar Multi-level",
    "address": "...",
    "latitude": 13.0418,
    "longitude": 80.2341,
    "parking_type": "mall",
    "vehicle_type": "both",
    "bike_capacity_estimate": 200,
    "car_capacity_estimate": 150,
    ...
  }
}
```

### Navigation (client-side)

Not a backend API — app opens Mapbox Navigation SDK or deep link:

`mapbox://directions?destination={lng},{lat}` or `@rnmapbox/maps` + Directions API.

Log server event: `analytics_events` with `event_name: navigation_start`.

### Error contract

Standard PostgREST errors; Edge Functions return:

```json
{ "error": { "code": "RATE_LIMITED", "message": "..." } }
```

HTTP: 400 validation, 401 unauthenticated, 403 forbidden, 429 rate limit.

---

## 4. React Native Folder Structure

Recommended: **Expo (managed workflow)** + TypeScript + feature-sliced layout.

```
parking-finder/
├── app/                          # Expo Router screens
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── verify-otp.tsx
│   ├── (tabs)/
│   │   ├── index.tsx             # Map discovery home
│   │   ├── search.tsx
│   │   ├── saved.tsx
│   │   └── profile.tsx
│   ├── parking/
│   │   └── [id].tsx              # Detail + reports + reviews
│   └── _layout.tsx
├── src/
│   ├── components/
│   │   ├── ui/                   # Button, Card, Chip, Sheet
│   │   ├── map/                  # ParkingMap, SpotMarker, UserLocation
│   │   └── parking/              # SpotCard, FilterBar, CrowdStatusBadge
│   ├── features/
│   │   ├── auth/
│   │   │   ├── hooks/useAuth.ts
│   │   │   └── services/authService.ts
│   │   ├── discovery/
│   │   │   ├── hooks/useNearbyParking.ts
│   │   │   └── services/parkingService.ts
│   │   ├── crowd/
│   │   │   └── components/ReportStatusSheet.tsx
│   │   ├── reviews/
│   │   ├── saved/
│   │   └── navigation/
│   │       └── mapboxNavigation.ts
│   ├── lib/
│   │   ├── supabase.ts
│   │   ├── queryClient.ts        # TanStack Query
│   │   └── firebase.ts           # Analytics + FCM setup
│   ├── hooks/
│   │   ├── useLocation.ts
│   │   └── useRealtimeCrowd.ts
│   ├── types/
│   │   ├── database.ts           # supabase gen types
│   │   └── parking.ts
│   ├── constants/
│   │   ├── filters.ts
│   │   └── map.ts
│   └── utils/
│       ├── geo.ts
│       └── format.ts
├── assets/
├── supabase/                     # migrations, functions (monorepo)
├── app.config.ts
├── .env.example
└── package.json
```

**Key libraries**: `expo-router`, `@supabase/supabase-js`, `@tanstack/react-query`, `@rnmapbox/maps`, `expo-location`, `react-native-reanimated`, `@react-native-firebase/app` + `analytics` + `messaging`.

**State**: TanStack Query for server state; React Context or Zustand for ephemeral UI (filters, map region).

---

## 5. Supabase Setup Plan

### Phase A — Project bootstrap (Day 1)

1. Create Supabase project in **Mumbai (`ap-south-1`)**.
2. Enable **Phone** auth provider; configure SMS (Twilio/MessageBird) with India sender.
3. Install CLI: `supabase init` → link project.
4. Run migration: PostGIS + enums + tables + indexes + RLS policies + RPC `nearby_parking`.
5. Generate types: `supabase gen types typescript --local > src/types/database.ts`.

### Phase B — Security (Day 2)

1. Enable RLS on all tables.
2. Create `is_admin()` security definer function reading `user_roles`.
3. Policies:
   - `parking_spots`: SELECT if `is_active`; INSERT/UPDATE/DELETE if `is_admin()`.
   - `crowd_reports`: INSERT authenticated; SELECT all.
   - `reviews`: INSERT/UPDATE own; SELECT all.
   - `saved_parking`: ALL own rows only.
   - `profiles`: SELECT public minimal fields; UPDATE own.
4. Revoke direct INSERT on `parking_spots` from `authenticated` (force admin Edge Function).

### Phase C — Storage (Day 2)

1. Buckets: `parking-photos`, `avatars`.
2. Policies: public read parking photos; authenticated upload avatars to own folder.

### Phase D — Edge Functions (Week 2)

1. `admin-parking` — validate admin JWT, write geography.
2. `submit-crowd-report` — rate limiting via `report_rate_limits` table or Redis (Upstash optional later).
3. Deploy: `supabase functions deploy`.

### Phase E — Realtime (Week 3)

1. Enable replication for `crowd_reports` on spot detail.
2. Publication: `supabase_realtime` add table.

### Phase F — Seed data (Week 4)

1. SQL seed or CSV import: 50–100 Chennai spots (T Nagar, Anna Nagar, Velachery, major malls/metro).
2. Assign founder account `admin` role in `user_roles`.

### Phase G — CI/CD

1. GitHub Actions: `supabase db push` on main (with approval).
2. Secrets: `SUPABASE_ACCESS_TOKEN`, service role for seeds only in CI.

### Environment variables

| Variable | Where |
|----------|-------|
| `EXPO_PUBLIC_SUPABASE_URL` | Mobile |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Mobile |
| `EXPO_PUBLIC_MAPBOX_TOKEN` | Mobile |
| `SUPABASE_SERVICE_ROLE_KEY` | Edge Functions / CI only |
| Firebase `google-services.json` / `GoogleService-Info.plist` | Mobile |

---

## 6. MVP Implementation Roadmap

### Sprint 0 — Foundation (Week 1)

- Repo: monorepo `parking-finder` (mobile + `supabase/` + optional `apps/admin`).
- Supabase project + migrations + RLS + `nearby_parking` RPC.
- Expo app scaffold, Supabase client, env wiring.
- **Exit**: CLI can call `nearby_parking` from SQL; empty app boots.

### Sprint 1 — Auth & profile (Week 2)

- Phone OTP screens (login → verify).
- `profiles` upsert on first session.
- Profile tab (name, vehicle preference).
- **Exit**: Authenticated user with JWT.

### Sprint 2 — Discovery map (Week 3–4)

- Mapbox map centered on Chennai / user GPS.
- `useNearbyParking` + markers + bottom sheet list.
- Filters: `parking_type`, `vehicle_type`.
- Text search on name/address.
- **Exit**: &lt;2s nearby query in Chennai test coords.

### Sprint 3 — Parking detail (Week 5)

- Detail screen: photos carousel, attributes, hours, cost, safety chips.
- Open Mapbox navigation + log `navigation_start`.
- **Exit**: End-to-end discover → navigate.

### Sprint 4 — Crowd reporting (Week 6)

- Report bottom sheet (6 statuses).
- Edge Function rate limit + trigger occupancy update.
- Realtime badge on detail screen.
- **Exit**: Report visible to other users within seconds.

### Sprint 5 — Reviews & saved (Week 7)

- Star rating + review list + submit.
- Bookmark tab with embedded spots.
- **Exit**: PRD social + retention features complete on mobile.

### Sprint 6 — Admin dashboard (Week 8)

- Minimal admin web: list/create/edit/deactivate spots, photo upload, report queue (approve/hide incorrect).
- **Exit**: Team can operate Chennai catalog without SQL.

### Sprint 7 — Polish & launch prep (Week 9–10)

- Firebase Analytics events aligned to PRD metrics.
- FCM token registration (optional MVP: welcome only).
- Error boundaries, offline messaging, performance pass.
- Beta: TestFlight + Play internal testing.
- Seed 100+ Chennai spots; manual QA in target neighborhoods.

### Post-MVP (aligned to PRD phases)

| Phase | Timeline | Focus |
|-------|----------|-------|
| Phase 2 | +4–6 weeks | Occupancy history, popularity dashboards, report weighting |
| Phase 3 | +8 weeks | Geofence dwell/exit (background location + Edge aggregation) |
| Phase 4 | +12 weeks | Owners, listings, bookings, Razorpay |
| Phase 5 | +16 weeks | Python ML pipeline, prediction API |

### MVP success checklist (from PRD §14)

Instrument: DAU/MAU, search count, navigation launches, crowd reports, saves, retention (D1/D7).

---

## Deliverables after plan approval

1. `supabase/migrations/001_initial_schema.sql` — full DDL
2. `supabase/functions/` — admin + crowd report
3. Expo app per folder structure above
4. `apps/admin` — CRUD + moderation
5. `docs/api.md` — OpenAPI-style supplement if desired
6. Chennai seed dataset

No application code should be generated until you approve this architecture.
