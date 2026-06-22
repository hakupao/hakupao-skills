---
name: simplify-zh-cn-tech-docs
description: Improve AI-generated or translated Simplified Chinese Markdown technical documents for mainland China readers. Use when editing IT project documents such as requirements notes, basic design, detailed design, test plans, implementation plans, release notes, review materials, or status reports where the content is mostly correct but the Chinese is stiff, machine-translated, too full of IT jargon, English abbreviations, Taiwan/Hong Kong/Japanese-style wording, or hard for business reviewers and IT beginners to understand.
---

# Simplified Chinese Technical Document Optimizer

## Goal

Rewrite Markdown technical documents into natural, clear Simplified Chinese for mainland China readers, especially business reviewers and IT beginners. Preserve technical meaning, decisions, constraints, examples, code, commands, identifiers, and document structure unless the user asks for structural changes.

Optimize for reader comprehension, not literary polish.

## Default Workflow

1. Identify the document type and target audience from the user request or document content.
2. Preserve Markdown hierarchy, tables, code blocks, inline code, commands, paths, filenames, API names, field names, package names, environment variables, error messages, and quoted source text.
3. Improve natural-language paragraphs, headings, table descriptions, notes, assumptions, risks, and explanations.
4. Replace translationese, stiff phrasing, regional wording, ambiguous English abbreviations, and unnecessary IT jargon with plain mainland Simplified Chinese.
5. Keep necessary technical terms. Add a short Chinese explanation the first time a term may confuse non-specialists.
6. Check that rewritten text still says the same thing. If a source sentence is ambiguous, flag it instead of inventing details.
7. Return the optimized Markdown, or use another output mode if the user asks.

## Output Modes

Use the mode requested by the user. If no mode is requested, use "direct rewrite".

- **Direct rewrite**: Return the revised Markdown only, preserving the original structure as much as possible.
- **Review suggestions**: List hard-to-understand phrases, why they are hard, and suggested replacements.
- **Business briefing**: Rewrite for reporting or review meetings with business stakeholders. Prefer purpose, impact, decision points, risks, and next steps.
- **Beginner-friendly**: Add short explanations for necessary technical terms and reduce assumed IT background.
- **Conservative edit**: Change wording only. Do not reorder sections, add new sections, or expand meaning.
- **Structural improvement**: Reorganize sections, split long paragraphs, add headings, and make logic easier to follow. Use only when requested or clearly needed.

## Editing Rules

Read `references/style-guide.md` when optimizing real documents. Read `references/examples.md` when examples would help choose tone or rewrite strength.

Follow these rules:

- Preserve facts, requirements, design choices, test scope, acceptance criteria, and risk statements.
- Prefer short, direct sentences. Split long sentences that contain multiple conditions, exceptions, or actions.
- Prefer concrete verbs: "保存", "校验", "发送", "查询", "生成", "记录", "展示".
- Avoid vague abstract nouns when a direct explanation is clearer.
- Avoid overusing "能力", "场景", "链路", "闭环", "赋能", "落地", "沉淀", "抓手", "对齐", "承载", "消费", "暴露", "透出", "打通", "兜底".
- Avoid English if a common Chinese equivalent is clearer. Keep standard technical terms when translation would be less clear.
- Explain acronyms on first use when the audience may not know them, for example "API（系统之间调用功能的接口）".
- Convert Taiwan/Hong Kong/Japanese-style wording to mainland common usage when meaning is clear.
- Keep the tone practical and review-friendly. Do not make the document promotional, dramatic, or overly casual.
- Do not add promises, implementation details, performance claims, compliance claims, or risk conclusions that are not in the source.

## Protected Content

Do not rewrite protected content unless the user explicitly asks:

- Fenced code blocks and command examples.
- Inline code spans such as `user_id`, `npm run build`, `/api/orders`.
- URLs, paths, filenames, branch names, package names, class names, method names, database table names, and field names.
- JSON/YAML/TOML/XML keys and values where exact text matters.
- Error messages, logs, stack traces, SQL, regular expressions, and shell output.
- Product names, library names, protocol names, and official terminology.

If protected content contains obvious surrounding-language issues, fix only the surrounding explanation.

## Quality Check

Before finalizing, verify:

- The rewritten document still has the same technical meaning.
- The main reader can understand the purpose, action, impact, and risk without guessing hidden IT knowledge.
- Necessary terms are either common enough or briefly explained.
- Markdown formatting remains valid.
- No protected code, commands, identifiers, or configuration details were accidentally changed.

When meaning is unclear, add a short "需确认" note rather than silently choosing one interpretation.
