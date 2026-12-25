# SPEC — ride-tracker: Resort + Backcountry Skiing (Spec 1 of 2)

> Lands at `apps/ride-tracker/SPEC-ski-types.md`. One fresh Claude Code session.
> Gated: STOP at every gate and wait for Robert's "done".
> Robert runs every go-live trigger himself: the rules deploy and the push to main.
> Spec 2 (email-link login, sport profiles, shared-availability highlight) is NOT in this session.

## Basis

Written 2026-12-24 from the June 2026 change log, SPEC-V2, project notes, and the rendered
live page (which shows two types and Squamish / Eagle Mountain / Other). The current source and
rules were not read. Where the repo disagrees with this spec, report it at Gate 0. Do not
resolve it silently. Line numbers from earlier specs are stale.

## Locked decisions

| # | Decision |
|---|---|
| D1 | Two new stored types: `resort` and `backcountry`. Labels "Resort Ski" and "Backcountry Ski". Separate, not one `ski` type with a flag, because Spec 2 filters people by type. |
| D2 | Same six fields as today: `type, date, location, notes, user, timestamp`. No vertical, days or snow fields. |
| D3 | The location list depends on the type. "Other" and its free-text field are removed for every type, because free text is how city names got into the data in June. Adding a place is a one-line constant edit. |
| D4 | Location strings are bare place names. "Whistler" is used for both ski types; `type` tells them apart. |
| D5 | Stats group by type, THEN location. Squamish is both an MTB and a backcountry place, and Whistler is on both ski lists, so location-only totals would be wrong. |
| D6 | Ski stats count by season, 1 July to 30 June, labelled "2026/27", so a winter is not split at New Year. MTB and kite counting stays as it is. |
| D7 | Rules deploy before the client. The rules change is additive, so the current page keeps working in between. |
| D8 | A failed or unconfirmed save must never look saved. The silent localStorage data fallback goes. |

## Constants

```js
const LOCATIONS = {
  mtb:         ["Eagle Mountain", "Squamish"],
  kite:        ["Squamish Spit"],            // exact string confirmed at Gate 0
  resort:      ["Whistler", "Cypress Mountain", "Mount Seymour", "Mount Baker",
                "Mount Washington", "Mount Cain", "Big White", "Silver Star",
                "Revelstoke", "Kicking Horse", "Fernie"],
  backcountry: ["Squamish", "Whistler"]
};
const SKI_SEASON_START_MONTH = 7;            // July
```

Use one type-definition object for stored value, label and icon (suggested: resort ⛷️,
backcountry 🏔️). Replace every `mtb ? … : …` two-way branch with a lookup: a two-way branch
will quietly show ski days as kite sessions.

---

## Step 0 — Pre-flight and recon (read-only)

**Robert, before CC starts**
- Same-day Firebase Console JSON export of `bigwhinybabyteartracker` to cold storage.
- Paste the live Console rules into `apps/ride-tracker/scratch-live-rules.json`.
  Never committed; deleted at session close.

**CC**
1. Confirm `scratch-live-rules.json` is gitignored. Compare it with `database.rules.json`.
   Any difference beyond whitespace: STOP.
2. Report the full `sessions` and `availability` rules.
3. List every place the code branches on type: form, history card, edit form, stats, ranker,
   icons, tagline.
4. Report distinct `(type, location)` pairs with counts from live `sessions`. Counts only,
   no notes text.
5. Trace the localStorage fallback around `getDatabase()`: what triggers it, what it stores,
   what the user sees. List every write path (add, edit, delete, availability) and say which
   have a rejection handler.
6. Audit every `snapshot.forEach` callback. SDK 10.7.1 stops iterating on a truthy return, so
   an implicit `push()` / `unshift()` return truncates the list to its first item (found in
   nassims-folly, July 2026).
7. Say how Stats counts now: all-time, calendar year, or other.

**GATE 0.** Robert rules on:
- The kite string: "Squamish Spit" (project canon) or "Squamish" (June rows). If live rows are
  mixed, report the counts. Do not rewrite rows in this session.
- Any existing location not in `LOCATIONS`.
- Anything in the code that contradicts this spec.

## Step 1 — Rules

1. In `database.rules.json`, extend only the `type` validator to accept
   `mtb | kite | resort | backcountry`. Leave everything else alone, including the
   `notes` cap (< 8192), `$other: false` and `availability`.
