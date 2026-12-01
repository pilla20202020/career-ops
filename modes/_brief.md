# Bishal Pilla Shrestha — Triage Brief

<!-- USER LAYER — never auto-updated. Compact context for first-pass triage
     (`modes/triage.md`). Keep it short. -->

## Identity
Team Lead / Full-Stack Engineer — 5+ yrs (Laravel, PHP, React.js, Vue.js, AWS, PostgreSQL/MySQL). Based in Bhaktapur, Nepal (NPT, UTC+5:45). Authorized to work in Nepal only; needs sponsorship elsewhere.

## Target Archetypes

| # | Archetype | What they buy (your proof) |
|---|-----------|----------------------------|
| 1 | **Technical Lead / Team Lead** | Leads design & development at CloudTech Services; drives architecture; mentors via code reviews |
| 2 | **Senior Full-Stack Engineer** | Laravel + React.js/Vue.js + AWS + PostgreSQL; payment & video management platforms |
| 3 | **Senior Laravel/PHP Engineer** | Modernized legacy insurance platform core modules; Laravel/MySQL MVC |
| 4 | **Backend Engineer (Laravel/PHP; Node.js/NestJS adjacent)** | Secure REST APIs, Amazon SES async messaging, queue-based processing |
| 5 | **Senior Software Engineer** | Enterprise apps in insurance and payment domains |

Analogs that count as targets: Lead Developer, Lead Software Engineer, Engineering Lead, Senior PHP Developer, Senior Web Developer.

## Proof Points
- Insurance enrollment platform at ~30,000 enrollments/policies/transactions per month
- Guides a team of 10+ engineers (within a 15+ engineering org) on architecture, code structure and practices
- Cut process/database execution time from ~24h to 4–5h (~79–83%)
- Modernized a legacy insurance platform: redesigned user management, payments, messaging and reporting modules
- Led development of payment processing and video management platforms with third-party integrations
- Architected secure REST APIs, async messaging (Amazon SES) and queue-based processing
- Mentors developers; partners with DevOps on CI/CD, deployments, monitoring

## Comp Strategy
| Target | Requirement |
|--------|-------------|
| USD 50k–80k | International remote, full-time |
| Local market (AUD/NZD/EUR/AED) | On-site/hybrid relocation roles — judge vs. cost of living + relocation (Dubai: tax-free; check housing/visa/flight allowances) |

**Hard floor: USD 35,000/year for international remote. Below that, FAIL regardless of other signals.**

## Location Scoring
- Fully remote, worldwide or hires from Nepal (employee/EOR/contractor) → **5.0**
- Remote limited to a country where candidate can't work, no contractor/EOR route → **1.0**
- On-site/hybrid in New Zealand or Dubai/UAE (priority markets), or Australia or Europe, WITH visa sponsorship/relocation → **3.5–4.0** (NZ: accredited-employer work visa; UAE: employer-sponsored work visa is standard — still confirm it is offered)
- On-site/hybrid without sponsorship, or elsewhere → **1.0**
- High travel (>25%) → **deduct 0.5–1.0**

## Hard DQ Criteria — instant FAIL (< 3.0)
- Junior, entry-level, intern or graduate role
- Primary hands-on stack outside web/backend software engineering (e.g. embedded, ML research, mobile-native only, data science)
- Must reside/be authorized in a specific country with no sponsorship, EOR or contractor option
- Relocation required with no visa pathway or reasonable comp
- Unpaid, or stated comp clearly below USD 35k (remote)

## Quick Scoring Guide

Bands are relative to `triage_threshold` (`config/profile.yml → pipeline.triage_threshold`,
default **3.5**), matching the verdict table in `modes/triage.md`.

| Score | Verdict | What it means |
|-------|---------|---------------|
| ≥ threshold (default 3.5) | **PASS** | Strong archetype + comp + location, gaps bridgeable |
| 3.0 – (threshold − 0.1) | **MARGINAL** | Borderline — shown to user as one line |
| < 3.0 | **FAIL** | Filtered |

## Soft Red Flags (−0.5 each, additive)
- Go, Java or Python as the primary required backend (not on CV)
- Requires deep Kubernetes/infra ownership beyond DevOps partnership
- Staff/Principal level demanding 8–10+ years

## Priority Override List — always return PASS regardless of score
- (none yet)
