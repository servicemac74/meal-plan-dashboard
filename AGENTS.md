# AGENTS.md — meal-plan-dashboard

Model-neutral editing instructions for this repo. Applies to any coding assistant (Claude, Codex, or otherwise) — there is no separate `CLAUDE.md` in this repo, and there shouldn't be one: this file is the one canonical set of editing rules. Read [`README.md`](README.md) first for architecture/data-model/run/deploy; this file is the rules for safely changing the code.

## Invariants — do not break these without understanding why they exist

All of this is implemented in `index.html`; search for the function name to find it.

1. **This app reviews a plan, it never writes one.** Nothing in `index.html` should generate meal ideas, call an LLM, or fabricate day-by-day content. If a feature request sounds like "have the app suggest a recipe," that work belongs in the pipeline itself (the vault spec), not here — flag it rather than building it in.
2. **Every write goes through `persist()`.** It saves to `localStorage`, re-renders, and (if Firebase loaded) calls `FB.scheduleWrite()`. Don't mutate `STATE` and skip it.
3. **Never call the Firebase write function directly from a UI handler.** `scheduleWrite()` debounces (300ms) so rapid edits coalesce into one write. Calling the internal `_doWrite()` directly defeats that.
4. **Firebase reads must go through `_fbArr()`** before being used as arrays (`rows`, `history`). Firebase's Realtime Database silently turns JS arrays into numeric-keyed objects on write; reading one back without normalizing breaks `.map()`/`.forEach()` the moment another device has written to it.
5. **The `savedAt` timestamp guard (`_lastSavedAt`) is what stops a device from echoing its own write back to itself** as if it were a remote change. Don't remove it when touching the sync listener.
6. **Firebase is additive, never required.** The app must still render and be usable from `localStorage` alone if the Firebase SDK fails to load or the network is down.
7. **Any breaking change to the shape of `STATE`** (new field, renamed field, restructured nesting under `week`/`pantry`/`wantList`/`tracks`/`history`) requires, together, in the same change:
   - Bump `SCHEMA_VERSION` by 1.
   - Extend `normalizeState()`/`normalizeTrack()`/`normalizePantry()`/`normalizeWantList()` so older saved data — local or already in Firebase — gets the new field defaulted sanely instead of silently dropped or crashing a render that now expects it.
   - Add a line to the version-history comment above `SCHEMA_VERSION` (add one if this is the first bump since the repo was created) explaining what changed and why.

   This is the mechanism that makes `showStaleBlock()` work: a client behind the saved schema version gets blocked from editing instead of silently overwriting newer data with an old-shaped payload. **Skipping the version bump is the one mistake in this codebase that causes real, hard-to-notice data loss.**
8. **Each track's Day Planner slots are fixed by `SLOT_KEYS`** (`{main}` for dinner/lunch, `{breakfast,lunch}` for personal) and the 7-day grid is `DAY_KEYS` (`Mon`..`Sun`) — both added v10 (2026-12-22) alongside `tracks.<id>.candidates`/`assignments`. Same backward-compat rule as #7: a track with no `candidates` yet still renders from legacy `rows`.
9. **The track set is `dinner`/`lunch`/`personal` (`TRACK_IDS`) and the phase set is the 7 entries in `PHASE_NAMES`** (grew from 6 to 7 on 2026-12-03 — Meal Visualizers was inserted at index 4). Both mirror the vault spec's §0 terminology table and §6 track list exactly. If the pipeline itself adds a track or renames a phase, update the vault spec first, then mirror the change here — not the reverse. Changing either array is a breaking change under rule 7 if it changes what a saved payload's `tracks`/`week.phaseIndex` keys mean — inserting a phase in the *middle* of the array (not just appending) is the worst case of this, since it renumbers every phase after it; see SCHEMA_VERSION v7's comment in `index.html` for how that was handled.
10. **`pantry` and `wantList` are read-only context, no approval gate.** Pantry Check and the want list have no status field in the pipeline spec (§3.2/§10 item 16) — don't add Approve/Needs-changes to either; they exist so Chris has the raw input in front of him while reviewing the tracks below (or handling Ad Intake in chat), nothing more. Categorizing a want-list item is Ad Intake's job, not this app's — don't build auto-categorization in here.
11. **`history` holds review outcomes, not meal content.** Don't be tempted to stuff the full day-by-day `rows` into a history entry "for completeness" — that duplicates the vault's Weekly menu log / OneDrive folder as the system of record and will drift from it. If deeper history is ever wanted, that's a deliberate scope decision for Chris to make, not a default.
12. **No external API keys, no paid services.** This app has no dependency beyond the Firebase SDK (already configured — this app's own dedicated project, Realtime Database + Storage) and GitHub Pages. Don't introduce one without Chris's explicit go-ahead.

## Workflow

- **Discuss → edit → test → push.** Describe/confirm the change, make it, verify it (see README's "Running and validating locally"), then push. For a small, unambiguous fix this can compress to edit → test → push with a clear commit message.
- **Commit messages** describe the change and, where it isn't obvious, why.
- **Don't duplicate `README.md`/this file's content into a new per-session doc.** If something here is wrong or missing, fix it here.

## Access and publishing

- **Editing permission** — being able to read and write files in the authoritative local checkout (`C:\Users\dad\Documents\GitHub\meal-plan-dashboard` on the machine this is normally edited from). This file can't grant that, only describe where the checkout is.
- **Publishing authorization** — as of 2026-12-06 there are two targets, and Firebase Hosting is the official one: `firebase deploy --only hosting --project meal-plan-dashboard-app` is what makes a change officially live, and should be treated as required after any `index.html` change. `git push` to `origin master` still updates the GitHub repo (source of truth for the code) and, as a side effect, redeploys GitHub Pages — which Chris has asked to keep live during the migration, but which is no longer the platform these instructions are written around. See `README.md`'s **Hosting** section for the full history; the AGENTS.md/README.md pair that documented the GitHub-Pages-only era is archived unchanged, in this same folder, at `AGENTS.archived-pre-firebase-hosting-2026-12-06.md` / `README.archived-pre-firebase-hosting-2026-12-06.md`. Push/deploy once the change has been discussed and tested — not before, and not silently.
- **Checking git auth without exposing credentials:** `git ls-remote origin` confirms read access. `git push --dry-run origin master` simulates a push, including the auth check, without sending anything.
- **Firebase** is this app's own dedicated `meal-plan-dashboard-app` project (migrated 2026-12-03 off the shared `mcdonald-dashboard-01` hub, which turned out to also host two unrelated task trackers — see `index.html`'s FIREBASE SYNC MODULE comment for why). `index.html` only talks to its Realtime Database and Storage bucket over the client SDK, at `sessions/meal-plan` and `ad-intake/` respectively — that part is unchanged. This repo now also has a `firebase.json`/`.firebaserc` (added 2026-12-06) solely for the Hosting deploy above; nothing here deploys database/storage config.

## What's out of scope here

- Building a *new* app on this same pattern (new repo, GitHub Pages setup from scratch, possibly its own isolated Firebase project) is process knowledge that belongs in the vault's `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md`, not here.
- The pipeline's own rules (what Ad Intake selects, how Recipe Picker researches, Prep Plan's content requirements, open questions like Kids' Lunch's real constraints) live in the vault's meal-plan-pipeline spec, not in this repo. If you can't reach that vault from your environment, that's a context gap for understanding *why* the data looks the way it does — not a blocker to safely editing this app's code, which only displays and reviews whatever `tracks`/`week` JSON it's given.
