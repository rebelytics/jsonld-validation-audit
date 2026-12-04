---
name: jsonld-validation-audit
description: "Validate JSON-LD / structured data at scale across every language and country version of a site, and verify that a reported schema fix actually landed everywhere. Load this skill when a search console or structured-data report shows a JSON-LD parse error (\"Missing ',' or '}'\", \"Invalid JSON-LD\", \"Parsing error\") and it is unclear whether one page or a whole template is broken; when the user asks to check schema across all locales, markets or domains; when a developer or client says a structured-data fix is \"done for all languages\"; when someone asks whether a Recipe / HowTo / Product / FAQ / Article block is present and valid sitewide; or when the request involves enumerating URLs from an XML sitemap index or hreflang set and parsing the ld+json on each. Also trigger on \"cache-busted check\" and \"spot check said it was fine\"."
license: CC-BY-4.0
metadata:
  author: Eoghan Henn and contributors
  source: https://github.com/rebelytics/jsonld-validation-audit
  version: "1.0.1"
  core_max_lines: "197"
---

# JSON-LD Validation Audit

This skill validates JSON-LD structured data across an entire page-type class and every language or country version of a site, using sitemap and hreflang enumeration plus raw-source fetching, and applies a strict verification discipline to any claim that a schema bug has been "fixed for all languages".

