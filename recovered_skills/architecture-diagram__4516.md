---
name: architecture-diagram
description: >
  Generate dark-themed SVG architecture, cloud, and infrastructure diagrams
  using code. Triggers on 'architecture diagram', 'system diagram', 'infrastructure
  diagram', 'cloud diagram'.
version: 1.2.0
lifecycle: active
tags: [architecture, diagram, svg, cloud, infrastructure, mermaid, d2, graphviz]
related_skills: [excalidraw, design-md, code-wiki]
tier: 3
priority: 50
pinned: false---

# Architecture Diagram Generator

Generate dark-themed SVG architecture diagrams using code.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: architecture diagram


## Tools

| Tool | Type | Best For |
|------|------|----------|
| Mermaid | Markdown-based | Flowcharts, sequence diagrams |
| D2 | Declarative | Complex architecture diagrams |
| Excalidraw | Hand-drawn style | Sketch-style diagrams |
| Graphviz (dot) | Graph language | Dependency graphs |
| Python diagrams | Code-based | Cloud architecture |

## Mermaid Examples

### System Architecture

```
graph TB
    Client[Client App] --> LB[Load Balancer]
    LB --> API1[API Server 1]
    LB --> API2[API Server 2]
    API1 --> DB[(PostgreSQL)]
    API2 --> DB
    API1 --> Cache[(Redis)]
    API2 --> Cache
    API1 --> Queue[RabbitMQ]
    Worker --> Queue
    Worker --> DB
```

### Sequence Diagram

```
sequenceDiagram
    Client->>API: POST /login
    API->>DB: Query user
    DB-->>API: User data
    API->>API: Validate password
    API-->>Client: JWT token
```

### Cloud Architecture (AWS)

```
graph TB
    Internet --> ALB[ALB]
    ALB --> ECS1[ECS Task 1]
    ALB --> ECS2[ECS Task 2]
    ECS1 --> RDS[(RDS)]
    ECS2 --> RDS
    ECS1 --> S3[S3 Bucket]
    ECS1 --> SQS[SQS Queue]
    Lambda --> SQS
    Lambda --> S3
```

## D2 Examples

```d2
direction: right

client: Client App {
    shape: rectangle
}

api: API Server {
    shape: rectangle
    style.fill: "#2d3748"
}

db: PostgreSQL {
    shape: cylinder
    style.fill: "#1a365d"
}

client -> api: HTTPS
api -> db: TCP:5432
```

## Python Diagrams (AWS/GCP/Azure)

```python
# pip install diagrams
from diagrams import Diagram, Cluster
from diagrams.aws.compute import ECS
from diagrams.aws.database import RDS
from diagrams.aws.network import ALB
from diagrams.aws.storage import S3

with Diagram("Web Architecture", show=False):
    lb = ALB("Load Balancer")
    
    with Cluster("ECS Cluster"):
        svc = ECS("Web Service")
    
    db = RDS("Database")
    s3 = S3("Storage")
    
    lb >> svc >> db
    svc >> s3
```

## Dark Theme

```css
/* Dark theme for SVG diagrams */
svg {
    background: #1a1a2e;
    color: #e0e0e0;
}
.node rect, .node circle {
    fill: #16213e;
    stroke: #0f3460;
    stroke-width: 2px;
}
.edgePath path {
    stroke: #e94560;
    stroke-width: 2px;
}
```

## Output Format

Save diagrams as:
- SVG for web embedding (scalable, small file)
- PNG for documentation (rasterized)
- PDF for print (vector)

## Pitfalls

1. Mermaid rendering — Mermaid requires a renderer (browser, CLI tool). Use `mmdc` CLI for offline rendering.
2. D2 installation — D2 is a Go binary. Install with `go install oss.terrastruct.com/d2@latest`.
3. Graph complexity — too many nodes (>30) makes diagrams unreadable. Split into sub-diagrams.
4. Color contrast — ensure sufficient contrast for accessibility. Use colorblind-friendly palettes.
5. File size — complex SVGs can be large. Simplify paths and reduce node count.
- **Output quality varies by model** — same prompt, different results. Always preview before delivering.
- **Large files crash** — break into chunks if >100KB output. Check file size after generation.

## Verification

```bash
# Check Mermaid CLI
which mmdc 2>/dev/null && echo "✅ mmdc: available" || echo "⚠️ mmdc: not installed (npm install -g @mermaid-js/mermaid-cli)"

# Check D2
which d2 2>/dev/null && echo "✅ d2: available" || echo "⚠️ d2: not installed"

# Check Graphviz
which dot 2>/dev/null && echo "✅ graphviz: available" || echo "⚠️ graphviz: not installed"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='architecture-diagram')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- excalidraw — hand-drawn style diagrams
- design-md — Google's DESIGN.md spec
- code-wiki — generate wiki documentation with diagrams

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

