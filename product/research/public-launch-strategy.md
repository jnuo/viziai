# ViziAI Public Launch Strategy

**Last updated:** 2026-02-28

---

## Vision

The easiest way to track blood test results across countries, languages, and family members. Built by a son tracking his dad's health.

---

## Growth Strategy: SEO-First, Multi-Country

### Core Thesis

People google health questions in their own language. We rank for those queries in every target market, in their language. The product is the answer.

### Target Markets (by launch order)

| Phase          | Language | Markets                      | Priority          | Rationale                                                                             |
| -------------- | -------- | ---------------------------- | ----------------- | ------------------------------------------------------------------------------------- |
| Live           | Turkish  | Turkey, diaspora             | Already live      | Core product, dad's health                                                            |
| Live           | Spanish  | Spain, Latin America         | Already supported | Locale shipped                                                                        |
| 1 (Q2-Q3 2026) | English  | Australia                    | High              | Proven demand (BloodTrack exists), no translation cost, small market to learn in      |
| 2 (Q3 2026)    | German   | Germany, Austria             | High              | Largest EU health market (23.45% share), 3M Turkish diaspora = built-in seed audience |
| 3 (Q4 2026)    | English  | UK                           | High              | Fastest-growing EU digital health market (19.6% CAGR), growing private lab market     |
| 4 (2027 H1)    | French   | France, Belgium, Switzerland | Medium            | Free gov health checks create PDF demand, 700K Turkish diaspora in France             |
| Skip           | English  | US                           | Not now           | HIPAA, hyper-competitive, 3-5x higher CAC. Let organic SEO bring US traffic           |
| Skip           | English  | Nordics                      | Not now           | Small populations, strong gov health systems reduce demand                            |

### Competitor Landscape

| Competitor    | Model                             | Markets                       | Threat Level                                              |
| ------------- | --------------------------------- | ----------------------------- | --------------------------------------------------------- |
| BloodTrack    | PDF extraction, free web app      | Australia                     | Direct — same core feature                                |
| Ornament      | PDF/photo upload + AI insights    | EU-wide (Swiss-based)         | Strong — multi-market, Health Store                       |
| InsideTracker | Subscription + blood test kits    | US-primary                    | Indirect — expensive ($179+/yr), bundles testing          |
| Carrot Care   | Bloodwork tracker app             | US/English                    | Direct — similar PDF upload                               |
| Aware         | Blood test service + tracking app | Germany, Austria, Netherlands | Different model — sells tests ($179/yr for 2 tests + app) |

**ViziAI's moat:** Multi-country, multi-language PDF extraction with family profiles. No competitor targets people who get blood tests in multiple countries. The Turkish diaspora wedge (3M in Germany, 700K in France, 500K in UK) is unreplicable.

### The Diaspora Wedge

| Country     | Turkish-heritage population | Strategic value                       |
| ----------- | --------------------------- | ------------------------------------- |
| Germany     | ~3 million                  | Primary seed market for German launch |
| France      | ~700K                       | French launch seed                    |
| UK          | ~500K                       | UK launch seed                        |
| Netherlands | ~469K                       | Future market                         |
| Belgium     | ~360-500K                   | French launch seed                    |
| Austria     | ~350K                       | German launch extension               |

These users have blood test PDFs in both Turkish and the local language. ViziAI already handles Turkish — adding German/French/English makes it the only tool that works for their situation.

**SEO content idea:** "How to track blood test results from Turkey and Germany in one app" — zero competition for this query.

### Content Engine

**Blog structure per country/language:**

- "How to read your blood test results in [country]"
- "How to track health records across multiple countries"
- "How to manage your parents' medical records from abroad"
- "What is [metric name] and what does it mean?"
- "Normal [metric] levels — when to worry"
- Country-specific: lab providers, health system quirks, common tests

**Interactive calculator / reference pages (SEO traffic magnets):**

Each metric gets its own page with:

