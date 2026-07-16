# Example workflows

Copy-pasteable prompts you can hand to an agent that has the
`openagent-workspace-inspect` skill loaded. Each example walks through
what the agent should do and which tools it should call.

## 1. Daily refund-mention scan

**Prompt to the agent:**
> Find every conversation from the last 24 hours where the visitor mentioned a refund. For each one, show me the id, the visitor's name, the site, and a one-line summary of what they wanted. Flag any where the AI escalated to a human.

**What the agent should do:**
1. Compute `sinceIso` as 24 hours before now.
2. `search_conversations({ query: "refund", sinceIso, limit: 50 })`.
3. For each result, note the state — `HUMAN_ASSIGNED` means the AI escalated.
4. Summarise in a table: id, visitor, site, preview, state.
5. If more than 50 results, tell the user and offer to narrow (by site or by state).

## 2. Explain what the AI did on a specific conversation

**Prompt to the agent:**
> Conversation `<uuid>` — walk me through what happened. Include every message and any MCP tool calls the AI made.

**What the agent should do:**
1. `get_conversation({ id: "<uuid>" })` — full transcript.
2. `list_mcp_invocations({ conversationId: "<uuid>" })` — the AI's tool calls on that conversation.
3. Present as a chronological narrative: visitor said X → AI called tool Y with args Z → tool returned R → AI replied with A. Weave the two lists together by timestamp.

## 3. Debug a bad AI answer

**Prompt to the agent:**
> The AI told a visitor our return window is 14 days, but it's 30 days. Conversation is `<uuid>`. Figure out why and tell me which knowledge base doc to fix.

**What the agent should do:**
1. `get_conversation({ id })` — read the AI's message and look for `[doc:N]` citation tags.
2. If citations are present, tell the user which citation ids the AI used and ask which UUID maps to which citation (or check `list_agents` to see the agent's KB whitelist).
3. When the user provides a doc UUID, `get_kb_document({ id })` — quote the relevant paragraph. If the doc really says "14 days", the fix is content-level: update the doc. If the doc says "30 days", the AI misread — flag as a hallucination and suggest tightening the system prompt.

## 4. Workspace health check

**Prompt to the agent:**
> Give me a quick sanity check of the workspace: how many agents, how many workflows enabled, any MCP invocations that errored in the last hour.

**What the agent should do:**
1. `list_agents({})` — count.
2. `list_workflows({ enabledOnly: true })` — count.
3. `list_mcp_invocations({ status: "ERROR", limit: 200 })` — filter client-side by `at` within the last hour.
4. Present as a bullet list; escalate if error count is unusually high.

## 5. Who's this visitor

**Prompt to the agent:**
> Visitor `<uuid>` — who are they, how many conversations have they had, what's their journey look like recently?

**What the agent should do:**
1. `get_visitor({ id })` — CRM view + last 25 journey events.
2. Note the visitor's ID → do NOT dump raw email/phone into the reply if it looks like the user is on a shared screen; ask before revealing.
3. `search_conversations({ /* no siteId filter */, sinceIso: <30d-ago>, limit: 50 })` — then client-side filter to those whose transcripts reference this visitor (or ask user for the specific conversation-visitor link if the tool doesn't expose visitor→conversation directly).
4. Summarise: N conversations, most recent state, key journey highlights.

## 6. Which MCP tools has the AI been calling most?

**Prompt to the agent:**
> Over the last 7 days, which MCP tools has the AI called most often, and what percentage succeeded?

**What the agent should do:**
1. `list_mcp_invocations({ limit: 200 })` — get the recent batch.
2. Group by `tool`, tally counts + success rate.
3. Present as a table. If exactly 200 came back, warn the user that there may be more and offer to narrow by time.
