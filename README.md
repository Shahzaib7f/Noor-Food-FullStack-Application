# Noor Food Full-Stack Application

A full-stack grocery storefront and management system built with FastAPI, PostgreSQL,
SQLModel, Alembic, and a responsive HTML, CSS, and JavaScript frontend.

Noor Food supports category browsing, product management, shopping-cart checkout,
customer records, order creation, stock updates, and soft deletion of products.
The web interface is served directly by FastAPI, and interactive API documentation
is available at `/docs`.

## Features

- Browse grocery categories and products
- Create, update, delete, and restore product data through the API
- Manage product images and category images
- Save cart items in the browser
- Create and review customer orders
- Merge repeated checkout lines and update stock atomically
- Preserve product details in order history after catalog deletion
- Restrict order dashboard access to loopback clients

## Project Structure

```text
src/noor_foods_api/
├── main.py
├── config.py
├── database.py
├── models.py
├── crud.py
├── dependencies.py
├── routers/
└── frontend/
alembic/
tests/
README.md
pyproject.toml
uv.lock
```

## Prerequisites

- Python 3.14 or later
- PostgreSQL
- `uv`

## Local Setup

Create a PostgreSQL database and configure `DATABASE_URL` through the environment
or a local `.env` file:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5433/noor_foods
```

Apply database migrations and start the application:

```powershell
uv run alembic upgrade head
uv run uvicorn --app-dir src noor_foods_api.main:app --host 127.0.0.1 --port 8001 --reload
```

Open `http://127.0.0.1:8001/`.

## Application URLs

- Storefront: `http://127.0.0.1:8001/`
- Categories: `http://127.0.0.1:8001/frontend/categories.html`
- Products: `http://127.0.0.1:8001/frontend/products.html`
- Orders: `http://127.0.0.1:8001/frontend/orders.html`
- API documentation: `http://127.0.0.1:8001/docs`

## API Test Suite

```powershell
uv run python -m unittest discover -s tests -v
```

## Security and Deployment

The order dashboard and `/orders` API do not require sign-in for local use.
They are restricted to loopback clients and must not be bound to a public network
interface or deployed without authentication.

No `.env` file, virtual environment, database credentials, or generated cache files
are included in this repository.
