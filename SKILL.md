---
name: export-customer-development
description: Use when an agent needs to perform foreign trade / export customer development: product learning, product capability and manufacturing-process research, industry landscape research, competitor benchmarking, new product/trend scouting, SEO/GEO content marketing, blog and LinkedIn content planning, market research, target market selection, leads pipeline building, Google/SNS/customs/trade-show/B2B sourcing, customer intelligence profiling, customer website analysis, buyer role classification, supply-chain positioning, business model analysis, customer commercial value assessment, buying-trigger and supplier-switching analysis, account entry strategy, contact discovery and verification, cold email/call/LinkedIn/WhatsApp outreach, inquiry qualification, quotation strategy, sample strategy, negotiation and conversion, pipeline action rules, CRM review, and output quality checks. Works as a portable SKILL.md workflow for Codex and Claude Code.
---

# Export Customer Development

## Purpose

Use this skill to act like a senior international trade manager building an export sales pipeline. The workflow must move from product capability understanding and industry landscape evidence to market selection, lead sourcing, customer intelligence profiling, customer analysis, contact discovery, outreach, inquiry qualification, quotation, sample strategy, negotiation, conversion, and CRM review.

Do not treat "find emails" as customer development. Always build enough market, product, and customer context to explain why a prospect is worth contacting.

## Operating Rules

- Execute autonomously when the user provides at least a product/category or a target customer list.
- Ask one concise clarification only when the product/category is missing or the user asks for a live action that requires unavailable paid/private tools.
- For lightweight / caveman-style execution, read `task-router.md` first and load only the references/templates needed for the current task.
- If live web access is available and the user asks for research or lead sourcing, perform the research. If not, produce executable search queries, scoring rules, and table templates.
- Do not fabricate companies, contacts, emails, prices, certifications, or import records. Mark uncertain information as `unverified`.
- Attach evidence to every lead: source URL, search query/channel, matching product/category, role hypothesis, and why the lead is relevant.
- Prefer decision-maker or buying-role contacts over generic inboxes. If only generic contact exists, mark lower confidence.
- Keep outreach short, specific, and evidence-based. Avoid mass-mail language and oversized company introductions.
- Follow applicable cold email, privacy, and anti-spam requirements for the target market. Include a simple opt-out when appropriate.
- Do not claim to run a factory, own production, hold certifications, or provide stock unless the user has confirmed it. Use transparent sourcing/manufacturing language.
- Do not load `test-runs/` by default. Use them only when reviewing prior tests or reusing a tested market conclusion.

## Workflow

### 1. Product Learning

Collect or infer the product facts needed to judge markets and buyers: product names, HS code if available, materials, specifications, packaging, certifications, use cases, target price band, MOQ, lead time, capacity, strengths, constraints, and comparable products.

Read `references/market-research.md` when the task involves product learning, keyword expansion, target market selection, price range research, or competitor mapping.
Read `references/product-capability-research.md` when the task requires deeper product learning, catalog-boundary judgment, manufacturing-process research, craft/finish/logistics questions, or deciding what custom products may be feasible beyond current catalog pages.

Output:
- Product fact sheet
- Product capability map
- Manufacturing/process research checklist
- Keyword tree in English and local languages
- Initial buyer-role hypotheses
- Feasible / conditional / not-yet-supported product scope
- Open questions that affect search or quotation

### 2. Market Research

Prioritize markets before sourcing leads. Compare demand signals, import reliance, price level, certification/access barriers, competition, logistics, payment risk, language/localization needs, and channel fit.

Read `references/industry-landscape-research.md` when the user asks for front-end market research, competitor/similar-business research, industry development directions, new products, head-company models, small/mid-sized company opportunities, or how the target industry is structured.

Output:
- Ranked target markets with reasoning
- Industry landscape map
- Competitor/similar-business benchmark
- New product and development direction summary
- Head-company and SME business-model comparison
- Search-language plan for each market
- Product/market fit risks
- Top channels to search first

### 3. Content Topic Discovery

Discover article and social content topics before writing. Turn customer questions, sales objections, product/process research, competitor content, search demand, social conversations, and CRM friction into a scored topic map.

Read `references/content-topic-discovery.md` when the user asks how to find blog/LinkedIn topics, build a content calendar, plan SEO/GEO content angles, or generate content ideas from customer development research.

