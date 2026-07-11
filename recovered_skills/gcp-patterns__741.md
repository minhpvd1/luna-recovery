---
name: gcp-patterns
description: Google Cloud Platform patterns. Use for GCP operations. Triggers on GCP, Google Cloud, Cloud Run, BigQuery, Firestore, Cloud Functions.
---

# GCP Patterns

## Cloud Run
```bash
gcloud run deploy service --image gcr.io/project/image --platform managed
```

## Firestore
```typescript
import { Firestore } from '@google-cloud/firestore';
const db = new Firestore();
await db.collection('users').doc('id').set({ name: 'John' });
```

## BigQuery
```typescript
import { BigQuery } from '@google-cloud/bigquery';
const bq = new BigQuery();
const [rows] = await bq.query('SELECT * FROM dataset.table LIMIT 10');
```

## Rules
- Use service accounts
- Enable audit logging
- Use VPC connector for private access