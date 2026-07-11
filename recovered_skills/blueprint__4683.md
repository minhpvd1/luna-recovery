---
name: blueprint
description: >
  Multi-session construction plan — break large projects into manageable
  sessions with clear boundaries. Triggers on 'blueprint', 'construction
  plan', 'multi-session', 'project structure'.
version: 1.1.0
lifecycle: active
tags: [blueprint, construction, multi-session, project, architecture]
related_skills: [plan, brainstorm, orchestration]
tier: 3
priority: 50
pinned: false---

# Blueprint — Multi-Session Construction Plan

For projects too large for a single session. Break into sessions with clear handoff points.

## When to Use

- Project estimated > 2 hours
- Multiple components/modules
- Need to preserve state between sessions
- Complex dependencies between parts

## Blueprint Structure

```markdown
# Blueprint: [Project Name]

## Overview
[One paragraph summary]

## Architecture
[Diagram or description of components]

## Sessions

### Session 1: Foundation (Est: 1h)
**Goal:** Set up project structure, core types, basic config
**Deliverables:**
- [ ] project scaffold
- [ ] core types/interfaces
- [ ] basic configuration
**Handoff:** [what next session needs from this one]

### Session 2: Core Logic (Est: 2h)
**Goal:** Implement main business logic
**Deliverables:**
- [ ] main module
- [ ] unit tests
**Handoff:** [what next session needs]
**Depends on:** Session 1

### Session 3: Integration (Est: 1.5h)
**Goal:** Connect components, API endpoints
**Deliverables:**
- [ ] API routes
- [ ] integration tests
**Depends on:** Session 2

### Session 4: Polish (Est: 1h)
**Goal:** Error handling, logging, documentation
**Deliverables:**
- [ ] error handling
- [ ] README
- [ ] final tests
**Depends on:** Session 3

## State Preservation
[What state must be saved between sessions]
```

## Session Boundary Rules

1. **Each session ends with working code** — never end mid-implementation
2. **Handoff is explicit** — document exactly what the next session needs
3. **State is preserved** — save to files, not just conversation context
4. **Verification at boundaries** — test before moving to next session

## Blueprint Example: Web Application

```markdown
# Blueprint: Task Management Web App

## Overview
Build a task management web application with React frontend and Node.js backend.

## Architecture
```
Client (React) → API (Express) → Database (SQLite)
                → Auth (JWT)
                → File Storage (Local)
```

## Sessions

### Session 1: Foundation (Est: 1.5h)
**Goal:** Project setup, database schema, basic config
**Deliverables:**
- [ ] Project scaffold (React + Express)
- [ ] SQLite database with tasks table
- [ ] Basic Express server with health endpoint
- [ ] Environment configuration
**Handoff:** Database schema + Express server running

### Session 2: API Layer (Est: 2h)
**Goal:** CRUD API for tasks
**Deliverables:**
- [ ] GET /api/tasks (list all)
- [ ] POST /api/tasks (create)
- [ ] PUT /api/tasks/:id (update)
- [ ] DELETE /api/tasks/:id (delete)
- [ ] Input validation
- [ ] Error handling
**Handoff:** Working API with 4 endpoints
**Depends on:** Session 1

### Session 3: Frontend (Est: 2h)
**Goal:** React UI for task management
**Deliverables:**
- [ ] Task list component
- [ ] Task form component
- [ ] API integration
- [ ] Loading/error states
**Handoff:** Working UI connected to API
**Depends on:** Session 2

### Session 4: Polish (Est: 1h)
**Goal:** Auth, tests, documentation
**Deliverables:**
- [ ] JWT authentication
- [ ] Unit tests
- [ ] README
**Depends on:** Session 3
```

## Pitfalls

1. **Sessions too large** — if a session > 2 hours, split it further. Long sessions lose context.
2. **No handoff** — "I'll remember" doesn't work across sessions. Write it down.
3. **Dependencies not clear** — if Session 3 depends on Session 2, make it explicit.
4. **No verification** — test at end of each session. Don't defer testing to Session 4.
5. **Over-planning** — 5 sessions max for a blueprint. If you need 10, the project is too big.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check blueprints
ls ~/.hermes/plans/blueprint-*.md 2>/dev/null && echo "✅ blueprints: found" || echo "⚠️ no blueprints yet"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='blueprint')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- plan — single-session implementation plans
- brainstorm — clarification before blueprinting
- handoff — session compression for transfer
