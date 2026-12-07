# Elsewhere — Review 2 Checkout Plan

# IS117 Review 2 — Storefront Plan
**Owner:** Aryanna Mason (@am2290445)  
**Plan date:** November 13, 2026; revised December 6, 2026  
**Status:** Both static storefront builds are in the T-shirt repository. Keyboard, phone, and classmate checks remain to be completed and recorded.  
**Career reflection:** Kept private in Canvas.

**Project source:** [am2290445/is117-tshirtbrand](https://github.com/am2290445/is117-tshirtbrand)  
**Brand decisions and learning record:** [SPEC.md](https://github.com/am2290445/is117-tshirtbrand/blob/main/SPEC.md) · [LEARNING.md](https://github.com/am2290445/is117-tshirtbrand/blob/main/LEARNING.md)

**Build A — Modernist, shop-first:** https://am2290445.github.io/is117-tshirtbrand/build-a/  
**Build B — Postmodernist, style-first:** https://am2290445.github.io/is117-tshirtbrand/build-b/

## Shopper, brand, and promise

**Primary shopper hypothesis:** A young creative who wants an everyday white T-shirt to feel personal rather than basic. **Secondary hypothesis:** Someone who values simple clothing and wants styling ideas. These are hypotheses, not customer-validated research.

**Brand:** Elsewhere. **Slogan:** “Less ordinary. More you.” **Promise:** Express individuality through everyday clothing while thinking more carefully about choices. The brand combines the Sage and Creator archetypes; its voice is creative, playful, and rebellious.

**Product:** One everyday white T-shirt, sizes S, M, L, and XL. **Demo price:** $15.00, fictional data only.

## Two store options

| Option | Direction | Strength | Risk |
|---|---|---|---|
| **A — Modernist, shop-first** | Product and demo price → size and quantity → fake checkout | Makes the shirt and order controls easy to find | Styling ideas may be overlooked |
| **B — Postmodernist, style-first** | Free outfit ideas → product → same fake checkout | Helps shoppers imagine ways to style a basic shirt | Styling may make checkout harder to find |

Both builds use the same shirt, price, sizes, information, and demo order behavior. A is restrained and product-led; B uses bolder, more playful colors and puts styling ideas first.

## Ethical persuasion

The builds offer free styling prompts such as “Try a tuck,” “Add a layer,” and “Bring your own color,” without requiring a purchase or signup. A second persuasion approach remains undecided; I will record it only after choosing and implementing a useful, non-pressuring option. The site will not use invented reviews, popularity, scarcity, discounts, or unsupported product claims.

## Shopper stories and acceptance checks

| Shopper story | How I will tell it works |
|---|---|
| See the shirt, fictional price, and styling ideas to decide whether it fits my style. | Both builds show the same shirt and $15.00 demo price; styling ideas require no signup or purchase. |
| Choose a size and quantity to review my intended order. | S/M/L/XL and quantity 1–5 can be chosen by keyboard or touch; missing size is prevented. |
| Review size, quantity, and total before confirming. | M × 2 calculates $30.00 in either build. |
| Place a pretend order and receive a reference. | The page shows a fictional reference and clearly states no payment or real order occurs. |
| Reload and find the same demo order again. | The same reference, size, quantity, and total appear in the same browser profile after reload. |

## Demo order and reload plan

JavaScript saves a fictional reference, selected size, quantity, and total in this browser under the localStorage key elsewhere-demo-orders-v1. Total is quantity × $15. For example, M × 2 should remain $30.00. On reload, the page reads the saved demo record and displays the same reference and total. This storage belongs only to the visitor’s browser/profile; it is not a shared database. The site does not process payments, place real orders, create accounts, or request names, addresses, email, or card details.

## React documentary connection

The documentary describes a component as a reusable piece of a page and state as information that can change while a person uses the site. In Elsewhere, the product/size selector and demo order summary are examples of page pieces that should stay consistent across both layouts. Selected size and quantity are state: they change with the shopper’s choices, and JavaScript uses them to calculate the total and create a fictional order reference. These builds use plain HTML, CSS, and JavaScript rather than React, so I am applying the component and state ideas conceptually, not claiming this is a React site. Git stores the committed source and plan files. The pretend order lives in the visitor’s browser localStorage; it is not committed to Git or sent to a server.

## AI, checks, privacy, and measurement

I use AI to review one planning decision at a time and to draft or troubleshoot code. I check suggestions against project evidence, revise them, and review all code and wording before using them.

- **Keyboard:** Tab through navigation, size, quantity, order submission, and demo summary; check visible focus and useful errors.
- **Phone:** Check both layouts around 375px wide for readable text, usable controls, and no sideways scrolling.
- **Privacy:** Use only fake order data; collect no customer details.
- **Measurement:** Ask a classmate to try the same task in both builds. Use an anonymous tally and stopwatch to record whether they find the styling ideas, complete the demo flow, and find the same reference after reload.
- **Peer review:** Pending. Ask a classmate to explain one story and its test, then record their actual feedback and any revision. Do not report a result before the check happens.

Keep the career reflection private in Canvas.
