---
name: supabase-integration
description: Supabase integration. Use for Supabase database, auth, storage. Triggers on Supabase, PostgreSQL, realtime, Row Level Security, RLS, storage.
---

# Supabase Integration

## Setup
```typescript
import { createClient } from '@supabase/supabase-js';
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
```

## Query
```typescript
const { data, error } = await supabase
  .from('users')
  .select('*')
  .eq('status', 'active')
  .order('created_at', { ascending: false })
  .limit(10);
```

## Auth
```typescript
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'secure-password',
});
```

## Rules
- Always use RLS policies
- Handle errors properly
- Use realtime for live updates