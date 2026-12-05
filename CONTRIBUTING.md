# Contributing

## Everything you contribute becomes public domain

This repository is released under [CC0 1.0](LICENSE). By opening a pull request you dedicate your contribution to the public domain, worldwide and irrevocably. That covers everything: rules, reference files, documentation, and **every example text and corpus**, in both languages.

Anyone may copy, modify, sell or train models on your contribution, with no attribution and no way to take it back. Before you submit, make sure that:

- You wrote the text yourself, or it is already in the public domain. Do not submit text copied from filings, articles, reports, posts or other translations you do not hold the rights to.
- It contains nothing confidential: no real internal reports, client material, unpublished figures or anything covered by an NDA.
- It contains no personal information about real people, including usernames and handles in casual examples.

If you are unsure whether you can give a text away, do not submit it. Write a new one in the same style instead.

## Who can contribute

We accept contributions only from people who are native speakers of both English and Korean, or who have equivalent proficiency in both. If you do not meet that bar, or want different rules, you are welcome to fork; see [INFO.md](INFO.md).

## What to send

- **Rule changes** go in the tone's file in `skills/translate-en-ko/references/`. Every rule change comes with an example that shows it, in both directions where it applies.
- **Example pairs** go in `skills/translate-en-ko/examples/<tone>/` as `<name>.en.md` and `<name>.ko.md`, named in lowercase kebab-case after the genre (e.g. `quarterly-earnings-brief`). Always add both halves together. Both must read as if a native writer of that register wrote them, not as a translation.
- **Tone names** (Business Formal, Business Daily, Internet Casual) are fixed. Propose new aliases in the table in `SKILL.md` instead.

Keep pull requests to one topic, and say in the description which tone and direction it affects.
