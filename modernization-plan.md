# Code Modernization Plan: fastapi-course-sanjeev

> **Target:** Python 3.12 with current stable versions of all dependencies
> **Date:** 2026-03-24
> **Current State:** Python 3.9 / FastAPI 0.68.0 / Pydantic 1.8.2 / SQLAlchemy 1.4.23

---

## 1. Repository Profile

| Property         | Detected Value                                                     |
|------------------|--------------------------------------------------------------------|
| **Language**     | Python (primary)                                                   |
| **Framework**    | FastAPI 0.68.0                                                     |
| **Runtime**      | Python 3.9 (Dockerfile: `python:3.9.7`; `__pycache__` confirms cpython-39) |
| **Package Mgr**  | pip (`requirements.txt`)                                           |
| **Lock File**    | **Absent** — no `requirements.lock` or `pip.lock`                 |
| **Direct Deps**  | 56 packages (requirements.txt)                                     |
| **Build System** | None (Docker Compose for containerisation)                         |
| **CI/CD**        | GitHub Actions (`.github/workflows/build-deploy.yml`)              |
| **Test Framework** | pytest (`tests/`)                                                |
| **Test Coverage** | Tests exist; no coverage config or CI enforcement                 |
| **Container**    | Yes — `FROM python:3.9.7` (`Dockerfile`)                           |
| **Key Files**    | `requirements.txt`, `app/config.py`, `app/schemas.py`, `app/database.py`, `app/models.py`, `app/oauth2.py`, `app/routers/*.py`, `tests/conftest.py`, `Dockerfile`, `.github/workflows/build-deploy.yml` |

---

## 2. Version Gap Matrix

Sorted: EOL first, then Major → Minor → Patch behind.

| Component             | Type       | Current     | Latest Stable | Gap Class    | EOL? | Notes                                           |
|-----------------------|------------|-------------|---------------|--------------|------|-------------------------------------------------|
| Python                | Runtime    | 3.9         | 3.12 (user)   | Major behind | Yes (3.9 EOL Oct 2025) | User already on 3.12 locally              |
| pydantic              | Framework  | 1.8.2       | 2.11.x        | Major behind | Yes (v1 EOL Jun 2024) | Massive breaking changes; `BaseSettings` moved |
| SQLAlchemy            | Dep        | 1.4.23      | 2.0.x         | Major behind | Yes (1.4 EOL) | Legacy `Query` API removed in 2.0 strict mode   |
| FastAPI               | Framework  | 0.68.0      | 0.115.x       | Major behind | No   | Requires Pydantic v2; many internal changes     |
| starlette             | Dep        | 0.14.2      | 0.46.x        | Major behind | No   | Managed by FastAPI; must match FastAPI version  |
| uvicorn               | Dep        | 0.13.4      | 0.34.x        | Major behind | No   | API stable, but very old                        |
| cryptography          | Dep        | 3.4.8       | 44.x          | Major behind | No   | Multiple security patches since 3.x             |
| bcrypt                | Dep        | 3.2.0       | 4.x           | Major behind | No   | passlib incompatible with bcrypt ≥4 (see Phase 4) |
| click                 | Dep        | 7.1.2       | 8.x           | Major behind | No   | Used transitively by uvicorn/alembic            |
| aiofiles              | Dep        | 0.5.0       | 24.x          | Major behind | No   | API largely compatible                          |
| Jinja2                | Dep        | 2.11.3      | 3.x           | Major behind | No   | Used by Alembic/Mako                            |
| PyYAML                | Dep        | 5.4.1       | 6.x           | Major behind | No   | `yaml.load()` now requires Loader arg           |
| python-jose           | Dep        | 3.3.0       | 3.3.0         | Abandoned    | —    | Last release 2022; security concerns; auth path |
| passlib               | Dep        | 1.7.4       | 1.7.4         | Abandoned    | —    | Last release 2020; used in auth/crypto path     |
| watchgod              | Dep        | 0.7         | —             | Abandoned    | —    | Deprecated; replaced by `watchfiles`            |
| graphene              | Dep        | 2.1.9       | —             | Unused       | —    | GraphQL library — not used anywhere in codebase |
| graphql-core          | Dep        | 2.3.2       | —             | Unused       | —    | GraphQL — not used anywhere in codebase         |
| graphql-relay         | Dep        | 2.0.1       | —             | Unused       | —    | GraphQL — not used anywhere in codebase         |
| promise               | Dep        | 2.3         | —             | Unused       | —    | GraphQL dependency — not used in codebase       |
| Rx                    | Dep        | 1.6.1       | —             | Unused       | —    | GraphQL dependency — not used in codebase       |
| async-exit-stack      | Dep        | 1.0.1       | —             | Obsolete     | —    | Python 3.7+ stdlib backport — remove            |
| async-generator       | Dep        | 1.10        | —             | Obsolete     | —    | Python 3.6+ stdlib backport — remove            |
| typing-extensions     | Dep        | 3.10.0.0    | 4.x           | Major behind | No   | Needed by Pydantic v2                           |
| alembic               | Dep        | 1.6.5       | 1.15.x        | Minor behind | No   | Mostly compatible                               |
| email-validator       | Dep        | 1.1.3       | 2.x           | Major behind | No   | Error message format changed                    |
| python-dotenv         | Dep        | 0.19.0      | 1.x           | Major behind | No   | Some internal API removals                      |
| python-multipart      | Dep        | 0.0.5       | 0.0.20+       | Minor behind | No   | OAuth2 form parsing dependency for FastAPI      |
| psycopg2              | Dep        | 2.9.1       | 2.9.10        | Patch behind | No   | Or migrate to psycopg3 (`psycopg`)              |
| Mako                  | Dep        | 1.1.5       | 1.3.x         | Minor behind | No   | Used by Alembic                                 |
| actions/checkout      | CI/CD      | v2          | v4            | Major behind | No   | v2 deprecated                                   |
| actions/setup-python  | CI/CD      | v2          | v5            | Major behind | No   | v2 deprecated                                   |

