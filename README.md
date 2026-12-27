# AI Harness Engineering with Claude Code

**English** · [繁體中文](README.zh-TW.md)

**The model makes the judgment calls. The harness keeps them controlled, traceable, and repeatable.**

A harness is the engineering around an AI model: how its loop runs, what it remembers, which tools it gets, and how it recovers from a crash. This repo is my study record of harness engineering, taken apart through four systems in four different settings.

> The code and exercises come from the Udacity course *Claude AI Engineer: Harness Engineering* (`cd15315`). The `solution/` folders are the course's reference solutions, not my own work. My part is running them, verifying them, and writing up the key ideas.

**Jump to:** [Four systems](#four-systems-at-a-glance) · [Shared principles](#five-principles-behind-all-four) · [Save tokens](#eight-ways-to-save-tokens) · [Run it](#run-it-yourself) · [Test results](#test-results) · [License](#license)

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

## Eight ways to save tokens

Every token sent or generated costs money and time. These methods save at different points of a request, so they can be combined.

The last column shows what this repo's code really does. ✅ used, 🟡 partly used, ➖ not used here, included as a concept.

| Method | How it saves | Watch out for | In this repo |
|---|---|---|---|
| [Deterministic logic](#deterministic-logic) | Skips the model when code can do the job | Don't hard-code real judgment calls | ✅ Systems 2, 4 |
| [Semantic caching](#semantic-caching) | Reuses the answer to a similar earlier question | Similar is not identical, so answers can be wrong or stale | ➖ |
| [Prompt caching](#prompt-caching) | Rereads an unchanged prefix at a lower price | One change near the top invalidates everything after it | ➖ |
| [RAG](#rag) | Sends only the relevant passages, not every document | A bad search means a bad answer | ➖ |
| [Context compression](#context-compression) | Shortens history but keeps the facts | A summary can drop details | ✅ System 2 |
| [Sliding window](#sliding-window) | Keeps only the most recent items | Early but important facts fall out | 🟡 System 4 |
| [Model routing](#model-routing) | Sends simple tasks to a cheaper model | A cheap model that needs retries isn't cheap | 🟡 Model set per system |
| [Output token control](#output-token-control) | Limits how long the answer gets | A hard cap can cut an answer off mid-sentence | ✅ System 2 |

This is where they fit in a single request:

```mermaid
flowchart TD
    Q[Request] --> D{Can plain code<br/>solve it?}
    D -->|yes| A[Answer]
    D -->|no| S{Similar question<br/>answered before?}
    S -->|yes| A
    S -->|no| P[Build a small prompt:<br/>cached prefix, relevant documents,<br/>compressed history]
    P --> M[Pick the right model]
    M --> O[Generate a short answer]
    O --> A
```

### Deterministic logic

If a rule always gives the right result, write it in code. Filtering, sorting, arithmetic, field selection, and format checks need no tokens at all.

**In this repo:** [`pruner.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/pruner.py) cuts an order from 57 fields to 5, and [`warm.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/warm.py) uses SQL to select only the new defects.

### Semantic caching

Store each question with its answer. When a new question means nearly the same thing, return the stored answer without calling the model. "How do I get a refund?" and "Can I have my money back?" could share one answer.

It suits public FAQs. Avoid it for account-specific answers, and set a similarity threshold and an expiry time.

### Prompt caching

Put the content that never changes first, and the content that changes every time last. Claude reads the prompt in this order:

| Order | Content | Changes? |
|:-:|---|---|
| 1 | Tool definitions | Rarely |
| 2 | System prompt: agent instructions, policy, project format | Rarely |
| 3 | Conversation and the new question | Every request |

Mark the end of the stable part with `cache_control`. With the default 5-minute cache, writing costs 1.25 times the normal input price, and reading costs 0.1 times or less. Prompts below a model's minimum length are not cached. See the [prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).

Unlike semantic caching, the model still runs and writes a new answer. Only the repeated input gets cheaper.

### RAG

Retrieval-augmented generation looks up the relevant text first, then asks the model.

```mermaid
flowchart LR
    subgraph Prepare once
        F[Documents] --> C[Split into passages] --> E[Embedding] --> V[(Vector database)]
    end
    subgraph Every question
        Q[Question] --> QE[Embedding] --> R[Search for<br/>related passages]
        R --> T[Send question and<br/>related passages] --> L[Claude API]
    end
    V --> R
```

An embedding turns text into numbers that represent its meaning, so the search can match ideas and not just identical words. Anthropic doesn't offer its own embedding model, so you need [another provider](https://platform.claude.com/docs/en/build-with-claude/embeddings).

**In this repo:** system 4 follows the same idea of fetching only what is needed, but with a SQL time filter, not embeddings.

### Context compression

Treat each part of a long conversation according to how much it still matters:

| Part | Treatment | Code |
|---|---|---|
| Case facts | Key IDs, amounts, and statuses in a fixed block | [`case_facts.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/case_facts.py) |
| Resolved summaries | Finished issues become short summaries | [`compressor.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/compressor.py) |
| Active conversation | Kept word for word | [`compressor.py`](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/compressor.py) |

[System 2](#2-long-retail-support-chats) shows the full approach and the course's sample-run numbers.

### Sliding window

Keep the latest N items and drop the older ones. It is simple and needs no AI call, but it judges by age, not importance. Pair it with a case facts block so key details survive.

**In this repo:** [`state.py`](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/state.py) keeps only the 20 most recent defect IDs. System 2 chooses what to compress by whether an issue is resolved, not by its age.

### Model routing

Match the model to the difficulty of the task:

| Task | Model tier |
|---|---|
| Classification, extraction, short summaries | Haiku |
| Everyday coding and analysis | Sonnet |
| Hard, multi-step reasoning | Opus |

Test on your own tasks, and compare the cost per finished task, not per request.

**In this repo:** systems [1](Build%20a%20Claims%20Intake%20Agent%20with%20a%20stop_reason-Driven%20Loop/exercises/03-dynamic-decomposition/solution/claims_intake/client.py) and [2](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/client.py) default to Haiku, and [4](Build%20a%20Multi-Shift%20Quality%20Monitoring%20System%20with%20Claude%20Orchestration/04-fork-scratchpad/solution/shift_monitor/client.py) defaults to Sonnet. No system switches models from one request to the next.

### Output token control

Output tokens cost more than input tokens, so tell the model what a good answer looks like:

- **Length:** "Answer in at most 3 bullets."
- **Format:** "Return only the JSON."
- **Leave out:** "No introduction, no closing summary."

Treat `max_tokens` as a safety limit. The model doesn't plan around it, so the answer is simply cut off there.

**In this repo:** the [compression prompt](Engineer%20a%20Long-Conversation%20Context%20Strategy%20for%20a%20Retail%20Support%20Copilot/04-assemble-and-locate/solution/retail_context/prompts/compression_prompt.md) asks for 3 to 6 bullets, 500 tokens at most, and nothing outside the template.

> **Combine with care:** prompt caching needs the start of the prompt to stay the same, while compression and sliding windows rewrite the history. Keep stable content ahead of the history, and compress occasionally, not on every turn.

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
