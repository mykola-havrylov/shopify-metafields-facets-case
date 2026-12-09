# Decisions

The choices that shape the code, each with the main alternative and the reason it was not taken.

## 1. Roaster and processing method are metaobjects, not text metafields

- **Alternative:** a `single_line_text_field` per product with a list of allowed values.
- **Why:** a roaster has its own fields and a storefront page (`onlineStore` capability, `/pages/roasters/<handle>`), and a visual swatch filter needs a metaobject reference whose definition has one color field and a naming field.
- **Source:** [data-model.md:11](data-model.md), [data-model.md:33](data-model.md), [data-model.md:68](data-model.md), `templates/metaobject/roaster.json`

## 2. Native Search & Discovery facets, no filter app

- **Alternative:** a third-party filter app.
- **Why:** the native filters render through Dawn's facets code, keep the state in the URL and work without JavaScript, and this catalog stays far inside the Search & Discovery limits. Where an app would still be justified is listed in the README.
- **Source:** [facets.md:3](facets.md), README "Limits of the approach", [Search & Discovery filters](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-filters)

## 3. `productSet` keyed by handle is the source of truth

- **Alternative:** `productCreate` plus `productUpdate` after a lookup.
- **Why:** one mutation creates or updates a product matched by handle, so a repeat run never duplicates. It is authoritative for list fields: variants, metafields and collections not in the input are deleted, so the store converges to the source.
- **Source:** `scripts/src/catalog-seed.js:1`, `scripts/src/catalog-seed.js:162`, [seed-and-verify.md:24](seed-and-verify.md), [productSet](https://shopify.dev/docs/api/admin-graphql/2026-10/mutations/productSet)

## 4. An unknown value stops the normalization

- **Alternative:** skipping, defaulting or guessing the value.
- **Why:** every fix becomes a reviewed change to a dictionary or to the source, and one run lists every issue.
- **Source:** [normalization.md:14](normalization.md), `scripts/src/normalize.js:295`

## 5. A pilot batch before the full catalog

- **Alternative:** seeding all 28 products in one run.
- **Why:** the 5 pilot products cover four roast levels, three processes and a decaf, so the storefront and `verify:pilot` see every kind of value before the rest is written.
- **Source:** `scripts/src/catalog-seed.js:19`, [seed-and-verify.md:8](seed-and-verify.md), [seed-and-verify.md:26](seed-and-verify.md)

## 6. Client credentials grant, token in memory only

- **Alternative:** a static Admin API access token in `.env`.
- **Why:** no long-lived token is stored. The token is requested at run time, renewed shortly before `expires_in`, and a request is retried once after a `401` with a fresh token.
- **Source:** README "Architecture and local setup", `scripts/src/client.js:91`, `scripts/src/client.js:121`

## 7. One API version constant, checked against the served version

- **Alternative:** a version per call, or trusting the requested version.
- **Why:** Shopify falls forward when the selected version becomes inaccessible, and `verify` depends on `2026-10` behavior (a filter on a non-filterable metafield is an error). The client fails when the `X-Shopify-API-Version` response header differs from the constant.
- **Source:** `scripts/src/client.js:8`, `scripts/src/client.js:150`, [API versioning](https://shopify.dev/docs/api/usage/versioning), [2026-10 changelog](https://shopify.dev/changelog/posts/invalid-metafield-queries-now-return-errors-in-the-graphql-admin-api)