2. Show the diff. It should be one line.
3. Robert runs: `cd apps/ride-tracker && firebase deploy --only database`
4. CC tests with throwaway `sessions` keys, then deletes them and confirms null:

| Write | Expected |
|---|---|
| `resort`, otherwise valid | accepted |
| `backcountry`, otherwise valid | accepted |
| `mtb`, otherwise valid | accepted |
| `snowboard` | rejected |
| `resort` plus an extra field | rejected |
| `resort` with 9000-character notes | rejected |

**GATE 1.** Results reported. Commit the rules file by itself, so repo == live.

## Step 2 — Saves cannot fail quietly (own commit)

A named exception to the ski scope, needed before other people rely on availability.

1. Remove the localStorage fallback for sessions and availability. Keep legitimate local
   storage: remembered login name and the weather cache.
2. If Firebase fails to initialise, show a persistent banner ("Not connected. Nothing you
   enter will be saved.") and disable the write controls.
3. Drive a connection indicator from `.info/connected`, replacing any hard-coded
   "Live & Connected" text.
4. Add, edit, delete and availability all handle rejection with the existing
   `showWriteError` banner.
5. Show a save as done only when its promise resolves. While offline the SDK holds writes in
   memory and loses them if the tab closes, so show "Saving…" until confirmed.
6. A rejected add or edit keeps the typed text. A rejected availability tap returns the chip
   to its stored state.
7. If a device holds old fallback data, show a notice. Do not upload or delete it.
8. If Step 0.6 found the truncating `forEach` pattern, fix it here.

**GATE 2.** Harness green, then Robert's browser check:
- DevTools → Network → Offline, tap a chip: it shows as unsaved, not saved.
- Back online: it saves, and survives a refresh.

Commit after "done".

## Step 3 — Ski types (own commit)

1. **Log Session**: four types. Changing type rebuilds the location list and clears the
   previous choice, so no kite place can be saved on a ski day.
2. **Backcountry only**: a plain link beside the location, "Avalanche Canada forecast"
   → `https://avalanche.ca/`, new tab. The app never fetches it and never gives a go/no-go.
3. **Edit form**: same type-dependent list. If a row's stored location is not on the list, add
   it as a selected option so an edit never silently changes it.
4. **History**: label and icon per type. Date-descending sort unchanged. Existing edit gate and
   delete rule unchanged.
5. **History filter**: All / MTB / Kite / Resort / Backcountry chips. Spec 2 will reuse this
   filter for sport profiles, so write it as one function that takes a list of types.
6. **Stats**: per D5 and D6. Hide a sport with no entries.
7. **Tagline**: MTB • KITE SURF • SKI • REAL-TIME SESSIONS.
8. **Unchanged**: availability layout, Weather tab, "Today's Call: MTB or Kite".

Harness, using synthetic data only:
- Location list is right for each type, and "Other" is absent.
- 2026-12-31 and 2027-01-01 fall in the same ski season; 2027-06-30 and 2027-07-01 do not.
- A Whistler resort day and a Whistler backcountry day count separately.
- Squamish MTB and Squamish backcountry count separately.
- An unknown type renders a neutral label, never "kite".
- MTB and kite totals match the Step 0 counts exactly.
- All user text still passes through `esc()` once.

**GATE 3.** Robert's browser check, at 375px and in a second browser:
- Log a resort day, edit it, delete it.
- Switch types and watch the location list change.
- Open an old MTB row in edit, cancel, confirm nothing changed.
- MTB and kite totals look the same as before.

Commit after "done".

## Step 4 — Go live and close

1. Path-scoped staging only. Never `git add -A`. No backups, no `scratch-live-rules.json`,
   no `:Zone.Identifier` files.
2. Robert pushes to main. CC confirms the Pages run and that the new code is served.
3. Robert logs one real ski day on the live site and refreshes to confirm it stayed.
4. `apps/ride-tracker/CHANGELOG.md`: mark Spec 1 COMPLETED, note any deviation, and leave
   Spec 2 PENDING.
5. `docs/tooling-decisions.md`: one line. Delete `scratch-live-rules.json`.

**Rollback**: revert the client commits. Leave the rules in place, since they are additive and
any ski rows need them for later edits.

## Not in this session

- Login, profiles, or inviting anyone new. Do not share the link more widely until Spec 2 has
  shipped and passed the security review.
- Availability overlap highlighting.
- Snow or avalanche data in the app.
- Rewriting existing rows.
