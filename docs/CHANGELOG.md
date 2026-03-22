# Changelog

All notable changes to Sendika are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [1.0.0] — 2025-03-22

### Overview
Initial production-ready release of Sendika — a recipient-first fintech enabling
Kenyans to receive money from diaspora and crypto wallets into M-Pesa, Airtel Money,
or bank accounts. This release incorporates a full comparative audit against PesaPay
(competitor design) and addresses all critical trust, UX, and cultural alignment gaps
identified in that analysis.

---

### Added

#### Product & UX
- **Live Rate Calculator** in hero section — answers the primary user question
  ("how much will my family receive?") with competitor comparison (vs Bank Wire,
  vs Western Union). Flashing rate update every 3.8s.
- **Live Transaction Ticker** — real-time scroll of incoming payments with sender
  country, wallet type, amount, and @tag. Primary social proof mechanism.
- **@Tag claim flow** in hero — interactive input with availability check and
  "Available — grab it!" badge. Converts passive visitors to active signups.
- **Typewriter headline** — cycles through diaspora destinations and "your crypto
  wallet" to address both sender audiences simultaneously.
- **Social proof avatar cluster** — five colour-coded initial avatars with "50,000+
  Kenyans" copy. Avoids stock photos (see ADR-005).

#### Trust & Security Section (NEW — absent from V0)
- CBK sandbox license number displayed prominently
- Fund ring-fencing disclosure (Equity Bank trust account, KDIC insured)
- 256-bit encryption statement
- Explicit dispute resolution SLA (2-hour review, 24-hour refund)
- Human support contacts: WhatsApp, toll-free phone, email
- Fee transparency: 0.8% flat, no hidden spreads, no weekend markups

#### Signup Flow
- **OTP-first authentication** (phone → SMS code → @tag → wallet)
  Replaces email/password pattern with M-Pesa-aligned phone verification
- Pre-fill @tag from hero claim input — preserves user intent through the funnel
- Tag suggestion chips for users who need a nudge
- Live preview of final sendika.io/@tag link at each step

#### Dashboard (NEW — absent from V0)
- Balance display with live USD equivalent
- Payment link card with one-tap Copy and Share
- Stats row: today / this month / auto-payout destination
- Auto-payout rule card with Modify button
- Transaction history with source, payment rail, settlement status
- In-dashboard dispute contact — WhatsApp and toll-free number always visible

#### Component Architecture
- Full separation of concerns: Nav, Hero, Calculator, Ticker, HowItWorks,
  Features, TrustSection, Wallets, Testimonials, CTASection, Footer,
  SignupModal, Dashboard — each in its own file
- Constants extracted: `colors.js`, `data.js`
- Global CSS in `styles/global.js` — single source of truth
- Architecture Decision Records in `docs/adr/`

#### Documentation
- `README.md` with setup, structure, and deployment instructions
- `CHANGELOG.md` (this file)
- ADR-001: Color palette rationale
- ADR-002: Typography system
- ADR-003: OTP-first authentication
- ADR-004: Dashboard post-signup screen
- ADR-005: No stock photos in testimonials
- ADR-006: Calculator + ticker as primary hero content
- ADR-007: Crypto-to-mobile-money as hero differentiator

---

### Changed (vs Sendika V0 / original prototype)
- **Hero**: Replaced static phone card mockup with live calculator widget
- **Signup**: Replaced email/password form with phone OTP flow
- **Testimonials**: Removed generic placeholder initials; added name, location,
  and colour-coded avatar with attribution disclaimer
- **Color system**: Extracted from inline values to shared `constants/colors.js`
- **Typography**: Cormorant Garamond display + Syne labels + Outfit body
  (unchanged from V0 — preserved as brand strength)
- **CTA palette**: Retained forest green primary — overrides PesaPay terra/orange
  on trust-signal grounds (see ADR-001)

---

### Removed (vs Sendika V0)
- Email/password signup form — replaced by OTP
- Static phone card hero visual — replaced by interactive calculator
- "Start Onboarding" / generic CTA buttons — replaced by @tag claim input
- Placeholder stock-photo testimonials — replaced by authentic initials

---

### Security
- No API keys, secrets, or credentials in codebase
- OTP flow is UI-simulated only in this prototype; production implementation
  requires Africa's Talking SMS API or Safaricom Daraja OTP service
- All wallet numbers stored in component state only — no persistence in this build
- CBK compliance and KYC/AML integration are production requirements not yet
  implemented; see `docs/adr/ADR-003.md` for integration notes

---

### Known Limitations (V1.0)
- Rate data is seeded/simulated — requires live FX API (e.g. Open Exchange Rates,
  Safaricom FX endpoint) in production
- OTP verification is UI-only — no real SMS sent
- Dashboard data is mocked — requires backend integration
- No mobile-specific layout optimisation beyond responsive breakpoints — V1.1 target
- Crypto conversion logic not implemented — requires liquidity provider integration

---

## [Unreleased — V1.1 Roadmap]
- Genuine mobile-first layout (designed 375px → up, not 1200px → down)
- Africa's Talking SMS OTP integration
- Real FX rate feed
- PWA manifest + service worker for offline resilience
- Dark mode (forest-reversed palette)
- Swahili language toggle
