# Security & Architectural Risk Report

**Repository:** fastapi-course-sanjeev
**Date:** 2026-03-11
**Analyzer:** Claude Code (claude-sonnet-4-6)

---

## Security Vulnerabilities

### Critical

**1. CORS wildcard + credentials (`app/main.py:14-22`)**
```python
origins = ["*"]
app.add_middleware(CORSMiddleware, allow_origins=origins, allow_credentials=True, ...)
```
Combining `allow_origins=["*"]` with `allow_credentials=True` is rejected by browsers and is a CSRF risk. You must specify explicit origins when using credentials.

**2. Hardcoded secrets in version control (`docker-compose-dev.yml:12-19`)**
```
DATABASE_PASSWORD=password123
SECRET_KEY=09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7
```
Both are committed to the repo. Anyone with read access can forge JWTs and connect to the database. Use `.env` files (which are gitignored) or Docker secrets.

**3. Password echoed in CI (`build-deploy.yml:92-98`)**
```yaml
echo ${{secrets.PROD_PASSWORD}} | sudo -S systemctl restart api
```
This writes the production password to the Actions log. Use SSH key-based authentication instead of password-based SSH.

---

### High

**4. No rate limiting on `/login`**
Brute force is unrestricted. Add `slowapi` or a reverse-proxy-level rate limit.

**5. Unauthenticated user retrieval (`app/routers/user.py:30-37`)**
`GET /users/{id}` requires no auth and exposes user emails by integer ID iteration.

**6. No password strength validation (`app/routers/user.py:16-27`)**
Single-character passwords are accepted at registration.

**7. `Vote.dir` allows negative values (`app/schemas.py:66`)**
`conint(le=1)` constrains the upper bound only. Should be `conint(ge=0, le=1)`.

**8. Missing authorization on `GET /posts/{id}` (`app/routers/post.py:56-69`)**
Authentication is required but any authenticated user can read any post regardless of ownership. Inconsistent with delete/update endpoints that check `owner_id`.

**9. 404 vs 403 leaks post existence (`app/routers/post.py:83-89`)**
Returning distinct status codes reveals whether a resource exists to unauthorized callers. Return 404 in both cases.

**10. `datetime.utcnow()` deprecated (`app/oauth2.py:23`)**
Creates a naive datetime; use `datetime.now(timezone.utc)` instead. Naive/aware mismatches can cause token validation failures on certain JWT libraries.

---

### Medium

**11. No input length constraints (`app/schemas.py:8-12`)**
`title` and `content` are unbounded `str`. Multi-megabyte payloads will be accepted, stored, and returned.

**12. No DB connection retry (`app/database.py`)**
The commented-out retry code was removed. A transient DB restart crashes the app immediately.

**13. No logging anywhere**
Authentication failures, authorization denials, and errors are silently swallowed. Forensic investigation of any incident is impossible.

**14. No refresh token mechanism (`app/oauth2.py`)**
Tokens expire with no way to renew silently. Users get hard-logged-out.

---

## Dependency & Runtime Risks

The entire dependency tree is from 2021. Key risks:

| Package | Pinned Version | Risk |
|---|---|---|
| `fastapi` | 0.68.0 (Aug 2021) | 3+ years of security patches missing |
| `starlette` | 0.14.2 (2020) | CVEs fixed in later versions |
| `cryptography` | 3.4.8 | Multiple CVEs since (e.g. CVE-2023-23931) |
| `urllib3` | 1.26.6 | ReDoS and connection pool issues fixed since |
| `python-jose` | 3.3.0 | JWT handling edge cases fixed since |
| `pydantic` | 1.8.2 | Uses deprecated `BaseSettings` import path |

**Python runtime** in `Dockerfile` is `python:3.9.7` — Python 3.9 reached end-of-life October 2025, meaning no further security patches.

---

## Architectural Risks

**15. No HTTPS in nginx config**
Only `listen 80` configured. JWTs and credentials transit in plaintext.

**16. `String` columns have no DB-level max length (`app/models.py:14-15`)**
No constraint enforcement at the storage layer even if Pydantic validation is added later.

**17. `PostOut` schema has a capitalized field name `Post` (`app/schemas.py:37-42`)**
Unusual naming that makes serialization fragile and the schema hard to consume from clients.

**18. Test fixtures use hard-coded credentials (`tests/conftest.py:52-53`)**
`password123` and a real-looking email. Not a direct runtime risk but poor practice that tends to bleed into non-test code.

---

## Remediation Priority

| Priority | Action |
|---|---|
| **Immediate** | Fix CORS origins; move secrets out of `docker-compose-dev.yml`; fix CI password echo |
| **Short-term** | Add rate limiting; add auth to `GET /users/{id}`; add password validation; fix `Vote.dir` bounds; upgrade Python to 3.11+; run `pip-audit` |
| **Medium-term** | Add request body length limits; add structured logging; add DB retry logic; configure HTTPS |
| **Ongoing** | Pin dependencies to a current baseline and enable Dependabot |
