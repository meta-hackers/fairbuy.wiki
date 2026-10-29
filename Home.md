# FairBuy

**A personal shopping advisor that learns what matters to you.**

Describe a need, review your preferences, discover products and teach FairBuy through feedback. Then compare sellers for the product you choose. The platform is generic; technology products are the initial focus because their attributes and offers are easier to handle.

> Product decisions updated on **29 October 2026**. These pages describe the intended experience, not verified implementation or live integrations. Example products, prices and scores are illustrative unless explicitly backed by retrieved sources.

## The flow

**Ask → Configure → Discover ↔ Learn → Buy**

| Stage | What happens |
|---|---|
| **Ask** | An open-ended chatbot conversation gathers enough requirements to start. |
| **Configure** | The user reviews and edits the extracted requirements and sets a price range/budget. |
| **Discover** | Products arrive progressively, with retailer price ranges, percentage matches and personalized reasons. |
| **Learn** | A modal over Discover collects a required dismissal reason, updates preferences and feeds the next discovery iteration. |
| **Buy** | Selecting a product opens its retailer offers and available purchase details. |

[Read the full journey and example](Guided-Shopping-UX).

## Product rules

- **Preferences, not hard filters.** Budget and requested attributes affect ranking. A product may exceed them if its compromises are clearly explained.
- **TopK discovery.** Prefer a useful shortlist, including weaker matches, over only a few exact matches. Five results with two compromises can be better than three results. Never invent products to fill the list.
- **Explain the fit.** Show a percentage and optionally Strong match, Good match or Poor match, with a compelling explanation grounded in the user's request.
- **Learn through rejection.** Dismissing a result requires a reason from a list or free text. Recalculate matches and refine or continue the search.
- **Products first, sellers second.** Discover groups offers for the same product into a price range; Buy compares those offers individually.

## Start here

- [Guided Shopping UX](Guided-Shopping-UX): stages, modal behaviour and acceptance criteria.
- [Selection Logic](Selection-Logic): soft preferences, TopK, feedback and match scores.
- [Architecture](Architecture): how the components support this loop.
- [Gaming PC Demo](Gaming-PC-Demo): original deck, walkthrough and illustrative screens.

## Supporting material

[Reference and backlog](Reference-and-Backlog) contains source/API investigations, optional audio, technical notes, future ideas and the historical proposal. These are separate from the agreed core flow.

[Source repository](https://github.com/meta-hackers/fairbuy). This update changes the wiki only; it does not claim that repository documentation or application code has been synchronized.
