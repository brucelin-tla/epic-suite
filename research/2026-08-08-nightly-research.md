# Nightly Research — 2026-08-08

## Tonight's focus
Dan Martell's automation/delegation frameworks + Alex Hormozi's sales/offer/lead-gen frameworks, applied to EPIC Suite's actual current code — first run, no prior reports exist yet.

**Note on scope:** the prompt referenced `CLAUDE.md`, `README.md`, and `SALES_COCKPIT_SPEC.md` in this repo — none of the three exist in the checked-out tree (verified via `find`). This report is grounded directly in reading the actual app code instead: `live/index.html` (EPIC Closer), `admin/index.html`, `setter/index.html`, `referral/index.html`, `success/index.html`, `choose.html`, `DEPLOY.md`, `CHANGELOG.md`.

## What's actually built (read directly from the repo, not assumed)

EPIC Suite is materially more built than a "prototype" label in some of its own copy suggests:

- **Real backend, not mocked**: `live/index.html`'s `loadCloserQueue()` pulls real rows from Supabase (`prospects`, `bookings`, `deals`, `referrals` tables), unions in Setter-booked and warm-referral leads, and falls back to demo data only when unauthenticated or empty (`live/index.html:1013-1072`).
- **Real scheduling**: Calendly integration via Supabase Edge Functions (`calendly-availability`, `calendly-book`, `calendly-cancel`) for both Setter and Closer roles (`live/index.html:1102-1166`, `setter/index.html:401-506`).
- **Real money flow**: a Stripe-backed close flow polling a `payment-status` Edge Function (`live/index.html:1796-1813`), and a `close-deal` function that realizes a real commission ledger split across leadgen/3B/close legs (`live/index.html:1078-1086`), visualized in `admin/index.html`'s funnel/commission-split/leaderboard panels.
- **Hormozi's own CLOSER framework is already the spine of the co-pilot** — not something to introduce, something already shipped. The AI coach's system prompt explicitly runs "Clarify → Label → Overview → Sell → Explain → Reinforce" and tracks the live CLOSER stage (`live/index.html:1559`).
- **A real/demo split that was a deliberate, owner-flagged fix**: the scripted "Renee" demo call was previously the *only* mode; code comments (`live/index.html:995-1004`) record that running fabricated scripted dialogue against a real prospect was flagged as a "display-truth risk" and split out into `runRealCall()` — a plain, honest connecting/connected UI with no fake transcript for actual leads.

## The one gap that matters most: real calls get none of the AI co-pilot's value

This is the core finding, and it's a direct, provable gap between "built" and "fully functional for real sales calls":

- `runRealCall()` (`live/index.html:1169-1180`) is intentionally bare: no transcript, no auto-BANT, no coaching. The rep taps BANT/signals/notes by hand while talking on their actual phone, elsewhere.
- The two AI features that *do* exist — `closerCoach()` (next-line suggestion from a typed note) and `askRenee()` (roleplay prospect) — only fire in the scripted demo or when a rep has personally pasted their own Anthropic API key via a `prompt()` dialog into `localStorage` (`live/index.html:1609-1611`). Nothing populates the live transcript for a real call, so `closerCoach`'s context window (which reads `#notes` + `#transcript`, line 1557) has nothing to react to except what the rep manually types — while also talking.
- The code's own comment says the intended real fix is "Twilio audio → Deepgram → Claude" (`live/index.html:568`) — real-time telephony transcription. That is a substantial infra build (PSTN/telephony vendor, streaming ASR pipeline, per-minute cost), not a quick win.
- **Overlooked existing asset**: the app already has working browser-based speech recognition wired up for the *demo* "type or talk to Renee" flow (`res.isFinal` / `SpeechRecognition` handling, `live/index.html:1680-1681`). That's real mic-to-text in the browser today, just not connected to `runRealCall()`. This is the cheap path to closing most of the gap without a telephony project.

## Applying Hormozi's Value Equation to the co-pilot itself as the "product"

