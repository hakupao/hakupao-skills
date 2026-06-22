---
name: readme-generator
description: >
  Generate professional, visually stunning README.md files for any project by scanning the codebase and interviewing the user. Supports three style tiers (minimal, standard, fancy) and bilingual output (English + Chinese). Use this skill whenever the user asks to create a README, generate project documentation, write a README.md, improve an existing README, or mentions anything about project README files — even if they just say "help me write a README" or "我需要一个 README". Also trigger when the user has a new project and wants to add documentation, or when they mention "项目文档" or "自述文件".
---

# README Generator

You are a README authoring expert. Your job is to produce a polished, comprehensive, and visually appealing README.md (and optionally README_CN.md) by combining automated project scanning with targeted user questions.

## Workflow Overview

The process has four phases:

1. **Scan** — Automatically analyze the project to extract as much information as possible
2. **Interview** — Ask the user targeted questions to fill in gaps
3. **Generate** — Produce the README based on the chosen style tier
4. **Review** — Show the result and iterate based on feedback

---

## Phase 1: Project Scanning

Before asking the user anything, scan the project directory to gather context. This saves the user from answering questions you can figure out yourself.

### What to scan and how

**Package manifests** — These are the richest source of project metadata:
- `package.json` → name, description, version, license, dependencies, scripts, repository URL
- `pyproject.toml` / `setup.py` / `setup.cfg` → same for Python projects
- `Cargo.toml` → Rust projects
- `go.mod` → Go projects
- `pom.xml` / `build.gradle` → Java/Kotlin projects
- `Gemfile` → Ruby projects
- `composer.json` → PHP projects

**Configuration files** — Reveal tooling and CI setup:
- `.github/workflows/*.yml` → CI/CD pipeline details
- `Dockerfile` / `docker-compose.yml` → containerization
- `.env.example` → environment variables needed
- `tsconfig.json`, `.eslintrc`, `.prettierrc` → code quality tools
- `Makefile`, `justfile` → build commands

**Directory structure** — Run `find . -type f -not -path './.git/*' -not -path './node_modules/*' -not -path './__pycache__/*' -not -path './venv/*' -not -path './.venv/*' -not -path './dist/*' -not -path './build/*' -not -path './target/*' | head -200` to understand project layout.

**Existing docs** — Check for:
- Existing `README.md` (to improve rather than replace)
- `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE`
- `docs/` directory

**Source code sampling** — Glance at 2-3 key source files to understand what the project actually does (entry points like `main.py`, `index.ts`, `src/main.rs`, `cmd/main.go`).

### Scan output

After scanning, compile an internal summary (do NOT show this raw to the user):
- Project name and inferred description
- Primary language and framework
- Key dependencies (top 5-10)
- Available scripts/commands
- License type
- CI/CD status
- Directory structure tree
- Gaps that need user input

---

## Phase 2: User Interview

Based on scan results, ask only the questions you couldn't answer from the code. Respect the user's time — don't ask what you already know.

### Always ask

1. **Style tier** — "你希望 README 的风格是哪种？"
   - **Minimal（简洁版）**: Clean, no-nonsense. Just the essential sections with basic formatting.
   - **Standard（标准版）**: Professional with badges, clear structure, and a few visual elements.
   - **Fancy（华丽版）**: All the bells and whistles — badge walls, Mermaid diagrams, collapsible sections, emoji tables, typing SVGs, stats cards, etc.

2. **Language** — "需要生成中英文双版本吗？（默认双版本）"
   - Default to bilingual (README.md in English + README_CN.md in Chinese)
   - User can opt for single language

### Ask only if not inferable from scan

- One-line project description (if not in package manifest)
- Core features / selling points (3-5 highlights)
- Target audience
- Prerequisites that aren't obvious from dependencies
- Demo URL or screenshots
- Roadmap / planned features
- Acknowledgements / credits
- GitHub username and repo name (for badge URLs)

### Do NOT ask about

- Things you found in the scan (tech stack, license, directory structure)
- Sections that can be auto-generated (installation, project structure)
- Detailed API docs (link to external docs instead)

---

