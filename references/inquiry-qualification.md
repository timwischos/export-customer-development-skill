# Inquiry Qualification

Use this reference when a customer replies, asks for a price list, sends requirements, requests samples, or enters a buying conversation.

The goal is to decide what to do before quoting: ask clarifying questions, quote with assumptions, offer a narrow price reference, move to sample, nurture, or disqualify.

## Qualification Dimensions

Score each inquiry from 0 to 100:

| Criteria | Weight | What to check |
|---|---:|---|
| Company authenticity | 15 | Real company, website, domain, LinkedIn, public identity |
| Product relevance | 15 | Inquiry matches product/category or a feasible adjacent category |
| Requirement clarity | 15 | Product, material, size, logo, packaging, quantity, destination, deadline |
| Buyer role and authority | 10 | Owner, sourcing, buyer, category, procurement, project owner, or weak bridge |
| Commercial potential | 15 | Quantity, repeat potential, margin, strategic customer type |
| Buying stage | 10 | Market research, quote comparison, active project, sample stage, reorder |
| Reachability and trust | 10 | Business email, direct contact, phone/LinkedIn, normal communication |
| Risk adjustment | -20 to 0 | Vague mass inquiry, competitor fishing, scam signs, impossible demands |

Inquiry quality:

- Strong: 75-100. Reply quickly, clarify only essentials, prepare quote/sample path.
- Medium: 55-74. Ask focused questions and offer a narrow reference.
- Weak: 35-54. Reply lightly; do not spend heavy research or supplier time yet.
- Risky: 0-34. Verify identity, avoid attachments/payment traps, or disqualify.

## Buying Stage

Classify the inquiry stage:

| Stage | Signals | Best action |
|---|---|---|
| Information gathering | Broad price/catalog request, no quantity/date | Ask 2-4 questions; offer a narrow product direction |
| Supplier comparison | Asks FOB/CIF, MOQ, lead time, certification, sample | Quote with clear assumptions if specs are enough |
| Active project | Quantity, logo, packaging, deadline, destination provided | Prioritize; clarify missing details and prepare quote/sample |
| Sample validation | Asks for sample, logo sample, material/finish proof | Use `sample-strategy.md` |
| Negotiation | Price/MOQ/payment/delivery objections | Use `quotation-strategy.md` and negotiation rules |
| Reorder/ongoing | Mentions previous order/supplier cycle | Ask cycle, forecast, improvements, and reorder timing |

## Authenticity And Risk Checks

Check before spending supplier/factory time:

- Company website, domain, LinkedIn, social, address, phone.
- Email domain: business domain is stronger than free email.
- Contact title and role.
- Whether the inquiry product matches their business.
- Whether the same message appears generic, copied, or unrelated.
- Whether they ask for suspicious attachments, payment routes, or impossible shipping/payment terms.
- Whether the buyer asks for full price list without showing relevance.

Do not open unknown attachments unless the environment and file type are safe.

## Minimum Quote-Readiness Data

For most export quotes, try to confirm:

- Product or product family.
- Material / grade / finish.
- Quantity or trial quantity.
- Logo/customization method and artwork availability.
- Packaging format.
- Destination country and preferred Incoterm/port.
- Deadline or target delivery date.
- Certification/document requirement.
- Target use: resale, corporate gift, event, retail, private label, sample evaluation.

If some data is missing but the customer is strong, quote with labeled assumptions instead of stalling.

## Reply Decision Tree

1. If inquiry is unrelated or risky: verify identity or decline politely.
2. If relevant but vague: ask 2-4 focused questions and offer examples.
3. If relevant and mostly clear: prepare quote plan using `quotation-strategy.md`.
4. If sample is requested: qualify sample worthiness using `sample-strategy.md`.
5. If customer is valuable but not ready: nurture with one useful suggestion and schedule re-entry.

## Focused Question Bank

Do not ask every question. Select the few that unlock the next action.

```text
1. Which product or gift-set direction are you considering?
2. What quantity or pilot quantity should we quote?
3. Is this for resale, corporate gifting, onboarding, recognition, or an event?
4. Do you prefer FOB, CIF, DDP, or should we quote FOB first?
5. Which destination city/port should we use for freight reference?
6. Do you need custom packaging or only product logo marking?
7. Is there a deadline for sample approval or final delivery?
8. Any material, food-contact, safety, or sustainability documents required?
```

## Output Template

```markdown
## Inquiry Qualification

- Customer:
- Contact:
- Inquiry summary:
- Buyer stage:
- Inquiry score:
- Quality: Strong / Medium / Weak / Risky
- Main opportunity:
- Main risk:

### Quote Readiness
- Ready to quote: Yes / No / With assumptions
- Missing must-have data:
- Missing nice-to-have data:

### Recommended Action
- Decision: ask questions / quote / sample / nurture / disqualify
- Next reply goal:
- Questions to ask:
- CRM status:
```
