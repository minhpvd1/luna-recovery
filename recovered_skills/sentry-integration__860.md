---
name: sentry-integration
description: Sentry error tracking integration. Use for error monitoring setup. Triggers on Sentry, error tracking, crash reporting, monitoring, alerting, DSN.
---

# Sentry Integration

## Setup (Next.js)
```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
});
```

## Capture Errors
```typescript
try {
  riskyOperation();
} catch (error) {
  Sentry.captureException(error);
}
```

## Custom Events
```typescript
Sentry.captureMessage('User completed onboarding', 'info');
Sentry.setTag('user_plan', 'premium');
Sentry.setContext('order', { id: 123, total: 99.99 });
```

## Rules
- Don't capture PII
- Set appropriate sample rates
- Use breadcrumbs for context
- Review and fix errors regularly