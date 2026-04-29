# Nimbus — Product Requirements Document

**Version:** 1.0
**Date:** 2026-04-29
**Status:** Demo build for TestSprite sponsor video
**Owner:** Product

---

## 1. Overview

**Nimbus** is an AI-native product analytics platform that turns billions of product events into clear, narrated insights. It replaces the typical patchwork of dashboards, SQL editors, and alerting tools with a single warehouse-native surface that can answer questions in plain English.

This PRD describes the **demo build** of Nimbus used to showcase TestSprite's *test modification* and *GitHub integration* features in a sponsor video. The product surface is intentionally rich (forms, modals, async loading, multi-page navigation) so that automated tests have realistic interactions to exercise — including built-in failure surfaces that demonstrate how TestSprite's in-place test editing recovers from timeouts and stale locators.

---

## 2. Goals

### Product goals
- Present a stunning, modern SaaS landing page and a functional analytics dashboard.
- Provide enough interactive surface (forms, modals, tabs, tables, async loads) that a generated test suite has realistic coverage.
- Avoid authentication so the demo flow is uninterrupted.

### Demo / video goals
- Provide at least **two intentional failure surfaces** that TestSprite tests will hit before being edited:
  1. A modal that takes **4 seconds** to render its content (timeout failure).
  2. KPI cards that are **skeleton-loaded for 4 seconds** before content appears (timeout failure).
- Allow the presenter to make a **trivial PR-level change** (e.g. renaming a button) to demonstrate the GitHub Integration end-to-end.
- Look polished enough that nobody watching mistakes it for a stub.

### Non-goals
- No authentication, real backend, or persistence.
- No mobile-app surface; web only.
- Not a product to be shipped to real users.

---

## 3. Target users (in-fiction)

| Persona | Need |
|---|---|
| Product managers | Real-time visibility into north-star metrics without writing SQL. |
| Founders | One pane of glass for product, growth, and revenue. |
| Engineering leads | Anomaly detection that pages them before users do. |
| Data teams | Warehouse-native model — no parallel pipelines to maintain. |

---

## 4. Tech stack

- **HTML5 + Tailwind CSS** (via CDN) + **vanilla JavaScript**.
- No build step, no npm. Two static files: `index.html`, `dashboard.html`.
- Deploys cleanly to Vercel, Netlify, GitHub Pages, or any static host.
- **Why static:** zero coding/build burden for the presenter, fastest path to a public URL, easiest GitHub PR demo.

---

## 5. Information architecture

```
/  (index.html)        Landing page
└── #features          Feature grid
└── #pricing           Plans & billing toggle
└── #customers         Testimonials
└── #faq               Collapsible FAQ
└── Newsletter form    Email capture
└── Demo modal         Booking form (4s loading delay) ← failure surface

/dashboard.html        Authenticated-feel analytics dashboard (no real auth)
└── Sidebar            Workspace + section nav
└── Topbar             Search, AI button, notifications
└── KPI grid           4 metric cards (4s loading delay) ← failure surface
└── Activations chart  SVG line chart with type tabs (line/bar/area)
└── Top events panel   Bar list
└── AI insight banner  Dismissible alert
└── Users table        Filterable list with delete confirmation
```

---

## 6. Detailed feature spec

### 6.1 Landing page (`index.html`)

#### Navigation bar
- Sticky, transitions to a glass panel after the user scrolls 12px.
- Links: Features, Pricing, Customers, FAQ, Dashboard.
- Right side: "Book a demo" (opens modal) and "Launch app" (CTA → `dashboard.html`).

#### Hero section
- Animated gradient text headline: *"Analytics that actually explain."*
- Subheadline + two CTAs: primary "Try the live dashboard" and secondary "Book a 15-min demo".
- "New" announcement chip with pulsing dot.
- Live dashboard preview rendered as inline SVG with three KPI cards and an activations chart.

#### Logo marquee
- Continuously scrolling list of fictional customer wordmarks (Linear, Vercel, Notion, Figma, etc.) — masked at edges.

#### Features grid
- 6 cards: Real-time pipelines, Ask in plain English, Anomaly detection, Composable dashboards, Warehouse-native, SOC 2 + HIPAA.
- Each card has an icon, title, description, and hover lift effect.

#### Pull quote
- Large italic serif testimonial with author and avatar.

#### Pricing
- Three tiers: Starter (free), Team ($49/seat/mo, "Most popular"), Enterprise (custom).
- **Billing toggle** swaps prices between monthly and yearly (−20%).
- Each tier has feature list and CTA.

