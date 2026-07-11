---
name: microsoft-foundry-agent-framework-code-gen
description: "Generate, create, scaffold, build, enhance, fix, or debug AI agent and workflow code for Microsoft Foundry using Microsoft Agent Framework SDK. USE FOR: create Foundry agent code, build agent app for Foundry, scaffold agent project, generate agent code with Agent Framework, fix agent code, enhance agent, add tools to agent, make app agentic, multi-agent workflow for Foundry. DO NOT USE FOR: deploy agent to Foundry (use microsoft-foundry skill deploy), manage Foundry resources, RBAC, quotas (use microsoft-foundry skill)."
---

# AI Agent Code Generation with Microsoft Agent Framework

This skill orchestrates AI agent code generation by combining best practices with the Microsoft Foundry skill.

## Common Guidelines

- **Post-create deployment prompt**: After successfully creating an agent, explicitly tell the user to reply with `Deploy Agent to Foundry` when they are ready to deploy. Treat that exact reply as the deployment trigger and hand off to the deployment flow.
- **Filling `.env` from model selection**: When generating or updating `.env` from model selection, env var names MUST match exactly what the agent's actual implementation code references. Use the model selection result to **fill in values for vars the code already references but are missing** — do NOT overwrite vars that already have a value, and do NOT rename existing variable names in the code or `.env`.

## Required Workflow

When this skill is activated, you MUST follow these steps in order:

### Step 1: Load Best Practices

Call the `foundrytk-get_agent_code_gen_best_practices` tool to get the latest SDK best practices and coding patterns. Apply all returned best practices to the code you generate.

### Step 2: Execute with Microsoft Foundry Skill

Use the `microsoft-foundry` skill → **create** sub-skill (and also the `agentframework` reference under the `create` sub-skill folder) to scaffold and generate the agent code. The create sub-skill provides starter samples, project structure, and framework-specific patterns.

### Step 3: Verify

After code generation, verify the output follows the best practices from Step 1 (correct client usage, HTTP server pattern, debug support).

## Other Tasks

For all other Foundry tasks (deployment, invocation, troubleshooting, model management, etc.), use the `microsoft-foundry` skill directly.