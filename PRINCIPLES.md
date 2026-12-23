# The Seven Engine Principles

Operating principles for building AI agents and agent projects. Project-independent: nothing here refers to any one client or codebase.

**Rule that governs all seven:** a principle counts as holding only when a deterministic check passes. Report the failing check IDs instead of claiming success. Every claim names the command, exit status or file behind it.

## 1. Progressive Disclosure (Context Economy)
Always-on steering carries only the minimum. Detailed workflows live in `SKILL.md` bodies loaded on demand, and deeper material sits one level deep in `references/`. Pass compact artifacts between stages, never raw transcripts. Split long skills instead of stuffing them.

*Check:* the always-on file stays short; each agent loads only the files it needs.

## 2. Artifact-Gated State Machines
State lives on disk (`STATE.md` plus artifacts), not in chat history. A stage is done only when its canonical artifact and every detail file exist. Disk wins on conflict. Resume at the recorded point and never re-run a finished artifact.

*Check:* a gate command that fails when the artifact is missing or malformed.

## 3. Separation of Concerns and Least Privilege
Planning, research, generation and critique are separate roles; no agent grades its own homework. Use ordered permissions: deny `edit "*"`, `shell "*"` and `subagent "*"` first, then allow only the folders and commands that agent owns. Prove the boundary with a probe, never by inspection.

*Check:* a probe that attempts an out-of-scope write and must be refused.

## 4. Heterogeneous Model Routing
Match model capability and cost to task type: free or cheap models for atomic research, parsing, simulation and checks; paid models for synthesis and writing. Routing lives in agent frontmatter or `opencode.json`, never in habit. Only a capability failure justifies escalation; record rate-limit fallbacks.

*Check:* every agent declares its model class; escalations and fallbacks are logged.

## 5. Adaptive Granularity (Right-Sized Decomposition)
Split a task only when the pieces are independently checkable. Each atom answers one question, writes one file and has a check that can fail. Use 2 to 5 atoms at most. Trial coarse against fine blind on the same inputs, score it, and ban a hurtful split with its named failure.

*Check:* each atom has a failing-capable check; splits are justified by a trial.

## 6. Closed-Loop Reflexion and Skill Evolution
Turn post-run verdicts and measured deltas into durable memory and owning skills. Everything is append-only: never rewrite rules; add `Learned Patterns` beside them. A pattern needs n>=2-3 runs or explicit human confirmation. Conflicts go to a human.

*Check:* memory files only grow; each pattern records its evidence count.

## 7. Empirical Evaluation and A/B Telemetry
Deterministic gates first, frozen suites and blind judges next, outcomes last. Record every verdict as JSONL with a schema and a cost cap. No change is called an improvement until a trial shows it; no claim without the file behind it.

*Check:* verdict log exists with a schema; improvement claims cite a trial.

---

## Building an agent by these principles
- `description` states what the agent does and when to pick it (discovery metadata only).
- `mode` is explicit: `subagent` for delegable workers, `primary` only for human-facing entry points.
- Permissions start with deny `edit "*"`, `shell "*"`, `subagent "*"`, then allow only owned folders and commands.
- `model`, if set, is chosen by role cost class, not defaulted to flagship.
- The body names the single artifact it writes and the check that can fail.
- It reads only the files it needs and never grades its own output.

## Sources these principles align with
| Source | Key idea | Principles |
|---|---|---|
| [Anthropic Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Three-level progressive disclosure; evaluation-driven skill authoring | 1, 6, 7 |
| [Agent Skills open standard](https://agentskills.io/specification) | Portable skill folder format | 1, 6 |
| [AGENTS.md](https://agents.md/) | Lean "README for agents" | 1, 2 |
| [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Chain, route, parallelize, orchestrator-workers, evaluator-optimizer; start simple | 3, 4, 7 |
| [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Context rot, just-in-time retrieval, sub-agent isolation | 1, 2 |
| [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | Artifacts on filesystem, checkpoint/resume, LLM-as-judge plus human review | 2, 3, 5, 7 |
| [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Tool interface design; evaluate tool changes | 1, 4, 7 |
| [12-factor agents](https://github.com/humanlayer/12-factor-agents) | Own prompts and control flow; unified state; small focused agents | 2, 3, 6, 7 |
| [Reflexion (2023)](https://arxiv.org/abs/2303.11366) | Verbal reflection in episodic memory improves later trials | 6 |
| [Mixture-of-Agents (2024)](https://arxiv.org/abs/2406.04692) | Layered agents using peers' outputs | 4 |
| [RouteLLM (2024)](https://arxiv.org/abs/2406.18665) | Learned routing between strong and weak models | 4 |
| [ADaPT (2024)](https://arxiv.org/abs/2311.05772) | As-needed recursive decomposition | 5 |

Sources were read on 2026-12-16 from their project homes; anything not fetched was not verified.
