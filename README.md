# 🅿️ ParkEasy

**A full-stack parking platform for Iraqi cities.** Drivers find a garage near them, book a slot, extend or end their stay and pay from an in-app wallet. Admins approve garages, manage accounts and watch the numbers. Garage owners get their own portal: a live dashboard, every slot at a glance, walk-in cars charged at the exit, a searchable history of every booking, and lot settings with an hourly price, a daily cap and special prices for holidays (reports still to come).

[![Backend](https://github.com/diladev/parkeasy/actions/workflows/backend.yml/badge.svg)](https://github.com/diladev/parkeasy/actions/workflows/backend.yml)
[![Web](https://github.com/diladev/parkeasy/actions/workflows/web.yml/badge.svg)](https://github.com/diladev/parkeasy/actions/workflows/web.yml)
[![Mobile](https://github.com/diladev/parkeasy/actions/workflows/mobile.yml/badge.svg)](https://github.com/diladev/parkeasy/actions/workflows/mobile.yml)
![Flutter](https://img.shields.io/badge/Flutter-Clean%20Architecture%20%2B%20BLoC-02569B?logo=flutter&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3.5-41B883?logo=vuedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![i18n](https://img.shields.io/badge/i18n-English%20%2B%20Kurdish%20(RTL)-1d9e75)
[![Demo video](https://img.shields.io/badge/Demo-Watch%20on%20YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/sU8Djcsdqi0)
## Demo

<p align="center">
  <a href="https://youtu.be/sU8Djcsdqi0">
    <img src="https://img.youtube.com/vi/sU8Djcsdqi0/maxresdefault.jpg" alt="Watch the short ParkEasy demo on YouTube" width="640">
  </a>
  <br>
  <b>▶ Watch the short demo (about 4 min)</b>
  <br>
  <sub>A quick run-through showing the app working end to end. It doesn't cover every feature, so see the screenshots below for the Admin Panel and more.</sub>
</p>

![Admin Panel overview](docs/screenshots/admin-overview.png)

## What's inside

| App | Stack | For |
|---|---|---|
| 📱 [`mobile/`](./mobile) | Flutter · Clean Architecture · BLoC · dartz · get_it · flutter_map | Drivers: find nearby garages on a map, scan a lot's QR sign, book with daily caps and special prices, extend, end early, wallet top-ups, notifications, PDF receipts, help & support, in English or right-to-left Kurdish |
| ⚙️ [`backend/`](./backend) | NestJS 11 · Sequelize · MySQL 8 · Passport JWT · nestjs-i18n · Swagger | One REST API for all apps, with errors and emails translated per request (English / Kurdish) |
| 🖥️ [`web/`](./web) | Vue 3.5 · Vite · TypeScript · Nuxt UI · Pinia · TanStack Query · Zod · vue-i18n | Admin Panel (done) and Garage Portal (sign-in, password reset, dashboard, live slots, walk-ins, bookings and lot settings so far), one app with English and right-to-left Kurdish |

Everything was designed in Figma first (35 mobile screens and 10 dashboard screens) with one shared dark design system.

## Screenshots

| | |
|---|---|
| ![Garages list with status filters](docs/screenshots/admin-garages.png) | ![Garage page with occupancy by level and recent bookings](docs/screenshots/admin-garage-detail.png) |
| **Garages:** search, filter by status, approve in one click | **Garage page:** live occupancy per level, 30-day revenue, recent bookings |
| ![Add garage form, step 3 of 4](docs/screenshots/admin-add-garage.png) | ![User page with stats, vehicles, wallet activity and bookings](docs/screenshots/admin-user-detail.png) |
| **Add garage:** a 4-step form that checks each step before moving on | **User page:** bookings, wallet, vehicles; suspend or send a password reset |
| ![Users list with role filters](docs/screenshots/admin-users.png) | ![Overview in Kurdish, right to left](docs/screenshots/admin-overview-kurdish.png) |
| **Users:** search by name, email or phone (spaces ignored), CSV export | **Kurdish (Sorani):** the whole UI mirrors right to left |

## How it fits together

```mermaid
flowchart LR
  driver["📱 Flutter app<br/>(drivers)"] -->|"HTTPS · JWT"| api
  admin["🖥️ Vue web app<br/>(admins, garage owners)"] -->|"/api · JWT + httpOnly refresh cookie"| api
  api["⚙️ NestJS API"] --> db[("MySQL 8")]
  api -->|"reset codes, receipts"| mail["SMTP"]
  api <-->|"top-ups + signed webhook"| pay["Mock FIB payments<br/>(built in)"]
```

- **One API, three clients.** Roles (`driver`, `garage_owner`, `admin`) decide what each account may do; the permission guard re-reads the role from the database on every admin request, so a demotion or suspension takes effect immediately.
- **Payments:** Stripe isn't available in Iraq, so wallet top-ups go through a built-in stand-in for FIB (First Iraqi Bank) with the same flow as a real provider: a pending payment, approval on another screen, and a signed webhook.

## Engineering highlights

**Security**
- Access tokens live in memory (web) and expire after 15 minutes. Each signed-in device has its own session, so a phone and a browser can be signed in at once. Refresh tokens rotate on every use and are stored only as a hash, so each one works once (a reused one ends that session) and a leaked database can't be used to sign in.
- Passwords are peppered with HMAC-SHA256 before bcrypt, so long passwords keep the pepper inside bcrypt's 72-byte limit.
- CSRF protection uses `Sec-Fetch-Site` checks, the sign-in and password-reset endpoints are rate-limited, and every request body is whitelisted and validated.
- The web app is built to run under a strict Content Security Policy: no inline scripts or styles, icons bundled, no third-party requests.
- Admin CSV exports neutralise spreadsheet formulas (CSV injection).

**Correctness**
- Multi-step writes run in transactions: a booking with its payment, or a garage with its levels, slots and owner account.
- Status changes use conditional updates, so two admins acting at once can't both "win" with stale data.
- Times are handled in Iraq time (UTC+3), not the server's clock.
- The schema changes through numbered, forward-only migrations, which the API runs on start. The first one was checked to build exactly the same tables as the models.
- One pricing engine for app bookings, extensions and walk-ins: every started hour at that day's price, at most the day's cap, with special prices for days like Eid or Newroz. Each booking saves the rules it started with, so a price change later never changes what a parked car pays.

**Kurdish and accessibility**
- Kurdish (Sorani) is supported end to end: the API translates errors and emails from the `x-lang` header, and the web and mobile apps switch to right-to-left.
- In the mobile app, Profile > App language switches every screen at once. The texts are typed (a missing translation doesn't compile), and the bottom tabs, phone numbers, plates and codes keep their left-to-right order.
- Names, phone numbers and amounts stay readable inside RTL text (Unicode isolates); Kurdish month and weekday names are built in, because browsers don't ship them.
- The web app is keyboard-friendly: focus moves to the first field to fix, dialogs trap focus, and the chart has a table for screen readers. Text colours were adjusted to meet WCAG AA contrast.

**Testing and CI** (GitHub Actions, on every push and pull request)

| App | What runs |
|---|---|
| Backend | ESLint + Prettier, build, 148 unit tests (Jest), then API tests against a real MySQL 8 seeded with the demo data |
| Web | oxlint + ESLint (0 warnings), Prettier, `vue-tsc`, 275 component and unit tests (Vitest + MSW), production build |
| Mobile | `flutter analyze`, `flutter test` |

Dependabot keeps dependencies current, and pull requests are checked for newly added vulnerable packages.

## Getting started

**You need:** Node.js 24 LTS (see [`.nvmrc`](./.nvmrc)), Docker, and the Flutter SDK (stable) for the mobile app.

**1. Settings and database**
```bash
git clone https://github.com/diladev/parkeasy.git
cd parkeasy
cp .env.example .env             # then fill in the JWT secrets and PEPPER_SECRET
# a secret:  node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
docker compose up -d db          # MySQL 8 on localhost:3306, using DB_NAME and DB_PASSWORD from .env
```

**2. API** (http://localhost:3001, docs at http://localhost:3001/docs)
```bash
cd backend
npm ci
npm run seed                     # empties the database, builds it, adds demo garages, drivers and bookings
npm run start:dev
```
The database schema comes from migrations in [`backend/src/database/migrations`](./backend/src/database/migrations). The API runs any pending ones when it starts, and each one runs only once per database, so a deploy never has to empty the database. `npm run migrate` runs them by hand, and `npm run migrate -- status` lists the ones still to run. To change the schema, add a new numbered migration instead of editing an old one.

**3. Web app** (Admin Panel at http://localhost:5173/admin, Garage Portal at http://localhost:5173/garage)
```bash
cd web
npm ci
npm run dev                      # /api is proxied to the API on port 3001
```

**4. Mobile app**
```bash
cd mobile
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:3001   # Android emulator
# iOS Simulator: http://127.0.0.1:3001 · real phone: your computer's LAN IP
```
Printable QR signs for the demo garages are in [`docs/demo-qr`](./docs/demo-qr).

### Demo accounts

Every demo account's password is `Demo@1234`.

| Account | Email | Shows |
|---|---|---|
| Admin | `admin@parkeasy.app` | The Admin Panel |
| Driver | `aram@example.com` | An active booking, full history, wallet in use |
| Driver | `lana@example.com` | Two vehicles, unread notifications |
| Driver | `karwan@example.com` | A brand-new account (empty screens) |
| Driver | `hemin@example.com` | A suspended account (sign-in refused) |
| Garage owner | `sardar@example.com` | The Garage Portal: owns City Center and Bakhtiari Plaza, with cars parked without the app |
| Garage owner | `hana@example.com` | The Garage Portal with a garage still waiting for approval |

## Project structure

```
parkeasy/
├── backend/            NestJS API: one module per area (auth, parking, booking, wallet,
│                       payments, notifications, admin-*), Jest tests, e2e tests in test/
├── web/                Vue app: src/app (shell, router, i18n), src/features/<area>
│                       (pages, components, API calls), src/shared (UI kit, helpers)
├── mobile/             Flutter app: lib/core + lib/feature/<area>/{data,domain,presentation}
├── docs/               Screenshots and demo QR signs
├── .github/            CI workflows and Dependabot
└── docker-compose.yml  MySQL for local development
```

## Running the checks locally

```bash
cd backend && npm run lint:check && npm run format:check && npm test && npm run test:e2e   # e2e needs the seeded database
cd web     && npm run lint && npm run format:check && npm run type-check && npm test
cd mobile  && flutter analyze && flutter test
```

## Roadmap

- **Garage Portal:** reports (sign-in, password reset, the dashboard, live slots, walk-ins, bookings and lot settings are done).
- **Admin Panel:** transactions, reports and settings pages; global search and notifications.
- **Mobile:** live GPS location; Kurdish PDF receipts (they need a bundled Arabic-script font).
- **Deployment:** Docker images for the API and web app (nginx with security headers) and a public demo.
