# Pain Points, Opportunities and Integrations to Explore

> Planning notes from Alberto, 2026-10-27. These are risks, opportunities and investigation candidates, not implemented features or verified API coverage. Provider access, terms, geographic coverage and commercial conditions still need validation.

> **Supporting investigations, not core flow requirements.** Product behaviour follows the [29 October flow](Guided-Shopping-UX); all user requirements are soft preferences and discovery uses TopK. See [Reference and Backlog](Reference-and-Backlog).

## Pain points

### 1. Scraping is not always permitted

Retailer discovery cannot assume unrestricted scraping. Check terms, permitted access methods, authentication requirements, rate limits and data reuse conditions for each source. Prefer authorized APIs, feeds and user-submitted listings where appropriate. A publicly readable page or search result is not permission to retrieve and republish all its contents. Record unavailable sources and partial coverage instead of promising a complete market search.

### 2. Do we need a verified seller directory by country?

Proposed answer: maintain a curated source registry by country, category and delivery region, with seller checks separate from platform reputation. A reputable marketplace can host unreliable sellers; directory inclusion is not a guarantee of safety.

For each source, record permitted access, API/feed availability, supported country/currency, delivery coverage, provenance, last review and known limitations. For individual sellers, capture available identity, warranty/returns and marketplace reputation evidence. Begin with a small validated directory for the pilot country rather than an exhaustive worldwide list.

See [[Product Selection Logic|Selection-Logic]] for the existing supported-source registry proposal.

### 3. Limited dependable live sources

**Working hypothesis to validate:** eBay Browse API may be the strongest initial structured live source, supplemented by web search. Do not state that it is the only solid live source until alternatives have been assessed.

The proposed Swiss marketplace identifier is **`EBAY_CH`**, but its existence and support for Browse API operations must be verified against current official documentation. Country delivery filters and Swiss-facing marketplace coverage are separate questions from the existence of a marketplace identifier. Confirm production access, search coverage, destination filtering, currency, shipping information and applicable usage requirements before committing to this route.

Web search helps discover pages and sellers, but snippets are not a reliable live inventory or final-price feed. Verify decisive details at an authorized source and show retrieval timestamps.

## Opportunities

### Image-based product discovery using Meta models

Let the user submit a photo or screenshot. Explore Meta multimodal models for identifying category, visible branding, model clues and specifications, then turn those clues into a structured search request. Show uncertainty and ask for confirmation before treating an inferred model as exact. Images alone cannot establish internal components, authenticity, condition or current price. Validate model access, supported image inputs and privacy before implementation.

## Areas to expand

### Deterministic decision engine

Use AI for interpretation, clarification and evidence extraction. Keep variant matching, arithmetic, delivered-cost comparisons and soft-preference scoring reproducible and explainable. Version rules and evaluations so a user can see why feedback changed the results. Unknown data must remain unknown; a high match score must not conceal a mismatch. User requirements are soft preferences, not exclusion rules.

### Search again after a product is dismissed

A dismissal with explicit feedback should update the current request and may trigger a bounded new search for better alternatives. Do not simply reorder an unchanged shortlist when updated preferences justify retrieval. Avoid repeating dismissed products within the request; allow Undo and preference editing. Debounce repeated actions, reuse fresh results and respect provider limits. The Learn modal requires a listed or free-text reason to complete dismissal. Cancelling leaves the product undiscarded.

### Background discovery and price monitoring

Explore opt-in background runs to detect price changes and find additional sellers for saved searches or selected products. Define cadence, expiry, cancellation, notification thresholds and a per-user request/cost budget. Compare the same variant and condition, preserve price history with timestamps, and separate genuine price changes from shipping, stock, currency or configuration changes. Newly discovered sellers require the same access and reliability checks as existing sources. This is a proposed product capability, not an active scheduled job.

## Candidate services and APIs

| Candidate | Potential role | Validation needed |
|---|---|---|
| Open Icecat | Structured computer/product specifications and normalization | Catalog coverage, identifiers, language, licensing, access and freshness; specifications are not live retailer offers |
| Brave Search API | Web discovery of product pages and additional sellers | API access, pricing/quotas, country/language controls, result freshness and permitted downstream use; not a guaranteed live-price feed |
| eBay Browse API | Structured marketplace item search and offer retrieval | Current supported marketplace IDs, especially the proposed `EBAY_CH`; production eligibility, delivery filtering, fees/shipping, condition and usage terms |
| Shopify Catalog | Investigate a catalog/discovery route for merchant products | Identify the exact Shopify offering and documentation; establish eligibility, merchant authorization, geographic reach and whether cross-store discovery is actually supported. Do not assume arbitrary store access |
| Best Buy Products API | Potential structured electronics catalog and product data | Current availability, credentials, terms, geographic relevance, stock/price freshness and shipping coverage; do not assume Swiss-market coverage |

No service in this list is asserted to be integrated, free, approved for purchase or currently accessible. Open Icecat is a specification source candidate; Brave is a discovery candidate; offer sources still need separate validation.

## Extensions with Crawlora

Explore possible FairBuy extensions using **Crawlora**. This is an investigation item requested by Alberto, not a confirmed integration or an assertion about Crawlora's capabilities.

Potential use cases to assess:

- Extend supported-source discovery and retrieval of product information where access is permitted.
- Feed normalized product and offer evidence into the existing deterministic comparison engine.
- Support feedback-triggered searches and opt-in price/new-seller monitoring, if suitable capabilities are available.

Before choosing an implementation, identify the exact project/service and official documentation; verify APIs or extension mechanisms, supported sources, licensing, privacy, costs, rate limits and maintenance status. Assess these use cases against actual capabilities rather than assuming support. Crawlora would not remove source-specific access restrictions or the need to verify sellers and prices.

## Suggested investigation order

1. Choose the pilot country and define the minimum seller/source registry.
2. Verify eBay Browse access and supported marketplace/delivery behaviour, including the `EBAY_CH` question.
3. Assess Brave discovery and Open Icecat specification coverage using a small gaming-PC sample.
4. Investigate the exact Shopify Catalog offering and Best Buy API suitability for the target geography.
5. Connect validated evidence to the deterministic engine and feedback-triggered search loop.
6. Consider opt-in monitoring only once product matching, source access and freshness rules are reliable.

See [[Guided Shopping UX|Guided-Shopping-UX]], [[Product Selection Logic|Selection-Logic]] and [[Architecture]].