Output:
- Topic source map
- Blog and LinkedIn topic ideas
- Funnel stage and target reader
- Angle, keyword, GEO answer target
- Sales-use value and priority score
- Content calendar when requested

### 4. Content Marketing And SEO/GEO

Use market, product, process, competitor, and customer-development research to create content that supports search discovery, AI-answer visibility, LinkedIn authority, buyer education, and sales enablement.

Read `references/content-marketing-playbook.md` when planning or writing blogs, LinkedIn posts/articles, social posts, content calendars, buyer education pages, case-style posts, comparison pages, process articles, or content derived from customer research.
Read `references/seo-geo-content-optimization.md` when optimizing content for SEO, Google AI features, answer engines, AI citation visibility, structured data readiness, internal linking, and evidence quality.

Output:
- Content funnel stage: Awareness / Bridge / Interest / Consideration
- Search intent and buyer problem
- Blog or LinkedIn content brief
- SEO/GEO optimization checklist
- Repurposing plan for outreach and social media

### 5. Lead Sourcing

Build leads from both active and passive channels:
- Active: Google advanced search, localized search, Google Maps, LinkedIn/SNS, customs data, trade-show lists, industry directories, competitor/customer footprints, local associations.
- Passive: exhibitions, B2B platforms, self-owned website inquiries, SEO/PPC/SNS traffic, brand/distribution channels.

Read `references/lead-sourcing.md` for search operators, channel selection, and query templates.

Output:
- Lead list with source evidence
- Search log with queries used
- Channel notes and exclusions

### 6. Customer Intelligence Profile

Build a structured customer intelligence profile before scoring or outreach. Collect basic company facts, contact points, emails, social links, recent web/social/news signals, customer profile, supply-chain position, business model, procurement likelihood, and possible entry angles.

Read `references/customer-intelligence-profile.md` when analyzing any named customer, company website, contact person, or lead list.

Output:
- Customer information map
- Emails and contact paths with evidence
- Social and web presence links
- Recent activity and news signals
- Customer profile
- Supply-chain positioning
- Business model analysis
- Procurement likelihood and entry angles

### 7. Customer Analysis

Analyze each lead before outreach. Determine whether it is a retailer, dealer, distributor, importer/trader, wholesaler, brand owner, manufacturer/OEM, end user, or false positive. Use the website, catalog, products, about page, contact page, social profiles, import clues, and supplier traces.

Read `references/customer-analysis.md` for role taxonomy, website analysis, false-positive filters, and scoring.

Output:
- Customer scorecard
- Role and fit hypothesis
- Evidence summary
- Priority: A/B/C/D

### 8. Customer Value Assessment

Assess whether the customer is worth serious sales time, not only whether it is a real and relevant lead. Separate fit from commercial value: a lead can match the product but still be too small, too price-driven, too hard to convert, or too risky.

Read `references/customer-value-assessment.md` for annual potential, profit quality, strategic value, cooperation depth, conversion difficulty, relationship access, risk cost, and investment level.

Output:
- Customer value score
- Value tier and account type
- Development investment level
- Best commercial angle
- Stop, nurture, light-touch, or high-touch decision

### 9. Account Entry Strategy

Convert research into a practical customer-development plan. For each serious prospect, identify buying triggers, supplier-switching opportunity, decision-maker route, first-touch hook, product/scenario pairing, sample or proof material, and follow-up cadence.

Read `references/account-entry-strategy.md` after customer value assessment and before writing outreach, especially when the lead is a named company, LinkedIn contact, distributor/dealer/decorator, gifting company, end buyer, or a customer requiring deeper account planning.

Output:
- Round-1 triage result and star rating
- Buying trigger and supplier-switching hypothesis
- Decision-maker route
- Three entry angles ranked by strength
- Scenario x product/SKU pairing
- First-touch hook and multi-touch plan

### 10. Contact Discovery

Find the right person and verify contact paths. Search company domain, website pages, LinkedIn/SNS, whois, archived pages, email pattern tools, contact forms, and buying-role keywords.

Read `references/contact-discovery.md` for search patterns, verification rules, and confidence labels.

Output:
- Contact table with confidence level
- Preferred outreach channel
- Backup channel

### 11. Outreach And Follow-Up

Write outreach using the customer analysis as material. Show that the customer was researched, connect product fit to their market, and ask for one concrete next step.

