# Post-fix verification — reference for the jsonld-validation-audit skill

Load triggers: a reported fix ("done for all languages", "deployed everywhere") is under test; one URL returns different JSON-LD block sets on two fetches; a new report arrives about versions previously signed off, or the root cause is a pipeline that can re-run

Reference file for the `jsonld-validation-audit` skill (CC BY 4.0 — Eoghan Henn and contributors). The core `SKILL.md` (the framing, enumeration, fetch and parse rules, the anti-patterns and the pre-flight) applies alongside this file.

## Phase 7 — Post-fix verification: cache-bust and sweep every locale

A "fixed for all languages" claim is verified per locale, against cache-busted origin output. Two failure shapes defeat an ordinary spot check, and both occur routinely.

**The deployment gate — whether it shipped, then when.** Shared rule — see `redirect-verification/SKILL.md` § Shared verification rules (deployment gate). The instance here: the cache-busted per-locale sweep below is live evidence, so it cannot answer whether the fix was deployed at all — resolve that first, and while it is open, hold the remediation list; any crawl export, cached report or previously fetched sample weighed against a "done for all languages" comment is dated against a deployment date pinned from evidence, while a cache-busted fetch made after that date needs no further dating.

**Failure shape 1 — mixed cache copies.** The same URL can return different JSON-LD block sets minutes apart, because a CDN or page cache is still serving pre-fix copies alongside fresh ones. A plain fetch may land on either. Before classifying any anomaly as real — a missing block, an extra block, an old property set — re-fetch with a cache-busting query parameter (for example `?cb=<timestamp>`) and compare. Only the cache-busted response is evidence about the current origin state.

Worked example. A page returns two `Recipe` blocks on one fetch and one on the next. The naive read is "intermittent duplication". The cache-busted fetch returns one block consistently, so the origin is fixed and the second block is a stale cached copy still in circulation. The finding to report is not "duplicate schema" but "fix is live at origin; stale copies still served — request a cache purge and re-check".

**Failure shape 2 — locale-lagging templates.** Fixes land on the major locales and miss the rest. Two common patterns, both invisible to a spot check on the main market:

- A block is present in every locale but incomplete in some — for example a `Recipe` with no `recipeInstructions` on some smaller-market versions, even though the steps are visibly rendered on the page.
- A block is missing entirely from one locale while every other version has it — for example one language version with no `HowTo` block at all where thirteen others carry one.

So: enumerate all versions from live hreflang, strict-parse every `ld+json` block on every version, cache-bust any anomaly, and only then classify. That per-locale sweep is sufficient for a component-emitted block; where the defect lives in an authored field, the verification population is the full page-type class per locale (Phase 1).

**Fixed is not immune — verification is not terminal where the root cause is a pipeline.** Where the defect is produced by a recurring process (translation, sync, import, a generative rewrite), a fix repairs the *instances* it touched, not the process that produced them, so a locale verified clean can be broken again the next time the pipeline runs over it, weeks after the sign-off. Two rules follow. On any new report, re-sweep the originally-affected versions even if they were signed off, rather than treating the earlier fix date as protection. And state in every report whether each finding is a **first occurrence or a regression** — the two carry different recommendations, since a regression is evidence that the pipeline defect was never closed.
