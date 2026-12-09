# ParkSpot

Find and pre-book parking in busy parts of Pune. Drivers see nearby lots on a Google Map with live free-slot counts, book a time window, pay with Razorpay, and get a QR pass with a countdown. Every order is created and verified on the server: the app never decides whether a payment went through.

[![API CI](https://github.com/devMKunal/parkspot/actions/workflows/api.yml/badge.svg)](https://github.com/devMKunal/parkspot/actions/workflows/api.yml)
[![App CI](https://github.com/devMKunal/parkspot/actions/workflows/app.yml/badge.svg)](https://github.com/devMKunal/parkspot/actions/workflows/app.yml)

| Folder | What |
| --- | --- |
| [`app/`](app) | Flutter client (Flutter 3.47.7, BLoC, clean architecture, go_router, get_it) |
| [`api/`](api) | REST API (Node.js 22, TypeScript, Express, MongoDB) |
| [`docs/`](docs) | API contracts: [auth](docs/auth-api.md), [lots](docs/lots-api.md), [bookings](docs/bookings-api.md), [payments](docs/payments-api.md), [active booking](docs/active-booking-api.md) |

## Features

- **Discover:** a location permission rationale, then a map centred on you with clustered lot markers showing free slots. Tapping a lot opens a sheet with price per hour, distance and availability, plus directions in Google Maps.
- **Book and pay:** pick a start time and duration, see the price summary, pay in Razorpay checkout. The server locks a slot for 10 minutes while you pay and releases it if you don't.
- **Active pass:** QR pass with a countdown, simulated check-in, paid extensions and ending early.
- **Trips:** upcoming and past bookings, with rebook.
- **Account:** email and password sign-up and login, session restore on launch, profile and logout.
- **Look:** a playful Material 3 theme (indigo and sunshine yellow, Bricolage Grotesque and Plus Jakarta Sans) with dark mode.

## How payment works

This is the part the design is built around.

```
App                         API                              Razorpay
 │  POST /v1/bookings        │                                  │
 │ ─────────────────────────>│ lock a slot (10 min TTL)         │
 │                           │ create order ───────────────────>│
 │ <──── bookingId, orderId, amount (paise)                     │
 │  open checkout(orderId) ────────────────────────────────────>│
 │ <──── paymentId, signature ──────────────────────────────────│
 │  POST /v1/payments/verify │                                  │
 │ ─────────────────────────>│ check HMAC signature             │
 │                           │ booking → CONFIRMED              │
 │ <──── confirmed booking   │                                  │
 │                           │<── webhook payment.captured ─────│
 │                           │ verify signature, confirm (idempotent)
```

- The client's success callback is never trusted on its own. `/payments/verify` checks the Razorpay signature, and the webhook confirms the booking even if the app crashes mid-flow. Both paths are idempotent, so whichever arrives second is a no-op.
- A payment that lands after the slot lock expired is refunded instead of double-booking the slot.
- Payment providers sit behind a `PaymentGateway` interface; `RazorpayGateway` is the only implementation today.
- Amounts are integers in paise end to end.

## Architecture

**App (`app/`).** Each feature under `lib/features/<feature>/` is split into `data` (dio repositories, DTOs), `domain` (entities and repository interfaces) and `presentation` (BLoCs and screens). Pages get their BLoC from a get_it composition root and wrap a view that tests pump with a mock BLoC. `lib/core/` holds the theme tokens, shared widgets, networking (an auth interceptor that refreshes the access token single-flight), secure token storage and config. Routing is go_router with a pure redirect function driven by the auth status. More in [app/README.md](app/README.md).

**API (`api/`).** `src/modules/<feature>/` holds routes → service → repository for auth, users, lots, bookings and payments. `src/server.ts` is the only place that wires concrete implementations; `createApp(deps)` takes interfaces, so HTTP tests run against in-memory fakes. Lots are GeoJSON points with a 2dsphere index and a `$near` query. More in [api/README.md](api/README.md).

**Auth.** A 15-minute access JWT plus a 30-day refresh token that rotates on every use and is stored hashed. Reusing an old refresh token revokes the whole token family.

## Run it locally

You need Node.js 22, Docker, Flutter 3.47.7, a [Razorpay](https://dashboard.razorpay.com) account in test mode and a Google Maps API key.

### 1. API

```bash
cd api
cp .env.example .env
docker compose up -d      # MongoDB 7 on :27017
npm install
npm run seed              # 20 demo lots in Pune
npm run dev               # http://localhost:3000/health
```

In `.env`, set:

- `JWT_ACCESS_SECRET`: any random string of 32 or more characters (`.env.example` shows a command to generate one).
- `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`: your test-mode keys from Razorpay Dashboard → Account & Settings → API Keys. Booking is disabled while they're empty.
- `RAZORPAY_WEBHOOK_SECRET`: optional locally. To test the webhook, expose the API with a tunnel and add a webhook at `https://<tunnel-host>/v1/webhooks/razorpay` for `payment.authorized`, `payment.captured` and `order.paid`, using the same secret.

`.env` is git-ignored. Never commit real keys.

### 2. App

```bash
cd app
flutter pub get
flutter run --dart-define-from-file=env/dev.json
```

- **Maps key:** put `MAPS_API_KEY=...` in `android/local.properties` and `MAPS_API_KEY = ...` in `ios/Flutter/Secrets.xcconfig` (both git-ignored). [app/README.md](app/README.md#google-maps-keys) has the key restrictions.
- **API host:** the Android emulator reaches the API at `10.0.2.2`, the iOS simulator at `localhost`. For a phone on the same Wi-Fi add `--dart-define=LAN_HOST=<your computer's IP>`.
- **Location:** the seeded lots are in Pune, so set the emulator's location there (`adb emu geo fix 73.8567 18.5204`, or `xcrun simctl location booted set 18.5204,73.8567`).
- **Test payment:** use Razorpay's [test cards or UPI IDs](https://razorpay.com/docs/payments/payments/test-card-details/) in checkout.

## Tests and CI

| | Command |
| --- | --- |
| API | `npm test` (unit and HTTP), `npm run test:int` (repositories against in-memory MongoDB), `npm run typecheck && npm run lint` |
| App | `flutter analyze` (very_good_analysis), `flutter test` (BLoC tests with bloc_test and mocktail, widget tests) |

GitHub Actions runs the API checks on every PR that touches `api/` and the app checks on every PR that touches `app/`.

## Status and roadmap

**Done**

- [x] Project skeleton, theme, shared components, CI
- [x] Lots API with geo query and seed script
- [x] Map home with clustering and lot sheet
- [x] Booking with slot locking
- [x] Razorpay end to end: verify, webhook, idempotency, refunds
- [x] Active booking: QR pass, countdown, check-in, extend, end
- [x] Trips history with rebook, profile

**Next**

- [ ] In-app route polyline and a geofence alert near the lot (directions currently hand off to Google Maps)
- [ ] Demo video and APK download
- [ ] Deployed API

**Stretch**

- [ ] Stripe as a second `PaymentGateway`
- [ ] Owner web dashboard (Flutter Web)
- [ ] Live slot updates over WebSocket
- [ ] EV-charging filter
