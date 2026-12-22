# Skill Development SOP

A working standard operating procedure for building skills for AI agents — from a use case to a versioned, testable skill. Eight stages, the gates that stop a bad skill from shipping, and the seven failure modes the check list exists for.

This is the SOP behind [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) (10 role skills). Use it as is, or fork it.

## What is here

| File | Content |
|---|---|
| [docs/SOP.md](docs/SOP.md) | the full SOP (English) |
| [docs/SOP.zh-CN.md](docs/SOP.zh-CN.md) | 中文原版（reference text） |
| [LICENSE](LICENSE) | MITNC-1.0 |

## In one line

**A skill is a product, not a prompt snippet.** It starts with a use case, earns its place by passing a baseline check, and lives by version governance.

## The eight stages

```
① use-case definition → ② two-source research → ③ proposal (human sign-off gate)
→ ④ decomposition → ⑤ single-task validation → ⑥ write SKILL.md
→ ⑦ task record → ⑧ distillation
```

## The gates that matter most

| Gate | Question it asks |
|---|---|
| Shape | Is this really a skill — or an MCP, a sub-agent, or a one-off task? |
| Sign-off | Does the proposal have a scope boundary, a trigger design, acceptance criteria? |
| Single-task validation | Has it worked on one hard, real task — *before* it was written up? |
| Negative test | Does a prompt with shared keywords but a different intent fail to trigger it? |
| Failure-mode self-check | Seven ways skills fail — scope too wide, blurry trigger, over-engineering, … |

## Skip it if

- you are writing a one-off prompt;
- you are integrating a tool or API — that is an MCP or a script, not a skill.

## License

[MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC. Source-available; not OSI-approved open source (GitHub lists it as "Other").