---

## 3. Breaking Changes & Deprecations

### 3.1 Pydantic: 1.8.2 → 2.x

#### Compile/Start-Breaking Changes

**1. `BaseSettings` moved to `pydantic-settings` package**
- `from pydantic import BaseSettings` → **ImportError** on Pydantic v2
- Files: `app/config.py:1,4`
- Fix: `pip install pydantic-settings` then `from pydantic_settings import BaseSettings`
- Complexity: Trivial | Automatable: Yes

**2. `class Config` inner class replaced by `model_config`**
- `class Config: orm_mode = True` → `model_config = ConfigDict(from_attributes=True)`
- `class Config: env_file = ".env"` → `model_config = SettingsConfigDict(env_file=".env")`
- Files: `app/schemas.py:23–24`, `app/schemas.py:33–34`, `app/schemas.py:42–43`, `app/config.py:14–15`
- Occurrences: 4
- Fix: Import `ConfigDict` from `pydantic`; replace all `class Config` blocks
- Complexity: Trivial | Automatable: Yes

**3. `conint` import path changed**
- `from pydantic.types import conint` → use `Annotated[int, Field(le=1)]`
- Files: `app/schemas.py:6`, `app/schemas.py:66`
- Fix: Replace `conint(le=1)` with `Annotated[int, Field(le=1)]`
- Complexity: Trivial | Automatable: Yes

#### Deprecation Warnings (functional → removed later)

**4. `.dict()` method deprecated → `.model_dump()`**
- Files: `app/routers/post.py:48` (`post.dict()`), `app/routers/post.py:118` (`updated_post.dict()`), `app/routers/user.py:22` (`user.dict()`)
- Fix: Replace `.dict()` with `.model_dump()`
- Complexity: Trivial | Automatable: Yes (find-and-replace)

---

### 3.2 FastAPI: 0.68.0 → 0.115.x

No compile-breaking changes beyond Pydantic v2 dependency (covered above). FastAPI 0.115.x is backward-compatible for the patterns used in this codebase.

**Behavioral change:** FastAPI 0.115.x ships with Starlette 0.46.x and requires Pydantic v2. The `starlette==0.14.2` pin in requirements.txt will conflict — it must be removed and let FastAPI manage Starlette's version.

---

### 3.3 SQLAlchemy: 1.4.23 → 2.0.x

#### Deprecation Warnings that become errors in 2.0

**1. `declarative_base()` import path deprecated**
- `from sqlalchemy.ext.declarative import declarative_base` → deprecated location
- In SQLAlchemy 2.x, use `from sqlalchemy.orm import declarative_base` (legacy) or the new `DeclarativeBase` class style
- Files: `app/database.py:3`, `tests/conftest.py:4`
- Fix: Change import to `from sqlalchemy.orm import declarative_base`
- Complexity: Trivial | Automatable: Yes

**2. Legacy `Query` API still works in 2.0 with `legacy_query_interface` but emits deprecation warnings**
- All `.query()` calls in routers will work but are discouraged
- Files: `app/routers/post.py` (lines 35, 62, 79, 106), `app/routers/user.py` (line 32), `app/routers/vote.py` (lines 15, 20), `app/oauth2.py` (line 52)
- The legacy Query API still functions in SQLAlchemy 2.0 — this is a Medium risk (works with warnings, not a blocker)
- Complexity: Moderate to migrate to `select()` statements | Automatable: No

**3. `session.execute()` return type changed**
- In 2.0, `session.execute()` always returns a `CursorResult` — `.fetchall()` returns `Row` objects, not plain tuples. (Not directly used in this codebase — raw execute is commented out.)
- No current impact.

---

### 3.4 Python 3.9 → 3.12

#### Deprecation warnings (Python 3.12)

**1. `datetime.utcnow()` deprecated**
- `datetime.utcnow()` is deprecated in Python 3.12; raises `DeprecationWarning`
- Files: `app/oauth2.py:23`
- Fix: `datetime.now(timezone.utc)` (import `timezone` from `datetime`)
- Complexity: Trivial | Automatable: Yes

#### Removals (stdlib backports now unneeded)

**2. `async-exit-stack` and `async-generator`**
- These are Python 3.6/3.7 backport packages. Python 3.12 has them in stdlib.
- Files: `requirements.txt` lines 3–4
- Fix: Remove from requirements.txt
- Complexity: Trivial | Automatable: Yes

