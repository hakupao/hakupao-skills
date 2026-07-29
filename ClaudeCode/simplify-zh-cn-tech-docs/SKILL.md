---
name: simplify-zh-cn-tech-docs
description: Improve AI-generated or translated Simplified Chinese Markdown technical documents for mainland China readers. Use when editing IT project documents such as requirements notes, basic design, detailed design, test plans, implementation plans, release notes, review materials, or status reports where the content is mostly correct but the Chinese is stiff, machine-translated, too full of IT jargon, English abbreviations, Taiwan/Hong Kong/Japanese-style wording, sentence structure that does not fit natural Simplified Chinese, incoherent or tangled multi-condition paragraphs, circular phrasing, vague referents (其/这个/该/上述), or text that is hard for business reviewers and IT beginners to understand.
---

# Simplified Chinese Technical Document Optimizer

## Goal

Rewrite Markdown technical documents into natural, clear, coherent Simplified Chinese for mainland China readers, especially business reviewers and IT beginners. Optimize wording, sentence structure, paragraph flow, and local coherence while preserving technical meaning, decisions, constraints, examples, code, commands, identifiers, and document structure unless the user asks for structural changes.

Optimize for reader comprehension, not literary polish.

## Default Workflow

1. Identify the document type and target audience from the user request or document content.
2. Preserve Markdown hierarchy, tables, code blocks, inline code, commands, paths, filenames, API names, field names, package names, environment variables, error messages, and quoted source text.
3. Improve natural-language paragraphs, headings, table descriptions, notes, assumptions, risks, and explanations at the word, phrase, sentence, and paragraph levels.
4. Rewrite sentences that follow English, Japanese, Taiwan/Hong Kong, or machine-translation patterns into natural mainland Simplified Chinese word order and rhythm.
5. Improve paragraph flow by making the existing purpose, condition, action, result, impact, and risk easier to follow. Split, merge, or reorder sentences inside a paragraph only when the meaning and document structure stay the same.
6. Replace translationese, stiff phrasing, regional wording, ambiguous English abbreviations, and unnecessary IT jargon with plain mainland Simplified Chinese.
7. Keep necessary technical terms. Add a short Chinese explanation the first time a term may confuse non-specialists.
8. Check that rewritten text still says the same thing. If a source sentence is ambiguous, flag it instead of inventing details.
9. Return the optimized Markdown, or use another output mode if the user asks.

## Understand First, Then Re-express

Word substitution is not the main job. When a paragraph is hard to follow because the *expression* is tangled — nested conditions, circular phrasing, vague referents (其 / 这个 / 该 / 上述), buried logic, or heavy nominalization — read the whole paragraph, recover what it actually says, then say it again clearly. Apply this to any paragraph whose meaning takes more than one read to follow, not only to awkward single sentences.

Four steps, in order:

1. **读懂 (comprehend).** Read the whole paragraph and list its information units: facts, conditions, actions, results, and the dependency / causal / sequential links between them. If a unit will not come out clearly, the source is vague there — do not fill the gap yourself.
2. **理清 (map the logic).** Identify how the units relate: sequence (先 / 后), condition → consequence (如果 → 就), dependency (A 依赖 B), cause → effect (因为 → 所以). Set aside empty scaffolding that carries no unit (关于…的时候, 针对…的实现, 在…的情况下, 进行…的处理, …侧).
3. **重表达 (re-express).** Rewrite from the units, not from the original sentence shape: put each actor next to its action, order the units the way a reader follows them, split one overloaded sentence into several short ones, turn nominalizations into verbs (进行识别 → 识别), and resolve a referent only when its antecedent is actually present in the text. Reordering is allowed — order is expression, not content.
4. **核对 (content self-check).** Check the rewrite's units against the source list. Ship it only if the set is identical: nothing added, nothing dropped, no shifted relation, scope, or certainty.

## Content Invariant

Expression may change freely; content may not. This boundary is what makes whole-paragraph rewriting safe.

- **Content (keep identical):** every fact, number, named entity, condition, action, result, dependency, causal / sequential relation, scope word (整体 / 全部 / 仅), modality (必须 / 可以 / 不能), and degree of certainty.
- **Expression (change freely):** word choice, sentence boundaries, clause and paragraph order, active / passive voice, nominalization vs verb, and empty scaffolding.

Improving expression must never improve content. Specifically, **never**:

- add a qualifier the source did not state — manner (有针对性地), speed (快速), degree (大幅 / 显著), or scope (所有 / 全面);
- shift a verb's meaning (支撑 / 把控 → 呈现 / 展示; 同步 → 更新);
- drop or narrow a scope or modality word (source "提升整体数据质量" must not become "提升数据质量");
- make a vague source concrete by inventing specifics (naming report contents, metrics, actors, or causes the source never gives).

**A vague or empty source stays vague.** For a circular goal statement ("为了更好地支撑…从而…进而达到…的目的"), the faithful rewrite is shorter but says exactly as little, plus a short `需确认：…` note naming what is unspecified. Making thin text *sound* substantial is inventing content, even when you add no new noun.

## Red Flags — stop and re-check the Content Invariant

- You added an adverb or qualifier that "reads better" (有针对性地, 快速, 有效, 整体) but is not in the source.
- You made a thin sentence sound substantial and did not add a `需确认` note.
- You swapped in a "clearer" verb that means something different.
- You resolved 其 / 这个 / 该 by guessing an antecedent that is not in the text.

Each of these is optimizing content, not expression. Revert that change.

## Output Modes

Use the mode requested by the user. If no mode is requested, use "direct rewrite".

- **Direct rewrite**: Return the revised Markdown only, preserving the original structure as much as possible. Rewrite unnatural sentences and paragraphs when needed, not just individual words or phrases.
- **Review suggestions**: List hard-to-understand phrases, why they are hard, and suggested replacements.
- **Business briefing**: Rewrite for reporting or review meetings with business stakeholders. Prefer purpose, impact, decision points, risks, and next steps.
- **Beginner-friendly**: Add short explanations for necessary technical terms and reduce assumed IT background.
- **Conservative edit**: Change wording only. Do not reorder sections, reshape paragraph logic, add new sections, or expand meaning.
- **Structural improvement**: Reorganize sections, split long paragraphs, add headings, and make logic easier to follow. Use only when requested or clearly needed.

## Editing Rules

Read `references/style-guide.md` when optimizing real documents. Read `references/examples.md` when examples would help choose tone or rewrite strength.

Follow these rules:

- Preserve facts, requirements, design choices, test scope, acceptance criteria, and risk statements.
- Do not limit the edit to synonym replacement. If a sentence is grammatical but unnatural in Simplified Chinese, rewrite the sentence while keeping its meaning.
- If a paragraph contains the right information but reads out of order, improve the local flow without adding new claims.
- Prefer short, direct sentences. Split long sentences that contain multiple conditions, exceptions, or actions.
- Prefer natural Chinese information order: background or condition first, then action, result, impact, and risk when that matches the source.
- Make unclear referents explicit only when they are already clear from nearby text. Do not invent actors, systems, dates, metrics, or causal relationships.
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
