# meal-plan-dashboard

A phone-friendly review dashboard for the McDonald family's Meal Plan Pipeline — Pantry Check → Ad Intake → Item Picker → Recipe Picker → Cart Build + Prep Plan → Order & Pickup / Follow-Up. Live at **https://servicemac74.github.io/meal-plan-dashboard/**.

**This app does not generate meal plans.** The pipeline itself is a prompt-driven process (Codex or Claude sessions with vault/pantry access) documented in the Obsidian vault at `APP TEMPLATES/Samsung and Kroger purchasing process/meal-plan-pipeline/Meal plan pipeline spec and status.md`. This app is purely the review layer on top of that: it shows which phase a run is in, lets Chris approve or flag each of the three Recipe Picker tracks (Family Dinner, Kids' Lunch, Personal Plan), leave notes, and set next-run scope (include / weeks ahead) — all from a phone, instead of reading a long chat transcript.

If you are an AI coding assistant picking this repo up with no memory of prior sessions, this file plus [`AGENTS.md`](AGENTS.md) are meant to be everything you need to edit the code safely. The vault spec above is where the actual pipeline rules/open questions live — read it before changing anything about what data this app expects, since the track/phase model here is meant to mirror that spec exactly.

## Architecture

- **One file, no build step.** `index.html` is the entire app: HTML + CSS + vanilla JS inline.
- **State lives in one JS object, `STATE`** — see the `DATA MODEL` comment at the top of the `<script>` block in `index.html` for the authoritative shape. Three parts: `week` (label, date range, which of the 6 phases it's in), `tracks` (one entry each for `dinner`/`lunch`/`personal` — status, summary, detail, a day-by-day `rows` list, review note, include-next-run flag, weeks-ahead), and `history` (a capped log of past weeks' review outcomes, not full meal detail — that stays in the vault's Weekly menu log and the OneDrive `Health Seeking/Meal Plan Pipeline/` folder, which remain the systems of record).
- **Persistence is two-layer:** `localStorage` (works offline) and **Firebase Realtime Database** — the shared `mcdonald-dashboard-01` project (same one the MCD/Redhelm dashboards use), at path `sessions/meal-plan`. Reusing the shared project needed no Firebase console setup — its rules already open all of `sessions/` to read/write (the family-web-app pattern's default choice; see the vault's `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` §D). Firebase is optional at the code level — the app still works from `localStorage` alone if the SDK fails to load or the network is down.
- **Schema versioning guards against data loss**, same mechanism as the other apps on this pattern: every write tags the payload with `SCHEMA_VERSION`. A client that sees a saved version higher than it understands blocks all editing with a full-screen reload prompt instead of silently clobbering newer data.
- **Hosting is GitHub Pages.** No `firebase.json`/`.firebaserc` in this repo — nothing here deploys Firebase config; it only talks to the already-configured shared project's Realtime Database over the client SDK.

## Feeding a new week in

Three ways, same shape of data in all three:

1. **Paste JSON in the app.** Tap the gear icon (top right) → paste into the textarea → "Load this week." Only the tracks present in the pasted JSON are replaced; anything left out keeps whatever's already on screen.
2. **Copy-then-hand-edit.** "Copy current as JSON" in the same panel gives a starting shape to edit by hand or regenerate from a pipeline run's output.
3. **Direct REST push from a pipeline session** (Codex, Claude Code, or any assistant with the week's finished data) — no browser needed. The Realtime Database's rules are open, so a plain HTTP `PATCH` works:

   ```
   PATCH https://mcdonald-dashboard-01-default-rtdb.firebaseio.com/sessions/meal-plan.json
   Content-Type: application/json

   {
     "version": 1,
     "savedAt": "2026-12-07T18:00:00.000Z",
     "week": { "label": "Week 50", "dateRange": "Dec 7–13, 2026", "phaseIndex": 3 },
     "tracks": {
       "dinner": { "summary": "...", "detail": "...", "rows": [ {"heading":"Mon","text":"...","meta":"~500 cal"} ] }
     }
   }
   ```

   Use `PATCH`, not `PUT` — `PATCH` only touches the top-level keys you send (`week`, `tracks`), leaving `history` and any track you don't mention untouched. A raw REST push bypasses the in-app paste path's reset-on-import logic (`normalizeTrack()`'s status/note/include/weeksAhead reset only runs when JSON is pasted through the app's own Settings panel). So when pushing directly, set `"status": "proposed", "note": "", "include": true, "weeksAhead": 1` explicitly on every track object you send — otherwise a new run can silently inherit the previous week's "Approved" status.

   `savedAt` must be newer (ISO 8601, lexically greater) than whatever's already stored, or connected clients won't pick up the change until they reload.

## Data model reference

```
STATE = {
  week:    { label, dateRange, phaseIndex },   // phaseIndex 0-5, see PHASE_NAMES in index.html
  tracks:  {
    dinner:   { label, status, summary, detail, rows:[{heading,text,meta}], note, include, weeksAhead },
    lunch:    { ...same shape... },
    personal: { ...same shape... }
  },
  history: [ { weekLabel, dateRange, archivedAt, tracks: { dinner:{status,weeksAhead}, lunch:{...}, personal:{...} } } ]
}
```

`phaseIndex` maps to `PHASE_NAMES` in `index.html`: `0` Pantry Check, `1` Ad Intake, `2` Item Picker, `3` Recipe Picker, `4` Cart Build + Prep Plan, `5` Order & Pickup / Follow-Up — same phase names the vault spec uses as of its 2026-11-30 terminology cleanup (see that doc's §0).

"Archive & start new week" (in the gear-icon panel) snapshots each track's `status`/`weeksAhead` into `history` and clears the slate for the next import — it does **not** keep the day-by-day `rows`; those live permanently in the vault's Weekly menu log and the OneDrive folder, which this app treats as the real archive.

## Running and validating locally

No build step — open `index.html` directly in a browser, or serve the folder with any static file server. To check a change didn't break anything: load the page, confirm the sync badge reaches "synced" (or "offline" with no console errors if there's no network), expand/collapse a track, approve/flag a track, paste a small test JSON into the import panel, and confirm "Archive & start new week" moves the current week into "Past weeks" and clears the tracks.

## Deployment

`git push origin main` — GitHub Pages redeploys automatically within about a minute (Settings → Pages → Deploy from branch → `main` / root).

## Where things live

- **This repo** — the dashboard's own code. Nothing else belongs here.
- **The pipeline's actual rules, open questions, and phase/track definitions** — the vault, `APP TEMPLATES/Samsung and Kroger purchasing process/meal-plan-pipeline/Meal plan pipeline spec and status.md`. If this app's phase names or track set ever needs to change, that doc changes first; this app follows it, not the other way around.
- **Weekly run detail (full meal lists, grocery lists, prep plans)** — OneDrive, `Health Seeking/Meal Plan Pipeline/<year>/week XX - *`. This app's `history` only remembers review *outcomes* (approved/needs-changes, weeks-ahead), not the meals themselves.
- **The cross-app location convention** (why this repo lives under `Documents\GitHub\`, how it relates to the other family apps) — the vault's `APP TEMPLATES - index.md`, "Where app code and outputs live."
- **The reusable build pattern this app is built on** — the vault's `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md`. Don't copy that file into this repo (see its own §A.5) — read it in place.