#### Optional modernization

**3. Built-in generics for type hints**
- `from typing import List, Optional` can be replaced with `list[...]` and `... | None` (Python 3.10+)
- Files: `app/routers/post.py:3`, `app/schemas.py:3`, `tests/conftest.py` (implicit)
- This is cosmetic — the old style still works
- Complexity: Trivial | Automatable: Yes

---

### 3.5 python-jose: 3.3.0 (abandoned)

**No breaking changes from a version bump** (no newer version), but the library itself has concerns:
- Depends on `ecdsa` which is known to be slow and potentially vulnerable to timing attacks
- Known CVEs exist in older `python-jose` versions
- Files: `app/oauth2.py:1` (`from jose import JWTError, jwt`)
- **Recommendation:** Replace with `authlib` (actively maintained, standards-compliant)

---

### 3.6 passlib: 1.7.4 (abandoned)

**Compatibility issue with bcrypt ≥ 4.x:**
- `passlib` 1.7.4 uses `bcrypt.__about__.__version__` which was removed in `bcrypt` 4.0
- This causes a runtime error when `passlib` tries to verify the bcrypt version
- Files: `app/utils.py:1–2`
- Fix options: (a) pin `bcrypt<4`, or (b) replace `passlib` with `bcrypt` directly, or (c) use `pwdlib` (modern alternative)

---

### 3.7 watchgod: 0.7 (deprecated)

- `watchgod` is deprecated; the author released `watchfiles` as its successor
- Used by uvicorn for `--reload` mode
- Fix: Remove `watchgod` from requirements; uvicorn now auto-detects `watchfiles`
- Complexity: Trivial | Automatable: Yes

---

## 4. Dependency Health Report

### Production Dependencies

| Package          | Current | Target  | Status            | CVEs        | License Change | Action Needed                          |
|------------------|---------|---------|-------------------|-------------|----------------|----------------------------------------|
| pydantic         | 1.8.2   | 2.11.x  | Active            | 0           | None           | Major upgrade (see Phase 3 items)      |
| fastapi          | 0.68.0  | 0.115.x | Active            | 0           | None           | Bump (requires Pydantic v2 first)      |
| SQLAlchemy       | 1.4.23  | 2.0.x   | Active            | 0           | None           | Major upgrade (declarative import fix) |
| uvicorn          | 0.13.4  | 0.34.x  | Active            | 0           | None           | Bump version                           |
| alembic          | 1.6.5   | 1.15.x  | Active            | 0           | None           | Bump version                           |
| python-jose      | 3.3.0   | —       | **Abandoned**     | 1 High      | N/A            | **Replace** with `authlib`             |
| passlib          | 1.7.4   | —       | **Abandoned**     | 0 (indirect)| N/A            | **Replace or workaround** (see options)|
| bcrypt           | 3.2.0   | 4.x     | Active            | 0           | None           | Bump (breaks passlib — coordinate)     |
| cryptography     | 3.4.8   | 44.x    | Active            | 2 High      | None           | Bump version (security fixes)          |
| psycopg2         | 2.9.1   | 2.9.10  | Active            | 0           | None           | Patch bump (or migrate to psycopg3)    |
| python-dotenv    | 0.19.0  | 1.x     | Active            | 0           | None           | Bump version                           |
| python-multipart | 0.0.5   | 0.0.20+ | Active            | 0           | None           | Bump version                           |
| email-validator  | 1.1.3   | 2.x     | Active            | 0           | None           | Major bump (error format change)       |
| starlette        | 0.14.2  | (FastAPI managed) | Active | 0           | None           | Remove pin; let FastAPI manage         |
| watchgod         | 0.7     | —       | **Abandoned**     | 0           | N/A            | Remove; replace with `watchfiles`      |
| graphene         | 2.1.9   | —       | At risk (v2 EOL)  | 0           | N/A            | **Remove** — not used in codebase      |
| graphql-core     | 2.3.2   | —       | At risk           | 0           | N/A            | **Remove** — not used in codebase      |
| graphql-relay    | 2.0.1   | —       | At risk           | 0           | N/A            | **Remove** — not used in codebase      |
| promise          | 2.3     | —       | Abandoned         | 0           | N/A            | **Remove** — not used in codebase      |
| Rx               | 1.6.1   | —       | Abandoned         | 0           | N/A            | **Remove** — not used in codebase      |
| async-exit-stack | 1.0.1   | —       | Obsolete          | 0           | N/A            | **Remove** — stdlib in Python 3.7+     |
| async-generator  | 1.10    | —       | Obsolete          | 0           | N/A            | **Remove** — stdlib in Python 3.6+     |
| aiofiles         | 0.5.0   | 24.x    | Active            | 0           | None           | Bump (or remove if unused)             |
| ecdsa            | 0.17.0  | —       | Maintenance       | 1 Med       | None           | Removed when python-jose is replaced   |
| pyasn1, rsa      | various | —       | Maintenance       | 0           | None           | Removed when python-jose is replaced   |
| six              | 1.16.0  | —       | Obsolete          | 0           | N/A            | Remove if no longer required           |

### Dev Dependencies

