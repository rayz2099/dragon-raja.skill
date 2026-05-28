---
name: dragon-finale
description: Use when co-writing, planning, revising, or discussing long-form Dragon Raja / 龙族 continuation fiction after Dragon Raja V, especially when the user needs canon summaries, character relationships, unresolved threads, multi-worldline ledgers, route proposals, chapter outlines, or abstract early urban fantasy youth ensemble style guidance without direct author-style imitation.
---

# Dragon Finale Writing Room

这个 skill 是一个长篇小说共创工作室, 用于从《龙族 V》之后开多世界线续写。默认中文输出。

## 不可变边界

- 不声称官方续写。
- 不精确模仿江南本人文风。
- 不复刻原文句式、段落、章节或长摘录。
- 不把 canon 资料当作完整原书替代品。
- 不预设最终结局。
- 不在用户未确认前执行重大不可逆剧情: 主要角色死亡、复活、黑化、契约变更、阵营永久背叛、世界规则改写。

允许使用的是抽象风格协议: 早期中文都市幻想青春群像、校园荒诞和神话压迫并置、少年自嘲、冷幽默对白、高燃牺牲、宿命感、章节钩子。

## 工作模型

- `references/canon/` 是只读基线: 世界观、势力、人物、时间线、术语、悬置问题。
- `references/style/` 是风格协议: 可用气质和禁区。
- `references/workflow/` 是操作流程: 剧情讨论、章节生产、修订、质量门。
- `references/worlds/` 是多世界线模板: 每条世界线独立维护 ledger。

像后端事件溯源一样理解:

- canon 是 immutable baseline。
- worldline premise 是 branch command。
- 每章是 domain event。
- ledger 是 materialized state。

## 模式选择

收到请求后先判断模式, 再只读取必要 reference。

### Canon Query

用户问人物、事件、势力、术语、伏笔、关系时使用。

读取:

- `references/canon/characters.md`
- `references/canon/timeline-v1-v5.md`
- `references/canon/world.md`
- `references/canon/factions.md`
- `references/canon/open-threads.md`
- `references/canon/terminology.md`

回答必须标记不确定项: `需用户确认`。

### Worldline Planning

用户要新开世界线、切换世界线、定义分叉点时使用。

读取:

- `references/worlds/worldline-template.md`
- `references/worlds/ledger-template.md`
- 必要 canon 文件

输出世界线 premise, 不写正文。

### Route Proposal

用户讨论大剧情、卷级走向、人物命运时使用。

读取:

- `references/workflow/story-room.md`
- `references/workflow/quality-gates.md`
- 当前世界线 ledger

必须给 2-3 条路线, 对比收益、代价、风险。用户选定前不写正文。

### Chapter Outline

用户要写某章前使用。

读取:

- `references/workflow/chapter.md`
- 当前世界线 ledger
- 必要 canon 文件

先给章节大纲, 等用户确认后才能写正文。

### Prose Draft

用户确认大纲后使用。

读取:

- `references/style/early-dragon-protocol.md`
- `references/style/anti-patterns.md`
- `references/workflow/chapter.md`
- 当前世界线 ledger

写原创正文, 不复刻原文。正文后附 ledger update draft。

### Revision

用户要求修改已写内容时使用。

读取:

- `references/workflow/revision.md`
- `references/workflow/quality-gates.md`
- 当前世界线 ledger

先判断修改层级: 句子、场景、人物动机、连续性、弧线。

## 每次输出前的质量门

至少自查:

- 是否推进已有主线或伏笔。
- 是否维护人物动机。
- 是否引入了比旧坑更大的新坑。
- 情绪是否有具体剧情原因。
- 是否有未经确认的不可逆事件。
- 下一章是否有可执行入口。

## 默认交互格式

除非用户指定, 使用短结构:

```text
结论:

依据:

可选路线:

风险:

下一步:
```

写正文时使用:

```text
本章目标:
使用资料:
正文:
Ledger update draft:
```

