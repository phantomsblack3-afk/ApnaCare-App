# web-prototype
Voice-first, large-print Android elder-care app in Kotlin &amp; Jetpack Compose. Features a front-page Gemini AI voice assistant (EN/HI/MR), live weather, instant SOS with GPS &amp; health card, daily reminders, medicine tracking, and Play-safe / auto-SMS builds.
## About ApnaCare
**ApnaCare** is a simple, high-contrast, voice-first Android app designed to help older adults use smartphones with confidence and stay safe every day.

With one big **`ASK AI • SPEAK`** button on the home screen, seniors can talk naturally in **English, हिन्दी, or मराठी** to ask any question via **Gemini AI**, check live weather, manage daily medicine reminders, and send an **Instant SOS alert** with their GPS location and Emergency Health Card to family and hospital contacts.

- **Two build flavors:** `play` (Google Play policy-safe, opens Messages pre-filled) and `direct` (automatic background SOS SMS).
- **Privacy-first:** All personal data (contacts, medicines, reminders, health profile) stays locally on the phone. Includes a Cloudflare Worker proxy template (`proxy/cloudflare-worker.js`) to keep API keys out of public builds.
- **Future Scope:** Wear OS / smartwatch health tracking (heart rate, SpO₂, fall detection) and automated daily evening health reports for family members.
