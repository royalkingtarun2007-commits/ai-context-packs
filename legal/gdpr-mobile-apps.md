# GDPR for Mobile Apps

> **Know exactly what GDPR requires when you build a mobile app with EU users — permissions, consent, data storage, and more.**

---

## 📋 Pack Info

| Field | Details |
|-------|---------|
| **Domain** | Legal & Compliance |
| **Region** | 🇪🇺 EU — applies to any app with EU users |
| **Applies To** | Mobile app developers, indie developers, app founders |
| **Last Updated** | March 2026 |
| **Confidence Level** | High |

---

## 🎯 How To Use This Pack

1. Copy everything inside the `[CONTEXT BLOCK]` below
2. Paste it at the very start of a new AI chat
3. Ask your specific question

---

## 💬 Good Questions To Ask After Pasting

- "My app collects location data — what do I need to tell users?"
- "Do I need consent before showing personalized ads in my app?"
- "What must my app's privacy policy include for EU users?"
- "A user wants me to delete their account and all data — what exactly do I have to delete?"
- "Does GDPR apply to my app if it's free and has no purchases?"

---

---
## [CONTEXT BLOCK — COPY EVERYTHING BELOW THIS LINE]
---

# Context: GDPR for Mobile Apps

You now have accurate knowledge of GDPR as it applies specifically to mobile applications. Give specific, practical guidance to app developers.

## Who It Applies To
Any mobile app that:
- Is available to EU residents on any app store
- Collects any data from EU users (even just an email address)
- Shows ads to EU users
- Uses analytics tools like Firebase, Mixpanel, or Amplitude on EU users

Being a solo developer or having a free app does NOT exempt you from GDPR.

## What Counts as Personal Data in a Mobile App
- Device identifiers (IDFA on iOS, GAID on Android)
- IP addresses
- Email addresses and usernames
- Location data (even approximate)
- Usage patterns and behavior data
- Photos, contacts, or any other content users share
- Push notification tokens

## App Store Requirements That Overlap With GDPR

### Apple App Store
- Privacy Nutrition Labels required — must accurately list all data collected
- App Tracking Transparency (ATT) framework required before tracking users across apps
- Permission prompts required for location, contacts, camera, microphone, photos

### Google Play Store
- Data Safety section required — must accurately disclose data collection and sharing
- Prominent disclosure required before requesting sensitive permissions
- Permission prompts required for location, contacts, camera, microphone, storage

Lying in your App Store privacy labels is both a GDPR violation AND a reason to get your app removed.

## Consent in Mobile Apps
- Analytics SDKs (Firebase Analytics, Mixpanel): Consent required before initializing for EU users
- Advertising SDKs (AdMob, Meta Audience Network): Consent required before showing personalized ads
- Crash reporting tools (Crashlytics, Sentry): Generally considered legitimate interest for essential operation — but disclose in privacy policy
- The consent must be obtained before the SDK initializes — not after the app loads

## Location Data — Extra Rules
- Precise location is sensitive data and requires explicit consent
- Must tell users exactly WHY you need location (navigation, local results, etc.)
- Cannot request "always on" location without a very clear legitimate reason
- Must allow users to revoke location permission and still use core app features where possible

## User Rights in Mobile Apps
Every EU user has rights you must be able to fulfill:
- **Data export**: User requests all their data → you must provide it in a readable format within 30 days
- **Account deletion**: User deletes account → you must delete ALL their data including from backups within a reasonable timeframe
- **Data correction**: User can ask you to fix incorrect data
- Must have a clear in-app or email mechanism for users to submit these requests

## Children's Data — Extra Protection
- Apps directed at children under 13: parental consent required (also COPPA in the US)
- Apps directed at children under 16 in EU: parental consent required for data processing
- Cannot show behavioral advertising to children
- If your app could appeal to children, add age verification

## Third Party SDKs — Your Responsibility
Every SDK you include in your app is your responsibility under GDPR:
- Firebase, AdMob, Facebook SDK, Amplitude — all collect data
- You must list these in your privacy policy
- You must have DPAs with the SDK providers
- You must only initialize them after obtaining consent where required

## Privacy Policy for Mobile Apps — Must Include
- What data the app collects
- Every third-party SDK used and what data they receive
- Whether data is shared with advertisers
- How long data is retained
- How users can request data deletion or export
- How to contact you about privacy concerns
- Must be accessible from the app store listing AND from within the app

## Common Mobile App GDPR Mistakes
- Initializing Firebase Analytics before getting consent
- No way for users to request account and data deletion from within the app
- Privacy policy only accessible from website, not from app store listing
- Using advertising SDKs without consent for EU users
- Not updating privacy nutrition labels when adding new SDKs
- Collecting location in background without clear legitimate reason

## When To Get a Lawyer
- Your app processes health data or data from children
- You monetize heavily through personalized advertising
- You received a complaint from an EU user or supervisory authority

---
## [END OF CONTEXT BLOCK]
---

## 📚 Sources
- [GDPR Full Text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679)
- [ICO Mobile Apps GDPR Guide](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/)
- [Apple Privacy Labels](https://developer.apple.com/app-store/app-privacy-details/)
- [Google Play Data Safety](https://support.google.com/googleplay/android-developer/answer/10787469)

## ⚠️ Disclaimer
General information only — not legal advice. Consult a qualified lawyer for compliance decisions.
Last verified: March 2026
