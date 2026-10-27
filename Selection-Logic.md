# Product Selection Logic

> Proposed decision process, not an implemented system. AI helps clarify needs and extract evidence; deterministic rules enforce constraints and calculate comparisons. The user makes the final purchase decision.

## End-to-end flow

```mermaid
flowchart TD
    Profile[Reusable profile] --> Request[Structured shopping request]
    Request --> Questions[Targeted clarification]
    Questions --> Sources[Select supported sources]
    Sources --> Collect[Collect and normalize candidates]
    Collect --> Filter[Apply hard constraints]
    Filter --> Rank[Compare feasible options]
    Rank --> Explain[Explain recommendations and uncertainty]
    Explain --> User[User reviews and decides]
```

## 1. Reusable user profile

With consent, store a default city, approximate location, preferred language/currency, transport options, maximum pickup travel time, and relevant preferences such as acceptance of used products. Allow the user to override any default for each request.

Do not require a full street address at registration. City/postcode or a coarse location is generally sufficient for discovery. Ask for a precise delivery address or travel origin only when required for availability, accurate shipping costs, or route estimates. Saving it should be optional, editable, deletable, and isolated to the account. A precise address is not needed by every connector and must not be sent indiscriminately to providers.

Application defaults are not observations: confirm that the stored location and constraints apply to the current request.

## 2. Build a structured request

| Field | Laptop example |
|---|---|
| Goal/use case | Software development |
| Mandatory features | At least 16 GB RAM; required software compatibility |
| Strict constraints | Maximum total budget and latest delivery date |
| Preferred budget | Desired spending level, distinct from a hard ceiling |
| Nice-to-have features | Low weight, battery life, screen quality |
| Condition | New, refurbished, used, or a permitted combination |
| Logistics | Delivery or pickup within 30 minutes |
| Preferences | Warranty, returns, convenience versus savings |

Capture which requirements are mandatory, optional or unknown. Do not silently turn preferences into hard filters or relax a strict constraint.

## 3. Ask targeted questions

After the initial input, ask only questions likely to change the recommendation. Use category-specific question templates, with AI adapting wording and extracting answers.

- **Laptop:** workloads, operating system, portability and screen size.
- **Used goods:** acceptable wear, missing accessories, inspection and pickup flexibility.
- **Food:** portions, allergies, dietary requirements, basket and delivery deadline.
- **Flights:** dates, baggage, departure/arrival flexibility, earliest departure from home and transfer tolerance.

Prioritize blocking questions. An initial search may reveal a new uncertainty; ask a follow-up only when resolving it materially affects feasibility or ranking. Let the user correct the brief before comparison.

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

## 6. Apply hard constraints first

Classify candidates as:

1. **Verified feasible:** all mandatory requirements have adequate supporting evidence.
2. **Needs verification:** a mandatory requirement or decisive cost is unknown.
3. **Excluded:** a mandatory requirement is known to fail, with a reason.

Examples of exclusion: incompatible specifications, known total cost above a strict ceiling, delivery too late, pickup travel beyond the allowed limit, or confirmed unavailability at the destination. A known subtotal below budget does not establish that an unknown final total meets the budget.

For flights, calculate the required departure from home, transfers and airport buffers before ranking. If the user cannot leave before 07:00, exclude itineraries that require it, regardless of the airfare.

If nothing qualifies, explain the blocking constraints and ask what the user would relax. Never change the budget, mandatory features or timing automatically.

## 7. Calculate comparable costs

**Known monetary cost = item price + mandatory fees + shipping or pickup expenses + required accessories.**

Show components and any missing amount. A subtotal is a lower bound, not a guaranteed final price. Treat uncertain repairs as a disclosed estimate/range rather than a precise invented charge. Use consistent currency and tax bases; disclose any conversion rate and timestamp.

Show travel time separately from money. Only monetize time if the user chooses a value of time, and count each component once. Distinguish delivery from pickup scenarios to avoid charging both alternatives together.

## 8. Rank feasible options transparently

Compare total cost, fit with nice-to-haves, condition, warranty/returns and convenience. Use category-specific, versioned rules and user-confirmed priorities. Define normalization clearly so cheaper cost improves the relevant score and missing values are not rewarded.

Keep **evidence quality separate from product quality**. Do not let a high score compensate for a failed mandatory requirement. Identify dominated options where another candidate is no worse on all relevant dimensions and better on at least one, while retaining visibility when evidence is uncertain.

Prefer a small set of meaningful recommendations:

- **Best overall fit:** strongest match to the user's stated priorities.
- **Lowest total cost:** cheapest sufficiently verified feasible alternative.
- **Best convenience / lower-risk option:** a different tradeoff where supported by evidence, not a safety guarantee.

Labels may refer to the same candidate. Do not manufacture three different winners. Explain coverage limits: “best among the supported sources checked”, not “best anywhere”.

### Illustrative explanation

> Synthetic example: the used laptop saves EUR 100, but battery condition is unknown and pickup takes 50 minutes. If pickup is strictly limited to 30 minutes, exclude it. If that limit is flexible, show it as a tradeoff, with battery condition still requiring verification.

## 9. Handle uncertainty and refresh

If plausible missing costs or uncertain attributes could reverse the ranking, say so and request the decisive information. Explain what would change the recommendation. Show source freshness and refresh price/availability before the user proceeds independently to a seller.

Expose partial failures and unavailable sources. Do not silently substitute fixtures for live offers or imply complete market coverage. Preserve the user's reviewed brief and comparison version so changes can be explained.

## 10. Category-specific policies

- **New goods:** compatibility, exact variant, delivered cost, returns, warranty and support.
- **Used goods:** visible versus claimed condition, missing accessories, seller signals, pickup travel and uncertainty. Images cannot certify technical condition or authenticity.
- **Food:** compare equivalent baskets including fees, minimum order, location-specific availability and actually applicable promotions. Unknown allergen information is not proof of safety; seek explicit confirmation from the source when necessary.
- **Flights:** door-to-door timing and costs, baggage, transfers, buffers, local time zones and earliest home departure. Booking is outside the MVP.

## 11. Suggested MVP and data structure

Begin with new/used electronics in one pilot city, using user-submitted listings and one legitimate connector if available. Additional cities and categories are configurations and validation work, not automatically working integrations.

Conceptual records:

- `user_preferences`: defaults and consent, with precise addresses stored separately when saved.
- `shopping_requests`: reviewed goals, hard constraints, preferences and per-request location.
- `source_registry`: supported regions, categories, access methods and coverage status.
- `candidates` and `evidence`: normalized offers, claims, sources, timestamps and missing values.
- `evaluations`: feasibility status, exclusion reasons, cost breakdown, ranking version and explanations.

AI interprets requests and extracts data. Backend rules handle validation, feasibility, arithmetic and ranking. No autonomous purchases, seller contacts or booking actions are introduced by this design.

See [[Product Proposal|Product-Proposal]], [[Architecture]] and [[Audio: STT and TTS|Audio]].

## Interactive discovery and feedback

See [[Guided Shopping UX|Guided-Shopping-UX]] for the proposed interface and feedback loop. Explicit feedback updates editable preferences or confirmed hard constraints; feasibility checks run again before ranking.
