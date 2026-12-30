# PARLOYA V2 — Claude handoff
## Preserve V1
- Live V1: https://mohamedramzyofficial.github.io/parloya-preview/
- V2 is a new standalone page at v2/index.html, intended for https://mohamedramzyofficial.github.io/parloya-preview/v2/
- Original root index.html blob SHA: 5f782273d776586b66ba6de011d766e693a80bb5. Do not modify it or existing V1 image assets. Add V2-specific assets under v2/ only.
- Maintain the current static preview, no real orders, no fabricated stock, testimonials or authenticity claims.
## Implementation already completed by ChatGPT
- Plum/orange/lavender visual direction, responsive hero, category navigation, curated selections, recommended bundles, gift print section, 3-step explainer, FAQ, comparison link.
- Price sorting and fragrance finder with gender, family and budget; recommends 3 distinct catalog products with an affordable box total or shows an empty result.
- Existing catalog, single-item purchase demo, per-box 3-item cheapest-free calculation, cart edit/delete and bag selection retained; progress and savings visible.
- Basic JS syntax and calculation tests passed: Yara 1025 + Khamrah 1395 + Asad 1065 = 3485, free 1025, payable 2460.
## Claude next tasks
1. Review the V2 code and test responsiveness at 360/390/768/1440 px. Verify category and family filters, sorting, empty states, product details, finder, bag print changes, edit/delete, single-item and multiple independent boxes (including equal prices and stock limits). Verify V1 remains unchanged.
2. Refine the visual art direction with a real product/packaging photo or licensed product photo; obtain user-approved production assets for gift box and bag before replacing illustrative mockups. Never imply mockups are the actual product.
3. Add Arabic/English bilingual support with RTL/LTR, accessible labels and keyboard support. Add price range filtering. Preserve consistent typography.
4. Add genuine UGC gallery and reviews only when real approved material exists; keep unavailable sections hidden. Add policies, shipping, payment, contact and inventory rules only after user approval and sourcing verification.
5. Prepare Shopify migration plan rather than fake checkout. Enforce per-box independent cheapest-free calculation on trusted backend; allow only actual stock; server-side pricing; don't publish sales until owner approves. Product authenticity must be supported by sourcing evidence; avoid counterfeit goods and misleading labels.
6. Do not alter root index.html; record changes in v2/ and test live URL. Provide the owner a summary of changes and remaining gaps.
