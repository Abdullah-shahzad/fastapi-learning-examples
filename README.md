# FastAPI Learning Examples

A collection of Python examples exploring FastAPI, request validation, CRUD endpoints, dependency injection, PostgreSQL, SQLAlchemy, Alembic, and authentication.

The repository contains **five separate applications**. Start one application at a time; running `main.py` does not load the other examples.

## Choose an example

| Application | Entry point | Storage and purpose |
| --- | --- | --- |
| [Items](./main.py) | `main:app` | In-memory item CRUD |
| [Books](./Books/books.py) | `Books.books:app` | In-memory book CRUD |
| [User CRUD](./scripts/run.py) | `scripts.run:app` | PostgreSQL-backed registration and user records; database setup is incomplete |
| [Dependencies](./practice/depends.py) | `depends:app`, from the `practice` directory | Shared query-parameter dependency |
| [Authentication experiment](./practice/auth_middle_background_practice.py) | `practice.auth_middle_background_practice:app` | In-memory OAuth2/JWT example, logging middleware, and a simulated background email task |

Items and books are held in Python lists and disappear when their application process restarts. The background task logs a message; it does not send an actual email.

## Setup

Use **Python 3.10 or later**; the code uses Python 3.10 union syntax and the IDE configuration references Python 3.10.

```bash
git clone https://github.com/Abdullah-shahzad/fastapi-learning-examples.git
cd fastapi-learning-examples
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi uvicorn
```

The activation command above is for bash/zsh. In PowerShell, use `.venv\Scripts\Activate.ps1`.

There is no dependency manifest or version lock. The commands below list packages inferred from imports; they are not a verified, pinned environment.

| Additional example | Packages to install |
| --- | --- |
| PostgreSQL user CRUD and migrations | `SQLAlchemy psycopg2-binary alembic email-validator` |
| Password hashing and JWT helpers used by user CRUD | `python-jose[cryptography] passlib[bcrypt]` |
| OAuth2 authentication experiment | The hashing/JWT packages above, plus `python-multipart` |

For example:

```bash
python -m pip install SQLAlchemy psycopg2-binary alembic email-validator "python-jose[cryptography]" "passlib[bcrypt]" python-multipart
```

Package compatibility, including Passlib/bcrypt and Pydantic behavior, still needs verification. No dependencies have been installed or applications executed as part of this documentation review.

## Run an application

From the repository root, start the item example:

```bash
python -m uvicorn main:app --reload
```

Stop it before starting another example on the same port. Other root-level commands are:

```bash
python -m uvicorn Books.books:app --reload
python -m uvicorn scripts.run:app --reload
python -m uvicorn practice.auth_middle_background_practice:app --reload
```

The user CRUD command requires the database work described below.

For the dependency example, use its directory so the existing `from dependencies import common_parameters` import can resolve:

```bash
cd practice
python -m uvicorn depends:app --reload
```

Uvicorn's default local address is `http://127.0.0.1:8000`. Each selected app exposes its own [Swagger UI](http://127.0.0.1:8000/docs) and [ReDoc](http://127.0.0.1:8000/redoc). See [FastAPI's first steps](https://fastapi.tiangolo.com/tutorial/first-steps/) for its application and documentation model.

## API overview

| Application | Routes |
| --- | --- |
| Items | POST/GET `/items/`; GET/PUT/DELETE `/items/{item_id}` |
| Books | POST/GET `/books/`; GET/PUT/DELETE `/books/{book_id}` |
| User CRUD | POST `/register`; GET `/users`; GET/PUT/DELETE `/users/{user_id}` |
| Dependencies | GET `/items/` and `/users/`, with `q`, `skip`, and `limit` |
| Authentication experiment | POST `/token`; GET `/users/me/` and `/users/me/items` |

An item request body contains `id`, `name`, `price`, `quantity`, and an optional `description`. A book contains `id`, `title`, `author`, `published_year`, and an optional `description`.

Example item request:

```bash
curl -X POST http://127.0.0.1:8000/items/ \
  -H "Content-Type: application/json" \
  -d '{"id":1,"name":"Notebook","price":3.5,"quantity":10}'
```

The authentication experiment accepts form data at `/token` and uses a Bearer token for its protected routes. Its in-memory fixture and signing configuration need review before use; this README does not publish fixture credentials or secret values.

## PostgreSQL and migration status

The database URL is hardcoded in [config/config.py](./config/config.py), using `postgresql+psycopg2`. Alembic also has a URL in [alembic.ini](./alembic.ini). Environment-variable or `.env` loading is not implemented.

Before exploring user CRUD, prepare a disposable local PostgreSQL database and review both connection configurations. Credentials are intentionally omitted here.

The committed database setup is incomplete:

- [database/db.py](./database/db.py) defines one declarative `Base`, while [models/user.py](./models/user.py) defines another.
- Alembic targets the database module's metadata.
- The migration named [Create users table](./alembic/versions/d69d26ee3d2a_create_users_table.py) has empty `upgrade()` and `downgrade()` functions.

Consequently, `alembic upgrade head` will not create the users table from this migration. Starting the user API is not sufficient to provision its schema. Fixing metadata registration and migrations is separate implementation work.

## Other limitations

- User CRUD has password hashing but no authentication dependency protecting its user routes; the standalone JWT experiment is a separate application.
- User updates require inherited username/email fields despite comments suggesting a partial update. `is_active` is accepted by the update schema but not applied by the update view.
- Hardcoded database credentials, JWT signing values, and a demo password hash remain in the source. Do not treat these examples as deployment-ready authentication.
- The book deletion handler declares HTTP 204 but returns a message body; framework-version compatibility needs review.
- [test_main.http](./test_main.http) requests `/` and `/hello/User` on port 8001, which do not match the current `main.py` routes or Uvicorn's default port.
- No automated test suite, screenshots, hosted demo, or license file is included.

## Branches

The default branch is `main`. Other branches are `friday`, `thursday`, `tuesday`, `twenty_seven`, `twenty_six`, and `wednesday`. This guide covers the inspected `main` snapshot; other branches may differ.
