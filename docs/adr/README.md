# Architecture decisions

| ADR | Decision |
|---|---|
| [0001](0001-langgraph-for-agent-orchestration.md) | LangGraph for agent orchestration |
| [0002](0002-rdflib-file-backed-graph.md) | RDFLib + files for the graph, not a graph database |
| [0003](0003-category-is-a-runtime-input.md) | Category is a runtime input, not a constant |
| [0004](0004-hybrid-source-discovery.md) | Known-index-first source discovery (superseded by 0009) |
| [0005](0005-hybrid-ontology-retrieval.md) | Hybrid ontology retrieval: embedding-first, LLM on miss |
| [0006](0006-otel-traces-langfuse-evals.md) | OpenTelemetry traces + Langfuse for observability and evals |
| [0007](0007-lenses-are-views-over-one-projection-dag.md) | Futures lenses are views over one projection DAG |
| [0008](0008-futures-operation-log-plain-workflow.md) | Futures: an operation log as source of truth, a plain workflow |
| [0009](0009-search-first-source-discovery.md) | Search-first source discovery, the index as a relevance-gated supplement |
| [0010](0010-futures-cross-into-evidence-only-by-promotion.md) | Futures enter forecast evidence only through promotion (a new run) |
| [0011](0011-futures-frontend-preact-d3-no-build.md) | Preact + htm + signals and D3, vendored, no build step (the stepper too, since #71) |
| [0012](0012-workshop-is-a-second-surface-on-the-futures-engine.md) | Workshops are a second surface on the futures engine |
| [0013](0013-operation-log-in-sqlite.md) | The operation log in SQLite; JSONL stays the export format |