- What the metric is, what it measures
- Normal ranges by age and sex (interactive — enter your age/sex, see your range)
- What high/low values mean (linked conditions)
- When to worry, when to see a doctor
- CTA: "Track your [metric] over time — upload your blood test for free"

Example pages:

- "Creatinine: Normal Levels by Age & Sex — What High Creatinine Means"
- "TSH Levels Explained — Thyroid Function Reference Ranges"
- "HbA1c Calculator — Is Your Blood Sugar Normal?"
- "Hemoglobin Levels by Age — When Low Iron Is a Problem"

These are high-volume informational queries with clear product CTA. Each page becomes a funnel entry point. Original content, not copied — add the calculator angle, multi-country ranges, and the tracking value prop that no medical site offers.

**Important:** Don't copy medical content. Write original educational pages with unique value (the calculator, the "track over time" angle, reference ranges by country). Google's E-E-A-T guidelines mean health content needs to be accurate and trustworthy — cite sources, be factual, don't make medical claims.

**Distribution:**

- SEO (primary — long-term compounding)
- Reddit: r/biohacking, r/longevity, r/health, country-specific subs, expat subs
- Local forums per market
- YouTube: short explainer videos on reading blood tests
- Post as Onur, the builder — authentic, not corporate

**Builder-led marketing:**

- Indie Hackers build log
- X/Twitter building in public
- "I built this to track my dad's health" story angle
- Comment in relevant threads with genuine value + link

---

## Product Gaps for Launch

### 1. Multi-Language Support

- [ ] Spanish, French, German, English UI (Turkish already live)
- [ ] Locale-aware metric names and reference ranges
- [ ] Blog/content infrastructure per language

### 2. Mobile Strategy — PWA First, Native Later

**Decision: Start with PWA.** Next.js 15 has built-in PWA support. Native apps only if we hit PMF.

**Phase 1 — PWA (1-2 weeks):**

