# Architecture

> Target design aligned with the 29 October 2026 product decisions. Components and providers below are design candidates, not verified deployments or integrations.

## Support the learning loop

```mermaid
flowchart TD
    UI[Client: Ask / Configure / Discover / Buy] --> API[Backend orchestration]
    Modal[Learn modal over Discover] --> API
    API --> Brief[Versioned preferences and feedback]
    API --> Search[Progressive search through source adapters]
    Search --> Normalize[Products, variants, offers and evidence]
    Normalize --> Rank[Soft-preference scoring and TopK]
    Brief --> Rank
    Rank --> Results[Percentage matches and personalized explanations]
    Results --> UI
    API --> Offers[Selected-product retailer comparison]
    Offers --> UI
```

## Responsibilities

| Component | Responsibility |
|---|---|
| Conversation / Ask | Understand free-form needs and gather enough information to start. |
| Configure | Review/edit the extracted brief and price preferences. |
| Search orchestration | Retrieve candidates progressively; refine or continue after feedback. |
| Source adapters | Isolate source-specific access, parsing, freshness and failures. Adapter examples are not promised integrations. |
| Product/offer normalization | Distinguish product identity from retailer offers; group exact variants and conditions. |
| Recommendation engine | Score soft preferences, return TopK and recalculate after Learn; no hard filtering of user requirements. |
| Explanation layer | Explain why each product fits and disclose compromises using supported evidence. |
| Feedback handler | Require a dismissal reason, update editable preferences and preserve request versions. |
| Buy comparison | List offers for the selected product with prices and additional commercial data where available. |

AI can interpret chat and feedback and help produce grounded explanations. Numerical scoring, price arithmetic and exact-variant matching should remain reproducible and inspectable. The precise ranking formula is still open.

## State and delivery

Conceptual records: shopping request, versioned preference set, product, retailer offer, evidence, dismissal feedback and evaluation. Keep products separate from offers so Discover can show a retailer price range and Buy can show individual offers without confusing variants.

Return results as they arrive, with search status. A feedback update produces a new preference version; recompute existing cards and prevent old search responses from replacing the latest evaluation. Retrieval may continue in the background of the current session; opt-in long-term monitoring is separate backlog scope.

## Technology candidates

The earlier stack proposal is **PWA + NestJS on Render + Supabase Auth/Postgres + an AI provider route**, with source-specific adapters. These are supporting implementation choices, not new requirements introduced by the flow. Provider access and source coverage need validation. See [Reference and Backlog](Reference-and-Backlog) for optional audio and API investigations.

## Boundaries

Keep credentials server-side, isolate user data and treat source content as data. Record provenance, freshness and unknowns; label synthetic fixtures. Buy provides information and retailer links, not autonomous checkout, payment, bookings or seller contact.

The generic platform starts with a strong technology-product focus. Other categories, multi-city expansion and per-adapter health monitoring remain secondary exploration work.
