# meal-plan-dashboard

A phone-friendly review dashboard for the McDonald family's Meal Plan Pipeline — Pantry Check → Ad Intake → Item Picker → Recipe Picker → Meal Visualizers → Cart Build + Prep Plan → Order & Pickup / Follow-Up. Live (dual-hosted as of 2026-12-06, see **Hosting** below) at **https://meal-plan-dashboard-app.web.app** (official) and **https://servicemac74.github.io/meal-plan-dashboard/** (kept live during the migration).

**This app does not generate meal plans.** The pipeline itself is a prompt-driven process (Codex or Claude sessions with vault/pantry access) documented in the Obsidian vault at `APP TEMPLATES/Samsung and Kroger purchasing process/meal-plan-pipeline/Meal plan pipeline spec and status.md`. This app is purely the review layer on top of that: it shows which phase a run is in, lets Chris approve or flag each of the three Recipe Picker tracks (Family Meals, Kids' Lunch, Personal Plan), log change requests against a track and see whether they've been acted on, and set next-run scope (include / weeks ahead — see "Recipe Picker's include/weeksAhead controls" below) — all from a phone, instead of reading a long chat transcript.

If you are an AI coding assistant picking this repo up with no memory of prior sessions, this file plus [`AGENTS.md`](AGENTS.md) are meant to be everything you need to edit the code safely. The vault spec above is where the actual pipeline rules/open questions live — read it before changing anything about what data this app expects, since the track/phase model here is meant to mirror that spec exactly.

## Architecture

- **One file, no build step.** `index.html` is the entire app: HTML + CSS + vanilla JS inline.
- **State lives in one JS object, `STATE`** — see the `DATA MODEL` comment at the top of the `<script>` block in `index.html` for the authoritative shape. Seven parts: `week` (label, date range, which of the 6 phases it's in), `pantry` (Pantry Check's raw inventory + candidate recipes — read-only context, no approval gate, see "Pantry Check format" below), `wantList` (an alternative Ad Intake input for a week with no Kroger ad — also read-only context, see "Want list format" below), `adIntake` (the curated ad itself, once Ad Intake has actually run for that week — see "Ad Intake format" below), `tracks` (one entry each for `dinner`/`lunch`/`personal` — status, summary, detail, a day-by-day `rows` list, review note, include-next-run flag, weeks-ahead), `orderPickup` (Order & Pickup / Follow-Up checkpoint flags — see "Order & Pickup format" below), and `history` (a capped log of past weeks' review outcomes, not full meal detail — that stays in the vault's Weekly menu log and the OneDrive `Health Seeking/Meal Plan Pipeline/` folder, which remain the systems of record). **Added 2026-12-02:** `weeks` and `currentWeekId` — see "Multi-week navigation" below. The `week`/`pantry`/`wantList`/`adIntake`/`orderPickup`/`tracks` fields above always describe whichever week is currently on screen; they are not a second, separate thing from `weeks`.
- **Persistence is two-layer:** `localStorage` (works offline) and **Firebase Realtime Database** — this app's own dedicated `meal-plan-dashboard-app` project, at path `sessions/meal-plan`, plus **Firebase Storage** under `ad-intake/` for uploaded ad PDFs/photos. Migrated 2026-12-03 off the shared `mcdonald-dashboard-01` hub project after a naming audit found that project also hosted two unrelated task trackers (`sessions/mcd`, `sessions/redhelm`) — see `index.html`'s FIREBASE SYNC MODULE comment for the full story. Database and Storage rules are scoped open (`read`/`write: true`) to just this app's paths, same open-rules convention as the rest of the family. Firebase is optional at the code level — the app still works from `localStorage` alone if the SDK fails to load or the network is down.
- **Schema versioning guards against data loss**, same mechanism as the other apps on this pattern: every write tags the payload with `SCHEMA_VERSION`. A client that sees a saved version higher than it understands blocks all editing with a full-screen reload prompt instead of silently clobbering newer data.
- **Hosting moved from GitHub-Pages-only to GitHub Pages + Firebase Hosting on 2026-12-06** — see **Hosting** below for the full history and the current official deploy target. This repo now has a `firebase.json`/`.firebaserc` added for that hosting deploy; it still only talks to the dedicated project's Realtime Database and Storage over the client SDK, nothing else changed about the Firebase config.

## Multi-week navigation (added 2026-12-02)

Chris plans more than one week at a time and wants to page back and forth between them rather than seeing only "the current week." `‹ Week 49 ›` in the header does that — tap an arrow to step to the adjacent calendar week by date.

The arrows never disable (added 2026-12-03, Chris's call: "move specifically into week 50, 51, 52, then roll over to 2027 week 1, 2"). Stepping past the last week that has real data walks the actual calendar — `computeAdjacentWeek()` adds/subtracts 7 days via native `Date` arithmetic, which handles month and ISO year-week rollover for free — and synthesizes a blank entry on arrival if that week has never been visited. A week with no pantry/want-list/track data shows one plain "Everything's empty — no pantry, Ad Intake, or recipe data for this week yet." card (`weekIsEmpty()`) instead of the normal phase-specific body, and the muted readiness line under the phase name is suppressed for the same reason. **Bug fixed 2026-12-22:** `weekIsEmpty()` only ever checked each track's legacy `rows.length`, never `candidates` (added v10, see "Day Planner & ingredient status" below) — a week with a real pushed `candidates` entry and nothing else yet (e.g. one recipe pushed before any pantry/Ad Intake data) showed the empty-state card and hid that real data. Now checks both.

**How it works, without changing the external contract:** `week`/`pantry`/`wantList`/`tracks` at the top level of `STATE` (and of the Firebase `sessions/meal-plan` node) are unchanged — they're still exactly what Codex/scripts GET and PATCH, documented below. They now always mean "whichever week is on screen." `STATE.weeks` is a lookup table, `{ <weekId>: {week,pantry,wantList,tracks} }`, of every week this app has ever seen, including that same on-screen one. `STATE.currentWeekId` says which key of `weeks` the flat fields mirror.

- **`weekId`** is computed from `week.dateRange` (`computeWeekId()` in `index.html`) — the first parseable date in the string, converted to its ISO year-week (`"2026-W49"`), so weeks sort chronologically regardless of entry order. A `dateRange` with no parseable date falls back to a slug of the label.
- **Switching weeks** (`goToWeek()`) saves what's on screen into `weeks[currentWeekId]`, then loads the target week's data back into the flat fields. Every existing render/mutation function keeps reading/writing the flat fields exactly as before — this is the only new mechanism.
- **A new week arrives exactly like today** — pasted JSON, or an external `PATCH` to `week`/`pantry`/`wantList`/`tracks`. If the incoming `week.label`/`dateRange` computes to a *different* `weekId` than what's currently active, the outgoing week is filed into `weeks` first (full fidelity — not just the `history` summary), then the new identity starts from a blank pantry/want-list/tracks slate before whatever data came with the push overwrites it. Pasting an update for the *same* week (e.g. just bumping `phaseIndex`) never blanks anything — identity only changes when `weekId` actually changes.
- **`resetWeek(false)` ("Clear everything")** removes the current week from `weeks` (it's already been archived into `history` by that point) and starts a fresh placeholder slot. `resetWeek(true)` ("Clear tracks, keep inputs") does not remove the prior week from `weeks` — it's still browsable by paging back to it — but it also starts a fresh placeholder for "awaiting next run" so the kept pantry/want-list data isn't confused with the prior week's real identity.
- **Firebase sync merges `weeks` tables across devices** rather than one device's write clobbering another's — see `_applyPayload()`'s comment in `index.html`.

## Feeding a new week in

Any of `week`, `pantry`, `wantList`, `adIntake`, `orderPickup`, and `tracks` can be sent on its own or together — each one present replaces what's on screen; anything left out keeps its current data. So a Pantry Check paste by itself (before Ad Intake/Recipe Picker have run) is normal, not a partial/broken import.

**The import box is phase-aware (added 2026-12-03).** It's still one generic paste field — `importWeek()` accepts the same mix either way — but the line above it (`importHintForPhase()` in `index.html`) and its placeholder example change to match whichever phase you're currently viewing, so pasting on Recipe Picker shows a `tracks` example instead of assuming pantry-shaped JSON.

**On your phone:** tap the gear icon (top right) → paste JSON into the textarea → "Load this week."

**On a desktop with the vault open:** either paste the same JSON into the app in a browser tab, or save it as a file in the vault's output location and have an assistant session (one with both file access and internet access — Claude Code, this repo's own maintainer session, not Codex alone) read it and push it to Firebase for you (see the REST method below). **There's no automatic "the app watches the vault folder" mechanism** — GitHub Pages serves a static file with no backend, and a vault file living on your local disk has no network path to Firebase on its own. Something with both kinds of access has to carry the data across; pasting into the app yourself is the zero-assistant way to do that.

Three ways to actually get data in, same shape of data in all three:

1. **Paste JSON in the app.** Described above.
2. **Copy-then-hand-edit.** "Copy current as JSON" in the same panel gives a starting shape to edit by hand or regenerate from a pipeline run's output.
3. **Direct REST push from a session with internet access** (Claude Code, or any assistant that can make an HTTP call) — no browser, no app, no copy-paste. This is the path for "I talked it through with my LLM, it drafted the JSON, now get it into Firebase" — the app never has to be open for this to work; it just renders whatever is in `sessions/meal-plan` the next time someone looks at it. The Realtime Database's rules are open, so a plain HTTP `PATCH` works:

   ```
   PATCH https://meal-plan-dashboard-app-default-rtdb.firebaseio.com/sessions/meal-plan.json
   Content-Type: application/json

   {
     "version": 9,
     "savedAt": "2026-12-07T18:00:00.000Z",
     "pantry": { "capturedAt": "2026-12-07", "items": [ {"location":"Pantry","item":"Rice, white","amount":"2 lb bag","notes":""} ], "candidates": ["Chicken and rice bowls — uses: rice, chicken"] },
     "week": { "label": "Week 50", "dateRange": "Dec 7–13, 2026", "phaseIndex": 0 },
     "tracks": {
       "dinner": { "summary": "...", "detail": "...", "rows": [ {"heading":"Mon","text":"...","meta":"~500 cal"} ] }
     }
   }
   ```

   Use `PATCH`, not `PUT` — `PATCH` only touches the top-level keys you send, leaving `history`, `weeks`, and any field you don't mention untouched. Any of `week`/`pantry`/`wantList`/`adIntake`/`cartBuild`/`mealVisualizers`/`orderPickup`/`tracks` can go in the same push, same shapes documented above — this isn't limited to the fields in the example.

   **Real incident, 2026-12-14 — updating one track wiped the other two.** "Top-level keys" means exactly that: Firebase's `PATCH`/`update()` replaces the *entire value* at each key you send, it does **not** deep-merge nested objects. A push like `{"tracks": {"lunch": {...}}}` treats `tracks` itself as the key being written — its new value is *only* `{"lunch": {...}}`, so `tracks.dinner` and `tracks.personal` get silently erased even though they weren't mentioned, because they're nested *inside* `tracks`, not top-level themselves. This actually happened: a Kids' Lunch track push deleted a just-approved Personal Plan track's 7 rows, caught only because Chris noticed and said so. **To update a single track without touching its siblings, use a slash-delimited key as the literal top-level JSON key**, e.g. `{"version":9,"savedAt":"...","tracks/personal":{...}}` — not `{"tracks":{"personal":{...}}}`. The slash-path form is a genuine multi-location update that only touches that one leaf; the nested-object form overwrites the whole `tracks` subtree. This applies to any nested field, not just `tracks` — same risk updating a single key inside `pantry`, `adIntake`, etc. without the rest of that object. `version` should match the real deployed `SCHEMA_VERSION` (check the top of `index.html`'s `<script>` block) — pushing a *higher* number than the deployed code understands triggers the stale-data block on every client; pushing a lower or matching one is always safe, since `normalizeState()` backfills anything missing. A raw REST push bypasses the in-app paste path's reset-on-import logic (`normalizeTrack()`'s status/changeRequests/include/weeksAhead reset only runs when JSON is pasted through the app's own Settings panel). So when pushing a fresh track run directly, set `"status": "proposed", "changeRequests": [], "include": true, "weeksAhead": 1` explicitly — otherwise a new run can silently inherit the previous week's "Approved" status (or its unresolved change requests). When instead responding to an existing change request (not starting a fresh run), see "Recipe Picker's `changeRequests`" above — set that entry's `resolved:true` in the same push rather than clearing the whole array. (Pantry has no such reset to worry about — it's pure display data, no status field.)

   **Which assistant can actually do this:** needs internet access to make the HTTP call itself, not just file/vault access. Claude Code sessions (like the one maintaining this repo) can — they have a shell and can `curl`/`Invoke-RestMethod` directly. **Codex's verified capability is browser-tab-driving** (Process.md, confirmed 2026-12-01) — whether its `exec` sandbox can also make an arbitrary outbound HTTPS call hasn't been tested; don't assume it can until that's checked.

   `savedAt` must be newer (ISO 8601, lexically greater) than whatever's already stored, or connected clients won't pick up the change until they reload.

