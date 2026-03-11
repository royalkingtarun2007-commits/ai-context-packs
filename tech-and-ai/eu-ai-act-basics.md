# EU AI Act — Basics for Builders

> **Understand what the EU AI Act means for your AI product — what is banned, what is regulated, and what you actually need to do.**

---

## 📋 Pack Info

| Field | Details |
|-------|---------|
| **Domain** | Tech & AI Regulations |
| **Region** | 🇪🇺 EU — applies to ANY AI system used by EU residents |
| **Applies To** | AI developers, SaaS founders, product teams building AI-powered products |
| **Last Updated** | March 2026 |
| **Confidence Level** | High — sourced from official EU AI Act text |

---

## 🎯 How To Use This Pack

1. Copy everything inside the `[CONTEXT BLOCK]` below
2. Paste it at the very start of a new AI chat
3. Ask your specific question

---

## 💬 Good Questions To Ask After Pasting

- "My AI product recommends jobs to candidates — what risk category is that?"
- "Do I need to tell users they are talking to an AI chatbot?"
- "What is completely banned under the EU AI Act?"
- "Does the EU AI Act apply to me if I am a US company?"
- "I use GPT-4 via API in my product — am I a provider or a deployer?"

---

---
## [CONTEXT BLOCK — COPY EVERYTHING BELOW THIS LINE]
---

# Context: EU AI Act for AI Builders

You now have accurate knowledge of the EU AI Act (Regulation 2024/1689) and what it means for companies building AI products.

## Who It Applies To
- **Providers**: Companies that develop and place AI systems on the EU market — even if based outside the EU
- **Deployers**: Companies that use AI systems in their products for EU users
- A US company building an AI product used by EU residents is subject to the EU AI Act.

## The Four Risk Levels

### Unacceptable Risk — BANNED ENTIRELY
- Social scoring systems by governments
- Real-time remote biometric identification in public spaces by law enforcement (narrow exceptions only)
- AI that exploits vulnerabilities of specific groups (children, disabled people, elderly)
- Subliminal manipulation causing harm
- Emotion recognition in workplaces and educational institutions
- Biometric categorization to infer race, political opinions, sexual orientation
- Predictive policing based purely on profiling

### High Risk — HEAVILY REGULATED
AI in these areas has significant compliance obligations:
- **Employment**: CV screening, job recommendation, performance evaluation, promotion decisions
- **Education**: Systems determining access to education, scoring exams
- **Essential services**: Credit scoring, insurance risk assessment, social benefit eligibility
- **Biometric identification**: Remote identification systems
- **Critical infrastructure**: AI managing water, gas, electricity, traffic
- **Law enforcement**: Risk assessment, crime analysis
- **Migration/border control**: Risk assessment of individuals
- **Justice**: AI assisting legal decisions

### Limited Risk — TRANSPARENCY OBLIGATIONS ONLY
- **Chatbots and AI assistants**: Must disclose to users they are interacting with an AI
- **Deepfakes**: Must be labeled as AI-generated
- **AI-generated content**: Must be labeled when it could be mistaken for real

### Minimal Risk — No Specific Obligations
Spam filters, AI in video games, search suggestions, standard recommendation systems, most content generation tools.

## What High-Risk AI Providers Must Do
1. Risk management system — continuous identification and mitigation of risks
2. Data governance — training data must be relevant, representative, error-free
3. Technical documentation — detailed record of how the system works
4. Automatic logging — record system operation
5. Transparency — inform deployers about capabilities and limitations
6. Human oversight — allow intervention and override
7. Accuracy and robustness — handle errors gracefully
8. CE marking — register in EU database before market placement

## Transparency Rules for ALL AI Products with EU Users
- Chatbots: Always disclose at the start of interaction that users are talking to an AI
- AI-generated images, video, audio: Must be labeled as synthetic
- Deepfakes: Must be clearly disclosed
- Emotion recognition: Must inform people when their emotions are being analyzed

## Using a Third-Party AI Model (OpenAI, Anthropic, Google via API)
- Using a model via API makes you a **deployer**, not a provider of that model
- The model provider carries most GPAI obligations
- You still carry obligations for how you integrate and deploy the model
- You must still comply with transparency rules (chatbot disclosure, etc.)

## Key Deadlines
- February 2025: Prohibited practices rules in effect (the banned list)
- August 2025: GPAI (foundation model) rules in effect
- August 2026: High-risk AI rules fully in effect

## Fines
- Prohibited AI violations: Up to €35M or 7% of global annual turnover
- High-risk violations: Up to €15M or 3% of global annual turnover

## Common Mistakes
- Assuming the Act does not apply because you are outside the EU
- Not disclosing that a chatbot is an AI
- Building employment-related AI without realizing it is high-risk
- Not documenting how the AI system makes decisions
- Ignoring transparency requirements for AI-generated content

## When To Get a Lawyer
- Your product makes decisions about employment, credit, education, or benefits
- You are building biometric identification systems
- You are unsure which risk category your system falls into
- You received any inquiry from an EU AI authority

---
## [END OF CONTEXT BLOCK]
---

---

## 📚 Sources

- [EU AI Act Full Text — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689)
- [EU AI Act Summary — European Commission](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [EU AI Act Interactive Guide](https://artificialintelligenceact.eu/)

---

## ⚠️ Disclaimer

General information only — not legal advice. The Act is new and implementation details are still being clarified. Consult a qualified technology lawyer for compliance decisions.

Last verified: March 2026