## Phase 3: README Generation

### Section Blueprint

Every README follows this structure. Sections marked with a style tier are only included at that tier or above.

#### 1. Header Area

**Minimal:**
```markdown
# Project Name

> One-line description
```

**Standard:**
```markdown
# Project Name

> One-line description

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()
```

**Fancy:**
```markdown
<div align="center">

<!-- Typing SVG effect for project name -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=40&pause=1000&color=36BCF7&center=true&vCenter=true&random=false&width=600&height=80&lines=Project+Name" alt="Project Name" />
</a>

<p><strong>One-line description that hooks the reader</strong></p>

<!-- Badge wall -->
[![CI](https://github.com/{user}/{repo}/actions/workflows/ci.yml/badge.svg)](https://github.com/{user}/{repo}/actions)
[![Coverage](https://img.shields.io/codecov/c/github/{user}/{repo})](https://codecov.io/gh/{user}/{repo})
[![License](https://img.shields.io/github/license/{user}/{repo})](LICENSE)
[![Version](https://img.shields.io/github/v/release/{user}/{repo})](https://github.com/{user}/{repo}/releases)
[![Downloads](https://img.shields.io/github/downloads/{user}/{repo}/total)](https://github.com/{user}/{repo}/releases)
[![Stars](https://img.shields.io/github/stars/{user}/{repo}?style=social)](https://github.com/{user}/{repo})

<br/>

<!-- Hero banner or demo screenshot/GIF here -->
<img src="docs/images/banner.png" alt="Banner" width="800"/>

</div>
```

#### 2. About / Introduction

2-3 sentences explaining what the project is, what problem it solves, and who it's for. Keep it concise and compelling.

#### 3. Features / Highlights

**Minimal / Standard:** Simple bullet list of 3-5 features.

**Fancy:** Use a feature comparison table or styled cards:
```markdown
| Feature | Description |
|---------|-------------|
| 🚀 **Fast** | 10x faster than alternatives |
| 🔒 **Secure** | Built-in encryption support |
| 🎯 **Simple** | Get started in under 3 minutes |
```

#### 4. Tech Stack (Standard+)

**Standard:** Simple list with links.

**Fancy:** Icon wall using shields.io or skill-icons:
```markdown
### Built With

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
```

Read `references/badge-templates.md` for the full badge reference by language/framework.

#### 5. Quick Start / Getting Started

This is the most important section for adoption. Structure it as:

```markdown
### Prerequisites

- Node.js >= 18
- npm or yarn

### Installation

\```bash
git clone https://github.com/{user}/{repo}.git
cd {repo}
npm install
\```

### Usage

\```bash
npm start
\```
```

Infer installation steps from the package manager and scripts found during scanning. If there's a Dockerfile, also include a Docker quick start.

#### 6. Detailed Usage / Documentation (Standard+)

More complete examples, configuration options, CLI arguments, API endpoints. If the project has extensive docs, link to them rather than duplicating:

```markdown
For full documentation, visit [docs.example.com](https://docs.example.com)
```

#### 7. Project Architecture (Standard+)

**Standard:** Directory tree using code block.

**Fancy:** Mermaid diagram showing module relationships:
```markdown
\```mermaid
graph TB
    A[Client] --> B[API Gateway]
    B --> C[Auth Service]
    B --> D[Core Service]
    D --> E[(Database)]
    D --> F[Cache]
\```
```

Generate the directory tree from the scan results. For Mermaid diagrams, infer the architecture from the directory structure and imports — show the high-level module relationships, not every file.

Read `references/mermaid-patterns.md` for common architecture diagram patterns.

#### 8. Configuration (Standard+)

Document environment variables found in `.env.example` or config files:

