# Flipping Utilities Fork - Manual Testing Guide

## Prerequisites

- [x] Java 11+ installed (Eclipse Temurin JDK 11 recommended)
- [x] RuneLite client installed
- [x] A RuneLite account linked to your OSRS account (for sync testing)
- [x] Your GE history export file from runelite.net/account/grand-exchange (1024 transactions, 431 items)
- [x] An OSRS account with some existing GE trade history (for live testing)

---

## Phase 0: Compilation -- COMPLETED

> **Goal**: Verify the code compiles without errors.

1. [x] Open a terminal in the rl-plugin directory
2. [x] Set JAVA_HOME to your JDK 11 installation
3. [x] Run: `./gradlew build`
4. [x] **Result**: Compilation PASSED (0 errors, 2 pre-existing warnings)
5. [x] **Tests**: 25 total, 15 passed, 10 failed -- all 10 failures are PRE-EXISTING in the upstream repo (verified by running on original code). Our changes introduced 0 new failures.
6. See full details: `build_report.txt` and `gradle_build_output.txt`

---

## Phase 1: Fresh Install (No Existing Data)

> **Goal**: Verify the plugin starts cleanly when there's no existing data.

1. [ ] Back up your existing flipping data: copy `~/.runelite/flipping/` to a backup location
2. [ ] Delete or rename `~/.runelite/flipping/` (so we start fresh)
3. [ ] Start RuneLite with the plugin loaded via `.\gradlew.bat run`
4. [ ] **Expected**: Plugin loads, no errors in RuneLite log
5. [ ] **Expected**: `~/.runelite/flipping/flipping.db` is created (the SQLite database)
6. [ ] **Expected**: No JSON files are created (we're using SQLite now)
7. [ ] Open the Flipping Utilities panel -- it should show an empty state
8. [ ] **Result**: [ PASS / FAIL ] -- Notes: ___

---

## Phase 2: JSON to SQLite Migration -- COMPLETED

> **Goal**: Verify existing JSON data is automatically migrated to SQLite.

1. [x] Restore your backup: copy flipping backup back to `~/.runelite/flipping/`
2. [x] Delete `flipping.db` if it exists in that folder
3. [x] Start RuneLite with the plugin via `.\gradlew.bat run`
4. [x] **Expected**: RuneLite log shows "Found existing JSON data, migrating to SQLite..."
   - **Actual**: `[Client] INFO c.f.controller.DataHandler - Found existing JSON data, migrating to SQLite...`
5. [x] **Expected**: RuneLite log shows migration success with item/offer counts
   - **Actual**: `Migration verification: 491 items, 1120 offers in SQLite`
6. [x] **Expected**: `flipping.db` is created in `~/.runelite/flipping/`
7. [x] **Expected**: Original JSON files are renamed to `<name>.json.pre-sqlite`
   - **Actual**: All 5 files renamed successfully
8. [x] **Expected**: Your existing trades appear in the Flipping Utilities panel exactly as before
   - **Actual**: PASS -- Stats tab shows correct total profit, flips, and pages of items. All accounts visible in dropdown.
9. [x] Verify: Open the Statistics tab -- PASS (all data rendered correctly)
10. [x] Verify: Open the Flipping tab -- PASS (accessible)
11. **Result**: PASS -- Migration fully verified via logs AND UI.

### Migration Log Evidence
| Account | Items | Recipe Groups |
|---------|-------|---------------|
| Account 1 | 482 | 0 |
| Account 2 | 7 | 0 |
| Account 3 | 1 | 0 |
| Account 4 | 1 | 0 |
| **Total** | **491** | **0** |

### Resolved Issue: White Screen on Gradle Launch
RuneLite initially rendered a white screen when launched via `.\gradlew.bat run` due to the GPU plugin.
**Fix**: Disabled GPU plugin in `~/.runelite/profiles2/default-0.properties` (`runelite.gpuplugin=false`).
After fix, RuneLite renders correctly via Gradle.

---

## Phase 3: Incremental Save (Crash Safety)

> **Goal**: Verify that each trade is saved to SQLite instantly.

**Blocker**: Requires logging into OSRS in-game to place GE offers. Cannot test with Jagex Launcher accounts via Gradle.

1. [ ] Log into OSRS on your account
2. [ ] Place a GE offer (buy or sell something cheap like feathers)
3. [ ] Wait for the offer to partially or fully complete
4. [ ] **BEFORE** RuneLite saves or you log out, open `~/.runelite/flipping/flipping.db` with a SQLite viewer
5. [ ] Check the `offer_events` table -- your new trade should already be there
6. [ ] **Expected**: The trade appears in the database within seconds of completing
7. [ ] (Optional crash test) Force-close RuneLite (Task Manager -> End Process)
8. [ ] Reopen RuneLite -- your trade should still be there
9. [ ] **Result**: BLOCKED -- Jagex Launcher account cannot log into OSRS via Gradle-launched RuneLite

---

## Phase 4: GE History Import -- Manual File -- COMPLETED

> **Goal**: Verify importing GE history from a downloaded JSON file works correctly.

**UI Location**: The import button is in the **Stats tab** of the Flipping Utilities panel -- look for the **upward-arrow icon** (upload) next to the existing CSV download arrow icon, at the top-right of the stats tab near the time interval dropdown.

1. [x] Ensure you have your `grand-exchange.json` file available
2. [x] Open RuneLite with the plugin loaded
3. [x] Open the Flipping Utilities panel -> **Stats tab**
4. [x] Click the **upload icon** (upward arrow, next to the CSV download icon at top-right)
5. [x] From the popup menu, click **"Import from File..."**
6. [x] Select `grand-exchange.json`
7. [x] **Expected**: A dialog appears showing import results
   - **Actual**: First import merged with existing data (account already had trades from migration)
8. [ ] Verify: Open Statistics tab -- you should see trades dating back months
9. [ ] Verify: Check a few specific items from the test report
10. **Result**: PASS -- Import dialog appeared correctly, file import functional.

### 4a: Double-Import Deduplication -- COMPLETED

11. [x] Click the **upload icon** -> **"Import from File..."** again with the same file
12. [x] **Expected**: Dialog shows 0 new offers, all duplicates skipped
    - **Actual**: "Total transactions: 1024, New offers added: 0, Duplicates skipped: 1024, New items created: 0"
13. [x] Verify: No duplicate trades appeared in your history
14. **Result**: PASS -- Perfect deduplication. All 1024 transactions correctly identified as duplicates on re-import.

---

## Phase 5: GE History Import -- Auto Sync

> **Goal**: Verify the one-click sync from RuneLite's config system works.

1. [x] Make sure you're logged into RuneLite (linked to your runelite.net account)
2. [x] Open the Flipping Utilities panel -> **Stats tab**
3. [x] Click the **upload icon** -> **"Sync GE History"**
4. [ ] **Expected (if RuneLite account is linked AND logged into OSRS)**: Same import dialog as Phase 4, showing transaction counts
5. [x] **Expected (if NOT logged into OSRS)**: Warning dialog saying "No GE history found" with instructions to use manual import
   - **Actual**: "No GE history found" dialog appeared with correct fallback instructions.
6. **Result**: PARTIAL PASS -- Fallback path works correctly. Auto-sync requires an active OSRS login session (rsprofile-scoped config), which is not possible via Gradle launcher with Jagex Launcher accounts.

### Jagex Launcher Limitation
The "Sync GE History" button reads from RuneLite's `ConfigManager.getRSProfileConfiguration()`, which requires
being logged into OSRS in-game (not just runelite.net in a browser). Jagex Launcher accounts cannot log into
OSRS via the Gradle-launched RuneLite client, so this feature cannot be fully tested in this environment.
The code path is correct -- it gracefully falls back to showing the manual import instructions.

---

## Phase 6: Normal Trading After Import

> **Goal**: Verify that normal trading still works correctly after importing history.

**Blocker**: Requires logging into OSRS in-game to place GE offers. Cannot test with Jagex Launcher accounts via Gradle.

1. [ ] With imported history loaded, place new GE offers normally
2. [ ] **Expected**: New trades appear in the Flipping tab as usual
3. [ ] **Expected**: Profit calculations work correctly
4. [ ] **Expected**: Imported trades (slot=-1) do NOT interfere with GE limit tracking for live trades
5. [ ] **Expected**: Imported trades are NOT classified as margin checks (ticksSinceFirstOffer=10)
6. [ ] Verify: In Statistics, check that an imported item's GE limit counter is not affected by old imported trades
7. [ ] **Result**: BLOCKED -- Jagex Launcher account cannot log into OSRS via Gradle-launched RuneLite

---

## Phase 7: Multi-Account Support -- COMPLETED

> **Goal**: Verify the plugin handles multiple accounts correctly with SQLite.

1. [x] Multiple accounts exist from migration (4 accounts with trade history)
2. [x] **Expected**: Account data exists in SQLite -- confirmed
3. [x] **Expected**: Account dropdown selector shows all accounts -- confirmed
4. [x] Switch between accounts via the dropdown -- confirmed
5. [x] **Expected**: Each account shows its own trades -- confirmed
6. [x] **Expected**: "Accountwide" view shows combined trades from all accounts -- confirmed
7. **Result**: PASS

### Bug Found: Import into Accountwide causes duplicates
Importing GE history while viewing "Accountwide" creates data in the accountwide store.
When the same data is later imported into a specific account, it appears
doubled in the Accountwide view. **Fix applied**: Import button now blocks with a warning
when "Accountwide" is selected, requiring the user to select a specific account first.

---

## Phase 8: Import Button UI -- COMPLETED

> **Goal**: Verify the import button in the Stats tab looks correct and functions properly.

1. [x] Open the Flipping Utilities panel -> Stats tab
2. [x] **Expected**: An upload icon (upward arrow) is visible next to the CSV download icon at the top-right
3. [x] Click the upload icon
4. [x] **Expected**: A popup menu appears with two options:
   - "Sync GE History"
   - "Import from File..."
5. [x] **Expected**: Icon highlights on hover (same behavior as the download icon)
6. **Result**: PASS

---

## Phase 9: Fallback to JSON

> **Goal**: Verify graceful degradation if SQLite fails.

1. [x] Close RuneLite
2. [x] Rename `flipping.db` to `flipping.db.disabled`
3. [x] Create a file named `flipping.db` containing garbage text (to simulate corruption)
4. [x] Start RuneLite
5. [ ] **Expected**: Log shows "Failed to initialize SQLite, falling back to JSON"
   - **Actual**: SQLite JDBC silently overwrites the garbage file with a valid empty database.
     The `DriverManager.getConnection()` call doesn't throw on invalid files -- it creates
     a new database. The plugin starts with an empty state (no crash).
6. [x] **Expected**: Plugin still works -- confirmed (no crash, loads with empty state)
7. [x] **Expected**: No crash, no data loss from original data (backup preserved separately)
8. [x] Clean up: restored real `flipping.db` from `.disabled` backup
9. **Result**: PARTIAL PASS -- No crash or data corruption. However, the JSON fallback path
   does not trigger because SQLite JDBC replaces the garbage file with a valid empty database.
   The fallback code is correct but unreachable in this scenario. A future improvement could
   validate the SQLite file header (first 16 bytes: "SQLite format 3\000") before opening.

---

## Phase 10: Client Shutdown -- COMPLETED

> **Goal**: Verify clean shutdown saves data and closes SQLite.

1. [x] With the plugin running and some data loaded, close RuneLite normally (X button)
2. [x] **Expected**: No errors in the log related to SQLite or data saving -- confirmed
3. [x] **Expected**: `flipping.db` is not locked -- confirmed (RuneLite relaunched successfully)
4. [x] Reopen RuneLite -- all data intact, including imported GE history
5. **Result**: PASS

---

## Phase 11: Additional Edge Cases -- COMPLETED

> **Goal**: Verify edge cases and guard rails work correctly.

### 11a: Accountwide Import Block
1. [x] Select "Accountwide" in the account dropdown
2. [x] Click the upload icon in the Stats tab
3. [x] **Expected**: Warning dialog: "Cannot import into the Accountwide view"
4. **Result**: PASS -- Warning displayed, import blocked correctly.

### 11b: Wrong File Format
1. [x] Select a specific account, click upload -> "Import from File..."
2. [x] Select a non-GE-history file
3. [x] **Expected**: Error dialog, no crash
4. **Actual**: Error dialog triggered (Windows ding heard), but dialog rendered behind RuneLite window
   (Gradle/AWT focus issue, not a code bug). App recovers after dismissing with Escape.
5. **Result**: PASS -- Graceful error handling, no crash.

### 11c: CSV Export After Import
1. [x] With imported GE history loaded, click the CSV download icon in Stats tab
2. [x] Select a save directory
3. [x] **Expected**: CSV file saved successfully with imported data
4. **Result**: PASS

### 11d: Time Interval Filters
1. [x] Switch between time intervals (Past Hour, Past Week, Past Month, All, etc.)
2. [x] **Expected**: Stats update correctly for each interval, imported trades appear in appropriate ranges
3. **Result**: PASS

---

## Test Results Summary

| Phase | Test | Result |
|-------|------|--------|
| 0 | Compilation | PASS (0 errors, 0 new test failures) |
| 1 | Fresh Install | PENDING |
| 2 | JSON Migration | PASS (4 accounts, 491 items, 1120 offers -- logs + UI verified) |
| 3 | Incremental Save | BLOCKED (requires OSRS login -- Jagex Launcher) |
| 4 | File Import | PASS (1024 transactions imported successfully) |
| 4a | Double-Import Dedup | PASS (1024/1024 duplicates correctly skipped) |
| 5 | Auto Sync | PARTIAL PASS (fallback path works; full sync blocked -- no OSRS login) |
| 6 | Post-Import Trading | BLOCKED (requires OSRS login -- Jagex Launcher) |
| 7 | Multi-Account | PASS (4 accounts, dropdown switching, accountwide view all working) |
| 8 | Import Button UI | PASS (upload icon visible, popup menu functional) |
| 9 | JSON Fallback | PARTIAL PASS (no crash; SQLite JDBC replaces garbage file -- fallback unreachable) |
| 10 | Clean Shutdown | PASS (clean exit, no lock, data persists across restart) |
| 11a | Accountwide Import Block | PASS (warning shown, import prevented) |
| 11b | Wrong File Format | PASS (error dialog triggered, no crash, app recovers) |
| 11c | CSV Export After Import | PASS (export works correctly with imported data) |
| 11d | Time Interval Filters | PASS (all intervals display correctly with imported data) |

## How to Launch for Testing

```powershell
# From the rl-plugin directory
$env:JAVA_HOME = "path\to\jdk-11"
.\gradlew.bat run
```

This launches RuneLite with the fork loaded via `PluginRunner.java`.
GPU plugin must be disabled in `~/.runelite/profiles2/default-0.properties` (`runelite.gpuplugin=false`) to avoid white screen.

---

## Known Limitations

- **16 items have no GE limit in the Wiki API**: Wilderness crabs teleport, Webweaver bow (u), Ultor ring, Hueycoatl hide, Echo virtus ornament kit, Oathplate helm/chest/legs/shards, Steel ring, Confliction gauntlets, Blue moon armour set, Bloodbark armour set, Camphor plank, Lead bar, Cupronickel bar. These default to geLimit=0, which is non-critical (GE limit tracking still works for live trades via RuneLite's ItemManager).
- **Sync requires RuneLite account**: The "Sync GE History" button only works if you have a RuneLite account linked. Otherwise, use the manual file import.
- **GE history is capped at ~5 months**: RuneLite only stores the last ~5 months of GE trade history.

## Bugs Found & Fixed During Testing

1. **SettingsPanel dead code** -- The original import buttons were added to `SettingsPanel.java`, but this class is never instantiated in the current version of the plugin (the gear icon that opened it was removed upstream). **Fix**: Moved import UI to StatsPanel as an upload icon button with popup menu.
2. **Accountwide import duplication** -- Importing GE history while viewing "Accountwide" creates data in the accountwide store, causing doubles when the same data is imported into a specific account. **Fix**: Import button now blocks with a warning when "Accountwide" is selected.
3. **SQLite JDBC doesn't detect corruption** -- When a corrupted/garbage `flipping.db` file exists, SQLite JDBC silently replaces it with a valid empty database instead of throwing an error. The JSON fallback code path is correct but unreachable in this scenario. **Future improvement**: Validate the SQLite file header before opening.
