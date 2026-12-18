# Tool reference

Every tool is served by OpenAgent's MCP server at `https://app.openagent.in/api/mcp/server`
(Streamable HTTP, stateless). Auth: `Authorization: Bearer oa_pat_...`. Arguments are validated
server side; a bad argument returns a validation error, not a result.

Every tool returns one text content block holding JSON. Errors come back as `{ "error": "..." }`
inside that JSON.

## `search_conversations`

```json
{
  "query": "string, optional, max 200 chars. Case-insensitive substring match against the body of ANY message in the conversation (visitor, AI or staff)",
  "siteId": "uuid, optional",
  "state": "NEW | BOT_ASSIGNED | HUMAN_ASSIGNED | WAITING_CUSTOMER | CLOSED, optional",
  "sinceIso": "ISO 8601 UTC datetime ending in Z, optional. Lower bound on lastMessageAt",
  "limit": "integer 1..50, default 20"
}
```

Returns `[ { id, state, visitor, site, unread, lastMessageAt, preview } ]`, sorted by
`lastMessageAt` descending.

- `visitor` is the display name (or `"Anonymous"`), not an id. Use `get_conversation` for the id.
- `site` is the site's hostname.
- `preview` is the first 200 characters of the latest visitor message.
- `state` can also be `RESOLVED` in results, even though it is not accepted as a filter.

## `get_conversation`

```json
{ "id": "uuid, required" }
```

Returns `{ id, state, ownership, site, visitor: { id, displayName, email }, createdAt, lastMessageAt, messages: [ { id, at, from, author, body } ] }`.

- `messages` is the whole transcript, oldest first. Long conversations produce large results.
- `from` is `VISITOR | AI_AGENT | HUMAN_AGENT | SYSTEM`. `author` is the staff member's name for
  `HUMAN_AGENT` and `null` otherwise.
- `ownership` is `BOT | HUMAN | HYBRID`.
- AI messages may contain `[doc:N]` citation tags. `N` is a position in that turn's KB search
  results, not a document id.

Error: `{ "error": "conversation not found or out of scope" }`.

## `get_visitor`

```json
{ "id": "uuid, required" }
```

Returns `{ id, externalId, displayName, email, site, firstSeenAt, lastSeenAt, crmContact: { id, name, email, phone, extra } | null, recentJourney: [ { occurredAt, kind, url, referrer } ] }`.

- `recentJourney` holds the 25 most recent events, newest first.
- A phone number, if any, is on `crmContact`, not on the visitor.

Error: `{ "error": "visitor not found or out of scope" }`.

## `list_mcp_invocations`

```json
{
  "conversationId": "uuid, optional",
  "toolId": "uuid, optional. The workspace's MCP tool id, not the tool name",
  "status": "SUCCESS | ERROR | TIMEOUT | UNAPPROVED, optional",
  "limit": "integer 1..200, default 50"
}
```

Returns `[ { id, conversationId, tool, status, durationMs, args, error, at } ]`, newest first.

- `tool` is the tool's name. There is no filter by name; filter client side.
- No date filter. For "the last hour" or "the last 7 days", fetch and filter on `at` yourself, and
  warn if the oldest row returned is newer than the start of the window.
- `args` was redacted before storage: fields named like `email`, `phone`, `ssn` or `credit_card`
  read `"[redacted]"`.
- `status` can also be `REJECTED` in results (see `errors.md`).
- Only calls to third-party MCP servers are logged. Built-in AI tools (`search_kb`,
  `escalate_to_human`, ...) are not.

## `list_agents`

```json
{}
```

Returns `[ { id, slug, name, title, isDefault, isActive, tools, mcpToolCount, systemPromptExcerpt, greeting } ]`, sorted by name.

- `tools` lists the built-in tools the agent may call, e.g. `search_kb`, `escalate_to_human`.
- `mcpToolCount` is how many third-party MCP tools are attached; names are not returned.
- `systemPromptExcerpt` is the first 400 characters of the system prompt.

## `list_workflows`

```json
{ "enabledOnly": "boolean, default false" }
```

Returns `[ { id, name, trigger, enabled, archived, createdAt, updatedAt } ]`, most recently updated
first. `trigger` is `{ "kind": "VISITOR_MESSAGE" }` or `{ "kind": "CONVERSATION_CREATED" }`. The step
graph is not returned.

## `get_kb_document`

```json
{ "id": "uuid, required" }
```

Returns `{ id, title, sourceType, sourceUrl, sourceText, sourceTextTruncated, chunkCount, status, createdAt, updatedAt }`.

`sourceText` is capped at 8000 characters; `sourceTextTruncated` is `true` when the cap cut it.
There is no tool to list documents or read past the cap.

Error: `{ "error": "document not found or out of scope" }`.
