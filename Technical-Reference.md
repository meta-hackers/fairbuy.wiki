# Technical Reference

> Supporting design notes, not prerequisites for the hackathon journey or confirmed integrations. The current product decisions are in [Guided Shopping UX](Guided-Shopping-UX) and [Selection Logic](Selection-Logic). User requirements, including budget and logistics, are soft preferences, not exclusion rules.

## 1. Reusable user profile

With consent, store a default city, approximate location, preferred language/currency, transport options, maximum pickup travel time, and relevant preferences such as acceptance of used products. Allow the user to override any default for each request.

Do not require a full street address at registration. City/postcode or a coarse location is generally sufficient for discovery. Ask for a precise delivery address or travel origin only when required for availability, accurate shipping costs, or route estimates. Saving it should be optional, editable, deletable, and isolated to the account. A precise address is not needed by every connector and must not be sent indiscriminately to providers.

Application defaults are not observations: confirm that the stored location and constraints apply to the current request.

## 4. Curate supported sources

Maintain a registry of **supported sources**, not a promise of scam-free websites. Established marketplaces can still contain fraudulent sellers or misleading listings.

Each registry entry should describe:

- Country and delivery/service regions.
- Supported categories and source type: retailer, marketplace, restaurant or delivery platform.
- Permitted access method: official API, explicitly permitted retrieval, or user-provided listing.
- Currency, freshness policy, access status and known limitations.
- Required location precision and seller-level checks.

Use country-level sources plus city-level services, rather than duplicating national retailers per city. Check actual delivery coverage for each request. Do not bypass login, access restrictions or platform terms. Source registry inclusion does not prove an integration is available or implemented.

### Geographic pilot proposal

| City | Country | Candidate scope to validate |
|---|---|---|
| Milan | Italy | New/used electronics sources, local pickup and later food services |
| Santiago | Chile | Local retailers/marketplaces, delivery coverage and CLP pricing |
| Zürich | Switzerland | Swiss retailers/marketplaces, CHF pricing and local pickup |

These are proposed pilot locations, not a confirmed source inventory. Ricardo is a candidate Swiss marketplace, subject to permitted access and coverage checks. No other platform or shop is assumed integrated.

Start with one city and one category working end-to-end; teammates can validate the remaining city configurations in parallel. Maintain a small useful source directory, not an exhaustive list of every shop. Cross-border shopping, import duties and currency conversion are additional scope, not a hidden assumption.

## 5. Retrieve and normalize candidates

Represent each candidate using the exact model/variant, category attributes, condition, seller, item price, fees, shipping or pickup expenses, availability, warranty/returns, source URL and retrieval timestamp. Attach evidence to important fields and distinguish seller claims from independent verification.

Deduplicate the same listing. Group offers for an identical product separately from alternative products with different specifications. Do not compare incompatible variants as if they were the same item.

Missing values remain unknown. Model confidence is not proof. A promising candidate with unknown shipping cost or battery condition may require clarification, an explicit estimate/range, or placement in a separate needs-verification group.

## 7. Calculate comparable costs

**Known monetary cost = item price + mandatory fees + shipping or pickup expenses + required accessories.**

Show components and any missing amount. A subtotal is a lower bound, not a guaranteed final price. Treat uncertain repairs as a disclosed estimate/range rather than a precise invented charge. Use consistent currency and tax bases; disclose any conversion rate and timestamp.

Show travel time separately from money. Only monetize time if the user chooses a value of time, and count each component once. Distinguish delivery from pickup scenarios to avoid charging both alternatives together.


## Other categories

The platform is category-agnostic. Flights, food delivery and multi-city pilots are exploration topics, not part of the current tech-focused demo commitment. Category-specific safety and availability facts must not be presented as verified merely because a product has a high preference score.
