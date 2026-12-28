# Changelog

## 7.3.2 - 2026-12-28

### Changed
- Updated Paper API to `26.4.1.build.93-beta` (compile and test dependency; only BETA builds available for 26.4.1 so far).
- Bumped `plugin.yml` `api-version` and `runServer` `minecraftVersion` to `26.4.1`.
- Updated run-paper to `3.2.0`, Checkstyle to `14.6.0`, and Gradle wrapper to `9.9.4`.
- Updated release configuration and compatibility documentation to Paper `26.4.1+`.
- Bumped plugin version to 7.3.2.

## 7.3.1 - 2026-11-27

### Added
- Backpack storage format v3: items persist as Base64 NBT via `ItemStack.serializeItemsAsBytes` (legacy `slotN` YAML still loads).
- `backpack.disabled-worlds` accepts namespaced keys (`minecraft:world_nether`) as well as plain world names.
- Config GUI slots are labeled; team invite rejection message when a non-owner invites.

### Fixed
- Player quit no longer throws `IllegalArgumentException: duplicate element` from `unloadQuitBackpacks` when a player owns their backpack and therefore resolves to their own UUID.
- Corrupt backpack YAML is quarantined instead of treated as empty and overwritten.
- Async join preload uses `putIfAbsent` so it cannot replace a live backpack with stale disk state.
- Completed older async saves no longer lower the monotonic save sequence.
- Owner death with `keep-on-death: false` no longer wipes multi-member team backpacks.
- Active share sessions are retargeted when team backpack ownership transfers.
- Admin GUI keeps a per-viewer known-backpack list so concurrent admins do not clash.
- Only the team owner can invite players.

### Changed
- Paper API bumped to `26.3.build.249-stable`.
- Config GUI uses `ItemStack.of` / `editMeta`; open sound uses the player as emitter.
- Update-checker log messages are English to match the rest of the plugin logs.
- Plain Gradle jar uses classifier `plain`; `build` depends on `shadowJar`. Release CI uses `gradle/actions/setup-gradle`.

## 7.3.0 - 2026-11-10

### Added
- Configurable permission-based backpack size tiers; the largest granted tier determines the backpack size, shared backpacks use their owner's permissions, and the active size is stored with backpack data.

### Changed
- Updated the Paper API to `26.3.build.248-stable`, Gson to `2.15.0`, SpotBugs Gradle plugin/tool to `6.5.13`/`4.10.5`, Checkstyle to `14.4.0`, and Gradle wrapper to `9.9.1`.
- Bumped plugin version to 7.3.0.

## 7.2.1 - 2026-10-17

### Changed
- Updated the Paper API to `26.3.build.200-stable` (compile and test dependency; `runServer` stays on `26.3`) and bumped the Gradle wrapper from `9.8.0` to `9.8.1`.
- Bumped plugin version to 7.2.1 and corrected the compatibility documentation to Paper 26.3 (`CLAUDE.md`).

### Fixed
- Item loss when the backpack GUI was rebuilt (resize) before the backpack was cached: the stored file is now loaded first instead of saving a fresh empty inventory over it.
- `/backpackadmin clear <player>` and `/backpackshare <player>` now use the backpack the player actually owns (team backpack yes, temporary shares no); the clear message names the owner that was really cleared.
- Team backpacks now move to the successor when the team owner leaves (views closed, files rekeyed; an existing successor file is kept as `.bak`) instead of staying on the leaving player's UUID.
- Admin edit views track a per-owner revision and discard stale changes on close (close saves, resizes, death clears, admin clears); the conflict message names the affected owner.
- Join preload and on-demand load share one install path: overflow sidecars are drained in both cases, items from removed slots are recovered instead of dropped, and unreadable files fall back to the blocking load.
- Overflow sidecars are written atomically, unreadable sidecars are preserved as `.corrupt-<timestamp>` instead of deleted, and restored overflow is persisted before the sidecar is dropped.
- `teams.yml` falls back to `teams.yml.bak` when the main file is unreadable; a corrupt file is quarantined instead of overwriting the last good backup, and saves are atomic.
- Quit autosaves are only skipped when the previous save finished and nothing was reopened; opening the backpack clears the dedup marker so later changes within the 2 s window still reach disk.
- Open backpack views (and the config GUI) are closed when the usage policy becomes stricter through a reload or the disable command.
- Team join feedback: the inviter now gets a dedicated "joined your team" message (`team-member-joined`) instead of the joiner text, and invitations survive a failed join (team full) so they can be retried.
- Classic mode also hides `/backpackreload` and `/backpackadmin` as documented; `/invite` and `/team accept` re-check `team.enabled` after live reloads (new `team-disabled` message).
- Admin snapshots are created inside the async save (collision-free, off the main thread, failures logged); the audit log is written as UTF-8.
- Backpack, overflow and team files carry a `version: 1` format marker for future migrations.

