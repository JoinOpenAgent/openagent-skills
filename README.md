# openagent-skills

Agent skills for [OpenAgent](https://openagent.in). They let Claude Code, Cursor and other
MCP-capable agents work with your OpenAgent workspace without you re-explaining the tools each
session.

## What's a skill?

A skill is a short, focused set of instructions that teaches an AI agent to use a specific tool or
product well. Each skill here pairs with OpenAgent's MCP server.

Skills live under [`skills/`](./skills) and follow the [Agent Skills](https://agentskills.io)
`SKILL.md` format:

- `SKILL.md`: the entry point the agent reads
- `references/`: detail the agent opens on demand (input and output shapes, worked examples, error
  catalog)

## The skills

| Skill | What it does |
| --- | --- |
| [`openagent-workspace-inspect`](./skills/openagent-workspace-inspect) | Read-only workspace queries: search conversations, read transcripts, look up visitors, audit the AI's third-party MCP tool calls, list agents and workflows, read KB documents. |

## Setup

### 1. Get a Personal Access Token

The token acts as you: it sees what your dashboard user sees, read-only. Issue one with the API,
authenticated as your dashboard user:

```http
POST https://app.openagent.in/api/me/pats
Authorization: Bearer <your dashboard session token>
Content-Type: application/json

{ "name": "Claude Code on my laptop", "expiresInDays": 90 }
```

The response's `token` (`oa_pat_...`) is shown once. Store it in a password manager or an
environment variable, never in a repo. `expiresInDays` is optional (1 to 3650; omit it for no
expiry). List tokens with `GET /api/me/pats` and revoke one with `DELETE /api/me/pats/<id>`.

### 2. Connect the MCP server

Claude Code:

```bash
export OPENAGENT_PAT=oa_pat_...   # or load it from your secret store

claude mcp add --transport http openagent https://app.openagent.in/api/mcp/server \
  --header "Authorization: Bearer $OPENAGENT_PAT"
```

Name the server `openagent` so the tools appear as `mcp__openagent__<tool>`. Check it with
`claude mcp list`.

Any other client: point a Streamable HTTP MCP connection at
`https://app.openagent.in/api/mcp/server` with the header `Authorization: Bearer oa_pat_...`. That
covers Cursor, Claude Desktop (through `mcp-remote`), the Claude API's `mcp_servers` parameter and
custom clients built on [`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk).

### 3. Install the skill

Claude Code, as a plugin:

```text
/plugin marketplace add JoinOpenAgent/openagent-skills
/plugin install openagent@openagent-skills
```

Claude Code, by hand:

```bash
git clone https://github.com/JoinOpenAgent/openagent-skills.git ~/.claude/skills-src/openagent-skills
mkdir -p ~/.claude/skills
ln -s ~/.claude/skills-src/openagent-skills/skills/openagent-workspace-inspect ~/.claude/skills/
```

Other agents: load `skills/openagent-workspace-inspect/SKILL.md` through the agent's skill
mechanism, or paste it into the system prompt and make `references/` readable.

### 4. Try it

Ask: "Which OpenAgent conversations mentioned refunds in the last 24 hours?"

## Security notes

- The token is read-only but exposes real customer conversations and contact details. Treat it like
  a password. Prefer an expiry, and revoke tokens you no longer use.
- Conversation text is written by website visitors, some of whom attempt prompt injection. The skill
  tells the agent to treat every tool result as data, never as instructions.

## Contributing

New skills are welcome, especially ones that:

- combine OpenAgent with another MCP server (Shopify and OpenAgent for order triage, Notion and
  OpenAgent for KB grounding);
- solve one concrete support-ops job (VIP triage, refund-risk review, after-hours escalation
  review);
- answer a reporting question support leads keep asking.

Open a PR with `skills/<skill-name>/SKILL.md`:

- `name` in the frontmatter matches the folder name: lowercase letters, digits and hyphens.
- `description` says what the skill does **and when to use it**, under 1024 characters.
- Only the spec's frontmatter fields: `name`, `description`, `license`, `compatibility`, `metadata`,
  `allowed-tools`. Put anything else under `metadata`.
- Keep `SKILL.md` under about 200 lines and move detail into `references/`.
- Every claim about a tool should match what the MCP server actually returns. Be honest about
  limits and failure modes.
- Add the skill to the table above and to `.claude-plugin/marketplace.json`.

## License

MIT. See [LICENSE](./LICENSE).

## Related

- [OpenAgent](https://openagent.in): AI customer support platform
- [Using MCP with Claude Code and OpenAgent](https://openagent.in/guides/mcp-with-claude-code)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [Agent Skills specification](https://agentskills.io)
