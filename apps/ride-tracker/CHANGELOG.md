# RIDE-TRACKER — CHANGELOG

> App-level history for ride-tracker: features, bugfixes, and app-scoped decisions.
> Program-structural changes (repo restructures, Pages-pattern changes, rules-in-repo
> policy, shared-snippet/architecture decisions, cross-app decisions) belong in the root
> `change_log.md`.
> Routing test for any entry: would a session working on a DIFFERENT app need to read this?
> Yes → root `change_log.md`. No → here. Trivial, no-narrative changes stay in git commit
> messages.
> Entries ordered newest-first (reverse chronological); mark each [COMPLETED] or [PENDING].

---
## [2026-12-26] — Ski types and visible save failures (Spec 1 of 2) [COMPLETED]

Built from `SPEC-ski-types.md`. Commits: `27c5a46` (rules), `ee088fb` (saves), `a93ce84` (ski).
Rules deployed 2026-12-25. Page live 2026-12-26, byte-identical to the commit, with a first real
resort day logged and confirmed in the database.

**Rules:** the `type` validator now accepts `mtb | kite | resort | backcountry`. Nothing else
changed.

**Saves**
- The old localStorage fallback never worked: it called `loadLocalData()`, which no committed
  version defined. Removed. No stranded entries can exist from it.
- The Firebase SDK loads with `import()`, so a banner still shows if the download fails.
- Adds, edits, deletes and availability taps show as unsaved until the server confirms them. A
  rejection shows an error and keeps the typed text.
- Both live listeners handle read failures.

**Skiing**
- Location list depends on type. To add a place, edit `LOCATIONS` in `index.html`.
- History has a label and icon per type, and type filter chips.
- Stats group by type then location; skiing is also split by season (1 Jul to 30 Jun).

**Date bugs fixed:** History showed every date one day early in Pacific time, and the log form
defaulted to tomorrow from late afternoon. Stored dates are plain calendar dates: never pass one
to `new Date('YYYY-MM-DD')`, which reads it as UTC. No stored rows were found with a wrong date.

**Deviations from the spec**
- Step 2.7 (old fallback data notice) and 2.8 (`forEach` fix) dropped: nothing to fix.
- Backcountry icon is 🎿, because 🏔️ is already the MTB locations heading.
- Added: the date fixes, the listener error handlers, and Ski on the login screen line.
- Notes limit in both forms lowered from 8192 to 8191, because the rules require under 8192.

**Pending fix:** three kite rows (2026-06-11, 06-14, 06-16) still say "Squamish" and should be
"Squamish Spit". Until then Stats lists kite under both names. The kite total is not affected.

---

## [2026-12-24] — Ski expansion, two specs [Spec 1 COMPLETED, Spec 2 PENDING]

**Spec 1: `SPEC-ski-types.md`, COMPLETED 2026-12-26 (see the entry above)**
- New types `resort` and `backcountry`; location list depends on type; "Other" removed.
- Stats group by type then location; ski counted by season (1 Jul to 30 Jun).
- Silent localStorage data fallback removed; failed saves become visible.

**Spec 2: not yet written. Decisions locked:**
- Email-link login, reusing the nassims-folly pattern. This is a separate Firebase project,
  so it needs its own auth setup, authorized domain and allowlist.
- Only the owner can log, edit or delete sessions. Everyone else, existing users included,
  can view and mark their own availability. Enforced in the rules, not only hidden in the page.
- Each person has two sport lists: what they see, and what they are matched for in the
  availability highlight. These are view preferences, not privacy.
- Availability stays AM/PM/EVE; highlight slots where people who share a sport are both free.
- The "J'Dinklage" name-match editor gate is replaced by a signed-in identity.
- Existing users need allowlisting too, or they lose access at cutover.
- Security review must pass before any invite goes out.
- No emails or guest names in the repo. The allowlist lives in the database only.

---

