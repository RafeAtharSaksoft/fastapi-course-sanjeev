# Code Review

**Repository:** fastapi-course-sanjeev
**Date:** 2026-03-11
**Reviewer:** Claude Code (claude-sonnet-4-6)

---

## Critical Bugs

**1. Type annotation bug — `app/calculations.py:1`**
```python
def add(num1: int, num2: 2):  # `2` is a default value, not a type
```
`num2: 2` assigns a default value of `2`, not a type annotation of `int`. The function signature is broken. Tests pass only by coincidence because callers always supply both arguments.

Fix:
```python
def add(num1: int, num2: int):
```

---

**2. `Vote.dir` allows negative values — `app/schemas.py:66`**
```python
dir: conint(le=1)  # accepts -∞ to 1
```
The vote logic in `app/routers/vote.py:24` only handles `1` (upvote) and `0` (remove). Any negative value silently falls into the remove branch. Should be:
```python
dir: conint(ge=0, le=1)
```

---

**3. Mutating a Pydantic model instance — `app/routers/user.py:20`**
```python
user.password = hashed_password  # Pydantic models are effectively immutable
```
Pydantic v1 models allow mutation only if `allow_mutation = True` is set in `Config`. This is fragile and incorrect. Use a dict instead:
```python
user_dict = user.dict()
user_dict['password'] = utils.hash(user_dict['password'])
new_user = models.User(**user_dict)
```

---

**4. `get_current_user` can return `None` — `app/oauth2.py:52-54`**
```python
user = db.query(models.User).filter(models.User.id == token.id).first()
return user  # None if user was deleted after token was issued
```
If the user account is deleted, this returns `None` silently. Every downstream route assumes a valid user object — this is a latent crash. Add a guard:
```python
if user is None:
    raise credentials_exception
return user
```

---

**5. SQLAlchemy query result / response schema mismatch — `app/routers/post.py:35-37`**
```python
posts = db.query(models.Post, func.count(...).label("votes"))...
return posts
```
This returns a list of `Row` tuples `(Post, int)`, but the response model is `List[schemas.PostOut]`, which expects `{"Post": ..., "votes": ...}`. This either silently returns wrong data or crashes at runtime. Explicit mapping is needed:
```python
return [{"Post": row[0], "votes": row[1]} for row in posts]
```
The same mismatch exists in `get_post` at line 62-63.

---

## Design Issues

**6. Wrong type hint on `current_user` — multiple routers**

In `app/routers/post.py:19`, `57`, `76`, `97` and `app/routers/vote.py`:
```python
current_user: int = Depends(oauth2.get_current_user)
```
`get_current_user` returns a `models.User` object, not an `int`. The correct annotation is:
```python
current_user: models.User = Depends(oauth2.get_current_user)
```
This misleads anyone reading the code and suppresses IDE type checking.

---

**7. `current_user` fetched but never used — `app/routers/post.py:19`**
```python
def get_posts(..., current_user: int = Depends(oauth2.get_current_user), ...):
```
The parameter is declared (enforcing auth) but never referenced in the function body. This is fine if the intent is auth-gating only, but it should be documented with a comment:
```python
_: models.User = Depends(oauth2.get_current_user)  # auth required
```

---

**8. No response model on vote endpoints — `app/routers/vote.py:12`**
```python
@router.post("/", status_code=status.HTTP_201_CREATED)
def vote(...):
    return {"message": "successfully added vote"}
```
No `response_model` means FastAPI won't validate or document the response. Define a minimal schema or use `response_model=dict`.

---

**9. Duplicate query logic — `app/routers/post.py:35-38`, `62-65`**
The posts-with-vote-counts query (outer join + group_by) is copy-pasted verbatim in `get_posts` and `get_post`. Extract to a helper function or repository layer.

---

**10. `PostOut.Post` capitalized field — `app/schemas.py:37-42`**
```python
class PostOut(BaseModel):
    Post: Post  # capital P
    votes: int
```
Python convention is lowercase field names. This is also the key callers must use when constructing `PostOut` instances. Rename to `post: Post` and update all construction sites.

---

