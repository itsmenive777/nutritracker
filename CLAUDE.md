@AGENTS.md

# Nivenok Nutri Tracker

A single-page web app for logging meals and tracking daily calorie and macro totals against a daily goal.

## What it does

- **Header**: app name ("Nivenok Nutri Tracker"), the user's name (if set), today's date, a daily calorie progress bar (green under goal, amber near goal, red over goal), and a protein/carbs/fat macro breakdown — each shown as consumed vs. goal. A settings icon opens a popover to edit the user's name and daily goals (`PUT /api/goals`).
- **Three ways to add food** to today's log, via a tabbed "Add Food" panel:
  - **Quick Add**: search a catalog of 22 common foods or browse them as a quick-add grid.
  - **Describe Meal**: type a plain-English description (e.g. "grilled chicken with rice and salad") and Gemini returns estimated nutrition for each food it identifies.
  - **Upload Photo**: take or upload a photo of a meal; Gemini analyzes the image, shows a preview, and returns estimated nutrition for each food it identifies.
- A **meal-type selector** (Breakfast / Lunch / Dinner / Snack, defaulted from the current time) controls which meal new entries are logged under.
- Each food/estimate shows calories, protein, carbs, fat, and serving size, with a servings multiplier before adding.
- **Today's Log** is grouped into Breakfast/Lunch/Dinner/Snack cards, each with a per-meal calorie subtotal and an empty state ("Nothing logged yet"). A first-time user sees a hint pointing at the Add Food panel.
- Remove any logged entry; totals update immediately.
- The log, goals, and catalog persist across page refreshes (stored in a local JSON file).
- AI lookups show a loading spinner while waiting and a friendly error message if Gemini fails.

No login or accounts — it's a single-user, local app.

## Tech stack

- **Next.js 16** (App Router, Turbopack)
- **TypeScript**
- **Tailwind CSS v4**, with **Fraunces** (display) and **Plus Jakarta Sans** (body) from `next/font/google`, on a warm stone/emerald palette
- **Persistence**: a plain JSON file (`data/db.json`) read/written via Next.js Route Handlers using Node's `fs` module. No database server, ORM, or native dependencies — chosen to avoid Windows native-build issues (e.g. `better-sqlite3`) and keep the setup to zero extra packages.
- **AI nutrition lookup**: [@google/genai](https://www.npmjs.com/package/@google/genai) calling `gemini-2.5-flash-lite` with structured JSON output, using `GEMINI_API_KEY` from `.env`.

## How to run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Folder structure

```
app/
├── page.tsx                 # Server Component: reads data/db.json, renders CalorieTracker
├── layout.tsx                # root layout, fonts, metadata
├── api/
│   ├── foods/route.ts        # GET -> { foods: Food[] }
│   ├── goals/route.ts        # GET -> { goals, userName }; PUT { calories, protein, carbs, fat, userName? } -> { goals, userName }
│   ├── log/
│   │   ├── route.ts           # GET ?date=YYYY-MM-DD -> { entries }; POST -> add entry
│   │   └── [id]/route.ts      # DELETE -> remove entry
│   └── nutrition/
│       ├── text/route.ts      # POST { description } -> AI nutrition estimate
│       └── image/route.ts     # POST multipart "image" -> AI nutrition estimate
└── components/
    ├── CalorieTracker.tsx     # client component, owns state, computes totals
    ├── AppHeader.tsx          # sticky header: app name, user name, date, progress bar, macro breakdown, settings
    ├── CalorieProgressBar.tsx # calorie consumed/goal bar, color-coded green/amber/red
    ├── MacroBreakdown.tsx     # protein/carbs/fat consumed-vs-goal bars
    ├── GoalSettings.tsx       # popover to edit the user's name and daily goals
    ├── MealTypeSelector.tsx   # Breakfast/Lunch/Dinner/Snack segmented control
    ├── LogModeTabs.tsx        # tab switcher: Quick Add / Describe Meal / Upload Photo
    ├── FoodSearch.tsx         # search bar + quick-add grid (Quick Add tab)
    ├── FoodCard.tsx           # one food: macros, servings input, Add button
    ├── DescribeMealTab.tsx    # textarea -> POST /api/nutrition/text -> result cards
    ├── UploadPhotoTab.tsx     # file input + preview -> POST /api/nutrition/image -> result cards
    ├── EstimateItemCard.tsx   # one AI nutrition estimate: macros, servings input, Add button
    ├── Spinner.tsx            # small loading spinner used by the AI tabs
    ├── icons.tsx              # inline SVG icons (meal-type icons, trash, settings)
    └── FoodLog.tsx            # today's log grouped by meal type, with remove buttons

lib/
├── types.ts                  # Food, LogEntry, Goals, Database, NutritionEstimate*, MealType
├── db.ts                      # readDb()/writeDb() helpers for data/db.json
└── gemini.ts                  # Gemini client, schema, prompt, nutrition estimate helpers

data/
└── db.json                   # food catalog (22 items) + today's log entries + daily goals + user name
```

## Data model

```ts
type MealType = "breakfast" | "lunch" | "dinner" | "snack";

interface Food { id, name, calories, protein, carbs, fat, servingSize }
interface LogEntry { id, foodId, foodName, servings, calories, protein, carbs, fat, date, loggedAt, mealType }
interface Goals { calories, protein, carbs, fat }
interface Database { foods: Food[]; log: LogEntry[]; goals: Goals; userName: string }
```

Log entries snapshot the food's macros at the time of logging (`food.X * servings`), so totals are simple sums and unaffected by later catalog edits. Default goals are `{ calories: 2000, protein: 150, carbs: 225, fat: 65 }`, editable via the header's settings popover. `userName` defaults to `""` (empty); when set, it's displayed below the app name in the header.

## AI nutrition lookup API

Two backend-only routes return AI-estimated nutrition data, used by the Describe Meal and Upload Photo tabs:

```ts
interface NutritionEstimateItem { name, calories, protein, carbs, fat, servingSize }
interface NutritionEstimateResponse { items: NutritionEstimateItem[]; totalCalories, totalProtein, totalCarbs, totalFat }
```

- `POST /api/nutrition/text` — body `{ description: string }` → `200 NutritionEstimateResponse`, `400` if `description` missing, `500` on Gemini errors.
- `POST /api/nutrition/image` — multipart/form-data with field `image` (file) → `200 NutritionEstimateResponse`, `400` if no image, `500` on Gemini errors.

`POST /api/log` accepts either shape, both including the selected `mealType`:

```ts
type LogRequestBody =
  | { foodId: string; servings: number; date: string; mealType: MealType }
  | { item: NutritionEstimateItem; servings: number; date: string; mealType: MealType };
```

The `foodId` form looks up the food in `db.foods`. The `item` form (used by the AI tabs) builds a `LogEntry` directly from the estimate, with a synthetic `foodId: crypto.randomUUID()` (the item is never added to `db.foods`). Both forms scale macros by `servings` and return `201 { entry }`; `400 { error: "Invalid request body" }` if neither `foodId` nor `item` is present.

## Next Steps

- Deploy to Vercel for access from any device.
- Food history view with charts (weekly/monthly calorie and macro trends).
- User preferences (units, theme, multiple goal presets).
- Barcode scanning to look up packaged foods.
- Date navigation (view/edit logs for previous days, not just today).
- Editable food catalog (add/edit/remove custom foods via the UI).
- Optional: migrate `data/db.json` to SQLite if the log grows large or multi-device sync is needed.
