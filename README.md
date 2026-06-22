[English](README.md) | [中文](README_CN.md)

# hakupao-skills

> A personal collection of reusable Agent Skills for Codex, Claude Code, and other AI coding agents.

[![Skills](https://img.shields.io/badge/skills-2-blue.svg)](#skills)
[![Format](https://img.shields.io/badge/format-SKILL.md-green.svg)](#directory-layout)
[![Platforms](https://img.shields.io/badge/platforms-Codex%20%7C%20Claude%20Code-purple.svg)](#using-the-skills)

## About

`hakupao-skills` stores reusable AI agent skills in one repository so they can be copied, reviewed, versioned, and shared across tools. The repository currently focuses on documentation workflows: improving Simplified Chinese technical documents and generating polished README files.

The skills are plain Markdown-based instruction bundles. Tools that support `SKILL.md` can load them directly. Other agents can still reuse the same files as prompt rules, project instructions, or knowledge-base documents.

## Skills

| Skill | Location | Purpose | Primary Target |
| --- | --- | --- | --- |
| `simplify-zh-cn-tech-docs` | `Codex/simplify-zh-cn-tech-docs` | Rewrites AI-generated Simplified Chinese technical Markdown into clear mainland Chinese for business reviewers and IT beginners. | Codex, reusable by other agents |
| `readme-generator` | `ClaudeCode/readme-generator` | Generates professional README files by scanning a project and producing minimal, standard, or fancy documentation. | Claude Code |

## Directory Layout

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

## Using the Skills

### Codex

Copy the skill directory into your Codex skills folder:

```text
C:\Users\<user>\.codex\skills\simplify-zh-cn-tech-docs
```

Example prompt:

```text
Use $simplify-zh-cn-tech-docs to optimize this Markdown technical document for mainland Chinese business reviewers and IT beginners.
```

### Claude Code

Claude Code can load skills from a personal or project-level skills directory.

Personal scope:

```text
C:\Users\<user>\.claude\skills\readme-generator
```

Project scope:

```text
<project>\.claude\skills\readme-generator
```

Example invocation:

```text
/readme-generator
```

### Other Agents

For agents that do not support automatic `SKILL.md` discovery, provide the files as normal context:

- `SKILL.md` for the main workflow and boundaries.
- `references/*.md` for detailed rules, examples, and reusable patterns.
- `agents/openai.yaml` only when the target tool understands that metadata.

## Maintenance Workflow

1. Keep each skill self-contained in its own folder.
2. Update `SKILL.md` when the workflow or trigger conditions change.
3. Put detailed style rules, examples, templates, and long references under `references/`.
4. Avoid adding generated output, local settings, temporary files, or tool caches.
5. Before committing, review the diff and validate any skill with its native validation tool when available.

## Commit Checklist

- [ ] `README.md` and `README_CN.md` describe the current repository contents.
- [ ] Skill folders contain a valid `SKILL.md`.
- [ ] Supporting files are referenced from the skill instructions.
- [ ] Local caches, temporary files, and personal settings are not staged.
- [ ] License choice is confirmed before adding a `LICENSE` file.

## License

Copyright (c) 2026 hakupao. All rights reserved.

See [LICENSE](LICENSE) for details. Replace it with an open-source license such as MIT or Apache-2.0 only after the reuse policy is confirmed.
