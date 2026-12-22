# Clean Architecture vs Vertical Slice Architecture for AI agents

Which architecture is cheaper for an AI coding agent to work in?

This repo has the same meeting-room booking API built twice, once with Clean Architecture (CA) and once with
Vertical Slice Architecture (VSA). The harness gives the same ticket to a fresh Claude Code session in each app, then
records the cost, tokens, time and files touched. Hidden tests decide whether the change is correct.

**In my runs, the same work cost about 10% less in the VSA app.**

I also ran a [second experiment with Tirion, Codex CLI and Claude Code](benchmarks/tirion/README.md).
This time I kept the model fixed within each comparison and changed the coding agent.
The write-up includes results for both architectures and the numbers from all 80 runs.

I later [repeated the benchmark with Opus 5.5 and Opus 5.6](benchmarks/opus-5-6/README.md).
VSA was cheaper with both models, by 11% and 9%.

## My thesis

**Vertical slices are cheaper for AI agents to work in.**

An agent pays for everything it reads and writes. In Clean Architecture, one feature is spread across several projects,
so the agent has to read and edit more files. In a vertical slice, most of that code is in one file.
The agent needs less context to make the same change, and that costs less.

## What I found

I ran all five tasks five times in each app with Claude Code and Opus 5.5 at high effort. All 50 runs were correct.

| Average for all five tasks | CA | VSA | Difference |
| --- | ---: | ---: | ---: |
| **Cost** | **$3.70** | **$3.33** | **-10%** |
| Source files changed | 52 | 28 | -47% |
| Files read | 144 | 81 | -44% |
| Output tokens | 68,461 | 63,450 | -7% |
| Time | 10m 24s | 9m 47s | -6% |

VSA had the lower average cost on every task:

| Task | CA | VSA | Difference |
| --- | ---: | ---: | ---: |
| T01 Reschedule a booking | $0.67 | $0.60 | -11% |
| T02 Premium discount | $0.91 | $0.85 | -7% |
| T03 Back-to-back bug | $0.23 | $0.22 | -3% |
| T04 Utilization report | $0.56 | $0.47 | -16% |
| T05 Opening hours | $1.33 | $1.19 | -10% |

- **The cost gap is unlikely to be luck.** I'd expect a gap this big by chance about once in 1,000 tries (permutation test).
- **The time gap could be noise.** It points the same way, but 50 runs aren't enough to be sure.
- **Small fixes cost about the same.** T03 is a one-file change in both apps, so there was almost nothing to save.
- **VSA didn't win on everything.** The agent took about 20% more turns on T04, and made more separate calls to read files.
- **Both architectures work.** The agent solved every task in both apps, so this is about cost and not about correctness.

I see this as directional evidence for the thesis. The file counts fit my explanation, but I didn't test the cause separately.

Keep in mind:

- Both apps are small, about 2,000 lines each. A bigger codebase could give different results.
- For this first experiment I only tested one agent with one model.
- I didn't compare the quality of the code beyond the build, the analyzers and the tests.
- I threw out an earlier batch, because the VSA app started with build warnings that the agent stopped to fix.
- In these runs the instructions were in `CLAUDE.md`. I moved them to `AGENTS.md` when I published the repo.

I didn't include the raw results from the original 50 runs. You can [run the benchmark yourself](#try-it-out).

## Results from other models

Community runs with the same harness, all five tasks, five runs each, `--effort high`, Claude Code.

| Average for all five tasks | Opus 5.5 (above) | Sonnet 5.5 | Haiku 5.5 |
| --- | ---: | ---: | ---: |
| **Cost, CA → VSA** | $3.70 → $3.33 (**-10%**) | $1.74 → $1.66 (**-5%**) | $0.47 → $0.43 (**-10%**) |
| Source files changed | -47% | -48% | -47% |
| Files read | -44% | -32% | -18% |
| Output tokens | -7% | -5% | -10% |
| Time | -6% | -4% | -14% |
| Correct runs | 50/50 | 50/50 | 50/50 |