**Companion skills:** this audit terminates in a report; the remediation end of the workflow lives in the published companion `schema-implementation` (https://github.com/rebelytics/schema-implementation). When a finding needs a developer-ready fix ticket, load that skill's Phase 3 (ticket structure, ticket-writing rules, pre-flight). It also holds verification disciplines this skill does not: parser-relativity (Google parses leniently where strict RFC 8259 consumers do not — name the failing parser), CDATA wrapper corruption, the dynamic-render multi-sample rule for fields that vary per fetch, and reconciliation of GSC error counts against a live crawl. The shared verification rules this skill cites by name — emitter classification and the deployment gate — live in the published companion `redirect-verification` (https://github.com/rebelytics/redirect-verification), § Shared verification rules.

## Reference files — load on demand

Each pointer names its trigger. These loads are mandatory steps: when an episode fires, load the file before doing the work — never improvise the episode from this core file. If you notice an episode was handled without its reference loaded, log an observation. Each reference file's line ceiling: `references/ceilings.txt`.

- `references/enumeration.md` — keying page-type membership on a localised estate, and enumerating the templates for a sitewide claim (Phase 2). **Load before filtering a page type out of a sitemap on a site whose URL paths are translated or market-specific, and before verifying any sitewide claim (a parent ticket, an "on every page" rule).**
- `references/decoder-errors.md` — the decoder-error → source-defect table, translation-pipeline corruption, and the worked example (Phase 5). **Load before interpreting any strict-parse failure, and whenever a parsing block carries a translated `@type` or garbled keys.**
- `references/content-truth-checks.md` — the two checks no parser or validator makes: offer availability against the buy box, and a listing page's `ItemList` against its rendered items (Phase 6). **Load whenever the swept or sampled pages include product pages or listing pages.**
- `references/post-fix-verification.md` — the deployment-gate instance, mixed cache copies, locale-lagging templates, and why a fix is not immune when a pipeline can re-run (Phase 7). **Load before verifying any reported fix, whenever one URL returns different block sets on two fetches, and on any new report about versions previously signed off.**
- `references/reporting-follow-up.md` — the developer follow-up comment as a separate document from the report, and how to present a Search Console enhancement count (Phase 8). **Load before drafting a follow-up comment on a developer's ticket, and whenever a Search Console enhancement count appears in the evidence or the deliverable.**

## Phase 1 — Frame the question before fetching anything

Every audit answers one of two questions. Decide which, because they enumerate different populations.

- **Diagnosis:** "One URL is reported broken — is this a stale one-off, a bad content instance, or a template bug?" Population = the whole page-type class, in every locale.
- **Verification:** "A fix was reported as deployed — did it land everywhere?" Population = every language/country version of the affected URLs.

Never answer either question from a single URL. A single-URL check cannot distinguish an instance error from a template error, and cannot detect a locale that lagged the deploy.

**Classify the emitter before sizing the population.** Shared rule — see `redirect-verification/SKILL.md` § Shared verification rules (emitter classification). The instance here: a block or property generated by the template or serialiser is component-emitted, one page per locale × template answers for it, and the failure shapes in Phase 7 are the ones to expect; a value a person typed into a document or into one of its translations (a description, a step list, a pasted identifier) is authored, and its population is the whole page-type class from the sitemap in every locale — not one page's hreflang set — with per-locale counts in the report.

**A client-reported discrepancy is an audit trigger, not a question to answer directly.** When a client or stakeholder says "the markup differs between these two versions" — different property counts across domains, a value present in one locale and not another — that observation is a sample of size one from an unaudited population. Sweep the full population *before* replying, never from the instance they happened to notice. The sweep costs minutes and routinely finds that the reported deviation is one of several: a partial rollout that missed a version, an unspecced addition present everywhere, a later improvement that superseded the original spec. Answering from the noticed instance concedes the scope of the conversation to whoever noticed it and leaves the adjacent deviations to be discovered the same way.

### Small scope is in scope — where the boundary lies

A verification covering one page, a handful of URLs, or a single reported fix is **inside** this skill, not below it. There is no lower size bound. The failure this skill exists to prevent — declaring a fix landed when it landed on some versions and not others — is at its most likely in exactly the small, "obviously simple" check that gets run informally. If the task is "did this schema fix land", load this skill regardless of URL count.

The reason to say this explicitly: general-purpose conversational defaults carry a partial version of the same methodology (fetch raw HTML, parse strictly, do not trust a single sample). That overlap makes it easy for a small case to be absorbed by the general guidance and for the specialised discipline — cache-busting, per-locale enumeration, presence-vs-validity separation, positive controls — to be silently skipped. Overlap is not a reason to skip the load; it is the mechanism by which the skip goes unnoticed.

**Minimum procedure for a one-page or handful-of-pages check.** This is the cheap in-skill path — it is short, but it is not a different method:

1. State the claim under test in one line ("the HowTo fix is live on all language versions of page X").
2. Enumerate the versions from the live page's hreflang set, not from the requester's list. Report the count.
3. Fetch raw HTML with an explicit desktop UA, cache-busted from the start (`?cb=<timestamp>`) — for a handful of URLs there is no reason to fetch twice.
4. Extract **every** `ld+json` block and strict-parse each. Record presence and validity separately.
5. Include one positive control: a version or page known to be correct, so an all-fail result can be distinguished from a broken fetch.
6. Report per locale with the denominator, and answer the claim explicitly.

Steps 2–6 cost one script and a few seconds of runtime. Skipping them because the scope is small is how a partial deploy gets signed off.

## Phase 2 — Enumerate the population from live sources

Enumerate from the site itself, never from memory, a previous session, a client dossier, or an assumed locale list.

**For a page-type class:** walk the XML sitemap index. Pull the index, list child sitemaps, and identify the ones carrying the page type and locale in question. Extract `<loc>` values. Sitemap segmentation usually mirrors template and locale boundaries, which is exactly the axis the audit needs.

**On a localised estate, key page-type membership to a locale-invariant signal — a body class, a dataLayer page-type value, a template identifier — never the URL path alone; for a sitewide claim, enumerate the templates from the global navigation, footer and sitemap index, never from the page types the tickets name. Load `references/enumeration.md` for both.**

**For the locale set of a specific page:** fetch one live version and read its `hreflang` annotations. The live hreflang set is the authoritative list of language/domain versions. Count them and state the count in the report — if the page declares 20 versions, the audit covers 20, not "the main ones".

If the sitemap index and the hreflang set disagree, treat that as a finding in its own right, not as noise to resolve silently.

**Check the population's size before deciding how much of it to look at.** Once the population is enumerated, compare it against the chunking limits in Phase 3. If the whole class fits within a few chunks — tens to low hundreds of URLs — fetch all of it and skip sampling entirely; a full sweep at that size costs seconds. Sample only when the population genuinely exceeds what can be swept, and then say so. Sampling is a concession to cost, and when the cost is near zero the concession buys nothing while importing sampling error into a finding that will be presented as fact: a 3-page sample that finds one empty `description` where the full set of about 400 has 250, turning "one defect" into "a template-wide rule"; a 6-locale sample of an Organization `sameAs` that finds one malformed value where all 40 locales hold two, each on a different network. The instinct to sample fires long before the arithmetic that would justify it. Either way, the report states the actual denominator — and where a sample was used, it says so explicitly, rather than reporting the sampled count as if it were the population.

## Phase 3 — Fetch raw source, with a desktop user agent

The audit needs the raw server HTML, including the complete `<head>`. Use a sandbox shell fetch with an explicit desktop user agent. Do not use a fetching tool that converts pages to markdown or returns a summarised rendition — those strip or truncate `<head>`, and JSON-LD frequently lives there. Do not reason from a rendered DOM snapshot when the question is what the server emits.

Practical constraints to respect:

- Set an explicit desktop UA string. Mobile or default-agent responses can differ in template and in the blocks emitted.
- Sandbox calls have a wall-clock cap (commonly around 45 seconds). Chunk the sweep at roughly 200 URLs per call and run chunks sequentially, or fewer per chunk if the site is slow.
- Fetch concurrently within a chunk, but keep concurrency polite enough not to look like an attack.
- Record the HTTP status and final URL per fetch. A redirect or a 404 is an audit result, not a fetch failure to discard.

## Phase 4 — Extract every block and parse it strictly

For each page, regex-extract every `<script type="application/ld+json">` block — all of them, not just the first. Then parse each block with a strict JSON parser (`json.loads` or equivalent). Strict parsing is the point: a lenient parser or a schema testing tool that repairs input will hide the exact defect that the search engine's parser trips over.

For every block, record:

- Page URL, locale, block index on the page
- Parse result: OK or error
- On error: the exception message, the character position, and a source snippet around that position (roughly 80 characters either side)
- On success: the top-level `@type` values present

Capturing the block **set** per page matters as much as validity. "All blocks parse" plus "the HowTo block is missing entirely" is still a failure.

Every count in the report — blocks per page, pages failing, elements matched — must come from parsing, never from counting raw substring occurrences in the source. A substring frequency and a parsed node count answer different questions and routinely differ by an order of magnitude, because the same characters recur inside attributes, class names and script payloads — and the recipient will read the number as measuring the thing under discussion, not the thing that was easy to measure. The regex here only *locates* the script blocks; the parsed results are what gets counted and reported.

## Phase 5 — Read the decoder error as a pointer to the source defect

The strict decoder's message and position localise the underlying template defect; a typographic quote as the unexpected token is translation-pipeline corruption, a defect class of its own with its own fix. **Load `references/decoder-errors.md` before mapping any parse failure to its source defect.**

## Phase 6 — Sweep the class and classify

Run the parse across the whole enumerated population, then classify each failure:

- **Template bug:** the failure reproduces on many pages of the class, independent of the individual content. Fix belongs in the template/serialiser.
- **Content-instance bug:** the failure appears only on pages whose content contains a specific character or pattern. Still a template escaping bug in most cases, but the trigger is data-dependent — report the trigger explicitly.
- **Locale-scoped bug:** the failure follows locale boundaries, not content. Points at a per-locale template version, a translation pipeline, or a partial deploy.
- **Stale / one-off:** the reported URL fails in the report but passes on live cache-busted fetch, and no sibling page fails. Note it as resolved-or-stale and say what evidence supports that.

Report the denominator every time: "10 of 200 pages in this class fail, all 10 containing a double quote in the short description" is actionable. "Some pages fail" is not.

**Valid is not true:** a block can parse strictly and still state something the page contradicts. **Where the pages include product or listing pages, load `references/content-truth-checks.md` and run both checks it holds, reported as rates against the sample.**

## Phase 7 — Post-fix verification: cache-bust and sweep every locale

A "fixed for all languages" claim is verified per locale, against cache-busted origin output. **Load `references/post-fix-verification.md` before verifying any reported fix.** Rules it holds that bind even without it: the deployment gate (whether it shipped, then when) applies to cache-busted live evidence too; no anomaly — a missing, extra or old block — is classified before a cache-busted re-fetch; where a pipeline can re-run over the source, previously fixed versions are re-swept and every finding is labelled a first occurrence or a regression.

## Phase 8 — Report per locale, never per item

The reporting unit is the locale (or locale × page-type), because that is the unit the fix lands on and the unit that lags. A per-item summary hides exactly the distribution the audit exists to expose.

Deliver a matrix: rows = locale/domain version, columns = the checks (block present, parses strictly, required properties present, cache-busted confirmation). Then state, in one line each: how many versions were enumerated and from where, how many pass, which fail and how, and which findings were confirmed cache-busted.

Worked example of the reporting shape:

```
Page: /<path>  —  20 versions declared in hreflang, 20 checked (cache-busted)

Locale   HowTo block   Parses   recipeInstructions   Verdict
xx-1     yes           yes      yes                  pass
xx-2     yes           yes      no                   FAIL — steps rendered, not in JSON-LD
xx-3     no            n/a      n/a                  FAIL — block absent entirely
...
Result: 15/20 pass. Fix did not reach 5 versions. Not "fixed for all languages".
```

State the claim being tested and the verdict on it in the first line of the summary. If the developer said "all languages", the report says whether that is true, with the count.

**Before a follow-up comment on a developer's ticket, or when a Search Console enhancement count is in play, load `references/reporting-follow-up.md`:** the comment carries only the ask and one verified live URL per example, never the report's matrix; a Search Console count is labelled as items currently visible to Google, never quoted as a rate.

## Anti-patterns

- **Spot-checking one locale and declaring the class fixed.** The single most common way a correct-looking check lies.
- **Sampling an authored field as if it were template-emitted.** One page's locale versions say nothing about the other documents in the class when the value was typed per document; enumerate the class.
- **Trusting an uncached-status-unknown fetch.** Any anomaly not re-checked with a cache-busting parameter is unclassified, not confirmed.
- **Sampling a population that could have been swept whole.** When the class fits within the chunking limits, a sample buys nothing and imports sampling error into a finding presented as fact; check the size first.
- **Enumerating a page type by URL path on a localised estate.** The path is translated content, and a locale whose vocabulary differs looks identical to one that lacks the page type; key membership to a body class or template identifier and use the path only as a candidate filter.
- **Taking the locale list from a dossier, a previous session, or the user's memory.** Use live hreflang or the live sitemap index. Locale sets change.
- **Sampling a sitewide claim by the page types the tickets name.** The templates no ticket mentions are where unspecced output survives; enumerate them from the global navigation, the footer and the sitemap index (Phase 2).
- **Using a markdown-converting fetch tool.** It loses the `<head>`, which is where the JSON-LD often is, and the audit silently reports false absences.
- **Using a lenient parser or a repairing validator as the primary check.** It masks the exact defect. Use a strict parser first; a structured-data testing tool is a secondary cross-check, not the evidence.
- **Parsing only the first `ld+json` block per page.** Duplicate and conflicting blocks are a core finding.
- **Reporting "some pages are broken" without a denominator, or per item rather than per locale.**
- **Quoting a Search Console enhancement count as a prevalence rate.** The report counts what Google currently holds, not the class; it discovers the defect and confirms the re-crawl, and the live sweep measures the rate.
- **Counting substring occurrences and reporting them as element or block counts.** Parsed nodes and raw string hits differ by an order of magnitude; only the parsed count answers the question being asked.
- **Answering a client-reported discrepancy from the instance the client noticed.** Their observation is a sample of size one; the reply should carry the swept population's verdict, not theirs.
- **Treating a verified fix as permanent.** Where a pipeline can re-run over the source, "fixed in July" protects nothing in September.
- **Dating the fix from a "done" comment, or skipping "was it deployed at all" because the sweep was live.** Both break the deployment gate (Phase 7, shared rule).
- **Firing thousands of URLs in one sandbox call.** It hits the wall-clock cap and returns partial results that look like passes. Chunk.
- **Treating a missing block as a parse pass.** Presence and validity are separate checks; report both.

## Pre-flight verification

Run this against the draft output before delivering. Every box must be ticked or explicitly explained in the report.

- [ ] The question is stated: diagnosis (is this template-wide?) or verification (did the fix land everywhere?).
- [ ] The population was enumerated from a live source — XML sitemap index and/or live hreflang — not from memory, a dossier, or a prior session.
- [ ] Where the claim is sitewide (a parent ticket, an "on every page" rule), the page types were enumerated from the site's global navigation and footer per locale plus the sitemap index — not from the page types the tickets or the spec name — and every template no ticket covers was checked for the sitewide entities and for extra blocks outside the `@graph`; the report names the templates and their source.
- [ ] The emitter was classified before the population was sized (shared rule — emitter classification): component-emitted (template) blocks swept per locale × template; content-emitted (authored) fields swept across the full page-type class per locale, with per-locale counts in the report.
- [ ] The population's size was checked against the chunking limits before any sampling decision; a population that fit was swept whole, and where a sample was used the report says so and states the actual denominator rather than the sampled count.
- [ ] On a localised estate, page-type membership was keyed to a locale-invariant signal (body class, dataLayer page type, template identifier), with the URL path used only as a candidate filter; any locale returning none for an expected page type was re-checked for a differing path vocabulary.
- [ ] The number of locale/domain versions found is stated in the report, and the number checked equals it.
- [ ] Fetches used raw HTML with an explicit desktop user agent; no markdown-converting or summarising fetch tool was used as evidence.
- [ ] Every `application/ld+json` block on every page was extracted, not just the first.
- [ ] Every block was parsed with a strict JSON parser; no repairing validator was used as the primary evidence.
- [ ] Each parse failure is reported with its decoder message, character position, and a source snippet.
- [ ] Each failure is mapped to a probable source defect (unescaped quote, raw newline, truncated fragment) rather than left as a bare error string.
- [ ] Block presence and block validity are reported as separate checks; a missing expected block is reported as a failure.
- [ ] Every anomaly — missing, extra, or contradictory blocks — was re-fetched with a cache-busting parameter before being classified, and the report says so.
- [ ] Findings are classified as template bug, content-instance bug, locale-scoped bug, or stale/one-off, with the evidence for the classification.
- [ ] Results are presented per locale (matrix), with a denominator, not as a per-item list or an aggregate pass rate.
- [ ] Any Search Console enhancement count in the report is labelled as "items currently visible to Google", not quoted as a rate; the prevalence figure comes from the live sweep against its stated denominator, and both numbers are presented as what they are.
- [ ] If a "fixed for all languages / everywhere" claim was under test, the report answers it explicitly with a count, and does not soften a partial result into a pass.
- [ ] Large sweeps were chunked within the sandbox time cap, and any chunk that timed out or returned partial results is flagged rather than counted as passing.
- [ ] Non-200 responses and redirects are reported as results, not silently dropped.
- [ ] Product pages: `offers.availability` was compared with the buy box (and the merchant feed where one exists); listing pages: `ItemList` identifiers were compared with the rendered items — both reported as rates against the sample.
- [ ] Every count in the report came from parsed nodes, not raw substring occurrences.
- [ ] Where a fix was under test, the deployment gate (shared rule — `redirect-verification/SKILL.md` § Shared verification rules) was passed: **whether** it shipped at all is resolved or stated in the report's opening line with no causal reading and the remediation list withheld — cache-busted live evidence does not exempt it — and any dated evidence (a crawl export, a cached report) was dated against a deployment date sourced from evidence, with each source named.
- [ ] Where a client or stakeholder reported a cross-instance discrepancy, the full population was swept before the reply was drafted, and the reply states the swept scope.
- [ ] Where the root cause is a pipeline that can re-run (translation, sync, import), previously-fixed versions were re-swept, and every finding is labelled as a first occurrence or a regression.

## Feedback on this skill

If the user has methodology feedback, offer to draft a report for https://github.com/rebelytics/jsonld-validation-audit; before drafting, search that repository's open and closed issues and pull requests for the same problem, and read its CONTRIBUTING file for how the maintainer takes reports. If the problem is the agent not following the skill's rules, acknowledge and correct it instead.

JSON-LD Validation Audit: Eoghan Henn and contributors | CC BY 4.0
