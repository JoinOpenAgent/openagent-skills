# Example workflows

Prompts you can give an agent that has `openagent-workspace-inspect` loaded, and what the agent
should do with each. Times passed to `sinceIso` are always UTC with a trailing `Z`.

## 1. Daily refund-mention scan

> Find every conversation from the last 24 hours that mentions a refund. For each, show the id,
> visitor, site and a one-line summary of what they wanted. Flag any that went to a human.

1. `sinceIso` = now minus 24 hours, in UTC.
2. `search_conversations({ query: "refund", sinceIso, limit: 50 })`. The match can be in any
   message, including the AI's, so a hit is a candidate, not proof the visitor asked for one.
3. For the summary, use `preview`; open a transcript with `get_conversation` only where the preview
   does not explain the hit.
4. `HUMAN_ASSIGNED` means a person owns it now: an escalation or a staff takeover. Say which only if
   the transcript shows it.
5. Table: id, visitor, site, state, one-line summary. At 50 rows, say the list is capped and offer to
   split by site or state.

## 2. Walk through one conversation

> Conversation `<uuid>`: walk me through what happened, including any tool calls the AI made.

1. `get_conversation({ id })`.
2. `list_mcp_invocations({ conversationId: id, limit: 200 })`.
3. Merge both by timestamp into one timeline: visitor said X, AI called tool Y (status, redacted
   args), AI replied Z.
4. Say plainly that built-in tools such as `search_kb` and `escalate_to_human` are not in the audit
   log, so the timeline shows third-party MCP calls only.

## 3. Debug a wrong answer

> The AI told a visitor our return window is 14 days, but it's 30. Conversation `<uuid>`. Why, and
> which KB doc should I fix?

1. `get_conversation({ id })`. Find the AI message and note any `[doc:N]` tags. They show the answer
   was grounded in a KB search, but `N` is a position in that turn's results, not a document id.
2. `list_agents()`. Check the handling agent's `systemPromptExcerpt` for a hard-coded "14 days"
   and whether `search_kb` is in its `tools`.
3. Ask the user for the UUIDs of the KB documents that cover returns (from the Knowledge page in the
   dashboard). There is no tool to list or search documents.
4. `get_kb_document({ id })` for each. Quote the relevant passage. Check `sourceTextTruncated`.
5. Conclude:
   - a document says 14 days: fix that document;
   - the system prompt says 14 days: fix the agent prompt;
   - neither does: the AI got it wrong. Report it as an unsupported answer with the quote.

## 4. Workspace health check

> Quick sanity check: how many agents, how many workflows are on, and did any MCP calls fail in
> the last hour?

1. `list_agents()`: total, active, which is the default.
2. `list_workflows({ enabledOnly: true })`: count and names.
3. `list_mcp_invocations({ status: "ERROR", limit: 200 })` and the same with `"TIMEOUT"`. Keep rows
   whose `at` is within the last hour. If the oldest row returned is still inside the hour, say the
   count may be higher.
4. Short bullet list. Group failures by `tool` and quote one `error` per tool.

## 5. Who is this visitor

> Who's the visitor in conversation `<uuid>`, and what have they been looking at?

1. `get_conversation({ id })` gives `visitor.id`.
2. `get_visitor({ id: visitor.id })`.
3. Summarise: name, site, first and last seen, linked CRM contact (yes or no), the pages in
   `recentJourney`. Show email or phone only if the user asks.
4. If asked for the visitor's other conversations, say no tool looks them up by visitor. The
   closest is `search_conversations` for the visitor's name or email as `query`, which only finds
   conversations where that text was written in a message.

## 6. Which MCP tools does the AI use most?

> Over the last 7 days, which MCP tools has the AI called most, and how often did they succeed?

1. `list_mcp_invocations({ limit: 200 })`.
2. Keep rows with `at` in the last 7 days. If all 200 rows are inside the window, the data is
   truncated: say so and report it as "the most recent 200 calls" instead of "7 days".
3. Group by `tool`: total, and counts per status (`SUCCESS`, `ERROR`, `TIMEOUT`, `UNAPPROVED`,
   `REJECTED`). Success rate = `SUCCESS` / total.
4. Present as a table, highest volume first.
