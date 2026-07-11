---
name: fastapi-patterns
description: FastAPI development patterns. Use when building APIs with FastAPI. Triggers on FastAPI, Pydantic, API, endpoint, dependency injection, async Python.
---

# FastAPI Patterns

## Project Structure
```
app/
  main.py
  routers/
    users.py
    items.py
  models/
    schemas.py
  services/
    user_service.py
  dependencies.py
```

## Endpoint Pattern
```python
@router.post('/users', response_model=UserResponse)
async def create_user(
    data: UserCreate,
    db: Session = Depends(get_db)\):
    return await user_service.create(db, data)
```

## Rules
- Pydantic models for request/response
- Dependency injection for DB, auth
- Async for I/O operations
- Proper error handling with HTTPException