Average cost per task, CA → VSA:

| Task | Sonnet 5.5 | Haiku 5.5 |
| --- | ---: | ---: |
| T01 Reschedule a booking | $0.29 → $0.26 (-11%) | $0.040 → $0.032 (-20%) |
| T02 Premium discount | $0.51 → $0.47 (-8%) | $0.152 → $0.068 (-55%) |
| T03 Back-to-back bug | $0.08 → $0.06 (-24%) | $0.010 → $0.010 (0%) |
| T04 Utilization report | $0.28 → $0.24 (-15%) | $0.036 → $0.034 (-6%) |
| T05 Opening hours | $0.58 → $0.63 (**+8%**) | $0.238 → $0.284 (**+19%**) |

- **VSA is cheaper overall on every model tested.** The agent also changed about half as many source files in VSA with every model.
- **T05 flips with the smaller models.** On the largest task, Sonnet and Haiku spent more in VSA, while Opus still saved 10%. They read fewer files there, but took longer to finish.
- **The Sonnet gap is small.** With medians instead of means, Sonnet's total cost is about the same in both apps (VSA/CA = 1.01).
- Runs by [@Undermove](https://github.com/Undermove) on macOS, .NET 11.0.101.

## What's inside

| Path | What it is |
| --- | --- |
| `apps/ca` | The Clean Architecture app: SharedKernel, Domain, Application, Infrastructure and Web.Api. |
| `apps/vsa` | The Vertical Slice app: one project, with one file per use case in `Features/`. |
| `spec/requirements.md` | The spec both apps implement. |
| `spec/tasks/` | The five tickets the agent gets. |
| `acceptance/` | HTTP tests that run against either app. `Baseline/` covers the spec and `Tasks/` holds the hidden tests. |
| `reference/` | Example solutions, as patches. |
| `harness/bench.cs` | The benchmark runner, a single-file .NET app. |

Both apps share the same entities, libraries, analyzers and endpoints. The main difference is where the code lives.

| | CA | VSA |
| --- | ---: | ---: |
| Projects | 5 | 1 |
| C# files (without migrations) | 79 | 44 |
| Folders with C# files | 35 | 11 |

Each app has an `AGENTS.md` that explains its layout and conventions. `CLAUDE.md` only points to it.

## Prerequisites

- [.NET 11 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/), running (the tests start Postgres with Testcontainers)
- Git
- [Claude Code](https://claude.com/claude-code), installed and logged in (only needed for real agent runs)

I've run the harness on Windows and macOS.

## Try it out

Clone the repo, and run every command from its root:

```bash
git clone https://github.com/m-jovanovic/ca-vs-vsa-agent-benchmark.git
cd ca-vs-vsa-agent-benchmark
```

### 1. Do a dry run (free)

A dry run prepares the workspaces, runs the tests and writes a report, but it doesn't start an agent.

```bash
dotnet run harness/bench.cs -- run --task T03 --dry-run
```

Both apps should show `INCORRECT` with `baseline 77/77`. Nothing fixed the T03 bug, so its hidden tests still fail.

### 2. Check what the agent can see

This starts one short session that lists every instruction file, MCP server and skill in its context.
Expect the app's own `CLAUDE.md` and `AGENTS.md`, and nothing from your personal setup.

```bash
dotnet run harness/bench.cs -- probe --model claude-opus-5-5
```

### 3. Run one task

T03 is the cheapest task. With Opus 5.5 it cost me about $0.50 for one run in each app.

```bash
dotnet run harness/bench.cs -- run --task T03 --model claude-opus-5-5 --effort high
```

### 4. Run the whole benchmark

This is 5 tasks x 2 apps x 5 runs, so 50 agent sessions. It cost me about $35 at API prices.

```bash
dotnet run harness/bench.cs -- run --task all --runs 5 --model claude-opus-5-5 --effort high --label full
```

Results go to `results/<run id>/`, which is ignored by git. Open `report.md` for the summary. Each run folder also has
the transcript, the diff and the test output.

To build one report from everything in `results/`:

```bash
dotnet run harness/bench.cs -- report
```

> [!WARNING]
> The agent runs unattended in a copy of the app in your temp folder. By default it can edit files and run `dotnet`,
> `git`, `docker` and common shell commands without asking. `--yolo` removes the permission checks completely, so only
> use it in a sandbox.

## The tasks

| Task | What the agent has to do |
| --- | --- |
| T01 | Let members reschedule a booking. |
| T02 | Give premium members a 20% discount. |
| T03 | Fix a bug that blocks back-to-back bookings. Both apps ship with it on purpose. |
| T04 | Add a room utilization report. |
| T05 | Give each room its own opening hours. |

## How a run works

1. The harness copies one app to a fresh temp folder with its own git repo, adds the baseline tests and builds it.
2. It starts Claude Code there with the ticket. Your own settings, plugins, MCP servers and memory are turned off.
3. When the agent stops, the harness saves the diff and does a clean build.
4. It runs the baseline tests and that task's hidden tests. A run is correct only if everything passes.

The order alternates between runs, so neither app always goes first. After each session the harness also removes anything
Claude Code saved under `~/.claude/projects` for that workspace, so runs can't learn from each other.

## Options for `run`

| Option | Default | Meaning |
| --- | --- | --- |
| `--task` | required | `T01`, `T01,T05` or `all`. |
| `--arch` | `ca,vsa` | Run only one app. |
| `--runs` | `1` | Runs per task and app. Results vary a lot, so use 3 or more. |
| `--model` | `sonnet` | Any model Claude Code accepts. Use a full model ID for comparable results. |
| `--effort` | Claude Code's default | Reasoning effort. |
| `--no-agents-md` | off | Remove `AGENTS.md` and `CLAUDE.md`, so the agent has to work out the layout itself. |
| `--parallel` | off | Run both apps at the same time. Faster, but the timings get noisier. |
| `--yolo` | off | Skip all permission checks. |
| `--timeout-min` | `30` | Stop an agent that takes longer than this. |
| `--label` | none | Suffix for the run ID. |
| `--keep-workspaces` | off | Keep the temp workspaces. |
| `--work-dir` | `<temp>/ca-vsa-bench` | Where the workspaces go. Keep it outside this repo. |
| `--dry-run` | off | Do everything except start the agent. |

## Use a different agent

The harness only drives Claude Code, but you can run any agent by hand and grade it with the same tests:

```bash
dotnet run harness/bench.cs -- prepare --arch vsa --task T01 --out ../bench-vsa-t01/workspace
```

Give the agent the prompt in `../bench-vsa-t01/PROMPT-T01.md`, and have it work in the `workspace` folder. Then grade it:

```bash
dotnet run harness/bench.cs -- grade --workspace ../bench-vsa-t01/workspace --task T01
```

To see a grade pass without an agent, prepare a workspace and apply the matching patch from `reference/` in it with `git apply`.

## Run the apps

Start Postgres, then one of the apps. Migrations run on startup.

```bash
docker run --rm -d --name room-bookings -p 5432:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=room-bookings postgres:17
dotnet run --project apps/vsa/src/Web.Api
```

The API listens on `http://localhost:5000`. Try `GET /rooms`.

Each app has its own migrations, so they can't share a database. Before you switch to `apps/ca/src/Web.Api`, stop the app,
run `docker stop room-bookings`, and start Postgres again.

## Run the tests

From the repo root, for the VSA app (swap `vsa` for `ca` to test the other one):

```powershell
# PowerShell
dotnet test acceptance/AcceptanceTests.csproj "-p:AppProject=$PWD/apps/vsa/src/Web.Api/Web.Api.csproj" --filter Category=Baseline
```

```bash
# bash or zsh
dotnet test acceptance/AcceptanceTests.csproj "-p:AppProject=$(pwd)/apps/vsa/src/Web.Api/Web.Api.csproj" --filter Category=Baseline
```

Leave the filter in. Without it you also run the hidden task tests, which fail until the tasks are done.
