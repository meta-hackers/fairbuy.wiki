# Guided Shopping UX

> Proposed UX, documented on 2026-10-27 from Alberto's gaming-PC example. This describes intended behaviour, not an implemented feature or confirmed retailer integration.

## Core idea

FairBuy is a shopping advisor that learns from user feedback. Separate two decisions: **find the right product**, then **find the best offer for that exact product**. This flow complements [[Product Selection Logic|Selection-Logic]]; existing feasibility and evidence rules still apply.

## 1. Start with a need

The user asks: “I want a new gaming PC.” FairBuy asks targeted category-specific questions, such as games, target resolution/FPS, required features and exclusions. Clarify whether the budget includes peripherals when relevant.

## 2. Define requirements interactively

Provide a minimum/maximum budget slider with editable numeric inputs, explicit currency, feature controls and an “avoid” field. Distinguish mandatory requirements from preferences. A minimum spending target should not silently exclude cheaper suitable products unless explicitly made a hard constraint. Let the user review and edit the brief.

## 3. Discover products progressively

Show product cards one by one as results arrive, while indicating whether the search is ongoing or partial. Each card contains:

- Exact model and configuration, important specifications and condition.
- Observed price range across comparable offers, with the price basis identified.
- Multiple retailer tags, for example Amazon, Galaxus and MediaWorld, only when a corresponding offer was actually retrieved.
- Match explanation, availability, source links, retrieval time and unknown data.
- A dismiss button marked ✕.

Retailer names are illustrative, not a claim of integrations. Group identical products across retailers into one card. Different GPUs, memory configurations or conditions must not be merged into a misleading price range. Distinguish item-only ranges from delivered totals and do not claim exhaustive market coverage.

## 4. Dismiss and capture feedback

Clicking ✕ dismisses the proposal and opens a short, skippable question: “Why isn't this right for you?” Generate relevant choices from that product's attributes:

- Too expensive.
- Specification XXX is not good enough, for example insufficient RAM.
- Specification YYY is something I want to avoid, for example a particular GPU.
- Type your reason.

Allow multiple reasons and provide Undo. Dismissing without a reason must remain possible and must not invent a preference.

## 5. Adapt the comparison visibly

Use explicit feedback to update rankings and highlight other products that may no longer fit. Give cards a background treatment plus a text label and explanation; never rely on colour alone:

| Treatment | Meaning | Example explanation |
|---|---|---|
| Green | Strong match among feasible products | Meets requirements and preferred RAM |
| Amber | Possible compromise on a preference | 16 GB RAM; you prefer 32 GB |
| Red | Known conflict with a mandatory requirement | Below your required 32 GB RAM |
| Neutral | Insufficient evidence | RAM capacity not verified |

A red product is excluded from the feasible recommendations, not merely given a lower score. It may remain visible in a clearly separated excluded section for explanation. Unknown evidence is not a verified match.

One dismissal must not silently become a universal hard rule. “Too expensive” may change ranking, while an explicit “Never show PCs above CHF 1,500” changes the ceiling. If free-text feedback is ambiguous, ask a targeted clarification before changing a mandatory constraint. Keep learned preferences visible, editable and reversible. New searches and card updates must respect the revised brief without automatically relaxing existing constraints.

## 6. Choose the exact product and compare sellers

Once the user selects a product, show purchase offers for that exact configuration and condition, cheapest to most expensive by **total payable price**, including shipping and known mandatory charges. Show the breakdown, currency, retailer, marketplace seller when relevant, stock status, delivery estimate, warranty/returns, link and last-checked time.

Keep offers with unknown decisive costs in a separate “total not confirmed” group rather than presenting them as the cheapest. Refresh stale prices and availability. Alternative configurations remain alternative products, not cheaper offers for the selected product. The user follows the retailer link and decides independently; this flow does not authorize checkout or seller contact.

## Example interaction

1. User requests a gaming PC and sets a budget and requirements.
2. Cards appear progressively, with observed price ranges and retailer badges.
3. User rejects a 16 GB RAM model and says “RAM is not enough.”
4. FairBuy clarifies whether 32 GB is mandatory or preferred if not explicit.
5. Other 16 GB cards become amber for a preference, or move to excluded/red for a hard requirement, with explanations.
6. User chooses an exact 32 GB configuration and sees comparable retailer offers ordered by confirmed delivered total.

## Acceptance criteria

- Budget can be edited with either slider or numeric input; hard and soft requirements are distinct.
- Cards appear progressively and group only genuinely comparable product offers.
- Every retailer badge and price range is backed by retrieved evidence or explicitly labelled demo fixtures.
- Dismissal supports contextual reasons, free text, skip and Undo.
- Feedback updates relevant cards with accessible labels and explanations; hard constraints are never silently inferred or relaxed.
- Unknown specifications remain unknown and cannot receive a verified-match label.
- Selected-product offers use comparable variants, conditions and total-cost bases, with unknown totals separated.
- This is documented product behaviour, not a claim that the UI, connectors or learning loop already exist.

## Visual walkthrough

See [[Gaming PC Demo: Slides and Video|Gaming-PC-Demo]] for the original presentation and video illustrating this journey, plus notes on illustrative scoring and requirement consistency.
