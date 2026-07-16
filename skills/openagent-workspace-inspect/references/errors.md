# Error and status catalog

## Transport-level errors (HTTP)

| Code | Meaning | What to tell the user |
| --- | --- | --- |
| `401 unauthorized` | PAT is missing, malformed, expired, or revoked | "Check your Personal Access Token in Settings → Personal Access Tokens; it may have been revoked or expired. Issue a new one." |
| `429 too many requests` | Rate-limited | "The workspace's MCP rate limit was hit. Wait a minute and retry, or narrow your query." |
| `500 internal_error` | Server-side bug | "Something errored on OpenAgent's side; if it repeats, please share the request id with support." |

## Tool-level responses

Every tool returns a JSON `content` array. Success = the payload. Failure = a `{ "error": "..." }` object at the top of the JSON, e.g. `{ "error": "conversation not found or out of scope" }`.

### Common tool error payloads

- **`"not found or out of scope"`** — either the id doesn't exist, or it does exist but the PAT's role/site scope excludes it. Don't fabricate a reason.
- **`"invalid input"`** — the argument failed schema validation. Re-check the tool's `inputSchema`.
- **`"internal error"`** — retry once; if it repeats, tell the user.

## `list_mcp_invocations` status values

These are the audit-log statuses stored on `McpToolInvocation.status`. They describe the AI-orchestrator-to-third-party-MCP-server call, NOT this skill's own calls.

| Status | Meaning |
| --- | --- |
| `SUCCESS` | Tool executed, returned a normal payload. |
| `ERROR` | Tool executed but returned `isError: true`, or the wrapper caught a generic error. `errorMessage` has the detail. |
| `TIMEOUT` | The wrapper's per-tool timeout fired before the server responded. |
| `UNAPPROVED` | The tool is marked `requiresHumanApproval` and no operator has approved this specific call. The invocation was blocked. |

## When to give up

If you retry a query twice and it keeps failing with the same tool-level error, stop retrying. Tell the user what the error was and let them decide the next step (fix the id, reissue the PAT, use the dashboard, whatever). Never fabricate data to fill a gap the tool didn't return.
