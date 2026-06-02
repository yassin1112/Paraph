# PARAPHARMASI

Parapharmacy store — **HTML + CSS + JavaScript** frontend with **Express + MongoDB** backend.

## Requirements

- [Node.js](https://nodejs.org/) 18+
- [MongoDB](https://www.mongodb.com/try/download/community) running locally, or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) connection string

## Setup

```bash
cd C:\Users\Dell\Desktop\PARAPHARMASI
npm install
copy .env.example .env
```

Edit `.env`:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/parapharmasi
JWT_SECRET=your-secret-key
PORT=3000
```

Seed the database (first time only):

```bash
npm run seed
```

Start the server:

```bash
npm start
```

Open: **http://localhost:3000**

## MongoDB Atlas troubleshooting

| Error | What to do |
|--------|------------|
| `querySrv ECONNREFUSED` | DNS cannot resolve Atlas. Run `npm run seed` again (app uses 8.8.8.8 for SRV), or set Windows DNS to **8.8.8.8** / **8.8.4.4**, or paste Atlas **Standard** `mongodb://…` URI into `.env` |
| `ECONNREFUSED 127.0.0.1:27017` | Local MongoDB is not running — use Atlas or install MongoDB locally |
| Authentication failed | Check username/password in `.env`; URL-encode special characters in the password |

Atlas checklist: **Network Access** (your IP), **Database Access** user, URI ends with **`/parapharmasi`** (or your DB name).

## Demo accounts

| Role | Email | Password |
|------|--------|----------|
| Admin | paraadmin@gmail.com | admin@para |
| Client | client@parapharmasi.com | Client@12345 |

Reset admin only: `npm run seed:admin`

## Features

- EN / FR / AR languages + dark mode
- Products, cart, **guest checkout** (no login required)
- Checkout: 8 TND delivery, TND payment, order confirmation page
- **Password reset** via `forgot-password.html` (link shown after request when MongoDB is running)
- Admin: products, stock, orders (refresh + guest badge), users
- **MongoDB** stores users, products, orders, stock movements

## Guest checkout

1. Add products to cart → **Checkout**
2. Fill name, phone, email, address — no account needed
3. After payment confirmation you land on `order-success.html` with order details
4. Admin sees the order under **Admin → Orders** (click refresh if needed)

## Password reset

1. Open **Login** → **Forgot password?** (or `forgot-password.html`)
2. Enter your account email
3. In development, the reset link is shown on screen (valid 1 hour)
4. Set a new password on `reset-password.html`, then log in

## API (prefix `/api`)

- `POST /auth/register` · `POST /auth/login` · `GET /auth/me`
- `POST /auth/forgot-password` · `POST /auth/reset-password`
- `GET /categories` · `GET /products`
- `POST /orders` (guest or logged-in) · `GET /orders/track?orderId&email`
- `GET /orders` · `GET /orders/all` (admin)
- `GET /users` (admin) · `POST /stock/adjust` (admin)

Cart stays in the browser; everything else is in MongoDB.
