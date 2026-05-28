# Dragon Finale Writing Room

这是一个非官方 Codex skill, 用于《龙族 V》之后的同人结局续写、剧情规划、章节共创和修订。

这个仓库不是正文仓库, 而是一个写作工作室型 skill。它让 agent 在讨论可能的结局或续写时, 能稳定维护 canon 摘要、未回收伏笔、人物状态、多世界线 ledger、章节流程和质量门。

## 适用范围

- 查询 canon 摘要和人物关系。
- 规划《龙族 V》之后的新世界线。
- 为大剧情、角色命运、卷级路线提供 2-3 个方案。
- 输出章节大纲、原创正文草稿和修订建议。
- 通过 ledger 模板维护多世界线状态。
- 使用抽象的早期中文都市幻想青春群像风格协议。

## 边界

- 这不是官方续写。
- 不声称获得原作者、出版社或权利方授权。
- 不复制、复刻或近似改写原作受版权保护的正文。
- 不精确模仿江南本人文风。
- 只使用抽象风格特征、原创表达和用户确认过的剧情决策。

## 目录结构

```text
.agents/skills/dragon-finale/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── canon/
    ├── style/
    ├── workflow/
    └── worlds/
```

## 使用方式

将 `.agents/skills/dragon-finale` 作为 Codex skill 暴露或安装后, 直接提出《龙族》续写规划、canon 核对、路线设计、章节大纲或修订请求。

示例:

```text
从《龙族 V》之后创建一条新的续写世界线, 先整理分叉点、人物当前状态、待回收伏笔和 2-3 条剧情路线, 不要直接写正文。
```

## License

MIT。见 [LICENSE](LICENSE)。

MIT 只覆盖本仓库中的 skill 指令、笔记、模板和原创辅助材料。《Dragon Raja》/《龙族》及其角色、设定、原作文本等权利归各自权利方所有。
