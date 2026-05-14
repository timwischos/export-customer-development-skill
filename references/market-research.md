# Market Research

Use this reference for product learning, keyword expansion, target market selection, price research, and competitor mapping.

For deeper front-end research, combine this file with:

- `product-capability-research.md` for product capability, craft/process, feasible scope, and quotation variables.
- `industry-landscape-research.md` for competitors, similar businesses, head-company models, SME opportunities, new directions, and product scouting.

## Product Fact Sheet

Collect these facts before serious lead sourcing:

- Product names: common English name, technical name, category name, local-language names.
- HS code: use if available; otherwise mark as `unknown` and research later.
- Materials and process: raw materials, production method, important machinery/process constraints.
- Specifications: size, weight, color, grade, packaging, standards, shelf life or service life.
- Use cases: industry, end user, application scene, replacement/alternative products.
- Certifications: CE, FDA, ISO, EN/ANSI/ASTM, REACH, RoHS, food contact, medical, safety, or market-specific requirements.
- Commercial constraints: MOQ, capacity, sample policy, lead time, payment terms, Incoterms, ports, current export markets.
- Advantage and limitation: what the supplier does better, what it cannot promise, what affects price and delivery.
- Catalog boundary: whether the supplier only sells listed SKUs or can custom-source adjacent products to brief. If custom sourcing is available, search and score adjacent buyer needs beyond current catalog items.
- Capability boundary: what is confirmed, likely, conditional, unsupported, or requires supplier/process verification.

If product data is thin, produce a question list and proceed with clearly labeled assumptions.

## Keyword Tree

Build keywords from broad to narrow:

- Industry: `personal protective equipment`, `food packaging`, `construction materials`.
- Category: `safety shoes`, `disposable gloves`, `paper cups`.
- Subcategory: `steel toe safety shoes`, `nitrile gloves`, `compostable paper cups`.
- Specification: material, grade, certification, size, packaging, capacity, thickness.
- Buyer role: `importer`, `distributor`, `wholesaler`, `dealer`, `retailer`, `brand`, `manufacturer`, `sourcing`.
- Use case: `for food processing`, `for construction`, `for hospitals`, `for industrial safety`.
- Local language: translate product/category/buyer-role terms for target markets.
- Search modifiers: `catalog`, `brochure`, `price`, `supplier`, `vendor`, `partner`, `dealer`, `distributor`.

Prefer specific product names over only broad category terms when sourcing leads. Use broad terms for market mapping and narrow terms for lead discovery.

## Market Research Sources

Use a mix of sources instead of trusting one tool:

- Search engines: Google, local Google domains, Bing/Baidu when relevant.
- Trends and demand signals: Google Trends or equivalent trend tools.
- Market finder tools: Google Market Finder or alternatives when accessible.
- Images: Google Images to discover product names, specs, brands, and market vocabulary.
- Maps: Google Maps for regional distributors, wholesalers, local stores, and industrial clusters.
- B2C retail sites: check retail price range, packaging style, common specs, reviews, and brands.
- B2B platforms: check supplier density, specifications, price language, and competitor positioning.
- Customs/import data: confirm importers, suppliers, volumes, and shipment patterns when tools are available.
- Exhibition lists: identify active brands/importers/distributors.
- Industry associations, forums, standards bodies, and trade publications.
- Supplier documents: catalogs, brochures, certificates, spec sheets, manuals.

## Target Market Scoring

Score each market from 1 to 5 on:

- Demand signal: search volume, import records, visible local sellers, category maturity.
- Import reliance: local production strength versus need for imported supply.
- Price level: retail/wholesale price supports viable margin.
- Access barriers: certification, labeling, testing, tariffs, anti-dumping, language.
- Competition: number of Chinese suppliers, local suppliers, and dominant brands.
- Buyer discoverability: availability of websites, directories, LinkedIn profiles, exhibition lists.
- Logistics/payment risk: freight, port access, payment reliability, political/currency risk.
- Supplier fit: product specs, MOQ, quality, capacity, lead time, compliance.
- Industry-model fit: whether the market has customer types the user can realistically serve, including both head companies and small/mid-sized operators.
- Product-development fit: whether new directions in the market match the user's materials, process, packaging, and customization capability.

Prioritize markets with high demand, clear buyer visibility, acceptable barriers, and product fit. Avoid markets where price is attractive but compliance or supplier capability is not realistic.

## Market Research Output

Return this structure:

```markdown
## Product Summary
- Product:
- Key specs:
- Certifications needed:
- Supplier strengths:
- Supplier constraints:
- Capability boundary:

## Keyword Tree
- English:
- Local language:
- Buyer-role keywords:
- Specification keywords:

## Target Market Ranking
| Market | Demand | Price | Barrier | Competition | Buyer visibility | Fit | Priority | Reason |
|---|---:|---:|---:|---:|---:|---:|---|---|

## Industry And Competitor Notes
- Similar-business categories:
- Head company patterns:
- SME patterns:
- New product/direction signals:
- Pain points/gaps:

## Next Search Plan
| Market | Language | Channels | Query themes | Notes |
|---|---|---|---|---|
```
