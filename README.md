# Luna Max Orchestrator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An opinionated Codex skill for coordinating **GPT-5.6 Sol** as the main
orchestrator and **GPT-5.6 Luna with Max reasoning** as isolated workers in
separate top-level chats.

Instead of launching Luna through native subagent tools, this pattern keeps Sol
as the single decision-maker and gives every Luna worker a fresh chat, a bounded
scope, exclusive file ownership, and explicit verification criteria.

> [!IMPORTANT]
> “Luna Max” means `gpt-5.6-luna` with reasoning effort set to `max`; it is
> not a separate model name. This is a community-authored workflow, not an
> official OpenAI recommendation. It requires a Codex host that can
> programmatically create and manage top-level chats. Those controls are
> host-specific and may not be available in every Codex surface. Installing the
> skill does not add those controls by itself.

## The problem this pattern addresses

For some workflows, delegating implementation through nested or native
subagents can make ownership and orchestration harder to inspect. Common failure
modes include:

- Too much intermediate context in the main conversation
- Workers expanding beyond the intended scope
- Concurrent edits to the same files
- Verification evidence that is difficult to trace to one task
- Token usage that is harder to attribute and control

Native subagents are a supported Codex feature and can be the right tool. This
repository documents a stricter alternative for teams that prefer visible,
top-level worker chats and explicit isolation.

## The Sol + Luna pattern

```mermaid
flowchart TD
    U[User task] --> S[Sol: plan and decompose]
    S --> L1[Frontend | bounded task]
    S --> L2[Backend | bounded task]
    S --> L3[Tests | bounded task]
    L1 --> V[Sol: verify and integrate]
    L2 --> V
    L3 --> V
    V --> R[Final result]
```

Sol owns architecture, decomposition, ambiguity resolution, monitoring,
verification, integration, and final acceptance. Each Luna Max worker owns only
the files and success criteria listed in its handoff.

The result is designed to provide:

- Clean context isolation for each worker
- Strict task and file boundaries
- Parallel execution for genuinely independent work
- A readable project/topic chat structure
- Evidence-based acceptance of every result
- Model-tier cost control by reserving Sol for orchestration and using Luna for
  clear, repeatable execution

Luna is the lowest-cost model in the GPT-5.6 family, but Max reasoning uses more
time and tokens than lower efforts. This pattern does not guarantee lower total
cost: benchmark end-to-end usage for your workload.

## What the skill enforces

1. No native subagents for Luna
2. One fresh top-level chat per worker task
3. Strictly bounded work and exclusive file ownership
4. Parallel execution only when files and dependencies do not overlap
5. A task ID plus seven mandatory handoff sections
6. `PASS` or `BLOCKED` structured worker responses
7. Verification by Sol before integration

Every worker chat follows this naming convention:

```text
[TOPIC] | [short description]
```

Examples include `Frontend | Fix form validation`, `Backend | Add rate
limiting`, and `Auth | Implement refresh token flow`.

## Prerequisites

- The main chat explicitly set to `gpt-5.6-sol`
- Access to `gpt-5.6-luna`
- Max reasoning enabled for Luna
- A custom host integration that exposes agent-callable controls for creating,
  listing, reading, and messaging top-level chats

The official Codex App Server primitives for such an integration include
`thread/start`, `turn/start`, `thread/list`, `thread/read`, and `turn/steer`.
Some custom hosts may expose wrappers with different names. Ordinary skill
installation does not make App Server RPCs callable by the agent.

If the last capability is missing, the skill stops with `BLOCKED` instead of
falling back to a native subagent.

## Install

### With Skill Creator

1. Invoke `$skill-creator` in Codex or `@skill-creator` in ChatGPT Work.
2. Create a skill named `luna-max-orchestrator`.
3. Paste the contents of
   [`luna-max-orchestrator/SKILL.md`](luna-max-orchestrator/SKILL.md).
4. Save the skill.

This installs the functional `SKILL.md` only. Clone the repository when you also
want the optional `agents/openai.yaml` UI metadata.

### From this repository

Clone the repository, then copy or symlink the skill folder into your user skill
directory:

```bash
git clone https://github.com/romolett0/luna-max-orchestrator.git
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)/luna-max-orchestrator/luna-max-orchestrator" \
  "$HOME/.agents/skills/luna-max-orchestrator"
```

Codex normally detects skill changes automatically. Restart it if the skill does
not appear.

## Use

Invoke the skill explicitly:

```text
Use $luna-max-orchestrator to implement this feature with isolated Luna Max workers.
```

Natural-language triggers also include:

- “Use Luna Max as workers.”
- “Orchestrate this with Sol + Luna.”
- “Spawn Luna Max on these tasks.”

The orchestrator first checks that top-level chat controls are available. It
then decomposes the task, launches independent workers in parallel, monitors
them, and verifies every result before integration.

## Handoff contract

Each worker receives:

1. Role and behavioral boundaries
2. Exact objective and expected final state
3. Exhaustive in-scope files, commands, and tools
4. Explicit out-of-scope items
5. Verification criteria and mandatory evidence
6. Stop conditions and escalation rules
7. Project, topic, parent, and relationship context

Workers must return a task ID, `PASS` or `BLOCKED`, changed files, a verification
summary, raw command or diff evidence, and a failure class when blocked. The
complete template lives in the [`SKILL.md`](luna-max-orchestrator/SKILL.md).

## Verification philosophy

A worker's `PASS` is a claim, not acceptance. Sol should inspect the diff,
validate scope, re-run relevant checks when possible, and confirm that the
evidence matches the handoff criteria before integrating the work.

## Official references

- [Build skills](https://developers.openai.com/codex/skills)
- [Codex models](https://developers.openai.com/codex/models)
- [Projects and chats](https://learn.chatgpt.com/docs/projects)
- [Codex App Server](https://learn.chatgpt.com/docs/app-server)
- [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## License

[MIT](LICENSE) © 2026 [romolett0](https://github.com/romolett0)
