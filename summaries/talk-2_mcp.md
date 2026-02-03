# MCP Talk Summary 

## What MCP is

- **MCP** = **Model Context Protocol**, an **open protocol** for integrating **generative AI** with applications, services, and data sources.  
- The speaker describes it as a market standard that emerged quickly after its creation in **late 2024**.  
- A helpful mental model used in the talk: MCP is like **REST APIs** for system integration today, and also like a **USB port** for “plugging” AI into many things.  

## Origins and ecosystem

- The talk says MCP was initially developed by **Anthropic** and later became a **Linux Foundation** project, with broad adoption by major tech companies.  
- There are MCP servers for many services (including GitHub, AWS, and more), and the ecosystem keeps expanding.

## How MCP servers run and how they’re distributed

The transcript mentions two common runtime patterns:

- **HTTP streaming web apps**
- **Standard I/O (STDIO)** tools that behave like CLI integrations

Distribution methods mentioned include:

- **Containers (Docker)** (often the simplest distribution path)
- Package formats such as **npm**, **NuGet**, and others depending on stack

A core point: CLI/STDIO-based MCP servers can be preferred in infra/devops contexts for **practicality and security** (less internet exposure and fewer public endpoints).

## .NET implementation notes

For building MCP servers with **.NET**, the talk highlights:

- Two main packages depending on whether you’re building **STDIO** or **HTTP/streaming** MCP servers.
- Creating a server via templates (e.g., `dotnet new mcpserver` after installing templates).
- A tool called **DNX** in **.NET 10**, compared to Node’s **NPX**, enabling running a package without installing it locally (useful for distributing MCP servers as NuGet packages).

## Security notes and risks

The talk warns that MCP servers can introduce security risks:

- Some attacks involve abusing **tool descriptions** (including **Unicode tricks**) in untrusted MCP servers.
- The speaker recommends protecting web-based MCP servers with an **API Gateway**, giving **Azure API Management** as an example.
- There’s mention of an OWASP-style list and emerging security solutions for MCP.

It also cautions against accidentally exposing secrets (e.g., credentials committed into repositories).

## Testing MCP servers

- The talk mentions you can test MCP servers without using a full generative AI system by directly exercising the exposed functions/tools.
- **k6** is cited as supporting MCP server testing (including load testing), and that this can be automated via CI/CD platforms (e.g., Azure DevOps, GitHub Actions, GitLab).

## VS Code demo highlights

In the demo portion, the speaker shows MCP usage in **VS Code**:

- You can install MCP servers **globally** (available to all VS Code sessions) or **locally per workspace**.  
  The speaker prefers **local/workspace** configuration to avoid surprises when switching projects.
- A “Microsoft Learn / Microsoft documentation” MCP server is shown being used to query up-to-date docs and return structured results (e.g., JSON) that the agent/chat can use to produce answers.
- The demo emphasizes how MCP tools appear in the agent workflow (tools invoked, inputs/outputs visible), and how this can improve reliability compared to pure model recall.

## One-sentence takeaway

MCP is presented as a practical, standard way to connect AI agents to real tools and data (locally or via web services), with growing ecosystem support, strong productivity benefits, and real security considerations to treat seriously.