### Performance
- Backpack loading no longer performs disk I/O inside map computations, and duplicate preloads for solo players are skipped.
- Audit timestamps use a cached formatter, missing message keys are warned once per reload, and admin list paging reuses the scan of the opened list instead of rescanning per page.

### Refactored
- Modern API shortcuts: `ItemStack#isEmpty()`, `Inventory#clear()`, `PersistentDataType.BOOLEAN`.

### Verification
- `./gradlew build` (compilation, JUnit tests, Checkstyle, SpotBugs) passes after every change; new/updated tests cover team successor reporting and the `teams.yml` backup fallback.

## 7.2 - 2026-10-03

### Changed
- Updated Paper to `26.3.build.143-beta` (compile and test dependency, latest BETA build 143 from 2026-10-02) and `runServer` to `26.3` (`api-version: 26.3` unchanged).
- Synced with `origin/beta` (already merged upstream): JUnit Jupiter `5.10.0` → `6.1.3`, JUnit Platform Launcher `1.10.0` → `6.1.3`, SpotBugs plugin `6.5.10` → `6.5.11`, `actions/setup-java` → `v6` and `actions/checkout` → `v7` in the release workflow.
- Merged open Dependabot PRs: `actions/checkout` `v4` → `v7`, `actions/setup-java` `v4` → `v6` and `gradle/actions` (`wrapper-validation`, `setup-gradle`) `v4` → `v6` in the build workflow.
- Bumped `com.google.code.gson:gson` from `2.11.0` to `2.14.0` (matches the Paper API dependency).
- Bumped Gradle wrapper from `9.7.1` to `9.8.0` (`gradle-wrapper.jar`, `gradle-wrapper.properties`, `gradlew.bat`).
- Bumped plugin version to 7.2.

### Fixed
- Hardened message handling: `deserialize` no longer throws on null or malformed MiniMessage (falls back to empty/plain text), unknown lang keys are logged instead of failing silently, and legacy `messages` migration no longer deletes unmigrated sections.
- Invalid `backpack.size` values are rejected at load/reload with a warning and fall back to 27 instead of crashing inventory creation; blank `backpack.name` falls back to the default.
- Update checker no longer dies silently on non-JSON GitHub responses and compares pre-release versions (`-beta`, `-SNAPSHOT`, `-pre-2`) correctly.
- Overflow sidecars merge instead of overwriting and are restored on load; resize hands items to the backpack owner (or the sidecar when offline) and closes stale admin views; admin saves with a changed size are discarded instead of partially written.
- Death-clears can no longer be undone by an in-flight close-save and shutdown saves win over pending async writes (per-owner write sequences); leftover `.yml.tmp` files are cleaned up on start.
- `teams.yml` is written atomically with a `.bak` backup; a single bad UUID no longer discards a whole team.
- Usage policy (`backpacks-enabled`, `disabled-worlds`, `allow-in-creative`) is enforced on open and re-checked on world/game-mode change; `/team accept` no longer pulls members out of other teams; `/backpackshare` rejects self-shares and clamps durations.
- Team state is thread-safe (concurrent maps, snapshot reads, atomic capped joins); `pendingInvites` no longer risks `ConcurrentModificationException`.
- Classic mode now also hides `/backpackconfig` and `/backpackshare` as documented; disabled reload/config/sharing report a dedicated message; `/backpackadmin clear` works from console; implemented the documented `backpack-full` message (sent when overflow remains); `plugin.yml` lists all commands; player names are cached with join-time refresh.
- New tests: `TeamRegistry` (moves, succession, caps, snapshot isolation), `TeamStorage` (round-trip, corrupt entries), `Messages.deserialize`, `PluginSettings` sanitizers and `UpdateChecker` edge cases.
- The backpack name is now entered through a Paper dialog text input instead of resetting to the default; blank input is rejected with a dedicated message.
- Message placeholders resolve through MiniMessage `TagResolver`, so player names containing `<...>` can no longer inject formatting; legacy `§` templates behave as before.
- Code modernization: pattern-matching `instanceof`, arrow `switch`, `removeIf`, `String.join`, streams and `.formatted()` logging; `TeamRegistry.membersOf` returns an empty set instead of null.

### Verification
- `./gradlew build --no-daemon` passes after every update: compilation, JUnit tests, Checkstyle and SpotBugs.
- Paper API usage verified against the `26.3.build.143-beta` Javadocs; `run-paper` plugin stays at `3.1.0` (latest).

