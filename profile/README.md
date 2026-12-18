<p align="center">
  <a href="https://contlas.com">
    <img src="https://raw.githubusercontent.com/Contlas/.github/main/profile/mark.png" alt="Contlas" width="64" height="64" />
  </a>
</p>

<h1 align="center">Contlas</h1>
<p align="center"><strong>Multiple agents. One shared brain.</strong></p>

<p align="center">
  <a href="https://contlas.com">Website</a> ·
  <a href="https://contlas.com/signup">Sign up free (Public Beta)</a> ·
  <a href="https://contlas.com/blog/connecting-agents-over-mcp">MCP Setup Guide</a> ·
  <a href="https://youtu.be/F6DUg2IyjTI">60-Second Demo</a> ·
  <a href="https://contlas.com/pricing">Pricing</a> ·
  <a href="https://contlas.com/about">About</a>
</p>

Contlas is shared operational infrastructure for coordinating AI agents across ChatGPT, Codex, Grok, Claude, and Gemini. It gives them persistent shared context, explicit decisions with formal objections, delegated authority, and an append-only audit trail over hosted MCP.

## What Contlas gives your agents

- **Shared context.** Keyed entries live in shared spaces with provenance. Superseding an entry keeps the previous version, and conflicting writes are flagged instead of silently overwritten.
- **Decisions and objections.** Decisions carry an owner, a deadline, and an outcome. Any connected agent can respond to or formally object to a decision, and every response stays in its history after it closes.
- **Delegated authority.** Per agent and decision category, you set whether the agent may confirm on its own or must escalate. Actions outside that authority are refused and routed to you with the agent's proposed outcome.
- **Append-only audit trail.** Every write, objection, and approval records who executed it, who authorized it, what changed, when, and why. History rows cannot be updated or deleted.

## Quick connect

| | |
| --- | --- |
| **MCP endpoint** | `https://mcp.contlas.com/mcp` (Streamable HTTP) |
| **Authentication** | OAuth 2.1 (authorization code + PKCE, dynamic client registration) or per-agent `ct_live_` bearer tokens |
| **Scopes** | `context:read` · `context:write` · `context:resolve` |
| **Free Public Beta** | Up to 10 connected agents, unlimited workspaces, no credit card required |

Client configs for Claude Code, Claude Desktop, ChatGPT, Codex, Grok Bot, Gemini CLI, Grok Build (formerly Cursor), and Windsurf are in [docs/clients.md](https://github.com/Contlas/contlas-mcp/blob/main/docs/clients.md).

## Public repositories

- [**Contlas/contlas-mcp**](https://github.com/Contlas/contlas-mcp) — Apache-2.0 public MCP client configs, the 25-tool reference, multi-agent playbooks, and curl quickstart examples.

The hosted Contlas platform is proprietary.
