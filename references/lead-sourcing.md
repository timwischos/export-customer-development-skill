# Lead Sourcing

Use this reference to find target customer websites and build a qualified lead pool.

## Channel Selection

Choose channels based on the product and target buyer role:

- Google advanced search: best for finding independent company sites, catalogs, importers, distributors, and niche buyers.
- Localized Google search: best for non-English markets. Use local language plus country domain.
- Google Maps: best for local distributors, retailers, wholesalers, industrial clusters, and service companies.
- LinkedIn/SNS: best for company validation and decision-maker discovery.
- Customs data: best for confirming import activity and supplier relationships when accessible.
- Trade shows: best for active category buyers and exhibitors.
- Industry directories/associations: best for professional buyer pools.
- B2B platforms: useful for inquiry follow-up, competitor supplier density, and supplier/customer clues.
- Competitor traces: identify customers, partners, dealers, and case studies of similar brands.

## Google Query Patterns

Use localized combinations. Replace placeholders with product/category/local terms.

```text
"{product}" "{country}"
"{local product}" site:{country_tld}
"{category}" "{product}" site:{country_tld}
"{industry}" "{category}" "{product}" site:{country_tld}
"{product}" distributor site:{country_tld}
"{product}" importer site:{country_tld}
"{product}" wholesaler site:{country_tld}
"{product}" dealer site:{country_tld}
"{product}" catalog OR brochure
"{company description phrase}" "{product}" site:{country_tld}
"ideal partner" "{product}" site:{country_tld}
```

Examples:

```text
Germany safety shoes
Sicherheitsschuhe distributor site:.de
California "safety shoes"
"nitrile gloves" importer site:.pl
tienda precio "{Spanish product}" site:.es
online store price "{product}" site:.ca
```

## Exclusion Query For Noise Reduction

When search results are polluted by marketplaces, supplier directories, blogs, or China supplier pages, add exclusions:

```text
{keyword} -B2B -Marketplace -leads -platform -directory -connecting -"Find Suppliers" -"Find Manufacturers" -member -buyers -China -Chinese -.cn -forum -"yellow pages" -yellowpages -online -shop -store -blog -wikipedia -youtube -.edu -.gov
```

Use exclusions carefully. Remove `-shop`, `-store`, or `-online` when searching for retail channels or market price.

## File And Catalog Search

Catalogs reveal product mix, specs, brands, and whether the company is a serious buyer.

```text
site:{domain} catalog OR brochure
site:{domain} filetype:pdf
site:{domain} inurl:pdf
filetype:pdf "{product}"
filetype:xls "{product}"
filetype:doc "{product}"
```

If the website search is weak, try:

```text
"{company name}" catalog
"{company name}" brochure
"{company name}" exhibition
"{company name}" "{product}"
```

## Customs And Supplier Trace Queries

When customs tools are unavailable, search the open web for import clues:

```text
"{company name}" importgenius OR panjiva
"{company name}" shipment "{product}"
"{company name}" supplier
"{company name}" vendor
"{company name}" "China contact"
"{company name}" B2B
"{company name}" "exhibitor list"
"{company name}" "list of exhibition"
```

For checking whether a supplier has many overseas customers:

```text
"{supplier English company name}" site:alibaba.com
"{supplier English company name}" site:made-in-china.com
"{supplier English company name}" site:globalsources.com
"{supplier English company name}" importgenius OR panjiva
```

## Industry Cluster Search

If production is concentrated in a known Chinese region, use the cluster name to discover exporters and their foreign customers:

```text
"{cluster city}" "{product}" manufacturer
"{cluster city}" "{product}" exporter
"{cluster city}" "{product}" "{target country}"
"{cluster city}" "{product}" import records
```

Example logic:

- If nonwoven products are concentrated in Xiantao, search `Xiantao nonwoven products Co., Ltd`, `Xiantao protective products Co., Ltd`, and related export traces.
- If the broader foreign trade cluster is in Wuhan, test `Wuhan nonwoven products Co., Ltd`, `Wuhan medical products Co., Ltd`.

## SNS And Community Search

Use SNS for both company discovery and contact discovery:

```text
"{company name}" LinkedIn
"{company name}" Facebook
"{product}" "{country}" LinkedIn
"{product}" "{country}" Facebook
"{product}" forum "{country}"
"{product}" review "{country}"
site:linkedin.com "{product}" "{country}" -china
```

Check competitor pages, comments, and videos. Public comments can reveal interested buyers, distributors, or complaints.

## Lead List Output

Every lead must include evidence:

```markdown
| Company | Website | Country | Channel | Query/source | Product match | Role hypothesis | Evidence | Priority |
|---|---|---|---|---|---|---|---|---|
```

Reject or deprioritize leads that are:

- Pure retailers/dealers with no import or distribution capability unless the strategy targets small buyers.
- End users buying only small quantities.
- Product pages unrelated to the user's product.
- Chinese suppliers or domestic factories unless sourcing competitor/customer traces.
- Marketplaces, directories, blogs, and general information pages.
