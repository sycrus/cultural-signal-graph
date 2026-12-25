# Setup

## Install

Requires Python 3.11+ and [`uv`](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/sycrus/cultural-signal-graph.git
cd cultural-signal-graph
uv sync                      # install dependencies
```

Run every command from the repository root: `.env` is read from the current folder, and
`runs/` and `out/` are written there.

Use `uv run` (or activate `.venv`): the package lives under `src/`, so a bare `python`
imports whatever copy that interpreter has installed, which may be a different checkout.

## Start the web app

```bash
uv run python -m cultural_signal_graph.server        # http://127.0.0.1:8000
uv run python -m cultural_signal_graph.server 8080   # or another port
```

It opens in your browser and listens on this machine only.

Without `DEEPSEEK_API_KEY` the web app runs in **fixture mode** (a badge in the top bar):
recorded demo outputs on a pinned seed corpus, no model calls, so the whole loop is
explorable offline. Your question is saved, but the recorded outputs don't answer it.

## Go live

```bash
cp .env.example .env         # then set DEEPSEEK_API_KEY=sk-...  (auto-loaded)
```

Restart the app after changing `.env`. Live runs are billed to your own accounts. They
send your question and the source text to DeepSeek, and search queries to Brave or
Wikipedia.

The model provider is **DeepSeek**, through its Anthropic-compatible endpoint
(`https://api.deepseek.com/anthropic`): `deepseek-v4-flash` for the cheap tier,
`deepseek-v4-pro` for the premium tier.

## Settings

Set these in `.env` or the environment; the environment wins.

| Setting | Default | What it does |
|---|---|---|
| `DEEPSEEK_API_KEY` | unset | Turns on live runs. Required for the batch run |
| `BRAVE_API_KEY` | unset | Live web + news search; without it, search is Wikipedia-only |
| `CSG_FUTURES_MODEL_<TYPE>` | `deepseek-v4-flash` | The model for one kind of futures call |
| `CSG_FUTURES_TEMP_<TYPE>` | varies by type | The temperature for one kind of futures call |
| `CSG_FUTURES_MAX_PER_ORDER` | `6` | The most projections generated per order |
| `CSG_FUTURES_MAX_CHILDREN` | `3` | The most projections grown from one parent |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | unset | Exports batch-run traces: see [observability.md](observability.md) |

`<TYPE>` is one of `GENERATE`, `FORK`, `AXES`, `NARRATIVE`, `CLASSIFY`, `SUMMARIZE`,
`SUGGEST` or `GROUND`.

## Batch run

```bash
uv run python -m cultural_signal_graph
```

Runs the pipeline once on the built-in seed corpus, without the web app, and writes
[six artifacts](architecture.md#outputs) to `out/`, replacing the previous ones. It has no
fixture mode, so it needs `DEEPSEEK_API_KEY`.
