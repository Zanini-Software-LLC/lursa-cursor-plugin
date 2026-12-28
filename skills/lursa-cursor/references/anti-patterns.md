# Anti-patterns (expanded)

Canonical short list lives in `SKILL.md`. This table is for debugging agent loops.

| ID | Forbidden | Remediation |
|----|-----------|-------------|
| AP-UNFILTERED-LIST | `list_graphs` with no filters / “load the catalog” | `search_graphs` with `query`/`tags` + low `limit` |
| AP-FULL-CATALOG-DUMP | Requesting all graphs into context | Capped filtered page only; refine query |
| AP-UNTARGETED-DEEP | `query_facade` without graph targets expecting full-catalog hits | Use candidates → pick id → re-query with `graph_id` |
| AP-HUGE-LIMIT | Raising `limit` to “get everything” | Stay ≤20 (prefer 5); page with filters if needed |
| AP-MAX-DETAIL | Default `detail=full` | Prefer `summary` or `paths` |
| AP-FABRICATE | Inventing docs when MCP empty/error | Report failure; stop grounding claims |
| AP-STRIP-META | Removing disclaimer/provenance/confidence | Preserve envelope cues when relaying |
| AP-DESCRIBE-AS-DISCOVERY | Calling `describe_graph`/`get_graph` for every card | Describe **one** selected id after discovery |
