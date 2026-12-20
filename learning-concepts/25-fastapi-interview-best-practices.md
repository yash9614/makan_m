# FastAPI Interview Questions & Industry Best Practices

High-signal concepts drawn from progressive project implementations (in-memory APIs → SQLModel/SQLite → auth → file uploads → async + SSE → RAG/vision integrations).

These are the patterns that appear repeatedly in real FastAPI codebases and interviews.

---

## Core Concepts

### 1. What is the difference between path parameters, query parameters, and request body?
- **Path**: Resource identifiers (`/reviews/{id}`). Required by design.
- **Query**: Optional filters, pagination, search (`?play_name=&skip=0&limit=20`).
- **Body**: Complex data for POST/PUT/PATCH. Use a Pydantic model. Bulk lists belong in the body, not the path.

### 2. Why use `response_model`?
It filters the output, documents the schema in OpenAPI, and prevents accidental leakage of internal fields. Always prefer separate Create / Read / Update models.

### 3. What is `Depends()` used for?
Dependency injection. Common uses:
- Database session (`get_session` that yields and closes).
- Authentication (API key header check).
- Shared validation or configuration.

Attach at route or router level.

### 4. Lifespan vs old `@app.on_event`?
Modern style uses an `@asynccontextmanager` lifespan function. Code before `yield` runs on startup (create tables, connect clients); code after runs on shutdown. Preferred over the deprecated event handlers.

### 5. How do you handle custom domain errors cleanly?
Raise custom exception classes, then register them with `app.add_exception_handler()`. This gives consistent JSON error shapes instead of unhandled 500s or generic messages.

### 6. SQLModel vs plain SQLAlchemy + Pydantic?
SQLModel combines both. One class can be a table (`table=True`) and a validated model. Still split into Create/Read/Update schemas so clients cannot set `id` or immutable fields.

### 7. How is simple API-key auth usually done in FastAPI?
```python
def verify_api_key(x_api_key: str = Header()):
    if x_api_key != API_KEY:
        raise HTTPException(401, "Invalid API Key")
    return x_api_key

@router.post("/", dependencies=[Depends(verify_api_key)])
```
Reads stay public; writes are protected. Not a replacement for JWT/OAuth in production.

### 8. When and why use `APIRouter`?
To split large apps into modules (users, books, reviews). You can set prefix, tags, and common dependencies on the router. Then `app.include_router()`.

### 9. How do you handle file uploads?
`UploadFile` (or `list[UploadFile]`). Validate content-type and size early. Process in a service layer. Save with unique names. Keep the route thin.

### 10. What is the purpose of `asyncio.gather`?
Run independent I/O-bound calls concurrently (weather + currency + places) instead of sequential awaits. Reduces total latency to the slowest call.

### 11. How do you implement Server-Sent Events (SSE)?
Return a `StreamingResponse` with `media_type="text/event-stream"`. Yield properly formatted events (`event: ...\ndata: ...\n\n`). Make payloads JSON-serializable (call `model_dump()` on Pydantic models, `isoformat()` on dates). Set `Cache-Control: no-cache`.

### 12. Status code philosophy
- 200/201 for success
- 400 for bad client input you catch yourself
- 401 for auth failure
- 404 for resource not found
- 422 for Pydantic validation failure (automatic)
- 500 only for unexpected server errors
- 503 for external dependency down

Prefer explicit exceptions over letting everything become 500.

---

## Industry Best Practices Observed in the Projects

| Practice | Where it appears | Why it matters |
|----------|------------------|----------------|
| Separate Create/Read/Update models | Rangmanch, Kitaab Exchange | Prevents mass assignment and documents the API |
| Lifespan for table creation / startup | Rangmanch and later | Reliable initialization |
| Thin routes + service layer | RAG, Netra Vision, Yatra | Easier testing and reuse |
| Environment variables for secrets | All GenAI projects | Never hardcode keys |
| Custom exception handlers | Pincode lookup | Consistent, clean error responses |
| Header dependency for simple auth | Kitaab Exchange | Clear separation of public reads vs protected writes |
| `response_model` everywhere | Most projects | Stable, documented responses |
| Enum for controlled fields | Dabbewala | Type safety + validation |
| Unique filenames on upload | Netra Vision | Avoid collisions |
| Early validation of uploads | Netra Vision, Vakil Vision | Fail fast before expensive processing |
| Concurrent I/O with `gather` | Yatra | Better latency |
| Process-local TTL cache (noted as non-Redis) | Yatra | Honest about limitations |
| Structured JSON from LLM calls | Vakil Vision, Netra Vision | Reliable parsing |

---

## Common Interview Follow-ups

- How would you add JWT authentication instead of a static API key?
- How would you move the in-memory cache to Redis?
- How do you test a FastAPI endpoint that uses `Depends`?
- What happens if you forget to close the database session?
- How do you version an API (`/v1/...`) with routers?
- When would you choose `BackgroundTasks` vs a queue (Celery/RQ)?
- How do you handle large file uploads without loading everything into memory?

---

## Quick Reference — Concepts by Project

| Project | Key Concepts Introduced |
|---------|-------------------------|
| Chai Point | Basic routing, path/query, Pydantic, HTTPException |
| Pincode Lookup | field_validator, custom exceptions + handlers, path vs body |
| Rangmanch | Lifespan, SQLModel, Depends(session), full CRUD |
| Dabbewala | Enums, multiple routers, aggregation |
| Kitaab Exchange | Header auth dependency, one-to-many relationships |
| RAG | Multipart upload, external vector DB integration |
| Yatra | asyncio.gather, StreamingResponse/SSE, TTL cache |
| Netra Vision | Image upload + processing, vision model |
| Vakil Vision | PDF parsing + MongoDB + forced structured LLM output |

---

*These patterns are the ones that actually appear in the working projects. Use them as the baseline for both interviews and real services.*
