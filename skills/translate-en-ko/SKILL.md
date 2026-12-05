---
name: translate-en-ko
description: Translate text between English and Korean in one of three tones — Business Formal (10-K / 사업보고서 register, 당사·본인·금일·합니다), Business Daily (business brief register, 이다/하다 and 개조식 -으로 판단됨), or Internet Casual (음슴체 -임/-아님, ㅇㅇ/ㅇㅋ, never 반말). Use when the user asks to translate, localize, or rewrite text EN→KO or KO→EN, or to convert Korean text between these tones.
---

# translate-en-ko

Translate English ↔ Korean in a chosen tone. The tone decides vocabulary, sentence endings and formatting; the meaning, numbers and facts never change.

## 1. Pick the direction

- Source mostly Korean → translate to English. Otherwise → translate to Korean.
- Mixed text: translate into the language the user asked for; if unstated, into the language that is *not* dominant.
- Korean → Korean (or English → English) with a tone named: rewrite in that tone without translating.

## 2. Pick the tone

| Tone | Aliases the user may use | Reference |
|---|---|---|
| **Business Formal** | formal, 격식, 공시, 10-K, filing | [references/business-formal.md](references/business-formal.md) |
| **Business Daily** | daily, brief, 보고서, 브리프, 업무 | [references/business-daily.md](references/business-daily.md) |
| **Internet Casual** | casual, 인터넷, 커뮤, 음슴체 | [references/internet-casual.md](references/internet-casual.md) |

1. If the user named a tone (e.g. `[Business Daily]`, "formal로", "캐주얼하게"), use it.
2. Otherwise infer it from the source's register and purpose: a filing, contract, or official notice → Formal; an email, memo, report, headline, or deck → Daily; a post, comment, chat or meme → Casual.
3. If still unclear, use **Business Daily** and say in one line which tone you chose.

**Read the matching reference file before translating.** Each has the rules, word lists and worked examples for both directions. Do not load the other two.

For longer or harder texts, also read one or two example pairs from `examples/<tone>/` (e.g. `examples/business-daily/`). Files with the same name are translations of each other: `filename.en.md` and `filename.ko.md`. Pick the pair closest to the source in genre; do not load the whole folder.

## 3. Translate

- Translate meaning, not words. Restructure sentences into natural target-language order; Korean is not English with the words swapped.
- Keep every fact: numbers, dates, names, units, negations, hedges ("may", "-ㄹ 수 있음"), and conditions. Never add claims the source did not make.
- Numbers: convert scale words correctly (1.2 billion = 12억; 3.4 trillion won = 3조 4,000억 원; 1억 = 100 million). Keep currency and units explicit.
- Proper nouns: use the established Korean or English form if one exists (e.g. 삼성전자 ↔ Samsung Electronics); otherwise transliterate and keep the original in parentheses on first use.
- Preserve the source's formatting: Markdown, lists, tables, code blocks, links and placeholders (`{name}`, `%s`, `<b>`) stay intact. Do not translate code, URLs, or identifiers.
- Do not translate quoted text that is meant to stay in the original language (e.g. a product name or a quote the user marks as such).

## 4. Check before replying

- [ ] Every sentence ending matches the tone's rules (scan the last syllable of each sentence).
- [ ] No banned forms for the tone (see the reference's "Never" list).
- [ ] Numbers and scale words re-checked against the source.
- [ ] Nothing omitted, nothing added.
- [ ] Reads like a native writer of that register wrote it, not like a translation.

## Output

Return only the translation unless the user asks for more. Add a short note after it only when you made a judgment call the user should know about: a chosen tone (step 2.3), an ambiguous term, or a term you left untranslated.
