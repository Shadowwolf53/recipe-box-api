# Refactor plan: split app.py

## Target layout

- wsgi.py
- requirements.txt
- .env
- .env.example
- instance/
  - recipes.db
- app/
  - __init__.py  (package marker)
  - config.py    (configuration settings)
  - db.py        (DB connection & queries)
  - routes/
    - __init__.py
    - recipes.py (recipe endpoints)
    - auth.py    (auth endpoints, if your app has them)
    - errors.py  (error handlers / shared error responses)

## Responsibilities in current app.py

I see 5 distinct responsibility types in app.py:

1. Transport / HTTP layer (routes, request parsing, status codes, responses)
2. Domain / business logic (validation rules like required fields)
3. Persistence & external I/O (SQLite connection setup and queries)
4. Security / auth helpers (password hashing, token verification, admin checks)
5. App wiring & cross-cutting concerns (config/env loading, error handlers)

_Total responsibility types: 5_

## Public contract acceptance list (current behavior)

1. POST /register with valid username/password -> 201, creates user account and returns user info (without password hash)
2. POST /login with valid credentials -> 200, returns a valid auth token
3. POST /login with wrong password -> 401, rejects login with an error message
4. GET /recipes without a token -> 401, rejects unauthenticated request
5. GET /recipes with valid token -> 200, returns list of recipes
6. POST /recipes with valid token and required fields (e.g., title) -> 201, creates recipe and returns the created record
7. POST /recipes with valid token and missing title -> 400, returns validation error
8. PUT /recipes/<id> with valid token -> 200, updates the recipe and returns updated data
9. DELETE /recipes/<id> with valid admin token -> 200 (or 204), deletes the recipe
10. DELETE /recipes/<id> with non-admin token -> 403, blocks access (admin-only)

_Total acceptance items: 10_