## [2026-08-19] — Activity gap-fill + diary seed (add-only, 19 rows) [COMPLETED]

Cross-referenced live `sessions` against an authoritative list of 25 real 2026 activities
(Garmin screenshots for the MTB rides and the two June kite sessions; Surfr kite app for the
remaining kite dates). Six were already covered; the 19 gaps were seeded as **complete rows** —
metadata and J'Dinklage Morgoone prose written together in a single `push()`, with no
stub-then-backfill pass.

**Scope: 19 rows — 11 MTB, 8 kite.** MTB 04-17, 04-26, 06-04, 06-18, 06-30, 07-03, 07-07,
07-10, 07-16, 07-31, 08-13. Kite 07-15, 07-19, 07-22, 07-23, 07-24, 08-04, 08-07, 08-11.
All written 2026-08-19T12:46Z. `sessions` 13 → 32.

**Add-only.** No existing row edited, re-keyed, or deleted; `availability` untouched; no rules
deployed. Verified post-write: all 13 original rows byte-identical to the pre-write export,
including the four misspelled `J'Dinkalage` rows (curly apostrophe U+2019 preserved verbatim)
and the three pre-existing kite rows.

**Date drift ignored by design.** Coverage was keyed strictly on (`date`, discipline).
Reconcile-era rows sitting ±1–2 days from a real activity (06-02 vs 06-04, 06-20 vs 06-18,
04-29 vs 04-26) were left alone rather than reconciled — near-duplicates are the accepted cost
of staying add-only. Nothing added for May: May remains a source blind spot (screenshots jump
Apr 26 → Jun 4) and the three existing May rows are untouched.

**Location model.** Garmin's "Coquitlam" and "Port Moody" municipality labels are GPS lines
over the same hill, so all such rides are recorded as `Eagle Mountain`; the three genuine
Squamish rides as `Squamish`. This retires the earlier real-vs-fictional location flag —
Eagle Mountain was always the real location.

**KNOWN COSMETIC ITEM, not a bug:** the new kite rows use `Squamish Spit` while the three
pre-existing kite rows read `Squamish`. Deliberate — add-only forbids normalising the old
rows, so History shows both spellings for the same venue. Resolve only if those rows are ever
edited for some other reason.

**Spec assumption A6 was wrong, and Step 0 caught it.** The `type` enum is `mtb` / `kite`;
`Mountain Bike` / `Kite Surf` are only the `<option>` display labels. Writing the labels would
have been rejected by `sessions/$id` validate on all 19 rows.

Prose authored in Claude.ai in the E1–E8 reconcile register (Dear Diary, Ken and the Rebels —
explicitly *not* the folly Chronicler voice, which is a different character governed by a
different skill). Diff, seed page, and write executed in Claude Code. Seeding used a throwaway
`seed-missing-activities.html` (read-live → preview → explicit commit; idempotent on
(`date`, discipline); pushed keys surfaced as a revert list), removed in this same close-out.
Re-running the diff after the write reads 19 SKIP / 0 ADD.

Rollback points: `backups/ridetracker-rtdb-2026-08-18.json` (pre-write, 13 rows) and
`backups/ridetracker-rtdb-2026-08-19.json` (new baseline, 32 rows). Both gitignored; the
cold-storage copy to `G:/rtdb-backups/` is Robert's step.

**Ticketed, not fixed (pre-existing):** `index.html` wraps `getDatabase()` in a `try/catch`
that falls back to localStorage. If the database URL ever fails to resolve, the app silently
stops persisting instead of erroring. The seed page sidestepped this by pinning `databaseURL`
explicitly, since the app's own `firebaseConfig` omits it.

---

## [2026-06-26] — App-level history begins here [COMPLETED]

This per-app CHANGELOG is established as the home for ride-tracker's detailed history going
forward. Earlier app-level entries remain in the root `change_log.md` and are not retrofitted
here. New app-scoped entries are recorded below from this date on.

---