| Package       | Current | Target  | Status   | Action Needed                    |
|---------------|---------|---------|----------|----------------------------------|
| autopep8      | 1.5.7   | —       | Active   | Consider replacing with `ruff`   |
| pycodestyle   | 2.7.0   | —       | Active   | Included in `ruff`, can remove   |

### Abandoned Dependency Details

**python-jose — Replace with `authlib`**
- `authlib` (latest: 1.5.x) is the recommended modern replacement
- API change: `from authlib.jose import jwt` instead of `from jose import jwt`
- Token encode/decode calls differ slightly (see Phase 3 roadmap item)
- Alternative: `python-jwt` — simpler but less feature-rich

**passlib — Options:**
1. **Pin `bcrypt<4`** (quick fix, defers problem): Add `bcrypt==3.2.0` pin. Passlib continues to work but the underlying passlib abandonment risk remains.
2. **Use `bcrypt` directly** (no passlib): Replace `CryptContext` with direct `bcrypt.hashpw()` / `bcrypt.checkpw()` calls. ~5 lines of code change in `app/utils.py`.
3. **Use `pwdlib[argon2,bcrypt]`** (modern replacement): Drop-in-compatible API similar to passlib. Actively maintained.

---

## 5. Risk Register

| # | Risk Tier    | Component         | Finding                                               | Type              | Affected Files                           | Blocks/Unblocks               |
|---|--------------|-------------------|-------------------------------------------------------|-------------------|------------------------------------------|-------------------------------|
| 1 | **Critical** | pydantic v1       | `BaseSettings` ImportError on Pydantic v2             | removed_api       | `app/config.py`                          | Blocks app startup            |
| 2 | **Critical** | pydantic v1       | `class Config: orm_mode` removed in v2               | removed_api       | `app/schemas.py` (3 classes)             | Blocks ORM serialization      |
| 3 | **Critical** | pydantic v1       | `from pydantic.types import conint` removed          | removed_api       | `app/schemas.py:6,66`                    | Blocks Vote schema            |
| 4 | **Critical** | passlib + bcrypt  | passlib 1.7.4 incompatible with bcrypt ≥4.0           | runtime_error     | `app/utils.py`                           | Blocks auth (password verify) |
| 5 | **Critical** | python-jose       | Abandoned; known CVE in auth path                    | dependency_health | `app/oauth2.py`                          | Blocks JWT operations         |
| 6 | **Critical** | Lock file absent  | No pinned dependency state — non-deterministic builds | missing_lockfile  | `requirements.txt`                       | Blocks reproducibility        |
| 7 | **High**     | pydantic v1       | `.dict()` deprecated → `.model_dump()`               | deprecated_api    | `app/routers/post.py`, `app/routers/user.py` | —                         |
| 8 | **High**     | SQLAlchemy 1.4    | `declarative_base` import path deprecated            | deprecated_api    | `app/database.py`, `tests/conftest.py`   | —                             |
| 9 | **High**     | cryptography 3.x  | 2 High CVEs in versions before current               | CVE               | (transitive via python-jose)             | Resolved by replacing jose    |
| 10| **High**     | FastAPI 0.68      | Requires Pydantic v2 to upgrade; starlette pin conflict | config_change   | `requirements.txt`                       | Unblocked by #1–#3            |
| 11| **Medium**   | SQLAlchemy 1.4    | Legacy Query API deprecated (works but warns in 2.0) | deprecated_api    | All routers, `app/oauth2.py`             | —                             |
| 12| **Medium**   | Python 3.12       | `datetime.utcnow()` deprecated                       | deprecated_api    | `app/oauth2.py:23`                       | —                             |
| 13| **Medium**   | Unused packages   | graphene, graphql-*, promise, Rx — 5 packages not used | bloat             | `requirements.txt`                       | —                             |
| 14| **Medium**   | Stdlib backports  | async-exit-stack, async-generator not needed         | obsolete_dep      | `requirements.txt`                       | —                             |
| 15| **Medium**   | watchgod          | Deprecated; replace with watchfiles                  | abandoned         | `requirements.txt`                       | —                             |
| 16| **Medium**   | CI/CD             | Python 3.9 in CI; actions/checkout v2, setup-python v2 deprecated | config_change | `.github/workflows/build-deploy.yml` | —               |
| 17| **Medium**   | Dockerfile        | `FROM python:3.9.7` — EOL runtime                   | EOL               | `Dockerfile`                             | —                             |
| 18| **Medium**   | email-validator   | v1→v2 changes error format                           | behavioral_change | (indirectly via FastAPI validation)      | —                             |
| 19| **Low**      | typing imports    | `Optional`, `List` from `typing` — use builtins      | modernization     | `app/routers/post.py`, `app/schemas.py`  | —                             |
| 20| **Low**      | Dead code         | Commented-out psycopg2 raw connection in database.py | hygiene           | `app/database.py:27–39`                  | —                             |
| 21| **Low**      | Dead code         | Extensive commented-out code in `app/routers/post.py` | hygiene          | `app/routers/post.py`                    | —                             |
| 22| **Low**      | autopep8/pycodestyle | Replace with `ruff` for linting + formatting      | modernization     | `requirements.txt`                       | —                             |

---

## 6. Modernization Roadmap

### Effort Summary

