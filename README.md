# AI Harness Engineering with Claude Code

**English** · [繁體中文](README.zh-TW.md)

**The model makes the judgment calls. The harness keeps them controlled, traceable, and repeatable.**

A harness is the engineering around an AI model: how its loop runs, what it remembers, which tools it gets, and how it recovers from a crash. This repo is my study record of harness engineering, taken apart through four systems in four different settings.

> The code and exercises come from the Udacity course *Claude AI Engineer: Harness Engineering* (`cd15315`). The `solution/` folders are the course's reference solutions, not my own work. My part is running them, verifying them, and writing up the key ideas.

**Jump to:** [Four systems](#four-systems-at-a-glance) · [Shared principles](#five-principles-behind-all-four) · [Run it](#run-it-yourself) · [Test results](#test-results) · [License](#license)

## Four systems at a glance

They are best read in order: how one agent runs, how it remembers, how a team shares it, and how it keeps working over time.

| | System | Problem | Core approach |
|:-:|---|---|---|
| 1 | [Claims intake agent](#1-claims-intake-agent) | When should an agent continue, and when should it stop? | A loop driven by `stop_reason` |
| 2 | [Long retail support chats](#2-long-retail-support-chats) | What if key facts get buried in a long conversation? | Prune, extract, compress, position |
| 3 | [Claude Code for a team](#3-claude-code-for-a-team) | How does everyone's Claude follow the same rules? | Layered rules, shared commands, isolated skills |
| 4 | [Multi-shift quality monitoring](#4-multi-shift-quality-monitoring) | How does a job that runs every 8 hours pick up where it left off without growing forever? | Tiered storage, crash recovery, forked investigations |

---

## 1. Claims intake agent

Reads an insurance claim, looks up the policy, records the facts, and judges the claim type and severity. It then routes the claim to the right adjuster or hands it to a person.

```mermaid
flowchart LR
    A[Send messages to Claude] --> B{stop_reason?}
    B -->|tool_use| C[Run tools, return results]
    C --> A
    B -->|end_turn| D[Done]
    B -->|anything else| E[Raise an error]
```

**Key concepts**

| Concept | In plain words | Code |
|---|---|---|
| Agentic loop | The model decides the next step. The code reads only `stop_reason` and never searches the text for words like "done". | [`loop.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/loop.py) |
| Tools define the action space | The model gets 7 tools, so those are the only 7 actions it can take. | [`tools.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/tools.py) |
| Readable tool errors | Errors come back as structured data that says whether a retry makes sense, so the model can adjust. | [`tools.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/tools.py) |
| Dynamic decomposition | For "my basement is flooded", the agent asks where the water came from before classifying. There is no fixed pipeline. | [`system_prompt.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/system_prompt.py) |
| Budget as a safety net | Token and time limits raise an error when exceeded, instead of a hard-coded "stop after 10 turns". | [`budget.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/budget.py) |
| Anti-pattern audit | Tests analyze the source code to catch decision logic creeping back into Python. | [`test_antipatterns.py`](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/tests/test_antipatterns.py) |

**Exercises:** [1 Loop](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/01-loop/) → [2 Tools and audit](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/02-tools-and-audit/) → [3 Dynamic decomposition](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/)

---

## 2. Long retail support chats

A 48-turn support conversation covers three issues: a refund (resolved), a subscription cancellation (resolved), and a payment method update (in progress). The goal is to shorten the context without losing the facts that matter.

Models pay more attention to the start and end of a long input than to the middle ("lost in the middle"), so position is a deliberate choice:

| Position | Content | Treatment |
|:-:|---|---|
| Top | Case facts | 12 key fields in a fixed format |
| Middle | Resolved issues | Summarized, with a target of 500 tokens or fewer each |
| Bottom | Active issue | Kept word for word |

**Key concepts**

| Concept | In plain words | Code |
|---|---|---|
| Tool output pruning | An order lookup returns 57 fields. Only the 5 needed for a refund decision are kept, with no AI call. | [`pruner.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/pruner.py) |
| Case facts block | IDs, amounts, and statuses are stored separately, so compressing the conversation can't drop them. | [`case_facts.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/case_facts.py) |
| No silent gaps | A missing field raises an error, so later steps never quote a value the model made up. | [`case_facts.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/case_facts.py) |
| Tiered compression | Resolved issues can be summarized. The active one is left untouched. | [`compressor.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/compressor.py) |
| Proof by control group | Remove the case facts, ask the same questions, and see whether the answers get worse. | [`evaluate.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/evaluate.py) |

In the course's sample run, the context shrank from 47,144 to 20,350 tokens (56.83% less) and all six evaluation questions passed. With the case facts removed, one of the two control questions failed. These are the course's numbers, not results from my own run.

**Exercises:** [1 Prune](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/01-prune-tool-output/) → [2 Extract facts](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/02-case-facts-block/) → [3 Compress](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/03-compress-with-budget/) → [4 Assemble](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/)

---

## 3. Claude Code for a team

Configures Claude Code for an e-commerce monorepo with React, Node.js, and PostgreSQL, so the conventions live in the repo and not on one person's laptop.

| Kind of rule | Where it lives | When it loads |
|---|---|---|
| Applies to everyone | [`CLAUDE.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/CLAUDE.md) and `.claude/standards/` | Every session |
| Applies to certain files | [`.claude/rules/`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/rules/) | When a matching file is edited |
| A set procedure, used on demand | [`/review`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/commands/review.md), [`/deploy-check`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/skills/deploy-check/SKILL.md) | When invoked |
| Personal preference | `~/.claude/` | On your machine only, never in version control |

**Key concepts**

| Concept | In plain words | Config |
|---|---|---|
| Modular `CLAUDE.md` | The main file stays short and uses `@` to import the standards for each area. | [`CLAUDE.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/CLAUDE.md) |
| Path-scoped rules | Glob patterns set the scope, so test files anywhere in the repo follow the same rules. | [`rules/tests.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/rules/tests.md) |
| Least privilege | Review and deploy checks are given read-only tools. | [`review.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/commands/review.md) |
| `context: fork` | The check runs in a sub-agent, and the main conversation receives only the verdict. | [`SKILL.md`](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/.claude/skills/deploy-check/SKILL.md) |
| Choosing a work mode | Plan when the approach is debatable, edit directly when one sentence covers the change, and use Explore for wide searches. | [Decision guide](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/solution/docs/plan-mode-vs-direct-execution.md) |

**Exercises:** [1 Modular config](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/01-compose-modular-claude-code-configuration/) → [2 Review command](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/02-author-project-scoped-review-command/) → [3 Deploy check](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/03-author-forked-deploy-check-skill/) → [4 Decision guide](Configure%20Claude%20Code%20for%20a%20Multi-Surface%20Monorepo%20Team/04-plan-mode-and-explore-decision-doc/)

---

## 4. Multi-shift quality monitoring

A factory runs 8-hour shifts, and Claude analyzes the new defects once per shift. Every run is a fresh session, so files and a database carry the state over to the next shift.

```mermaid
flowchart LR
    W[(Warm: SQLite<br/>all defects)] -->|new ones only| P[Build prompt]
    H[Hot: hot_state.json<br/>5 KB max] --> P
    P --> C[Call Claude once]
    C -->|update state| H
    C -->|append entry| S[Scratchpad]
    W -.->|monthly rollup| M[Cold: Markdown report]
```

**Key concepts**

| Concept | In plain words | Code |
|---|---|---|
| Tiered storage | Hot is read on every run, warm is queried when needed, and cold holds historical summaries. | [`state.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/state.py) · [`warm.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/warm.py) · [`cold.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/cold.py) |
| Push work down | SQL does the filtering, so no tokens are spent asking the model to do it. | [`pipeline.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/pipeline.py) |
| Atomic writes | State is written to a temporary file and then swapped in, so a crash can't leave it half-written. | [`state.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/state.py) |
| Crash recovery | Each step is logged. A run resumes within 30 minutes of its last step and starts fresh after that. | [`manifest.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/manifest.py) · [`recovery.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/recovery.py) |
| Forked investigations | Each hypothesis gets its own copy of the state, and the findings are merged afterwards. | [`fork.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/fork.py) |

> Cold reports, crash recovery, and forking are standalone modules verified by tests. The `run-shift` command does not trigger them.

**Exercises:** [1 Tiered storage](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/01-tiered-state/) → [2 Pipeline](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/02-invocation-pipeline/) → [3 Crash recovery](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/03-crash-recovery/) → [4 Forking](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/)

---

## Five principles behind all four

The settings differ, but the same ideas keep coming back. If you remember one section, make it this one.

| Principle | System 1 | System 2 | System 3 | System 4 |
|---|---|---|---|---|
| **Judgment to the model, rules to the code** | Model picks tools, code runs the loop | Fields pruned without AI | Permissions set in config | SQL does the filtering |
| **Context is a limited resource** | Token budget | Compression and position | Rules load on demand | Hot state capped at 5 KB |
| **Fail loudly** | Unknown `stop_reason` raises | Missing field raises | Validator checks the config | Oversized state is rejected |
| **Leave a trail** | Trace for every turn | `budget.json` and evaluation logs | Fixed-format check report | Manifest and scratchpad |
| **Isolate the noise** | One session per claim | Resolved issues become summaries | `context: fork` | One fork per hypothesis |

## Run it yourself

You need Python 3.10 or later. All tests run offline, with no API key and no cost.

The systems pin different dependency versions, so give each one its own virtual environment. From the repo root, pick a system:

```bash
# System 1
cd "Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution"
```

```bash
# System 2
cd "Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution"
```

```bash
# System 3
cd "Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution"
```

```bash
# System 4
cd "Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution"
```

Then install and test:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest tests/ -v
```

<details>
<summary><strong>Run the full systems</strong> (1 and 2 call the paid API)</summary>

<br>

| System | Command | API key needed |
|:-:|---|:-:|
| 1 | `python -m claims_intake.run --all` | Yes |
| 2 | `python -m retail_context.run --all` | Yes |
| 3 | `python -m ecommerce_team_config .` | No |
| 4 | See below, uses a recorded response | No |

For systems 1 and 2, set the `ANTHROPIC_API_KEY` environment variable first. Don't write the key into a file.

For system 4, load the sample data and then run a shift:

```bash
python -c "import json; from pathlib import Path; from shift_monitor.warm import WarmStore; w = WarmStore(Path('data/warm.sqlite')); w.initialize(); w.insert_many(json.load(open('fixtures/defects.json')))"
```

```bash
python -m shift_monitor run-shift --shift C --since 2026-04-01T00:00:00Z --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json
```

</details>

<details>
<summary><strong>Do the exercises</strong></summary>

<br>

- `starter/` is the starting point, with `TODO` markers. `solution/` is the reference answer for that step.
- Run the test command named in each exercise README. In systems 1 to 3 the tests build up across exercises, so if you run the full suite early, failures from later steps are expected.
- System 4 keeps its instructions in `starter/README.md`, not at the top of the exercise folder.

</details>

## Test results

Final `solution/` of each system, run on macOS with Python 3.14.4:

| System | Tests | Other evidence |
|:-:|---|---|
| 1 | [30 passed](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system1/pytest.log) | No live API run included yet |
| 2 | [28 passed, 2 skipped](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system2/pytest.log) | The 2 skipped tests need output from a live API run |
| 3 | [35 passed](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system3/pytest.log) | [Config validator reports `OK`](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system3/validator.log) |
| 4 | [33 passed](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system4/pytest.log) | [17 of 40 defects selected, 965-byte state file](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/submission/system4/run-shift.log) (recorded response) |

The final project's requirements are in the [capstone brief](Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/README.md).

## License

Course materials © Udacity, Inc., licensed under [CC BY-NC-ND 4.0](LICENSE.md) (attribution, non-commercial, no derivatives) except where noted. The original course overview is kept in [COURSE_README.md](COURSE_README.md).
