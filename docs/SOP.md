# Skill Development SOP (v1.2)

The standard procedure for building skills for AI agents. Synthesized from the public Agent Skills methodology and open-source practice, plus a distillation loop that grew out of daily use.

## Principle

**A skill is a product, not a prompt snippet** — it starts with a use case, is proven by a baseline check, lives by version governance, and is retired when it stops paying.

In daily practice: **starts with a task record, matures through real use, continues through distillation.**

## The eight stages

```
① use-case definition → ② two-source research → ③ proposal (human sign-off = hard gate) → ④ decomposition
→ ⑤ single-task validation → ⑥ write SKILL.md → ⑦ task record → ⑧ distillation
```

### ① Use-case definition

- Output: **2–3 concrete scenarios** (not "it can help with many things").
- Five questions: what is the pain / who has it / why do existing approaches fall short / what does a good result look like / what are the inputs and outputs.
- Test: does this task repeat, do general agents do it badly, does it need procedural knowledge?
- Shape decision tree (decide the shape before deciding whether to build a skill):

| Condition | Shape |
|---|---|
| Needs an independent tool / API integration | MCP (not a skill) |
| Needs its own context, isolated multi-turn execution | sub-agent (not a skill) |
| Procedural knowledge loaded on demand inside the current context | **skill** |
| One-off task, no reuse value | skip it, just do the task |

### ② Two-source research

- External: official documentation + methodology courses + the open-source skill ecosystem + case breakdowns.
- Internal: your own task records, skill library, failures, distillations — **not external only**.
- Output: a research note — key points + source URLs + what is actionable.

### ③ Proposal (hard gate)

The proposal must contain:

1. goal and scope boundary (what / what not)
2. **trigger design draft**: description three elements (function + trigger keywords + boundary / negative cases)
3. key decisions (freedom level, script vs guide, structure)
4. acceptance criteria (baseline expectation, failure-mode self-check list)
5. **human sign-off before decomposition** (prevents drift)

### ④ Decomposition

- Principles: single responsibility, independently deliverable, independently verifiable.
- Order: foundation (retrieval / proposal) → core (workflow / scripts) → extras (templates / examples).
- Validate risky pieces first (e.g. get the publishing pipeline working before writing content).
- Split complex flows into small composable skills, not one big do-everything skill.

### ⑤ Single-task validation (the critical stage)

- **First iterate on one hard, real task until it works; extract the skill after** — not write it all then test.
- Baseline comparison: same prompt with and without the skill, 3–5 runs each; only enter the library if both quality and efficiency are clearly positive.
- Negative cases: test a prompt that shares keywords but has a different intent — it must not trigger.
- Failure-mode self-check table (seven modes):

| Failure mode | Check question |
|---|---|
| Scope too wide | trying to cover every scenario at once? |
| Vague trigger | does the description say when to use *and when not to*? |
| Over-engineering | steps or parameters that nobody will use? |
| Fragile dependency | is the script dependency explicit? is there a fallback? |
| No fallback | does the main path error out and die? |
| Skipped reality test | was it ever run on a real task before entering the library? |
| Version chaos | is history overwritten instead of kept? |

- Record mistakes and fixes **as they happen** — that is the raw material for distillation.

### ⑥ Writing the SKILL.md

- Structure: YAML frontmatter (name / description required) + body ≤ 500 lines + references/ (one topic per file, one level only) + scripts/ (executable scripts, state whether to run or read) + assets/ (templates).
- Progressive disclosure, three layers: metadata (preloaded) → SKILL.md body (on demand) → attachments (only when needed).
- Freedom: deterministic flows (release / compliance) → low freedom + scripts; creative flows (copy / design) → high freedom + guidelines.
- name: domain-function, kebab-case, matching the directory.
- The skill library is the single source of truth: publish the new version there with version +1 and keep the old one. Do not keep copies in several places.

### ⑦ Task record

- Write a task record for the work, and put it in the queue that feeds distillation.
- **The task record is the input to distillation — never skip it.**

### ⑧ Distillation

- When the queue reaches a threshold (we use 10 records), run a distillation pass.
- Flow: cluster by area and priority → red-team check (counter-view / conflict with existing / over-generalization / actionable) → distillation report → update the affected skill (version +1) → archive the records → round +1.
- Rules: append, don't overwrite; distill only at the threshold; idempotent; update by domain; report failures honestly.

## Trigger design (description three elements)

1. **Function**: what this skill does.
2. **Trigger**: when to use it + a keyword list ("when the user mentions X / Y / Z").
3. **Boundary**: what it is not for (negative cases — prevents false triggers).

## Autonomy design

**Identity skills** (designer / researcher / strategist type roles) default to high autonomy:

- **Allowed (not hard-coded)**: search the newest and the classic cases first; study underlying design and methodology; adjust the approach to the environment or audience; propose alternatives.
- **Boundaries**: stay inside the goal; do not overturn decisions the human has already confirmed; the output must be deliverable (conclusion + reasons); escalate key decision points back to the primary agent.
- **How to write it**: an "Autonomy design" section in the SKILL.md — freedom level, allowed actions, boundaries, when to escalate.

**Process skills** (release / data / compliance flows) stay at low autonomy: fixed scripts, strict order, fallback on failure.

| Freedom level | Applies to | How to write it |
|---|---|---|
| High | identity-type (design / insight / strategy) | principles + method + boundaries; may adapt |
| Medium | hybrid (most workflows) | recommended pattern, variations allowed |
| Low | process-type (release / data / compliance) | points at specific scripts, order is fixed |

## The two-layer library

- **skills/**: the SKILL bodies + references + scripts.
- **cases/**: how skills were combined for a task.

Case-library rules:

1. Before a task, check the cases: has this kind of task been done? how were the skills combined? → reference only.
2. A new combination that did a new task → write a new case.
3. Improving the same kind of task → replace the old case, not the skill.
4. Case format: task type / trigger / skill combination / dispatch flow / key points / output / reference value / version history.

## Version governance

- SemVer: v1.0.0 stable, v1.1.0 feature, v1.1.1 fix, v2.0.0 breaking.
- No overwriting: save the new version, keep the old one.
- Changelog for every change (version + date + change).
- Retirement: several distillation rounds with no update and no use → evaluate merging or retiring.

## Filing it into your workflow

| Mechanism | Point of contact |
|---|---|
| Task records | stage ⑦ output queues for distillation |
| Skill library is authoritative | stage ⑥ publishes there, with version +1 |
| Review before edits | skill changes go through review, not big unlogged rewrites |
| Index / anchor | update references to a skill when it or its version changes |
| Fixed vs live | the library is the fixed layer; the day-to-day todo list is the live layer |

## Changelog

- v1.1 (2026-08-13): added the autonomy-design principle (identity vs process skills); added the two-layer library and the case-library mechanism.
- v1.2 (2026-10-13): header and version correction; text unchanged.

---

Text version 1.2. The Chinese original in `docs/SOP.zh-CN.md` is the reference text.
