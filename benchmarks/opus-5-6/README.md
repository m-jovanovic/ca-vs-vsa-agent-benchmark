# Does Opus 5.6 change the result?

I ran the [architecture benchmark](../../README.md) again with Opus 5.5 and Opus 5.6, both at high effort.
I did it twice: first with the harness's default permissions, and then with the permission checks turned off.
That's 160 sessions, and all 160 changes built and passed the baseline and hidden tests.

The permissions changed the answer to both of my questions:

| | Default permissions | Permission checks off |
| --- | ---: | ---: |
| VSA compared to CA, Opus 5.5 | -11% | -3% |
| VSA compared to CA, Opus 5.6 | -9% | -5% |
| Opus 5.6 compared to Opus 5.5 | +32% | +7% |
| Sessions per model | 50 | 30 |

**With the default permissions, the same work cost about 10% less in the Vertical Slice app.**

**With the permission checks off, VSA was only about 4% cheaper, and that could be chance.**

**Most of the extra cost of Opus 5.6 also went away.** It cost 7% more than Opus 5.5 instead of 32%, and it finished 22% sooner.

The costs are estimates at API prices. I ran the agents on a Claude subscription.

The next three sections are about the runs with the default permissions.
[The runs without permission checks](#without-permission-checks) come after that.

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

## Without permission checks

By default the harness only allows a list of common commands. Anything else is refused, and nobody is there to approve it.
Claude Code refused 2.9 commands per run with Opus 5.6 and 1.4 with Opus 5.5.

Opus 5.6 often wrote a whole change in one shell command. When that was refused, it had to write the code again.
To see how much this mattered, I ran every ticket three more times in each app with `--yolo`, which skips the checks.
Nothing was refused in those 60 sessions.

| Average for all five tasks | CA, Opus 5.5 | VSA, Opus 5.5 | Difference | CA, Opus 5.6 | VSA, Opus 5.6 | Difference |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cost** | **$2.73** | **$2.66** | **-3%** | **$2.94** | **$2.80** | **-5%** |
| Source files changed | 51 | 29 | -44% | 53 | 29 | -44% |
| App files read | 120 | 69 | -43% | 208 | 124 | -40% |
| Output tokens | 50,084 | 49,370 | -1% | 45,075 | 41,985 | -7% |
| Time | 8m 07s | 7m 57s | -2% | 6m 25s | 6m 05s | -5% |
| Correct runs | 15/15 | 15/15 | | 15/15 | 15/15 | |

- **I can't rule out that the architecture gap is chance here.** Over both models VSA was 4% cheaper, with a 95% interval
  from 7% cheaper to no difference. I'd expect a gap this big by chance about once in 9 tries.
- **The gap did get smaller.** It went from 10% to 4%, and the 95% interval for that change is 2 to 11 points.
- **Everything got cheaper.** Opus 5.5 cost 25% less than with the default permissions, and Opus 5.6 cost 39% less.

The cost per ticket, averaged over both apps:

| Ticket | Opus 5.5 | Opus 5.6 | Difference |
| --- | ---: | ---: | ---: |
| T01 Reschedule a booking | $0.51 | $0.54 | +5% |
| T02 Premium discount | $0.64 | $0.69 | +9% |
| T03 Back-to-back bookings | $0.19 | $0.27 | +40% |
| T04 Utilization report | $0.43 | $0.53 | +25% |
| T05 Opening hours | $0.93 | $0.84 | -10% |
| **All five** | **$2.69** | **$2.87** | **+7%** |

The 95% interval for the total is +3% to +11%. Opus 5.6 took 6m 15s and Opus 5.5 took 8m 02s.

### Why the architecture gap got smaller

The agents worked differently without the checks. With the default permissions they mostly used Claude Code's own tools to
read, edit and write files, about 79 calls for all five tasks with Opus 5.5 and 116 with Opus 5.6.
Without the checks they made almost none of those calls. They read and wrote many files at once with shell scripts.

I think that's why CA caught up. The agent still read and changed far more files in the CA app,
but an extra file costs less when one script handles all of them. I didn't test this separately.

### My first estimate was wrong

Before I had these runs, I estimated the cost of the refused commands from their length. That gave a gap of about 18%
between the models, and I wrote that the architecture result wouldn't change. Both were wrong. I only counted the refused
commands, and turning off the checks also changed how the agents worked.

## How I ran it

- I used the same [apps](../../apps), [tickets](../../spec/tasks) and [acceptance tests](../../acceptance), and the harness
  on `main`.
- Both models ran the same ticket at the same time, on the same Mac mini, with Claude Code 2.1.354.
  The order of the apps switched every round.
- With the default permissions I ran five tickets x two apps x five runs x two models. With `--yolo` it was three runs
  instead of five. I didn't leave out or repeat any of them. The four pilot runs I did before each batch, on T03, aren't included.
- In total, the 100 sessions with default permissions cost about $83 at API prices, and the 60 without checks cost about $33.

Keep in mind:

- The harness report overstates "Distinct files read" for Opus 5.6. It reads many files with one shell command, and the
  harness turns some of those patterns into file names that don't exist. I counted a file as read when at least 60% of its
  distinctive lines came back to the agent. The result is about the same at 40% and 80%.
  Don't compare these counts with the ones in the main README, which came from the harness.
- The Mac mini wasn't idle during the first batch. A separate Postgres load-testing setup was running on it for most of that
  time, so don't compare the times between the two batches. Both models ran side by side, so they shared the same conditions.
- I ran the two batches on different nights, and the second one has fewer runs.
- Both apps are small, about 2,000 lines each.
- I only tested high effort. Other effort levels could give different results.
- I didn't compare the quality of the code beyond the build, the analyzers and the tests.

## Check the numbers

Download the per-run data:

- Default permissions, 50 rows each: [Opus 5.5](claude-opus-5-5.csv) and [Opus 5.6](claude-opus-5-6.csv)
- Permission checks off, 30 rows each: [Opus 5.5](claude-opus-5-5-no-permission-checks.csv) and
  [Opus 5.6](claude-opus-5-6-no-permission-checks.csv)

To get the numbers in the tables, average a column for each task and then add up the five tasks.

`CostUSD` is the cost Claude Code reported. These are the prices in USD per million tokens, the same for both models:

| Uncached input | Cache read | Cache write (5 min) | Cache write (1 h) | Output |
| ---: | ---: | ---: | ---: | ---: |
| $4 | $0.20 | $5 | $8 | $20 |

`ThinkingTokens` is already included in `OutputTokens`. `AppFilesRead` uses the count described above.
`FileToolCalls` counts Claude Code's Read, Edit, Write, Glob and Grep tools.
`BlockedTokensEst` and `BlockedCostEstUSD` are from my first estimate, which turned out too low.