#### Customers
- 3 testimonial cards with five-star rating and avatar.

#### FAQ
- 4 collapsible `<details>` items. Plus icon rotates 45° on open.

#### Newsletter
- Email input + Subscribe button. Submission shows toast "Subscribed! See you Wednesday."

#### Footer
- 4-column grid: Product, Company, Legal, Brand.

#### Demo modal (failure surface #1)
- Triggered by any of three "Book a demo" / "Talk to sales" buttons.
- **Shows a centered loading spinner for 4000ms before the form appears.**
- Form: Full name, work email, company, team-size select, Confirm button.
- Closing via X button, backdrop click, or successful submit.
- On submit: closes modal and shows toast "Demo booked".

### 6.2 Dashboard (`dashboard.html`)

#### Sidebar
- Workspace switcher (Acme Inc.).
- Nav items: Overview (active), Funnels, Cohorts, Events, Alerts (badge: 3), Settings.
- Trial countdown card with "Upgrade plan" CTA.

#### Topbar
- Global search input.
- "Ask Nimbus AI" button.
- Notifications bell with unread dot.
- User avatar.

#### KPI grid (failure surface #2)
- 4 metric cards: MRR, Active users, Churn, Avg. session.
- **Initially renders 4 skeleton placeholders that shimmer for 4000ms before being replaced with real values.**
- Each card shows label, value, and ± delta vs. prior period.

#### Activations chart
- SVG line chart with gradient area fill.
- Chart type tabs: Line / Bar / Area.

#### Top events panel
- Bar list with event name, count, and animated progress bar.

#### AI insight banner
- Violet-bordered card with anomaly explanation, code-formatted event names, and dismiss button.
- Dismiss animates the card out.

#### Users table
- Columns: User (avatar + email), Plan, Last active, Status, Action.
- Filter tabs: All / Active / Churned.
- Each row has a trash icon → opens delete-confirm modal.
- Confirming animates the row out and shows toast "User removed".
- "+ Invite" button on header.

#### Time range tabs
- 7d / 30d / 90d / 12m. 30d active by default.

---

## 7. Test surfaces (TestSprite)

The build is instrumented for clean test selectors:

- All interactive elements have `data-testid` attributes (e.g. `data-testid="hero-primary"`, `data-testid="demo-submit"`, `data-testid="user-delete-0"`).
- This guarantees stable locators for generated tests.

### Engineered failure surfaces

These are intentional — they exist so that generated tests fail on first run with a realistic-looking issue, giving the presenter a moment to visibly fix them via TestSprite's in-place editor.

| # | Surface | Failure mode | Fix in TestSprite |
|---|---|---|---|
| 1 | Demo modal | Form fields aren't visible until 4s after click. Default test wait (~3s) times out. | Open the failing step → bump timeout to 6s → re-run → passes. |
| 2 | Dashboard KPI cards | Real values aren't in the DOM until 4s after page load. Asserting on KPI text early fails. | Same fix path: edit the wait/timeout for that step. |

### Suggested PR-demo change (Feature 2)

Rename the hero CTA "Try the live dashboard" → "Open the demo" via a single-line edit on github.com. The PR triggers the connected preview deploy, which TestSprite picks up and re-runs the suite against — bot comments the result on the PR.

---

## 8. Visual design

- **Theme:** dark, glassmorphic, gradient-heavy (violet → fuchsia accents on near-black).
- **Type:** Inter for UI, Instrument Serif italic for accent words.
- **Motion:** Fade-up on scroll, marquee scroll for logos, pulse-slow for orbs, shimmer for skeletons.
- **Background:** subtle grid + radial gradient orbs + film grain overlay.
- **Components:** rounded-2xl cards, glass nav, gradient-stroked primary buttons.

---

## 9. Acceptance criteria

- [x] Both pages render correctly at desktop (≥ 1024px) and tablet (768px).
- [x] All `data-testid` attributes resolve uniquely.
- [x] Demo modal exhibits 4s loading state and reveals form afterward.
- [x] Dashboard KPIs exhibit 4s skeleton state and resolve to populated cards.
- [x] All form submissions show success toast.
- [x] Pricing toggle correctly swaps monthly/yearly amounts.
- [x] Time range, chart type, and user filter tabs all visually toggle "active".
- [x] No console errors at page load.
- [x] No login flow exists anywhere in the product.

---

## 10. Out of scope

- Real backend, persistence, or analytics ingestion.
- Mobile responsiveness below 768px (acceptable to degrade).
- Accessibility audit beyond reasonable defaults.
- Localization.
- SEO beyond meta title/description.
