# translate-en-ko

An Agent Skill for English ↔ Korean translation in three tones. `AGENTS.md` and `GEMINI.md` are symlinks to this file; edit only `CLAUDE.md`.

## Layout

```
skills/translate-en-ko/
  SKILL.md                     # entry point: direction, tone selection, translation rules, checklist
  references/
    business-formal.md         # 10-K / 사업보고서 register
    business-daily.md          # business brief register
    internet-casual.md         # 음슴체 community register
.claude-plugin/
  plugin.json                  # makes the repo installable as a Claude Code plugin
  marketplace.json             # single-plugin marketplace, installed from the GitHub repo
```

## Conventions

- `SKILL.md` stays short and tone-agnostic. Anything specific to one tone goes in that tone's reference file, so an agent loads only the tone it needs.
- Every reference file has the same sections in the same order: register description, Korean (Endings, Vocabulary, Never), English, Examples. Keep them parallel when editing.
- Examples are the spec. When you change a rule, add or update an example that shows it, in both directions where it applies.
- Korean examples must be natural text a native writer of that register would produce. If unsure, flag it in the PR rather than guessing.
- The tone names (Business Formal, Business Daily, Internet Casual) are the public interface. Do not rename them; add aliases in the `SKILL.md` table instead.
- Keep the skill `description` frontmatter under 1024 characters; it is what agents see before loading the skill.
- Internet Casual never uses 반말 toward the reader and never uses slurs. These are hard rules, not style preferences.

## License

CC0 1.0. Contributions are dedicated to the public domain.
