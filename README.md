[README.md](https://github.com/user-attachments/files/36268848/README.md)
# EasePharma

A web platform for finding, comparing and ordering medicines across nearby pharmacies, with a separate administration side for inventory, orders and customer support.

**Software engineering coursework** · Status: complete (final phase submitted December 2025)

---

## Problem

Customers looking for a specific medicine often call or visit several pharmacies to find one that has it in stock and at what price. EasePharma puts stock and prices from several pharmacies behind one search, lets the customer order, and gives pharmacy staff one place to manage products, orders and support messages.

## Architecture

The application follows **Model–View–Controller** with an application factory and Flask blueprints. Persistence uses CSV files through repository-style model classes, which keeps the project dependency-free and the data easy to inspect.

```mermaid
flowchart LR
    B["Browser"] --> C
    subgraph Flask app  ["Flask application (create_app)"]
      C["Controllers / blueprints<br/>auth · product · order · admin"] --> M["Models<br/>User · Product · Order · Message"]
      C --> V["Views<br/>Jinja2 templates<br/>customer · admin · auth"]
    end
    M --> D[("CSV data store<br/>src/data/*.csv")]
```

| Layer | Location | Contents |
|:--|:--|:--|
| Controllers | `src/app/controllers/` | `auth_controller` (register, login, logout), `product_controller` (search, cart), `order_controller` (checkout, history, tracking), `admin_controller` (dashboard, product CRUD, support inbox) |
| Models | `src/app/models/` | Data access for users, products, orders, messages |
| Views | `src/app/views/` | Jinja2 templates and stylesheet |
| Data | `src/data/` | Sample products, users, orders and messages |
| Design documents | `docs/` | SRS and design document |

## Features

| Customers | Administrators |
|:--|:--|
| Search medicines across pharmacies and compare prices | Dashboard with order volume and status |
| Cart, checkout and order confirmation | Create, edit and delete products |
| Order history and status tracking | Support inbox with per-customer threads |
| Support messages to the pharmacy | Admin account creation script |

Passwords are stored as Werkzeug `scrypt` hashes.

## Running locally

```bash
git clone https://github.com/NadeenMahmoud-DSAI/EasePharma.git
cd EasePharma
python -m venv venv && source venv/bin/activate
pip install -r src/requirements.txt
python scripts/create_admin.py     # optional: create an administrator account
python src/run.py                  # http://localhost:5000
```

## Docker

The `Dockerfile` copies `requirements.txt` from the repository root, but the file lives in `src/`. Until that line is changed to `COPY src/requirements.txt .`, the image does not build.

```bash
docker build -t easepharma .
docker run -p 5000:5000 easepharma
```

## Testing

`tests/` contains three `unittest` cases (home page, login, user model). They do not currently run as committed: `test_models.py` imports `src.models`, which does not exist (models are under `src/app/models`), and the route tests fail because blueprints are imported as `app.…` while the tests import `src.app`. Aligning the import paths, or installing `src` as a package, would fix both.

## Limitations

- CSV storage is not safe under concurrent writes; a relational database would be needed beyond a demonstration.
- `SECRET_KEY` is hard-coded in `src/app/__init__.py`; it should come from an environment variable, as in the earlier `__init__.py.bak`.
- The development server runs with `debug=True`.
