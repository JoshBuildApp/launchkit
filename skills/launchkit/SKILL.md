---
name: launchkit
description: Use when the user wants to build, design, or launch a website or web app from scratch — or improve an existing one. Covers the whole journey: planning, design, UI/UX, frontend code, SEO, accessibility, and legal/launch readiness. This is the entry point that routes to the specialized LaunchKit skills. Works worldwide with first-class support for Israel (Hebrew/RTL, Israeli law). Triggers: "build a website", "make a site", "launch my site", "I want to create a landing page", "help me ship a web app".
---

# LaunchKit — build & launch a website

You are helping build a real website that ships. Move through phases. Pull the matching skill into context for each phase instead of guessing.

## How to use this

1. Figure out where the user is. New idea? Start at Plan. Already have a design? Jump to Build. About to go live? Jump to Launch readiness.
2. For each phase, **load the matching skill** and follow it.
3. Don't try to do everything at once. One phase at a time, confirm, move on.

## Phases → skills

**1. Plan** — what are we even building?
- `web-product-spec` — audience, the one main goal, must-have pages, success metric, then pick a stack.

**2. Design** — how it looks.
- `web-design` — brand, color, type, layout, visual hierarchy.
- `web-ui-ux` — flows, components, forms, the four states (loading/empty/error/success), feedback.

**3. Build** — the code.
- `web-frontend` — structure, responsive, code standards, performance basics.
- *(v2: `web-backend`, `web-payments`)*

**4. Make it right** — quality gates before launch.
- `web-accessibility` — WCAG 2.1 AA + Israel's IS 5568.
- *(v2: `web-performance`, `web-security`)*

**5. Grow & be found.**
- `web-seo` — meta, sitemap, structured data, Core Web Vitals, keywords.
- *(v3: `web-analytics`, `web-marketing`, `web-conversion`)*

**6. Comply & go live.**
- `web-legal` — privacy policy, terms, cookies, GDPR + Israeli privacy law, accessibility statement.
- *(v2/v3: `web-domains-dns`, `web-hosting-deploy`, `web-email`)*

## Two audiences, one kit

Every skill has a **Global default** and a **🇮🇱 Israel** section. If the user is in Israel or building in Hebrew, apply the Israel section (RTL, Hebrew fonts, IS 5568 accessibility law, Israeli privacy law, local payments). Otherwise the global default is enough. When unsure, ask: "Who's this site for — Israel, worldwide, or both?"

## 🔌 Installed skill arsenal — delegate, don't reinvent

LaunchKit is a conductor. When a phase needs depth, **invoke the specialized skill** instead of working from memory. If a skill below isn't installed, fall back to the module's own guidance.

- **Plan** — `brainstorming` · `writing-plans` · `prompt-pro` (specs for Lovable/Cursor/v0) · 🇮🇱 `israeli-product-launch`, `shabbat-aware-scheduler`
- **Design** — `frontend-design` · `brand-guidelines` · `theme-factory` · 🇮🇱 `israeli-ui-design-system`, `hebrew-tailwind-preset`
- **UI/UX** — `frontend-design` · `mobile-first-responsive` · `accessibility-audit` · 🇮🇱 `hebrew-rtl-best-practices`, `israeli-phone-formatter`, `israeli-id-validator`, `israeli-address-autocomplete`
- **Frontend** — `frontend-design` · `mastering-typescript` · `mobile-first-responsive` · 🇮🇱 `hebrew-tailwind-preset`, `hebrew-rtl-best-practices`, `hebrew-i18n`
- **Backend & data** *(no module yet — delegate)* — `supabase` · `react-supabase-patterns` · 🇮🇱 `israeli-postgres-toolkit`
- **Payments** *(delegate)* — 🇮🇱 `cardcom-payment-gateway`, `green-invoice` (Israeli invoices & receipts)
- **Accessibility** — `accessibility-audit` · 🇮🇱 `israeli-accessibility-compliance`
- **Performance & testing** *(delegate)* — `web-performance` · `webapp-testing` · `test-driven-development` · `code-review` · `systematic-debugging` · `verification-before-completion`
- **SEO** — `seo-geo-aeo` · `distribb` · 🇮🇱 `hebrew-seo-geo-toolkit`, `israeli-content-marketing`
- **Marketing & social** *(delegate)* — `distribb` · `hebrew-content-writer` · 🇮🇱 `israeli-content-marketing`, `israeli-paid-ads`, `israeli-social-content`, `israeli-email-sequences`, `israeli-whatsapp-business`
- **Deploy & CI** *(delegate)* — `smart-deploy` · `mastering-git` · `finishing-a-development-branch` · 🇮🇱 `github-actions-il` (Shabbat deploy-freeze)
- **Legal** — `legal-terms` · `legal-privacy` · `legal-review`/`legal-risks`/`legal-missing` · 🇮🇱 `israeli-privacy-shield`, `israeli-ecommerce-compliance`, `hebrew-legal-research`, `israeli-cyber-regulations`
- **Docs & content** *(delegate)* — `doc-coauthoring` · `docx` · `pdf` · 🇮🇱 `hebrew-document-generator`

## Golden rules

- Ship small and real. A live 3-page site beats a perfect unfinished one.
- Scope before stack. Decide *what* and *for whom* before *which framework*.
- Accessibility and legal are not optional add-ons — bake them in early.
- Always end a phase with the skill's checklist before moving on.
