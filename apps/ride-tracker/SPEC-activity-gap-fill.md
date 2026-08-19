# SPEC — ride-tracker: Activity Gap-Fill + Diary (add-only) [REVISED]

> Fresh Claude Code session. Lands at `apps/ride-tracker/SPEC-activity-gap-fill.md`.
> Supersedes the earlier stub-first draft. Project `bigwhinybabyteartracker`.
> **Add-only. Do NOT alter, edit, re-key, or delete any existing `sessions` row.**
> No `availability` changes. No rules changes / no CLI rules deploy.
> Checkpointed — **WAIT for Robert's "done" at each gate before proceeding.**

---

## What this task IS

Cross-reference the tracker's live `sessions` records against an authoritative list of real
2026 activities (Garmin screenshots + Surfr kite app) and **add one complete diary row per
real activity that has no matching record** — metadata **and** J'Dinklage Morgoone prose
together, in a single write. Fills the gaps left by manual entry falling behind.

## What this task is NOT

- **Not stubs.** Rows seed complete: full `notes` prose included at write time. No later
  edit pass to add prose. (This is the change from the earlier draft.)
- **Not an edit/reconcile of existing rows.** Existing records — including reconcile-era
  dates, prior locations, and the 4 known misspelled `J'Dinkalage` entries — are **untouched.**
- **Not a date-correction pass.** Prior threads this year were add-only; so is this one.
  ±1–2 day date drift between an old entry and a real activity is **immaterial and ignored** —
  do not chase near-duplicates, do not report an "orphan" category.
- **Not a rules change.** Adds fit the existing `sessions` shape.

---

## Locked facts (do not re-derive)

- **RTDB path for entries is `sessions`** (template's `entries` is a lie — that mismatch
  caused the May–Jun outage). Also live: `availability` (do not touch).
- **Write shape:** `type`, `date` (ISO `YYYY-MM-DD`), `location`, `notes`, `user`,
  `timestamp`. `$other` rejected; `notes` cap `< 8192`. Confirm exact `sessions/$id` validate
  rules from `apps/ride-tracker/database.rules.json` in Step 0 and shape every write to pass.
- **No auth on writes.** Ride-tracker uses name-based login (no Firebase Auth); `sessions`
  reads/writes are open + shape-validated. Run the seed page on the live **https** origin
  (`https://follyintenerife.com/apps/ride-tracker/…`) for consistency, not `file:///`.
- **`user` = `"J'Dinklage"`** — ASCII apostrophe U+0027, the exact char behind prior
  SyntaxErrors. In JS **double-quote** any literal containing it; deliver prose as **JSON**
  (structurally double-quoted) to make the hazard impossible. Never single-quote.
- **`esc()` already escapes output.** Do not add or double-apply escaping. All `notes` are
  **plain text — no `$...$` LaTeX** (the corrupted `$3.3\text{ kph}$` literal is the lesson).
- **Firebase env:** nvm **Node 22** (system Node 18 too old for firebase-tools 15).
  `--no-localhost` is a `firebase login` flag only — not needed for `database:get`.
- **Backup CLI is complete, not the leaky path.** `firebase database:get` authenticates as
  project **owner** (OAuth), bypassing rules — same completeness as Console Export JSON. The
  "silently omits nodes" hazard is the **REST `?auth=<idToken>`** user-token path only; the
  CLI is not that.
- **Cold-storage target:** Windows `G:` (My Passport) → mounts in WSL at `/mnt/g`. Named
  archive dir: `/mnt/g/rtdb-backups/`.

---

## Assumptions — override BEFORE running if any are wrong

- **A1. Complete rows, not stubs.** Each new row is written once with full prose in `notes`.
- **A2. Match key = (`date`, discipline).** A real activity is **covered** iff an existing
  `sessions` row shares its exact ISO date AND discipline (MTB vs Kite). `location` is
  irrelevant to coverage. Covered = skip.
- **A3. Strict add-only; date drift ignored** (see "is NOT"). No orphan reporting.
- **A4. Location model — Eagle Mountain.** Garmin's "Coquitlam" and "Port Moody" labels are
  just GPS municipality lines over the **same hill**; real location for all of them is
  **`Eagle Mountain`**. The 3 genuine Squamish MTB rides stay **`Squamish`**. Kite stays
  **`Squamish Spit`**. `Eagle Mountain` and `Squamish` are both native dropdown values — no
  free-text needed. **This retires the "real-vs-fictional location" flag entirely** — Eagle
  Mountain was always the real location.
