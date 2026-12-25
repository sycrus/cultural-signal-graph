# User guide

How to take a question to a forecast brief, then explore futures from it. To install and
start the app, see [setup.md](setup.md).

## How a forecast works

The web app walks the steps in the [pipeline diagram](../README.md#how-it-works); the
run **pauses** at sign-off, and nothing proceeds until a strategist decides. That is the moment the product adds judgment.

1. **Ask.** Category, question, time window, optional market (region blocs like SEA,
   LATAM, GCC and every country are suggested; any text works).
2. **Sources.** A cheap-model call writes 2–3 search queries; results come from Brave
   (web + news) when `BRAVE_API_KEY` is set, else Wikipedia, pooled and deduplicated; the
   known index adds high-credibility sources only when they share a topic with the
   question. The search trail is kept as `discovery.json`. Add, remove or reset sources
   until the run starts; then they lock.
3. **Run.** Extraction turns sources into typed entities and signals, each with a
   confidence and a validity window; alignment proposes cross-domain equivalence links.
   The Run step shows the pipeline as a column, each stage saying what it did ("7 signals
   about 6 entities", "4 cross-domain links proposed"); a stage that fails says so, with
   its error.

   ![The Run step: each stage and what it produced](images/run-flow.jpg)

4. **Sign-off.** A LangGraph `interrupt()` parks the run. Approve a link and it is
   asserted as real; reject it and it is dropped. Each link lists the sources behind both
   sides. The decision stays editable until export: undo parks the run at the gate again
   and re-runs what follows.

   ![Sign-off: the run is paused until each proposed link is decided](images/sign-off.jpg)

5. **Brief.** Drafting writes a reasoning chain per claim; provenance stays structural, so
   a claim can't cite a source it didn't come from. The brief shows each claim with its
   confidence, validity window, reasoning and sources, then the flagged signals (surfaced,
   never averaged away) and the gated links with their outcome. Exports: Markdown, JSON,
   a slide deck and the RDF graph.

   ![The brief](images/brief.jpg)

6. **Graph.** The run's evidence as panels, read left to right in provenance order:
   source → signal → entity. Search, click to trace a node's neighbours, and add notes to
   any node or link (an overlay: notes never change reasoning or provenance). **Show
   futures layer** adds the run's explorations beside the evidence they grow from.

   ![The graph, with the futures layer on](images/graph.jpg)

Past runs reopen from the runs list; every step has its own address
(`/?run=<id>&step=brief`), so refresh, Back and links work.

## Futures mode

Speculative explorations grown from a run's evidence: a second mode, one switch away
(**Forecast | Futures** in the top bar). Futures output never enters the forecast's
evidence or brief; crossing back is deliberate (promotion).

![An exploration on the Scroll, a projection open in the drawer](images/futures-scroll.jpg)

- **Explorations.** A goal plus chosen anchors generates projections order by order
  (orders are causal depth, not time), filling in live as each order lands. Stopping and
  continuing are safe: an operation log checkpoints everything.
- **Lenses** re-view the same projections without generating anything: the **Scroll**
  (anchors in a Present column, projections on a time axis), **Wheel**, **Cone**
  (plausibility wedges), **Matrix** (2×2 axes, seeded worlds and narratives), **Three
  Horizons** and **PESTLE** (multi-label swimlanes). Lenses tag; you can override any tag
  by dragging.

  ![Three Horizons](images/futures-horizons.jpg)

- **Your own additions.** Grounded assumptions (backed by a reference), wild cards (no
  evidence, tagged and greyed) and standalone references. All futures-scoped.
- **Edit, fork, undo.** Every action is an undoable op, recorded under your name; an edit
  marks what grew from it stale, and regenerate-downstream replaces the stale branch.
- **Ground this.** The one agent: a bounded search for evidence *for and against* a
  projection (model-written queries, each result judged support or contradict, at most one
  refinement round). Proposals are never added automatically; you accept them one by one
  as references that record what they ground and their stance.
- **Promotion.** A futures-scoped reference becomes forecast evidence only by creating a
  new run; the original run and its explorations are untouched.
- **Export.** `exploration.md` (a readable walk by order), `exploration.json`, the
  operation log (`log.jsonl`, re-importable) and the exploration's named graph
  (`exploration.trig`).
