---
name: documentation
description: Technical documentation generation and maintenance. Use when the user asks to write docs, generate documentation, create README, or document code. Triggers on documentation, docs, README, API docs, changelog, guide.
---

# Documentation

## README Structure
1. Project name + description
2. Quick start (install + run)
3. Usage examples
4. Configuration
5. API reference
6. Contributing
7. License

## Code Documentation
- Docstrings for public functions
- Type hints for parameters and returns
- Comments for WHY, not WHAT
- Keep docs close to code

## Commands
```bash
# Generate API docs
pnpm docs:generate

# Serve docs locally
pnpm docs:serve
```

## Rules
- Docs should be version-controlled
- Update docs with code changes
- Use examples over explanations
- Keep README under 200 lines
