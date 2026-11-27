# jsonld-validation-audit

Open-source skill that **validates JSON-LD / structured data at scale across every language and country version of a site, and verifies that a reported schema fix actually landed everywhere.** It validates an entire page-type class across all locales, using sitemap and hreflang enumeration plus raw-source fetching, and applies a strict verification discipline to any claim that a schema bug has been "fixed for all languages". The remediation end of the workflow lives in the published companion [schema-implementation](https://github.com/rebelytics/schema-implementation). Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When a search console or structured-data report shows a JSON-LD parse error ("Missing ',' or '}'", "Invalid JSON-LD", "Parsing error") and it is unclear whether one page or a whole template is broken; when the user asks to check schema across all locales, markets or domains; when a developer or client says a structured-data fix is "done for all languages"; when someone asks whether a Recipe / HowTo / Product / FAQ / Article block is present and valid sitewide; or when the request involves enumerating URLs from an XML sitemap index or hreflang set and parsing the ld+json on each. Also on "cache-busted check" and "spot check said it was fine".

## What this repo contains

- `SKILL.md` — the eight phases (frame the question, enumerate the population from live sources, fetch raw source, extract and parse strictly, read the decoder error, sweep the class and classify, post-fix verification, report per locale), the rules that bind even before a reference is loaded, the anti-patterns and the pre-flight verification, and the pointer list for the reference files.
- `references/enumeration.md` — keying page-type membership on a localised estate, and enumerating the templates for a sitewide claim.
- `references/decoder-errors.md` — the decoder-error → source-defect table, translation-pipeline corruption, and the worked example.
- `references/content-truth-checks.md` — the two checks no parser or validator makes: offer availability against the buy box, and a listing page's `ItemList` against its rendered items.
- `references/post-fix-verification.md` — the deployment-gate instance, mixed cache copies, locale-lagging templates, and why a fix is not immune when a pipeline can re-run.
- `references/reporting-follow-up.md` — the developer follow-up comment as a separate document from the report, and how to present a Search Console enhancement count.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/jsonld-validation-audit](https://github.com/rebelytics/jsonld-validation-audit).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
