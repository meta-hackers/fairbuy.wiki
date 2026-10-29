# Product Selection Logic

> Current product decisions, 29 October 2026. This supersedes the earlier feasibility-first filtering approach. [Guided Shopping UX](Guided-Shopping-UX) defines the user journey.

## Preferences drive retrieval and ranking

Ask extracts a provisional brief from chat. Configure lets the user review it and add price limits. Store goals, desired attributes, price range/currency and relevant context as **soft preferences**, with their origin (chat, user edit or dismissal feedback).

There is no hard-constraint stage for user requirements. An above-budget product or a product missing a preferred feature may still be useful and should be scored and explained as a compromise. Do not silently convert words such as “required” into an exclusion filter in this agreed design.

Data validity is different from preference fit: deduplication, exact-variant grouping, unavailable-source handling and honest treatment of missing evidence still matter. Never fabricate offers or describe an incompatible feature as compatible simply because the product is ranked.

## Progressive TopK discovery

1. Search available supported sources using the reviewed brief.
2. Normalize product identity, variant, condition, attributes and retailer offers.
3. Group only genuinely comparable offers and derive their observed price range.
4. Rank candidates by fit and return the best available K progressively.
5. Include lower-scoring compromises rather than reducing the list to exact matches only.

K is not fixed by the current decisions; five is an illustrative shortlist size. If fewer real candidates are available, show the available results and coverage limits rather than inventing the remainder. TopK means best among candidates retrieved, not a claim of exhaustive market coverage.

## Match percentage and labels

Each result has a recommendation-style **0–100% fit score**, optionally accompanied by Strong match, Good match or Poor match. The score represents adherence to the current preferences, not a probability of satisfaction, factual confidence or a guarantee of quality.

The exact formula, weights, normalization and label thresholds remain to be defined. An explainable weighted preference score is a possible implementation, not a decision already made. Whatever implementation is chosen must:

- Account for budget and feature deviations without turning them into automatic exclusions.
- Keep percentages, labels and explanations consistent.
- Never reward missing evidence as a satisfied preference; show important unknowns separately.
- Recalculate against the updated preference set after feedback, including already visible cards.
- Record the preference/evaluation version so changes can be explained.

## Personalized explanations

Lead with why this product suits the specific user: “I thought you would like this because you asked for…” Link supported attributes to stated goals rather than generating generic promotional copy.

Then disclose material tradeoffs: above budget, less RAM, heavier than preferred or unknown delivery details. A high aggregate score must not conceal an important mismatch. Price comparisons identify whether ranges include shipping and which offers were checked.

## Learn updates the request

A completed dismissal requires a reason, selected from contextual suggestions or entered as free text. Cancel does not dismiss the product.

Interpret the reason into an editable soft preference, update the brief, recompute matches and explanations, and refine/continue the search. A reason such as “too expensive” increases price sensitivity; it does not introduce a new hard ceiling. A model-level dislike must not silently become a brand-wide rule.

Prevent stale results from an earlier preference version from overwriting the latest ranking. Keep dismissed products out of the current shortlist unless restored. Technical choices such as debouncing, caching and bounded retrieval are implementation details.

## Product choice versus offer choice

Discover ranks products and shows their retailer price ranges. Buy compares all retrieved offers for the chosen exact product/variant/condition, with individual prices and available shipping, insurance and payment information. Unknown costs remain unknown; a subtotal is not a confirmed final payable total.

Source access, profile/location handling and comparable-cost notes are in [Technical Reference](Technical-Reference). Integration investigations are in [Reference and Backlog](Reference-and-Backlog).