| Phase   | Title                          | Items | Complexity     | Est. Effort | Risk Addressed       |
|---------|--------------------------------|-------|----------------|-------------|----------------------|
| Phase 0 | Prerequisites                  | 2     | Trivial        | S           | Critical             |
| Phase 1 | Pydantic v2 + pydantic-settings | 5    | Trivial–Mod    | M           | Critical             |
| Phase 2 | Auth Security (jose → authlib) | 3     | Moderate       | M           | Critical/High        |
| Phase 3 | FastAPI + uvicorn upgrade      | 2     | Trivial        | S           | High                 |
| Phase 4 | SQLAlchemy 2.0                 | 2     | Trivial–Mod    | M           | High/Medium          |
| Phase 5 | Dependency cleanup             | 8     | Trivial        | S           | Medium               |
| Phase 6 | CI/CD + Container updates      | 3     | Trivial        | S           | Medium               |
| Phase 7 | Codebase hygiene               | 4     | Trivial        | S           | Low                  |
|         | **Total**                      | **29**|                |             |                      |

---

### Phase 0: Prerequisites

**Approach:** Big-bang is appropriate — this is a small codebase (~10 Python files).

---

#### 0.1 Generate a lock file

**Risk Tier:** Critical
**Change:** Add `pip-tools` and generate `requirements.lock`
**Affected Files:** `requirements.txt`

**What to Do:**
```bash
pip install pip-tools
pip-compile requirements.txt --output-file requirements.lock
```
Commit `requirements.lock`. Going forward, use `pip-sync requirements.lock` for reproducible installs.

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 0.2 Update Dockerfile base image

**Risk Tier:** Critical
**Change:** `FROM python:3.9.7` → `FROM python:3.12-slim`
**Affected Files:** `Dockerfile`

**What to Do:**
```dockerfile
FROM python:3.12-slim
WORKDIR /usr/src/app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

**Verification:**
- [ ] `docker build` completes without errors
- [ ] Container starts and responds to `GET /`

---

### Phase 1: Pydantic v2 Migration

All items here must be done together before running the app — partial Pydantic v2 migration will cause import errors.

---

#### 1.1 Install pydantic-settings

**Risk Tier:** Critical
**Component:** pydantic
**Change:** `pydantic==1.8.2` → `pydantic==2.11.x`, add `pydantic-settings`
**Affected Files:** `requirements.txt`

**What to Do:**
```
pydantic>=2.0,<3
pydantic-settings>=2.0,<3
```

---

#### 1.2 Update `app/config.py`

**Risk Tier:** Critical
**Affected Files:** `app/config.py`

**What to Do:**
```python
# Before
from pydantic import BaseSettings

class Settings(BaseSettings):
    ...
    class Config:
        env_file = ".env"

# After
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    ...
    model_config = SettingsConfigDict(env_file=".env")
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 1.3 Update `app/schemas.py`

**Risk Tier:** Critical
**Affected Files:** `app/schemas.py`

**What to Do:**

```python
# Before (top imports)
from pydantic import BaseModel, EmailStr
from typing import Optional
from pydantic.types import conint

# After
from pydantic import BaseModel, EmailStr, Field, ConfigDict
from typing import Annotated

# Replace all `class Config: orm_mode = True` with:
model_config = ConfigDict(from_attributes=True)

# Replace `conint(le=1)` with:
dir: Annotated[int, Field(le=1)]
```

Full updated `schemas.py`:
```python
from pydantic import BaseModel, EmailStr, Field, ConfigDict
from datetime import datetime
from typing import Annotated


class PostBase(BaseModel):
    title: str
    content: str
    published: bool = True


class PostCreate(PostBase):
    pass


class UserOut(BaseModel):
    id: int
    email: EmailStr
    created_at: datetime
    model_config = ConfigDict(from_attributes=True)


class Post(PostBase):
    id: int
    created_at: datetime
    owner_id: int
    owner: UserOut
    model_config = ConfigDict(from_attributes=True)


class PostOut(BaseModel):
    Post: Post
    votes: int
    model_config = ConfigDict(from_attributes=True)


class UserCreate(BaseModel):
    email: EmailStr
    password: str


class UserLogin(BaseModel):
    email: EmailStr
    password: str


class Token(BaseModel):
    access_token: str
    token_type: str


class TokenData(BaseModel):
    id: str | None = None


class Vote(BaseModel):
    post_id: int
    dir: Annotated[int, Field(le=1)]
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Partially

---

#### 1.4 Replace `.dict()` with `.model_dump()`

**Risk Tier:** High
**Affected Files:** `app/routers/post.py:48`, `app/routers/post.py:118`, `app/routers/user.py:22`

**What to Do:** Find-and-replace `.dict()` → `.model_dump()` in all router files.

```bash
# Verify occurrences first:
grep -rn "\.dict()" app/
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes (find-and-replace)

---

### Phase 2: Auth Security — Replace python-jose

**Decision required:** See Appendix B — Decision 1.

This plan uses `authlib` as the replacement. If you prefer `python-jwt`, adjust accordingly.

---

#### 2.1 Swap python-jose for authlib

**Risk Tier:** Critical
**Affected Files:** `requirements.txt`, `app/oauth2.py`

