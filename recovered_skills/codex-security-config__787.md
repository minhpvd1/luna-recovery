---
name: codex-security-config
description: Codex security configuration. Use for hardening Codex setup. Triggers on security, harden, sandbox, permissions, trust, untrusted project.
---

# Codex Security Config

## Sandbox Modes
- read-only: Can only read files
- workspace-write: Read/write in workspace
- danger-full-access: Full access (use carefully)

## Approval Policies
- untrusted: Ask before everything
- on-request: Ask when needed
- never: Auto-approve (CI only)

## Project Trust
- Untrusted projects: No .codex/ config loaded
- Trusted projects: Full config loaded
- Always verify before trusting

## Rules
- Use workspace-write for daily work
- Use read-only for review
- Use full-access only in CI/sandbox
- Never trust unknown projects
- Use rules files for hard limits