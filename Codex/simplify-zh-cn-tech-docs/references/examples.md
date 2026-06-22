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