## Want list format (no Kroger ad this week)

The gear-icon panel has a second, separate box just for this — not the structured JSON box above — because it's meant to be the fast path, especially on a phone. It accepts any of three formats, auto-detected:

- **JSON**: `{"wantList":{"items":[{"item":"Milk","category":"","notes":""}]}}`, or a bare array of item name strings.
- **CSV**: a header row containing an "item" column triggers CSV mode (`Item,Category,Notes` — `Category`/`Notes` optional). Quoted fields are supported, so `"Rice, white",Pantry,2 lb bag` parses as one item, not two.
- **Free text**: no JSON brackets, no recognized CSV header → one item per line. This is the default for anything typed straight into a phone.

`category`/`notes` are optional and often blank — Ad Intake (done in chat, not in this app) is what actually categorizes and curates the list, the same as it would with a real ad. The want-list card has no approval gate for the same reason the pantry card doesn't: it's raw input, not a reviewed result.

To clear an existing want list, use the main "Load this week" JSON box with `{"wantList":{"items":[]}}` — the dedicated want-list box treats zero parsed items as a mistake (nothing pasted, or unparseable text), not a clear-it request.

## Ad Intake format (added 2026-12-03; source uploads added 2026-12-04)

Added at Chris's request to close a real gap: he may pre-seed weeks well ahead of their actual date, and "haven't gotten that week's ad yet" is normal in that case, not a problem — but he still needed a way to tell "no ad yet" apart from "no ad will be used, see want list instead," and to add the real ad in later once that week comes around. `adIntake.items` is the curated ad itself — same shape as `wantList` (`{"adIntake":{"capturedAt":"2026-12-07","items":[{"item":"Chicken thighs","category":"meat","notes":"BOGO"}]}}`), pasted into the same main "Load this week" JSON box, for whichever week it belongs to (page `‹ ›` to that week first, or include a matching `week` block in the same paste).

