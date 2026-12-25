# Architecture

How the code fits together and what a run writes to disk. The reasons behind these choices
are in the [decision records](adr/README.md); the terms are defined in
[CONTEXT.md](../CONTEXT.md).

## Overview

```mermaid
flowchart TB
    subgraph browser [Browser]
        stepper["Forecast stepper<br/><i>at /</i>"]
        futuresui["Futures mode<br/><i>at /futures</i>"]
    end
    subgraph server [FastAPI server]
        direction LR
        runstore["RunStore<br/><i>runs/ state machine</i>"] --> pipeline["LangGraph pipeline<br/><i>extract → align → ⛔ gate → draft</i>"]
        futures["Futures store<br/><i>op log, lenses, Ground this</i>"]
    end
    stepper <--> runstore
    futuresui <--> futures
    server --> deepseek[(DeepSeek<br/>models)]
    server --> search[(Brave / Wikipedia<br/>search)]
    server --> files[("runs folder<br/>files + SQLite")]
    batch["Batch run<br/><i>command line</i>"] --> pipeline
    batch -. OTel spans, if enabled .-> langfuse[(Langfuse)]
```

## Repository map

```
src/cultural_signal_graph/
  pipeline.py     batch run() + build_forecast_graph() (LangGraph, HITL interrupt)
  discovery.py    search-first source discovery     seed.py       sub-ontology auto-seed
  extraction.py   cheap-model extraction            alignment.py  premium-model links
  draft.py        premium-model reasoning           graph.py      RDFLib graph construction
  flags.py        flag + gate logic                 brief.py      brief assembly
  slides.py       .pptx export                      viz.py        the graph explorer page
  eval.py         eval harness + regression gate    golden.py     the golden set
  tracing.py      OpenTelemetry spans               tracking.py   prediction-accuracy telemetry
  checkpoint.py   file-backed checkpoints           llm.py        DeepSeek client, JSON/CURIE helpers
  server.py       the web app (FastAPI)             runstore.py   runs/ state machine
  futures/        speculative mode: generator, lenses, Ground this, promotion,
                  op-log replay, exports, RDF named graphs
  ontology/       upper.ttl, tech.ttl, gaming.ttl, shapes.ttl (SHACL)
  static/         the browser app, Preact + htm + signals, vendored, no build step:
                  app.js (forecast stepper), futures/ (futures mode),
                  ui.js + ui.css (shared components), shell.js (top bar),
                  tokens.css + theme.js (design tokens, light/dark), shape_glyph.js
                  (list fingerprints), vendored Cytoscape and D3
```

## Outputs

A batch run writes six files to `out/`:

| File | What it is |
|---|---|
| `brief.md` | the readable brief: claims, reasoning, conflicts, gated links |
| `brief.json` | the same, structured |
| `brief.pptx` | a client-facing slide deck |
| `graph.html` | the interactive graph explorer, self-contained and offline |
| `graph.ttl` | the RDF audit graph: confidence, temporal validity, provenance |
| `usage.json` | token usage per model call |

A web-app run is a directory under `runs/`; reopening and re-deciding are file reads, not
a database:

| File | What it is |
|---|---|
| `run.json` | the ask, sources, each stage's status and what it produced, sign-off state |
| `checkpoints.sqlite` | the LangGraph checkpoint: a paused run resumes across restarts |
| `state-pause.json` / `state-final.json` | the pipeline state at the gate and at finalize |
| `discovery.json` | the search trail: queries, results examined, what was selected |
| `brief.md` … `usage.json` | the same six artifacts as a batch run |
| `trends.json` | recorded trends, for prediction-accuracy telemetry |
| `notes.json` | the notes overlay |
| `oplog.sqlite` | futures mode: every exploration's operation log, one database per run |

Token usage, latency and eval scores are kept for audit (the API and `usage.json`), not
shown while reading a run. Batch runs can also export OpenTelemetry traces: see
[observability.md](observability.md).

## Design

Two themes from one set of tokens (`static/tokens.css`): a light reflective-LCD theme and
a dark phosphor console, with Kode Mono for display and data and Barlow for reading. Every
page is built from the same components and follows one hierarchy (levels, type and
spacing scales, page layouts, tab weights), documented in
[design/hierarchy.md](design/hierarchy.md) and held by tests.

![Futures mode in the dark theme](images/futures-dark.jpg)
