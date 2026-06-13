# Nivenok Nutri Tracker — Plan

## What We Built

A single-user, single-page calorie and macro tracker (Next.js 16 + TypeScript + Tailwind CSS v4,
local JSON persistence), branded **Nivenok Nutri Tracker**:

- Three ways to log food: a 22-item quick-add catalog, a plain-English "Describe Meal" box, and
  an "Upload Photo" tab — the latter two powered by Gemini (`gemini-2.5-flash-lite`) for AI
  nutrition estimation.
- A sticky `AppHeader` with the app name, the user's name (if set), today's date, a color-coded
  calorie progress bar (green/amber/red against a daily goal), and a protein/carbs/fat macro
  breakdown.
- A settings popover for the user's name and daily goals (`GET/PUT /api/goals`).
- A meal-type selector (Breakfast/Lunch/Dinner/Snack, defaulted from the time of day) that tags
  every logged entry.
- Today's Log grouped into Breakfast/Lunch/Dinner/Snack cards with per-meal subtotals, empty
  states, and a first-time-user hint.
- Loading spinners, an upload drop-zone with image preview, and friendly red-tinted error
  messages for the AI tabs.

## What We Improved

**Redesign pass** (`docs/2026-06-13-professional-redesign.md`) — a three-cycle Ralph-style loop
(build → review against the `frontend-design` skill → fix → repeat), starting from a
functionally-complete but visually generic build:

- A distinctive visual identity: **Fraunces** (display) + **Plus Jakarta Sans** (body) on a warm
  stone/emerald palette, replacing the default Geist/Arial-on-white look.
- The daily-goal progress bar and macro-breakdown visuals (previously just raw numbers).
- Meal-category grouping for the log (previously a flat list).
- A corrected, well-formed settings icon (the first draft had a malformed SVG path).
- Higher-contrast secondary text (`stone-400` → `stone-500`) for empty/error states.
- `focus-visible` rings on every interactive control for keyboard accessibility.
- A mobile-safe meal-type selector that doesn't overflow on narrow screens.
- End-to-end verification of error paths (`400` on invalid goals, `400` on an invalid log body)
  and the happy path (logging a food updates the progress bar and appears in the right meal
  group).

**Rebrand + user name pass** (`docs/2026-06-13-nivenok-rebrand.md`) — a two-cycle loop, with a
"do not change the existing look and feel" constraint:

- Renamed the app to "Nivenok Nutri Tracker" in the header and page title.
- Added a `userName` field (`Database`, `data/db.json`), extended `GET/PUT /api/goals` to read
  and write it, added a "Name" input to the settings popover, and display it below the title in
  the header when set.
- Every new element reuses existing design tokens (fonts, colors, spacing, borders, focus rings)
  — no new look-and-feel was introduced.
- Re-verified the redesign-pass features (progress bar, macro breakdown, meal grouping, card
  entries) and `npm run lint` / `npm run build` after the change.

## Future Roadmap

- **Deploy to Vercel** for access from any device.
- **Food history & charts** — weekly/monthly views of calorie and macro trends.
- **User preferences** — units (kcal/kJ), theme, multiple goal presets (cut/maintain/bulk).
- **Barcode scanning** for packaged foods.
- Date navigation to view/edit previous days' logs.
- An editable food catalog (add/edit/remove custom foods via the UI).
- Optional: migrate `data/db.json` to SQLite if the log grows large or multi-device sync is
  needed.
