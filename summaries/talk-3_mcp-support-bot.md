# Documentation + MCP + Support Bot

## Overview
The talk describes how a fast-growing platform ran into a predictable support and knowledge problem: customers (and especially newer support agents) repeatedly ask “how do I integrate?” questions, but the knowledge was not centralized or easy to reuse. The solution presented is a documentation-first approach, paired with an agent that can retrieve answers from the official docs rather than guessing.

## The core problem
- Rapid growth increased the volume of repetitive integration and troubleshooting questions.
- Support teams (notably first-line support) needed reliable, consistent answers.
- “Tribal knowledge” and scattered notes don’t scale well.

## The proposed solution (high level)
1. **Document everything first**
   - Consolidate knowledge into a single documentation system.
   - Keep docs maintainable and searchable.
   - Make the documentation useful for both humans and machines.

2. **Expose the documentation as a searchable tool via MCP**
   - Initial plan: ingest Markdown changes via webhooks and index them into a search service (e.g., Azure Search).
   - Improved plan: use the documentation platform’s built-in MCP integration to avoid maintaining a custom indexing pipeline.

3. **Build a support bot in Copilot Studio grounded on the docs**
   - Use Copilot Studio to create an agent.
   - Connect the MCP tool so the agent can retrieve relevant doc pages and answer with references.
   - Emphasize the distinction: **MCP is not AI**—it provides a structured way for agents to call tools (search, lookup, retrieval) and ground responses.

## Why this approach is better than “just ask an LLM”
- A generic LLM can hallucinate, omit details, or give outdated guidance.
- A retrieval-based agent:
  - pulls the answer from the official docs,
  - links to the exact page/source,
  - stays aligned with current internal processes and product behavior.

## Demonstration highlights
- The speaker contrasts:
  - a general chatbot response that may miss or invent details,
  - versus a Copilot agent response grounded in documentation, including a source link.
- They demonstrate the agent answering a product feature/integration question and addressing an error scenario, pulling the explanation and usage guidance directly from the docs (including an example request snippet).

## Rollout and channels
- Planned rollout:
  - **Internal first** (support team uses it to validate quality and coverage).
  - Later expanded to **customers**.
- Future integration: **WhatsApp** as a support channel.
  - Notes that WhatsApp deployments have extra requirements (official business setup/approval, etc.).
- Copilot Studio supports multiple connectors/tools (e.g., DevOps, Jira, Excel) and can also use a public website as a knowledge source, depending on the use case.

## Key takeaways
- Documentation is the “source of truth,” and agents should retrieve answers from it.
- MCP reduces glue code by standardizing how tools (like doc search) are exposed to agents.
- A support bot becomes much more trustworthy when it answers with citations/links to official documentation.
- Start internally, iterate, then expose to customers and new channels.

## One-sentence summary
The talk presents a documentation-first support strategy where MCP exposes the docs as a tool and Copilot Studio uses that tool to build a support agent that answers with grounded, source-linked documentation instead of hallucinating.
