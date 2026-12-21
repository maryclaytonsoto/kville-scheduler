# STATUS — current work state and handoff notes

Last updated: 2026-12-20. Read this alongside CLAUDE.md before doing any work.

## 2026-12-20: 2027 season update (index.html only)

Backup of the previous app: `kville-scheduler-backup-2026-12-20.html`.

- Season data: `SEASON_2027` replaces the old phase constants (`PHASES` is now derived from it). Phase follows the 2027 dates by default (`settings.phaseMode: 'auto'`); the admin can override (`'manual'` + `currentPhase`).
- Night hours: `isNightMinute` (Sun-Thu nights 1:00-7:00 AM, Fri-Sat 2:30-7:00 AM). Block headcount = `requiredForSlot` (highest need inside the 2-hour block). `settings.nightStartHour/nightEndHour` are no longer used.
- Grace: game grace is built from `settings.seasonGames` (defaults to `GAMES_2027`); admin grace (`settings.gracePeriods`) feeds `customGrace`. `syncSeasonState(settings)` runs on every App render. Fully covered blocks are locked; partly covered blocks need the headcount for the rest of the block.
- New views: Calendar, Rules (with Confirm tags). New admin section: Night pairs (`settings.nightPairs`, member ids). Generator uses `pickForBlock`; "Whole Season" button added.
- No storage keys renamed. Python package (`kville/`) NOT updated: its night window and phase constants are now out of sync with index.html.
- The 30-minute conversion below is still not started. `requiredForSlot(start, slotHours)` already takes a block length, so it can be reused there.

## Recently completed (uncommitted, in working tree)

A full audit + revision pass, verified (Python tests 28/28; app confirmed rendering in Chrome):

- **Security**: Admin PIN now enforced (gate in `AdminPanel`, PIN field in Phase & Rules); Firebase security rules documented in README.md, replacing all "test mode" instructions (in-app Sync panel too).
- **Bugs**: `formatHour` midnight wrap (10 PM shift end showed "12 PM"); `resetAll` now clears availability and preserves groupCode/adminPin; group-code collision guard on create; ESPN/bulk game import dedupe; CLI weekday off-by-one (`DAYS` is now Mon-first to match `datetime.weekday()`); live-scheduling toggle knob missing `left-0`; night window supports wrap past midnight.
- **Concurrency**: `useGroupSync` returns a third element `setChild(childKey, value|null)` that writes one child key to Firebase instead of the whole object. Availability (per member), schedule (per slot), and trades (per trade) use it — 12 simultaneous users no longer clobber each other.
- **Quality**: production React builds; `downscalePhoto` (~320px JPEG) before storing avatars; `.gitignore` added; CLAUDE.md doc drift fixed; alt/aria fixes; CLI input validation.
- **New**: `ACTIVITY_LOG_DESIGN.md` — complete implementation spec for a planned activity feed. Do NOT implement unless asked; follow that doc exactly when asked.
- Time-range sublabels added to both grid time columns (will be replaced by the 30-minute conversion below).

## IN PROGRESS: convert scheduling from 2-hour to 30-minute slots

No code written yet. User decisions (locked): availability input at full 30-minute granularity (48 rows/day) with mouse drag-to-paint (tap-to-cycle stays for touch); NO stint/adjacency preference in the generator (pure green-first, then yellow, fewest-hours ordering); schedule view also 30-minute rows, compact.

Agreed design:

1. **Slot keys**: `YYYY-MM-DD-HH-MM` (e.g. `2026-01-19-08-30`). `parseSlotKey` treats legacy 4-part keys as minute 0 (`+(p[4]||0)`); returns `{year,month,day,hour,minute,date}` with minutes in the Date.
2. **Constants (index.html)**: `SLOT_MINUTES=30`; `DAY_SLOTS` = 48 `{h,m}` objects; remove all functional uses of `SLOT_HOURS`, then delete it.
3. **Night window at half-hour resolution**: replace `getNightHours` with `isNightSlot(hour, minute, settings)` comparing `h+m/60` against fractional `nightStartHour`/`nightEndHour`, supporting wrap past midnight. DEFAULT_SETTINGS: `nightStartHour: 2.5`, `nightEndHour: 7` (official 2:30–7 AM now exactly representable — update the AdminPanel copy). AdminPanel night selects: 48 half-hour options with fractional values.
4. **Helpers**: `formatTime(h,m)` ("1:30 PM" / "1 PM" when m=0; wraps h%24); keep `formatHour(h)=formatTime(h,0)`; `slotEndHM(h,m)` adds SLOT_MINUTES; `fmtH(hours)` renders 7.5 vs 8; `getCurrentSlotKey` floors to 30 min; `isGracePeriod(date,h,m,...)` with 30-min span; `getTotalHours`/`getAllHours` count `SLOT_MINUTES/60` per slot; `getRequiredCount(h,m,phase,settings)`.
5. **Generator + `applyDynamicReschedule`**: iterate `DAY_SLOTS`; `runningHours += 0.5`.
6. **Views**:
   - AvailabilityGrid: 48 rows, cell height ~h-6; hour label bold on :00 rows, subdued ":30" on half rows (replaces the range sublabels); drag-to-paint via `mousedown` (compute cycled state, store in a ref), `mouseenter` applies it, window `mouseup` clears; `setWeekAll` iterates DAY_SLOTS.
   - ScheduleView: 48 compact rows; clear-week loops DAY_SLOTS; editor header uses formatTime range.
   - Dashboard: current slot uses hour+minute everywhere (required count, grace, night, header range); upcoming loop steps 30 min over 48 h (≤96 iterations, cap 8 results); hours cards use fmtH.
   - TradeBoard / MyProfile: all slot displays `formatTime(hour,minute)`; profile week summary iterates DAY_SLOTS with slim rows. MemberRoster: fmtH.
7. **Python mirror** (`kville/models.py`, `scheduler.py`, `grace.py`, `kville_schedule.py`): `SLOT_MINUTES`/`SLOT_TIMES` list of (h,m); `slot_key(date, hour, minute=0)` 5-part; `parse_slot_key` legacy-tolerant; night window floats 2.5–7 with `is_night_slot(hour, minute=0)`; 0.5 h per slot; CLI `fmt_slot`/`cmd_show` loop SLOT_TIMES. Rewrite `tests/test_scheduler.py` expectations; all must pass.
8. **Docs**: update the CLAUDE.md key-constants table (SLOT_MINUTES, key format, night floats) and any "2-hour" references in README/CLAUDE.md/in-app copy. Note in the summary that legacy 4-part keys map only to :00 slots (acceptable — groups are fresh).

## Verification workflow (sandbox quirks)

- PyPI/npm unreachable: run tests by stubbing `sys.modules['pytest']` and invoking test-class methods via `inspect`; exercise the CLI in a `/tmp` copy of the repo so `data/` isn't touched.
- Browser check: the Claude Chrome extension can see but NOT navigate `file://` pages. The user drives (opens/refreshes the tab, clicks); watch via `mcp__computer-use__screenshot` (Chrome granted read-tier).

## Pending user actions (remind them)

1. Update Firebase console rules for the live `kville-2026` project per README's "Security rules" section — it is currently in test mode: world-readable/writable and will expire ~30 days after creation, silently breaking sync.
2. Push to GitHub so Netlify redeploys (live site still runs the pre-audit build).
