---
name: vercel-patterns
description: Vercel platform patterns. Use for Vercel deployment. Triggers on Vercel, Edge Functions, Serverless, ISR, preview deployment.
---

# Vercel Patterns

## Edge Functions
```typescript
export const config = { runtime: 'edge' };
export default function handler(req) {
  return new Response('Hello from Edge!');
}
```

## ISR (Incremental Static Regeneration)
```typescript
export async function getStaticProps() {
  return { props: { data }, revalidate: 60 };
}
```

## API Routes
```typescript
// app/api/route.ts
export async function GET() {
  return Response.json({ data });
}
```

## Rules
- Use Edge for low latency
- Use Serverless for heavy compute
- Configure regions for performance
- Use preview deployments for PRs