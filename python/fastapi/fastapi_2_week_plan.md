# 2-Week Plan: Learn FastAPI as a Python Developer

**Assumptions:** You're comfortable with Python (including type hints), HTTP, and basic databases. You have **6 hours a week**, split into five or six sessions of 1 to 1.5 hours. You'll skip Python basics and focus on what's specific to FastAPI: type-driven validation, dependency injection, async, and production habits. By the end you'll have built and tested a small authenticated API with a database.

**Keep open all fortnight**
- [FastAPI Tutorial - User Guide](https://fastapi.tiangolo.com/tutorial/): it's designed so you can build a complete application with the Tutorial alone, then extend it with the Advanced User Guide
- [Pydantic docs](https://docs.pydantic.dev/latest/): FastAPI's validation layer
- [Starlette docs](https://www.starlette.io): the ASGI toolkit FastAPI is built on

---

## Week 1 (6 hours): Core FastAPI

**Goal:** Build a working CRUD API with validation, routers, and dependency injection.

### Session 1 (1 hr): Setup and first steps
- Install with `uv add "fastapi[standard]"`, or with pip using `pip install "fastapi[standard]"` in a virtual environment.
- Running `fastapi dev` starts a development server with auto-reload and interactive API docs at `/docs`. Spend time in that Swagger UI, since it's your main debugging tool.
- Path operations, path and query parameters, and how type hints drive parsing and validation
- Read: [First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/), [Path Parameters](https://fastapi.tiangolo.com/tutorial/path-params/), [Query Parameters](https://fastapi.tiangolo.com/tutorial/query-params/)

**Exercise 1:** Build `GET /items/{item_id}` with an optional `q` query parameter and a `limit` that must be between 1 and 100. Send bad inputs from `/docs` and read the automatic 422 responses.

### Session 2 (1 hr): Pydantic models and request bodies
- Request bodies as Pydantic models, field constraints, nested models, and `response_model` (to control exactly what is returned)
- Separate models for create, update, and read (for example `ItemCreate`, `ItemUpdate`, `ItemRead`), so internal fields never leak
- Make sure you're reading Pydantic v2 material. FastAPI's docs include a migration guide from Pydantic v1 to v2, which matters because older blog posts use v1 syntax.
- Read: [Request Body](https://fastapi.tiangolo.com/tutorial/body/), [Body - Fields](https://fastapi.tiangolo.com/tutorial/body-fields/), [Response Model](https://fastapi.tiangolo.com/tutorial/response-model/)

**Exercise 2:** Model a `User` with an email, a password on create, and a response model that omits the password. Add a validator that rejects weak passwords.

### Session 3 (1 hr): CRUD, errors, and status codes
- Proper status codes (201, 204, 404, 409), `HTTPException`, and custom exception handlers
- `PUT` vs `PATCH` semantics, and partial updates with `model_dump(exclude_unset=True)`
- Read: [Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/) and [Body - Updates](https://fastapi.tiangolo.com/tutorial/body-updates/)

**Exercise 3:** Implement full CRUD for `bookmarks` (url, title, tags) against an in-memory dict, with correct status codes and a 404 for missing items.

### Session 4 (1.5 hrs): Dependency injection
- This is FastAPI's most distinctive feature: functions (or classes) declared with `Depends()` that provide things like database sessions, the current user, or shared query parameters
- The docs cover classes as dependencies, sub-dependencies, global dependencies, and dependencies with `yield` (for setup and cleanup such as opening and closing a session)
- Read: [Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) through "Dependencies with yield"

**Exercise 4:** Write a `Pagination` dependency (`skip`, `limit`) and a `get_current_user` dependency (stub it with a header for now). Use both on several endpoints.

### Session 5 (1.5 hrs): Structure and the Week 1 project
- Splitting into modules with `APIRouter`, prefixes, tags, and a sensible layout (`routers/`, `schemas/`, `services/`, `main.py`)
- Read: [Bigger Applications - Multiple Files](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

**Week 1 project:** A **bookmarks API** with users, bookmarks, and tags. Include filtering by tag, pagination, separate create/read/update schemas, and routers split into files. Keep storage in memory; the database comes next week.

---

## Week 2 (6 hours): Real-World Concerns

**Goal:** Add a real database, authentication, tests, and deployment basics.

### Session 6 (1.5 hrs): Database access
- Use SQLAlchemy 2.x (see the [SQLAlchemy 2.0 docs](https://docs.sqlalchemy.org/en/20/)) or [SQLModel](https://sqlmodel.tiangolo.com), which combines SQLAlchemy and Pydantic models from the same author as FastAPI
- A session-per-request dependency using `yield`, and why you shouldn't share one global session
- Schema migrations with [Alembic](https://alembic.sqlalchemy.org), and keeping ORM models separate from API schemas
- Read: [SQL Databases](https://fastapi.tiangolo.com/tutorial/sql-databases/)

**Exercise 5:** Move your bookmarks API to SQLite or Postgres. Replace the in-memory dict with a session dependency, and add an Alembic migration that adds a column.

### Session 7 (1 hr): Authentication
- OAuth2 password flow with JWT bearer tokens, password hashing with a maintained library, and protecting routes with a `get_current_user` dependency
- Follow the current recommendation in the [Security tutorial](https://fastapi.tiangolo.com/tutorial/security/), because hashing library choices have changed over time
- Authorization basics: users should only access their own bookmarks

**Exercise 6:** Add `/register` and `/token`, protect all bookmark routes, and make sure user A can't read or delete user B's bookmarks (return 404 rather than 403 to avoid leaking existence).

### Session 8 (1 hr): Async, background work, and middleware
- `async def` vs `def`: the docs cover Background Tasks, Lifespan Events, and Advanced Middleware. Rule of thumb: use `async def` only if everything you call inside is awaitable, otherwise use plain `def`, which FastAPI runs in a threadpool.
- Never call blocking code (sync DB drivers, `requests`, `time.sleep`) inside an `async def` handler
- Lifespan events for startup and shutdown (connection pools, caches), CORS middleware, and request logging middleware
- Read: [Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/), [Lifespan Events](https://fastapi.tiangolo.com/advanced/events/), [Concurrency and async/await](https://fastapi.tiangolo.com/async/)

**Exercise 7:** Add a background task that logs an audit entry whenever a bookmark is created. Then add a deliberately blocking call inside an `async def` endpoint, load it with a few concurrent requests, and watch what happens to latency.

### Session 9 (1 hr): Testing
- `TestClient` (built on httpx), pytest fixtures, and a separate test database
- `app.dependency_overrides` to swap out auth or the database in tests, which is where dependency injection pays off
- Read: [Testing](https://fastapi.tiangolo.com/tutorial/testing/) and [Testing a Database](https://fastapi.tiangolo.com/how-to/testing-database/)

**Exercise 8:** Write tests for registration, login, CRUD, and the "can't access another user's bookmark" rule. Aim for around 80% coverage on your routes.

### Session 10 (1.5 hrs): Configuration, deployment, and the capstone
- Settings via environment variables with [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- Dockerize the app, run with Uvicorn (and multiple workers, or a process manager) in production, and add a health check endpoint
- Read: [Deployment](https://fastapi.tiangolo.com/deployment/)

**Capstone:** Finish and polish your bookmarks API:
- Auth, database with a migration, tests, configuration via environment variables, and a Dockerfile
- A README covering setup, endpoints, and design decisions
- Optional stretch: rate limiting, structured logging, or a simple frontend

---

## Topics to Study Further

| Area | Why it matters |
|---|---|
| **Async database access** | Async SQLAlchemy sessions, connection pooling, and avoiding blocking calls |
| **Advanced security** | OAuth2 scopes, refresh tokens, API keys, and rate limiting |
| **WebSockets and streaming** | Real-time features, server-sent events, and streaming responses |
| **Background job systems** | Celery, RQ, or arq for work that outlives a request |
| **Observability** | Structured logging, metrics, and OpenTelemetry tracing |
| **API design and versioning** | Pagination styles, error formats, idempotency, and deprecation |
| **Performance and scaling** | Profiling, caching with Redis, and worker tuning |
| **OpenAPI and client generation** | Generating typed clients from your API's schema |

---

## Tips for Making It Stick

1. **Use `/docs` constantly.** The interactive docs are the fastest way to see what your type hints produce.
2. **Separate your schemas.** Don't use one model for the database, the request, and the response.
3. **Respect the async boundary.** Plain `def` is perfectly fine and often safer than `async def` with a blocking call inside.
4. **Lean on dependencies.** Database sessions, auth, and pagination belong in `Depends()`, which also makes testing easier.
5. **Check which Pydantic version a tutorial uses.** Pydantic v1 and v2 differ in method names and config, so old snippets may not run.

*Note: The FastAPI tutorial structure and install commands were confirmed while preparing this plan. The Pydantic, SQLAlchemy, and other third-party links are from general knowledge, and docs sites reorganize, so search the page title if one has moved.*
