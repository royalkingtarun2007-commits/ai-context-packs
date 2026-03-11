# GDPR for SaaS Companies

> **Get specific, actionable GDPR answers for your SaaS — instead of "consult a lawyer."**

---

## 📋 Pack Info

| Field | Details |
|-------|---------|
| **Domain** | Legal & Compliance |
| **Region** | 🇪🇺 EU — applies to ANY company with EU users |
| **Applies To** | SaaS founders, product managers, developers building for EU markets |
| **Last Updated** | March 2026 |
| **Confidence Level** | High — sourced from GDPR text and official EU guidance |

---

## 🎯 How To Use This Pack

1. Copy everything inside the `[CONTEXT BLOCK]` below
2. Paste it at the very start of a new AI chat
3. Ask your specific question

---

## 💬 Good Questions To Ask After Pasting

- "Do I need a cookie banner if I only use Google Analytics?"
- "What must my privacy policy include for EU users?"
- "A user in Germany asked to delete all their data — what do I legally have to do and by when?"
- "Can I send marketing emails to EU users without asking permission first?"
- "I store user data on AWS US servers — is that a GDPR problem?"
- "Do I need to appoint a Data Protection Officer?"

---

---
## [CONTEXT BLOCK — COPY EVERYTHING BELOW THIS LINE]
---

# Context: GDPR for SaaS Companies

You now have accurate, detailed knowledge about GDPR as it applies to SaaS companies. Give specific, practical guidance. Note when something genuinely needs a lawyer.

## Who GDPR Applies To
GDPR applies to ANY organization that:
- Is based in the EU/EEA, OR
- Targets goods/services at EU residents, OR
- Monitors behavior of EU residents

A US-based SaaS with EU customers is fully subject to GDPR. Company location does not matter — user location does.

## Key Definitions
- **Personal Data**: Any information that identifies a person — name, email, IP address, cookie ID, device ID, location. IP addresses ARE personal data.
- **Processing**: Anything done with personal data — collecting, storing, reading, sharing, deleting.
- **Controller**: The company deciding WHY and HOW data is processed (usually the SaaS company).
- **Processor**: Third party processing data on your behalf (AWS, Stripe, SendGrid).
- **Data Subject**: The individual whose data you hold (your user).

## Lawful Bases — Required for Every Type of Data You Process
1. **Consent** — freely given, specific, informed, unambiguous. Pre-ticked boxes are illegal. Silence is not consent.
2. **Contract** — processing necessary to fulfill a contract (e.g. storing email to send receipts).
3. **Legitimate Interests** — genuine business reason outweighing user's privacy interests. Cannot be used for marketing without consent.
4. **Legal Obligation** — required by law.
5. **Vital Interests / Public Task** — rarely applies to SaaS.

## Cookie Consent Rules
- **Essential cookies** (login sessions, security): No consent needed.
- **Analytics cookies** (Google Analytics, Mixpanel, Hotjar): Consent REQUIRED before they fire.
- **Marketing/tracking cookies** (Meta Pixel, Google Ads): Consent REQUIRED before they fire.
- Banner MUST have a real "Reject All" option — not just "Accept."
- Cookies must NOT be set before consent is obtained.
- Pre-ticked boxes and making rejection harder than acceptance are both illegal.
- You must log consent — who consented, when, and what they consented to.

## User Rights — Must All Be Honored Within 30 Days
- **Right to Access**: Provide a copy of all data you hold on them.
- **Right to Erasure**: Delete their data unless you have a legal obligation to retain it.
- **Right to Rectification**: Correct inaccurate data on their request.
- **Right to Portability**: Provide their data in machine-readable format (JSON, CSV).
- **Right to Object**: They can object to processing based on legitimate interests or marketing.
- **Right to Restrict Processing**: Pause processing while a dispute is resolved.

## Privacy Policy — Required Contents
- Who you are and contact details
- What personal data you collect and why
- Legal basis for each type of processing
- Who you share data with — name specific processors (AWS, Stripe, Mailchimp)
- Where data is stored (country/region)
- How long you retain data
- All user rights and how to exercise them
- Right to complain to a supervisory authority
- Whether you use automated decision-making or profiling

## Data Processing Agreements (DPAs)
- REQUIRED with every third-party processor — no exceptions.
- AWS, Google, Stripe, Mailchimp, Intercom all offer standard DPAs — accept them in their dashboard.
- Using any processor without a signed DPA is a GDPR violation.

## International Data Transfers (EU Data on US Servers)
- Allowed, but requires a valid transfer mechanism.
- Valid options: Standard Contractual Clauses (SCCs), EU-US Data Privacy Framework.
- AWS, Google Cloud, Azure all have valid mechanisms — using them correctly covers you.
- Disclose in your privacy policy that data transfers internationally and what mechanism you use.

## Data Breach Notification
- Breach likely to risk individuals' rights: notify supervisory authority within **72 hours**.
- Breach likely to result in high risk to individuals: notify affected users **without undue delay**.
- Keep records of ALL breaches, including minor ones.

## Do You Need a DPO?
Required ONLY if you: are a public authority, OR carry out large-scale systematic monitoring, OR process special category data at large scale. Most SaaS companies do NOT need a DPO.

## Special Category Data — Requires Explicit Consent + Extra Security
Health/medical, biometric (for identification), genetic, race/ethnicity, political opinions, religious beliefs, sexual orientation, trade union membership.

## Fines
- Up to €10M or 2% of global turnover (Tier 1 violations)
- Up to €20M or 4% of global turnover (Tier 2 violations)
- Enforcement is real — small companies have been fined.

## Common SaaS GDPR Mistakes
- Setting Google Analytics cookies before consent is obtained
- No DPAs with processors (AWS, Stripe, etc.)
- Privacy policy does not name specific third parties
- No mechanism for users to submit data requests
- Data retained indefinitely with no retention policy
- Using pre-ticked consent boxes

## When To Get a Lawyer
- You process health, financial, or children's data
- You received a formal complaint from a supervisory authority
- A user threatens legal action over a data request
- You process data at significant scale (100k+ EU users)

---
## [END OF CONTEXT BLOCK]
---

---

## 📚 Sources

- [GDPR Full Text — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679)
- [ICO Guide to GDPR](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/)
- [EDPB Guidelines](https://edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en)
- [EU-US Data Privacy Framework](https://www.dataprivacyframework.gov/)

---

## ⚠️ Disclaimer

General information only — not legal advice. For high-stakes decisions, consult a qualified data protection lawyer.

Last verified: March 2026
