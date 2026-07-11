---
name: foundrytk-quick-start
description: 'Quick-start guide for Foundry Toolkit (formerly AI Toolkit, or AITK) in VS Code. Walks users through setting up Foundry, exploring models, building agents, and managing Toolboxes. USE WHEN: get started with Foundry Toolkit, what can Foundry Toolkit do, quick start, try Foundry Toolkit, tutorial, explore features, new to Foundry Toolkit, set up foundry, explore models, build an agent, add tools, add toolbox, manage toolbox, wire toolbox. Also matches: AI Toolkit, AITK.'
argument-hint: 'Quick try what you can do with Foundry Toolkit'
---

# Quick Try: What You Can Do with Foundry Toolkit (formerly AI Toolkit, or AITK)

This skill orchestrates an interactive onboarding experience for Foundry Toolkit (formerly AI Toolkit, or AITK). It presents choices, gathers user intent, and delegates to the appropriate sub-skill or reference.

## Procedure

### Step 1 — Present Choices

Use the `vscode_askQuestions` tool to ask: **"Where are you starting from?"**

| Choice | Label | Description |
|--------|-------|-------------|
| 1 | Set up Foundry | Create a project and provision AI Services resources |
| 2 | Explore models | Browse the catalog, try a model, deploy one to your project |
| 3 | Build an agent | Scaffold with Agent Framework, LangGraph, or custom |
| 4 | Manage Toolbox | Create, view, or wire a Foundry Toolbox into an agent |

If the user's message already indicates a clear choice, skip asking and proceed to the matching branch.

### Step 2 — Route to Branch

Based on the user's selection, follow the corresponding branch below.

---

#### Branch 1: Set up Foundry

**Goal**: Help the user create a Foundry project and provision AI Services resources, adapting to what they already have (nothing, a subscription, or existing resources).

Load and follow: [./references/set-up-foundry.md](./references/set-up-foundry.md)

---

#### Branch 2: Explore Models

**Goal**: Help the user browse the model catalog, try models in the playground, deploy a model, or get a recommendation.

Load and follow: [./references/explore-models.md](./references/explore-models.md)

---

#### Branch 3: Build an Agent

**Goal**: Help the user scaffold an agent project using their chosen framework (Agent Framework Python/C#, LangGraph, or custom).

Load and follow: [./references/build-an-agent.md](./references/build-an-agent.md)

---

#### Branch 4: Manage Toolbox

**Goal**: Help the user create, manage, or wire a Foundry Toolbox into their agent.

Load and follow: [./references/manage-toolbox.md](./references/manage-toolbox.md)

### General Guidelines

Apply the guidelines in [./references/tips.md](./references/tips.md) throughout all interactions.