Precedence when the Ad Intake phase renders: `adIntake.items` (if it has items) → `wantList` (if it has items, same as before) → a plain "No ad captured yet for this week — add it in once it's out" message. That fallback message is intentionally calm/non-alarming — absent is the expected state for a week planned far in advance, not an error.

### Ad Intake source material — upload a file or paste a link (v9, 2026-12-04)

Before `items` exists, the Ad Intake phase now shows an always-visible "source material" card where Chris can actually get the raw ad into the system from his phone, instead of only pasting already-curated JSON:

- **Upload a file** (PDF, photo) — goes straight to this app's dedicated Firebase Storage bucket, under `ad-intake/<timestamp>-<sanitized filename>`. The resulting record (`adIntake.sources`) carries `kind:"file"`, the Storage path, a download URL, the original filename, and size.
- **Paste a link** — a vendor's sale page, an emailed ad URL, anything a browser-based session can read without a file. Stored as `kind:"link"` with just the `url`.

Both kinds accept an optional note (shown next to the entry, e.g. "weekly ad" or "produce flyer"). Removing a source (the card's own "Remove" button) also deletes the file from Storage if it was a file — nothing is left orphaned in the bucket.

**This is raw input, not the curated list** — same "read-only context, no approval gate" rule as `pantry`/`wantList` (AGENTS.md rule 9). The app never reads or transcribes the file itself; that's still a chat session's job (vault spec §4). The bridge: `MAC-APPS-LOCAL-OPS/meal-plan-dashboard-export/export-ad-intake.ps1` pulls any file sources down into the OneDrive `Health Seeking/Meal Plan Pipeline/<year>/Week XX/` folder — the same folder every other weekly file for that week lands in, not a separate `ad-intake` folder (and writes any link sources to a small text file alongside them), so whichever assistant does the actual ad-reading finds it in the same place a manually-dropped ad PDF would have gone.

`adIntake.sources` shape:
```json
{"adIntake":{"sources":[
  {"id":"src-1-...","kind":"file","url":"https://firebasestorage.googleapis.com/...","storagePath":"ad-intake/1733...-weekly-ad.pdf","originalName":"weekly-ad.pdf","size":482913,"note":"","addedAt":"2026-12-04T13:00:00.000Z"},
  {"id":"src-2-...","kind":"link","url":"https://www.kroger.com/weeklyad","storagePath":"","originalName":"","size":0,"note":"emailed link","addedAt":"2026-12-04T13:05:00.000Z"}
]}}
```
A REST `PATCH` can add a `kind:"link"` source the same way the app's own UI does (no Storage upload needed for a link) — but adding a `kind:"file"` source this way only makes sense if the file already exists at that `storagePath` in Storage; pushing a `file` record with a URL that doesn't actually resolve just leaves a broken link in the card.

## Order & Pickup format (added 2026-12-03)

Item Picker, Cart Build + Prep Plan, and Order & Pickup / Follow-Up are mostly handled outside this app — by live Codex/Claude browser sessions driving Kroger and Samsung Food, and by markdown files in the vault and OneDrive (see the vault's `Meal plan pipeline spec and status.md` §3.4 and that same folder's `Process.md`'s "Alpha purchasing checkpoints" for the full per-ingredient ledger — that stays the real record, this app doesn't duplicate it). `orderPickup` is the one exception: a small, glance-able summary of the last phase's checkpoints, added so Order & Pickup / Follow-Up isn't just a static "tracked elsewhere" line.

```json
{"orderPickup":{"orderPlacedAt":"2026-12-07","pickupDate":"Dec 9, 4pm","pickupVerifiedAt":"","followUpNeeded":false,"note":""}}
```

- `orderPlacedAt` / `pickupVerifiedAt` — free-text dates, `""` = not yet (same present/absent convention as `capturedAt` elsewhere). Roughly map to Process.md's "Purchase and pickup scheduling" and "Pickup verification" checkpoints.
- `pickupDate` — free text (scheduled or actual pickup time), not strictly a date.
- `followUpNeeded` / `note` — maps to Process.md's "Further logistics" checkpoint (a refund, reorder, or fulfillment issue).

**Is there a Samsung Food weekly-collection phase?** Yes — Process.md's "Build a weekly collection" section (gap identified and filled 2026-12-01). It's a Cart Build sub-step, not a separate dashboard phase: when a week's dinners have no source URL (composed from pantry, exactly like a Pantry-Check-driven Recipe Picker run), create a `Week NN` Samsung Food collection, save each sourceless dinner into it as a household recipe, add any real-URL recipes via `Add to → Collection`, and verify all nights are present before moving to `Build a cart from a menu`. This app doesn't track the Samsung Food collection step itself structurally — it's a live, interactive browser task, not a durable fact — but the Kroger list/cart that comes out of Cart Build does get a glance-able checkpoint now; see below.

## Cart Build format (added 2026-12-03)

A small checkpoint card for Cart Build + Prep Plan, same reasoning as `orderPickup` — Chris's call, after using the app live: there was nothing structured here at all, just a static message. Kroger's own "list" feature (build a list, push it into the cart or save it for later — something this family expects to use more heavily going forward, possibly across other stores too) is the real mechanism; this just tracks whether it happened for the week.

```json
{"cartBuild":{"listBuilt":true,"cartPopulated":false,"note":""}}
```

- `listBuilt` — a Kroger list exists for this week (built from the approved recipes' ingredients, per Process.md's Cart Build steps).
- `cartPopulated` — that list (or the ingredients it names) is actually in the Kroger cart, ready for checkout.
- `note` — free text, shown under the checkpoints when non-empty.

Still just a summary — the cart's actual line items stay in the OneDrive weekly folder / Process.md's "Alpha purchasing checkpoints" ledger, not duplicated here.

## Meal Visualizers format (added 2026-12-03)

Meal Visualizers (phase index 4) builds printed weekly organizers once the 3 Recipe Picker tracks are approved (vault spec §3.x) — this app never generates them, it only shows a link once an LLM session that built one pushes it. `renderMealVisualizersCard()` checks `STATE.tracks.*.status` itself; while any track isn't `"approved"` yet, the card just lists which ones are still waiting instead of showing the (necessarily empty) PDF links.

```json
{"mealVisualizers":{"dinner":{"generatedUrl":"https://1drv.ms/...","generatedAt":"2026-12-07"}}}
```

Each of `dinner`/`lunch`/`personal` is independent — push just the one track whose PDF you just built; the other two keep whatever they already had. `generatedUrl` should be something Chris can actually open on his phone (a OneDrive/vault share link, not a local file path) so he can tap straight through to print it.

## Day Planner & ingredient status (added 2026-12-22)

A second view, toggled by the "Day Planner" button top-right (independent of the phase stepper — reachable at any `phaseIndex`, with the week switcher `‹ Week 49 ›` still active so Chris can plan a different week without leaving the view). Shows Family Meals, Kids' Lunch, and Personal Plan as a 3-column, 7-day grid (Family Meals and Personal each split into stacked sub-slots — breakfast/lunch/dinner and breakfast/lunch respectively — planned independently) with a segmented control to drill into just one track for more room. Each day-slot cell can hold more than one card (v11, 2026-12-22 — see below). Each track's **pool** — researched candidates not yet placed on a day — lives in a `.pool-drawer` that's `position:fixed` to the bottom of the viewport (changed 2026-12-22, Chris's feedback: a pool in normal flow below all 7 day rows meant scrolling the whole calendar's height to reach a card, then back up to its target day). The drawer is collapsible via its header and stays on screen regardless of where the day grid is scrolled to, so placing a card never needs more than one tap on the pool and one tap on a day.

**This is a review/organize action, not content generation** (same rule as everywhere else in this app — AGENTS.md invariant 1): it only moves already-researched dishes around a calendar, it never invents one.

- **Data shape**: each track gets `candidates` and `assignments`, both keyed by that track's slots (`SLOT_KEYS` in `index.html`: `{main}` for Kids' Lunch, `{breakfast,lunch,dinner}` for Family Meals, `{breakfast,lunch}` for Personal — Family Meals' slots changed from a single `{main}` in v10 to these three in v11, see the v11 note below).
  ```json
  "tracks": { "dinner": {
    "candidates": { "dinner": [
      {"id":"cand-1","text":"Taco night","meta":"~500 cal","recipeUrl":"https://example.com/taco-night","steps":["Brown the ground beef with taco seasoning.","Warm the shells.","Build tacos with beef, lettuce, cheese."],"ingredients":[
        {"name":"ground beef","status":"on_hand"},
        {"name":"taco shells","status":"need_to_buy"},
        {"name":"lettuce","status":"on_list"}
      ]}
    ]},
    "assignments": { "dinner": {"Mon":[],"Tue":["cand-1"],"Wed":[],"Thu":[],"Fri":[],"Sat":[],"Sun":[]} }
  }}
  ```
  A candidate id not referenced anywhere in `assignments` is "in the pool" (unplaced) — that's the only rule, there's no separate flag. `id` can be anything stable; the app assigns one via `uid()` if a push omits it, but a pipeline session that might re-push the same candidate (e.g. resolving a change request) should set its own stable id so the edit lands on the same card instead of creating a duplicate.
- **This supersedes `rows` as the thing to push going forward** — `rows` (the old flat `{heading,text,meta}` list) still renders exactly as before for any track with no `candidates`, so nothing already pushed breaks, but a *new* Recipe Picker run should push `candidates` (all unplaced — leave `assignments` empty) and let Chris do the day-placement himself in the app, rather than the pipeline guessing a Mon–Sun order.
- **v11 (2026-12-22, Chris's request): `assignments[slot][day]` is an array, not a single candidate id** — a day can hold more than one card (e.g. several of Chris's personal lunches on one day). Pushing to it works the same as before: leave `assignments` empty (`[]` per day) and let Chris place things in the app. A track pushed before v11 with a single string per day, or Family Meals' old `main` slot, both read correctly via a fallback in `normalizeTrack()` — see the v11 SCHEMA_VERSION comment in `index.html`.
- **v14 (2026-12-22, Chris's request — "I'd prefer a drag-and-drop method that also allows for the card to be selected"): interaction is custom Pointer Events drag-and-drop, not native HTML5 `draggable`/`dragstart`/`drop`.** HTML5 DnD still doesn't work reliably on touch (this app is phone-first, see above), but the Pointer Events API (`pointerdown`/`pointermove`/`pointerup`) has solid modern touch support, so that's what's used directly. A small movement threshold (`DRAG_THRESHOLD`, `index.html`) disambiguates a plain tap from a drag: `pointerdown` just records the start position; if the pointer moves past the threshold before release it's a drag (the card itself goes `position:fixed` and follows the pointer, highlighting the `.day-slot` underneath via `elementFromPoint()`); if it never crosses the threshold it's a tap, which now *only* opens/closes the read-only detail card — it no longer arms a "tap a day to place it" mode. Dropping on a matching day-slot moves the card there; dropping anywhere else, if the card came from a day, sends it back to the pool (same as the "×" button); a pool-origin card dropped on nothing valid is a no-op. The small "×" on a placed card still sends it straight back to the pool without touching anything else. (v11's "placing always adds, removing is always the explicit ×" rule — a day can hold more than one card — carries over unchanged; this replaces the two-tap pick-up/place sequence that model used, which Chris found counterintuitive, not the underlying placement rules themselves.)
- **Ingredient status is set upstream, never derived by this app.** `ingredients[].status` is one of `""`/`"on_hand"`/`"confirmed_purchase"`/`"need_to_buy"`/`"on_list"` (`confirmed_purchase` added 2026-12-22, same day as the Ingredients view below — Chris's call: bought but not yet put away is its own state, distinct from already on_hand), rendered as color-coded chips. The Recipe Picker procedure (vault's meal-plan-pipeline AGENTS.md) already cross-checks every verified ingredient against the pantry file and marks it on-hand vs. need-to-buy while researching — this just carries that existing judgment into the app instead of letting it evaporate into chat. Deliberately **not** computed here by string-matching an ingredient name against `pantry.items`/`wantList.items` — a naive match would be fragile ("chicken thighs" vs. pantry's "Chicken, boneless thighs, 1.5 lb") and would silently redo work already done correctly upstream.
- **v15 (2026-12-23, Chris's request: "ingredient list needs to specify quantity"): `ingredients[].qty`** (free-text string, e.g. `"2 tbsp"`, defaults `""`) — the recipe's own required amount, set upstream the same way as `status`/`note`, never derived here. Shown next to the ingredient name on the recipe's own chip (`renderIngredientChips`). Purely additive — an ingredient with no `qty` yet just shows none.
- **v12 (2026-12-22, Chris's request): tapping a card now shows a detail card, and a card's edge shows ingredient readiness at a glance.** Tapping a pool or placed card (same tap that picks it up) replaces the old one-line "Holding X" banner with `renderPickedDetailCard()` — the dish's text/meta, a "View recipe →" link when `candidates[].recipeUrl` is set (a plain pantry item like "oatmeal and peanut butter" just never sets it, so no link shows — never guessed), and its ingredient chips. Every card (pool, placed, and the detail card itself) also gets a left-border/background accent from `aggregateIngredientStatus()` — worst-status-wins over that candidate's `ingredients`: red "missing" if anything's `need_to_buy`, blue "pending" if anything's `on_list` (nothing missing outright), green "ready" only when every ingredient is `on_hand`/`confirmed_purchase`, else neutral "unknown" (no data, or a mix that includes an unset status — never guessed into "ready"). `recipeUrl` (string, optional, defaults `""`) is purely additive — a candidate pushed before v12 just renders with no link.
- **v13 (2026-12-22, Chris's request): the detail card can also show a simplified step-by-step.** `candidates[].steps` (array of strings, optional, defaults `[]`) renders as a numbered list below the ingredient chips, on both the Day Planner detail card and the Ingredients view's recipe cards. This is deliberately **not** the full recipe — a short, glance-level summary (5-10 steps) for deciding at the calendar, same spirit as `meta`. The complete verbatim method with exact quantities stays where it already lived: the per-recipe OneDrive Markdown file (meal-plan-pipeline spec §6.5, built for Samsung Food) and `recipeUrl`'s own page. Purely additive — a candidate with no `steps` just shows no list.
- **v14 (2026-12-22, Chris's request — "let's move forward with individual recipe approvals, and let's not prevent a mass approval either"): approval moved from the whole track down to each candidate.** `candidates[].status` (`proposed`/`approved`/`needs`, same values/meaning as a track's own `status`, defaults `proposed`) is set via a status pill + Approve/Needs-changes buttons on each candidate card in the Recipe Picker (`renderCandidatesBlock()`), not just the track-level buttons. The track-level Approve/Needs-changes buttons still cascade the same status onto every candidate in that track in the same write (`setTrackStatus()`) — Chris was explicit the new per-candidate control shouldn't cost the existing one-click mass-approve/flag. The Ingredients view's gate (`approvedCandidatesByTrack()`, below) now reads each candidate's own status instead of its track's. Each candidate card also shows a plain data readout — "Recipe link"/"No recipe link" · ingredient count · step count — so Chris can see whether a candidate actually has the data it needs before approving it, without the app guessing at what "complete" means (many legitimate candidates, like a plain sandwich, intentionally have none of the three).
  - **Migration note for data saved before v14:** a candidate with no `status` of its own defaults to `proposed` — correct for a never-approved track, wrong for one that *was* already approved under the old all-or-nothing model (every one of its candidates would otherwise vanish from the Ingredients view the moment this version loads them). `normalizeTrack()` promotes a candidate with no raw status to match its already-approved track's status; once a status is set explicitly, that's respected instead. This alone wasn't enough to fix Week 52's real data — an unrelated save under this same version, made before the safeguard existed, had already turned the "no status yet" default into an explicit stored `"proposed"` for every candidate in the active week, destroying the signal the safeguard looks for — so a one-time correction was also run directly against the live Firebase data. Full incident in the meal-plan-pipeline spec's Captured log, 2026-12-22.
- **The detail card (and the Ingredients view's recipe cards) always show something for every section, never a silent gap** (Chris's request, 2026-12-22 — he'd found the Christmas-dinner card's missing recipe link looked like a bug rather than missing data). A missing `recipeUrl` shows "No recipe link yet.", empty `steps` shows "No step-by-step yet.", and empty `ingredients` already showed "No ingredient data yet." — none of the three is ever just omitted. A `_picked` candidate id that can no longer be found (stale/removed) also still renders a banner saying so, with a Cancel button, rather than failing to open.
- **"+ Add recipe" (added 2026-12-23, Chris's request: "the ability to add a recipe on the fly... recipe import via URL, or by quick ingredient list intake")**: one button per track, in `renderTrackCard()`, opens an inline form (never a modal — this app avoids popups entirely) for name, optional note, optional recipe URL, and ingredient/step rows added either by hand or by pasting the raw text copied off a recipe site and tapping "Parse pasted text". No schema change — `normalizeCandidate()` already supported everything this needs; this is just a new way to *create* one. Saves at `status: "proposed"`, the same approval gate as any pipeline-pushed candidate — **Chris was explicit he's fine reviewing every newly-ingested recipe this way, not having it auto-trusted.**
  - **The paste parser (`parseRecipePaste()`) is a local, deterministic heuristic — no LLM call, no external fetch.** It looks for an "Ingredients" line and an "Instructions" line and treats what's between/after them accordingly; within the ingredients span it strips common bullet markers (`▢ ☐ □ • - *`, checked against at least half the lines so a no-bullet format still works), drops all-caps sub-headers with no digits (e.g. "SEASONING:"), and splits a leading number off each line as `qty` when the next word is a recognized unit (tsp/tbsp/cup/oz/lb/g/clove/can/pinch/etc.), else keeps the whole remainder as the name. Tested against a real messy paste (checkbox bullets, a "SEASONING:" sub-header, and two lines of leaked page UI — "Cook Mode", "Prevent screen from sleeping" — that a real copy-paste off a recipe site picked up): all 8 real ingredients and all 8 steps came through correctly, the UI chrome and sub-header were correctly excluded. Two genuinely ambiguous lines ("salt and pepper" sharing one quantity; a footnote reference folded into a name) were left as-is rather than guessed apart — every row stays editable before Save specifically because this parse is a shortcut, not a guaranteed-correct final answer. See the meal-plan-pipeline spec's Captured log, 2026-12-23, for the full test.
  - **Why the fetch/parse isn't done for a pasted URL itself**: a browser-side `fetch()` of an arbitrary recipe site from this static app would be blocked by CORS (no server, no proxy), and calling an LLM from client-side code would mean either a backend this app doesn't have or an API key shipped in client JS — either way a new external/paid dependency AGENTS.md rule 12 already rules out without Chris's go-ahead. A URL can still be handed to a chat session instead, which reads it with full judgment (tested live against a real recipe page — see the pipeline spec) and either fills this same form on Chris's behalf or hands him a cleaner paste.
  - Every input is read from the live DOM at save/parse time, never kept in a reactively-rerendered value (same pattern as every other free-text field in this app) — except the row lists themselves (`ingredients`/`steps`), which change length dynamically, so every handler that adds/removes a row or changes the slot first re-reads every current field from the DOM (`syncAddRecipeFromDom()`) before mutating and re-rendering, so nothing already typed is lost.
- **"Remove" (added 2026-12-23, same request as "+ Add recipe" — there was no way to take a candidate back out)**: a plain-text button next to Approve/Needs changes on every candidate card (`removeCandidate()`), for any candidate — pipeline-pushed or added via "+ Add recipe" alike. Uses the same native `confirm()` already used by `resetWeek()`, no new confirmation pattern. On confirm it drops the candidate from `candidates[slot]` and also scrubs its id out of every day in `assignments[slot]` (a removed candidate could otherwise leave an orphaned id placed on a day, with nothing left for the Day Planner to render there). No schema change.

### Ingredient status view (added 2026-12-22, pulled out of Recipe Picker)

A third view, toggled by the "Ingredients" button next to "Day Planner" — same independent-of-phaseIndex pattern, reachable any time. Chips used to render inline on Recipe Picker's candidate cards; Chris's call (same session as the pool-drawer redesign) was that ingredient status isn't something you check once while approving a recipe, it's a reference you come back to while building the cart or cooking mid-week, so it moved to its own view and Recipe Picker went back to being purely approve/reject.

- **Scoped to candidates with their own `status === "approved"`** (changed v14, 2026-12-22 — was scoped to `status === "approved"` *tracks*, back when approval only existed at the track level; see the v14 note above) — a candidate still "Proposed" or "Needs changes" isn't locked in, so its ingredients aren't worth planning a shop around yet. Mass-approving a whole track still approves every candidate in it in one step, so in the common case this still means "every approved track's ingredients show up here."
- **Two sub-views**, a segmented control at the top: "Recipe by recipe" (every approved candidate, grouped by track, with its own chips — or "No ingredient data yet" if `ingredients` is empty) and "Combined list" (every approved candidate's ingredients grouped under On hand / Confirmed purchase / Need to buy / On grocery list / Status unknown — Chris's "click a button and see the overall list of ingredients"). Two recipes listing the same ingredient under *different* statuses show up in both groups rather than the app guessing which is current; it never resolves that conflict on its own.
- `approvedCandidatesByTrack()` in `index.html` is the one shared helper both sub-views build on.
- **Combined list layout (changed 2026-12-22, Chris's explicit call): side-by-side columns, one per status, each independently alphabetized — not a single shared-alphabet list.** He confirmed this over the alternative of one shared alphabetical name list with status as marker columns, knowing it means the layout alone won't line up a near-duplicate name (e.g. "butter" vs. "unsalted butter") that happens to land in two different status columns — each column keeps its own alphabetical order, so there's no guarantee they land on the same row.
  - **No horizontal scrolling (changed 2026-12-23, Chris's explicit call)** — the first version made the columns a fixed width and let the row scroll sideways, which still required scrolling to reach a column (and, when a chip was clicked, to see the detail panel that opened inside it). `.ingredients-columns` is now `display:grid; grid-template-columns:repeat(auto-fit, minmax(0,1fr))` — every status group gets an equal-width column that shrinks to fit the viewport, however many columns there are (4 or 5), with no `overflow-x` at all. `min-width:0` on each column and `overflow-wrap:break-word` on each chip let a long ingredient name wrap onto multiple lines instead of forcing its column wider than its share. The source-detail panel's recipe/day rows switched from side-by-side to stacked, since a narrow shrunk column doesn't have room for both on one line. Verified at both desktop and a 375px mobile viewport — every column, and a clicked chip's detail panel, is fully on screen with no scrolling needed in either direction.
- **Clicking an ingredient (any sub-view) shows its source** (added 2026-12-22, same session): `renderIngredientsCombined()` groups ingredients by `(status, name)` rather than silently keeping only the first occurrence, so every recipe that uses a given name under that status is preserved. Clicking a chip (`toggleIngredientDetail()`, new `_pickedIngredient` global, same toggle-and-rerender idiom as the Day Planner's `_picked`) opens a panel listing every source recipe and the day(s) it's placed on (via that track's own `assignments`, same lookup the Day Planner uses) or "Unplaced." A name used by more than one recipe under the same status also gets a plain "×N" count next to it. The alphabetical sort (within each column/bucket) is case/locale-aware (`localeCompare` with `sensitivity:'base'`), not a plain ASCII `.sort()` — a future capitalized ingredient name can't jump ahead of every lowercase one.
- **Combined list shows a total quantity per ingredient (v15, Chris's request: "combined list should note total quantities")**, next to the `×N` count on its chip, via `sumQuantities()`: every source recipe's `qty` for that (status, name) pair is summed when they share a unit (`"1 tbsp"` + `"1 tbsp"` + `"2 tbsp"` → `"4 tbsp"`; singular/plural spellings like `"cup"`/`"cups"` are grouped together for this, using whichever literal spelling appears most often for display — never an invented plural). A quantity this can't parse as a number (blank, `"to taste"`) or that's in a different unit than the rest is never dropped or force-converted into the total — it's listed alongside it instead (e.g. `"2 cups + 1 tbsp"`, or `"4 tbsp + to taste"`), since converting units (tbsp→cup) would mean the app silently guessing an equivalence Chris hasn't confirmed. The source-detail panel (above) also shows each recipe's own `qty` next to its name/day, so the total's components are always inspectable.

## Pantry Check format for Codex

Ask Codex to produce (or produce yourself from what Codex told you) JSON shaped like the `pantry` object above:

```json
{
  "pantry": {
    "capturedAt": "2026-12-07",
    "items": [
      {"category": "Grains, Pasta & Rice", "location": "Pantry", "item": "Rice, white", "amount": "2 lb bag, ~3/4 full", "notes": ""},
      {"category": "Meat & Poultry", "location": "Fridge", "item": "Chicken thighs", "amount": "1.5 lb", "notes": "use by Dec 3"},
      {"category": "Meat & Poultry", "location": "Freezer", "item": "Ground turkey", "amount": "2 lb", "notes": ""}
    ],
    "candidates": [
      "Chicken and rice bowls — uses: rice, chicken thighs",
      "Turkey chili — uses: ground turkey"
    ]
  }
}
```

- `category` is the app's display grouping (added 2026-12-13, since 90+ items in one `location` bucket was unreadable) — pick exactly one of the following for every item, don't invent new ones:
  `Produce` / `Meat & Poultry` / `Seafood` / `Dairy & Eggs` / `Bread` / `Bakery / Baked Goods` / `Spices & Seasonings` / `Condiments & Sauces` / `Canned & Jarred Goods` / `Grains, Pasta & Rice` / `Snacks` / `Beverages` / `Baking & Cooking Staples` / `Frozen` / `Leftovers / Prepared Food` / `Other`.
- `location` is one of `Pantry` / `Fridge` / `Freezer` — still captured, but shown as a per-item detail now, not a group header (the app groups by `category` instead).
- `amount` is free text, not a strict number — don't force fake precision on an eyeballed kitchen count.
- `notes` and `candidates` can be empty arrays/strings; nothing here is required beyond `items` and/or `candidates` having something in them (an all-empty `pantry` object is treated as "no data yet" and shows the empty-state message instead of a blank card).
- This exact JSON — the whole `{"pantry": {...}}` object — is what pastes directly into the app's "Load this week" box. **Field names are exactly `category`/`location`/`item`/`amount`/`notes` — not `name`, not `status`, no extra top-level keys.** If you'd rather keep a copy in the vault too, save it as `week XX - pantry-check.json` in the OneDrive `Health Seeking/Meal Plan Pipeline/<year>/Week XX/` folder (the same folder every other weekly file for that week lives in — never a vault folder, and never flat under `<year>/`) — see "Where things live" below for how that file actually reaches the app.

## Data model reference

```
STATE = {
  week:     { label, dateRange, phaseIndex },   // phaseIndex 0-6, see PHASE_NAMES in index.html
  pantry:   { capturedAt, items:[{category,location,item,amount,notes}], candidates:[string] },   // category groups the display; see "Pantry Check format for Codex"
  wantList: { capturedAt, items:[{item,category,notes}] },
  adIntake: { capturedAt, items:[{item,category,notes}],
              sources:[{id,kind,url,storagePath,originalName,size,note,addedAt}] },   // items = curated ad; sources = raw upload/link — see "Ad Intake format"
  tracks:   {
    dinner:   { label /* "Family Meals" */, status, summary, detail, rows:[{heading,text,meta}],
                candidates:{breakfast:[...], lunch:[...], dinner:[{id,text,meta,status /* proposed|approved|needs, v14 */,recipeUrl,steps:[string,...],ingredients:[{name,status,note,qty /* v15 */}]}]},
                assignments:{breakfast:{Mon..Sun:[candidateId,...]}, lunch:{...}, dinner:{...}},
                changeRequests:[{text,requestedAt,resolved,resolvedAt}], include, weeksAhead },
    lunch:    { ...same shape, slot key "main", assignments{Mon..Sun:[candidateId,...]}... },
    personal: { ...same shape, candidates/assignments keyed "breakfast"/"lunch"... }
  },   // candidates/assignments are the Day Planner's pool + 7-day grid, added v10; dinner's 3 slots + assignments-as-array added v11 — see "Day Planner & ingredient status" below
  cartBuild: { listBuilt, cartPopulated, note },   // see "Cart Build format"
  mealVisualizers: { dinner:{generatedUrl,generatedAt}, lunch:{...}, personal:{...} },   // see "Meal Visualizers format"
  orderPickup: { orderPlacedAt, pickupDate, pickupVerifiedAt, followUpNeeded, note },   // see "Order & Pickup format"
  history: [ { weekLabel, dateRange, archivedAt, tracks: { dinner:{status,weeksAhead}, lunch:{...}, personal:{...} } } ],
  weeks:    { "<weekId>": { week, pantry, wantList, adIntake, tracks, cartBuild, mealVisualizers, orderPickup } },   // every week ever filed — see "Multi-week navigation"
  currentWeekId: "<weekId>"                                       // which one the fields above mirror
}
```

`phaseIndex` maps to `PHASE_NAMES` in `index.html`: `0` Pantry Check, `1` Ad Intake, `2` Item Picker, `3` Recipe Picker, `4` Meal Visualizers, `5` Cart Build + Prep Plan, `6` Order & Pickup / Follow-Up — same phase names the vault spec uses as of its 2026-11-30 terminology cleanup (see that doc's §0). Meal Visualizers was inserted at index 4 on 2026-12-03, which renumbered what used to be `4`/`5` to `5`/`6` — see SCHEMA_VERSION v7's comment in `index.html` if you're holding onto an old `phaseIndex` value from before that date.

**Recipe Picker's include/weeksAhead controls** set scope for the *next* pipeline run, not this week — they don't do anything live in the app itself. "Include next run" says whether this track should get a fresh plan at all next time (uncheck it to just carry the current plan forward). "Weeks ahead" says how many weeks that track's next plan should cover in one go (e.g. set Personal Plan to 2 to batch-plan two weeks at once). Both get archived into `history` per track and are meant to be read by whoever starts the next run.

**Recipe Picker's `changeRequests` is append-only, not a single overwritable note** (changed 2026-12-03, Chris's call: a note field kept getting silently clobbered by the next paste before he could tell if an LLM session had actually acted on it). Tapping "Needs changes" shows a small textarea + "Add change request" button — each submission unshifts a new `{text, requestedAt, resolved:false, resolvedAt:""}` entry rather than overwriting anything. The list stays visible (even after the track is re-approved) with each entry's resolved state togglable by tapping the row. **The protocol for an LLM session:** when you edit a track's `summary`/`detail`/`rows` to address a specific change request, set that same entry's `resolved:true` and `resolvedAt` (today's date) in the same `PATCH` — don't leave Chris to guess whether you saw it.

**The main page's body is phase-specific (added 2026-12-02), not a fixed list of cards:** `renderPhaseBody()` shows the pantry card for Pantry Check, the want-list card (or a one-line status if there's no want list) for Ad Intake, a one-line status card for Item Picker, the three track cards for Recipe Picker, a generated-PDF-link card for Meal Visualizers (blocked with a plain list of which tracks still need approving, if any don't), a checkpoint card for Cart Build + Prep Plan, and a checkpoint card for Order & Pickup / Follow-Up. A small muted line under the phase name (`computeReadiness()`) says what isn't ready yet (e.g. "2 of 3 tracks approved") without ever disabling anything. An `Advance → <next phase>` button is always clickable — advancing is never gated on approval state, per Chris's call (2026-12-02): plan ahead, don't force a sequence.

The gear-icon panel has two reset buttons, both of which snapshot each track's `status`/`weeksAhead` into `history` (not the day-by-day `rows` — those live permanently in the vault's Weekly menu log and the OneDrive folder, which this app treats as the real archive) and clear the three track cards back to empty:

- **"Clear tracks, keep inputs"** — resets `week`/`tracks` but leaves `STATE.pantry`, `STATE.wantList`, and `week.phaseIndex` untouched. For iterating on Ad Intake/Recipe Picker attempts against the same pantry/want-list inputs without re-pasting them each time.
- **"Clear everything"** — also wipes `pantry` and `wantList`, and resets `phaseIndex` to `0` (Pantry Check). For an actual new week.

## Running and validating locally

No build step — open `index.html` directly in a browser, or serve the folder with any static file server. To check a change didn't break anything: load the page, confirm the sync badge reaches "synced" (or "offline" with no console errors if there's no network), expand/collapse a track, approve/flag a track, paste a small test JSON into the import panel, test all three want-list formats (JSON/CSV/free text — especially an item name containing a comma, to confirm CSV mode doesn't mis-split it), confirm "Clear tracks, keep inputs" moves the current week into "Past weeks" while leaving the Pantry Check and Want List cards alone, and confirm "Clear everything" also clears those.

**Testing a change to the multi-week table:** do this against a *disconnected* copy first (comment out the two Firebase `<script>` tags in a scratch copy, so nothing can write to the live shared project while you're poking at it), not the real file against live data. Paste a second week's JSON with a different `dateRange`, confirm the arrows enable, confirm the *original* week's full track data (not just its `history` summary) is still intact after paging back to it — `STATE.weeks['<id>'].tracks.dinner.rows.length` in the console is the fastest check — then confirm pasting an update for the *same* week (same `dateRange`) does not blank its tracks. Only once that's all verified should the real `index.html` (already carrying the change) be reloaded against live Firebase, read-only (don't click anything that mutates) as a final sanity check before pushing.

## Hosting

**History:** from this app's creation through 2026-12-06, this app was hosted exclusively on GitHub Pages at `https://servicemac74.github.io/meal-plan-dashboard/`, and every doc in this repo documented that as the only hosting path (no `firebase.json`/`.firebaserc` existed here at all before this). On 2026-12-06, as part of a fleet-wide move off GitHub Pages (Chris's call - one unified hosting system, and getting away from needing public repos just to run Pages), this app was also deployed to Firebase Hosting at `https://meal-plan-dashboard-app.web.app`. Chris then asked to keep GitHub Pages live rather than fully cut over, so as of this writing both URLs serve the app in parallel.

The README/AGENTS.md pair that documented the GitHub-Pages-only era is preserved unchanged, in this same folder, at `README.archived-pre-firebase-hosting-2026-12-06.md` / `AGENTS.archived-pre-firebase-hosting-2026-12-06.md`, for reference only. **This file and `AGENTS.md` are the current, official instructions** - don't follow the archived copies for anything hosting-related; they describe a phase that has ended.

**Current state, going forward:**
- **Firebase Hosting (`https://meal-plan-dashboard-app.web.app`) is the official live platform.** Every code change should be deployed here: `firebase deploy --only hosting --project meal-plan-dashboard-app` from this checkout. Treat this as a required step after any `index.html` change, not optional.
- **GitHub Pages (`https://servicemac74.github.io/meal-plan-dashboard/`) stays live**, at Chris's explicit instruction, kept available during the migration period. It continues to auto-redeploy from `git push origin master` (Settings → Pages → Deploy from branch → `master` / root) as a side effect of normal version control - no separate action needed to keep it alive, but it is no longer the platform these instructions are written around.
- See `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for the dual-hosting process shared across the fleet, including the full registry of every app's URLs.

## PWA install — icon, manifest, title (2026-12-18, Chris's request)

Previously this app had no `manifest.json`, no icon links, and no `apple-mobile-web-app-title` at all. Added as part of a fleet-wide pass adding proper installable-PWA branding to every family app that didn't already have it (missionbudget01 already had this and only needed a title/caching fix; this app, academic-ingest-app, missiongotc-redhelm, and the McMCD tracker dashboard all got it fresh):

- **New icon** (`icons/icon-192.png`, `icons/icon-512.png`): the original uploaded artwork (a red background, a yellow fork/plate/knife icon, and the word "Meals" in white/black-outline bubble text) edited to read **"McMeals"** instead, then padded to a ~70%-content safe zone (uniformly centered on the 1024×1024 canvas) so Android's maskable-icon cropping doesn't clip it. The text edit is a Comic Sans Bold approximation of the original art's bubble font (same approach used for missionbudget01's "McBudget" icon) — close enough to sign off on, not a true regeneration from the original image tool.
- **`manifest.json`** (new file): `name` "McMeals - Meal Plan Dashboard", `short_name` "McMeals", `theme_color`/`background_color` `#1F2421` (this app's own `--ink` CSS variable).
- **`index.html`** `<head>`: `<title>` → "McMeals - Meal Plan Dashboard", plus `apple-mobile-web-app-title` ("McMeals"), `apple-touch-icon`, `theme-color`, and Open Graph tags — `og:url`/`og:image` deliberately point at the official Firebase Hosting URL (`meal-plan-dashboard-app.web.app`), not the GitHub Pages mirror, per the dual-hosting rule above.
- **`firebase.json`**: added the same `Cache-Control: no-cache, max-age=0, must-revalidate` header on `/` and `/index.html` that missionbudget01 needed, applied here proactively.

Not yet confirmed on a real iPhone — verified locally (manifest valid, both icon sizes load, all tags read correctly) and live via `curl` after deploy, not via an actual "Add to Home Screen" test on-device.

## Where things live

- **This repo** — the dashboard's own code. Nothing else belongs here.
- **The pipeline's actual rules, open questions, and phase/track definitions** — the vault, `APP TEMPLATES/Samsung and Kroger purchasing process/meal-plan-pipeline/Meal plan pipeline spec and status.md`. If this app's phase names or track set ever needs to change, that doc changes first; this app follows it, not the other way around.
- **Weekly run detail (full meal lists, grocery lists, prep plans, and now Pantry Check's raw inventory)** — OneDrive, `Health Seeking/Meal Plan Pipeline/<year>/Week XX/week XX - *`. This app's `history` only remembers review *outcomes* (approved/needs-changes, weeks-ahead), not the meals or pantry detail themselves. A `week XX - pantry-check.json` saved there doesn't reach this app by itself — paste its contents into the app directly, or have a session with internet access `PATCH` it in (see "Feeding a new week in").
- **The cross-app location convention** (why this repo lives under `Documents\GitHub\`, how it relates to the other family apps) — the vault's `APP TEMPLATES - index.md`, "Where app code and outputs live."
- **The reusable build pattern this app is built on** — the vault's `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md`. Don't copy that file into this repo (see its own §A.5) — read it in place.
