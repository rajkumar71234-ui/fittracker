# Minimal Health Tracker — notes for Claude Code

Rajkumar's (Chennai) weight-loss tracker PWA, used on iPhone from the Home Screen.
Live: https://rajkumar71234-ui.github.io/fittracker/ (GitHub Pages, served from `main`).
Goal in the app: lose 6 kg in 90 days. Rajkumar is not a developer — he describes changes
in plain words and expects them built **and deployed** without asking for approval.
Reply in simple English; keep explanations short.

## Files
- `index.html` — the whole app: inline CSS + one big inline `<script>` (vanilla JS, no build step).
- `sw.js` — service worker (cache name `fittracker-vNNN`, plus push / notificationclick handlers).
- `manifest.webmanifest`, `icons/` — PWA install bits.
- `push-key.json` — public VAPID key for meal reminders (public, safe).
- `reminder/remind.mjs` + `.github/workflows/meal-reminder.yml` — free meal reminders:
  GitHub Actions runs every 15 min, reads Firestore with the `FIREBASE_SA` repo secret,
  sends web-push to users whose breakfast/lunch/dinner isn't logged by their own reminder time.
  Manual run input `slot=setup` only creates keys; `test=true` sends to the admin only.
- `config.json` — AES-sealed config (Gemini key etc.). Never print or commit secrets in plain text.

## Deploy (every change)
1. Bump the version in **three** places: `tracker · vNNN` and `Tracker vNNN ·` in `index.html`,
   and `fittracker-vNNN` in `sw.js` (same number, +1).
2. Syntax check: extract the last `<script>` and run `node --check` on it.
3. Commit and push to `main`. Pages goes live in ~1–2 min. Verify with:
   `curl -s "https://rajkumar71234-ui.github.io/fittracker/?x=$RANDOM" | grep -o "tracker · v[0-9]*"`
4. Tell him to close and reopen the app from the Home Screen icon.

## Backend
- Firebase (free Spark plan only — he will not pay): project `minimal-health-tracker`,
  Email/Password auth with verify + reset, Firestore (asia-south1).
- Firestore: `users/{uid}` (email, profile, remind{on,times}, push[], remindSent),
  `users/{uid}/days/{YYYY-MM-DD}` (day object), `legacy/{oldUsername}`, `config/push` (VAPID private, server only).
- Admin = rajkumar71234@gmail.com (Admin tab: user list, view-as read-only, Excel of all users).
- AI: Google Gemini via the user's own key (`askGemini` / `askVision`): food photos, voice audio,
  medicine info. Models `gemini-3.8-flash` → `gemini-3.5-flash-lite` → `gemini-3.6-flash`, thinking "low",
  35 s time limit per try.

## Key code (search by name in index.html)
- Data: `S` state, `S.data.days[date]`, `mutateDay`, `dayOf`, `S.date` shared by all pages.
- Food: `FOOD` list (name, kcal, P, C, F per 100 g, serving g, label) + `FOOD_HEADS` (which Intake
  heading: b e l d p n f s w x) + `MICRO` (15 nutrients per 100 g, order in `MICRO_KEYS`).
  **Every food must have a MICRO entry.**
- Headings: `SLOTS` (Breakfast, Egg, Lunch, Dinner, Sprouted, Nuts & seeds, Fruits, Tea & Snacks,
  Whey protein, Electrolytes). Suggestions skip headings missing from `SLOT_SHARE`.
- Home quick counters: `SNACKQ` (sprouts, chicken, guava, banana, pumpkin, almonds, sesame, fig,
  electrolytes, oats drink…) + `sheetWheyQ` (whey / egg).
- Typing / voice: `parseFoodText` + `matchFood` (local, offline), `foodFromText`, `sheetTalk`
  (live speech-to-text via SpeechRecognition, audio→Gemini fallback), `sheetTypeFood`.
- Nutrition: `dayNutrition` (meals + nutrient-carrying medicines via `medMeals`), `todayTable`,
  `nutritionNeeds`, `microRDA`, `mealMacros` (green/red chips).
- Targets: `dailyTarget` (base = BMR×1.1, constant eat target, burn derived), `burnTarget`, `dayStats`
  (burned = full workout kcal + steps kcal).
- Meds: `viewMeds`, `fetchMedInfo` → `profile.medInfo2[name] = {line, nut}`; BP/sugar/SpO₂/temp readings.
- Sheets: `S.sheet.kind` router in `renderSheet`; actions in the `ACT` object (`data-act="…"`).
- Test exports: `window.__fittrack`.

## Style rules he has asked for
- Blue theme, all buttons the same solid blue; good numbers green, bad numbers red.
- Layout must work on a 375–390 px iPhone; bottom tab bar fixed (`#app` is the scroll container).
- Keep it free: no paid services, no SMS OTP.
