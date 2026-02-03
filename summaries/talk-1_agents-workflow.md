# Summary Notes: Agents and Workflows Talk

## Overview

The talk explains how to build more **reliable AI systems** by combining **multiple specialized agents** inside **workflows** (pre-defined steps/graphs), instead of relying on one “fully autonomous” agent to do everything. The main point is that after the “agents everywhere” phase, the next step is **maturity**: predictability, guardrails, and human checkpoints where needed.

## Core concepts

### What an agent is (in practice)

An agent is mostly **software architecture**, not just the model.

- The **model** is the AI reasoning component.
- The **context** is what you give the model (instructions/persona/memory).
- The **tools** are what let the system interact with the world (APIs, databases, search, internal services).

The model itself does not “browse” or “query a DB” directly—**tools do**. The model chooses when to call a tool, reads the tool output (often structured data), then produces a user-friendly response.

### Tool-calling pattern

- If the model can answer from its internal knowledge, it replies directly.
- If it needs external or up-to-date information, it calls the relevant tool.
- Tool returns structured output (e.g., JSON).
- Model formats and explains the result for the user.

## Why workflows matter

Trying to make a single agent handle many tools, rules, and decisions tends to make it **confused and inconsistent** (“it gets lost”). The talk recommends:

- Keep agents **specialized**
- Give each agent **few tools**
- Split responsibilities across agents
- Use workflows to coordinate how those agents work together

### What a workflow is

A workflow is described like a **graph**:

- **Nodes (executors):** steps that can be code blocks or agents
- **Edges:** how control/data flows between steps
- Supports modularity (workflows can call other workflows)
- Makes ownership clear (teams can own certain agents as black boxes)

## Demo: Loan approval workflow (example)

The demo shows a simple workflow implemented as a **.NET console app** for processing a loan request.

### Input

A JSON-style request such as:

- “I want a loan of 50k”
- Includes identifier info (e.g., CPF)
- Triggers the workflow

### Workflow structure

1. **Start**
2. **Fan-out** to multiple agents in parallel (each evaluates risk differently):
   - Identity / KYC checks (e.g., CPF validation)
   - Income assessment
   - Fraud risk assessment
3. **Aggregation** step combines the three outputs
4. **Final decision** is generated

### Human-in-the-loop logic

The workflow can be extended so that:

- Low-risk cases can be auto-approved
- Higher-risk or high-value cases require **human review**

The workflow also emits events during execution (useful for tracking, checkpoints, auditing, or debugging).

## Production guidance (practical takeaways)

- For critical or irreversible actions, use **human validation** before finalizing.
- For correctness-critical checks (like CPF validation), prefer deterministic code/tools rather than relying on the model to “reason correctly” from instructions.
- Treat agents as components in a system: reliability comes from orchestration, constraints, and good tooling—not just prompting.

## Framework references

The speaker references a Microsoft “Agent Framework” (preview) that merges ideas from Semantic Kernel and AutoGen. The focus is on:

- Easier construction of agents and workflows
- Abstractions for multiple model providers (cloud and local)
- Flexibility: an agent can be exposed as a tool, a workflow can be treated like an agent, etc.
- If a language SDK isn’t available (e.g., PHP), you can still integrate through raw HTTP/cURL calls; at the time mentioned, Python and .NET were emphasized.

## Key takeaway

To build dependable AI systems:

- Prefer **multiple small, focused agents**
- Connect them via **workflows**
- Use **tools** for real-world actions/data
- Add **guardrails and human review** for high-stakes decisions
- Keep business-critical validation deterministic whenever possible