Value = (Dream Outcome × Perceived Likelihood) ÷ (Time Delay × Effort & Sacrifice) — [Hormozi, $100M Offers](https://www.supersummary.com/100m-offers/summary/), [creatoreconomy.so](https://creatoreconomy.so/p/the-value-equation-for-irresistible-products).

- Dream outcome (close more, feel less alone on the call) and perceived likelihood (CLOSER stage tracking + objection bank) are already strong.
- The denominator is where today's real-call mode fails: **effort & sacrifice** is high (typing notes one-handed while on a live call divides attention exactly when full attention matters most), and **time delay** to any AI suggestion is effectively infinite (nothing is captured automatically). Per the Value Equation, that's the highest-leverage fix available — cheaper to close than raising the numerator further.

## Applying Hormozi's Core Four to EPIC Suite's funnel

Warm outreach, content, cold outreach, paid ads — [Hormozi, $100M Leads](https://marketing.mba/resources/alex-hormozi-lead-generation-infrastructure). EPIC Suite's Referral Partner role covers warm outreach/referral; Entrepreneur Paradise (per its own `CLAUDE.md`) is explicitly positioned as the content/lead-magnet channel, not a closing tool — that split matches Hormozi's model and is correctly deprioritized as this codebase's #2 concern, not #1.

## Applying Hormozi's retention research

A new member who doesn't get a tangible win in the first 1-2 weeks starts questioning the charge, often canceling without explanation; compressing time-to-first-win beats a slower complete win on every retention metric for a recurring offer — [Hormozi retention playbook summary](https://github.com/claes-work/alex-hormozi-clone/blob/main/wiki/sources/2025-100m-retention-playbook.md). `success/index.html` (Client Success role) exists as the onboarding surface for this, but was not deep-read tonight — worth a dedicated pass on a future night if churn/retention becomes the focus.

## Applying Dan Martell's Buyback Principle — to Bruce, not just the code

The Buyback Loop is Audit → Transfer → Fill: find low-value/draining tasks, hand them to a person/process/tool, then fill the freed time with higher-value work — [Dan Martell, Buy Back Your Time summaries](https://donnapro.com/delegation-leadership/buy-back-your-time/), [Keller Center/Baylor](https://kellercenter.hankamer.baylor.edu/news/story/2026/insider-buy-back-your-time). Martell's newer material on AI agents is explicit that agents should absorb the *mechanics* (qualification, scheduling, routing, monitoring) while humans keep relationships and judgment — [marketingagent.blog](https://marketingagent.blog/2026/04/09/tutorial-dan-martells-3-level-ai-agent-framework/).

Applied here: the mechanics (scheduling, commission math, lead routing) are already automated in this codebase. The task still sitting on a human — and specifically on Bruce, per his own stated pattern — is closing the last mile of the co-pilot (wiring already-built speech capture into the real-call path) or delegating that specific, bounded dev task, rather than picking up a new build elsewhere (see scope-creep flags below). That's the Buyback move available to him this week: transfer this one finishing task, don't personally originate a new one.

## Concrete next steps for EPIC Suite (ranked by what most directly speeds up closing real calls TODAY)

1. **Reuse the existing browser mic/speech-recognition code (already built for the demo) inside `runRealCall()`.** Feed its transcript into `closerCoach()`'s existing context read (`#notes` + `#transcript`) so real calls get live next-line coaching without waiting on a Twilio/Deepgram project. This is a targeted change to code that already exists on both ends — not a new subsystem.
2. **Centralize the Anthropic API key behind a Supabase Edge Function proxy**, following the exact pattern already used for `calendly-book` / `close-deal` / `payment-status`. Today a rep must personally paste a raw API key into a `prompt()` dialog for the AI coach to work at all (`live/index.html:1609-1611`) — that's team-wide activation friction sitting directly in front of "AI-assisted real calls happen today." A server-side proxy removes the per-rep setup step and the key-in-browser exposure in one move.
3. **Move the hardcoded 7-entry objection bank (`OBJ_BANK`, `live/index.html:1577-1585`) into Supabase (or a config the admin can edit).** New real objections a rep hits on a real call should be addable by Bruce without a code deploy — keeps the tool current with what's actually happening on live calls instead of trailing it.
4. **A dedicated read of `success/index.html`** against Hormozi's time-to-first-win retention research (above) — flagged as a candidate for a future night's focus, not done deeply tonight.

## Scope-creep flags

- **The full Twilio → Deepgram → Claude real-time telephony pipeline mentioned in the app's own disclaimer is a real infrastructure project** (a telephony vendor, streaming ASR, ongoing per-minute cost) — worth doing eventually, but is a multi-week build, not a quick win. Recommendation #1 above (reuse existing browser speech recognition) gets most of the same value this week without it. Don't let "let's finally build the real telephony pipeline" become the next multi-week detour before the cheap version has even been tried.
- **Continued investment in Entrepreneur Paradise's beta deal-panel polish** (per that repo's own pending-work notes — term sliders, seeded deal-of-the-month, simulated head-starts) is explicitly Bruce's stated #2 priority. None of it closes a real deal directly. If it's competing for time against recommendation #1/#2 above, that's exactly the tool-building-instead-of-selling pattern Bruce has flagged in himself.
- **Admin dashboard/leaderboard polish** is a good instrumentation layer but is not itself revenue work — it measures the funnel, it doesn't move a prospect through it. Lower priority than anything above.
- **Everything in this "concrete next steps" list is still tool-building, by nature of the request.** The single highest-leverage action this research can't generate is Bruce or his team actually being on more real calls — no code change substitutes for that. If items 1-3 above ship, the honest next check is whether call volume/close rate actually moved, not whether the feature list grew.
