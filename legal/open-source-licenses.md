# Open Source Licenses — What They Actually Mean

> **Understand MIT, GPL, Apache, and other licenses before you use open source code in your product.**

---

## 📋 Pack Info

| Field | Details |
|-------|---------|
| **Domain** | Legal & Compliance |
| **Region** | 🌍 Global |
| **Applies To** | Developers, founders, anyone using or releasing open source software |
| **Last Updated** | March 2026 |
| **Confidence Level** | High |

---

## 🎯 How To Use This Pack

1. Copy everything inside the `[CONTEXT BLOCK]` below
2. Paste it at the very start of a new AI chat
3. Ask your specific question

---

## 💬 Good Questions To Ask After Pasting

- "I want to use a GPL library in my commercial SaaS — is that a problem?"
- "What does MIT license actually require me to do?"
- "Can I use Apache 2.0 licensed code in a closed-source product?"
- "What is the difference between GPL and LGPL?"
- "I want to release my project as open source — which license should I use?"

---

---
## [CONTEXT BLOCK — COPY EVERYTHING BELOW THIS LINE]
---

# Context: Open Source Licenses

You now have solid knowledge of common open source licenses, what they permit, and what they require.

## The License Spectrum
Open source licenses range from permissive (few restrictions) to copyleft (must share changes).

**Permissive** → MIT, BSD, Apache 2.0
**Weak Copyleft** → LGPL, MPL
**Strong Copyleft** → GPL, AGPL

## The Most Common Licenses

### MIT License
- **Permissions**: Use, copy, modify, distribute, sublicense, sell
- **Requirements**: Include the original copyright notice and license text
- **Commercial use**: Allowed in closed-source products
- **Summary**: Do whatever you want, just keep the copyright notice. Most permissive popular license.

### Apache 2.0
- **Permissions**: Use, copy, modify, distribute, sublicense, sell
- **Requirements**: Include copyright notice, license text, and notice of changes
- **Patent grant**: Explicitly grants patent rights from contributors — protects users
- **Commercial use**: Allowed in closed-source products
- **Summary**: Like MIT but with explicit patent protection. Good for enterprise use.

### BSD 2-Clause / 3-Clause
- Very similar to MIT with minor variations
- 3-Clause adds a non-endorsement clause (cannot use project name to endorse your product)
- Commercial use: Allowed in closed-source products

### GPL v2 / GPL v3 (GNU General Public License)
- **Copyleft**: If you distribute software that USES GPL code, your entire software must also be GPL
- **Requirements**: Must release source code, must use GPL license, must include license text
- **Commercial use**: You can charge for GPL software but must provide source code
- **Closed-source products**: Cannot include GPL code in a closed-source distributed product
- **SaaS exception**: Using GPL code in a SaaS where you do not distribute software to users — DOES NOT trigger GPL obligations (you are not distributing)
- **v3 additions**: Addresses patents and tivoization (hardware restrictions)

### LGPL (Lesser GPL)
- Weaker copyleft than GPL
- You can USE an LGPL library in a closed-source product IF you link dynamically (not statically)
- If you modify the LGPL library itself, changes must be released under LGPL
- Common for libraries intended to be used in both open and closed software

### AGPL (Affero GPL)
- Strongest copyleft — closes the "SaaS loophole" of GPL
- If users interact with your software over a network (web app, API), you must release source code
- Using AGPL code in your SaaS REQUIRES you to open source your entire codebase
- Many companies explicitly ban AGPL code

### MPL 2.0 (Mozilla Public License)
- File-level copyleft — only the modified MPL files must stay open, not your whole codebase
- Good middle ground for libraries
- Compatible with GPL v2 and v3

### Creative Commons (CC)
- Designed for content (images, text, data), not software
- CC BY: Attribute the creator
- CC BY-SA: Share-alike (similar to copyleft for content)
- CC0: Public domain dedication — no restrictions at all

## Quick Reference for Commercial SaaS Use

| License | Use in closed SaaS | Must open source? |
|---------|-------------------|-------------------|
| MIT | ✅ Yes | ❌ No |
| Apache 2.0 | ✅ Yes | ❌ No |
| BSD | ✅ Yes | ❌ No |
| LGPL | ✅ Yes (dynamic link) | Only LGPL files if modified |
| GPL v2/v3 | ✅ If not distributing software | Only if distributing |
| AGPL | ⚠️ Risky — network use triggers | ✅ Yes, if users interact via network |
| AGPL | ❌ Avoid in commercial SaaS | ✅ Yes |

## Common Mistakes
- Using AGPL code in a SaaS without realizing it requires open sourcing your codebase
- Assuming all open source is free to use in commercial products without checking the license
- Statically linking an LGPL library (triggers stronger LGPL obligations)
- Forgetting to include license text when distributing MIT/Apache code
- Confusing "open source" with "no restrictions"

## When To Get a Lawyer
- You are building a commercial product with significant GPL or AGPL dependencies
- You are releasing your own code and choosing a license for a business-critical project
- A competitor or licensor has contacted you about license compliance

---
## [END OF CONTEXT BLOCK]
---

---

## 📚 Sources

- [Open Source Initiative — License List](https://opensource.org/licenses)
- [GNU License Descriptions](https://www.gnu.org/licenses/licenses.html)
- [Choose a License](https://choosealicense.com/)
- [TLDR Legal](https://tldrlegal.com/)

---

## ⚠️ Disclaimer

General information only — not legal advice. License interpretation can be complex in edge cases. Consult a lawyer for commercial-critical licensing decisions.

Last verified: March 2026
