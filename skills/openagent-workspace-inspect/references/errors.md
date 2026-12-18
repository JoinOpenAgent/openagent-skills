# Error and status catalog

## HTTP errors from the MCP endpoint

| Code | Meaning | What to tell the user |
| --- | --- | --- |
| `401 unauthorized` | No `Authorization` header, a token that is not `oa_pat_...`, or a token that is unknown, revoked or expired, or whose user was deactivated. | "OpenAgent rejected the access token. Issue a new one and update the MCP server config." Never ask them to paste the token into chat. |
| `429 too many requests` | Rate limited. | "OpenAgent is rate limiting requests. I'll wait a minute, or we can narrow the query." |
| `500 internal_error` | Server-side failure. | "OpenAgent returned an internal error. If it repeats, report it to OpenAgent support with the time of the request." |

## Tool-level errors

A tool that ran returns one text block of JSON. On failure that JSON is `{ "error": "..." }`.

| Error | Meaning | What to do |
| --- | --- | --- |
| `conversation not found or out of scope` | Wrong id, or the token's user cannot see that conversation. | Ask the user to check the id. Do not guess which. |
| `visitor not found or out of scope` | Same, for visitors. | Same. |
| `document not found or out of scope` | Wrong KB document id, or a document from another workspace. | Same. |
| Input validation error (from the MCP SDK) | An argument broke the schema: non-UUID id, `sinceIso` not in UTC `Z` form, `limit` over the cap, an unknown `state`. | Fix the argument. Retrying unchanged will fail the same way. |

## `list_mcp_invocations` status values

These describe the AI agent's calls **to third-party MCP servers** (Shopify, Stripe, ...), not
your own calls to OpenAgent.

| Status | Meaning | Filterable |
| --- | --- | --- |
| `SUCCESS` | The tool ran and returned a normal result. | yes |
| `ERROR` | The tool returned an error, or the call threw. `error` has the detail. | yes |
| `TIMEOUT` | The per-tool timeout fired before the server answered. | yes |
| `UNAPPROVED` | The tool exists but is not approved yet, so the call was blocked. | yes |
| `REJECTED` | An admin had disabled the tool when the AI tried to call it. | no: fetch without `status` and filter client side |

## When to give up

If the same call fails the same way twice, stop. Report the exact error and let the user decide
(fix the id, issue a new token, check the dashboard). Never fill a gap with data the tools did not
return.
