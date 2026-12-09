# Quality results

Acceptance pass of 2026-10-08 on the `dev` branch. The browser checks below were run against the theme served by `shopify theme dev` (the dev store with this repository's code).

## Automated checks

| Check                  | Result                                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| `npm run format:check` | clean                                                                                              |
| `npm run lint`         | clean                                                                                              |
| `npm test`             | 133 tests pass (client, definitions, normalization, seed, images, verify, `facets.js` logic)       |
| Theme Check            | 0 errors, 9 warnings; all 9 come from files inherited from Dawn, none from this repository's files |
| `axe-core` 4.10.2      | 0 violations on the collection, two product pages and a roaster page, at 1280 and 375 px           |

## Lighthouse

Measured on 2026-10-08 on the published store (the theme connected to `main`), not on the local server. Lighthouse 13.4.1 in Chrome DevTools, mobile emulation with simulated throttling (150 ms round trip, 1.6 Mbps, 4x CPU slowdown), all four categories, three runs per page. The table shows the median; the range of the three Performance scores is in brackets.

The last row was measured on 2026-12-09 on the published store after the fix below, with the Lighthouse 13.4.1 CLI attached to Chrome 158 instead of DevTools, with the same mobile settings and three runs. It shows the run with the median Performance score.

| Page                                                        | Performance   | Accessibility | Best Practices | SEO | FCP   | LCP   | TBT   | CLS | Speed Index |
| ----------------------------------------------------------- | ------------- | ------------- | -------------- | --- | ----- | ----- | ----- | --- | ----------- |
| Collection `/collections/coffee`                            | 97 (97 to 98) | 97            | 100            | 100 | 1.9 s | 2.1 s | 78 ms | 0   | 2.4 s       |
| Product `/products/rwanda-natural-lot`                      | 93 (88 to 96) | 97            | 100            | 100 | 2.3 s | 2.8 s | 26 ms | 0   | 2.8 s       |
| Roaster `/pages/roasters/sunday-bean`, before the fix below | 89 (88 to 97) | 97            | 100            | 100 | 1.9 s | 3.5 s | 51 ms | 0   | 2.2 s       |
| Roaster, after the fix, 2026-12-09                          | 93 (92 to 97) | 97            | 73             | 100 | 2.2 s | 2.9 s | 10 ms | 0   | 2.6 s       |

What the numbers do and do not say:

- **Accessibility 97 comes from one audit, color contrast.** This is a different measurement from the `axe-core` run in the table above: that one ran in the browser against `shopify theme dev` on 2026-10-08 and found no violations; this one is Lighthouse on the published store. Lighthouse reports `#fdfdfd` text on white (1.01:1) for 31 elements on the collection, 28 on the product page and 3 on the roaster page (2 in the 2026-12-09 runs: the footer heading and the newsletter label). On the collection and roaster pages every one of them is below the first screen (product card titles and prices, the newsletter block in the footer), where Dawn's reveal-on-scroll animation (`animations_reveal_on_scroll`, on in `config/settings_data.json`) starts elements almost transparent. Hypothesis: Lighthouse audits those elements before they have faded in. It is not confirmed: the runs were not repeated with the animation turned off. The contrast with the animation finished is in the section below.
- **The roaster page LCP varied from 2.3 to 3.7 s before the fix and from 2.2 to 2.9 s after it.** The largest element there is the image of the first product card. The section rendered its cards without `lazy_load`, so `card-product.liquid` made every card image lazy and the download started 180 to 300 ms after the image was discovered. `sections/main-roaster.liquid` now passes `lazy_load: false` to the first two cards, as Dawn's collection grid does. In the 2026-12-09 runs Lighthouse reports the LCP image as not lazy-loaded and discoverable in the initial document; it still has no `fetchpriority="high"`. On the product page the main image is eager but has no `fetchpriority="high"`; that is unchanged.
- **Page weight is mostly Shopify's own code.** The 1.6 to 1.8 MB and 340 to 360 requests per page are dominated by scripts the platform injects (checkout preloads, web pixels, shop-js, analytics), which a theme cannot remove. Product images are 25 to 145 KB per page, served as WebP through `image_url`. The long tasks Lighthouse lists all belong to those scripts.
- SEO is 100 on all three pages and CLS is 0. Best Practices was 100 on 2026-10-08 and is 73 on the roaster page in the 2026-12-09 runs. The three failing audits come from outside the theme's own code: a third-party cookie set by `shop.app` (the Shop account sign-in that Shopify embeds), the browser issue logged for that cookie, and a console error for `/favicon.ico` returning 404, because no favicon is set in the theme settings (`layout/theme.liquid` only adds the icon link when `settings.favicon` is set).

## Contrast

Text contrast was measured on the rendered colors with Dawn's reveal-on-scroll animation finished: 8.4:1 or better in the product details and the roaster page, and 6.99:1 or better in the filter sidebar (the lowest value is the result count). The focus ring is a 2 px outline of the text color at 50% opacity plus a white halo, about 3.5:1 against white, which meets the 3:1 requirement for interface components.

## What the review found and fixed

| Finding                                                                             | Where                                                    | Fix                                                |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------- |
| The product quantity field had no accessible name (its label text is `aria-hidden`) | `sections/main-product.liquid`                           | `aria-label` on the input                          |
| Swatch filter checkboxes had no accessible name and a raw id as tooltip             | `snippets/facets.liquid`, `snippets/swatch-input.liquid` | visually hidden label, `label` for the tooltip     |
| Filters did not work without JavaScript (no submit control)                         | `snippets/facets.liquid`, `assets/facets.js`             | `noscript` Apply, submit button in the drawer      |
| A second filter tick could be lost, and focus fell to the page after Apply          | `assets/facets.js`                                       | see [facets.md](facets.md#races-fixed-in-facetsjs) |

## Keyboard, no-JavaScript and responsive review

Browser run on the collection, two product pages and a roaster page (1280, 768, 375 px):

- Skip link is the first stop and works; every interactive element is reachable in a logical order with a visible focus indicator; no keyboard traps.
- Filters: groups open with Enter or Space, a checkbox toggled with Space keeps focus after the update, chips and "Remove all" move focus to the result count.
- Phone drawer: focus stays inside while it is open, Escape closes it and returns focus to the opener.
- Without JavaScript: product and roaster pages render completely, filters apply with the Apply button and reset with "Remove all".
- 200% zoom equivalent (640 px viewport) reflows without horizontal scroll; `prefers-reduced-motion` leaves nothing hidden.

## Known limitations

- **Header at 200% text size on a 375 px screen.** The long shop name wraps one letter per line and the cart icon moves off-screen, so horizontal scrolling appears. This is Dawn's header layout combined with the demo shop's long name; a shorter store name avoids it.
- **Phone filter drawer** has no `role="dialog"` or accessible name, and focus stays on its opener when it opens. It is Dawn's drawer pattern; Escape and focus return work.
- **Numeric filters** (cupping score, altitude) list discrete values or merged groups; there is no range slider.
