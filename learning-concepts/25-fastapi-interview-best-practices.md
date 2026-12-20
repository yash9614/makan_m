# FastAPI Interview Questions & Industry Best Practices

High-signal concepts drawn from progressive project implementations (in-memory APIs → SQLModel/SQLite → auth → file uploads → async + SSE → RAG/vision integrations).

These patterns appear repeatedly in real FastAPI codebases and technical interviews.

---

## Core Concepts

### 1. Path parameters vs Query parameters vs Request body
| Type | Use case | Example | Notes |
|------|----------|---------|-------|
| **Path** | Resource identity | `/reviews/{id}` | Required; part of the resource URL |
| **Query** | Filtering, pagination, search | `?play_name=&skip=0&limit=20` | Optional; does not change the resource |
| **Body** | Complex or bulk data | POST/PATCH JSON | Use a Pydantic model; lists belong here, not in the path |

**Interview tip:** Bulk operations almost always use the request body.

### 2. Why `response_model` matters
- Filters the output (hides internal fields).
- Documents the schema automatically in OpenAPI/Swagger.
- Prevents accidental data leakage.
- Prefer separate `Create`, `Read`, and `Update` models so clients cannot set `id` or immutable fields.

### 3. Dependency Injection with `Depends()`
Common uses:
- Database session (yield + close).
- Authentication / authorization.
- Shared configuration or validation.

Can be attached at the route level or on an entire `APIRouter`.

### 4. Lifespan (modern startup/shutdown)
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup: create tables, connect clients
    create_tables()
    yield
    # shutdown: close connections
```
Replaces the deprecated `@app.on_event("startup")`. Guarantees initialization happens before the first request.

### 5. Clean custom error handling
1. Define a domain exception class.
2. Register it once with `app.add_exception_handler(MyError, handler)`.
3. Raise the exception from any route.

Result: consistent JSON error shapes instead of stack traces or generic 500s.

### 6. SQLModel pattern
SQLModel = SQLAlchemy + Pydantic. One class can be both a table and a validated model.

Still split schemas:
- `Review` — table
- `ReviewCreate` — POST body
- `ReviewRead` — response
- `ReviewUpdate` — PATCH (only mutable fields)

### 7. Simple API-key authentication
```python
def verify_api_key(x_api_key: str = Header()):
    if x_api_key != API_KEY:
        raise HTTPException(status_code=401, detail="Invalid API Key")
    return x_api_key

@router.post("/", dependencies=[Depends(verify_api_key)])
```
Typical pattern: reads are public, writes require the header. This is **not** a production replacement for JWT or OAuth.

### 8. When to use `APIRouter`
- Split large applications into modules.
- Apply a common prefix, tags, and dependencies.
- Mount with `app.include_router()`.

### 9. File uploads
- Use `UploadFile` (or `list[UploadFile]` for multiple).
- Validate content type and size **early**.
- Process in a service layer.
- Save with unique filenames (UUID).
- Keep routes thin.

### 10. Concurrent I/O with `asyncio.gather`
```python
weather, places, rates = await asyncio.gather(
    get_weather(...),
    get_places(...),
    get_rates(...),
)
```
Runs independent network calls in parallel. Total latency ≈ slowest call.

### 11. Server-Sent Events (SSE)
Return a `StreamingResponse` with `media_type="text/event-stream"`.

Key points:
- Format: `event: name\ndata: {...}\n\n`
- Make payloads JSON-serializable (`model_dump()`, `isoformat()`).
- Set `Cache-Control: no-cache` so proxies do not buffer.
- Use `curl -N` to test (Swagger UI often fails to render the stream).

### 12. Status code philosophy
| Code | Meaning |
|------|---------|
| 200 / 201 | Success |
| 400 | Bad client input you explicitly catch |
| 401 | Authentication failure |
| 404 | Resource not found |
| 422 | Pydantic validation failure (automatic) |
| 500 | Unexpected server error |
| 503 | External dependency unavailable |

Prefer explicit exceptions over letting everything become a 500.

---

## Industry Best Practices

| Practice | Where seen | Why it matters |
|----------|------------|----------------|
| Separate Create / Read / Update models | Rangmanch, Kitaab Exchange | Prevents mass assignment, clearer API |
| Lifespan for initialization | Rangmanch+ | Reliable startup |
| Thin routes + service layer | RAG, Netra Vision, Yatra | Testability and reuse |
| Secrets in environment variables | All GenAI projects | Security |
| Custom exception handlers | Pincode lookup | Consistent error responses |
| Header dependency for simple auth | Kitaab Exchange | Clear public vs protected boundary |
| `response_model` on endpoints | Most projects | Stable, documented contracts |
| Enums for controlled fields | Dabbewala | Type safety + validation |
| Unique filenames on upload | Netra Vision | Avoid collisions |
| Early upload validation | Netra Vision, Vakil Vision | Fail fast |
| Concurrent I/O with `gather` | Yatra | Lower latency |
| Explicit process-local cache notes | Yatra | Honest about limitations |
| Structured JSON from LLM calls | Vakil Vision, Netra Vision | Reliable parsing |

---

## Common Interview Follow-ups

- How would you replace the static API key with JWT?
- How would you move the in-memory TTL cache to Redis?
- How do you test an endpoint that uses `Depends`?
- What happens if the database session is not closed?
- How do you version an API with routers (`/v1`)?
- When would you use `BackgroundTasks` vs a proper task queue?
- How do you stream large file uploads without loading them fully into memory?
- How do you add request ID / correlation ID logging?
- How would you add rate limiting?

---

## Quick Reference — Concepts by Project

| Project | Key Concepts Introduced |
|---------|-------------------------|
| Chai Point | Basic routing, path/query, Pydantic, `HTTPException` |
| Pincode Lookup | `field_validator`, custom exceptions + handlers, path vs body |
| Rangmanch | Lifespan, SQLModel, `Depends(session)`, full CRUD |
| Dabbewala | Enums, multiple routers, aggregation |
| Kitaab Exchange | Header auth dependency, one-to-many relationships |
| RAG | Multipart upload, external vector DB integration |
| Yatra | `asyncio.gather`, `StreamingResponse`/SSE, TTL cache |
| Netra Vision | Image upload + processing, vision model |
| Vakil Vision | PDF parsing + MongoDB + structured LLM output |

---

## Additional High-Value Tips

- Always set `response_model` even on simple endpoints — it documents the contract.
- Prefer `HTTPException` (or custom exceptions) over returning error dictionaries.
- Use `model_config = ConfigDict(from_attributes=True)` when returning ORM objects.
- For production auth, move from static API keys to JWT or OAuth2 with scopes.
- Keep OpenAPI descriptions meaningful — they become your living documentation.
- Test the happy path **and** the failure paths (401, 404, 422, 503).

---

*These patterns are taken directly from the working projects. Use them as the baseline for interviews and for building real services.*
