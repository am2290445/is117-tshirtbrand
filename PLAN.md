# Elsewhere — Review 2 Checkout Plan

# IS117 Review 2 — Portfolio Plan
**Owner:** Aryanna Mason (@am2290445)  
**Plan date:** November 13, 2026; revised December 2, 2026  
**Status:** Checkout plan prepared; persistent demo checkout and uncoached shopper review are planned until completed and recorded.
**Career reflection:** Kept private in Canvas; this public plan records project evidence only.

**Current project source:** [Elsewhere Brand Studio repository](https://github.com/am2290445/is117-brand-studio) · [Brand decisions and current evidence](https://github.com/am2290445/is117-brand-studio/blob/main/SPEC.md) · [Learning record](https://github.com/am2290445/is117-brand-studio/blob/main/LEARNING.md)

**Build A:** https://am2290445.github.io/-is117-portfolio/elsewhere-a/  
**Build B:** https://am2290445.github.io/-is117-portfolio/elsewhere-b/

## Shopper, research, and promise

**Primary shopper hypothesis:** A young creative who wants an everyday white T-shirt to feel personal rather than basic.

**Secondary shopper hypothesis:** Someone who values simple clothing and wants ideas for styling it.

These are hypotheses recorded in the Elsewhere project documents. They have not been validated through customer interviews. The shopper research should be described as a hypothesis unless I add and cite actual research.

**Brand:** Elsewhere  
**Slogan:** “Less ordinary. More you.”  
**Brand promise:** Express individuality through everyday clothing while thinking more carefully about choices.  
**Brand character:** Sage and Creator.  
**Brand voice:** Creative, playful, and rebellious.  
**Product:** One everyday white T-shirt, sizes S, M, L, and XL.  
**Demo price:** $15.00, clearly identified as fictional demonstration data.

## Two proposed store options

| Option | Direction and path | Strength | Risk |
|---|---|---|---|
| **A — Modernist, shop-first** | Product and demo price → choose size and quantity → review total → fake confirmation | Makes the product and checkout easy to find | A shopper may miss the free styling suggestions |
| **B — Postmodernist, style-first** | Free outfit ideas → optional style choice → same product and checkout | Helps a shopper imagine ways to wear a basic shirt | Styling could make checkout harder to find |

Both versions use the same shirt, price, sizes, facts, order data, and checkout rules. My current visual direction is Postmodernist because it supports creative self-expression; I will compare it with the clearer Modernist route before choosing which one to recommend.

## Ethical persuasion

1. **Reciprocity — planned/current styling prompts:** Offer free ideas such as “Try a tuck,” “Add a layer,” and “Bring your own color.” No purchase or signup is needed.
2. **Second application — decision needed:** One candidate is an optional style choice that shows a relevant suggestion. I will record this as chosen only after I decide it helps the shopper. It must not add a product or pressure checkout.

The site will not use invented reviews, fake popularity, scarcity, discounts, or unsupported product claims.

## Shopper stories and acceptance checks

| Story | How I will tell it works |
|---|---|
| As a shopper, I want to see the white T-shirt, demo price, and free styling ideas so I can decide whether it suits my style. | Both options show the same shirt and fictional $15.00 price. Styling ideas are available without signup or adding the shirt to the bag. |
| As a shopper, I want to select a size and quantity so I can review the item I intend to order. | S/M/L/XL can be selected by keyboard or touch. Quantity is limited to 1–5. Missing or invalid choices show a clear message. |
| As a shopper, I want to review my size, quantity, and total before confirming so I can catch mistakes. | Size M and quantity 2 show $30.00, with an option to edit. Both versions calculate the same total. |
| As a shopper, I want to place a fake order and receive a reference so I can see the demonstration succeed. | The page shows a unique reference and clearly says there is no payment and no real order. |
| As a returning visitor, I want to find the same demo reference and total after reloading so I can tell the browser saved the order. | After reload, the same reference, size, quantity, and total appear in order history. If storage is unavailable or empty, the page explains that. |

## Demo order data and reload plan

JavaScript will save fictional order records in browser `localStorage` under the key `elsewhere-demo-orders-v1`. Each record will contain:

- Unique demo reference
- Product name
- Size and quantity
- Unit price in cents
- Total in cents
- Timestamp

The total is `quantity × unit price`. For the check, size M and quantity 2 at $15.00 should save and display a total of $30.00. On page load, JavaScript will read the saved records and display them in order history. I will copy a reference, reload the published page, and verify the same reference and total. Both builds are on the same GitHub Pages site, so they can use the same origin and storage key. Storage is only for the same browser/profile; it is not a shared database.

This is a class demonstration only. The site will not process payments, place real orders, create accounts, or request names, addresses, emails, or card details.

## Tools and React documentary connection

I will use the existing HTML, CSS, and JavaScript setup because the project is a static site that already runs on GitHub Pages. JavaScript can validate the demo order, calculate the total, and save/reload the fictional record without a server or payment service.

A reusable product card or size picker is an example of a component: the same page part can be reused in both designs. The selected size is state because it changes when the shopper chooses another size. This site uses vanilla JavaScript unless I later rebuild it in React.

## AI review, checks, and privacy

I will use AI to review one decision at a time, check suggestions against the Elsewhere documents, and record what I accepted, changed, or declined and why. I will review all AI-assisted wording before submission.

Planned checks:

- **Keyboard:** Tab through navigation, styling controls, size, quantity, review, confirmation, and history. Check focus visibility and understandable errors.
- **Phone:** Check both versions around 375px wide. Confirm readable text, usable controls, and no sideways scrolling.
- **Privacy:** Use fictional demo data only; do not collect or save real customer details.
- **Measurement:** Ask a classmate to try the same task in both builds. Use a stopwatch and anonymous tally to record whether they find styling ideas, complete the demo flow, and find the same reference after reload.

**Peer review status:** Pending. I will ask the classmate to explain one story and how they would test it, then record their actual explanation, obstacles, and any resulting revision. I will not claim a review happened until it does.

**Portfolio assignment:** Keep the separate career reflection private in Canvas.
