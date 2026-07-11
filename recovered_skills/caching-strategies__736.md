---
name: caching-strategies
description: Advanced caching strategies. Use for implementing multi-layer caching. Triggers on cache, Redis, CDN, stale-while-revalidate, ETag, cache invalidation.
---

# Caching Strategies

## HTTP Caching
- Cache-Control: max-age=3600
- ETag for conditional requests
- stale-while-revalidate

## Application Cache
```typescript
const cache = new Map();
async function getCached(key, fetcher, ttl) {
  const cached = cache.get(key);
  if (cached && Date.now() < cached.expiry) return cached.data;
  const data = await fetcher();
  cache.set(key, { data, expiry: Date.now() + ttl });
  return data;
}
```

## Rules
- Cache at highest level possible
- Always set TTL
- Invalidate on write
- Monitor hit rate