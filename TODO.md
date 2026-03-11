# TODO

Generated from `SECURITY_REPORT.md` and `CODE_REVIEW.md`.

---

## 🔴 Critical — Fix Immediately (bugs & security breaches)

- [ ] **Fix CORS config** — `app/main.py:14-22`
  Replace `allow_origins=["*"]` with explicit origins, or remove `allow_credentials=True`. Combining both is a CSRF risk and is rejected by browsers.

- [ ] **Remove hardcoded secrets from version control** — `docker-compose-dev.yml:12-19`
  `DATABASE_PASSWORD` and `SECRET_KEY` are committed in plaintext. Move to a `.env` file (already gitignored) or Docker secrets.

- [ ] **Fix CI password echo** — `.github/workflows/build-deploy.yml:92-98`
  `echo ${{secrets.PROD_PASSWORD}} | sudo -S systemctl restart api` writes the production password to Actions logs. Switch to SSH key-based authentication.

- [ ] **Fix `get_current_user` returning `None`** — `app/oauth2.py:52-54`
  If a user is deleted after their token is issued, the dependency returns `None` silently, causing crashes in every protected route. Raise `credentials_exception` when the DB lookup returns nothing.

- [ ] **Fix SQLAlchemy query / response schema mismatch** — `app/routers/post.py:35-37`, `62-65`
  `db.query(models.Post, func.count(...))` returns `Row` tuples, but the response model expects `PostOut` objects. Add explicit mapping: `[{"Post": row[0], "votes": row[1]} for row in results]`.

- [ ] **Fix type annotation bug** — `app/calculations.py:1`
  `def add(num1: int, num2: 2)` — `2` is a default value, not a type. Change to `num2: int`.

- [ ] **Fix Pydantic model mutation** — `app/routers/user.py:20`
  `user.password = hashed_password` mutates a Pydantic model instance without `allow_mutation = True`. Use `user.dict()`, update the key, then construct `models.User(**user_dict)`.

---

## 🟠 High — Fix Before Next Release (security & correctness)

- [ ] **Add auth to `GET /users/{id}`** — `app/routers/user.py:30-37`
  Currently unauthenticated — anyone can enumerate all user emails by iterating integer IDs. Add `Depends(oauth2.get_current_user)`.

- [ ] **Fix `Vote.dir` validation** — `app/schemas.py:66`
  `conint(le=1)` allows negative values, which silently fall into the remove-vote branch. Change to `conint(ge=0, le=1)`.

- [ ] **Add rate limiting to `/login`**
  No brute-force protection exists. Add `slowapi` or configure rate limiting at the nginx/proxy level.

- [ ] **Add password strength validation** — `app/routers/user.py:16-27`
  Single-character passwords are accepted. Add a minimum length and complexity rule in the `UserCreate` schema.

- [ ] **Normalize 404/403 responses on post endpoints** — `app/routers/post.py:83-89`
  Returning `403` when a post exists but the caller is unauthorized reveals resource existence. Return `404` in both cases.

- [ ] **Fix `datetime.utcnow()` deprecation** — `app/oauth2.py:23`
  `datetime.utcnow()` creates a naive datetime. Use `datetime.now(timezone.utc)` to avoid token validation edge cases across timezone-aware JWT libraries.

- [ ] **Fix wrong `current_user` type hint** — `app/routers/post.py:19,57,76,97`; `app/routers/vote.py`
  All routes annotate `current_user: int` but `get_current_user` returns `models.User`. Fix to `current_user: models.User`.

---

## 🟡 Medium — Planned Work (architecture & design)

- [ ] **Configure HTTPS in nginx**
  `nginx` only listens on port 80. JWTs and credentials transit in plaintext. Add TLS termination.

- [ ] **Add input length constraints to schemas** — `app/schemas.py:8-12`
  `title` and `content` are unbounded `str`. Add `max_length` constraints in Pydantic and `String(length)` limits in SQLAlchemy models (`app/models.py:14-15`).

- [ ] **Add structured logging**
  No logging exists anywhere. Add a logger to record auth failures, authorization denials, and unhandled errors to enable incident investigation.

- [ ] **Add DB connection retry logic** — `app/database.py`
  The old retry code was removed. A transient DB restart crashes the app. Add `pool_pre_ping=True` and connection pool settings to the SQLAlchemy engine.

