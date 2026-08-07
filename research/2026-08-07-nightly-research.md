# Nightly Research — 2026-08-07

## Tonight's focus

First run: apply Dan Martell's automation/delegation framework and Alex Hormozi's sales/offer/retention frameworks to EPIC Suite's *actual current codebase* (not the state described in the standing prompt, which is out of date — see below).

---

## Key findings

### 0. The repo has moved past the prompt's mental model of it (grounding correction)

The standing task description expects a `README.md`, `SALES_COCKPIT_SPEC.md`, `prototype/*.html`, and a `supabase/schema.sql` in-repo. None of those exist at HEAD. What's actually there is a shipped, six-tool suite (`referral/`, `setter/`, `success/`, `admin/`, `ledger/`, `live/` = Closer) sitting behind a real, unified Supabase-Auth login with a role-rank gate (`owner=5 > cs=4 > closer=3 > bdr=2 > partner=1`), plus a `beta/` mirror tree and a `DEPLOY.md`-documented beta→review→promote process. This finding itself matters: the product is materially further along than "needs to be fully functional" implies — the gaps are specific and closeable, not foundational.

**Per-tool real-vs-mock status** (file:line citations from direct repo read):

| Tool | Auth | Core workflow data |
|---|---|---|
| Referral Partner (`referral/index.html`) | Real | Real — queries `referrals`/`commissions`/`bookings` tables directly (`referral/index.html:232-234`) |
| Setter (`setter/index.html`) | Real | Real — `prospects`/`follow_ups`/`bookings` + Calendly edge functions |
| Client Success (`success/index.html`) | Real | **Hardcoded demo array**, e.g. `{id:'renee',...}` (`success/index.html:197-199`) — no `.from('prospects')` call anywhere in the file |
| Closer (`live/index.html`) | Real | Mixed — real leads when Sales Hub has them (`usingRealLeads`, line ~1013), else falls back to a scripted demo call; 💳 Pay sends a real Stripe link but **payment confirmation is not wired** — "a live 'paid' status needs the Stripe webhook, coming with the backend" (CHANGELOG.md:812) |
| Admin (`admin/index.html`) | Real | Mixed, **self-labeled** `<span class="demo">Demo data</span>` (line 162) for the funnel/commission/leaderboard block; Team, 💡 Suggestions, Sales Hub sync, Fathom sync are real |
| Epic Life Ledger (`ledger/index.html`) | Real, owner-only | N/A by design — a client-side financial modeling tool, explicitly disclosed as illustrative |

### 1. Where engineering time has actually gone (CHANGELOG.md, last ~20 entries)

The changelog is dominated almost entirely by the **Epic Life Ledger**: builds b33 through b47 (~15 separate shipped builds) landed in roughly the last month, covering AIUL rider design, a 4-step "Lock in your plan" wizard, Monte Carlo stress testing, a 7-page PDF member report, and a new "10-pay design" income-projection engine. By contrast, the Closer's payment-confirmation webhook and Client Success's data wiring — both blockers on the *actual selling loop* — have sat undocumented/unaddressed across that same window. Also notable: `beta/ledger` is 2 builds ahead of live (b47 vs b45) and `beta/setter` is 1 build ahead (a real "Text Roadmap" SMS nurture feature), **neither promoted nor logged in CHANGELOG.md** — the changelog stopped being updated at the 1.52.12/b45 promotion.

### 2. Dan Martell — Buyback Principle, applied

