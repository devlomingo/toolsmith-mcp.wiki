<p align="center"><img src="https://raw.githubusercontent.com/devlomingo/toolsmith-mcp/main/docs/images/logo.svg" width="72" alt=""></p>

# toolsmith-mcp wiki

**An MCP gateway that turns your APIs into tools, learns the workflows agents
repeat, and offers each one back as a single verified tool, always behind
human approval.**

An agent that answers *"what did this customer order, and did they pay?"*
usually makes 8 tool calls, one model turn each. Toolsmith notices the
repeat, builds one composite tool that does the same work (in parallel where
it can), proves it returns identical results, and waits for you to approve
it. After that, the agent makes **1 call instead of 8**.

## Start here

| I want to… | Page |
|---|---|
| See it working in one minute | [[Quick Start]] |
| Install it | [[Installation]] |
| Use it from Claude, Cursor or VS Code | [[Connect Your Client]] |
| Turn my REST, GraphQL or gRPC API into tools | [[Import an API]] |
| Understand composite tools | [[Composite Tools]] |
| Know what an agent can and can't do | [[Approvals and Safety]] |
| Run it for a team | [[Team Deployment]] |
| Look up a command | [[CLI Reference]] |
| Fix a problem | [[Troubleshooting]] |
| Read common questions | [[FAQ]] |

## At a glance

- **Sources:** OpenAPI 3.x / Swagger 2.0, Postman, GraphQL, gRPC, plain
  endpoint lists, and other MCP servers.
- **Clients:** any MCP client, over stdio or Streamable HTTP (protocol
  2025-11-25 and 2026-07-28).
- **Safety:** nothing generated goes live without a human; destructive calls
  need a per-call approval.
- **Storage:** SQLite by default, PostgreSQL for several gateway nodes.
- **License:** MIT. On [npm](https://www.npmjs.com/package/toolsmith-mcp) and
  the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=toolsmith)
  as `io.github.devlomingo/toolsmith-mcp`.

<p align="center"><img src="https://raw.githubusercontent.com/devlomingo/toolsmith-mcp/main/docs/images/dashboard-composite.png" width="820" alt="Dashboard showing an evaluated composite tool"></p>

The full reference lives in the repository's
[docs folder](https://github.com/devlomingo/toolsmith-mcp/tree/main/docs). This wiki is the guided tour.
