<div align="center">

# Cultural Signal Graph

**Cultural and trend forecasting you can trace back to its evidence.**

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)](pyproject.toml)

[Features](#features) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Documentation](#documentation)

![The runs list: each run with its graph's shape, question, scope and outcome](docs/images/runs-list.jpg)

</div>

Ask a question about where culture is heading. Cultural Signal Graph gathers sources, links
the signals it finds into a knowledge graph, and drafts a brief a strategist can check claim
by claim: **auditable, provenance-bearing reasoning**, not a black-box prediction.

| Mode | What it gives you |
|---|---|
| **Forecast** | An evidence-backed brief, with your sign-off on every cross-domain link |
| **Futures** | Speculative explorations grown from a forecast, kept apart from its evidence by design |

## Features

- **Traceable claims.** Every claim shows its confidence, validity window, reasoning and
  sources.
- **Conflicts stay visible.** Contradictory and low-confidence signals are flagged, never
  quietly averaged away.
- **Human sign-off.** When the models propose links across domains, the run pauses until a
  strategist approves or rejects each one.
- **Futures lenses.** See one exploration as a Scroll, Wheel, Cone, Matrix, Three Horizons
  or PESTLE view.
- **Ground this.** Search for evidence for and against a projection; you choose what to
  keep.
- **Exports.** Take a brief away as Markdown, JSON, a slide deck or an RDF graph.

![Sign-off: the run is paused until each proposed link is decided](docs/images/sign-off.jpg)

![An exploration on the Scroll, a projection open in the drawer](docs/images/futures-scroll.jpg)

<details>
<summary>More screenshots</summary>

**The brief**

![The brief](docs/images/brief.jpg)

**The graph, with the futures layer on**

![The graph, with the futures layer on](docs/images/graph.jpg)

**Three Horizons**

![Three Horizons](docs/images/futures-horizons.jpg)

**Dark theme**

![Futures mode in the dark theme](docs/images/futures-dark.jpg)

</details>

## Quick start

Requires Python 3.11+ and [`uv`](https://docs.astral.sh/uv/). No API key is needed to look
around.

```bash
git clone https://github.com/sycrus/cultural-signal-graph.git
cd cultural-signal-graph
uv sync
uv run python -m cultural_signal_graph.server
```

The app opens at `http://127.0.0.1:8000` in **fixture mode**: recorded demo outputs, no
model calls. To forecast your own questions, copy `.env.example` to `.env`, set
`DEEPSEEK_API_KEY` and restart. The [setup guide](docs/setup.md) covers web search, every
setting and batch runs.

## How it works

```mermaid
flowchart LR
    ask([Ask]) --> sources[Sources<br/><i>web search + known index</i>]
    sources --> extract[Extract signals<br/><i>cheap model</i>]
    extract --> align[Propose links<br/><i>premium model</i>]
    align --> gate{{"⛔ Sign-off<br/><i>the run pauses</i>"}}
    gate -- approve / reject each link --> draft[Draft reasoning<br/><i>premium model</i>]
    draft --> brief([Brief + graph])
    align -. no links proposed .-> draft
```

| Part | Built with |
|---|---|
| Pipeline | LangGraph, with DeepSeek models |
| Graph | RDF, through RDFLib |
| Server and storage | FastAPI, plain files and SQLite |
| Browser app | Preact, D3 and Cytoscape, with no build step |

More in [docs/architecture.md](docs/architecture.md).

## Documentation

| Guide | What it covers |
|---|---|
| [Setup](docs/setup.md) | Installing, going live, settings, batch runs |
| [User guide](docs/guide.md) | Each forecast step, and futures mode in full |
| [Architecture](docs/architecture.md) | Repository map, output files, design system |
| [Decision records](docs/adr/README.md) | Why it is built this way |
| [Observability](docs/observability.md) | Exporting batch-run traces to Langfuse |
| [Glossary](CONTEXT.md) | What Entity, Signal, Source and the rest mean here |
| Product specs | [Core](PRD.md), [web app](PRD-ui.md), [futures](PRD-futures.md), [workshop](PRD-workshop.md) |

## Development

`uv run pytest` runs the tests, which use fixtures and need no network or API key.
`uv run python -m cultural_signal_graph.eval_main` scores the golden set and enforces the
regression gate.

## Credits

Bundled fonts: [Barlow](src/cultural_signal_graph/static/vendor/fonts/Barlow-OFL.txt) and
[Kode Mono](src/cultural_signal_graph/static/vendor/fonts/KodeMono-OFL.txt), under the SIL
Open Font License. Bundled libraries: Preact, htm, Preact Signals, D3 and Cytoscape.js.
