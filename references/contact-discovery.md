# Contact Discovery

Use this reference to find the right contact person, validate email paths, and choose outreach channels.

## Contact Priority

Prefer contacts in this order:

1. Owner, founder, president, CEO, managing director for small and mid-sized companies.
2. Purchasing, procurement, sourcing, buyer, category manager, import manager.
3. Product manager, sales manager, operations manager when buying role is unclear.
4. Generic business inbox such as `sales@`, `info@`, `purchasing@`, `procurement@`.
5. Contact form as backup when no email is visible.

Do not invent a person or email pattern as fact. Mark guessed patterns as `inferred`.

Judge decision power before writing outreach:

| Title / role | Decision power | Outreach angle |
|---|---|---|
| Owner / Founder / Principal / President | High | Supplier cooperation, margin, new product line |
| Procurement / Sourcing / Buyer / Head of Buying | High | Supply option, specs, price logic, reliability |
| Category / Product / Brand Manager | Medium-high | Category expansion and product-market fit |
| Sales / Account Manager serving many clients | Medium-high influence | Help them win client projects |
| Account Manager serving one large account | Medium | Confirm decision chain first |
| Marketing / Coordinator / Customer Service | Low | Use only as bridge; search for senior buyer |

If the named contact is not likely to influence supplier/product decisions, search for a better contact and mark the original person as backup.

## Search Patterns

Use the domain without `www` when possible.

```text
"{domain}" mail
"{domain}" email
site:{domain} mail OR email OR e-mail OR mailto
site:{domain} contact
site:{domain} team OR staff OR about
"{company name}" mail
"{company name}" email
"{company name}" LinkedIn
"{company name}" Facebook
"{company name}" purchasing OR purchase OR buyer
"{company name}" CEO OR President OR owner OR founder mail
"{domain}" CEO LinkedIn
"{person name}" "{company name}" mail
```

If only `CONTACT US` exists, search wider:

```text
"{company name}" "contact us" email
"{company name}" "privacy policy" email
"{company name}" filetype:pdf email
"{company name}" "terms" email
"{company name}" "@{domain}"
```

## Whois And Archive Search

Use domain registration and archive clues when public and relevant:

```text
whois "{domain}"
"{domain}" whois
"{domain}" "Wayback Machine"
```

Archived pages can reveal old emails or staff names. Treat old contacts as low confidence until verified.

## Email Pattern Inference

If a named person is found but no email is visible, infer patterns only as candidates:

```text
firstname@domain
first.last@domain
firstinitiallastname@domain
firstname.lastname@domain
department@domain
```

Examples:

```text
Andy Rebison at xxx.nl -> andy@xxx.nl, a.rebison@xxx.nl, arebison@xxx.nl
```

Validate patterns with available verification tools or by finding another email from the same domain. Never present inferred emails as confirmed.

## Verification Confidence

Use these labels:

- Confirmed: email appears on official website, public company PDF, verified LinkedIn/contact source, or reliable database.
- Likely: email pattern confirmed by another company email and the person/company match is strong.
- Inferred: generated from pattern without direct confirmation.
- Generic: non-personal inbox or form.
- Stale: found only on archived or old pages.

Older online tools may appear in training material, such as verify-email, mailtester, verifyemailaddress, email-format, and webmaster tools. Use modern equivalents if available. Do not rely on a single validator result.

## Contact Table Output

```markdown
| Company | Person | Title | Email/contact | Confidence | Source | Preferred channel | Backup channel | Notes |
|---|---|---|---|---|---|---|---|---|
```
