# Gaming PC Demo: Slides and Video

> User-provided concept materials, added on 2026-10-27. Products, match percentages, prices, retailer availability and stock are illustrative, not live or verified offers.

## Original files

- [Download the PowerPoint: 13 slides](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Demo.pptx)
- [Open/download the walkthrough video](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Walkthrough.mp4) (50.389 seconds, 1280 × 720, H.264, no audio track).

The original files are preserved unchanged. Inline visual previews are below; the PowerPoint remains available as a download.

## Walkthrough

Animated preview of the full walkthrough (no audio). [Open the original MP4](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Walkthrough.mp4).

![FairBuy gaming PC walkthrough: animated preview](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/FairBuy_Gaming_PC_Walkthrough.gif)

## Slides

Visual previews captured from the supplied walkthrough, in presentation order. Click any image for full size. Download the original PowerPoint above for the slide deck.

### Slide 1

[![Slide 1](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-01.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-01.jpg)

### Slide 2

[![Slide 2](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-02.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-02.jpg)

### Slide 3

[![Slide 3](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-03.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-03.jpg)

### Slide 4

[![Slide 4](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-04.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-04.jpg)

### Slide 5

[![Slide 5](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-05.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-05.jpg)

### Slide 6

[![Slide 6](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-06.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-06.jpg)

### Slide 7

[![Slide 7](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-07.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-07.jpg)

### Slide 8

[![Slide 8](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-08.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-08.jpg)

### Slide 9

[![Slide 9](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-09.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-09.jpg)

### Slide 10

[![Slide 10](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-10.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-10.jpg)

### Slide 11

[![Slide 11](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-11.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-11.jpg)

### Slide 12

[![Slide 12](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-12.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-12.jpg)

### Slide 13

[![Slide 13](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-13.jpg)](https://raw.githubusercontent.com/wiki/meta-hackers/fairbuy/assets/slide-13.jpg)

## Relationship to the proposed UX

See [[Guided Shopping UX|Guided-Shopping-UX]] and [[Product Selection Logic|Selection-Logic]]. The deck visualizes the request, configuration, progressive discovery, dismissal feedback, fit highlighting, product choice and retailer comparison loop.

### Concept details to resolve before implementation

- Slide 4 calls RTX 4070 or better a must-have, while subsequent discovery slides call it preferred and show lower GPUs. The final interface must consistently distinguish hard requirements from preferences.
- Slide 10 illustrates learning a GPU rule from rejection. Apply a hard exclusion only if that intention is explicit or clarified; keep inferred preferences editable.
- Match percentages are demonstration labels, not a validated scoring method. Known hard failures must not remain feasible merely because their overall match score is high.
- A price range crossing the budget does not disqualify every offer: evaluate exact delivered totals individually. Retailer badges and totals require source evidence in a live implementation.
- The closing “BUY” stage means choosing and following a retailer link, not autonomous checkout.
