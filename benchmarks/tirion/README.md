# How much does the coding agent change the cost?

I gave two agents the same model, the same .NET app and the same ticket. Then I repeated the experiment with a second model.
All 80 changes built and passed the baseline and hidden tests.

**With GPT-6.3 Astra, Tirion cost 8.8% less than Codex CLI. With Opus 5.5, it cost 7.8% more than Claude Code.**
These are estimates at API prices. I ran the agents on subscriptions.

Sonar, the company behind Tirion, sponsored the video about this experiment.

## Results by architecture

Each row covers 20 runs, ten per architecture. The last column compares Tirion with the other agent on the same model.

| Model | Agent | Clean Architecture | Vertical Slice | Total | Passed | Cost difference |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra | Codex CLI 0.172.0 | $6.73 | $6.85 | $13.58 | 20/20 | — |
| GPT-6.3 Astra | Tirion 0.3.0 | $6.46 | $5.93 | $12.39 | 20/20 | −8.8% |
| Opus 5.5 | Claude Code 2.1.347 | $6.47 | $5.59 | $12.07 | 20/20 | — |
| Opus 5.5 | Tirion 0.4.0 | $6.85 | $6.16 | $13.01 | 20/20 | +7.8% |

On Astra, the gap between Codex and Tirion was $0.27 in Clean Architecture and $0.92 in Vertical Slice.
On Opus, Claude Code cost less in both apps.

## Average cost per ticket

Each cell is the mean of four runs, two in each app. I calculated the percentages before rounding the dollar amounts.

| Ticket | Codex CLI | Tirion on Astra | Difference | Claude Code | Tirion on Opus | Difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| T01 Reschedule a booking | $0.72 | $0.51 | −28.7% | $0.55 | $0.57 | +3.5% |
| T02 Premium discount | $0.84 | $0.95 | +12.6% | $0.71 | $0.88 | +24.6% |
| T03 Back-to-back bookings | $0.28 | $0.20 | −27.7% | $0.23 | $0.22 | −4.6% |
| T04 Utilization report | $0.55 | $0.43 | −21.8% | $0.48 | $0.50 | +2.6% |
| T05 Opening hours | $1.00 | $1.00 | <0.1% | $1.05 | $1.09 | +3.9% |

The discount ticket was the most expensive one for Tirion relative to its peers on both models.
It accounted for about $0.69 of the $0.94 gap on Opus.

## Where the tokens went on Astra

| Across 20 runs | Codex CLI | Tirion |
| --- | ---: | ---: |
| Fresh input tokens | 765,075 | 611,107 |
| Cached input tokens | 9,004,448 | 7,425,661 |
| Output tokens | 96,344 | 113,205 |
| Total tokens | 9,865,867 | 8,149,973 |
| Turns | 337 | 260 |

Tirion used 17% fewer tokens overall. Most of the reduction came from cached input, the cheapest tokens.
It also generated 18% more output. At $40 per million tokens, that extra output added about $0.67,
which explains why the dollar savings were smaller than the token savings.

## How I ran it

- I reused the [two apps](../../apps), [five tickets](../../spec/tasks) and [acceptance tests](../../acceptance)
  from the [architecture benchmark](../../README.md). Each agent started in a fresh workspace with the baseline tests.
  The harness graded the change with the hidden tests after the agent finished.
- For each model I ran five tickets × two architectures × two attempts × two agents. Both agents used high reasoning
  effort and the same subscription within each pair, ChatGPT for Astra and Claude Max for Opus.
- I used an experimental version of the harness with unattended execution and sandbox restrictions disabled.
  The instructions were in `AGENTS.md` for Codex and Tirion and `CLAUDE.md` for Claude Code.
  The public runner supports Claude Code directly. To try another agent, use [prepare and grade](../../README.md#use-a-different-agent).
- Only two runs cover each agent, ticket and architecture combination. Prompt caches can carry over between sessions.
  The Tirion version also changed between models. Treat the two comparisons separately and keep them separate from the original 50 runs.

## Check the numbers

Download the per-run data for [GPT-6.3 Astra](gpt-6.3-astra.csv) or [Opus 5.5](claude-opus-5-5.csv).
Each file has 40 rows. Group by `Agent` and sum `CostUSD` for totals, or group by `Agent` and `Task` and average
`CostUSD` for the ticket table. The percentage change is `(Tirion / other agent - 1) × 100`.

I used Claude Code's reported cost and calculated the other agents' costs from token counts at the
[models.dev](https://models.dev/) rates recorded on December 15, 2026. These are the rates in USD per million tokens.

| Model | Uncached input | Cache read | Cache write (5 min) | Cache write (1 h) | Output |
| --- | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra | $8 | $0.40 | — | — | $40 |
| Opus 5.5 | $4 | $0.20 | $5 | $8 | $20 |

The five token columns are mutually exclusive. Multiply each count by its rate, add the products and divide by one million.
The CSVs store costs to four decimal places. Neither Astra agent recorded cache writes.
