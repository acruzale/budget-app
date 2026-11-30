# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
One person: the owner, tracking their own money privately. Not shared with a partner or others.

## Product Purpose
Flow is a private personal budget app. It shows where income goes (spending by category, bills, savings goals) and what is still free to spend this period. Success is the owner keeping an honest, current picture of their money with little effort.

## Positioning
Built around the owner's own Swiss banking life: CHF amounts in de-CH formatting, CSV import from their bank with auto-categorisation for Swiss merchants (Migros, Coop, SBB, ZVV, TWINT), a budget period that can start on payday, and savings "jars" set aside from the real account balance.

## Operating Context
- Main ritual: an evening review session. Import the bank CSV, swipe through "to review" transactions (right = OK, left = skip), fix categories, then look at the month.
- Also used for planning budgets and goals, and for quick checks.
- Phone-first single page (max width ~560px), installable feel (`viewport-fit=cover`, safe-area insets).

## Capabilities and Constraints
- Tabs: Activity (balance, calendar, transaction list, filters/search, add/review/import), Flow (income → spending groups → categories → saved, as a river/sankey chart), Bills (recurring monthly/yearly bills, upcoming/complete, mark to cut), Budget (expected income vs planned spending, goals and free-to-spend; per-category bars with rollover; flexible pool), Savings (account balance split into goal jars, contributions timeline), Settings (categories with subcategories, tags, tab colours, budget start day, sign out).
- Ranges: week / month / year, with previous/next navigation.
- Category groups: Income, Fixed Expenses, Variable & Daily; each category has an emoji, a colour and optional subcategories.
- Stack: one static `index.html` (vanilla JS, no build step), Firebase Auth (email/password) and Firestore with offline persistence. Must keep working as a single file without a framework unless the owner decides otherwise.

## Brand Commitments
- Brand colour: **pine forest green**, the owner's favourite colour. It replaces the current sage/olive (`#8a9a5b`), which is not the owner's favourite.
- Name: "Flow" (current, not explicitly made binding).

## Evidence on Hand
- Real data lives in the owner's Firestore; mockups must use synthetic, labelled demo data.
- No logo or other brand assets exist.

## Product Principles
1. Honest numbers first: what's spent, what's committed, what's actually free.
2. The evening review should feel quick and calm, not like a chore.
3. Private by default: one person, no social or sharing features.
4. Swiss money as it really looks: CHF, de-CH formatting, local merchants.
