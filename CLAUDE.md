# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Run development server:**
```bash
uvicorn app.main:app --reload
```

**Run with Docker (dev, with hot-reload):**
```bash
docker-compose -f docker-compose-dev.yml up
```

**Run tests:**
```bash
pytest
pytest -v                        # verbose
pytest tests/test_posts.py       # single file
pytest tests/test_posts.py::test_get_all_posts  # single test
```

**Database migrations (Alembic):**
```bash
alembic revision --autogenerate -m "description"
alembic upgrade head
```

**Install dependencies:**
```bash
pip install -r requirements.txt
```

## Environment

Requires a `.env` file with:
```
DATABASE_HOSTNAME=
DATABASE_PORT=5432
DATABASE_PASSWORD=
DATABASE_NAME=
DATABASE_USERNAME=
SECRET_KEY=
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Tests automatically use a separate database named `{DATABASE_NAME}_test`, created and torn down via fixtures in `tests/conftest.py`.

## Architecture

**Entry point:** `app/main.py` — creates the FastAPI app, adds CORS middleware, and includes 4 routers.

**Routers** (`app/routers/`):
- `auth.py` — `POST /login` — validates credentials, returns JWT bearer token
- `user.py` — `POST /users/`, `GET /users/{id}`
- `post.py` — CRUD on `/posts/`, requires auth; supports `search`, `limit`, `skip` query params; returns posts with vote counts via LEFT JOIN
- `vote.py` — `POST /vote/` — `dir: 1` adds vote, `dir: 0` removes vote

**Database** (`app/database.py`): SQLAlchemy with PostgreSQL. `get_db()` is the standard FastAPI dependency for injecting DB sessions.

**Models** (`app/models.py`): Three tables — `Post` (owner FK → User), `User`, `Vote` (composite PK: user_id + post_id).

**Schemas** (`app/schemas.py`): Pydantic v1 models. `PostOut` wraps `Post` with a vote count. `Vote.dir` is constrained to 0 or 1.

**Auth** (`app/oauth2.py`): JWT via `python-jose`. `get_current_user()` is the dependency injected into protected routes.

**Password hashing** (`app/utils.py`): bcrypt via passlib.

## CI/CD

GitHub Actions (`.github/workflows/build-deploy.yml`) runs the test suite against a PostgreSQL service container on every push/PR, then deploys to Heroku and an Ubuntu server on success.
