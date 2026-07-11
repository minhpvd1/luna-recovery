---
description: Use this skill when adding authentication, handling user input, working
  with secrets, creating API endpoints, or implementing payment/sensitive features.
  Provides comprehensive security checklist and patterns. Triggers on 'security review',
  'authentication', 'secrets'.
lifecycle: active
name: security-review
priority: 50
tier: 3
version: 1.0.1
---



# Security Review Skill

This skill ensures all code follows security best practices and identifies potential vulnerabilities.

## When to Activate


## Security Checklist

### 1. Secrets Management

#### FAIL: NEVER Do This
```typescript
const apiKey = "***"  // Hardcoded secret
const dbPassword = "password123" // In source code
```

#### PASS: ALWAYS Do This
```typescript
const apiKey = process.env.OPENAI_API_KEY
const dbUrl = process.env.DATABASE_URL

// Verify secrets exist
if (!apiKey) {
}
```

#### Verification Steps

### 2. Input Validation

#### Always Validate User Input
```typescript
import { z } from 'zod'

// Define validation schema
const CreateUserSchema = z.object({
})

// Validate before processing
export async function createUser(input: unknown) {
}
```

#### File Upload Validation
```typescript
function validateFileUpload(file: File) {



}
```

#### Verification Steps

### 3. SQL Injection Prevention

#### FAIL: NEVER Concatenate SQL
```typescript
// DANGEROUS - SQL Injection vulnerability
const query = `SELECT * FROM users WHERE email = '${userEmail}'`
await db.query(query)
```

#### PASS: ALWAYS Use Parameterized Queries
```typescript
// Safe - parameterized query
const { data } = await supabase

// Or with raw SQL
await db.query(
)
```

#### Verification Steps

### 4. Authentication & Authorization

#### JWT Token Handling
```typescript
// FAIL: WRONG: localStorage (vulnerable to XSS)
localStorage.setItem('token', token)

// PASS: CORRECT: httpOnly cookies
res.setHeader('Set-Cookie',
```

#### Authorization Checks
```typescript
export async function deleteUser(userId: string, requesterId: string) {


}
```

#### Row Level Security (Supabase)
```sql
-- Enable RLS on all tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can only view their own data
CREATE POLICY "Users view own data"

-- Users can only update their own data
CREATE POLICY "Users update own data"
```

#### Verification Steps

### 5. XSS Prevention

#### Sanitize HTML
```typescript
import DOMPurify from 'isomorphic-dompurify'

// ALWAYS sanitize user-provided HTML
function renderUserContent(html: string) {
}
```

#### Content Security Policy

Start strict and loosen only with a documented removal plan. Do not default to
`'unsafe-inline'` or `'unsafe-eval'`; they neutralize much of CSP's protection
and should be treated as temporary compatibility debt.

```typescript
// next.config.js
const securityHeaders = [
]
```

#### Verification Steps

### 6. CSRF Protection

#### CSRF Tokens
```typescript
import { csrf } from '@/lib/csrf'

export async function POST(request: Request) {


}
```

#### SameSite Cookies
```typescript
res.setHeader('Set-Cookie',
```

#### Verification Steps

### 7. Rate Limiting

#### API Rate Limiting
```typescript
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
})

// Apply to routes
app.use('/api/', limiter)
```

#### Expensive Operations
```typescript
// Aggressive rate limiting for searches
const searchLimiter = rateLimit({
})

app.use('/api/search', searchLimiter)
```

#### Verification Steps

### 8. Sensitive Data Exposure

#### Logging
```typescript
// FAIL: WRONG: Logging sensitive data
console.log('User login:', { email, password })
console.log('Payment:', { cardNumber, cvv })

// PASS: CORRECT: Redact sensitive data
console.log('User login:', { email, userId })
console.log('Payment:', { last4: card.last4, userId })
```

#### Error Messages
```typescript
// FAIL: WRONG: Exposing internal details
catch (error) {
}

// PASS: CORRECT: Generic error messages
catch (error) {
}
```

#### Verification Steps

### 9. Blockchain Security (Solana)

#### Wallet Verification
```typescript
import { verify } from '@solana/web3.js'

async function verifyWalletOwnership(
) {
}
```

#### Transaction Verification
```typescript
async function verifyTransaction(transaction: Transaction) {



}
```

#### Verification Steps

### 10. Dependency Security

#### Regular Updates
```bash
# Check for vulnerabilities
npm audit

# Fix automatically fixable issues
npm audit fix

# Update dependencies
npm update

# Check for outdated packages
npm outdated
```

#### Lock Files
```bash
# ALWAYS commit lock files
git add package-lock.json

# Use in CI/CD for reproducible builds
npm ci  # Instead of npm install
```

#### Verification Steps

## Security Testing

### Automated Security Tests
```typescript
// Test authentication
test('requires authentication', async () => {
})

// Test authorization
test('requires admin role', async () => {
})

// Test input validation
test('rejects invalid input', async () => {
})

// Test rate limiting
test('enforces rate limits', async () => {


})
```

## Pre-Deployment Security Checklist

Before ANY production deployment:


## Resources



**Remember**: Security is not optional. One vulnerability can compromise the entire platform. When in doubt, err on the side of caution.




## Examples

```bash
# Trigger: skill_view(name='security-review')
# Category: software-development
# Follow numbered steps, verify after each major step
```


## Industry Standards (2026)

- Security checklist: follow latest best practices from official docs
- Community patterns: check GitHub trending for new approaches
- Quality gate: test before deploy, verify after change
- Luna integration: load this skill when task matches domain

## Cross-References

- agentshield-security-scan
- safety-guard

## Pitfalls

- Verify file state trước khi edit (read-first pattern)
- Test changes trước khi commit
- Kiểm tra dependencies trước khi upgrade

## When to Use

- Task matches description/tags
- User explicitly requests
- No better-fit skill available

## When NOT to Use

- Simpler direct tool call suffices
- More specific skill exists

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