- [ ] **Extract duplicate post query into a helper** — `app/routers/post.py:35-38`, `62-65`
  The outer-join + group_by query for posts with vote counts is copy-pasted in two places. Extract into a shared function.

- [ ] **Replace vote direction magic numbers with an enum** — `app/routers/vote.py:24`
  `if vote.dir == 1` is unclear. Define `class VoteDir(IntEnum): ADD = 1; REMOVE = 0` and use it in the schema and router.

- [ ] **Add response model to vote endpoint** — `app/routers/vote.py:12`
  No `response_model` is declared — FastAPI won't validate or document the response. Define a minimal schema.

- [ ] **Rename `PostOut.Post` to `PostOut.post`** — `app/schemas.py:37-42`
  Capitalized field names are unconventional in Python and fragile for API consumers. Rename to `post` and update all construction sites.

- [ ] **Deduplicate `orm_mode = True` config** — `app/schemas.py`
  Three schemas repeat the same `class Config: orm_mode = True`. Create a shared `ORMBase(BaseModel)` and inherit from it.

- [ ] **Document or fix `username` = email in login** — `app/routers/auth.py:14`
  `OAuth2PasswordRequestForm.username` is used for email, which confuses Swagger UI. Either document it or create a custom form class with an explicit `email` field.

- [ ] **Add a refresh token mechanism** — `app/oauth2.py`
  When access tokens expire, users are hard-logged-out with no silent renewal path.

- [ ] **Mark or underscore unused `current_user` param** — `app/routers/post.py:19`
  The parameter exists only to enforce auth but is never used. Rename to `_: models.User = Depends(...)` to signal intent.

---

## 🔵 Low — Cleanup (code quality & housekeeping)

- [ ] **Upgrade Python runtime** — `Dockerfile:1`
  `python:3.9.7` reached end-of-life October 2025. Upgrade to `python:3.11` or `3.12`.

- [ ] **Upgrade all dependencies** — `requirements.txt`
  The entire dependency tree is from 2021. Run `pip-audit` to identify CVEs, then upgrade: `fastapi`, `starlette`, `cryptography`, `urllib3`, `python-jose`, `pydantic`, `sqlalchemy`, `passlib`. Enable Dependabot for ongoing updates.

- [ ] **Remove dead code** — `app/database.py:27-38`, `app/main.py:10`, `app/routers/post.py`
  Delete commented-out psycopg2 blocks, the `models.Base.metadata.create_all` line, and all inline legacy raw SQL. Git history preserves them.

- [ ] **Remove unused imports**

  | File | Remove |
  |---|---|
  | `app/routers/post.py:1` | `FastAPI` |
  | `app/routers/user.py:1` | `FastAPI`, `Response` |
  | `app/routers/vote.py:1` | `FastAPI`, `Response` |
  | `app/main.py:4,7` | `models`, `settings` |
  | `tests/database.py:5` | `declarative_base`, `alembic.command` |
  | `tests/conftest.py:13` | `alembic.command` |

- [ ] **Standardize null checks** — `app/routers/post.py:83,110`; `app/routers/user.py:33`
  Replace `if x == None:` with `if x is None:` or `if not x:` consistently.

- [ ] **Standardize error messages** — `app/routers/post.py:67,85`
  Two different phrasings for "post not found". Pick one and apply it everywhere.

- [ ] **Fix test function typo** — `tests/test_calculations.py:34`
  `test_divde` → `test_divide`.

- [ ] **Remove debug print from test fixture** — `tests/conftest.py:28`
  `print("my session fixture ran")` should not be in committed test code.

- [ ] **Fix double session close in test client** — `tests/conftest.py:35,45`
  The `session` fixture closes the session, then `override_get_db` closes it again. The override should not close a session it doesn't own.

- [ ] **Improve test schema teardown performance** — `tests/conftest.py:27-29`
  `drop_all` + `create_all` on every test is slow. Use transaction rollbacks per test instead.

- [ ] **Add assertions to unused validation in tests** — `tests/test_posts.py:8-10`
  `posts_list` is computed but never asserted on. Add assertions or remove the dead validation code.

- [ ] **Mark or remove unused `test_posts` fixture** — `tests/test_posts.py:5-6`, `17-18`
  The fixture is declared but its value is never used. Rename to `_test_posts` if only needed for DB side effects.
