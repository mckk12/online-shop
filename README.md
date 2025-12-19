# 🛒 Simple Online Shop

A simple, educational online shop built with Node.js, Express, EJS, and MongoDB. It demonstrates core e‑commerce concepts (catalog, search, cart, orders, simple auth) with a straightforward architecture easy to understand and extend.

## Overview

This app provides a simple storefront with product listing and search, user registration/login using signed cookies, a per‑user cart, order creation, and a basic admin panel for viewing and managing data.

## Features ✨

- 🧰 Minimal, readable codebase (Express + EJS templates)
- 🛍️ Product listing with name, description, and price
- 🔎 Product search (case‑insensitive by name or description)
- 👤 User registration and login (signed cookies)
- 🔒 Password hashing with `bcrypt`
- 🛠️ Role‑based admin dashboard (users, products, orders)
- 🛒 Add/remove items in cart; place order from cart

## Technology Stack 🧰

- ⚙️ Backend: Node.js + Express
- 🎨 Views: EJS (server‑rendered templates)
- 🗄️ Database: MongoDB (NoSQL) via official `mongodb` driver
- 🍪 Cookies: `cookie-parser` (signed cookies)
- 🔐 Security: `bcrypt` (password hashing)

## Project Structure 🗂️

- `app.js` — Express app, routes, middleware, server
- `base.js` — MongoDB data access (users, products, orders)
- `views/` — EJS templates (`index.ejs`, `login.ejs`, `register.ejs`, `cart.ejs`, `admin.ejs`)

## Prerequisites ✅

- Node.js 18+ recommended
- MongoDB running locally at `mongodb://127.0.0.1:27017`
- Default database: `MainDataBase`
	- Collections: `uzytkownicy`, `produkty`, `zamowienia`

## Installation 🔧

Initialize a Node project and install required packages:

```bash
npm init -y
npm install express ejs cookie-parser mongodb bcrypt
```

## Configuration ⚙️

- Port: `process.env.PORT` (defaults to `10000`)
- Mongo URL: set in `base.js` (`mongodb://127.0.0.1:27017`)
- Database & collections: set in `base.js` (`MainDataBase`) with `uzytkownicy`, `produkty`, `zamowienia`

## Running ▶️

Start the app:

```bash
node app.js
```

Open the app at `http://localhost:10000/` (or your `PORT`).

## Routes 🛤️

- `GET /` — Home (product list, search)
- `GET /search?search=<query>` — Product search
- `GET /login` / `POST /login` — Login
- `GET /register` / `POST /register` — Register
- `GET /logout` — Logout
- `GET /addToCart/:productId` — Add product to user cart
- `GET /koszyk` — View cart
- `GET /usun-z-koszyka/:productId` — Remove product from cart
- `GET /zamow` — Create order from current cart
- Admin:
	- `GET /admin` — Admin dashboard
	- `GET /state/:x` — Admin view filter/state
	- `GET /addProduct?nazwaAdd=<name>&cenaAdd=<price>&opisAdd=<desc>` — Add product
	- `GET /deleteProduct/:productId` — Delete product

## Data Model 📚

- Users (`uzytkownicy`): `{ typ: 'zwykly' | 'admin', haslo: string, nick: string, koszk: string[] }`
- Products (`produkty`): `{ nazwa: string, opis: string, cena: number }`
- Orders (`zamowienia`): `{ user_id: ObjectId, products_ids: string[] }`

## Notes 📝

- Minimal validation and error handling.
- No payment processing.
- Admin creation can be done by inserting a user with `typ: 'admin'` into `uzytkownicy`.

## Future Improvements 🗺️

- Authentication hardening (rate limiting, password policies, session security)
- Payment integration
- Validation and input sanitization
- API endpoints & client‑side enhancements
- `.env` configuration for DB URL and port

## License 📄

Educational use only.
