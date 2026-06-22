[English](README.md) | [中文](README_CN.md)

# hakupao-skills

> 一个用于集中管理可复用 Agent Skills 的个人仓库，适用于 Codex、Claude Code 和其他 AI 编程 agent。

[![Skills](https://img.shields.io/badge/skills-2-blue.svg)](#skills)
[![Format](https://img.shields.io/badge/format-SKILL.md-green.svg)](#目录结构)
[![Platforms](https://img.shields.io/badge/platforms-Codex%20%7C%20Claude%20Code-purple.svg)](#使用方式)

## 简介

`hakupao-skills` 用来集中保存可复用的 AI agent skills，方便在不同工具和项目之间复制、审查、版本管理和共享。当前仓库主要围绕文档工作流：优化简体中文技术文档，以及生成规范、美观的 README。

这些 skill 本质上是基于 Markdown 的指令包。支持 `SKILL.md` 的工具可以直接加载；不支持自动发现机制的 agent，也可以把这些文件作为提示词规则、项目说明或知识库文档使用。

## Skills

| Skill | 位置 | 用途 | 主要目标工具 |
| --- | --- | --- | --- |
| `simplify-zh-cn-tech-docs` | `Codex/simplify-zh-cn-tech-docs` | 将 AI 生成的简体中文 Markdown 技术文档，改写成更适合中国大陆业务评审人员和 IT 新手阅读的表达。 | Codex，也可给其他 agent 复用 |
| `readme-generator` | `ClaudeCode/readme-generator` | 扫描项目后生成专业 README，支持 minimal、standard、fancy 三种风格。 | Claude Code |

## 目录结构

```text
hakupao-skills/
├── ClaudeCode/
│   └── readme-generator/
│       ├── SKILL.md
│       └── references/
│           ├── badge-templates.md
│           └── mermaid-patterns.md
├── Codex/
│   └── simplify-zh-cn-tech-docs/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           ├── examples.md
│           └── style-guide.md
├── README.md
└── README_CN.md
```

## 使用方式

### Codex

将 skill 目录复制到 Codex 的 skills 目录：

```text
C:\Users\<用户名>\.codex\skills\simplify-zh-cn-tech-docs
```

使用示例：

```text
使用 $simplify-zh-cn-tech-docs 优化这个 Markdown 技术文档，让业务人员和 IT 新手更容易看懂。
```

### Claude Code

Claude Code 可以从个人级或项目级 skills 目录加载 skill。

个人级：

```text
C:\Users\<用户名>\.claude\skills\readme-generator
```

项目级：

```text
<project>\.claude\skills\readme-generator
```

调用示例：

```text
/readme-generator
```

### 其他 Agent

如果目标 agent 不支持 `SKILL.md` 自动发现机制，可以把这些文件作为普通上下文提供给它：

- `SKILL.md`：核心工作流程和边界。
- `references/*.md`：详细规则、示例和可复用模式。
- `agents/openai.yaml`：仅在目标工具支持该元数据时使用。

## 维护流程

1. 每个 skill 单独放在自己的目录中。
2. 当工作流程或触发条件变化时，优先更新 `SKILL.md`。
3. 将详细风格规则、示例、模板和长参考资料放到 `references/`。
4. 不提交生成物、本地设置、临时文件或工具缓存。
5. 提交前检查 diff；如果某个 skill 有对应校验工具，先运行校验。

## 提交前检查

- [ ] `README.md` 和 `README_CN.md` 已反映当前仓库内容。
- [ ] 每个 skill 目录都有有效的 `SKILL.md`。
- [ ] 辅助文件已在 skill 说明中被引用。
- [ ] 本地缓存、临时文件和个人设置没有被加入暂存区。
- [ ] 添加 `LICENSE` 前已确认许可证选择。

## 许可证

Copyright (c) 2026 hakupao。保留所有权利。

详情见 [LICENSE](LICENSE)。只有在确认允许外部复用后，才建议替换成 MIT 或 Apache-2.0 这类开源许可证。
