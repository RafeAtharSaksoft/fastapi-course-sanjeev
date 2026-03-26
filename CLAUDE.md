# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run development server
uvicorn app.main:app --reload

# Run with Docker Compose
docker-compose -f docker-compose-dev.yml up

# Run all tests
pytest

# Run tests verbose / single file / single test
pytest -v
pytest tests/test_posts.py
pytest tests/test_posts.py::test_get_all_posts

# Database migrations
alembic upgrade head
alembic revision --autogenerate -m "description"
alembic downgrade -1
```

## Environment Setup

Create a `.env` file in the project root with:
```
DATABASE_HOSTNAME=
DATABASE_PORT=
DATABASE_PASSWORD=
DATABASE_NAME=
DATABASE_USERNAME=
SECRET_KEY=
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

The test suite uses a separate database: `{DATABASE_NAME}_test`. This database must also exist and be accessible with the same credentials.

## Architecture

This is a **FastAPI social media backend** — Posts, Users, JWT Auth, and Votes (likes).

### Layer Structure

- `app/main.py` — FastAPI app setup, CORS, router registration
- `app/config.py` — Pydantic `Settings` class loads all config from `.env`
- `app/database.py` — SQLAlchemy engine, `SessionLocal`, and `get_db()` dependency
- `app/models.py` — SQLAlchemy ORM models: `Post`, `User`, `Vote`
- `app/schemas.py` — Pydantic request/response models
- `app/oauth2.py` — JWT creation, verification, and `get_current_user()` dependency
- `app/utils.py` — Password hashing (`hash()`, `verify()`) using bcrypt/passlib
- `app/routers/` — One module per domain: `post.py`, `user.py`, `auth.py`, `vote.py`

### Key Patterns

**Authentication flow:** Login (`POST /login`) returns a JWT. Protected routes use `Depends(oauth2.get_current_user)` to decode the token and inject the current user.

**Vote system:** `Vote` model has a composite primary key `(user_id, post_id)`. `POST /vote/` with `dir=1` creates a vote; `dir=0` deletes it.

**Post listing with vote counts:** `GET /posts/` uses a SQLAlchemy outer join + `func.count` to return `PostOut` (post + votes count) in one query.

**Ownership enforcement:** Update/delete post routes check `post.owner_id == current_user.id` and raise `403` if not the owner.

### Test Fixtures (`tests/conftest.py`)

Fixtures create a fresh test database schema for each test session:
- `client` — TestClient with overridden `get_db` dependency pointing to test DB
- `test_user` / `test_user2` — Pre-created users with known credentials
- `token` / `authorized_client` — Authenticated client for protected routes
- `test_posts` — Sample posts owned by `test_user`

### Database Migrations

Alembic migrations live in `alembic/versions/`. The migration history tracks the full schema evolution from initial posts table through users, foreign keys, and votes.
