# 技能开发 SOP

给 AI Agent 做 skill 的一套标准操作流程——从用例到可版本化、可测试的技能。八个阶段，几道拦住坏技能的闸门，以及一张七种失败模式的自查表。

这是 [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit)（10 个身份技能）背后的那套 SOP。可以直接用，也可以 fork。

## 里面有什么

| 文件 | 内容 |
|---|---|
| [docs/SOP.zh-CN.md](docs/SOP.zh-CN.md) | 中文原版（以此为准） |
| [docs/SOP.md](docs/SOP.md) | 英文全文 |
| [LICENSE](LICENSE) | MITNC-1.0 |

## 一句话

**Skill 是「产品」，不是「提示词片段」。** 始于用例，成于基线验证，续于版本治理。

## 八个阶段

```
① Use Case 定义 → ② 双源检索 → ③ 出方案（人工确认闸门） → ④ 拆解
→ ⑤ 单任务实践验证 → ⑥ 沉淀 SKILL.md → ⑦ 任务记录 → ⑧ 蒸馏迭代
```

## 最要紧的几道闸

| 闸门 | 问的问题 |
|---|---|
| 形态判定 | 这真的是 skill，还是 MCP、子 Agent，或者一次性任务？ |
| 人工确认 | 方案里有没有范围边界、触发设计、验收标准？ |
| 单任务验证 | 它在写出来**之前**，在一个困难的真任务上跑通过吗？ |
| 负向用例 | 共享关键词但意图不同的 prompt，会不会误触发？ |
| 失败模式自查 | 七种失败——范围过大、触发模糊、过度工程…… |

## 这些情况别用

- 你只是在写一次性的提示词；
- 你在接一个工具或 API——那是 MCP 或脚本，不是 skill。

## 许可

[MITNC-1.0](LICENSE) —— MIT 式条款，排除 Anthropic, PBC；source-available；不是 OSI 认证的开源（GitHub 标为 "Other"）。
