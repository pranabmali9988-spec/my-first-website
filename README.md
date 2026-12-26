# Mali Krishi Farm Website

A responsive farm website for **Mali Krishi Farm**, built with plain HTML, CSS and JavaScript.

## Project files

- `index.html` — page content and structure
- `style.css` — visual design, typography and responsive layouts
- `script.js` — navigation, interactive produce categories, slider controls and footer year

These three files are the complete runtime source for this static website. No package manager or build step is required.

## Run locally

Open `index.html` in a modern browser. The website can also be deployed as a static site through Vercel.

## Update the produce

Edit the `produceContent` object in `script.js`.

- The six starter vegetables are Tomato, Cucumber, Cauliflower, Coriander, Spinach and Radish.
- Replace the example crop entries with crops actually grown by the farm.
- Replace the sample images with farm-owned images or images you have permission to use.
- Edit each item's `Price: ///` placeholder when confirmed prices are available.

## Before publishing

1. Replace the editable email and phone placeholders in `index.html` with verified contact details.
2. Confirm that the farm description, produce list and crop list are accurate.
3. Add the farm's confirmed location and social links if desired.
4. Check that all images are owned by the farm or properly licensed.

## Update history

- 2026-11-26: Refreshed the warm cream, sage-green and terracotta theme; added clickable produce categories and six starter vegetables; removed the email button and kept editable contact placeholders.
- 2026-11-27: Added the farm growth guide, editable produce price placeholders, improved reduced-motion support and updated the starter vegetable list.
- 2026-11-27: Increased key text sizes for readability and made the full **MALI KRISHI FARM** brand name bold in the header and footer.


## Crop learning section

The homepage now includes starter growing notes for tomato, cucumber, maize and rice. The notes cover general growing environments, basic cultivation practices and soil nutrition. They are introductory only: local altitude, season, variety, field conditions and soil tests should guide farm decisions.

Reference material:
- NARC Horticulture: https://narchorticulture.org/vegetable-production/
- National Center for Vegetable Development: https://ncpvs.gov.np/en/
- Department of Agriculture: https://doanepal.gov.np/home

The website uses remote Unsplash image URLs for illustrative crop photography. Replace these with farm-owned photographs when available.

## Latest update

- 2026-11-28: Made the farm name the main homepage headline, refreshed the hero layout, added responsive crop-learning cards for tomato, cucumber, maize and rice, added gentle scroll-reveal and hover motion with reduced-motion support, and linked Nepal agricultural reference sources.


## GSAP motion update

The site loads GSAP 3.13 and ScrollTrigger from jsDelivr for a sequenced hero entrance, gentle tomato-plant movement, one-time scroll reveals and small category-card hover feedback. The implementation uses GSAP timelines, tweens, stagger and ScrollTrigger patterns from the supplied **GSAP 3 Cheat Sheet** (page 1). It respects the visitor's reduced-motion preference and falls back to the existing IntersectionObserver reveal when GSAP is unavailable. GSAP is loaded from a CDN, so an internet connection is needed for the enhanced motion; the page content remains available without it.

- 2026-12-26: Added GSAP-powered hero, plant, scroll and hover animations with reduced-motion handling and a fallback.


## Expanded storytelling and motion update

- Added a three-slide, visitor-controlled farm journal with accessible previous/next and direct slide controls.
- Added a four-part farming approach section covering soil observation, seasonal planning, water management and learning from field notes.
- Added an FAQ covering produce listings, crop-guide limitations, fertiliser guidance, editable prices and contact placeholders.
- Expanded navigation and added responsive layouts for the new sections.
- Added GSAP transitions for the journal slides and scroll-triggered reveals for the new content. The reduced-motion preference remains respected.
- Educational copy is general guidance, not a claim about the farm's specific practices or a substitute for local agricultural advice.
