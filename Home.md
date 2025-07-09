# 🧰 Backend Features Overview — `tag-api`

This document outlines the backend logic, business tooling, and infrastructure planned for the Twisted Artists Guild API.

---

## 💳 Payments & Sales Tracking

- Accept online payments, in-person tap/swipe, and cash/manual entry.
- Flat 6.5% transaction fee (configurable; board-approved cap at 10%).
- Support for multiple vendors (Stripe prioritized, fallback enabled).
- POS compatibility: tabletop cash drawers and mobile devices.
- Smart form UX meant to accommodate all creators.
- Double-entry system via external accounting API (no reinventing wheels).

---

## 📦 Cost & Margin Estimator

- Detailed line-item material and labor tracking.
- Solo pay rates and team-based hourly breakdowns.
- Packaging and shipping cost estimates (with in-person pickup discount logic).
- Profit goal inputs (min/max range or percentage targets).
- Artist Suggested Retail Price (ASRP) calculator. 
  - Considering variable pricing model based on trends. 
- Guild pricing overrides to optimize value, reach, and delivery.
- Option to allocate profit % to the Artist Member Stock Purchase Plan (AMSPP). 
  - (Requires legal review, will be backlogged until completed)

---

## 🧾 Accounting & Compliance

- Mileage and business expense tracking via GPS and OCR.
- Budgeting tools for solo artists and multi-employee collectives.
- Inventory management and asset logs.
- Timesheets, payroll, invoices, deposits, payments, receipts.
- Artist-client contract builder with term negotiation workflow.
- Unified double-entry ledger across multiple e-commerce sources.

---

## 📂 Project & Event Management

- Project management system: comms, milestones, progress, auto-contracts.
- Event management workflows with:
  - Interactive venue map overlays
  - Vendor zones, restrooms, bar, stage
  - Public/staff pins for real-time announcements

---

## 📣 CRM & Marketing

- CRM vendor integration to unify multiple social media accounts.
- Dashboard for engagement tracking, DM responses, follow-ups.
  - *Design constraint*: future LLM agent to auto-reply on behalf of artists.
- Marketing campaign support:
  - Push posts and videos to FB, IG, TT, X, Google Ads
  - Target demographic tools, budget controls
  - AI-assisted copywriting (future)
  - Guild co-funding for independent artist campaigns

---

## 🗳️ Governance & Cooperative Features

- Stockholder petition system for board proposals.
- Voting engine tied to verified artist stock accounts via external API.
- Board-driven initiatives with opt-in approval workflows.

---

## 📊 Insights & Editorial Tools

- Conversion dashboard for artists and the guild.
- Blog for legal/incorporation best practices.
- News publishing system for features and public-facing stories.

---