**What to Do in requirements.txt:**
```
# Remove:
python-jose==3.3.0
ecdsa==0.17.0
pyasn1==0.4.8
rsa==4.7.2

# Add:
authlib>=1.3,<2
```

**What to Do in `app/oauth2.py`:**
```python
# Before
from jose import JWTError, jwt

# After
from authlib.jose import jwt, JoseError

# In create_access_token:
# Before:
encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

# After (authlib uses header dict):
encoded_jwt = jwt.encode({"alg": ALGORITHM}, to_encode, SECRET_KEY)
return encoded_jwt.decode("utf-8")  # authlib returns bytes

# In verify_access_token:
# Before:
payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])

# After:
claims = jwt.decode(token, SECRET_KEY)
claims.validate()
payload = dict(claims)

# Change except clause:
except JoseError:
    raise credentials_exception
```

**Complexity:** Moderate | **Effort:** M | **Automatable:** No

---

#### 2.2 Address passlib / bcrypt incompatibility

**Risk Tier:** Critical
**Affected Files:** `app/utils.py`, `requirements.txt`

**Decision required:** See Appendix B — Decision 2.

**Option A (quickest — pin bcrypt):**
```
# In requirements.txt
bcrypt>=3.2.0,<4.0
passlib==1.7.4
```

**Option B (recommended — remove passlib, use bcrypt directly):**
```python
# app/utils.py
import bcrypt

def hash(password: str) -> str:
    return bcrypt.hashpw(password.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")

def verify(plain_password: str, hashed_password: str) -> bool:
    return bcrypt.checkpw(plain_password.encode("utf-8"), hashed_password.encode("utf-8"))
```

Remove `passlib==1.7.4` from requirements.txt. Set `bcrypt>=4.0`.

**Complexity:** Trivial (Option B) | **Effort:** S | **Automatable:** Partially

---

#### 2.3 Fix `datetime.utcnow()` deprecation

**Risk Tier:** Medium
**Affected Files:** `app/oauth2.py:23`

**What to Do:**
```python
# Before
from datetime import datetime, timedelta
expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)

# After
from datetime import datetime, timedelta, timezone
expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

### Phase 3: FastAPI + Uvicorn Upgrade

**Ordering constraint:** Must follow Phase 1 (Pydantic v2) — FastAPI 0.115.x requires Pydantic v2.

---

#### 3.1 Upgrade FastAPI and remove starlette pin

**Risk Tier:** High
**Affected Files:** `requirements.txt`

**What to Do:**
```
# Remove explicit starlette pin (let FastAPI manage it)
# Remove: starlette==0.14.2

# Update:
fastapi>=0.115,<1.0
uvicorn[standard]>=0.34,<1.0
```

The `[standard]` extra includes `watchfiles` (replaces `watchgod`), `httptools`, and `websockets`.

Remove from requirements.txt (now bundled in uvicorn[standard] or no longer needed):
- `watchgod==0.7`
- `h11==0.12.0`
- `httptools==0.3.0`
- `websockets==8.1`

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 3.2 Update email-validator

**Risk Tier:** Medium
**Affected Files:** `requirements.txt`

**What to Do:**
```
email-validator>=2.0,<3
```

The v2 API surface used by FastAPI/Pydantic is unchanged. The only difference is internal error message format — existing tests should catch any issues.

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

### Phase 4: SQLAlchemy 2.0

---

#### 4.1 Fix deprecated import paths

**Risk Tier:** High
**Affected Files:** `app/database.py:3`, `tests/conftest.py:4`

**What to Do:**
```python
# Before (both files)
from sqlalchemy.ext.declarative import declarative_base

# After
from sqlalchemy.orm import declarative_base
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 4.2 Upgrade SQLAlchemy

**Risk Tier:** High
**Affected Files:** `requirements.txt`

**What to Do:**
```
SQLAlchemy>=2.0,<3
```

The legacy `session.query()` API still works in SQLAlchemy 2.0 with `legacy_query_interface=True` (default when using `sessionmaker`). The existing router code will continue to function without changes, but will emit deprecation warnings. Migrating to the new `select()` style is recommended but can be done incrementally post-upgrade.

**Complexity:** Trivial (upgrade) / Moderate (full migration to select() API) | **Effort:** S/L

---

### Phase 5: Dependency Cleanup

All items in this phase are independent and can be done in any order.

---

#### 5.1 Remove unused GraphQL packages

**Risk Tier:** Medium
**Affected Files:** `requirements.txt`

Remove these 5 packages — they are not imported anywhere in the application code:
```
# Remove:
graphene==2.1.9
graphql-core==2.3.2
graphql-relay==2.0.1
promise==2.3
Rx==1.6.1
```

**Verification:** `grep -r "graphene\|graphql\|promise\|Rx" app/` should return no results.

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 5.2 Remove stdlib backport packages

**Risk Tier:** Medium
**Affected Files:** `requirements.txt`

