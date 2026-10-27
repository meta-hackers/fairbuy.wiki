# Gaming PC Demo: Slides and Video

> User-provided concept materials, added on 2026-10-27. Products, match percentages, prices, retailer availability and stock are illustrative, not live or verified offers.

## Original files

- [Download the PowerPoint: 13 slides](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Demo.pptx)
- [Open/download the walkthrough video](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Walkthrough.mp4) (50.389 seconds, 1280 × 720, H.264, no audio track).

The original files are preserved unchanged. GitHub Wiki may download these files rather than display an embedded player or slide viewer.

## Relationship to the proposed UX

See [[Guided Shopping UX|Guided-Shopping-UX]] and [[Product Selection Logic|Selection-Logic]]. The deck visualizes the request, configuration, progressive discovery, dismissal feedback, fit highlighting, product choice and retailer comparison loop.

### Concept details to resolve before implementation

- Slide 4 calls RTX 4070 or better a must-have, while subsequent discovery slides call it preferred and show lower GPUs. The final interface must consistently distinguish hard requirements from preferences.
- Slide 10 illustrates learning a GPU rule from rejection. Apply a hard exclusion only if that intention is explicit or clarified; keep inferred preferences editable.
- Match percentages are demonstration labels, not a validated scoring method. Known hard failures must not remain feasible merely because their overall match score is high.
- A price range crossing the budget does not disqualify every offer: evaluate exact delivered totals individually. Retailer badges and totals require source evidence in a live implementation.
- The closing “BUY” stage means choosing and following a retailer link, not autonomous checkout.

## Slide text

The following is extracted text in slide order. Layout, graphics and interactions are retained in the original PowerPoint rather than reproduced here.

### Slide 1

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- THE VISION
- 01 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- A SMARTER WAY TO SHOP
- A gaming PC,
- found together.
- An AI-assisted shopping journey that learns what matters as you browse.
- Watch the product flow  →
- I need a new gaming PC.
- 94% FIT
- FROM CHF 1,899

### Slide 2

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- DISCOVER
- 02 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 01
- It starts with a simple request
- Tell FairBuy what you want — no complex filters or product knowledge needed.
- ◈
- FairBuy Assistant
- NEW CONVERSATION
- U
- I’m looking for a new gaming PC.
- Describe what you’re looking for…
- Send  →
- One sentence is enough to start.

### Slide 3

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- UNDERSTAND
- 03 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 02
- FairBuy asks what matters
- A guided conversation turns a vague request into useful shopping criteria.
- ◈
- FairBuy Assistant
- GUIDED SETUP
- I’m looking for a new gaming PC.
- ✦
- Absolutely. Let’s narrow it down.
- What’s your budget, which games do you play, and what should I avoid?
- Set my budget
- 1440p gaming
- Quiet PC
- Customize details  →
- Structured choices reduce ambiguous follow-up questions.

### Slide 4

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- PERSONALIZE
- 04 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 03
- The shopper sets the rules
- A budget range, must-have features, and deal-breakers — all editable.
- ◈
- FairBuy Assistant
- SEARCH PREFERENCES
- BUDGET RANGE
- CHF 1,200
- CHF 2,400
- Min
- Max
- New products only
- ✓
- MUST-HAVE FEATURES
- 1440p gaming
- 32 GB RAM
- 1 TB SSD
- RTX 4070 or better
- WHAT TO AVOID
- No used / refurbished
- No loud fans
- Find gaming PCs  →

### Slide 5

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- FIND PRODUCTS
- 05 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 04
- Products appear as FairBuy finds them
- Each candidate reveals a price range and the retailers where it was found.
- ◈
- FairBuy Assistant
- PRODUCT DISCOVERY
- YOUR REQUIREMENTS
- CHF 1,200 – 2,400
- 1440p gaming
- RTX 4070+ preferred
- 32GB RAM
- AVOID
- Used or refurbished
- Loud cooling systems
- 1 PRODUCTS DISCOVERED
- Searching stores… first match discovered.
- NOVA Forge 4070 SUPER
- RTX 4070 SUPER · Ryzen 7 · 32GB
- CHF 1,899–2,029
- Galaxus
- Amazon
- MediaWorld
- 94% match
- Still checking more retailers and configurations

### Slide 6

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- FIND PRODUCTS
- 06 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 04
- Products appear as FairBuy finds them
- Each candidate reveals a price range and the retailers where it was found.
- ◈
- FairBuy Assistant
- PRODUCT DISCOVERY
- YOUR REQUIREMENTS
- CHF 1,200 – 2,400
- 1440p gaming
- RTX 4070+ preferred
- 32GB RAM
- AVOID
- Used or refurbished
- Loud cooling systems
- 2 PRODUCTS DISCOVERED
- Another option found. More results are arriving…
- NOVA Forge 4070 SUPER
- RTX 4070 SUPER · Ryzen 7 · 32GB
- CHF 1,899–2,029
- Galaxus
- Amazon
- MediaWorld
- 94% match
- ORBIT Pulse 4060 Ti
- RTX 4060 Ti · Core i5 · 32GB
- CHF 1,450–1,640
- Amazon
- MediaWorld
- 72% match

