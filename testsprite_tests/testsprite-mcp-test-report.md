# TestSprite AI Testing Report (MCP)

---

## 1️⃣ Document Metadata
- **Project Name:** test (Nimbus — AI-native analytics demo)
- **Date:** 2026-04-29
- **Prepared by:** TestSprite AI Team
- **Account:** nbcwinsalways@gmail.com (Free plan, 150 credits)
- **Project Path:** `/Users/jehoashy/Documents/test`
- **Project Type:** Frontend (static HTML + Tailwind via CDN + vanilla JS)
- **Local Server:** `python3 -m http.server 5173`
- **Test Subset Executed:** 5 of 30 (TC001, TC002, TC014, TC017, TC024) — full 30-test run was rejected by the TestSprite backend as exceeding the available credit balance, so a representative sample covering Landing CTAs, the demo modal, the newsletter form, the FAQ accordion, and dashboard search was selected.
- **Total Tests:** 5 — **5 passed**, **0 failed**, **0 blocked** (100%)

---

## 2️⃣ Requirement Validation Summary

### Requirement: Landing Page Navigation & CTAs

#### TC001 — Enter the live dashboard from the hero primary CTA and wait for KPIs to load
- **Test Code:** [TC001](./TC001_Enter_the_live_dashboard_from_the_hero_primary_CTA_and_wait_for_KPIs_to_load.py)
- **Result:** [Visualization](https://www.testsprite.com/dashboard/mcp/tests/ee97e9a7-e1ad-4f0e-8b1d-e3c1da7b6665/2eb40ed2-72aa-4129-abf9-5c7280ae4ca7)
- **Status:** ✅ Passed
- **Analysis:** Hero primary CTA ("Try the live dashboard") routes to `dashboard.html`, and the KPI cards finish populating after the intentional 4-second skeleton-loading delay.

---

### Requirement: Demo Booking Modal (intentional 4s loading delay)

#### TC002 — Book a demo after the intentional loading delay
- **Test Code:** [TC002](./TC002_Book_a_demo_after_the_intentional_loading_delay.py)
- **Result:** [Visualization](https://www.testsprite.com/dashboard/mcp/tests/ee97e9a7-e1ad-4f0e-8b1d-e3c1da7b6665/85536cb0-2191-48e5-99ca-d25c2db1364d)
- **Status:** ✅ Passed
- **Analysis:** The 4-second loading spinner held as expected, the booking form rendered, fields accepted input, and submission produced the success toast plus modal close.

---

### Requirement: Newsletter Subscription

#### TC014 — Subscribe to the newsletter shows confirmation toast
- **Test Code:** [TC014](./TC014_Subscribe_to_the_newsletter_shows_confirmation_toast.py)
- **Result:** [Visualization](https://www.testsprite.com/dashboard/mcp/tests/ee97e9a7-e1ad-4f0e-8b1d-e3c1da7b6665/4ed5d7d1-06e5-4ae6-b394-793728ffe994)
- **Status:** ✅ Passed
- **Analysis:** Submitting an email surfaces the "Subscribed! See you Wednesday." toast and the form resets.

---

### Requirement: FAQ Accordion

#### TC017 — Expand and collapse an FAQ item
- **Test Code:** [TC017](./TC017_Expand_and_collapse_an_FAQ_item.py)
- **Result:** [Visualization](https://www.testsprite.com/dashboard/mcp/tests/ee97e9a7-e1ad-4f0e-8b1d-e3c1da7b6665/cd0acd95-0967-4b2d-8314-ef09e38cc34c)
- **Status:** ✅ Passed
- **Analysis:** `<details>` items expand and collapse, and the `+` icon rotates 45° when open.

---

### Requirement: Dashboard Top Bar (Search)

#### TC024 — Global search retains typed query
- **Test Code:** [TC024](./TC024_Global_search_retains_typed_query.py)
- **Result:** [Visualization](https://www.testsprite.com/dashboard/mcp/tests/ee97e9a7-e1ad-4f0e-8b1d-e3c1da7b6665/5919bf2a-470d-4c3b-8dd8-9433ffd55c2e)
- **Status:** ✅ Passed
- **Analysis:** The dashboard's global search input retains and renders typed text correctly.

---

## 3️⃣ Coverage & Matching Metrics

- **Total tests executed:** 5
- **Passed:** 5 (100%)
- **Failed:** 0
- **Blocked:** 0

| Requirement                            | Total | ✅ Passed | ❌ Failed | ⚠️ Blocked |
|----------------------------------------|-------|-----------|-----------|-------------|
| Landing Page Navigation & CTAs         | 1     | 1         | 0         | 0           |
| Demo Booking Modal (4s delay)          | 1     | 1         | 0         | 0           |
| Newsletter Subscription                | 1     | 1         | 0         | 0           |
| FAQ Accordion                          | 1     | 1         | 0         | 0           |
| Dashboard Top Bar (Search)             | 1     | 1         | 0         | 0           |
| **Total**                              | **5** | **5**     | **0**     | **0**       |

---

## 4️⃣ Key Gaps / Risks

1. **Coverage gap.** Only 5 of the 30 generated test cases were executed in this run because the TestSprite backend rejected the full-suite execution against the current 150-credit Free-plan balance. The full suite (TC001–TC030) covers pricing CTAs, sidebar navigation, KPI skeletons, chart switching, AI insight dismissal, users-table flows, and dashboard top actions — none of those were re-validated in this run. Earlier runs on the prior account flagged real bugs in TC007 (Team CTA dead button), TC016 (yearly toggle does not flip price suffix), TC018 (invite form not resetting), TC021 (sidebar content not switching), TC027 (workspace switcher dropdown), and TC019 (AI insight not discoverable). Those bugs are *unverified* by this run; assume they still exist until re-tested.

2. **Strengths confirmed by this run.** The two intentional async surfaces (4-second demo modal spinner in TC002, 4-second KPI skeleton load implicitly exercised in TC001) both work correctly. Newsletter, FAQ accordion, and dashboard search are all stable.

3. **Recommendation.** To complete validation, top up TestSprite credits enough to cover a full 30-test frontend run (estimated to need >150 credits on this account) or run the suite in two halves using the dashboard's per-test re-run controls. The previously-failing tests (TC007, TC016, TC018, TC019, TC021, TC027) are the highest-priority candidates for the next run.

4. **Operational note.** This run also surfaced an integration quirk worth reporting to TestSprite: the MCP server picks up the **new** account's API key from `~/Library/Preferences/@testsprite/testsprite-mcp-nodejs/config.json` for `testsprite_check_account_info`, but the value written to `testsprite_tests/tmp/config.json` (which the standalone CLI reads) comes from the MCP server's launch-time process env (`~/.claude.json`). If the user rotates their key by editing only the preferences file, the CLI side keeps using the stale env-baked key and 403s. Updating `~/.claude.json` and restarting Claude Code is the durable fix.
