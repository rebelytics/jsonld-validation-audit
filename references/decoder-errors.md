# Decoder errors and source defects — reference for the jsonld-validation-audit skill

Load triggers: a strict parse fails and the failure must be mapped to its source defect; a block that parses carries a translated `@type`, garbled or duplicated keys, or typographic quotes

Reference file for the `jsonld-validation-audit` skill (CC BY 4.0 — Eoghan Henn and contributors). The core `SKILL.md` (the framing, enumeration, fetch and parse rules, the anti-patterns and the pre-flight) applies alongside this file.

## Phase 5 — Read the decoder error as a pointer to the source defect

The strict decoder's message and position localise the underlying template defect. Map them directly:

| Decoder error | Underlying defect in the source | Typical cause |
|---|---|---|
| `Invalid control character at: line N column M` | A raw newline (or tab) inside a JSON string value | Multi-line CMS field injected into the template without escaping |
| `Expecting ',' delimiter` | A string terminated early | An unescaped double quote inside a field value |
| `Expecting ',' or '}'` / `Expecting property name` | Structural break in the object | Truncated or conditionally-emitted fragment; unescaped character upstream |
| `Extra data` | Content after the JSON document ends | Two documents concatenated in one script tag, or stray template output |
| `Unexpected token '„'` — or any locale typographic quote (`„ " ” 」`) | Smart quotes substituted for the straight quotes JSON requires | An auto-translation pass ran over the JSON-LD source itself |

**Translation-pipeline corruption is its own defect class.** A typographic quote as the unexpected token means a generative or automated translation pass rewrote the block's *syntax*, not just its values — and the same pass typically translates schema keywords too (`"@type": "Person"` becoming a translated word). This is distinct from a CMS-escaping bug and has a different fix: exclude JSON-LD from the translation pipeline, or restrict it to translating values. Two consequences for the sweep. It can also present as garbled or duplicated keys rather than bad quotes, so a block that *parses* is not clear — inspect parsing blocks for translated `@type` values as well. And because the trigger is a batch, not a page, check the sibling locales that went through the same translation batch rather than the locales that happen to be nearby in the report.

Worked example. A search console report says "Missing ',' or '}'" for one URL. The strict parse returns `Expecting ',' delimiter: line 1 column 3000 (char 2999)`, and the snippet reads `..."description":"Fits a 10" pan..."`. The defect is the unescaped inch mark in a CMS description field. That is an escaping bug in the template's serialiser, so the correct next test is: how many other pages in this class have a double quote in that field? Sweeping the class answers it.

Note that the console's wording and the strict decoder's wording describe the same failure. Use the decoder message — it carries a position, the console message does not.