- The core mechanic: calculate a personal "Buyback Rate," then use it as a filter — anything worth less than that rate per hour should be delegated, automated, or dropped from the calendar ([readingraphics.com summary](https://readingraphics.com/book-summary-buy-back-your-time/), [Baylor Keller Center](https://kellercenter.hankamer.baylor.edu/news/story/2026/insider-buy-back-your-time)).
- The **DRIP matrix** (Delegation, Replacement, Investment, Production) is his typology for sorting tasks — delegate/automate/eliminate what drains energy and doesn't need the founder, and protect time for Production-tier work only the founder can do ([Baylor Keller Center](https://kellercenter.hankamer.baylor.edu/news/story/2026/insider-buy-back-your-time)).
- On automation order specifically: "identify your biggest bottleneck, automate that constraint first" — his stated philosophy is "your job isn't to do the work, it's to design the system that does the work," spending founder time on market positioning, offer design, and customer relationships, not on operational execution ([SaaS Academy blog](https://www.saasacademy.com/blog/automateandstreamline)).
- **Applied to EPIC Suite**: by Martell's own framework, ~15 Ledger builds in a month is Bruce doing (or directing) deep Production/Investment-tier work on a modeling tool, while the actual sales-bottleneck task — closing the loop so a closed deal reliably shows as closed — sits in the backlog. The DRIP-matrix read: the Stripe webhook and Client Success data wiring are "Replacement" tier (build once, remove a recurring manual/error-prone step forever); further Ledger illustration depth is arguably below Bruce's Buyback Rate right now given it doesn't touch a live call.

### 3. Alex Hormozi — sales/offer/retention frameworks, applied

- **Value Equation**: `Value = (Dream Outcome × Perceived Likelihood) / (Time Delay × Effort & Sacrifice)` — maximize the top, minimize the bottom; "if you can't increase the top, decrease the bottom" ([acquisition.com/training/offers4](https://www.acquisition.com/training/offers4), mirrored summary confirmed via [getagentseal/founder-playbook](https://github.com/getagentseal/founder-playbook/blob/main/100m-offers/SKILL.md)).
- **Grand Slam Offer** requires all four: attractive promotion, unmatchable value proposition, premium price, unbeatable guarantee ([getagentseal/founder-playbook](https://github.com/getagentseal/founder-playbook/blob/main/100m-offers/SKILL.md)).
- **CLOSER framework** for the call itself — Clarify why they're on the call, Label them with the problem, Overview the pain, Sell the vacation (not the plane ride), Explain away concerns, Reinforce the decision ([Deciphr podcast notes](https://www.deciphr.ai/podcast/i-taught-115-salesmen-my-closing-framework-ep-306), [Skool: Accelerator University](https://www.skool.com/acceleratoruniversity/what-is-alex-hormozi-s-closer-framework)) — built from Hormozi's own 4,000+ closes and training 116+ reps.
- **Core Four** lead sources: warm outreach, content, cold outreach, paid ads — plus the **Rule of 100** (100 outreach touches/day, or 100 minutes of content/day, or $100/day in ads) as the discipline layer ([tattica.com](https://www.tattica.com.au/post/cracking-the-code-the-core-four-lead-generation-strategies), [Greg Faxon summary](https://www.gregfaxon.com/blog/100m-leads-summary)). Warm outreach/referrals convert fastest of the four and are the cheapest to start ([Shortform](https://www.shortform.com/blog/100m-leads-alex-hormozi/)).
- **Retention / Churn Checklist** (from Acquisition.com's retention playbook, mirrored at [claes-work/alex-hormozi-clone](https://github.com/claes-work/alex-hormozi-clone/blob/main/wiki/sources/2025-100m-retention-playbook.md)): onboarding quality is the single highest-leverage lever — Gym Launch cut churn 8%→3% in 6 months by honing onboarding alone; a broader "5 Horsemen" implementation took month-over-month churn 10%→3% (a 3.3x LTV increase); exit interviews alone save ~50% of cancellations.
- **Applied to EPIC Suite**:
  - Closer already implements a "CLOSER co-pilot" per CHANGELOG (1.16.0) — good, that framework is in the product. The gap isn't the talk track, it's that a closed deal's *outcome* (paid vs not) doesn't reliably persist without the Stripe webhook — undermining "Reinforce the decision" at the exact moment it matters (the rep needs system-confirmed certainty to move to the next call, not a manual check).
  - Referral Partner is EPIC Suite's fully-real Core-Four warm-outreach/referral channel already — per Hormozi's own data this is the cheapest, fastest-converting lead source of the four, and it's the one tool with zero data-layer gaps. That argues for *driving volume* through it (a Rule-of-100-style referral push) rather than building it further.
  - Client Success is functionally EPIC Suite's onboarding/churn-checklist tool, and it's the one tool running on fake data despite real login. Given Hormozi's own numbers say onboarding is the single highest-leverage retention lever, shipping fake data here is the most retention-costly gap in the suite, not a cosmetic one.

---

## Concrete next steps for EPIC Suite (ranked by what most directly speeds up closing real calls TODAY)

1. **Wire the Stripe webhook so "Won"/paid status is real, not manual**, on `live/index.html` (Closer). This is the single most revenue-proximate gap in the whole suite: a closer running a real call today cannot trust the pipeline's own "paid" state. Already scoped and flagged in-repo (CHANGELOG.md:812) — this is finishing known work, not new design.
2. **Replace Client Success's hardcoded lead array with real Supabase queries** (`success/index.html:197-199` → `.from('prospects')`/equivalent, mirroring the pattern already proven in `referral/index.html` and `setter/index.html`). Every deal the Closer closes today needs a real onboarding handoff; per Hormozi's own churn data this is the highest-leverage retention lever in the business, and right now it's disconnected from reality.
3. **Promote the already-built beta `setter` "Text Roadmap" feature to live** (7-step SMS nurture sequence for not-yet-ready leads, real Supabase-backed content, no auto-send pending A2P approval). This is a Martell-style automation of the follow-up cadence that's *sitting done in beta* — promoting it is close to zero net-new work and directly frees setter time for live conversations instead of manual follow-up.
4. **Wire Admin's funnel/commission numbers to real data** (currently self-labeled "Demo data," `admin/index.html:162`). Reps and Bruce need accurate day-to-day numbers to coach and prioritize calls; leave leaderboard gamification polish for later (see scope-creep flag below).
5. **Resume CHANGELOG.md discipline**: log the b46/b47 Ledger builds and the 1.6.0 Setter build retroactively, and re-establish "every promote gets a changelog entry" going forward, per `DEPLOY.md`'s own promotion gate — without it, Bruce's beta review step is reviewing undocumented diffs.
6. **Retire or fold `choose.html`** into the main hub — appears to be a pre-multi-role-hub leftover (only offers Live/Beta for the Closer, ignores the other 5 roles). Low priority, five-minute cleanup, not urgent.

## Scope-creep flags

- **The headline flag**: ~15 Epic Life Ledger builds shipped in the past month vs. zero movement on the Closer's payment-confirmation webhook or Client Success's data wiring in that same window. This is the exact pattern Bruce has flagged in himself — sophisticated tool-building on a modeling sandbox while a small, already-scoped fix that touches real closing sits undone. Recommend explicitly pausing new Ledger *feature* scope (it can still take bug fixes) until items 1–2 above ship.
- **Setter's `recommendStep4` keyword recommender**: currently a small, real, keyword-matching content picker — fine as-is. The risk is scope creep *forward*: turning this into a "smarter AI" recommendation system instead of just promoting the already-built, already-good-enough version described above. Ship what exists; don't expand it before it's live.
- **Admin demo-data replacement (item 4)** could balloon into a full analytics-dashboard rebuild if not scoped tightly. Recommend wiring only the funnel/commission numbers reps and Bruce actually check during the day; defer leaderboard/gamification visuals.
- **`choose.html` cleanup** is genuinely low-stakes — flagging only so it doesn't accidentally consume a session; do it in five minutes attached to another change, not as its own task.

---

*Compiled autonomously overnight. Repo grounding via direct read of `epic-suite` at HEAD (2026-08-07); all Martell/Hormozi claims sourced and linked above — no invented statistics.*
