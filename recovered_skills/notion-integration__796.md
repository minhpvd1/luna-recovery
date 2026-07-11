---
name: notion-integration
description: Notion API integration. Use for Notion database/page operations. Triggers on Notion, database, page, block, workspace, knowledge base.
---

# Notion Integration

## Setup
```typescript
import { Client } from '@notionhq/client';
const notion = new Client({ auth: process.env.NOTION_API_KEY });
```

## Query Database
```typescript
const response = await notion.databases.query({
  database_id: 'xxx',
  filter: { property: 'Status', select: { equals: 'Done' } },
});
```

## Create Page
```typescript
await notion.pages.create({
  parent: { database_id: 'xxx' },
  properties: { Name: { title: [{ text: { content: 'New Page' } }] } },
});
```

## Rules
- Use pagination for large databases
- Handle rate limits (3 req/sec)
- Cache frequently accessed data