### Slide 7

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- COMPARE OPTIONS
- 07 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 05
- One view. Multiple options.
- Price ranges, model specs, store tags and match scores stay visible together.
- ◈
- FairBuy Assistant
- 4 PRODUCTS FOUND
- NOVA Forge 4070 SUPER
- RTX 4070 SUPER · Ryzen 7 · 32GB
- CHF 1,899–2,029
- Galaxus
- Amazon
- MediaWorld
- 94% match
- ORBIT Pulse 4060 Ti
- RTX 4060 Ti · Core i5 · 32GB
- CHF 1,450–1,640
- Amazon
- MediaWorld
- 72% match
- VORTEX Elite 4080 SUPER
- RTX 4080 SUPER · Ryzen 9 · 32GB
- CHF 2,350–2,649
- Galaxus
- Amazon
- 86% match
- STRIKE Core 4060 Ti
- RTX 4060 Ti · Ryzen 7 · 16GB
- CHF 1,599–1,779
- Galaxus
- MediaWorld
- 68% match

### Slide 8

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- REFINE
- 08 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 06
- Not interested? Remove a suggestion.
- A small X dismisses a product — and creates an opportunity to learn.
- ◈
- FairBuy Assistant
- REVIEW CANDIDATES
- NOVA Forge 4070 SUPER
- RTX 4070 SUPER · Ryzen 7 · 32GB
- CHF 1,899–2,029
- Galaxus
- Amazon
- MediaWorld
- 94% match
- ORBIT Pulse 4060 Ti
- RTX 4060 Ti · Core i5 · 32GB
- CHF 1,450–1,640
- Amazon
- MediaWorld
- 72% match
- VORTEX Elite 4080 SUPER
- RTX 4080 SUPER · Ryzen 9 · 32GB
- CHF 2,350–2,649
- Galaxus
- Amazon
- 86% match
- STRIKE Core 4060 Ti
- RTX 4060 Ti · Ryzen 7 · 16GB
- CHF 1,599–1,779
- Galaxus
- MediaWorld
- 68% match
- ×
- REMOVE

### Slide 9

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- LEARN FROM FEEDBACK
- 09 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 07
- “Why isn’t this a fit?”
- A one-click explanation becomes a preference signal for the rest of the search.
- ◈
- FairBuy Assistant
- FEEDBACK CAPTURE
- Why remove ORBIT Pulse 4060 Ti?
- Your feedback helps us re-rank other recommendations.
- Too expensive
- GPU not powerful enough  ✓
- Not enough RAM
- A feature I want to avoid
- Or type your reason…
- Apply feedback  →

### Slide 10

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- RE-RANK IN REAL TIME
- 10 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 08
- Feedback changes the whole landscape
- Candidates inherit a new color-coded fit indicator based on what the user just taught FairBuy.
- ◈
- FairBuy Assistant
- UPDATED FOR YOUR FEEDBACK
- ✓  Learned: avoid GPUs below RTX 4070
- GREEN  strong fit
- AMBER  trade-off
- RED  weak fit
- NOVA Forge 4070 SUPER
- RTX 4070 SUPER · Ryzen 7 · 32GB
- CHF 1,899–2,029
- Galaxus
- Amazon
- MediaWorld
- 94% match
- STRONG FIT
- VORTEX Elite 4080 SUPER
- RTX 4080 SUPER · Ryzen 9 · 32GB
- CHF 2,350–2,649
- Galaxus
- Amazon
- 86% match
- CHECK PRICE
- STRIKE Core 4060 Ti
- RTX 4060 Ti · Ryzen 7 · 16GB
- CHF 1,599–1,779
- Galaxus
- MediaWorld
- 68% match
- LOW FIT
- ORBIT Pulse 4060 Ti
- Removed by you
- Hidden from shortlist

### Slide 11

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- DECIDE
- 11 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 09
- The shopper picks the exact PC
- FairBuy moves from product discovery to one-to-one retailer comparison.
- ◈
- FairBuy Assistant
- FINAL PRODUCT SELECTION
- BEST MATCH · 94%
- NOVA Forge 4070 SUPER
- Ryzen 7 7700  ·  RTX 4070 SUPER  ·  32GB RAM  ·  1TB SSD
- Available from CHF 1,899
- Choose this PC  →

### Slide 12

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- CHOOSE A RETAILER
- 12 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- 10
- Same product. Best place to buy.
- FairBuy compares offers for the exact configuration, ordered by total delivered price.
- ◈
- FairBuy Assistant
- RETAILER PRICE COMPARISON
- NOVA Forge 4070 SUPER
- Exact model / same condition / same SKU
- NEW
- In stock*
- 01
- Galaxus
- Best price
- CHF 1,899
- ↗
- 02
- MediaWorld
- CHF 1,939
- ↗
- 03
- Amazon
- CHF 1,979
- ↗
- 04
- TechStore
- CHF 2,029
- ↗
- *Demo only: stock status, prices and retailers are illustrative.

### Slide 13

- ◈
- fairbuy
- INTERACTIVE CONCEPT DEMO
- THE PRODUCT LOOP
- 13 / 13
- ILLUSTRATIVE EXPERIENCE  ·  SAMPLE PRODUCTS & PRICES
- FAIRBUY / PRODUCT VISION
- FAIRBUY · EXPERIENCE CONCEPT
- Search. Learn. Decide.
- A shopping assistant that gets smarter with every choice.
- 01
- ASK
- Natural-language request
- 02
- CONFIGURE
- Budget + must-haves + avoid
- 03
- DISCOVER
- Progressive products + store tags
- 04
- LEARN
- Rejections update ranking
- 05
- BUY
- Exact model, best retailer
- Built to explain recommendations — not just list products.
