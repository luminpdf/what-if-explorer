# What-if Explorer

**Explore beyond the obvious.** Discover possibilities you haven't considered.

What-if Explorer helps people and AI assistants discover unexpected possibilities, overlooked assumptions and counter-intuitive outcomes through structured reasoning and knowledge grounded in real-world events.

It is an [Agent Skill](https://agentskills.io/) and a Claude plugin. It adds no app, account, API key or server: your assistant uses its own model, guided by What-if Explorer's method and its Reality Library of 59 verified real-world cases.

## Quick install

```bash
npx skills add luminpdf/what-if-explorer
```

Claude Code:

```bash
claude plugin marketplace add luminpdf/what-if-explorer
claude plugin install what-if-explorer@what-if-explorer
```

Claude apps (claude.ai, Desktop, Cowork): upload the skill zip from the latest release under **Customize → Skills**. Details: [docs/install.md](docs/install.md).

## Just ask

No commands or keywords. The assistant uses What-if Explorer when exploring would help, and answers simple questions directly.

- "What haven't I considered before signing this rental agreement?"
- "What if our product becomes extremely successful?"
- "How could this architecture fail even if every component works correctly?"
- "What if lowering our price reduces demand?"
- "Has something like this happened in reality?"

## What you get

**What-if questions**: alternative possibilities anchored in your context, beyond the obvious.

> Generic: "What if the project fails?"
> What-if Explorer: "What if the project succeeds so quickly that the current operating model cannot keep up?"

**Niche assumptions**: overlooked conditions backed by a causal mechanism and a real event.

> *Everyday belief:* if every part of a system works correctly, the system works correctly.
> *Alternative:* when parts react to each other, correct local behaviour can synchronise into a system-wide failure.
> *Real event:* London's Millennium Bridge (2000), where people walking normally amplified a small sway until the bridge closed. ([source](https://en.wikipedia.org/wiki/Millennium_Bridge,_London))
> *Limits:* applying it to your system is a hypothesis to check, not a prediction.

**Reality Library**: real events with unexpected outcomes, each with the assumption it broke, its causal mechanism, enabling conditions and public sources. Cases are matched on **mechanism**, not topic, so an event from economics can shed light on a lease or a codebase. Browse the [Reality Cards](skills/what-if-explorer/references/reality-cases/).

More examples (rental agreement, product growth, engineering, pricing, employment contract): [examples](skills/what-if-explorer/references/examples.md). How it works: [docs/how-it-works.md](docs/how-it-works.md).

## Principles

- Facts, mechanisms, assumptions and hypothetical applications are always kept apart.
- Real events are named only with a source; anything from general knowledge is labelled "not verified". No invented events, figures or citations.
- No probabilities, no legal or financial conclusions, no decisions made for you.
- Domain-agnostic: agreements, business, product, engineering, research, planning and personal decisions.

## Compatibility

| Host | Status |
|---|---|
| Claude Code | Tested (2.1.133, Sonnet): the plugin and skill load, and the skill activated on its own for 6 of 6 exploration prompts and stayed out of 4 of 4 unrelated ones ([details](benchmarks/ACTIVATION.md)) |
| claude.ai | Tested: the plugin zip uploads, and from version 0.1.1 the skill activates on its own for a natural question (version 0.1.0 needed the skill to be named) |
| Claude Desktop, Cowork | Same plugin upload format as claude.ai; not yet tested |
| Other Agent Skills hosts (`npx skills add`) | Follows the [Agent Skills specification](https://agentskills.io/specification); not yet tested |

Tell us in an issue if you try it elsewhere.

## Benchmark

First run (2026-12-11): 7 fictional scenarios, one per domain. Each scenario ran in three configurations on the same model (Gemini 3.8 Flash): A native AI, B with the methodology, C with the methodology plus the Reality Library. A blind judge on the same model scored the outputs.

- **Evidence is where the Reality Library clearly helps.** Real events in configuration C were backed by a verified, sourced case 57 times, against 5 events from model memory. A and B cited 48 and 53 events from model memory, none verified.
- **Insight quality was close across all three.** The methodology (B) was judged most helpful in 3 of 7 scenarios for both What-if questions and niche assumptions, against 2 each for A and C. Most differences are within run-to-run noise.
- **C scored higher on niche novelty and evidence quality, and lower on plausibility.** Mechanism transfer from distant domains sometimes feels less believable.

One run per scenario on a small sample, with the judge from the same model family. Full tables, caveats and how to rerun: [benchmarks/RESULTS.md](benchmarks/RESULTS.md). The installed skill runs on your assistant's own model; these numbers measure the web engine.

## Privacy

No code runs, no network calls, no telemetry. Your documents and conversations stay with your assistant. See [PRIVACY.md](PRIVACY.md).

## Feedback

Tell us what worked and what didn't: [open an issue](https://github.com/luminpdf/what-if-explorer/issues). Please leave out confidential documents and personal data.

## License

Instructions and methodology: [MIT](LICENSE). Reality Library content: [CC BY 4.0](LICENSE-REALITY-LIBRARY.md).

Made by [Lumin](https://www.luminpdf.com). Version 0.1.2.
