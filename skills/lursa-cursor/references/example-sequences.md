# Example tool-call sequences

Illustrative `graph_id` values are placeholders. Always use ids returned by **your** filtered discovery results—do not assume a fixed id exists for every tenant.

Shared Cursor note: keep `limit` small. If a tool result spills to a file or floods context, reduce `limit`/`detail`—do not request more.

Edge guidance:

- Zero matches → rephrase filters; do **not** call unfiltered `list_graphs`
- Untargeted `query_facade` returns candidates → pick an id and re-query; do not retry unbounded deep search

---

## EX-01 — Flutter

**Goal**: Ground an implementation answer in Flutter framework graphs.

1. Discover:

```text
search_graphs({ "query": "flutter", "limit": 5 })
```

2. Select one (or few) `graph_id`s from compact cards.

3. Optional: if the card is too thin:

```text
describe_graph({ "graph_id": "<ID_FROM_SEARCH>" })
```

4. Targeted query:

```text
query_facade({
  "query": "widget build method",
  "graph_id": "<ID_FROM_SEARCH>",
  "detail": "summary"
})
```

Optional HTTP proxy (never commit a real key):

```bash
curl -s "https://mcp.lursa.ai/v1/tools/search_graphs" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"query":"flutter","limit":5}'
```

---

## EX-02 — Riverpod

**Goal**: Ground Riverpod state-management questions.

1. Discover:

```text
search_graphs({ "query": "riverpod", "limit": 5 })
```

2. Select `graph_id`(s).

3. Optional metadata for one id: `describe_graph` / `get_graph`.

4. Targeted query:

```text
query_facade({
  "query": "provider state update",
  "graph_id": "<ID_FROM_SEARCH>",
  "detail": "summary"
})
```

---

## EX-03 — Supabase

**Goal**: Ground Supabase client setup or auth-session patterns.

1. Discover:

```text
search_graphs({ "query": "supabase", "limit": 5 })
```

2. Select one or a small set of `graph_id`s (prefer the best match; avoid loading many graphs).

3. Optional: `describe_graph` on the chosen id if needed.

4. Targeted query:

```text
query_facade({
  "query": "create client auth session",
  "graph_id": "<ID_FROM_SEARCH>",
  "detail": "summary"
})
```

Prefer `paths` when the question is about relationship/flow between concepts and the tool accepts it.
