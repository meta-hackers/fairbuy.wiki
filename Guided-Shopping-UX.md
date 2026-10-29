# Guided Shopping UX

> Current product decisions, 29 October 2026. Intended behaviour, not a claim of implemented features or confirmed retailer integrations. This replaces the previous hard-filter and optional-dismissal-feedback design.

## Journey at a glance

**Ask → Configure → Discover ↔ Learn → Buy**

```mermaid
flowchart LR
    Ask[Ask: free-form chat] --> Configure[Configure: review preferences and budget]
    Configure --> Discover[Discover: progressive TopK results]
    Discover -->|Dismiss product| Learn[Learn: feedback modal]
    Learn -->|Required reason updates preferences and matches| Discover
    Discover -->|Select product| Buy[Buy: compare retailer offers]
```

Learn is a modal on top of Discover, not a separate full-page stage. The underlying discovery context stays visible.

## 1. Ask: understand the need

Start with an unstructured conversation, such as “I want a gaming PC.” The chatbot extracts the goal and relevant preferences, asking follow-ups until there is enough information for a useful initial search. It is not a fixed questionnaire and does not need an exhaustive specification: loose preferences are acceptable because Learn will refine them later.

**Output:** an initial shopping brief ready for user review.

## 2. Configure: review the brief and set the budget

Show the extracted requirements in an editable form. Let the user correct missing or misunderstood details and enter price limits/range with an explicit currency. Slider versus numeric input is an implementation choice, not an agreed requirement.

All requirements, including price limits, are **soft preferences**. They guide relevance and ranking rather than automatically eliminating products. Do not add a mandatory-versus-optional constraint mode to this flow.

**Output:** the reviewed preference set and budget used to start Discover.

## 3. Discover: see products as they arrive

Search begins and products appear progressively, one after another. Show whether discovery is still running, partial or complete.

Each product card includes:

- Exact product/model and configuration, with relevant attributes and condition.
- A **price range across retrieved retailer offers** for the same product, variant and condition, with currency and a clear shipping/price basis.
- A **percentage match**, optionally paired with Strong match, Good match or Poor match.
- A polished, personalized explanation: “I thought you would like this because you asked for…” Connect real attributes to the user's goals and explain important compromises.
- Product selection and dismissal actions. Source links, freshness and unknown information remain available without overwhelming the card.

Use **TopK**, not exact-match-only retrieval. For example, five relevant candidates including two weaker matches are preferable to only three strict matches. Products above budget or below a requested specification can remain visible with a lower score and an explicit tradeoff. The chosen K and match-label thresholds are implementation choices still to define.

Do not merge different configurations or conditions into misleading price ranges. Retailer badges must refer to retrieved offers. Unknown facts are not satisfied preferences and partial source coverage is not the whole market.

**Output:** an evolving shortlist the user can explore, reject or select.

## 4. Learn: explain a dismissal and improve discovery

When the user dismisses a product, open a modal over Discover asking why. Offer contextual reasons, for example:

- Too expensive.
- Not enough RAM.
- Too large or heavy.
- I do not like this design.
- A free-text reason.

**A reason is required to complete the dismissal.** The modal may be cancelled, leaving the product undiscarded; there is no skip-and-dismiss path.

Translate the reason into a new or refined soft preference. Keep the interpretation visible and editable, especially when free text is ambiguous. Do not infer that rejecting one model means rejecting its entire brand.

Return to Discover, recalculate the visible products' percentage matches, labels and explanations, and continue/refine retrieval as needed. This should discover better alternatives when appropriate, not merely reshuffle a fixed set. Keep confirmed dismissals out of that request's results; an Undo action is a useful reversible design option.

**Output:** updated preferences and a visibly improved discovery iteration, without resetting the journey.

## 5. Buy: compare sellers for the selected product

Clicking a product opens where it can be bought, with all retrieved retailer offers and their individual prices. Compare the exact configuration and condition selected, not unrelated cheaper variants.

Where the offer source provides them, show shipping costs/times, insurance, accepted payment methods, stock and other useful purchase details. These enrich the final comparison but are secondary to the Discover/Learn loop. They are not assumed available for free or from every provider; missing details remain unknown.

Distinguish item price from known delivered total. Offers with unknown shipping cannot be presented as a confirmed cheapest delivered option. Refresh stale information where supported and provide retailer links. Buy means helping the user choose where to purchase, not autonomous checkout or payment.

## Example: a gaming PC

1. **Ask:** “I want a gaming PC for 1440p.” Chat gathers games, performance expectations and other preferences.
2. **Configure:** the user reviews the brief and enters a preferred budget up to CHF 1,500.
3. **Discover:** five products arrive with retailer price ranges, match percentages and individualized explanations. A CHF 1,580 option may appear with its budget compromise clearly shown.
4. **Learn:** the user dismisses a 16 GB model and chooses “Not enough RAM.” The modal records a preference for more RAM, clarifying the desired amount if necessary.
5. **Discover:** scores and explanations change; higher-RAM options rise and new candidates may arrive. Lower-RAM options can still be weaker matches rather than automatic exclusions.
6. **Buy:** the user selects an exact configuration and compares retailer offers and available delivery/payment details.

All amounts and products in this example are synthetic.

## Acceptance criteria

- Ask uses free-form conversation and can proceed with incomplete but useful preferences.
- Configure allows reviewing requirements and setting price limits, treated as soft preferences.
- Discover streams product cards with comparable-offer price ranges, percentage matches and personalized explanations.
- TopK includes clearly explained compromises instead of dropping every imperfect match.
- Learn is a modal on Discover; completing a dismissal requires a listed or free-text reason.
- Feedback updates preferences, recalculates matches and continues/refines discovery.
- Buy shows offers for the selected product; additional commercial details appear only when available.
- Unknown data and illustrative fixtures are labelled; no feature or integration is claimed implemented by this document.

See [Selection Logic](Selection-Logic), [Architecture](Architecture) and [Gaming PC Demo](Gaming-PC-Demo).
