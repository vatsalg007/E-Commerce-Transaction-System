# E-Commerce Transaction System

A backend-only REST API for an online store, built to get money and stock **exactly right under concurrent load**: no overselling, no double charges, no lost updates.

**Stack:** Python 3.12, Flask, PostgreSQL, SQLAlchemy, JWT (Flask-JWT-Extended), bcrypt, Gunicorn, Render.

**API docs:** every endpoint can be tried in the browser at `/docs` (Swagger UI). The raw OpenAPI spec is at `/openapi.json`.

**Demo video:** [4-minute walkthrough of the API running on Render](docs/demo.mp4): register, log in, top up, check out, then a retried checkout that is replayed instead of charged twice.

> The live demo ran on Render's free tier, whose database expires after 30 days, so the link is not kept up. Run it locally (below) or deploy your own with the included `render.yaml`.

## What it does

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | none | Checks the app and the database connection |
| POST | `/auth/register` | none | Create an account |
| POST | `/auth/login` | none | Get a JWT (valid 1 hour) |
| GET | `/auth/me` | user | Own profile and wallet balance |
| GET | `/products` | none | List products |
| GET | `/products/<id>` | none | One product |
| POST | `/products` | admin | Create a product |
| POST | `/wallet/topup` | user | Add money to the wallet |
| POST | `/checkout` | user | Buy items (needs an `Idempotency-Key` header) |
| GET | `/orders` | user | Own order history |

## Database (5 tables)

- `users`: email (unique), bcrypt hash, `wallet_balance`, `is_admin`. `CHECK (wallet_balance >= 0)`.
- `products`: name, price, stock. `CHECK (price > 0)`, `CHECK (stock >= 0)`.
- `orders`: user, total, time.
- `order_items`: order, product, quantity, and the `unit_price` paid at that moment.
- `idempotency_keys`: per-user key, a hash of the request, and the stored response. `UNIQUE (user_id, idempotency_key)`.

Money is `NUMERIC(12,2)`, never a float.

## Design decisions

- **The database is the source of truth, not Python.** Stock and wallet checks are single guarded statements: `UPDATE products SET stock = stock - :q WHERE id = :id AND stock >= :q`. If no row changes, the purchase is refused. Two buyers cannot both take the last unit, because Postgres locks the row while the first update runs.
- **CHECK constraints as a second line of defence.** Even a bug in the code cannot push stock or a wallet below zero.
- **One transaction per checkout.** Stock, wallet charge, order and order items commit together or not at all.
- **No deadlocks.** Checkout locks product rows in ascending id order, so two carts that overlap never wait on each other in a circle.
- **Price confirmation.** The client sends `expected_total`. If the price changed since they looked, checkout returns 409 instead of charging a different amount.
- **Idempotent checkout.** The `Idempotency-Key` is claimed with `INSERT ... ON CONFLICT DO NOTHING`. A retry, or 20 simultaneous duplicates, gives exactly one order and one charge; the repeat gets the stored response with an `Idempotent-Replayed: true` header. The same key with a different cart returns 422. Definitive failures (for example "insufficient stock") are stored and replayed; temporary errors roll everything back and store nothing, so a retry can still succeed.
- **Security.** bcrypt password hashing (72-byte limit handled), JWT with a 1-hour expiry, admin-only product creation, input validation on every endpoint, consistent JSON errors.
- **Server.** Gunicorn (2 worker processes x 8 threads) in production; Flask's built-in server is for development only.

## Run it locally

You need Python 3.12 and PostgreSQL.

```powershell
git clone https://github.com/vatsalg007/E-Commerce-Transaction-System.git
cd E-Commerce-Transaction-System
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create an empty database, then a `.env` file in the project root:

```
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/DBNAME
JWT_SECRET_KEY=any-long-random-string
```

Create the tables and start the server:

```powershell
python init_db.py
python run.py
```

The API is at http://localhost:5000 and the docs at http://localhost:5000/docs.
To create an admin, register a user, then in SQL: `UPDATE users SET is_admin = true WHERE email = '...';`

## Tests

`tests/stress_test.py` is a concurrency test that runs against a live server. It needs `ADMIN_EMAIL` and `ADMIN_PASSWORD` (an existing admin) in `.env`, and optionally `BASE_URL`.

```powershell
python tests/stress_test.py        # all scenarios
python tests/stress_test.py C D    # chosen scenarios only
```

| Scenario | What it proves | Result |
|---|---|---|
| A | 100 buyers, 10 units in stock: exactly 10 orders, stock ends at 0, never negative | Passed (local) |
| B | One user, wallet covers only 5 purchases, fires 100 simultaneous checkouts: exactly 5 succeed, balance ends at exactly 0.00, the other 95 release their stock | Passed (local) |
| C | 20 simultaneous submissions with the same key: 1 order, 1 charge | Passed (local and on Render) |
| D | A failed checkout is stored under its key and replayed | Passed (local and on Render) |

Scenarios A and B were not run against Render: the free tier dropped the 100-connection burst before it reached the app. The guarantees live in Postgres, so the local results carry over.

## Deploy on Render

1. Push the repo to GitHub.
2. In Render: **New > Blueprint**, pick the repo. `render.yaml` creates the web service and the Postgres database, wires `DATABASE_URL` and generates `JWT_SECRET_KEY`.
3. Create the tables once, from your laptop, using the database's **External** URL:
   ```powershell
   $env:DATABASE_URL = 'the-external-url'
   python init_db.py
   ```
4. Open `https://<your-service>.onrender.com/docs`.

Idempotency keys older than 24 hours can be removed with `python cleanup_keys.py` (run it by hand or as a scheduled job).

## Limits

- Payments are simulated with a wallet balance; there is no real payment provider.
- No frontend: the API is the product.
- Free Render services sleep after 15 minutes idle (about a minute to wake).
