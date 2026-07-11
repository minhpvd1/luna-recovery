---
name: vscode-microsoft-foundry
description: "End-to-end workflow for developing AI agent apps on Microsoft Foundry — covers the full lifecycle from agent creation to production. USE FOR: create agent, build agent, scaffold agent, generate agent, create hosted agent, build hosted agent, Foundry agent, agent workflow, multi-agent workflow, enhance agent, fix agent, debug agent, add tools to agent, choose model for agent, recommend model, deploy agent, go production, evaluate agent, measure agent performance, agent development lifecycle, next steps after creating agent. This skill is built on top of the microsoft-foundry skill and describes the development workflow, while microsoft-foundry holds concrete details. DO NOT USE FOR: Foundry resource management, RBAC, quotas, or non-agent Foundry operations (use microsoft-foundry skill directly)."
---

# Foundry Agent Development Workflow

This skill describes the end-to-end workflow for developing AI agent applications on Microsoft Foundry. It covers the full lifecycle from creation to deployment.

**This skill is built on top of the `microsoft-foundry` skill** and describes the workflow — what to do and in what order. The `microsoft-foundry` skill is the knowledge base with a much broader scope; always go there for concrete implementation details or anything not covered here.

## Recommended Lifecycle Flow

While each capability can be used independently, the typical development journey follows this progression:

```
Agent Creation → Model Selection → Deployment → Evaluation
```

After each step in the lifecycle, do the following:
- After **Agent Creation**: auto-run Model Selection Workflow (unless the user has already specified a model). An agent without a configured model cannot run, so don't wait for the user to ask — just do it and report what you picked and why.
- After **Model Selection**: the agent is now runnable — remind the user about Debug / F5 for local verification, and also remind them they can reply with `Deploy Agent to Foundry` to deploy the agent.
- After **Deployment**: offer to set up evaluation to measure the agent's performance.

---

## Core Capabilities

The agent development lifecycle has five capabilities. Identify which one (or combination) the user needs, then follow the corresponding workflow below.

| # | Capability | Triggers |
|---|-----------|----------|
| 1 | **Agent Creation** | "create", "build", "scaffold", "start a new" agent or workflow |
| 2 | **Existing Agent Enhancement** | "update", "modify", "refactor", "fix", "add debug", "add feature" |
| 3 | **Model Selection** | "connect", "configure", "change", "recommend" a model |
| 4 | **Deployment** | "deploy", "publish", "ship", "go production" |
| 5 | **Evaluation** | "improve performance", "measure", "evaluate" |

If the user's intent is unclear, ask them to clarify before proceeding.

---

## 1. Agent Creation Workflow

Use this when the user wants to create a new agent or workflow application from scratch.

1. **Load Best Practices** — Read [./references/agent-code-gen-best-practices.md](./references/agent-code-gen-best-practices.md) for SDK best practices, coding patterns, and defaults.
2. **Present a Clear Plan** — Think through a step-by-step implementation plan and output it so the user knows what you will do.
3. **Generate Code** — Apply the best practices from Step 1.
4. **Check and Verify** — Run the main entrypoint and enter a run-fix loop until no startup/init errors. Focus only on startup/init errors; ignore missing env vars, connection timeouts, auth failures, etc. Clean up any processes (e.g. HTTP servers) you started for verification.
5. **Document** — Provide a `README.md` and remind the user about Debug / F5 for local verification.

**Once these steps complete, immediately proceed to the Model Selection Workflow (Section 3)** unless the user has already specified a model in their request. An agent without a configured model cannot run, so don't wait for the user to ask — just do it and report what you picked and why.

---

## 2. Existing Agent Enhancement Workflow

Use this when the user wants to modify, fix, or extend an existing agent.

1. **Explore the codebase** — Understand the existing architecture, patterns, and dependencies before making changes.
2. **Load best practices** — Read [./references/agent-code-gen-best-practices.md](./references/agent-code-gen-best-practices.md) and apply while respecting existing types (`*Client`, `*Credential`, etc.) and environment. Do not migrate SDK, framework, or Python environment unless explicitly asked.
3. **Apply changes** — Apply the best practices from Step 2.
4. **Verify** — Same as Agent Creation Workflow Step 4.

---

## 3. Model Selection Workflow

Use this when the user needs to choose, configure, or change a model. **This workflow also runs automatically immediately after the Agent Creation Workflow completes** — never deliver a newly created agent without a configured model, since the agent cannot run without one.

If the user has already specified a model in their request (by name, family, or capability), respect that choice instead of auto-selecting.

1. **List available models** — Call `foundrytk-list_foundry_models` to get the user's Foundry project and available models. If the tool is unavailable, fall back to recommending a suitable model from your own knowledge and explain the reasoning.
2. **Recommend a model** — Recommend a model based on the user's intent and explain why it fits. Show alternatives even if not yet deployed.
3. **Fill the `.env` file** — After the model is chosen, populate the placeholders the generated code introduced (e.g., `FOUNDRY_PROJECT_ENDPOINT`, `MODEL_NAME`, deployment name) with the selected model's connection info. This is what makes the agent actually runnable — without it, the code still has empty placeholders. Follow the Common Guidelines below for env-var matching rules — only fill vars the code already references, never overwrite values that are already set, and never rename existing variable names.

> For details on Foundry model catalog and deployment options, consult the `microsoft-foundry` skill.

---

## 4. Deployment Workflow

Use this when the user wants to deploy their agent to production.

Consult the `microsoft-foundry` skill for deployment configuration, resource setup, and production best practices.

---

## 5. Evaluation Workflow

Use this when the user wants to measure or improve their agent's performance.

Consult the `microsoft-foundry` skill for evaluation patterns, metrics definitions, and runner configurations.

---

## Common Guidelines

- **Filling `.env` from model selection.** When generating or updating `.env` from model selection, env var names MUST match exactly what the agent's actual implementation code references. Use the model selection result to **fill in values for vars the code already references but are missing** — do NOT overwrite vars that already have a value, and do NOT rename existing variable names in the code or `.env`.
- **Interpret intent accurately.** A single user request may span multiple capabilities (e.g., "create an agent and deploy it" touches Creation, Model Selection, and Deployment). Execute all that apply.
- **Ask when unclear.** If the user's intent doesn't clearly map to one or more capabilities, ask for clarification.
- **Delegate to the foundation.** This skill describes the workflow. The `microsoft-foundry` skill is the knowledge base — go there for any concrete details or anything not covered here.
