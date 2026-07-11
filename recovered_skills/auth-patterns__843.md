---
name: auth-patterns
description: Authentication and authorization patterns. Use for implementing auth. Triggers on authentication, authorization, JWT, OAuth, session, login, signup, RBAC, middleware.
---

# Auth Patterns

## JWT
```typescript
// Sign
const token = jwt.sign({ userId: 1 }, SECRET, { expiresIn: '7d' });
// Verify
const payload = jwt.verify(token, SECRET);
```

## OAuth2 (NextAuth)
```typescript
// [...nextauth].ts
providers: [
  GoogleProvider({ clientId: '', clientSecret: '' }),
  GitHubProvider({ clientId: '', clientSecret: '' }),
]
```

## RBAC
```typescript
const permissions = {
  admin: ['read', 'write', 'delete'],
  editor: ['read', 'write'],
  viewer: ['read'],
};
```

## Rules
- Hash passwords with bcrypt (cost 12+)
- Use httpOnly cookies for sessions
- Implement CSRF protection
- Rate limit login attempts