**11. `username` field used for email — `app/routers/auth.py:14`**
```python
models.User.email == user_credentials.username
```
`OAuth2PasswordRequestForm` names the field `username`, but the app authenticates by email. This works but confuses clients (Swagger UI shows "Username" for what should be "Email"). Document this clearly or create a custom form class.

---

**12. Magic numbers for vote direction — `app/routers/vote.py:24`**
```python
if (vote.dir == 1):
```
Replace with an `IntEnum`:
```python
class VoteDir(IntEnum):
    REMOVE = 0
    ADD = 1
```
This makes the intent explicit and enables IDE/type-checker support.

---

**13. `orm_mode = True` duplicated across three schemas — `app/schemas.py`**
The same `class Config: orm_mode = True` block appears on `UserOut`, `Post`, and `PostOut`. Create a base class:
```python
class ORMBase(BaseModel):
    class Config:
        orm_mode = True
```

---

**14. Inconsistent null checks — `app/routers/post.py:83, 110`; `app/routers/user.py:33`**
```python
if post == None:   # non-Pythonic
```
Use `if post is None:` or `if not post:` consistently throughout.

---

**15. Inconsistent error messages — `app/routers/post.py:67, 85`**
- `"post with id: {id} was not found"`
- `"post with id: {id} does not exist"`

Pick one phrasing and apply it everywhere.

---

## Dead Code & Unused Imports

**16. Dead code in `app/database.py:27-38`**
Large commented-out block of raw `psycopg2` connection code. Remove it — git history preserves it if needed.

**17. Commented-out line in `app/main.py:10`**
```python
# models.Base.metadata.create_all(bind=engine)
```
Alembic handles migrations; this line should simply be deleted. Its presence creates confusion about the migration strategy.

**18. Commented-out raw SQL in `app/routers/post.py`**
Multiple blocks of legacy raw SQL (cursor-based) are commented out inline. Remove them entirely.

**19. Unused imports across routers**

| File | Unused |
|---|---|
| `app/routers/post.py:1` | `FastAPI` |
| `app/routers/user.py:1` | `FastAPI`, `Response` |
| `app/routers/vote.py:1` | `FastAPI`, `Response` |
| `app/main.py:4` | `models` (since line 10 is commented out) |
| `app/main.py:7` | `settings` |
| `tests/database.py:5` | `declarative_base`, `alembic.command` |
| `tests/conftest.py:13` | `alembic.command` |

---

## Test Quality

**20. Debug `print` left in test fixture — `tests/conftest.py:28`**
```python
print("my session fixture ran")
```
Remove before merging.

**21. Table teardown/setup on every test — `tests/conftest.py:27-29`**
```python
Base.metadata.drop_all(bind=engine)
Base.metadata.create_all(bind=engine)
```
Recreating the entire schema for every test is slow. Use database transactions that rollback after each test, or at minimum move schema creation to a `session`-scoped fixture and use per-test transaction rollbacks.

**22. Double session close — `tests/conftest.py:35, 45`**
The `session` fixture closes the session at line 35. The `override_get_db` function inside `client` closes it again in its `finally` block. The override should not close a session it doesn't own.

**23. Validation without assertions — `tests/test_posts.py:8-10`**
```python
posts_map = map(validate, res.json())
posts_list = list(posts_map)
```
The result is computed but never used in any assertion. Either add assertions or remove the validation.

**24. Typo in test function name — `tests/test_calculations.py:34`**
```python
def test_divde():  # should be test_divide
```

**25. Fixture declared but unused — `tests/test_posts.py:5-6`, `17-18`**
```python
def test_get_all_posts(authorized_client, test_posts):
```
`test_posts` is in scope but never referenced in the assertions. If it's only needed to populate the DB, rename it `_test_posts` or add a comment.

---

## Summary

| Category | Count |
|---|---|
| Critical bugs | 5 |
| Design issues | 10 |
| Dead code / unused imports | 9 |
| Test quality issues | 6 |

The most impactful fixes in order: (1) query/schema mismatch in post routes — likely a runtime failure; (2) missing `None` guard in `get_current_user`; (3) Pydantic model mutation in user creation; (4) type annotation bug in `calculations.py`.