- [ ] Add web app manifest (`web/src/app/manifest.ts`)
- [ ] Add service worker via Serwist for offline caching of dashboard + past results
- [ ] Build custom "Add to Home Screen" install banner for iOS (Safari won't prompt automatically)
- [ ] Camera upload via `<input type="file" capture="environment">` on mobile
- [ ] Push notifications via Web Push API (works on iOS 16.4+ when installed)
- [ ] Responsive/tablet layouts

**Phase 2 — Validate (2-3 months):**

- Ship PWA to dad and family, track: Do they install to Home Screen? Camera upload work? Push notifications reliable?

**Phase 3 — Native decision gate (only if PMF):**

- React Native with Expo for code sharing, or Capacitor (requires client/API refactor first)
- App Store presence becomes valuable at scale, not at current stage

**Why PWA first:**

- Existing Next.js stack is a perfect fit — no architecture change needed
- Users come via direct link sharing, not App Store browsing — SEO-first aligns with web
- Solo developer economics: 1 codebase vs 3
- Camera, push notifications, offline all work as PWA
- Reversible decision — PWA doesn't close the door to native later

**iOS PWA limitations to watch:**

- No automatic install prompt (need custom banner with instructions)
- Storage can be evicted after weeks of inactivity (~50MB limit)
- No background sync (push notifications work around this)
- Camera access via `<input capture>` more reliable than `getUserMedia()` in standalone mode

### 3. Own Domain & Brand

**Domain research results (2026-02-28):**

| Domain        | Status         | Cost                               | Notes                                                                                           |
| ------------- | -------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------- |
| viziai.app    | Available      | ~$15/yr                            | Best option — affordable, .app requires HTTPS, clear brand signal                               |
| viziai.health | Available      | ~$11-60/yr                         | Strong health signal, 47% higher CTR in healthcare searches. But closer to VIZIHealth trademark |
| viziai.ai     | Available      | ~$140+ initial (2yr min), ~$100/yr | Good AI signal, redundant ".ai" in name, pricier                                                |
| getviziai.com | Available      | ~$12/yr                            | Good as redirect/verbal domain                                                                  |
| viziai.com    | Taken (parked) | —                                  | Expires July 2026 — set backorder alert                                                         |
| vizi.ai       | For sale       | $28,999                            | Too expensive for current stage                                                                 |
| vizi.health   | Taken          | —                                  | Active product by VIZIHealth Solutions                                                          |

**Trademark warning:** "VIZI HEALTH SOLUTIONS" is a registered US trademark (health software). Using "Vizi" in health software is risky territory. "ViziAI" is distinct enough, but avoid combining "Vizi" + "Health" in branding.

**Recommendation:**

- [ ] Register **viziai.app** as primary domain (~$15/yr)
- [ ] Register **getviziai.com** as redirect + verbal domain (~$12/yr)
- [ ] Set backorder alert on viziai.com (expires July 2026)
- [ ] Landing page optimized for conversion per market
- [ ] SEO-ready blog infrastructure

### 4. Security as a Feature

- [ ] End-to-end encryption for stored health data
- [ ] "Your data is encrypted" badge on every relevant screen
- [ ] Security page explaining what we encrypt and how
- [ ] SOC2 / HIPAA awareness (even if not certified, show we care)
- [ ] GDPR compliance (required for EU markets anyway)
- [ ] Data export / delete account flow

### 5. Paid Tiers & Payments

- [ ] Stripe integration
- [ ] Free tier: unlimited profiles & sharing, 5 reports per profile, full trend history
- [ ] Pro tier ($4.99/mo | $39/yr): unlimited reports, data export (CSV + PDF), PDF cloud storage, email summaries, public share link
- [ ] Paywall UI (upgrade prompt when hitting 5-report-per-profile cap)
- [ ] Business entity setup (see [legal-business-setup.md](./legal-business-setup.md))

### 6. Marketing & Paid Ads

**Ad channel research (2026-02-28):**

| Channel            | CPC         | CPA (free signup) | Best for                                                                         |
| ------------------ | ----------- | ----------------- | -------------------------------------------------------------------------------- |
| Reddit             | $0.20-$1.50 | $15-$40           | Cheapest testing. r/biohacking, r/longevity, expat subs. High-intent researchers |
| Facebook/Instagram | $0.93-$1.47 | $30-$55           | Broader reach, personal story ads perform well. CPC dropped 37% entering 2026    |
| Google Ads         | $3-$7       | $60-$100+         | Highest intent but most expensive. Health keyword CPC ~$5 avg                    |

**Recommended budget: $300/month (after Stripe + landing page are live)**

| Channel    | Monthly spend | Expected outcome                                                                     |
| ---------- | ------------- | ------------------------------------------------------------------------------------ |
| Reddit Ads | $150          | ~100-300 clicks, 5-15 signups. Test 3 audiences (biohacking, expat, health-tracking) |
| Meta Ads   | $100          | ~70-100 clicks, 3-7 signups. Personal story angle                                    |
| Google Ads | $50           | ~10-15 clicks, 0-2 signups. Brand + exact match high-intent only                     |

**SEO vs Paid timeline:**

- Low-competition keywords ("blood test tracker [country]") rank in 2-4 months
- After 12 months, each blog post generates 60% more traffic than in first 6 months
- SEO compounds forever; paid ads stop when budget stops

**Non-negotiable rule:** Do not spend on ads until Stripe is live, landing page is optimized, and attribution tracking is set up.

**Action items:**

- [ ] Set up attribution tracking (UTM parameters, analytics)
- [ ] Start with $300/month Reddit-heavy split after payments go live
- [ ] Reddit: use "I built this to track my dad's blood tests across countries" angle
- [ ] Meta: personal story creative, target health-conscious 30-55 + expat communities
- [ ] Google: brand keywords + 2-3 exact match terms only
- [ ] Email sequences for onboarding + re-engagement
- [ ] Test for 7-10 day windows, kill losers, double down on winners

---

## Review Notes

_Add notes while reviewing research and refining strategy._

### Open Questions

- _All initial questions answered — see Research Findings below for details_

### Decisions Made

- **2026-02-27:** Switch extraction model to gpt-5-mini (90% cost savings, eval-validated)
- **2026-02-27:** SEO-first growth strategy, multi-country/multi-language
- **2026-02-27:** Legal setup moved to separate doc, not blocking launch planning
- **2026-02-28:** Market order: Australia → Germany → UK → France. Skip US/Nordics for now
- **2026-02-28:** PWA first, native only if PMF (Next.js 15 has built-in PWA support)
- **2026-02-28:** Domain: viziai.app (primary) + getviziai.com (redirect). Watch viziai.com expiry July 2026
- **2026-02-28:** Ad budget: $300/month Reddit-heavy split, only after Stripe + landing page live

### Ideas / Parking Lot

- Referral program ("invite your doctor")
- API for clinics / labs to integrate
- White-label for health clinics
- Wearable data integration (Apple Health, Google Fit)
- **Age/sex-specific reference ranges** — ranges for hemoglobin, creatinine, iron etc. vary by age and sex. Research how to model this (per-metric range table with age/sex dimensions?)
- **Metric name localization** — canonical names are stored in Turkish. Display layer needs a canonical → localized name mapping per language (reverse of the alias table). Stored data can stay Turkish, translation happens at render time

---

## Action Items

### Now

1. [x] ~~Finalize target market priority order~~ → Australia → Germany → UK → France
2. [x] ~~Research domain availability~~ → viziai.app (primary)
3. [ ] Register viziai.app + getviziai.com domains
4. [ ] Set backorder alert on viziai.com (expires July 2026)
5. [ ] Add English content/UI (already have locale infra from Spanish)
6. [ ] Add PWA support (manifest.ts + service worker + install banner)

### Next (Pre-Launch)

1. [ ] Add German UI + metric aliases for German lab reports
2. [ ] Build blog infrastructure (per-language SEO pages)
3. [ ] Write first 5 SEO articles (English + Spanish, include diaspora-angle content)
4. [ ] Set up Stripe + paywall
5. [ ] Set up attribution tracking (UTM + analytics)
6. [ ] Start Indie Hackers build log
7. [ ] Create X/Twitter account for ViziAI

### Later (Post-Launch)

1. [ ] Start $300/month ad spend (Reddit-heavy) once Stripe + landing page live
2. [ ] Add French UI + investigate HDS requirement for France
3. [ ] Security audit + encryption + compliance page
4. [ ] Product Hunt launch
5. [ ] Native iOS/Android apps (only if PMF validated)
6. [ ] YouTube content

---

## Regulatory Requirements by Market

| Market      | Framework                                                 | Effort | Blocking?                           |
| ----------- | --------------------------------------------------------- | ------ | ----------------------------------- |
| Australia   | Australian Privacy Act, no health-specific app regulation | Low    | No                                  |
| Germany     | GDPR + German Federal Data Protection Act. DiGA optional. | Medium | No                                  |
| UK          | UK GDPR (post-Brexit equivalent)                          | Low    | No                                  |
| France      | GDPR + HDS (health data hosting certification)            | High   | Potentially                         |
| Austria     | GDPR                                                      | Low    | No                                  |
| Switzerland | nDSG (Swiss data protection, GDPR-equivalent)             | Medium | No                                  |
| US          | HIPAA                                                     | High   | Yes — different architecture needed |

For all EU markets: explicit consent, privacy policy in local language, data export/deletion, ideally EU-hosted data.

---

## Related Docs

- [Business Model & Pricing](./business-model-pricing.md) — Segments, value prop, pricing tiers, unit economics
- [SEO & ASO Research](./seo-aso-research.md) — Keywords, competition, content strategy, technical SEO
- [Legal & Business Setup](./legal-business-setup.md) — Autónomo, Estonia e-Residency, company options
- [Evals](../evals/README.md) — AI extraction quality tracking
- [Brand Guidelines](../brand-guidelines/BRAND.md) — Colors, typography, tone
