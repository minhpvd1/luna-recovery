---
name: api-design
description: RESTful API design and implementation. Use when the user asks to design, build, or review APIs. Triggers on API, REST, endpoint, route, middleware, authentication, rate limiting.
---

# API Design

## RESTful Conventions
- GET /resources → list
- POST /resources → create
- GET /resources/:id → read
- PUT /resources/:id → update (full)
- PATCH /resources/:id → update (partial)
- DELETE /resources/:id → delete

## Response Format
```json
{
  "data": { ... },
  "meta": { "page": 1, "total": 100 },
  "error": null
}
```

## Status Codes
- 200 OK, 201 Created, 204 No Content
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
- 422 Unprocessable Entity, 429 Too Many Requests
- 500 Internal Server Error

## Security
- Authentication (JWT/OAuth)
- Rate limiting
- Input validation
- CORS configuration
- Request size limits