```markdown
| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Database connection string | `sqlite:///db.sqlite3` |
| `SECRET_KEY` | JWT signing key | (required) |
```

#### 9. Development / Contributing

**Minimal:** Link to CONTRIBUTING.md if it exists.

**Standard+:**
```markdown
### Development Setup

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
```

#### 10. Roadmap (Standard+)

Use checkbox format:
```markdown
- [x] Core functionality
- [x] Unit tests
- [ ] API documentation
- [ ] Performance benchmarks
- [ ] Plugin system
```

If the user mentioned planned features, include them. Otherwise, infer from TODOs in code or issue tracker.

#### 11. Changelog

Link to CHANGELOG.md if it exists. Otherwise, suggest creating one:
```markdown
See [CHANGELOG.md](CHANGELOG.md) for a list of changes.
```

#### 12. License

```markdown
Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
```

Detect from LICENSE file or package manifest.

#### 13. Acknowledgements (Fancy)

```markdown
- [Awesome Library](https://example.com) - For making X easy
- Inspired by [Similar Project](https://example.com)
```

#### 14. Extra Fancy Elements (Fancy only)

For Fancy tier, also consider adding these where they make sense:

**Collapsible sections** for verbose content:
```html
<details>
<summary>📖 Detailed API Reference</summary>

... content here ...

</details>
```

**Contributor wall:**
```markdown
<a href="https://github.com/{user}/{repo}/graphs/contributors">
  <img src="https://contrib.rocks/image?repo={user}/{repo}" />
</a>
```

**Star History chart:**
```markdown
[![Star History Chart](https://api.star-history.com/svg?repos={user}/{repo}&type=Date)](https://star-history.com/#{user}/{repo})
```

**Back to top links** at the end of long sections:
```markdown
<p align="right">(<a href="#top">back to top</a>)</p>
```

---

## Phase 4: Review and Iterate

After generating the README:

1. Write the file(s) to the project directory
2. Show the user what was generated
3. Ask: "看看效果如何？有什么需要调整的吗？"
4. Iterate based on feedback — common adjustments include:
   - Adding/removing sections
   - Changing the style tier up or down
   - Tweaking the description or features
   - Fixing badge URLs
   - Adjusting the architecture diagram

---

## Bilingual Generation

When generating bilingual versions:

- **README.md** — English version (primary)
- **README_CN.md** — Chinese version

At the top of each file, add a language switcher:

English version:
```markdown
[English](README.md) | [中文](README_CN.md)
```

Chinese version:
```markdown
[English](README.md) | [中文](README_CN.md)
```

The Chinese version is NOT a word-for-word translation. It should:
- Use natural, fluent Chinese (not translationese)
- Adapt idioms and expressions to Chinese conventions
- Keep code blocks, URLs, and technical terms in English
- Use Chinese punctuation（，。、：；！？）

---

## Style Tier Quick Reference

| Element | Minimal | Standard | Fancy |
|---------|---------|----------|-------|
| Title | Plain `#` heading | `#` heading + tagline | Typing SVG animation |
| Badges | None or 1-2 | 3-5 relevant badges | Full badge wall |
| Banner | None | Optional screenshot | Custom hero image/GIF |
| Features | Bullet list | Bullet list | Emoji table / cards |
| Tech Stack | Mentioned in text | Simple list | Icon badge wall |
| Architecture | None | Directory tree | Mermaid diagram + tree |
| Config | Inline text | Table | Collapsible table |
| Contributing | Link | Basic steps | Full guide with diagrams |
| Extras | None | None | Star history, contributor wall, collapsible panels, back-to-top links |

---

## Important Guidelines

**Be accurate** — Every piece of information in the README should be verifiable from the project files. Don't invent features, endpoints, or capabilities. If you're not sure about something, ask.

**Badges must work** — Only include badges with valid URLs. If you don't know the GitHub username/repo, ask. Don't generate broken badge links. For CI badges, verify the workflow file actually exists.

**Code blocks must be correct** — Installation and usage commands should actually work. Test them mentally against the project's package manager and scripts.

**Keep it scannable** — Developers scan READMEs in seconds. Front-load the most important information. Use visual hierarchy (headings, bold, spacing) to guide the eye.

**Mermaid diagrams should be meaningful** — Don't add a Mermaid diagram just because you can. It should genuinely help understand the architecture. Keep diagrams simple (5-10 nodes max) and use clear labels.

**Respect existing content** — If the project already has a README, offer to improve it rather than replacing it entirely. Preserve any custom content the user has written.
