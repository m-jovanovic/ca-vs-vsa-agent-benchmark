# Does Opus 5.6 change the result?

I ran the [architecture benchmark](../../README.md) again with Opus 5.5 and Opus 5.6, both at high effort.
That's 50 sessions per model, and all 100 changes built and passed the baseline and hidden tests.

**The same work cost less in the Vertical Slice app with both models: 11% less with Opus 5.5 and 9% less with Opus 5.6.**

**Opus 5.6 cost 32% more than Opus 5.5 in this setup.** Part of that gap comes from my harness, which blocked some of the
commands the agents tried to run. I estimate the gap would be about 18% [without the blocked commands](#blocked-commands).

The costs are estimates at API prices. I ran the agents on a Claude subscription.

## Results by architecture

Each number is the average for all five tasks, from five runs of each task.

| | CA, Opus 5.5 | VSA, Opus 5.5 | Difference | CA, Opus 5.6 | VSA, Opus 5.6 | Difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cost** | **$3.79** | **$3.36** | **-11%** | **$4.96** | **$4.50** | **-9%** |
| Source files changed | 53 | 28 | -47% | 53 | 28 | -47% |
| App files read | 116 | 65 | -44% | 203 | 111 | -45% |
| Output tokens | 71,320 | 62,495 | -12% | 90,649 | 82,268 | -9% |
| Time | 10m 01s | 8m 58s | -11% | 11m 30s | 10m 24s | -10% |
| Correct runs | 25/25 | 25/25 | | 25/25 | 25/25 | |

- **The architecture gap is unlikely to be luck with either model.** I'd expect a cost gap this big by chance less than
  once in 1,000 tries (permutation test).
- **I can't tell whether the gap changed between the models.** The difference between 11% and 9% is well within the noise.
- **Opus 5.5 gave me almost the same costs as last time.** My [first 50 runs](../../README.md#what-i-found) came out at
  $3.70 for CA and $3.33 for VSA, on a different machine and an older version of Claude Code.

## Average cost per ticket

Each cell is the average of ten runs, five in each app. I calculated the percentages before rounding.

| Ticket | Opus 5.5 | Opus 5.6 | Difference |
| --- | ---: | ---: | ---: |
| T01 Reschedule a booking | $0.61 | $0.77 | +26% |
| T02 Premium discount | $0.94 | $1.25 | +33% |
| T03 Back-to-back bookings | $0.21 | $0.31 | +49% |
| T04 Utilization report | $0.55 | $0.75 | +35% |
| T05 Opening hours | $1.27 | $1.66 | +31% |
| **All five** | **$3.57** | **$4.73** | **+32%** |

The 95% interval for the total is +28% to +37%. Opus 5.6 also took 15% longer, 10m 57s compared to 9m 29s.

## Where the money went

Both models have the same prices, so the whole gap comes from how many tokens they used.
These are averages for all five tasks, over both apps.

| | Opus 5.5 | Opus 5.6 | Change |
| --- | ---: | ---: | ---: |
| New context (cache writes) | $1.55 | $2.40 | +$0.85 |
| Output without thinking | $1.11 | $1.52 | +$0.41 |
| Context sent again (cache reads) | $0.69 | $0.60 | -$0.09 |
| Thinking | $0.23 | $0.21 | -$0.02 |

Opus 5.6 used 9% fewer tokens in total and still cost more. It saved on cached input, which is the cheapest kind of token,
and used more of the expensive kinds.

The two models also worked differently:

| | Opus 5.5 | Opus 5.6 | Difference |
| --- | ---: | ---: | ---: |
| App files read | 91 | 157 | +74% |
| Tool calls | 121 | 175 | +45% |
| Requests to the model | 73 | 51 | -30% |
| `dotnet test` commands | 7 | 10 | +45% |
| Source lines added | 665 | 594 | -11% |
| Test files changed | 5.7 | 7.7 | +35% |

Opus 5.6 read more of the app and made more tool calls in each request. It wrote less production code,
touched more test files and ran the tests more often. Both models passed every hidden test, so this benchmark can't show
whether the extra reading and testing would pay off on harder work.

## Blocked commands

By default the harness only allows a list of common commands. Anything else is refused, and nobody is there to approve it.
Claude Code refused 2.9 commands per run with Opus 5.6 and 1.4 with Opus 5.5.

Opus 5.6 often wrote a whole change in one shell command. When that was refused, it had to write the code again.
I estimated the cost of the refused commands from their length, and rounded the numbers at the end:

| Average for all five tasks | Opus 5.5 | Opus 5.6 | Difference |
| --- | ---: | ---: | ---: |
| Measured cost | $3.57 | $4.73 | +32% |
| Estimated cost of refused commands | $0.30 | $0.85 | |
| Cost without them | $3.28 | $3.88 | +18% |

This is a rough estimate. To measure it, I'd have to repeat the runs with the permission checks turned off.
It doesn't change the architecture result. With the same adjustment, VSA is still 9% cheaper with both models.

## How I ran it

- I used the same [apps](../../apps), [tickets](../../spec/tasks) and [acceptance tests](../../acceptance), and the harness
  on `main` with its default permissions.
- Both models ran the same ticket at the same time, on the same Mac mini, with Claude Code 2.1.354.
  The order of the apps switched every round.
- I ran five tickets x two apps x five runs x two models. I didn't leave out or repeat any of them.
  The four pilot runs I did first, on T03, aren't included.
- In total, the 100 sessions cost about $83 at API prices.

Keep in mind:

- The harness report overstates "Distinct files read" for Opus 5.6. It reads many files with one shell command, and the
  harness turns some of those patterns into file names that don't exist. I counted a file as read when at least 60% of its
  distinctive lines came back to the agent. The result is about the same at 40% and 80%.
  Don't compare these counts with the ones in the main README, which came from the harness.
- The Mac mini wasn't idle. A separate Postgres load-testing setup was running on it for most of the benchmark, so treat the
  times as less certain than the costs. Both models ran side by side, so they shared the same conditions.
- Both apps are small, about 2,000 lines each.
- I only tested high effort. Other effort levels could give different results.
- I didn't compare the quality of the code beyond the build, the analyzers and the tests.

## Check the numbers

Download the per-run data for [Opus 5.5](claude-opus-5-5.csv) or [Opus 5.6](claude-opus-5-6.csv). Each file has 50 rows.
To get the numbers in the tables, average a column for each task and then add up the five tasks.

`CostUSD` is the cost Claude Code reported. These are the prices in USD per million tokens, the same for both models:

| Uncached input | Cache read | Cache write (5 min) | Cache write (1 h) | Output |
| ---: | ---: | ---: | ---: | ---: |
| $4 | $0.20 | $5 | $8 | $20 |

`ThinkingTokens` is already included in `OutputTokens`. `AppFilesRead` uses the count described above.
`BlockedTokensEst` and `BlockedCostEstUSD` are my estimates.
