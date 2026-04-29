# Nimbus — Product Requirements Document

**Version:** 1.0
**Date:** 2026-04-29
**Status:** v1 build
**Owner:** Product

---

## 1. Overview

**Nimbus** is an AI-native product analytics platform that turns billions of product events into clear, narrated insights. It replaces the typical patchwork of dashboards, SQL editors, and alerting tools with a single warehouse-native surface that can answer questions in plain English.

This PRD describes v1 of the Nimbus web product: a public-facing marketing landing page and an in-app analytics dashboard. The two surfaces share a single visual system and form a complete top-of-funnel through first-time-use experience.

---

## 2. Goals

### Product goals
- Present a stunning, modern SaaS landing page that converts visitors into trial users.
- Provide a functional analytics dashboard that demonstrates the product's core value (real-time KPIs, charts, AI insights, user management).
- Maintain a single coherent visual system — typography, color, motion, layout — across both surfaces.
- Avoid authentication friction in v1: visitors can launch the dashboard directly from any CTA.

### Non-goals
- No real backend, persistence, or data pipelines in v1 — the dashboard renders curated demonstration data.
- No mobile-app surface; web only. Below 768px the layout is allowed to degrade gracefully.
- No localization in v1.

---

## 3. Target users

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

---

## 5. Information architecture

```
/  (index.html)        Landing page
└── #features          Feature grid
└── #pricing           Plans & billing toggle
└── #customers         Testimonials
└── #faq               Collapsible FAQ
└── Newsletter form    Email capture
└── Demo modal         Booking form

/dashboard.html        Analytics dashboard
└── Sidebar            Workspace + section nav
└── Topbar             Search, Ask AI, notifications
└── KPI grid           Four metric cards
└── Activations chart  SVG line chart with type tabs (line/bar/area)
└── Top events panel   Bar list
└── AI insight banner  Dismissible alert
└── Users table        Filterable list with delete confirmation
└── Invite modal       Email + role
```

---

## 6. Detailed feature spec

### 6.1 Landing page (`index.html`)

#### Navigation bar
- Sticky; transitions to a glass panel after the user scrolls 12px.
- Links: Features, Pricing, Customers, FAQ, Dashboard.
- Right side: "Book a demo" (opens modal) and "Launch app" (CTA → `dashboard.html`).

#### Hero section
- Animated gradient headline: *"Analytics that actually explain."*
- Subheadline + two CTAs: primary "Try the live dashboard" and secondary "Book a 15-min demo".
- "New" announcement chip with pulsing dot.
- Live dashboard preview rendered as inline SVG with three KPI cards and an activations chart.

#### Logo marquee
- Continuously scrolling list of customer wordmarks (Linear, Vercel, Notion, Figma, etc.) with masked edges.

#### Features grid
- Six cards: Real-time pipelines, Ask in plain English, Anomaly detection, Composable dashboards, Warehouse-native, SOC 2 + HIPAA.
- Each card has an icon, title, description, and hover-lift effect.

#### Pull quote
- Large italic serif testimonial with author and avatar.

#### Pricing
- Three tiers: Starter (free), Team ($49/seat/mo, "Most popular"), Enterprise (custom).
- **Billing toggle** swaps both prices and period suffix between monthly and yearly (−20%).
- Each tier has a feature list and a CTA. Starter and Team CTAs route to the dashboard; Enterprise opens the demo modal.

#### Customers
- Three testimonial cards with five-star rating and avatar.

#### FAQ
- Four collapsible `<details>` items. Plus icon rotates 45° on open.

#### Newsletter
- Email input + Subscribe button. Submission shows a confirmation toast.

#### Footer
- Four-column grid: Product, Company, Legal, Brand.

#### Demo modal
- Triggered by any "Book a demo" / "Talk to sales" / hero secondary CTA.
- Renders a loading state while the booking form is prepared, then shows the form.
- Form fields: full name, work email, company, team-size select.
- Closes via X button, backdrop click, or successful submit. Successful submit shows a confirmation toast.

### 6.2 Dashboard (`dashboard.html`)

#### Sidebar
- Workspace switcher (Acme Inc.).
- Nav items: Overview, Funnels, Cohorts, Events, Alerts (with unread badge), Settings.
- Clicking any item updates the active state visually.
- Trial countdown card with "Upgrade plan" CTA at the bottom.

#### Topbar
- Global search input.
- "Ask Nimbus AI" button → opens a slide-in panel with a query textarea and Send button.
- Notifications bell with unread dot → opens/closes a dropdown listing recent alerts.
- User avatar.

#### KPI grid
- Four metric cards: MRR, Active users, Churn, Avg. session.
- Each card shows label, value, and ± delta vs. prior period.
- Cards animate in once data is loaded.

#### Activations chart
- SVG line chart with gradient area fill and chart-type tabs (Line / Bar / Area).

#### Top events panel
- Bar list with event name, count, and an animated progress bar.

#### AI insight banner
- Violet-bordered card with anomaly explanation and dismiss button.
- Dismiss animates the card out reliably.

#### Users table
- Columns: User (avatar + email), Plan, Last active, Status, Action.
- Filter tabs: All / Active / Churned.
- Each row has a trash icon → opens delete-confirm modal. Confirming animates the row out and shows a toast.
- "+ Invite" button on header opens the invite modal (email + role) and shows a confirmation toast on submit.

#### Time range tabs
- 7d / 30d / 90d / 12m. 30d active by default.

#### Top actions
- "Export" → triggers an export-ready toast.
- "+ New dashboard" → triggers a creation toast.

---

## 7. Test surface

The build is instrumented for clean test selectors:

- All interactive elements have `data-testid` attributes (e.g. `data-testid="hero-primary"`, `data-testid="demo-submit"`, `data-testid="user-delete-0"`).
- This guarantees stable locators for generated tests.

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
- [x] All interactive controls (buttons, links, toggles) produce visible UI feedback.
- [x] Pricing toggle correctly swaps both prices and period suffixes between monthly and yearly.
- [x] Sidebar items update active state on click.
- [x] Notifications and Ask AI controls open and close their respective panels.
- [x] Invite, Export, and New Dashboard controls produce visible feedback.
- [x] AI Insight card dismiss is reliable.
- [x] All form submissions show a success toast.
- [x] No console errors at page load.
- [x] No login flow exists anywhere in the product.

---

## 10. Out of scope

- Real backend, persistence, or analytics ingestion.
- Mobile responsiveness below 768px (acceptable to degrade).
- Accessibility audit beyond reasonable defaults.
- Localization.
- SEO beyond meta title/description.
