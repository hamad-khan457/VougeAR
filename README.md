# VougeAR — AI Virtual Try-On Fashion Store

A full-stack fashion e-commerce system with an **AI virtual try-on**: a shopper uploads a photo of themselves, picks a garment, and sees it rendered on their own body before buying.

The project has three parts that share one REST API:

| Part | What it is | Stack |
|---|---|---|
| `frontend/` | Shopper mobile app (18 screens) | Flutter · Provider · Dio · flutter_stripe |
| `backend/` | REST API (~80 endpoints) | Node.js · Express 5 · TypeScript · Zod · MySQL · AWS S3 · Stripe |
| `web/` | Admin panel | React 19 · TypeScript · Vite · MUI · React Query · Recharts |

## Features

**Shopper app**
- Sign up / log in, profile and saved addresses
- Browse by category, search, product details with variants
- Wishlist and cart
- Checkout with coupons and **Stripe card payments** (PaymentIntent created and verified on the server)
- Order history and cancellation
- **Virtual try-on**: onboarding, photo upload, generation, result screen and history

**Admin panel**
- Dashboard with revenue, orders, top products and recent orders
- Products, variants, stock and product media (images uploaded straight to S3 with presigned URLs)
- Categories, coupons (with usage tracking), orders (status updates) and users (block/unblock)

## How the virtual try-on works

1. The app asks the API for an upload URL and uploads the user's photo.
2. `POST /api/v1/users/vton/generate` sends the user image and the product image to the **LightX AI Virtual Outfit Try-On API** and stores a job with status `processing` (the API answers `202 Accepted`).
3. The app polls `GET /api/v1/users/vton/status/:vtonId` until the result image is ready, then shows it.
4. Every try-on is saved, so the user can browse their history.

## Backend design

- **Layered structure:** `routes → zod validation middleware → controllers → utils/db`
- **Auth:** JWT (HTTP-only cookie or `Bearer` header), with separate user and admin auth middleware
- **Validation:** every request body, query and params checked with Zod schemas
- **Errors:** async handler wrapper plus one global error handler
- **Storage:** AWS S3 presigned uploads for product media and try-on images
- **Payments:** Stripe PaymentIntents, verified server-side before an order is confirmed

API groups (all under `/api/v1`): `users/auth`, `users/profile`, `users/addresses`, `users/wishlist`, `users/cart`, `users/orders`, `users/payments`, `users/coupons`, `users/vton`, `products`, `categories`, and `admin/*` (auth, products, media, categories, orders, users, coupons, analytics).

Full endpoint reference: [`backend/USER_API_DOCUMENTATION.md`](backend/USER_API_DOCUMENTATION.md) · Detailed write-up: [`TECHNICAL_REPORT.md`](TECHNICAL_REPORT.md)

## Running it locally

**Requirements:** Node.js 18+, MySQL 8, Flutter 3.9+, a Stripe test key, an AWS S3 bucket and a LightX API key.

```bash
# 1. Database
mysql -u root -p < backend/new_schema.sql
mysql -u root -p < backend/checkout_schema.sql
mysql -u root -p < backend/vton_schema.sql
mysql -u root -p < backend/new_schema_seed.sql   # optional sample data

# 2. API (http://localhost:4000)
cd backend
npm install
# create .env with DB, JWT, STRIPE, AWS and LIGHTX_API_KEY values
npm run dev

# 3. Admin panel (http://localhost:5173)
cd ../web
npm install
cp .env.example .env
npm run dev

# 4. Mobile app
cd ../frontend
flutter pub get
flutter run
```

## Screenshots

_Coming soon._

## Author

**Hamad Khan** — [GitHub](https://github.com/hamad-khan457) · [LinkedIn](https://www.linkedin.com/in/hamad-khan-6011132a5)
