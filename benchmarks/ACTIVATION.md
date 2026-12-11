# Natural activation test

Host: Claude Code 2.1.133 (Claude Code) (headless) · Model: sonnet · Date: 2026-12-11

Each prompt ran in an empty folder with only the What-if Explorer plugin loaded. No prompt names the skill or uses a command.

Result: 10/10 as expected.

| Prompt | Should activate | Activated | Reality cases read |
|---|---|---|---|
| rental | yes | yes | 3 |
| product-success | yes | yes | 3 |
| architecture | yes | yes | 4 |
| reverse-pricing | yes | yes | 2 |
| assumptions | yes | yes | 3 |
| vietnamese-offer | yes | yes | 2 |
| fact | no | no | 0 |
| translate | no | no | 0 |
| code | no | no | 0 |
| summary | no | no | 0 |

Full answers: `benchmarks/activation-results/`.
