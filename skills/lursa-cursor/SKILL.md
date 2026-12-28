---
name: lursa-cursor
description: >-
  Progressive discovery and graph-routed querying for the Lursa AI MCP knowledge
  graphs (hosted at app.lursa.ai / mcp.lursa.ai). Use when grounding Cursor agents
  in Lursa, knowledge graphs, developer documentation, OIDC, auth, API docs,
  OAuth2, or vendor docs—filter search_graphs first, select graph_id(s), then
  query_facade with compact detail. Prevents catalog dumps and unconstrained
  full-surface queries that flood Cursor context.
---

# Lursa Cursor (MCP grounding)

Use this skill whenever the user needs **Lursa** grounding (knowledge graphs of developer docs, OIDC/auth, API docs, etc.) via the hosted MCP server.

**Hosted MCP**: `https://mcp.lursa.ai/mcp` (portal/keys: [app.lursa.ai](https://app.lursa.ai)).  
If tool names in the session differ slightly, keep the **intent**: filtered discovery → select ids → targeted query.

## Imperative workflow

1. **Discover** with a filtered call — prefer `search_graphs` with `query` and/or `tags` and a **low `limit`** (start at 5; default page ≤20). Never call `list_graphs` without filters.
2. **Select** one or a few `graph_id` values from the compact cards (typically 1; small set only).
3. **Optional metadata**: If a card is too thin, call `describe_graph` (or `get_graph` if that alias exists) for **one** chosen id — not for every result, not as a substitute for filtered discovery.
4. **Query** with `query_facade` (or the session’s primary query tool) using explicit `graph_id` or `graph_ids`. Prefer `detail=summary` or `paths`. Avoid `detail=full` unless the user explicitly needs maximum detail.
5. **Relay** structured hits with provenance/confidence/disclaimer cues intact. Do not invent docs if MCP fails or returns empty.

Keep payloads small by design: Cursor often spills large tool results to files or injects them into context.

## Discovery rules

- Prefer: `search_graphs({ "query": "<topic>", "limit": 5 })`
- Allowed: `list_graphs` **only** with filters (e.g. `query`/`tags`) and a low `limit`
- **Forbidden as happy path**: unfiltered `list_graphs`, “list all graphs”, dumping the catalog into context
- Zero matches → rephrase/broaden filters; do **not** escalate to an unfiltered full catalog
- Too many near-matches → pick a small set or page with filters; do **not** raise `limit` to “get everything”

## Query rules

- Before claiming a Lursa-grounded answer, call `query_facade` with `graph_id` or `graph_ids`
- Prefer: `detail=summary` or `paths`
- If you omit graph targets and receive **candidates** / routing guidance: pick an id and **re-query with that id** — do not retry an unconstrained full-surface deep search
- Entitled multi-graph: only with an explicit small `graph_ids` set — never unbounded federation

## `describe_graph` / `get_graph`

Use **after** selection when you need richer metadata (longer description, source/license cues) for a single `graph_id`. Do not use these tools to browse the catalog.

## Cursor context management

- Large MCP results may be written to spill files or flood the context window — treat that as a signal to **reduce** `limit` and `detail`, not to request more
- Prefer compact cards + summary hits over full graph bodies
- Do not paste entire tool dumps into the user reply; summarize grounded facts and cite provenance when present

## Anti-patterns

| Do not | Do instead |
|--------|------------|
| Call `list_graphs` with no filters | `search_graphs` with `query`/`tags` + low `limit` |
| Untargeted `query_facade` expecting a full-catalog content answer | Select `graph_id`(s) then targeted query |
| Request / dump all graphs into context | Keep a small page; refine the filter |
| Default to `detail=full` / max payload | Prefer `summary` or `paths` |
| Invent OIDC/API facts when MCP is down or empty | Report failure/empty; stop grounding claims |
| Strip disclaimer / provenance / confidence labels | Preserve them when relaying Lursa results |

See also: [references/anti-patterns.md](references/anti-patterns.md)

## Grounding & honesty

- Graphs are **derivatives** of upstream docs — not official vendor documentation
- Never fabricate `EXTRACTED`/`INFERRED` labels, licenses, or source locators
- On auth/MCP errors: say so; do not answer as if Lursa returned content

## Examples

Short skeleton (Flutter):

```text
search_graphs({ "query": "flutter", "limit": 5 })
# pick graph_id from cards
query_facade({
  "query": "widget build method",
  "graph_id": "<ID_FROM_SEARCH>",
  "detail": "summary"
})
```

Full sequences (Flutter, Riverpod, Supabase): [references/example-sequences.md](references/example-sequences.md)

## Edge cases

- User asks to “list all graphs” → explain full-catalog dumps are unsupported/harmful in Cursor; offer filtered/capped discovery instead
- Tool aliases differ → map to filtered discovery + targeted query intent
- Self-host → same workflow; replace MCP origin with the deployment’s `/mcp` URL