- **A5. `user = "J'Dinklage"`** on every new row (chronicler / `EDITOR_HANDLE`).
- **A6. `type` enum strings are the app's existing values** — expected `Mountain Bike` /
  `Kite Surf`. **Confirm exact case-sensitive strings** from the `<select>` in `index.html`
  before writing. Do not guess.
- **A7. May is a blind spot.** Source screenshots jump Apr 26 → Jun 4. **Add NOTHING for
  May.** If May rides exist, Robert supplies them separately.
- **A8. `MD` / `MD+ N` trailing tags are Robert's private shorthand of unknown scale** — new
  entries **omit them** unless Robert specifies a value per entry. Do not invent a rating.
- **A9.** Existing **Jun 16 kite** row (Robert + Ken; in tracker, in neither source) is
  **untouched**.
- **A10. Prose is authored in Claude.ai**, delivered to CC as a JSON array after the Step 0
  diff. **CC does not write prose** — it embeds the approved JSON and writes it.

---

## Authoritative activity list (source of truth for the diff)

Extracted from two Garmin screenshots + the Surfr kite app. Ground truth for coverage and
for the stats that seed each entry's prose. All dates **2026**. Do not re-derive from images.

### MTB — 15 activities (12 Eagle Mountain + 3 Squamish)

| Date | Location | Distance | Time | Ascent |
|---|---|---|---|---|
| 2026-04-15 | Eagle Mountain | 9.28 km | 3:01:54 | 397 m |
| 2026-04-17 | Eagle Mountain | 8.60 km | 2:03:49 | 382 m |
| 2026-04-21 | Eagle Mountain | 8.39 km | 1:50:13 | 326 m |
| 2026-04-24 | Eagle Mountain | 11.98 km | 2:48:20 | 574 m |
| 2026-04-26 | Eagle Mountain | 10.05 km | 1:04:43 | 349 m |
| 2026-06-04 | Eagle Mountain | 10.59 km | 3:30:35 | 554 m |
| 2026-06-18 | Eagle Mountain | 10.32 km | 3:05:13 | 494 m |
| 2026-06-24 | Squamish | 25.14 km | 5:10:27 | 843 m |
| 2026-06-30 | Eagle Mountain | 7.83 km | 2:22:50 | 392 m |
| 2026-07-03 | Squamish | 22.25 km | 4:48:40 | 692 m |
| 2026-07-07 | Eagle Mountain | 11.91 km | 3:09:11 | 557 m |
| 2026-07-10 | Squamish | 24.75 km | 4:44:39 | 828 m |
| 2026-07-16 | Eagle Mountain | 12.04 km | 2:53:01 | 533 m |
| 2026-07-31 | Eagle Mountain | 9.32 km | 2:28:48 | 403 m |
| 2026-08-13 | Eagle Mountain | 11.17 km | 2:22:10 | 473 m |

### Kite — 10 activities (Garmin ∪ Surfr), all Squamish Spit

Garmin supplies stats for the two June sessions; Surfr supplies date-only for the rest.

| Date | Source | Stats (if Garmin) |
|---|---|---|
| 2026-06-11 | Garmin + Surfr | 25.83 km · 1:55:30 · 13.4 kph · 1,689 cal |
| 2026-06-14 | Garmin + Surfr | 26.81 km · 1:29:41 · 17.9 kph · 1,748 cal |
| 2026-07-15 | Surfr | — |
| 2026-07-19 | Surfr | — |
| 2026-07-22 | Surfr | — |
| 2026-07-23 | Surfr | — |
| 2026-07-24 | Surfr | — |
| 2026-08-04 | Surfr | — |
| 2026-08-07 | Surfr | — |
| 2026-08-11 | Surfr | — |

**Totals: 15 MTB + 10 kite = 25 real activities.** Jun 11 + Jun 14 kite were logged per the
Jun 26 change_log; several MTB dates may already be covered by reconcile-era rows. **The live
diff in Step 0 decides the real add-list** — do not trust the Jun 26 snapshot; read live.

