# Examples

Use these examples to match rewrite strength and tone.

## Example 1: Translationese

Before:

```markdown
当用户执行登录操作时，系统会对用户输入的账号密码进行校验，并在校验通过的情况下完成 Token 的生成与返回。
```

After:

```markdown
用户登录时，系统会校验账号和密码。校验通过后，系统会生成并返回 Token（用于证明用户身份的一串信息）。
```

Why:

- Replace "执行登录操作" with "登录".
- Split one long sentence into two short sentences.
- Keep Token and explain it for non-technical readers.

## Example 2: Jargon-heavy design note

Before:

```markdown
订单服务需要暴露查询接口，供前端消费订单状态，并通过兜底策略保障异常场景下的状态透出。
```

After:

```markdown
订单服务需要提供查询接口，前端通过这个接口获取订单状态。如果查询失败，系统需要有备用处理办法，保证页面能给用户显示明确的状态或提示。
```

Why:

- Replace "暴露", "消费", "兜底", "透出" with concrete explanations.
- Add the practical user-facing result without changing the technical intent.

## Example 3: Business briefing style

Before:

```markdown
本次改造将打通审批链路，实现配置化流转，并沉淀可复用审批能力。
```

After:

```markdown
本次改造会把申请、审批、结果通知这几个步骤连起来。后续可以通过配置调整审批流程，减少每次新增流程时的开发工作量。
```

Why:

- Explain what the "chain" contains.
- Translate "配置化流转" into a business-visible benefit.
- Avoid abstract slogans.

## Example 4: Regional wording

Before:

```markdown
系统预设会将上传档案存放到指定资料夹，并纪录汇入结果。
```

After:

```markdown
系统默认会把上传的文件保存到指定文件夹，并记录导入结果。
```

Why:

- Convert "预设", "档案", "资料夹", "纪录", "汇入" to mainland common wording.

## Example 5: Ambiguous source

Before:

```markdown
系统需要同步用户数据，避免前后端状态不一致。
```

After:

```markdown
系统需要同步用户数据，避免前端页面显示的状态和后端保存的状态不一致。

需确认：这里的“同步”是指用户操作后立即同步，还是按固定时间定时同步？
```

Why:

- Clarify the visible problem.
- Flag unresolved timing ambiguity instead of guessing.

## Example 6: Sentence-level rewrite

Before:

```markdown
在审批人完成审批动作之后，系统侧会基于审批结果进行状态流转，并针对申请人完成消息通知的发送。
```

After:

```markdown
审批人完成审批后，系统会根据审批结果更新申请状态，并向申请人发送通知。
```

Why:

- Rewrite the whole sentence instead of only replacing individual words.
- Replace "完成审批动作", "系统侧", "状态流转", "完成消息通知的发送" with natural Simplified Chinese.
- Keep the original meaning: approval result changes status and triggers notification.

## Example 7: Paragraph flow

Before:

```markdown
本次调整主要针对库存同步异常的问题。当前门店在库存不一致时需要人工联系仓库确认。系统会新增异常记录页面，并支持按照门店、商品、时间进行筛选。后续可通过该页面进行问题定位。
```

After:

```markdown
本次调整用于处理库存同步异常问题。当前门店发现库存不一致时，需要人工联系仓库确认，处理效率较低。调整后，系统会新增异常记录页面，支持按门店、商品和时间筛选，方便后续定位问题。
```

Why:

- Keep the facts and section structure unchanged.
- Reorder the paragraph locally into problem, current impact, system change, and result.
- Add no new business claim beyond making the existing impact easier to understand.

## Example 8: Comprehension-first restructure (tangled dependency chain)

Before:

```markdown
关于数据清洗阶段在进行字段标准化处理的时候，由于存在原始数据来源不统一的情况，所以需要在执行映射之前先对其进行判断，如果是不一致的话那么就要走人工确认的流程，而这个流程本身又依赖于前面提到的配置是否已经就绪，因此在配置没有就绪的前提下该判断是无法完成的，最终会导致整个标准化都没办法继续下去。
```

After:

```markdown
在数据清洗阶段做字段标准化时，原始数据来源并不统一，因此在执行映射之前要先判断各来源是否一致。一旦发现不一致，就要走人工确认流程；而人工确认又依赖前面提到的配置是否就绪。如果配置尚未就绪，这一判断就无法完成，整个标准化也就无法继续。
```

Why:

- Comprehend first: the paragraph is one dependency chain — 标准化 ← 映射 ← 来源一致性判断 →（不一致）人工确认 ← 配置就绪；配置未就绪 → 判断无法完成 → 标准化中断.
- Re-express from the chain, not the original sentence: split one run-on into short sentences in the same causal order.
- Resolve referents only where the antecedent is in the text: 其 → 各来源, 这个流程 → 人工确认. Keep 前面提到的 as-is — its antecedent is outside this paragraph, so do not invent one.
- Every condition, dependency, and causal link is preserved; nothing is added.

## Example 9: Vague source — tighten, do not enrich

Before:

```markdown
质量报告的设计目标是为了能够更好地支撑后续对于数据质量的把控，从而使得相关人员可以基于该报告对质量情况有一个整体性的了解，进而达到提升整体数据质量的目的。
```

After:

```markdown
质量报告用于支撑后续的数据质量把控：相关人员可以借助它整体了解数据质量情况，从而提升整体数据质量。

需确认：报告具体包含哪些质量指标和内容，源文未说明。
```

Why:

- Remove circular padding ("设计目标是为了能够更好地…达到…的目的") — that is expression, not content.
- Keep the source exactly as thin as it is. Do NOT add manner or speed qualifiers like 有针对性地 or 快速, and do NOT drop 整体 from 提升整体数据质量 — those would change content.
- The source never says what the report contains, so flag it with 需确认 instead of inventing specifics.
