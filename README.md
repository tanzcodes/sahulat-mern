# Sahulat Services Platform (FemHack 2026, MWAD-F)

MERN + Socket.IO platform where customers book home and health services, providers manage jobs in real time, and admins run the marketplace.

## AI tools declaration
This project was built with help from an AI coding assistant (Claude by Anthropic). I reviewed the code and can explain it.

## Tech stack
Node.js, Express, MongoDB + Mongoose, JWT, bcryptjs (bcrypt algorithm, pure JS), Socket.IO, Multer (+ optional Cloudinary). Frontend: React + Vite (see `client/`).

## Setup (server)
1. Install Node.js and create a free MongoDB Atlas cluster.
2. `cd server`
3. `npm install`
4. Copy `.env.example` to `.env` and fill `MONGO_URI` and `JWT_SECRET`.
5. `npm run seed` (creates demo users, prints their logins)
6. `npm start` (API on http://localhost:5000)

## Demo accounts (after seed)
| Role | Email | Password |
|---|---|---|
| Admin | admin@sahulat.pk | Admin@12345 |
| Customer | ayesha@sahulat.pk | Password@123 (PKR 20000) |
| Customer | hina@sahulat.pk | Password@123 (PKR 500) |
| Provider (verified plumber) | bilal@sahulat.pk | Password@123 |
| Provider (verified electrician) | zeeshan@sahulat.pk | Password@123 |
| Provider (verified dermatologist) | sana@sahulat.pk | Password@123 |
| Provider (pending) | ahmed@sahulat.pk | Password@123 |

Admin sign-up works only with the `ADMIN_INVITE_CODE` from `.env`.

## How each core task is met
1. **Auth and RBAC**: `routes/auth.js`, `middleware/auth.js` (`protect`, `requireRole`). Ownership is checked in `utils/helpers.js -> canAccessBooking` on every booking route.
2. **Provider management**: `POST /api/providers/apply` (Multer upload), admin verifies or rejects at `PATCH /api/admin/providers/:id/review`. Public list returns only verified providers.
3. **Booking lifecycle**: tracking numbers `SH-2026-0001` from an atomic counter. Allowed status moves are in `config/constants.js`. History lives in its own collection (`BookingHistory`) whose update/delete operations are blocked in the model.
4. **Socket.IO**: JWT checked in `socket.js`. Events: `notification`, `booking:updated`, `wallet:updated`, `provider:status`. Notifications are saved in MongoDB; `GET /api/notifications` gives unread count; read endpoints mark them read.
5. **Wallet**: `POST /api/bookings/:id/pay` needs an `Idempotency-Key` header. A unique index on (customer, key) plus an atomic balance deduction prevents double charges. Receipt: `GET /api/bookings/:id/receipt`.
6. **Admin dashboard API**: `GET /api/admin/stats` (by status, category, area, revenue) and `GET /api/admin/bookings?q=&status=&category=&area=`.

Stretch done on the API side: public tracking page data for QR codes at `GET /api/track/:trackingNo` (limited info only).

## API summary
| Method | Route | Who |
|---|---|---|
| POST | /api/auth/register, /api/auth/login | public |
| GET | /api/auth/me | any logged in |
| GET | /api/providers | public (verified only) |
| POST | /api/providers/apply | provider |
| GET | /api/providers/me | provider |
| GET | /api/bookings/services | any logged in |
| POST | /api/bookings | customer |
| GET | /api/bookings, /api/bookings/:id | owner / assigned provider / admin |
| PATCH | /api/bookings/:id/status | customer (cancel), provider, admin (cancel) |
| POST | /api/bookings/:id/pay | customer |
| GET | /api/bookings/:id/receipt | owner / provider / admin |
| GET | /api/wallet, POST /api/wallet/topup | customer |
| GET/PATCH | /api/notifications, /:id/read, /read-all | owner |
| GET | /api/admin/stats, /api/admin/bookings, /api/admin/providers | admin |
| PATCH | /api/admin/providers/:id/review | admin |
| GET | /api/track/:trackingNo | public |

## Known limitations (honest report)
- Payments are simulated; no real money moves.
- Idempotency: a failed payment (e.g. low balance) replays as failed for the same key; retry with a new key after topping up.
- MongoDB transactions are not used; atomic updates are used instead.
- Provider documents are stored on local disk unless `CLOUDINARY_URL` is set.
- Not done: reviews, CSV/PDF export, availability calendar.