### Eagle Mountain trail palette (for the prose step — reference only)

Descents: Manhandler · Eastbound and Down · Bad Blood · Badder Blood · Three Little Pigs.
Climbs: IMBY · Physio. Garmin gives only municipality + stats, **not trail** — so no specific
trail is assigned to a specific date unless Robert says so. Prose references the mountain and
general climb/descent character (ascent-heavy stat = climb day) without fabricating a trail log.

---

## Step 0 — Backup-first, then read + diff, WAIT (read-only)

**0a. Cold-storage export (rollback point).**
```bash
cd apps/ride-tracker
# add  backups/  to .gitignore first — data snapshots are not source
mkdir -p backups
firebase database:get / \
  -o "backups/ridetracker-rtdb-$(date +%F).json" \
  --project bigwhinybabyteartracker
# verify it is real, not an empty/null dump:
jq 'keys' backups/ridetracker-rtdb-*.json                 # expect ["availability","sessions"]
jq '.sessions | length' backups/ridetracker-rtdb-*.json   # sane row count, not 0/null
```
Report the two `jq` outputs. Do NOT proceed if the file is null/empty.
*(Optional, same login: `firebase database:get / -o backups/folly-rtdb-$(date +%F).json
--project wal-nassims-folly` clears the separately-overdue folly backup. Robert's call.)*

→ **Robert then copies the file to cold storage himself (his step, drive only he has mounted):**
```bash
mkdir -p "/mnt/g/rtdb-backups"
cp apps/ride-tracker/backups/ridetracker-rtdb-$(date +%F).json "/mnt/g/rtdb-backups/"
ls -lh "/mnt/g/rtdb-backups/"     # confirm landed, non-zero
```

**0b. Read code + rules.** Confirm the exact `type` enum strings (A6) and the `sessions/$id`
validate rules (required fields, `date` constraint, `notes` cap, `$other`).

**0c. Read live `sessions`.** All rows: `date`, `type`, `location`, `user`, first line of
`notes`. Do not trust the change_log snapshot.

**0d. Diff** against the authoritative list, keyed on (`date`, discipline) per A2. Two lists:
- **COVERED** — real activity already has an exact date+discipline row.
- **GAPS TO ADD** — real activity with no match → the proposed add-list (this drives prose scope).
State the May flag (A7). No orphan category.

→ **WAIT.** Robert confirms the backup landed on `G:` and reviews the gap list. **No writes yet.**

---

## Interlude (Claude.ai — not CC)

Robert relays the **GAPS TO ADD** list to the Claude.ai thread. Claude authors J'Dinklage
Morgoone prose for exactly those gaps, in batches (Robert signs off on voice on the first
2–3 before the rest are generated), and delivers a **JSON array** — one object per gap:
`{ "type", "date", "location", "notes", "user" }` (timestamp added at write time).

**Voice anchor (do not confuse with folly):** ride-tracker J'Dinklage is the E1–E8 reconcile
register — "Dear Diary / Dear Mother," Ken and the Rebels, the sidearm, Squirrel Oil, braised
pigeon shins, sign-off "— J'Dinklage Morgoone." This is **NOT** the folly Chronicler voice and
is **not** governed by the `nassims-folly-canon` skill. Real ride stats + climb/descent
character are the per-entry hooks that keep ~13 entries from collapsing into one joke.

---

## Step 1 — Seed page: write complete rows (add-only, idempotent), WAIT

1. If this is a new CC session or time has passed since 0a, **re-run the 0a export** so the
   rollback point is current before any write.
2. Build `apps/ride-tracker/seed-missing-activities.html` on the `seed-phase3.html` pattern:
   - Loads the app's Firebase config (same project); client SDK only.
   - **Reads live `sessions` once**, builds the present-set keyed (`date`, discipline).
     *(When iterating the snapshot, respect the Firebase SDK `forEach` early-cancel footgun —
     use explicit `return;` (void); never an implicit truthy return from `push`/`unshift`, or
     the list silently truncates.)*
   - Embeds the **approved JSON array** (from the interlude). For each object, marks **ADD**
     if its (`date`, discipline) is absent, **SKIP** if already present (idempotent guard).
   - Renders a **preview table** (ADD vs SKIP) — no writes on load.
   - **"Commit N additions" button** → `push()` each ADD row (new keys; never `update`/
     overwrite). Sets `timestamp = new Date().toISOString()` at write. Wrap each write in
     `.then/.catch`; surface any failure loudly (no silent drops).
   - Prints every pushed key to a **batch-key textarea** (poor-man's revert list).
3. Robert opens it on the live **https** origin, reviews the ADD preview, clicks commit.
4. Do not deploy rules. Do not touch `availability`. Do not modify existing rows.

→ **WAIT.** Robert eyeballs History: new entries present, correct dates/locations, sorted
ride-date descending, prose renders, no existing row changed, no `$...$`, no duplicates.

---

## Step 2 — Verify + close

- [ ] Backup exists on `G:/rtdb-backups/`, parses, contains `sessions` (verified in 0a).
- [ ] Every confirmed gap now has exactly one complete row; re-running the seed adds nothing.
- [ ] No existing row altered, re-keyed, or deleted (spot-check several pre-existing rows,
      incl. the misspelled `J'Dinkalage` ones — must remain as-is).
- [ ] `availability` untouched; no rules deployed.
- [ ] `notes` all plain text — no `$...$`; `user` renders `J'Dinklage`; MTB locations are
      `Eagle Mountain`/`Squamish`, kite `Squamish Spit`.
- [ ] Nothing added for May.
- [ ] Seed page removed after use (or left — Robert's call; note which in the log).
- [ ] 375px pass on History; one second-browser pass.
- [ ] `apps/ride-tracker/CHANGELOG.md` entry (add-only gap-fill + diary, N rows, sources =
      Garmin + Surfr, add-only/date-drift-ignored noted). Root `change_log.md` only if
      something structural changed (it should not). `docs/tooling-decisions.md` entry
      (date · app · decision · tool).

---

## Out of scope (park unless Robert says otherwise)

- **May activities** — need their own source screenshot first.
- **Editing/normalizing existing rows** — reconcile-era dates, the 4 misspelled `J'Dinkalage`
  entries, date drift. None of it is this task.
- **Rules changes / CLI rules deploy.**
- **Trail-level accuracy** per ride — Garmin doesn't record it; prose stays mountain-level.

---

## Session log — Step 0 results (2026-08-18, Claude Code)

**0a.** Backup written to `apps/ride-tracker/backups/ridetracker-rtdb-2026-08-18.json` (11K).
`backups/` added to `apps/ride-tracker/.gitignore`. Verification (no `jq` in WSL — Node used):
keys = `["availability","sessions"]`, `sessions` = 13 rows, `availability` = 22 nodes.
Env note: `nvm` is not loadable in a non-interactive shell; Node 22 invoked via explicit
`PATH=$HOME/.nvm/versions/node/v22.22.3/bin:$PATH`. Firebase CLI 15.20.0, logged in as owner.

**0b. A6 is WRONG — corrected.** `type` enum is **`mtb`** / **`kite`** (lowercase), not
`Mountain Bike` / `Kite Surf` (those are only the `<option>` display labels). Rules hard-reject
anything else. Required fields = `type`, `date`, `location`, `user`, `timestamp` — `notes` is
optional but validated `< 8192` when present. `$other` rejected.

**0c/0d. Diff:** 25 real activities → **6 COVERED**, **19 GAPS TO ADD** (11 MTB + 8 kite).
Covered: MTB 04-15, 04-21, 04-24, 06-24; kite 06-11, 06-14.
Nothing for May in the source list (A7 satisfied trivially).

**A4 conflict flagged:** all 3 existing kite rows use `location = "Squamish"`, not
`"Squamish Spit"`, and `Squamish Spit` is not a dropdown value (it would be free-text via
"Other"). Robert to decide before Step 1.

**Decisions taken at the Step 0 gate (Robert):**
- Kite `location` = **`Squamish Spit`** (follow A4; the 3 existing kite rows stay `Squamish`,
  untouched — new rows will visibly differ, accepted).
- Optional folly backup **run**: `apps/ride-tracker/backups/folly-rtdb-2026-08-18.json` (29K),
  keys = `["admin","allowlist","content","invitees"]` (2 / 14 / 5 / 11 children). Lives under
  the ride-tracker `backups/` dir per the spec command; filename disambiguates it.
