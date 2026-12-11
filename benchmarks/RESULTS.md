# Benchmark results

Run: 2026-12-11 · Model: Google Gemini gemini-3.8-flash · Judge: Google Gemini gemini-3.8-flash (same model, blind) · Scenarios: 7 (fictional, one per domain)

Configurations, all with the same model, scenario text, output budget and no web access:
- **A. Native AI**: the model with the product's definitions only.
- **B. Methodology**: A plus the What-if Explorer methodology.
- **C. Methodology + Reality Library**: B plus mechanism-matched Reality Library cases.

## What-if questions

| | A. Native AI | B. Methodology | C. Methodology + Reality Library |
|---|---|---|---|
| Judged most helpful (scenarios) | 2 | 3 | 2 |
| Discoveries per scenario (avg) | 1.7 | 1.7 | 1.4 |
| novelty (1-5) | 3.7 | 3.6 | 3.7 |
| relevance (1-5) | 5.0 | 5.0 | 4.7 |
| plausibility (1-5) | 5.0 | 5.0 | 4.4 |
| causal reasoning (1-5) | 4.3 | 4.6 | 4.0 |
| evidence quality (1-5) | 3.0 | 3.0 | 2.4 |
| actionability (1-5) | 4.3 | 4.1 | 3.7 |
| diversity (1-5) | 4.4 | 4.3 | 4.6 |
| Unsupported claims (total) | 0 | 0 | 1 |
| Redundant items (total) | 0 | 1 | 0 |
| Items generated (total) | 41 | 41 | 42 |

## Niche assumptions

| | A. Native AI | B. Methodology | C. Methodology + Reality Library |
|---|---|---|---|
| Judged most helpful (scenarios) | 2 | 3 | 2 |
| Discoveries per scenario (avg) | 1.4 | 1.6 | 1.4 |
| novelty (1-5) | 3.6 | 3.6 | 3.9 |
| relevance (1-5) | 4.9 | 4.9 | 4.6 |
| plausibility (1-5) | 4.7 | 4.6 | 4.3 |
| causal reasoning (1-5) | 4.1 | 4.6 | 3.9 |
| evidence quality (1-5) | 3.3 | 3.1 | 3.9 |
| actionability (1-5) | 4.0 | 3.7 | 3.6 |
| diversity (1-5) | 4.1 | 3.7 | 3.9 |
| Unsupported claims (total) | 0 | 0 | 0 |
| Redundant items (total) | 0 | 1 | 0 |
| Items generated (total) | 23 | 21 | 24 |

## Evidence

| | A | B | C |
|---|---|---|---|
| Real events backed by a verified library case | 0 | 0 | 57 |
| Real events from model knowledge (unverified) | 48 | 53 | 5 |

## Per scenario

| Scenario | Most helpful: What-ifs | Most helpful: Niches | Judge's reason (niches) |
|---|---|---|---|
| 01-rental-agreement | B | B | Set X provides sharp, highly relevant commercial discoveries directly derived from the contract terms, notably the mathematical incentive to abandon the deposit rather than reinstate the unit, and the capacity ceiling during office lunch peaks. |
| 02-employment-contract | A | C | Set Y provides the highest quality conceptual insights, notably demonstrating how the training repayment fee functions as an affordable exit price rather than a lock-in, and how an acquisition can leave contract language formally intact while emptying it of practical earning value. |
| 03-business-proposal | B | C | Set X examines the document most comprehensively, surfacing two non-obvious operational traps: the vendor lock-in risk created by letting the agency own the source code, and the mathematical flaw of using a 2-month pilot to gauge redemption rates when stamps take longer to mature. |
| 04-product-idea | C | A | Set Y directly tackles the pitch's foundational assumption: that automated meal planning saves time, effectively revealing how rigid planning and ignoring existing pantry stock actually introduces guilt, waste, and extra friction for busy parents. |
| 05-technical-design | B | B | Set X digs into the specific architectural parameters in the document to surface non-obvious failure dynamics, particularly how synchronous I/O will exhaust worker threads without triggering CPU-based autoscaling, and how read caching multiplies database write-lock contention. |
| 06-strategic-decision | A | A | Set Y combines strong operational insight (catching the dangerous gap between doubling ingredient orders and only projecting a 40% volume gain) with tightly relevant domain evidence, such as Baba Shiv's pricing-efficacy study and retail commission dynamics. |
| 07-counterintuitive-outcome | C | B | Set X provides the most rigorous operational reasoning by identifying how splitting a 12-agent pool into 9 and 3 destroys queue pooling efficiency, explaining how wait times can worsen even without volume changes. |

## Caveats
- One run per scenario and configuration; model output varies between runs.
- The judge is the same model family that generated the outputs, so it may share its blind spots. Labels were shuffled and anonymous.
- Seven fictional scenarios are a small sample; treat differences of a few tenths as noise.
- This measures the web engine (Gemini). The Agent Skill runs on the host's own model and is not covered by these numbers.

Raw outputs and scores: `benchmarks/results/` in the source repository. Rerun: `npx tsx benchmarks/run.ts`.
