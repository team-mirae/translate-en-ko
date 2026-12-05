# translate-en-ko

An [Agent Skill](https://agentskills.io) for translating between English and Korean in one of three tones.

| Tone | Korean register | English register |
|---|---|---|
| **Business Formal** | 하십시오체 (-입니다/-합니다), 당사·본인·금일·금년도·상기, 사업보고서 style | SEC filing / 10-K |
| **Business Daily** | -입니다/-합니다 for spoken text and headlines, -이다/-하다 for reports, 개조식 (-으로 판단됨) for bullets; YoY, 전년比, 美 allowed | Business brief / sell-side note |
| **Internet Casual** | 음슴체 (-임/-아님), ㅇㅇ/ㅇㅋ, internet vocabulary, addressed to a stranger, never 반말 | Casual internet English |

## Install

**Claude Code (plugin)**

```
/plugin marketplace add team-mirae/translate-en-ko
/plugin install translate-en-ko@translate-en-ko
```

**Any agent that reads Agent Skills** (Claude Code, Codex, Gemini CLI, Cursor, …)

```
npx skills add team-mirae/translate-en-ko
```

Or copy `skills/translate-en-ko/` into your agent's skills directory (e.g. `~/.claude/skills/`).

## Use

Ask for a translation and name the tone, or let the agent infer it:

```
[Business Daily] Translate: Q3 revenue beat consensus by 5%, driven by strong memory pricing.
→ 3분기 매출은 메모리 가격 강세에 힘입어 컨센서스를 5% 상회했다.

이거 캐주얼하게 영어로: ㅇㅇ 그거 국룰임 ㅋㅋ
→ yeah that's standard lol
```

When no tone is named and the source does not make it obvious, the skill uses Business Daily and says so.

## License

[CC0 1.0](LICENSE). No rights reserved.
