# Content-truth checks — reference for the jsonld-validation-audit skill

Load triggers: the swept or sampled pages include product pages (offer availability); the swept or sampled pages include listing pages (`ItemList`)

Reference file for the `jsonld-validation-audit` skill (CC BY 4.0 — Eoghan Henn and contributors). The core `SKILL.md` (the framing, enumeration, fetch and parse rules, the anti-patterns and the pre-flight) applies alongside this file.

## Phase 6 — Sweep the class and classify: valid is not true

**Valid is not true: two checks that no parser, validator or Search Console report makes.** A block can parse strictly, pass every validator and still state something the page contradicts. Run both over the sampled pages and report each as a rate against the sample:

- **Offer availability against the buy box.** For every sampled product page, compare `offers.availability` with the visible buy-box text and, where a merchant feed exists, with the feed's availability column. The failure shape: a markup migration collapses a multi-state availability mapping (in stock, backorder, pre-order, sold out) into in-stock-or-not, so the markup says OutOfStock on most product pages while the page sells the item — and the feed, which keeps the full mapping, disagrees with the markup.
- **A listing page's `ItemList` against the items it renders.** For every sampled listing page, compare the identifiers in its `ItemList` (URL, GTIN) with those present in the HTML outside the JSON-LD. A list built from a different query than the grid carries items the page does not show, some without a `name` ("Missing field 'name'" is the one symptom Search Console does report).