```
# Remove (built into Python 3.7+):
async-exit-stack==1.0.1
async-generator==1.10
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 5.3 Upgrade remaining dependencies

**Risk Tier:** Medium
**Affected Files:** `requirements.txt`

```
alembic>=1.15,<2
python-dotenv>=1.0,<2
python-multipart>=0.0.20
typing-extensions>=4.0,<5
Mako>=1.3,<2
click>=8.0,<9
certifi>=2024.0
charset-normalizer>=3.0,<4
idna>=3.7,<4
urllib3>=2.0,<3
```

Remove packages that are now transitive-only (let pip resolve them):
```
# Remove explicit pins for purely transitive deps:
cffi         # pulled in by cryptography
pycparser    # pulled in by cffi
greenlet     # pulled in by SQLAlchemy
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 5.4 Remove or replace dev-only packages

**Risk Tier:** Low
**Affected Files:** `requirements.txt`

**Option:** Replace `autopep8` + `pycodestyle` with `ruff` (faster, more comprehensive):
```
# Remove:
autopep8==1.5.7
pycodestyle==2.7.0
toml==0.10.2      # stdlib in Python 3.11+

# Add:
ruff>=0.4
```

Or simply remove them if linting is handled elsewhere.

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

### Phase 6: CI/CD + Container Updates

---

#### 6.1 Update GitHub Actions

**Risk Tier:** Medium
**Affected Files:** `.github/workflows/build-deploy.yml`

**What to Do:**
```yaml
# Before
- uses: actions/checkout@v2
- uses: actions/setup-python@v2
  with:
    python-version: "3.9"

# After
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
```

Also add `pytest` to `requirements.txt` (currently installed separately in CI — inconsistent).

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 6.2 Remove Heroku deploy step (if no longer used)

**Risk Tier:** Low
**Affected Files:** `.github/workflows/build-deploy.yml`

The `akhileshns/heroku-deploy@v3.12.12` action targets Heroku, which ended free plans. If Heroku is no longer the deployment target, remove this step to avoid CI failures from missing secrets.

**Complexity:** Trivial | **Effort:** S | **Automatable:** No (user decision)

---

### Phase 7: Codebase Hygiene

---

#### 7.1 Modernize typing imports

**Risk Tier:** Low
**Affected Files:** `app/routers/post.py:3`, `app/schemas.py` (after Phase 1 changes)

**What to Do:**
```python
# Before
from typing import List, Optional
def get_posts(..., search: Optional[str] = ""):

# After (Python 3.10+ syntax)
def get_posts(..., search: str | None = ""):
```

Change `List[schemas.PostOut]` → `list[schemas.PostOut]` in router `response_model`.

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes

---

#### 7.2 Remove dead commented-out code

**Risk Tier:** Low
**Affected Files:** `app/database.py:27–39`, `app/routers/post.py` (multiple comment blocks)

The psycopg2 raw connection code and the many commented-out cursor/raw SQL blocks in `post.py` are historical teaching artifacts. Remove them.

**Complexity:** Trivial | **Effort:** S | **Automatable:** No

---

#### 7.3 Fix `post == None` comparisons

**Risk Tier:** Low
**Affected Files:** `app/routers/post.py:83`, `app/routers/post.py:110`

**What to Do:**
```python
# Before
if post == None:

# After
if post is None:
```

**Complexity:** Trivial | **Effort:** S | **Automatable:** Yes (find-and-replace)

---

#### 7.4 (Optional) Migrate SQLAlchemy to `select()` API

**Risk Tier:** Low (Medium if left long-term)
**Affected Files:** All routers, `app/oauth2.py`

Replace legacy `session.query()` pattern with SQLAlchemy 2.0 `select()` style:

```python
# Before (legacy)
user = db.query(models.User).filter(models.User.id == token.id).first()

# After (SQLAlchemy 2.0)
from sqlalchemy import select
result = db.execute(select(models.User).where(models.User.id == token.id))
user = result.scalar_one_or_none()
```

This is optional for the upgrade (legacy API still works) but should be done before SQLAlchemy 3.x removes it. Consider doing this as a follow-up sprint.

**Complexity:** Moderate | **Effort:** L | **Automatable:** No

---

## 7. Validation Checklist

### Phase 0 Validation
- [ ] Lock file committed to repo
- [ ] `docker build` succeeds with `python:3.12-slim`
- [ ] `docker run` starts without errors

### Phase 1 Validation (Pydantic v2)
- [ ] `python -c "from app.config import settings"` — no ImportError
- [ ] `python -c "from app.schemas import Vote, PostOut, UserOut"` — no ImportError
- [ ] Full test suite: `pytest -v`
- [ ] Smoke test: `POST /users/` creates user, `POST /login` returns token

### Phase 2 Validation (Auth)
- [ ] `POST /login` with valid credentials returns JWT token
- [ ] `GET /posts/` with Bearer token succeeds
- [ ] `GET /posts/` without token returns 401
- [ ] Password verify: existing hashed password still verifiable after utils.py change
- [ ] `pip-audit` — no new CVEs

### Phase 3 Validation (FastAPI + Uvicorn)
- [ ] `uvicorn app.main:app --reload` starts without warnings
- [ ] All 4 routers respond correctly (smoke test each prefix: `/posts`, `/users`, `/login`, `/vote`)
- [ ] `pytest -v` — full suite passes

### Phase 4 Validation (SQLAlchemy)
- [ ] `alembic upgrade head` runs without error
- [ ] `pytest -v` — full suite passes (DB fixtures work correctly)
- [ ] ORM reads/writes verified (create post, read post, delete post)

