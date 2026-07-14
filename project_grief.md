# TraceLab Project Brief

Date: 2026-07-14

## Name

TraceLab

No formal Chinese name for now. Chinese explanation can be: 面向 AI builder 的开源项目/论文复现实践 agent.

## One-line Definition

TraceLab is an agent-building practice project for turning AI papers and open-source repos into structured, verifiable reproduction workflows.

## Core Intent

The goal is not to vibe-code an agent. The goal is to learn agent design by building TraceLab step by step, using DeerFlow 2.0 and similar mature agent projects as architectural references.

Correct relationship:

```text
DeerFlow = reference project / architecture textbook
TraceLab = the user's own practice project
AI = architecture coach, code reviewer, reading guide, pair programmer
```

Incorrect relationship:

```text
AI generates TraceLab in one pass
then TraceLab is used to learn DeerFlow
```

## Target User

The first user is the builder themself:

- AI builder / engineer learner
- Has programming ability
- Wants to systematically learn agent design
- Does not want pure vibe coding
- Wants to personally implement, understand, verify, and review each module

TraceLab is not initially for:

- non-technical general users
- research teams needing benchmark infrastructure
- enterprise multi-user workflow automation

## Product Positioning

TraceLab is a small, focused agent for reproducible learning and implementation workflows around AI papers and open-source projects.

It should behave more like a rigorous coach and lab notebook than an autonomous outsourcing agent.

It should help with:

- source-code reading plans
- architecture mapping
- reproduction checkpoints
- implementation tasks
- controlled experiment execution
- review and critique
- understanding checks
- progress memory

It should not simply answer questions like a knowledge-base chatbot.

## Initial Reference Project

First reference project: bytedance/deer-flow, especially DeerFlow 2.0.

DeerFlow is used to study:

- agent orchestration
- state flow
- planner/coordinator design
- tools and skills
- sub-agent / role separation
- sandbox and file-system usage
- context and memory design

DeerFlow should not be forked as the implementation base for TraceLab.

## First Product Shape

Interaction model:

```text
CLI + Markdown workspace
```

Rationale:

- Keeps focus on agent architecture instead of frontend work
- Fits repo paths, source scanning, commands, tests, and logs
- Produces durable learning artifacts
- Avoids looking like a generic AI web wrapper

Example future CLI shape:

```bash
tracelab init https://github.com/bytedance/deer-flow
tracelab map
tracelab plan --goal "learn agent harness design"
tracelab next
tracelab run "uv run pytest"
tracelab review ./my-implementation
tracelab grill --checkpoint "planner + tool calling"
```

Example workspace shape:

```text
runs/
  deer-flow/
    source/          # upstream reference repo
    learner/         # user's implementation
    workspace/       # plans, checkpoints, notes, reviews
    artifacts/       # command logs, test reports, generated outputs
```

## Development Discipline

Hard rule:

> AI must not generate large modules in one shot. Each module must first have a design explanation, interface sketch, validation method, and understanding question. Only then can AI assist with small scoped patches.

Each implementation step should include:

- learning goal
- design decision
- interface boundary
- small code change
- verification method
- understanding question for the user

This project should be developed as a learning process, not as a generated app.

## Initial Architecture Scope

First version should implement these concepts:

1. Task / Session State
2. Planner
3. Tool Calling
4. Role Agents: Explorer / Coach / Reviewer
5. Checkpoint + Rubric
6. Memory / Progress Log
7. Lightweight Sandbox / Controlled Runner

## Lightweight Sandbox Scope

TraceLab needs controlled execution, but not a heavy sandbox platform in v1.

Required in v1:

- per-project workspace isolation
- current-working-directory boundary checks
- allowlisted command runner
- stdout/stderr/exit-code capture
- command logs saved as artifacts
- manual confirmation for risky commands

Allowed examples:

```bash
python -m pytest
uv run pytest
npm test
python examples/demo.py
rg "pattern"
git status
```

Blocked or confirm-required examples:

```bash
rm -rf
curl | bash
pip install arbitrary-package
docker run --privileged
commands outside the workspace
```

Docker or stronger isolation can be added later.

## Explicit Non-goals for V1

Do not implement these in the first version:

- Web UI
- TUI polish
- Feishu / Slack / Telegram / WeChat integrations
- full MCP server/plugin ecosystem
- multi-user accounts
- gateway service
- full Docker/Kubernetes sandbox provider
- background scheduled tasks
- long-term vector memory
- generic knowledge-base RAG
- parallel sub-agent fanout
- skill marketplace
- production observability stack
- full DeerFlow clone

## Phase 1 Goal

Phase 1 is source reading and architecture extraction, not coding.

Primary question:

> How does DeerFlow's main agent orchestration work, and which parts should or should not migrate into TraceLab?

Phase 1 outputs:

```text
docs/deerflow-reading-map.md
docs/deerflow-agent-flow.md
docs/repro-lab-design-deltas.md
```

Suggested local layout:

```text
work/references/deer-flow/      # upstream source, read-only reference
work/tracelab/                  # user's implementation project
work/notes/                     # reading notes and design drafts
```

## Phase 1 Timebox

Recommended timebox:

```text
Day 1: Clone DeerFlow, locate entry points, directory structure, agent graph/state
Day 2: Read tools, skills, sandbox, filesystem, and role/sub-agent paths
Day 3: Write the three design documents and review decisions
Day 4: Buffer only; do not expand scope
```

Phase 1 success criteria:

- Can explain DeerFlow's main agent state flow in own words
- Can identify the orchestration entry point
- Can identify state definitions
- Can identify tool/skill invocation path
- Can identify sandbox/filesystem path
- Can identify role/sub-agent separation
- Can state which DeerFlow modules TraceLab will adopt, simplify, or reject

## Suggested Next Step

Start source exploration:

1. Clone `bytedance/deer-flow` under `work/references/deer-flow/`
2. Locate top-level backend/source layout
3. Identify orchestration entry points
4. Create `docs/deerflow-reading-map.md`
5. Keep notes evidence-based with file paths and function/class names

