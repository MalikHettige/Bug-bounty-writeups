# Phase 1 Plan (v2, updated Dec 1, 2026)

> Replaces the Sept 10 version (kept in git history - df2618457405f4062ad378d19a43b24799234058). Phase 1 ends **Dec 12**. Hunting starts Dec 13.

## 1. Dates

| Item | Date |
| --- | --- |
| Phase 1 (finish prep) | now - **Dec 12** |
| VDP block, hunted at paid standard | **Dec 13 - Jan 14** |
| Paid-program hunting | **Jan 15 - Jun 30, 2027** |

## 2. Commitment (effort, not a dollar promise)

| Period | Hunting hours/week | Notes |
| --- | --- | --- |
| Dec 13 - Jan 14 | 60 | VDPs hunted as if paid |
| Jan 15 - Jan 31 | 60 | Paid programs, no lectures yet |
| Feb - Jun 30 | 30-35 | Lectures 4 days/week 9-4: about 3 full days + 4 evenings |

- At least **1 report per week on average**, each at paid standard, **submitted within 24 hours of confirming it**.
- Only **logged hunting hours** count. Learning and prep don't.
- **Review every 4 weeks** (first one Jan 14): replace estimates with my own numbers (hours per valid finding, acceptance rate, average payout) and recompute.
- Targets: **$20k stretch, $10k floor**, earned over the window. Payouts can land after June. Current estimate is about 80 hunting hours per accepted finding. That's a guess until the Jan 14 data replaces it.

## 3. Phase 1 exit gate (true by Dec 12, or I log what's missing and start hunting anyway)

- [ ] One timed cold-exec rep each on **BAC, Business Logic, API/BOLA** (no notes, 30-45 min bar). If a drill misses the bar, rerun it **once**, then move on.
- [ ] One combined/unlabeled lab passed (Juice Shop)
- [ ] **25+ disclosed reports** logged with one transferable pattern each (about 8 done, about 2 a day to go)
- [ ] **12 curated blogs** read
- [ ] Recon stack tools (nuclei, subfinder, httpx, gau, LinkFinder) each run at least once on a real in-scope target, with output understood
- [ ] **2 report drafts** written to the paid-standard checklist (verified impact, minimal PoC, severity per program rubric, no overclaiming)

## 4. Status

- PortSwigger learning paths: complete (14 topics). Race Conditions labs 3-6 are **parked until after June**.
- Cold-execution drills: none passed yet.
- Recon pipeline: built and tested against vulnweb.com. Needs a live run on a real target.
- CORS / WebSockets: [confirm: done, dropped, or still open?]

## 5. Scope decisions

- **Dropped entirely:** HTTP request smuggling, web cache deception/poisoning, insecure deserialization, SSRF.
- **Cold-exec bars only on:** BAC, Business Logic, API/BOLA. JWT, OAuth, MFA and race-condition cold bars are no longer exit-gate items.
- **Blog reading:** 12 curated links (down from 30).
- The chain and single-exploitation lists in section 9 are a **hunt reference for live targets**, not checkboxes to tick as labs.

## 6. VDP block loop (Dec 13 - Jan 14): 4 programs, about 8 days each

1. Pick targets: multi-tenant or role-based, large scope, mobile app or recent features. Skip tiny scopes and saturated programs.
2. Read the program's disclosed reports first, so I know which bugs are already burned.
3. Per target: scope, recon, map roles and tenants with 2-3 accounts, build an authorization matrix, test it, **log every hypothesis tested**.
4. Time-box. No valid finding by day 8: write down what I tested and move on.
5. Submit anything valid the day I confirm it. Never hold it for a chain.
6. Before sending: self-review for overclaiming. Claim only what I can prove.

Measure hours and hypotheses, not submission count. Expect 0-2 valid findings. Zero is still data for the Jan 14 review.

## 7. Recon skill stack

- [ ] CORS misconfig: identify and confirm (Origin reflection + credentials:true) in under 5 min on any target
- [ ] Source map / `/.git` exposure: automated check I can point at any URL
- [ ] JS bundle analysis: pull, deobfuscate, extract endpoints and feature flags from a minified bundle in under 15 min
- [ ] Program guidelines: inventory in-scope domains, APIs, integrations, upload features, worker-backed functionality; identify technology clues; map features that process URLs, files, templates, archives or jobs; note cloud, container, webhook, import and export functionality

## 8. Skill stack (use on live targets)

