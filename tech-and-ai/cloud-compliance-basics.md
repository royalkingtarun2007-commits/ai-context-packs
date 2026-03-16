# Cloud Compliance Basics — SOC 2, ISO 27001, and More

> **Understand what SOC 2, ISO 27001, and other security certifications actually mean — and what enterprise customers are really asking for.**

---

## 📋 Pack Info

| Field | Details |
|-------|---------|
| **Domain** | Tech & AI |
| **Region** | 🌍 Global |
| **Applies To** | SaaS founders, CTOs, developers selling to enterprise customers |
| **Last Updated** | March 2026 |
| **Confidence Level** | High |

---

## 🎯 How To Use This Pack

1. Copy everything inside the `[CONTEXT BLOCK]` below
2. Paste it at the very start of a new AI chat
3. Ask your specific question

---

## 💬 Good Questions To Ask After Pasting

- "An enterprise customer is asking if we are SOC 2 compliant — what does that mean?"
- "What is the difference between SOC 2 Type I and Type II?"
- "How long does it take to get SOC 2 certified and what does it cost?"
- "Do I need ISO 27001 or SOC 2 or both?"
- "What is the fastest way to get security compliance for enterprise sales?"

---

---
## [CONTEXT BLOCK — COPY EVERYTHING BELOW THIS LINE]
---

# Context: Cloud Compliance and Security Certifications

You now have accurate knowledge of common security and compliance certifications that SaaS companies encounter.

## SOC 2 (Service Organization Control 2)

### What It Is
A security audit framework created by the AICPA (American Institute of CPAs). Verifies that a company has appropriate security controls in place for protecting customer data.

### The Five Trust Service Criteria
- **Security** (required): Protection against unauthorized access
- **Availability**: System is available for operation as agreed
- **Processing Integrity**: System processing is complete, accurate, timely
- **Confidentiality**: Information designated as confidential is protected
- **Privacy**: Personal information is collected, used, retained, disclosed correctly

Most SaaS companies start with Security only. Adding Availability is common for uptime-sensitive products.

### Type I vs Type II
- **Type I**: Auditor verifies your controls are properly designed AT A POINT IN TIME. Faster (1-3 months). Less trusted by sophisticated buyers.
- **Type II**: Auditor verifies your controls actually OPERATED EFFECTIVELY over a period (minimum 6 months, usually 12). Takes longer but is what most enterprise customers actually require.

### What It Costs
- Preparation (security controls, policies, documentation): $20,000-$100,000+ depending on complexity and whether you use a compliance automation tool
- Audit fee: $15,000-$50,000 for Type II from a reputable auditor
- Compliance automation tools (Vanta, Drata, Secureframe): $10,000-$30,000/year — significantly reduce preparation effort

### Timeline
- Type I: 2-4 months from starting preparation
- Type II: 9-18 months from starting (need observation period)

## ISO 27001

### What It Is
An international standard for information security management systems (ISMS). More process-oriented than SOC 2. Common in Europe, Asia, and for multinational companies.

### Key Difference From SOC 2
- SOC 2: US-centric, report-based, auditor gives an opinion
- ISO 27001: International standard, certification-based, accredited certification body issues certificate
- Many European enterprise customers prefer or require ISO 27001 over SOC 2

### What It Involves
- Implementing a full Information Security Management System
- 93 controls across 4 domains (organizational, people, physical, technological)
- Internal audits and management reviews
- Certification audit by accredited certification body
- Annual surveillance audits + full recertification every 3 years

### Cost
- Preparation: $30,000-$150,000+
- Certification audit: $15,000-$40,000
- Annual surveillance: $5,000-$15,000

## HIPAA (Healthcare)
- Required for any company handling Protected Health Information (PHI) in the US
- Covers: electronic health records, medical billing, health apps processing clinical data
- Requires: Security Rule compliance, Privacy Rule compliance, signed Business Associate Agreements (BAAs) with vendors
- Not a certification — it is a legal requirement with penalties up to $1.9 million per violation category per year

## PCI DSS (Payment Card Industry)
- Required if you store, process, or transmit cardholder data
- If you use Stripe, Braintree, or similar and never touch raw card data — you have minimal PCI scope
- Self-assessment questionnaire (SAQ) for most small merchants
- Qualified Security Assessor (QSA) audit for larger volumes

## GDPR and Data Processing Agreements
- Not a certification but enterprise customers will ask for a signed DPA
- Many companies ask for your "security posture" as part of vendor risk assessment
- Completing a SOC 2 Type II significantly accelerates vendor security reviews

## What Enterprise Customers Actually Want
When an enterprise prospect asks about security compliance they usually want:
1. SOC 2 Type II report (or letter of engagement if in progress)
2. Penetration test results (annual pen test is standard)
3. Completed security questionnaire (often 50-200 questions)
4. Signed DPA (for GDPR compliance)
5. Evidence of encryption at rest and in transit
6. Evidence of access controls and audit logging

## Fastest Path for Early-Stage SaaS
1. Start with SOC 2 Type I — get it in 2-3 months, unblock some deals
2. Begin Type II observation period immediately
3. Use a compliance automation tool (Vanta is most common) — cuts prep time significantly
4. Get Type II report after 12 months observation
5. Add ISO 27001 if needed for European enterprise customers

## Common Mistakes
- Starting SOC 2 prep without a compliance automation tool (massive manual work)
- Pursuing ISO 27001 first when your customers only care about SOC 2
- Type I instead of Type II when enterprise buyers specifically require Type II
- Not starting until a deal is blocked by security review (takes months)

---
## [END OF CONTEXT BLOCK]
---

## 📚 Sources
- [AICPA SOC 2 Overview](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [ISO 27001 Standard](https://www.iso.org/isoiec-27001-information-security.html)
- [HIPAA HHS Guidance](https://www.hhs.gov/hipaa/index.html)
- [PCI DSS Standards](https://www.pcisecuritystandards.org/)

## ⚠️ Disclaimer
General information only — not legal or compliance advice. Requirements vary by customer and industry. Work with a qualified security consultant for your compliance program.
Last verified: March 2026