## 7.1 - 2026-09-13

### Changed
- Updated to Paper `26.3-pre-2.build.0-alpha` (`api-version: 26.3`, `runServer: 26.3-pre-2`).
- Updated the compile and test Paper API dependency to `26.3-rc-3.build.1-alpha`.
- Updated stable release configuration and compatibility documentation to Paper 26.3+.
- Bumped plugin version to 7.1.

## 7.0 - 2026-08-22

### Changed (Breaking)
- Commands are now registered through Paper's Brigadier lifecycle API (`BasicCommand`); the `commands:` section was removed from plugin.yml. Paper 26.2+ is required — Spigot/Bukkit servers are no longer supported.
- Command visibility flags (`classic-mode`, `show-team-commands`, `show-admin-commands`) apply at registration time; changing them requires a server restart.
- Update checker semantics: `update-checker.notify-chat` is the master switch for chat notifications, `update-checker.notify-ops` only controls whether operators without the admin permission receive them.
- `live-config-reload=false` now disables `/backpackreload`.
- Player-facing messages and inventory titles are sent as Adventure components; legacy `§` color codes in existing configs keep working via `LegacyComponentSerializer`.

### Added
- Tab completion: player names for `/invite` and `/backpackshare`, plus `accept` and `gui` subcommand suggestions.
- Admin GUI pagination (45 entries per page) with previous/next buttons and a page info item.
- Team invites expire after 5 minutes with a dedicated message when accepting too late.
- New configurable messages: `backpack-full`, `resize-no-space`, `team-invite-expired`, `admin-gui-disabled`, `players-only`, `gui-default-backpack-name`.

### Fixed
- Fixed silent item loss when shrinking the backpack: items from removed slots move to the player inventory; the resize aborts safely if there is not enough space.
- Fixed drag events bypassing the click cancellation of preview views, the config GUI and the admin list.
- Fixed a death wiping the whole shared team or temporarily shared backpack when `backpack.keep-on-death` was disabled; only personally owned backpacks are cleared now.
- Fixed team owner succession being random (HashSet order); the member with the lowest UUID now takes over deterministically.
- `/team accept` no longer loses the accepting player: when the inviter had no team yet, the created team previously contained only the inviter while the accepting player stayed teamless.
- The team size limit (`team.max-size`) is re-checked when an invite is accepted; accepting after the team filled up no longer exceeds the cap and reports `team-full` instead.
- Fixed a race where a quick reconnect after quitting could serve stale backpack data: the cached inventory was evicted while its quit-time save write was still in flight. Cache eviction is now chained onto write completion, and the recent-save deduplication marker is only recorded after the inventory-close save actually finished.
- Console and other non-player senders running player-only commands now receive the dedicated `players-only` message instead of being told they lack permission.
- Removed the custom shift-click handler that duplicated vanilla behavior and risked item duplication; backpack views rely on vanilla inventory behavior.
- The documented `admin.enable-gui` option is now honored; `/backpackadmin gui` reports when it is disabled instead of doing nothing.
- `clearBackpack` uses the inventory's real size instead of the configured size, which could mismatch after size changes.
- Null-safe inviter names in team info output.

### Performance & Internals
- O(1) team ownership lookups through a new `TeamRegistry` reverse index; duplicated owner-search code unified between classes.
- Quit-time autosave no longer performs main-thread disk I/O (snapshot is taken synchronously, written asynchronously); shutdown saves stay synchronous by design.
- Audit log writes asynchronously with 5 MB rotation to `backpack-audit.log.old`.
- Replaced the unbounded per-owner save-lock map with a single IO lock, which also prevents interleaved temp-file writes.
- Admin GUI stores owner UUIDs in the item's PersistentDataContainer instead of parsing lore text; only clicks inside the admin list are processed.
- Inventory holders now return their actual inventory instead of null (`InventoryHolder` contract).
- Localized messaging centralized in a new `Messages` class; hardcoded DE/EN ternaries replaced with config message keys.
- The config GUI "Change Name" reset uses the `gui-default-backpack-name` lang key; known-backpack listing explicitly excludes `*.overflow.yml` sidecar files.
- `BackpackManager` fields `plugin`, `dataFolder` and `teamRegistry` are final; a failure to create the backpacks data folder is logged as a warning.
- Removed dead code (`leaveTeam`, `giveItemToAll`, `setBackpacksEnabled`, `isInTeam`), manager config fields that were never read and the unused locale plumbing (`Locale` field/parameter in `BackpackManager`, `locale()` accessor in `PluginSettings`); `BackpackManager` constructor shrunk accordingly.
- Removed the unused `mockito-core` test dependency and the unused `share-usage` / `invite-usage` lang keys.
- Update checker uses `java.net.http.HttpClient`, `getPluginMeta()` and Gson; `isNewerVersion` is package-private static and its test exercises the real method instead of a duplicated copy of the logic. The org.json dependency was removed because it was never included in the shaded jar (runtime NoClassDefFoundError risk).
- Obsolete mockito-inline test dependency removed; plugin.yml version is now derived from the Gradle project version and its description no longer mentions the non-existent "admin insert" feature.
- New message key: `players-only` (en/de).