- **Source map exploitation:** production JS builds sometimes ship `.map` files that unminify the whole source: internal comments, unused admin routes, API structure, sometimes secrets. Five-minute check: `curl` the bundle URL + `.map`.
- **Exposed `.git` / history mining:** pull commit history, including secrets committed and later "deleted". Pair with GitHub dorking on the target's public repos.
- **Mobile APK/IPA static decompilation:** `jadx`/`apktool` (or `class-dump` on iOS) pulls hardcoded keys, undocumented endpoints and feature flags the UI never triggers. Proxying shows what the app does; decompilation shows what it can do.
- **Parameter mining:** Arjun / param-miner find undocumented parameters. Debug modes, admin overrides and hidden business-logic branches often hide behind one.
- **CORS hunting:** arbitrary `Origin` reflected in `Access-Control-Allow-Origin` plus `Access-Control-Allow-Credentials: true` means any attacker page can read authenticated responses.
- **Feature-flag / dead-route discovery:** search minified JS for flag strings (`enableAdminPanel`, `betaFeature_export`) and route definitions that never render. The frontend is flagged off; the backend route often isn't.
- **Webhook signature bypass:** check whether HMAC/signature verification is actually enforced or just logged.
- Also: API enumeration, JWKS spoofing, package hijacking. JWT handbook and Bugcrowd VRT / HackerOne mediation docs: read.

## 9. Hunt reference (not Phase 1 checkboxes)

### Critical single exploitations
- **IDOR on password reset/account recovery:** swap the user identifier in a reset token request, take over any account.
- **IDOR on admin/internal API endpoints exposed to regular users:** SPAs and mobile apps leak internal endpoints in JS bundles.
- **Mass IDOR via GraphQL `node(id:)` or batch endpoints:** one query enumerates thousands of objects across tenants.
- **IDOR on financial/payment objects:** invoice, payout, bank account IDs.
- **IDOR + PII export/report generation:** trigger another user's export and reach it via a predictable or second-order storage path.

### Chains
**IDOR + Authentication**
- IDOR in "impersonate user" or support/admin tooling: swap the target user ID as a low-priv or unauthenticated actor.
- IDOR on session/device management: view or revoke another user's sessions, or pull their token.
- IDOR on MFA/2FA enrollment or reset: disable or reset another user's 2FA by ID, then take over the account.

**IDOR + OAuth**
- IDOR in token exchange/linking: swap `user_id`/`account_id` in the callback to bind my OAuth identity to a victim's account.
- Predictable or reusable `state` plus IDOR on the callback's user-binding step.
- IDOR on OAuth app/consent management: view or revoke another user's connected apps and scopes.

**IDOR + JWT**
- Weak/no signature verification (`alg:none`, key confusion) plus a secondary IDOR check I can bypass.
- `kid` header injection (SQLi/path traversal) leading to forged tokens for any user ID.
- Refresh token IDOR: swap the associated user/device ID to mint tokens for other accounts.

**IDOR + API Testing / BOLA**
- Nested-object BOLA: `/orders/{id}/items/{item_id}` checks the order but not the item.
- API versioning IDOR: v1 deprecated but live and unprotected.
- Mass assignment + IDOR: extra `user_id` / `owner_id` in the body reassigns ownership.
- HTTP method tampering: GET protected, PUT/PATCH/DELETE on the same ID not checked the same way.

**IDOR + Race Conditions**
- TOCTOU on ownership transfer / claim endpoints.
- Redeem the same invite/coupon/voucher from multiple accounts before the "used" flag commits.
- Parallel requests to bypass per-ID rate limits on sensitive lookups (verification codes).

### Critical outcomes per class
- **API Testing:** mass unauthenticated data mass-assignment (BOLA/BADA), via an internal/mobile-only route missing the web-UI's authz check (`role`, `isAdmin`).
- **Authentication:** global MFA bypass / zero-interaction ATO, e.g. flip `"success": false` to `true` in the auth response.
- **OAuth:** pre-auth account hijack via `redirect_uri` or `Referer` token leakage.
- **JWT:** RS256 to HS256 algorithm confusion using the server's public key as the HMAC secret.
- **Race conditions:** single-packet / multi-threaded attack on check-then-act endpoints (coupon redemption, password reset, balance transfer).

### Exceptions to test every time
- Multi-step workflow: call finalize/approve directly, skip earlier steps, check whether authz re-fires.
- Bulk endpoints: confirm the single-item version checks ownership per item in the loop, not once.
- Nested resource inheritance: child permission missing or stale after a parent change.
- Impersonation/support login: does the "login as customer" session scope down, or retain admin claims?
- Second-order authz: low-trust input reappearing in a high-trust context (admin dashboard, automation) without re-verification.
- Type-coercion bypass: negative IDs, arrays instead of scalars, null vs missing, string vs int.

## 10. Closing line

Every part of this plan exists to put as many clean hunting hours as I realistically can between Jan 15 and Jun 30. The outcome follows from the work.
