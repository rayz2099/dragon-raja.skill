# Dragon Finale Writing Room

An unofficial Codex skill for planning, co-writing, and revising fan-made continuation fiction after *Dragon Raja V* / 《龙族 V》.

This repository is for a writing-room style skill. It helps an agent keep canon notes, unresolved plot threads, character state, worldline ledgers, chapter workflows, and quality gates organized while discussing a possible ending or continuation.

## Scope

- Canon summaries and relationship lookup.
- Post-*Dragon Raja V* worldline planning.
- Route proposals for major plot arcs and character outcomes.
- Chapter outlines, original draft generation, and revision passes.
- Multi-worldline state tracking through ledger templates.
- Abstract early urban fantasy youth-ensemble style guidance.

## Boundaries

- This is not an official continuation.
- It must not claim endorsement by the original author, publisher, or rights holders.
- It must not copy, reproduce, or closely imitate original copyrighted prose.
- It must not precisely imitate Jiang Nan's personal writing style.
- It should use only abstract style traits, original wording, and user-approved plot decisions.

## Structure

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

## Usage

Install or expose `.agents/skills/dragon-finale` as a Codex skill, then ask for Dragon Raja continuation planning, canon checks, route proposals, chapter outlines, or revision work.

Example:

```text
从《龙族 V》之后创建一条新的续写世界线, 先整理分叉点、人物当前状态、待回收伏笔和 2-3 条剧情路线, 不要直接写正文。
```

## License

MIT. See [LICENSE](LICENSE).

The MIT license applies only to this repository's skill instructions, notes, templates, and original supporting material. *Dragon Raja* / 《龙族》 and related characters, settings, and original source material remain the property of their respective rights holders.