### Verification
- `./gradlew clean check` passes: compilation, JUnit tests, Checkstyle and SpotBugs.
- Command API usage verified against the Paper 26.3 Javadocs (`ArgumentTypes.player()`, Brigadier lifecycle registration, Folia-style schedulers).

## 6.0 - 2026-08-20

### Added
- Added typed inventory holders for personal backpacks, admin views, preview mode, configuration GUIs, and the admin overview.
- Added persistent team storage in `teams.yml`, including loading on startup and saving on shutdown and team changes.
- Added team owner transfer when the current owner leaves.
- Added support for adding players to an existing team and enforcement of the configured maximum team size.
- Added automatic backpack saving when a player quits.
- Added configurable death handling: backpack contents are cleared when `backpack.keep-on-death` is disabled.
- Added command permission checks for backpack, configuration, reload, team, sharing, and admin commands.

### Changed
- Backpack and admin inventories are now identified by their holder type instead of display-title text.
- Preview inventories are now tied to the specific inventory view and cannot be modified or saved accidentally.
- Backpack saves now create a Main-thread snapshot before asynchronous file work begins.
- Backpack files are written through a temporary file and atomically replaced where supported.
- Per-backpack write locks prevent concurrent saves from overwriting each other.
- Sharing now validates its duration and rejects invalid values or durations longer than seven days.
- Creative-mode access, configuration GUI access, and sharing now honor their respective configuration options.
- The GitHub update checker now uses structured JSON parsing, HTTP status validation, a User-Agent, and proper reader handling.
- README compatibility information now reflects the Paper 26.2 target platform instead of claiming Bukkit/Spigot support.

### Fixed
- Fixed team members being assigned their personal backpack instead of the shared team backpack after loading or owner transfer.
- Fixed preview-mode changes being persisted when the admin closed the inventory.
- Fixed asynchronous save tasks reading mutable Bukkit inventories directly.
- Fixed the previously empty `BackpackManager` owner-resolution test.

### Verification
- `./gradlew.bat clean check` passes successfully.
- Checkstyle, SpotBugs, compilation, and the JUnit test suite pass successfully.

## 5.0 - 2026-08-17
- Bumped plugin version to 5.0
- Added unit tests for SharedSession, UpdateChecker, and BackpackManager
- Added JUnit 5 (5.10.0) and Mockito (5.0.0) test dependencies with JUnit Platform launcher
- Made BackpackManager's sharedSessions field package-private for test access
- Added release workflow (from lock-end stuff) with config (.github/release-config.yml) and template (.github/RELEASE_TEMPLATE.md)
- Added UpdateChecker for GitHub release notifications (checks SimpleBackpack/releases/latest)
- Added update-checker section to config.yml (notify-ops, notify-chat)
- Added CLAUDE.md to .gitignore to exclude from repository
- Fixed build.gradle SpotBugs configuration (using Effort.MAX and Confidence.LOW enums)
- Added testImplementation for paper-api to enable Bukkit mocking in tests
- Fixed deprecation warnings and import issues in test and main source
- Removed der plan file (was empty and not needed)
- CI: GitHub Actions workflow to build on push/PR (updated to use actions/checkout@v7, setup-java@v5)
- Updated run-paper plugin to version 3.1.0
- Updated shadowJar, checkstyle, and spotbugs plugins to latest compatible versions
- Updated dependencies: org.json:json to 20260814, bstats-bukkit to 3.2.1
- Implemented proper error handling and logging in UpdateChecker
- Ensured build passes all checks (compile, test, jar, shadowJar, checkstyle, spotbugs)

## 4.0 - 2025-12-07
- Bumped plugin version to 4.0
- Compiled against Paper API 1.21.10
- Added Admin GUI (`/backpackadmin gui`) and admin preview mode
- Added `/backpackshare` for temporary sharing of backpacks
- Implemented audit logging (`backpack-audit.log`)
- Added automatic admin snapshots (`admin.auto-snapshot`) before admin edits
- Added feature flags in `config.yml` for admin GUI and sharing
- CI: GitHub Actions workflow to build on push/PR