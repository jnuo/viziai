# ViziAI Project Plan

**Last updated:** 2026-02-28
**Source:** Consolidated from all research docs in `product/research/`
**Strategy:** Growth-first, low-cost. Ship free product fast, start SEO clock, monetize once users are hitting the cap.

---

## Two Parallel Tracks

```
TRACK A (product + growth) — you control the timeline
  Domain → English UI → PWA → Deploy to viziai.app → Blog → SEO articles → Users

TRACK B (money) — external bottleneck
  Business entity (weeks) → Stripe → Paywall → First revenue

Start both NOW. Track A ships fast. Track B catches up.
By the time Stripe is ready, free users are already hitting the 5-report cap.
```

---

## Phase 1: Ship the Free Product (weeks 1-3)

_Goal: Get the product live on viziai.app with English support. Start getting users._

- [ ] Register viziai.app + getviziai.com (~$27/yr total)
- [ ] Set backorder alert on viziai.com (expires July 2026)
- [ ] English UI locale (infra exists from Spanish — mostly translations)
- [ ] PWA support (manifest.ts + service worker + install banner)
- [ ] Camera upload on mobile
- [ ] Report cap enforcement (5 per profile — show "Pro coming soon" at cap)
- [ ] Privacy policy (EN + TR + ES — required for health data trust)
- [ ] Deploy to viziai.app
- [ ] **Start business entity process** (Autónomo — runs in background for weeks)

## Phase 2: SEO Engine (weeks 3-6)

_Goal: Start the SEO clock. Content takes 2-4 months to rank — every day counts._

- [ ] Blog infrastructure (per-language pages on viziai.app)
- [ ] Landing page (conversion-optimized, on viziai.app)
- [ ] First 5 SEO articles (EN + ES, diaspora-angle content)
- [ ] Interactive calculator pages (metric reference — high-volume traffic magnets)
- [ ] Indie Hackers build log ("I built this for my dad")
- [ ] X/Twitter account — building in public
- [ ] Start posting in Reddit communities (r/biohacking, r/longevity, expat subs)
- [ ] Responsive / tablet layout polish

_All free channels. $0 spend._

## Phase 3: Monetization (weeks 6-10)

_Goal: Turn the paywall on. Business entity should be done by now._

**Blocked by:** Business entity (started in Phase 1)

- [ ] Stripe integration
- [ ] Paywall UI (upgrade prompt when hitting 5-report cap)
- [ ] Pricing page
- [ ] Monthly ($4.99/mo) + annual ($39/yr) billing
- [ ] PPP pricing for Turkey (99 TRY/mo, 799 TRY/yr)
- [ ] Pro features: data export (CSV + PDF)
- [ ] Pro features: PDF cloud storage (keep originals)
- [ ] Pro features: public share link (read-only URL for doctors)
- [ ] Cancellation → read-only flow
- [ ] Attribution tracking (UTM + analytics — must be live before ads)

## Phase 4: Paid Growth (month 3+)

_Goal: Pour fuel on what's working. Only after Stripe + landing page + attribution._

- [ ] $300/mo ad spend — Reddit-heavy ($150 Reddit, $100 Meta, $50 Google)
- [ ] Email summaries (Pro feature — drives retention + re-subscription)
- [ ] Security page + encryption badge
- [ ] GDPR compliance hardening (consent, export, delete flows)

## Phase 5: Market Expansion (month 4+)

_Goal: Expand to new languages/markets. Only after PMF signals._

- [ ] German UI + metric aliases for German lab reports
- [ ] Country-specific SEO content (DE, UK, AU)
- [ ] French UI (investigate HDS requirement first)
- [ ] Scale ad spend based on what's converting

---

## Decisions Log

All decisions made during the research phase:

| Date       | Decision                         | Rationale                                                     | Source Doc                |
| ---------- | -------------------------------- | ------------------------------------------------------------- | ------------------------- |
| 2026-02-27 | Switch AI model to gpt-5-mini    | 90% cost savings, eval-validated quality                      | business-model-pricing.md |
| 2026-02-27 | SEO-first growth strategy        | Compounds over time, $0 marginal CAC                          | public-launch-strategy.md |
| 2026-02-28 | Market order: AU → DE → UK → FR  | Proven demand in AU, 3M Turkish diaspora in DE                | public-launch-strategy.md |
| 2026-02-28 | Skip US market for now           | HIPAA complexity, hyper-competitive, 3-5x higher CAC          | public-launch-strategy.md |
| 2026-02-28 | PWA first, native only if PMF    | Solo dev economics, Next.js 15 has built-in PWA support       | public-launch-strategy.md |
| 2026-02-28 | Domain: viziai.app (primary)     | Affordable ($15/yr), .app requires HTTPS, clear brand         | public-launch-strategy.md |
| 2026-02-28 | 2-tier pricing: Free + Pro       | Keep it simple — one upgrade decision, one price              | business-model-pricing.md |
| 2026-02-28 | Profiles + sharing are free      | Sharing is a growth loop — gating it kills virality           | business-model-pricing.md |
| 2026-02-28 | 5 reports per profile (free cap) | Enough for aha moment (3+ reports), hits cap within 1-2 years | business-model-pricing.md |
| 2026-02-28 | No data deletion on cancel       | Read-only mode builds trust with health data                  | business-model-pricing.md |
| 2026-02-28 | $300/mo ad budget (Reddit-heavy) | Only after Stripe + landing page + attribution are live       | public-launch-strategy.md |
| 2026-02-28 | Watch viziai.com expiry          | Expires July 2026, set backorder alert                        | public-launch-strategy.md |

---

## Further Research Needed

- **Age/sex-specific reference ranges** — Ranges for hemoglobin, creatinine, iron etc. vary by age and sex. Need to research how to model this (per-metric range table with age/sex dimensions?)
- **Metric name localization** — Canonical names stored in Turkish. Display layer needs canonical → localized name mapping per language. Stored data stays Turkish, translation at render time
- **HDS requirement for France** — Health data hosting certification may be required. Investigate before French market entry
- **PPP pricing implementation** — How to detect user's country and apply correct pricing in Stripe
- **Email deliverability** — Which service for transactional + summary emails? Resend, Postmark, or SendGrid?

---

## Controls & Risk Mitigations

| Risk                                                 | Mitigation                                                                                               |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1-month subscribe, batch upload, cancel              | Accept for now — ongoing value (new tests, email summaries, PDF storage) drives re-subscription          |
| viziai.com trademark proximity to VIZIHealth         | "ViziAI" is distinct enough, but avoid combining "Vizi" + "Health" in branding                           |
| iOS PWA storage eviction (50MB, weeks of inactivity) | Service worker caches dashboard + past results; critical data is server-side                             |
| HIPAA exposure from US traffic                       | Don't market to US, but allow organic sign-ups. No US-specific compliance until intentional market entry |
| Health content E-E-A-T (Google quality)              | Original content only, cite sources, no medical claims, add calculator angle for unique value            |
| French HDS requirement                               | Investigate before French launch — may need EU-hosted data or certified hosting                          |
| Single-developer bus factor                          | Keep architecture simple, document decisions, use managed services (Neon, Vercel, QStash)                |