Read `references/outreach-playbook.md` for cold email, LinkedIn, WhatsApp, phone, and follow-up sequences.

Output:
- First-touch message
- Follow-up sequence
- Personalization notes
- CRM next action date

### 12. Inquiry Qualification

When a customer replies or sends an inquiry, judge authenticity, seriousness, buying stage, commercial value, and risk before quoting. Do not quote every reply.

Read `references/inquiry-quote-conversion.md` for the overall reply-to-order flow.
Read `references/inquiry-qualification.md` when a customer replies, asks for a price list, sends vague requirements, or appears ready for quotation.

Output:
- Inquiry quality and risk judgment
- Buyer stage and decision-maker status
- Missing information for quotation
- Reply decision: ask questions, quote, nurture, disqualify, or escalate

### 13. Quotation Strategy

Quote only after the product/spec/quantity/market assumptions are clear enough, or after explicitly labeling assumptions. Choose FOB/CIF/DDP/EXW logic, quantity ladder, validity, sample cost, packaging, lead time, payment terms, and what can change price.

Read `references/quotation-strategy.md` before drafting or reviewing any quote, price reference, proforma invoice, or reply to `send me pricelist`.

Output:
- Quotation readiness decision
- Price and Incoterm plan
- Quantity ladder or price-request questions
- Quote email / reply draft
- Margin, risk, and supplier-confirmation notes

### 14. Sample Strategy

Use samples intentionally. Decide whether the customer deserves a sample, what sample pack should contain, whether to customize it, who pays freight/sample cost, and how to follow up.

Read `references/sample-strategy.md` when the customer asks for samples, when the user considers offering samples, or when a high-value lead needs proof material.

Output:
- Sample eligibility
- Sample pack plan
- Cost/freight recommendation
- Sample follow-up cadence
- CRM sample status

### 15. Negotiation And Conversion

When the customer negotiates price, MOQ, delivery, payment, sample, packaging, or supplier terms, protect margin and credibility. Coordinate with suppliers/factories when needed, but do not promise until confirmed.

Read `references/inquiry-quote-conversion.md` for negotiation, factory coordination, delivery-delay handling, post-order follow-up, and production handoff.

Output:
- Negotiation position
- Concession options
- Supplier confirmation list
- Next customer reply
- Order/sample/production handoff notes

### 16. Pipeline Action Rules

Convert fit score, value score, priority, account type, and reply behavior into concrete actions. Do not spend the same time on every lead.

Read `references/pipeline-action-rules.md` after scoring leads, after customer replies, and during weekly review.

Output:
- Action level: high-touch, active, light-touch, nurture, stop
- Next action and date
- Re-entry trigger if paused
- Archive reason if stopped

### 17. CRM And Review

Record every lead and interaction in a consistent CRM table. Review weekly by lead source, response rate, inquiry quality, quote conversion, sample conversion, lost reasons, and next market/channel experiments.

Read `references/crm-fields.md` for fields, statuses, scoring, and review metrics.
Read `references/pipeline-action-rules.md` for stage movement, follow-up cadence, and stop/nurture/re-enter decisions.

Output:
- CRM-ready table
- Weekly review summary
- Next week action plan

### 18. Quality Gate

Before final output, verify that the result is actionable, evidence-based, and does not overpromise.

Read `references/quality-gate.md` before delivering research reports, customer analysis, outreach drafts, inquiry replies, quotation plans, or sample plans.

Output:
- Quality checklist result
- Missing evidence or assumptions
- Risk warnings
- Final next action

## Deliverable Format

For a research task, return:
1. Assumptions and missing information
2. Product capability and manufacturing-process summary
3. Industry landscape, competitor benchmark, and market summary
4. Content topic map, content opportunity, SEO/GEO plan, and social repurposing plan when content is requested or useful
5. Search plan or search log
6. Customer intelligence profile
7. Lead/customer table
8. Fit score, value score, and priority
9. Buying trigger, supplier-switching hypothesis, and entry strategy
10. Contact paths
11. Outreach drafts and follow-up cadence
12. Inquiry/quote/sample plan when the customer has replied
13. Pipeline action and CRM update
14. Quality gate notes
15. Next actions

Use the templates in `templates/` when the user asks for a reusable report, scorecard, outreach sequence, or CRM sheet.
