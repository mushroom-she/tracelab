# TraceLab Handoff

Date: 2026-07-14

## Current Status

The planning/grill phase has produced a clear project direction but no implementation yet.

Project name:

```text
TraceLab
```

Current phase:

```text
Pre-implementation. Ready to begin DeerFlow source exploration.
```

The user may continue on another computer or another ChatGPT Codex environment.

## High-level Context

The user wants to learn agent design by building a real, useful agent project.

They initially considered using `bytedance/deer-flow` as the example project, but clarified an important point:

TraceLab should not be generated first and then used to learn DeerFlow. Instead, DeerFlow should be studied as a reference while the user personally designs and implements TraceLab.

The agent assistant's role should be:

- explain source code
- locate architecture entry points
- ask hard design questions
- propose small implementation steps
- review code
- suggest tests
- prevent scope creep

The assistant should not:

- one-shot generate large modules
- turn the work into generic vibe coding
- push the project toward a big "super agent" platform

## Locked Decisions

1. Product name: `TraceLab`
2. No formal Chinese name
3. First user: the builder themself, an AI builder / engineer learner
4. Reference project: DeerFlow 2.0
5. Product shape: CLI + Markdown workspace
6. First version focus: coach-first, execution-second
7. Implementation base: do not fork DeerFlow
8. Architecture approach: write a small single-process harness first
9. Framework approach: LangGraph optional later, not mandatory in v1
10. Sandbox approach: lightweight controlled runner in v1
11. Development rule: no AI one-shot large modules

## TraceLab Scope

TraceLab is for turning AI papers and open-source repos into structured, verifiable reproduction workflows.

It should support:

- mapping a repo or paper into learning/reproduction checkpoints
- guiding the user through source reading
- defining implementation tasks
- running controlled checks
- reviewing user implementation
- asking understanding questions
- recording progress and gaps

It should not become:

- a general-purpose super agent
- a generic knowledge-base chatbot
- a full DeerFlow clone
- a multi-user web platform
- a workflow automation clone of WorkBuddy / Dify / Coze-style platforms

## First Version Concepts

The agreed v1 concept list:

1. Task / Session State
2. Planner
3. Tool Calling
4. Role Agents: Explorer / Coach / Reviewer
5. Checkpoint + Rubric
6. Memory / Progress Log
7. Lightweight Sandbox / Controlled Runner

## DeerFlow Comparison

TraceLab should study DeerFlow, but heavily cut scope.

Study from DeerFlow:

- agent orchestration
- state flow
- planner/coordinator design
- tools and skills
- role/sub-agent boundaries
- sandbox/filesystem mechanisms
- memory/context patterns

Do not build in v1:

- Web UI
- IM channels
- Gateway
- MCP/plugin ecosystem
- full Docker/K8s sandbox
- scheduled tasks
- multi-user service
- long-term vector memory
- production observability
- generic skill marketplace

## Phase 1 Plan

Phase 1 is reading and design extraction, not coding.

Timebox:

```text
3 days + 1 buffer day
```

Outputs:

```text
docs/deerflow-reading-map.md
docs/deerflow-agent-flow.md
docs/repro-lab-design-deltas.md
```

Suggested local folders:

```text
work/references/deer-flow/      # cloned upstream DeerFlow source
work/tracelab/                  # future TraceLab implementation
work/notes/                     # reading notes and design drafts
```

## Phase 1 Day-by-day

Day 1:

- Clone DeerFlow
- Inspect top-level repo structure
- Locate backend / runtime source roots
- Find agent orchestration entry points
- Find state definitions
- Start `docs/deerflow-reading-map.md`

Day 2:

- Trace tool/skill invocation
- Trace sandbox/filesystem execution path
- Trace role/sub-agent separation
- Note prompts, graph nodes, and tool registry boundaries

Day 3:

- Write `docs/deerflow-agent-flow.md`
- Write `docs/repro-lab-design-deltas.md`
- Decide TraceLab's first implementation module

Day 4:

- Buffer only
- Do not expand reading scope
- Resolve unclear evidence gaps from Days 1-3

## Source Exploration Instructions for Next Codex Session

Start with commands like:

```bash
mkdir -p work/references work/notes docs
git clone --depth 1 https://github.com/bytedance/deer-flow work/references/deer-flow
cd work/references/deer-flow
rg -n "StateGraph|LangGraph|create_react_agent|graph|checkpoint|sandbox|tool|skill|subagent|agent" .
find . -maxdepth 3 -type f | sort
```

If network is unavailable, use web browsing or ask the user to provide the repo checkout.

When reading, prefer evidence-based notes:

```text
File:
Symbol:
What it does:
Why it matters to TraceLab:
Adopt / simplify / reject:
Open question:
```

## Assistant Behavior Rules

Continue using a grill-style approach:

- Ask one major decision question at a time
- Provide a recommended answer
- If the answer can be found in code, inspect code instead of asking
- Surface assumptions explicitly
- Keep changes surgical
- Avoid speculative modules

For implementation later:

- First ask for or draft the interface
- Then write the smallest useful test or verification
- Then implement a small patch
- Then review what the user should understand

Do not generate a full app scaffold unless the user explicitly asks and the module boundaries are already agreed.

## Next Recommended Question

After cloning DeerFlow and locating the repo structure, ask:

> Which file is the best evidence for DeerFlow's main agent orchestration entry point, and what is the minimal equivalent TraceLab should implement?

Recommended answer will depend on source inspection.

