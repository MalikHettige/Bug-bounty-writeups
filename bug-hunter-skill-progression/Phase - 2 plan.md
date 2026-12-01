# Phase 2 Plan (program selection + live hunting, Jan 15 - Jun 30, 2027)

> Phase 1 ends Dec 12. VDP calibration block runs Dec 13 - Jan 14 (see Phase 1 plan, section 6). Phase 2 is what happens once paid-program hunting starts on Jan 15.

## 1. Targets

- **$20k stretch, $10k floor.** Both earned over the window, not cash landed by Jun 30. Payouts can arrive after June.
- Current estimate: about 80 hunting hours per accepted finding, about 30% of submissions get accepted with a bounty, average accepted value about $1.15k. All three numbers get replaced with real data after the VDP block (Jan 14) and again every 4 weeks after.
- $10k floor needs roughly 7 accepted findings. $20k needs roughly 17. Neither number is a promise — the commitment below is.

## 2. Commitment

| Period | Hunting hours/week |
| --- | --- |
| Jan 15 - Jan 31 | 60 |
| Feb - Jun 30 (lecture weeks, 4 days/week 9-4 from Feb) | 30-35 |

- At least 1 report per week on average, paid-standard checklist, **submitted within 24 hours of confirming it**. Never held back for a bigger chain.
- Review every 4 weeks: recompute hours-per-finding, acceptance rate, average payout from actuals, and update this file.
- Chain-first stays the training focus for criticals, but it never blocks a submission. Anything valid goes in the day it's confirmed.

## 3. Program shortlist scoring (do this first, before touching any target)

Score every candidate program 0-2 on each, pick the top 6-10 to rotate through:

- **Tenant/role structure:** multi-tenant SaaS with sequential or weak IDs, or role-based access with multiple privilege tiers. (2 = clearly yes, 1 = maybe, 0 = single-user app)
- **JWT/token issuance:** program issues its own JWTs or OAuth tokens (not just "uses Auth0/Okta out of the box" with no custom claims).
- **Wallet/payment or other financial logic:** balances, credits, coupons, invoices.
- **Mobile app in scope:** gives a second attack surface and matches the mobile recon stack below.
- **Scope size:** large enough that cold-exec skills have room to find something, not a single static marketing site.
- **Competition:** avoid programs with huge hunter counts and years of disclosed reports already covering the obvious bugs. Check disclosed-report volume as a proxy.

Drop anything scoring low on tenant/role structure AND JWT/token issuance AND financial logic — that's the profile your chains target. A program with zero of these three is a mismatch regardless of how big the bounty table looks.

## 4. Mobile recon addition

For any shortlisted program with a mobile app in scope:

- Pull the APK (or IPA) and run static decompilation (`jadx`/`apktool`, `class-dump` on iOS) for hardcoded keys, undocumented endpoints, feature flags never hit by the live UI.
- Proxy the app's traffic separately from the web app — mobile clients often hit internal/undocumented API versions with weaker auth checks than the web frontend.
- Cross-reference: an endpoint found in decompilation but never seen in web traffic is a strong IDOR/BOLA candidate (no web-side rate limiting or monitoring built for it).

## 5. Per-target hunt loop (same shape as the VDP block, now for paid programs)

1. Score and pick from the shortlist (section 3).
2. Read the program's own disclosed reports and policy page before starting. Note excluded bug classes and any VRT/severity quirks.
3. Recon: run the full stack (nuclei, subfinder, httpx, gau, LinkFinder) plus source-map and `.git` exposure checks.
4. Map roles and tenants with 2-3 test accounts; build an authorization matrix (who can reach what, with which role).
5. Work the chains in section 7 against the matrix, prioritized by what the shortlist score flagged (JWT-heavy program → JWT chains first, etc).
6. Log every hypothesis tested, pass or fail — this is what makes the 4-week review numbers real instead of guesses.
7. Time-box per target based on scope size; don't let one program eat a month with nothing to show.
8. On anything valid: verify impact, build the minimal PoC, match severity to the program's own rubric, submit within 24 hours. No overclaiming — the Connecteam rejection (unnecessary CVE claim) is the lesson already paid for.
9. After resolution (accepted, duplicate, or N/A): log the outcome against the hypothesis. This is the raw data for the 4-week review.

## 6. Calibration signal to watch

From the VDP block and the first few paid programs: are findings landing as highs/criticals, or mostly mediums?

- **Fast access-control/JWT hits at high-or-above severity** → chain-first is working, keep leaning into it.
- **Mostly mediums, or long dry spells on the specialty chains** → that's an honest signal, not a failure. Shift weight toward the mixed-severity "recommended mix" (2 highs + 1 critical/month style) rather than holding out for criticals only. This was already the Oct decision (mixed-severity over pure-criticals) — the signal here just tells you how far to lean each way.

## 7. Chains to run (carried from Phase 1 hunt reference — same list, now against live targets)

Use the shortlist score to decide which chain family to try first on a given program. Full chain list, critical-outcome summaries per class, and the "exceptions to test every time" checklist live in Phase 1 plan, section 9 — don't duplicate it here, read it from there.

## 8. Exit signal for Phase 2

There's no clean "done" date — Phase 2 runs to Jun 30. What changes at the 4-week reviews:
- Numbers get replaced with actuals.
- The shortlist gets re-scored (drop programs that turned out saturated or low-yield; add new ones).
- The mixed-severity vs. criticals-only weighting (section 6) gets adjusted based on what's actually landing.
- Hours get re-checked against whatever the lecture schedule is doing to available time that month.

## 9. Parallel track — do not let this slide

Remote junior role search runs alongside this the whole time (see remote-role-plan). It isn't a fallback to start only if hunting fails — it's parallel income while bounties are lumpy and slow to pay. If a role lands, weekly hunting hours drop and this file's hours table gets revised at the next 4-week review, not abandoned.
