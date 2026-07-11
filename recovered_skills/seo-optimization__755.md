---
name: seo-optimization
description: SEO optimization patterns. Use for improving search visibility. Triggers on SEO, meta tags, sitemap, structured data, Open Graph, search engine.
---

# SEO Optimization

## Meta Tags
```html
<title>Page Title - Site Name</title>
<meta name="description" content="Page description">
<meta property="og:title" content="Title">
<meta property="og:description" content="Desc">
<meta property="og:image" content="https://...">
```

## Structured Data (JSON-LD)
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Title",
  "author": { "@type": "Person", "name": "Author" }
}
```

## Rules
- Unique title per page
- Meta description 150-160 chars
- Canonical URLs
- Sitemap.xml
- robots.txt