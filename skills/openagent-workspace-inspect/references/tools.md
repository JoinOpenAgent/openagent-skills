# Tool reference

Every tool is defined by OpenAgent's MCP server at
`https://app.openagent.in/api/mcp/server`. Auth: bearer PAT in the
`Authorization` header. All arguments are validated server-side; the
descriptions in `SKILL.md` are the LLM-facing summaries, the schemas
below are the exact contracts.

## `search_conversations`

```json
{
  "query": "string, optional, max 200 chars — substring match against the latest visitor message (case-insensitive)",
  "siteId": "uuid, optional",
  "state": "NEW | BOT_ASSIGNED | HUMAN_ASSIGNED | WAITING_CUSTOMER | CLOSED, optional",
  "sinceIso": "ISO 8601 datetime, optional — lower bound on lastMessageAt",
  "limit": "integer 1..50, default 20"
}
```

Returns an array of `{ id, state, visitor, site, unread, lastMessageAt, preview }`.

## `get_conversation`

```json
{ "id": "uuid, required" }
```

Returns `{ id, state, ownership, site, visitor: { id, displayName, email }, createdAt, lastMessageAt, messages: [ { id, at, from, author, body }, ... ] }`.

`from` is one of `VISITOR | HUMAN_AGENT | AI_AGENT | SYSTEM`. `author` is null for visitors, the human's name for HUMAN_AGENT, and null for AI/SYSTEM.

## `get_visitor`

```json
{ "id": "uuid, required" }
```

Returns `{ id, externalId, displayName, email, site, firstSeenAt, lastSeenAt, crmContact: { id, name, email, phone, extra } | null, recentJourney: [ { occurredAt, kind, url, referrer } ] }`.

`recentJourney` is capped at 25 events.

## `list_mcp_invocations`

```json
{
  "conversationId": "uuid, optional",
  "toolId": "uuid, optional",
  "status": "SUCCESS | ERROR | TIMEOUT | UNAPPROVED, optional",
  "limit": "integer 1..200, default 50"
}
```

Returns `{ id, conversationId, tool, status, durationMs, args, error, at }`. `args` is already PII-redacted at the storage layer (email/phone/ssn/credit-card fields → `"[redacted]"`).

## `list_agents`

```json
{}
```

Returns `[ { id, slug, name, title, isDefault, isActive, tools, mcpToolCount, systemPromptExcerpt, greeting } ]`. `systemPromptExcerpt` is the first 400 characters of the agent's full system prompt.

## `list_workflows`

```json
{ "enabledOnly": "boolean, default false" }
```

Returns `[ { id, name, trigger, enabled, archived, createdAt, updatedAt } ]`. `trigger` is a small object with a `kind` field (e.g. `VISITOR_MESSAGE`, `CONVERSATION_CREATED`).

## `get_kb_document`

```json
{ "id": "uuid, required" }
```

Returns `{ id, title, sourceType, sourceUrl, sourceText, sourceTextTruncated, chunkCount, status, createdAt, updatedAt }`. `sourceText` is capped at 8000 characters; `sourceTextTruncated` tells you whether the cap fired.
