# Style Guide

Use this guide when rewriting Simplified Chinese IT project documents for mainland China readers.

## Core Standard

Optimize for:

1. Accurate meaning
2. Easy understanding
3. Mainland Simplified Chinese usage
4. Business-review friendliness
5. Low IT background requirement
6. Sentence and paragraph coherence

Do not optimize for ornate prose, marketing tone, or overly formal official-document style.

## Rewrite Priorities

### 1. Remove translationese

Prefer natural Chinese expressions over English-like sentence structure.

| Avoid | Prefer |
| --- | --- |
| 执行一个登录操作 | 登录 |
| 对数据进行校验 | 校验数据 |
| 该功能会被用户所使用 | 用户会使用该功能 |
| 当请求被发送时 | 发送请求后 |
| 该接口负责返回用户信息 | 这个接口返回用户信息 |
| 系统需要支持对于订单的查询 | 系统需要支持查询订单 |

### 2. Reduce jargon

Replace internal IT slang with concrete explanations when the audience is not technical.

| Avoid | Prefer |
| --- | --- |
| 暴露接口 | 提供接口 / 对外提供调用入口 |
| 消费消息 | 读取并处理消息 |
| 透出状态 | 显示状态 / 返回状态 |
| 打通链路 | 让前后流程可以连起来 |
| 兜底策略 | 出错时的备用处理办法 |
| 闭环 | 从开始到完成都有明确处理 |
| 沉淀能力 | 把可复用的功能保留下来 |
| 对齐口径 | 统一说法 / 统一判断标准 |

### 3. Explain necessary technical terms

Keep common terms that are clearer in English or are official names, but explain them when needed.

Good patterns:

- API（系统之间调用功能的接口）
- Token（用于证明用户身份的一串信息）
- Webhook（某个事件发生后，系统自动通知另一个系统的方式）
- Mock 数据（用于测试的模拟数据）
- CI/CD（自动构建、测试和发布流程）

Do not repeatedly explain the same term in the same document unless the document is long and aimed at beginners.

### 4. Convert regional or non-mainland wording

Use mainland Simplified Chinese forms when the meaning is clear.

| Avoid | Prefer |
| --- | --- |
| 软体 | 软件 |
| 资料夹 | 文件夹 |
| 资料库 | 数据库 |
| 伺服器 | 服务器 |
| 网路 | 网络 |
| 登入 | 登录 |
| 透过 | 通过 |
| 建置 | 搭建 / 建设 / 配置 |
| 预设 | 默认 |
| 栏位 | 字段 |
| 执行绪 | 线程 |
| 纪录 | 记录 |
| 汇入 / 汇出 | 导入 / 导出 |

### 5. Make business impact visible

When a paragraph is for review or reporting, make the practical meaning clear:

- What problem does this solve?
- Who uses it?
- What changes for the business process?
- What decisions or risks need attention?
- What is the next step?

Avoid leaving only implementation details when business readers need purpose and impact.

### 6. Rewrite unnatural sentences, not only words

Do sentence-level rewriting when the original sentence is technically correct but does not read like natural Simplified Chinese.

Prefer:

- Put the actor and action close together.
- Move conditions before results when that makes the sentence easier to follow.
- Split one overloaded sentence into two or three short sentences.
- Merge short fragments when they describe one continuous action.
- Replace noun-heavy expressions with direct verbs.
- Keep explicit logical relations such as "如果", "因此", "同时", "但", "需要注意".

Avoid preserving awkward structure just because each word is correct.

| Avoid | Prefer |
| --- | --- |
| 在用户完成信息输入之后，系统侧将会针对输入内容进行合法性校验，并在校验结果为通过的情况下完成保存处理。 | 用户填写信息后，系统会校验输入内容。校验通过后，系统保存数据。 |
| 针对异常发生时的提示展示，需要前端侧进行对应文案的透出。 | 如果发生异常，前端需要显示对应的提示文案。 |
| 该功能的使用对象主要面向需要进行订单状态确认的业务人员。 | 这个功能主要给需要确认订单状态的业务人员使用。 |

### 7. Improve paragraph flow

When a paragraph has the right facts but reads like a list of translated fragments, adjust the local flow so the reader can follow it in one pass.

Good paragraph order for many technical documents:

1. Purpose or background
2. Trigger or condition
3. System action
4. User-visible result
5. Risk, limitation, or next step

Do not force every paragraph into this exact order. Use it as a reading check.

Before:

```markdown
本功能用于订单状态查询。页面侧需要展示查询结果。查询失败时需要有兜底。业务人员可以通过订单号确认当前处理状态，避免人工联系仓库。
```

After:

```markdown
本功能用于帮助业务人员通过订单号查询订单处理状态，减少人工联系仓库确认的工作。页面需要展示查询结果；如果查询失败，系统需要给出备用处理办法，避免业务人员无法判断下一步操作。
```

### 8. Handle acronyms carefully

Keep widely recognized acronyms when useful: API, SDK, UI, URL, HTTP, HTTPS, JSON, SQL, Git, Docker.

Explain acronyms that may block understanding:

- SSO -> 单点登录（用户登录一次后，可以访问多个系统）
- RBAC -> 基于角色的权限控制
- SLA -> 服务可用性承诺
- ETL -> 数据抽取、转换和加载流程

Avoid using acronyms as shorthand for ordinary Chinese phrases when no technical precision is gained.

### 9. Preserve content while restructuring

Restructuring a paragraph is safe only if the content stays identical. Change expression (word choice, sentence order, voice, nominalization); never change content (facts, conditions, dependencies, scope, modality, certainty).

Watch for these silent content changes that slip in when a rewrite "reads better":

| Drift | Example | Problem |
| --- | --- | --- |
| Added qualifier | 提升数据质量 → 有针对性地提升数据质量 | manner not in source |
| Added speed / degree | 整体了解 → 快速整体了解 | speed not in source |
| Verb shift | 支撑数据质量把控 → 呈现数据质量情况 | control became display |
| Scope narrowed | 提升整体数据质量 → 提升数据质量 | dropped 整体 |
| Invented specifics | "对质量情况有整体性了解" → naming exact metrics | source never lists them |

When the source genuinely says little, keep the rewrite equally thin and add a `需确认` note instead of padding it with plausible detail. See `examples.md` Example 9.

## Sentence Patterns

Prefer:

- "用户提交表单后，系统先校验必填项，再保存数据。"
- "如果校验失败，页面会提示具体原因，用户可以修改后重新提交。"
- "这个设计可以减少人工核对，但需要确认数据来源是否稳定。"

Avoid:

- "在用户完成表单提交动作之后，系统侧会针对必填字段执行校验逻辑，并在校验通过后完成数据持久化。"
- "若校验结果为失败，则前端侧需透出对应失败原因，以支持用户进行二次编辑及重新提交。"

## Markdown Handling

- Keep headings unless structural improvement is requested.
- Keep table columns and row meanings. Improve prose cells when safe.
- Keep task lists and checklist semantics.
- Do not change code fences or language tags.
- Do not modify exact examples, commands, config keys, or API payloads.

## Ambiguity Handling

If the source wording can mean more than one thing, do not guess. Use one of these patterns:

- "需确认：这里的『同步』是指实时同步，还是定时同步？"
- "需确认：这里的『用户』是指后台管理员，还是普通业务用户？"
- "需确认：失败后是自动重试，还是提示人工处理？"

## Final Tone

The final document should feel like a capable project member explaining the design clearly to a mixed business and IT audience:

- Clear
- Concrete
- Calm
- Accurate
- Easy to brief in a meeting