### Phase 5 Validation (Cleanup)
- [ ] `pip install -r requirements.txt` — no resolution errors
- [ ] `python -c "import app.main"` — no ImportError
- [ ] `pytest -v` — full suite passes

### Phase 6 Validation (CI/CD)
- [ ] GitHub Actions workflow runs successfully on a push
- [ ] Python version reported in CI logs is 3.12
- [ ] All tests pass in CI

### Phase 7 Validation (Hygiene)
- [ ] `ruff check app/` — no lint errors
- [ ] `pytest -v` — full suite passes
- [ ] No `DeprecationWarning` in test output for `datetime.utcnow`

### Rollback Plan

Each phase should be a separate git branch/PR. To roll back:
1. Revert to the prior branch's `requirements.txt` and reinstall
2. No database schema changes occur in any phase (all schema is managed by Alembic separately)
3. Data written by the upgraded app is fully readable by the pre-upgrade app — no format changes

---

## Appendix A: Detected File Inventory

| File                                          | Relevance                                     |
|-----------------------------------------------|-----------------------------------------------|
| `requirements.txt`                            | All dependency versions — primary target      |
| `app/config.py`                               | Pydantic BaseSettings → pydantic-settings     |
| `app/schemas.py`                              | Pydantic v1 → v2 model syntax                 |
| `app/database.py`                             | SQLAlchemy declarative_base import            |
| `app/models.py`                               | SQLAlchemy ORM models (no changes needed)     |
| `app/oauth2.py`                               | python-jose → authlib; datetime.utcnow fix    |
| `app/utils.py`                                | passlib → bcrypt direct (or pwdlib)           |
| `app/routers/post.py`                         | .dict() → .model_dump(); dead code removal    |
| `app/routers/user.py`                         | .dict() → .model_dump()                       |
| `app/routers/auth.py`                         | No changes needed                             |
| `app/routers/vote.py`                         | No changes needed                             |
| `tests/conftest.py`                           | declarative_base import fix                   |
| `Dockerfile`                                  | python:3.9.7 → python:3.12-slim               |
| `.github/workflows/build-deploy.yml`          | Python 3.9 → 3.12; actions v2 → v4/v5        |

---

## Appendix B: Decision Log

### Decision 1: JWT library replacement

**Context:** `python-jose` is abandoned and has a known CVE.

| Option     | Package    | Pros                                           | Cons                                        |
|------------|------------|------------------------------------------------|---------------------------------------------|
| A          | `authlib`  | Actively maintained, standards-compliant, widely used | API differs from python-jose (moderate rewrite of oauth2.py) |
| B          | `python-jwt` | Simpler API, smaller footprint             | Fewer features, less widely adopted         |
| C          | Keep `python-jose` | Zero code change                     | Abandoned, CVE risk, blocks cryptography upgrade |

**Recommendation:** Option A (`authlib`). It is the most widely recommended replacement and the code change is confined to `app/oauth2.py` (~10 lines).

**Blocks:** Phase 2 items until decided.

---

### Decision 2: passlib replacement

**Context:** `passlib` is abandoned (2020); incompatible with `bcrypt ≥ 4.0`.

| Option | Approach             | Pros                                | Cons                                        |
|--------|----------------------|-------------------------------------|---------------------------------------------|
| A      | Pin `bcrypt<4`       | Zero code change                    | Defers risk; pins a dependency at old version |
| B      | Use `bcrypt` directly | Simple API, no extra dependency, removes passlib | ~5 lines of code change in utils.py |
| C      | Use `pwdlib`         | Modern passlib alternative, easy migration | Extra dependency; less proven              |

**Recommendation:** Option B (use `bcrypt` directly). The passlib abstraction provides little value for a single-scheme setup. The change is 5 lines and the risk is very low.

**Blocks:** Phase 2.2 until decided.

---

### Decision 3: psycopg2 vs psycopg3

**Context:** `psycopg2` 2.9.1 → patch bump available; alternatively migrate to `psycopg` (psycopg3), the modern successor.

| Option | Package       | Pros                                   | Cons                              |
|--------|---------------|----------------------------------------|-----------------------------------|
| A      | Patch bump `psycopg2` | Zero code change                | psycopg2 is in maintenance mode   |
| B      | Migrate to `psycopg` (psycopg3) | Modern, async-native, faster | API differs; requires code changes in `app/database.py` |

**Recommendation:** Option A for now (patch bump). psycopg3 migration is worthwhile long-term but is a separate effort.

---

### Decision 4: SQLAlchemy Query API migration

**Context:** Legacy `session.query()` API works in SQLAlchemy 2.0 but is scheduled for removal in 3.0.

| Option | Approach                | Pros                         | Cons                              |
|--------|-------------------------|------------------------------|-----------------------------------|
| A      | Leave as-is (works in 2.0) | No code change             | Will need to migrate before SA 3.0 |
| B      | Migrate all to `select()` now | Future-proof, cleaner  | ~40 lines across 5 files, moderate effort |

**Recommendation:** Do this as a follow-up after Phase 4 stabilizes. It is not required for the 2.0 upgrade.
