# Changelog

All notable changes to `gamekit-rs` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.0] - 2026-12-10

### Changed

- Require doom-fish-utils 0.5.

### Fixed

- Guard `gkNextUICallbackToken` with `NSLock` in `MatchmakerUI.swift` and replace the shared `ISO8601DateFormatter` global with per-call formatters.
- Mark the lock-protected `GKAuthHub` `@unchecked Sendable` and annotate `gkNextMatchToken` with `nonisolated(unsafe)`.

## [0.9.3] - 2026-12-02

### Fixed

- The README tells how to build a binary for macOS 12.0. The Swift bridge uses Swift concurrency to sequence GameKit operations and cancel timed-out tasks. With the default targets, macOS 11.0 on Apple silicon and macOS 10.12 on `x86_64`, the binary loads `libswift_Concurrency` through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries. The build script still searches it for the static Swift compatibility libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.9.2] - 2026-10-26

### Fixed

- Remove a redundant clone from the Swift build script.

## [0.9.1] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.

## [0.9.0] - 2026-09-24

### Security

- Synchronous calls copy their strings and bytes and retain the objects they
  need before starting the Swift task, and the 30-second timeout now cancels
  that task. A timed-out call used to keep running and read memory Rust had
  already freed, so turn-based calls could upload freed bytes as match data.
  The async thunks read their C strings after Rust had dropped them.
- `AuthObserver`, `MatchDelegate`, `LocalPlayerListener`, the matchmaking
  view-controller delegates, the Game Center view handler and the
  invite-recipient response handler keep their closures in a
  `doom_fish_utils` `CallbackContext` that the Swift side retains. Dropping a
  guard no longer frees a closure `GameKit` is still calling, and dropping or
  replacing one guard no longer clears a handler installed by another.
- Matchmaking view controllers, the Game Center view and dialog dismissal run
  on the main thread only. They used to be created and driven from a
  background task, and their Rust wrappers were `Send`.

### Fixed

- Synchronous calls made on the main thread, where `GameKit` delivers their
  results, return `GameKitError::WrongThread` at once instead of blocking for
  30 seconds and then timing out.
- `AccessPoint::trigger` and `trigger_state` return immediately instead of
  blocking until Game Center closed and then reporting a timeout.
- Friend and player lookups, including match requests with recipients,
  return `GameKitError::Unavailable` when the process has no bundle
  identifier instead of aborting on a `GameKit` exception.
- The sign-in view controller that `GameKit` passes to the authenticate
  handler is kept instead of discarded, so signed-out players can sign in.
- A second `AuthObserver` no longer replaces the first, and dropping an
  observer no longer strands a pending `authenticate()`.
- The Swift bridge is built for macOS 12.0, as the README states. build.rs
  forced a macOS 26.0 target whenever the macOS 26 SDK was present; the
  game-activity listener method is now installed at run time and decodes
  activities only on macOS 26.
- COVERAGE_AUDIT counts `GKConnectionState` and `GKTransportType` as gaps and
  `GKScore` and `GKNotificationBanner` as wrapped instead of listing all four
  as exempt (65 verified, 2 gaps, 34 exempt).

### Changed

- **Breaking:** `GameKitError` has a new `WrongThread` variant.
- **Breaking:** `MatchmakerViewController`, `TurnBasedMatchmakerViewController`,
  `MatchmakerViewControllerDelegate`,
  `TurnBasedMatchmakerViewControllerDelegate` and
  `GameCenterControllerDelegate` are no longer `Send`. Creating or presenting
  a matchmaking view controller, adding players, updating a hosted player,
  presenting the Game Center view and dismissing a dialog return
  `GameKitError::WrongThread` off the main thread.
- **Breaking:** matchmaking view controllers refuse requests with
  `recipient_ids` (`GameKitError::Unavailable`) because `GameKit` cannot
  resolve recipients on the main thread, and `set_hosted_player_connected`
  accepts only players the controller has reported
  (`GameKitError::NotFound` otherwise).
- **Breaking:** `AccessPoint::trigger` and `trigger_state` no longer wait for
  Game Center to close.
- Requires `doom-fish-utils` `>=0.4.1, <0.5`; `rust-version` is 1.82.

### Added

- `AccessPoint::trigger_target` with `AccessPointTrigger`, covering all
  thirteen `GKAccessPoint` trigger variants and an optional completion.
  Targets from macOS 15, 26 and 26.2 return `GameKitError::Unavailable` on
  older systems.
- `LocalPlayer::sign_in_view_controller()` and `SignInViewController`.

## [0.8.11] - 2026-06-06

- Hardened the FFI: fixed delegate use-after-frees, consolidated retain/release, and guarded match-data slices against null pointers and panics.

## [0.8.10] - 2026-05-20

- Migrated local `take_string` body to call `doom_fish_utils::ffi_string::take_owned_cstring_c`. Centralises the duplicated FFI take-string pattern fleet-wide. No public API change.

## [0.8.9] - 2026-05-20

- Phase 32 completeness + async sweep.
- Added `ChallengeDefinition::load_image_data()` plus async wrappers for achievement descriptions/reset and leaderboard-set / challenge-definition image loading.
- Refreshed the coverage docs against `MacOSX26.5.sdk`.

## [0.8.8] - 2026-05-20

- Clippy hygiene sweep: cleared all `-D warnings` lints across the crate. No public API change.

## [0.8.7] - 2026-05-20

- Widen `doom-fish-utils` dependency bound to `<0.4` so the 0.3.x SPSC-ring release resolves cleanly. No source changes.

## [0.8.6] - 2026-05-19

- Bump MSRV from 1.70 to 1.76 to match fleet baseline.

## [0.8.5] - 2026-05-19

### Changed
- Documented `GKGameSessionSharingViewController`, `GKGameSessionSharingViewControllerDelegate`, `GKPeerPickerController`, and `GKPeerPickerControllerDelegate` as deprecated legacy UI symbols intentionally left unwrapped because the GameKit headers make them tvOS/iOS-only and unavailable on macOS.
- Fixed the `GKLocalPlayerListener` game-activity witness so the Swift bridge builds again against the macOS 26 SDK.
- Bumped the crate version to `0.8.5`.

## [0.3.2] - 2026-05-19

### Fixed
- **Panic safety (UB fix)**: all 9 `extern "C"` trampolines that invoke user
  closures now wrap the call in `doom_fish_utils::panic_safe::catch_user_panic`.
  Previously a panic in a user-supplied handler would unwind through the
  Swift/C ABI boundary — undefined behaviour.  Affected trampolines:
  `auth_trampoline`, `match_data_trampoline`, `match_state_trampoline`,
  `match_failure_trampoline`, `game_center_trampoline`,
  `matchmaker_view_controller_trampoline`,
  `turn_based_matchmaker_view_controller_trampoline`,
  `invite_recipient_response_trampoline`,
  `local_player_listener_trampoline`.
- Added `// SAFETY:` justification comments to all 12 `unsafe impl Send`
  declarations (`MatchPtrSend`, `GameActivity`, `LocalPlayerListener`,
  `AuthObserver`, `Match`, `MatchDelegate`, `Invite`,
  `GameCenterControllerDelegate`, `MatchmakerViewControllerDelegate`,
  `MatchmakerViewController`, `TurnBasedMatchmakerViewControllerDelegate`,
  `TurnBasedMatchmakerViewController`).
- Widened `doom-fish-utils` version constraint from `"0.1"` to `">=0.1, <0.3"`
  to allow the next minor release without a breaking bump.

## [0.3.1] - 2026-05-19

### Changed
- Added `#if GAMEKIT_HAS_MACOS26_SDK` compile-time guard around the
  `wantsToPlay(_:completionHandler:)` method in `GKLocalPlayerListenerImpl`
  (`LocalPlayerListener.swift`). The method references `GKGameActivity` and
  `gkGameActivityPayload`, both of which are only available in the macOS 26
  SDK; the previous `@available(macOS 26.0, *)` runtime attribute alone was
  not sufficient to prevent compilation failures on older SDKs (macos-15 /
  Xcode 16).
- Fixed a stale README doctest: `AsyncLocalPlayer::new().authenticate()` →
  `AsyncLocalPlayer::authenticate()` (the method is a static, not an instance
  call), and corrected the accessed field to `player.player.display_name`.
- Fixed pre-existing `doc_markdown` Clippy warning (unbackticked `GameKit`)
  in `README.md` and `tests/async_api_tests.rs`.
- Fixed pre-existing `items_after_statements` Clippy warnings in
  `tests/async_api_tests.rs` by moving inner `struct`/`impl` blocks before
  the `let` bindings in each test function.

## [0.3.0] - 2026-05-18

### Added
- `async_api` module behind the `async` feature flag, wrapping 9 Apple GameKit completion-handler APIs as executor-agnostic Rust `Future` newtypes:
  - `AsyncLocalPlayer` — `authenticate` + `friends_authorization_status`
  - `AsyncMatchmaker` — `find_match` + `find_players`
  - `AsyncLeaderboard` — `load_leaderboards` + `load_entries`
  - `AsyncAchievement` — `load_achievements` + `report_achievement`
  - `AsyncSavedGame` — `fetch_all_saved_games`, `load_data`, `save_game`
- 11 Swift thunks in `Async.swift` using `@_cdecl` to fire C callbacks from Task closures
- 11 public `Future` newtypes (`AuthenticateFuture`, `FriendsAuthorizationFuture`, `FindMatchFuture`, `FindPlayersFuture`, `LoadLeaderboardsFuture`, `LoadEntriesFuture`, `LoadAchievementsFuture`, `ReportAchievementFuture`, `FetchAllSavedGamesFuture`, `LoadSavedGameDataFuture`, `SaveGameFuture`)
- 4 new async examples: `15_async_auth`, `16_async_leaderboard`, `17_async_achievement`, `18_async_saved_game`
- `doom-fish-utils` dependency providing the `AsyncCompletion` / `AsyncCompletionFuture` pattern
- `pollster = "0.3"` dev-dependency for blocking on futures in tests and examples

### Changed
- Bumped the crate version to `0.3.0`

## [0.2.3] - 2026-05-17

### Added
- Seven new integration tests under `tests/`, covering `LocalPlayer`, `Achievement`, `Leaderboard`, `Match`, `TurnBased`, `ChallengeDefinition`, and `GameActivity`

### Changed
- Bumped the crate version to `0.2.3`

## [0.2.2] - 2026-05-17

### Added
- `BasePlayer`, `LeaderboardSet`, `MatchedPlayers`, `GameCenterControllerDelegate`, and `GameCenterViewState`
- Typed `GameKit` error coverage via `ErrorCode`, `ERROR_DOMAIN`, and `GameKitFrameworkError::error_code`
- Exported GameKit constants for turn/exchange timeouts plus player/auth notification names and `PLAYER_ID_NO_LONGER_AVAILABLE`
- Invite-recipient response coverage via `InviteRecipientResponse` and `Matchmaker::find_*_with_recipient_responses`

### Changed
- Closed the 15 remaining audited top-level GameKit gaps and updated the coverage audit to 100%
- Refreshed the README, coverage notes, and smoke tests to reflect the completed surface
- Bumped the crate version to `0.2.2`

## [0.2.1] - 2026-05-16

### Added
- `GameActivity` bindings covering definition loading, activity snapshots, lifecycle control, matchmaking handoff, and deep-link metadata/image access on macOS 26
- `LocalPlayer::register_listener` with `LocalPlayerListener`/`LocalPlayerEvent` support for invite, turn-based, saved-game, and game-activity callbacks
- AppKit Game Center UI wrappers for `DialogController`, `Invite`, `MatchmakerViewController`, `TurnBasedMatchmakerViewController`, and their delegate/event types
- `14_game_activity` example plus smoke-test coverage for the new game-activity, listener, and AppKit UI surface

### Changed
- Updated the audit table to mark the Game Activity, local-player listener, invite, dialog-controller, and matchmaking UI gaps as verified
- Bumped the crate version to `0.2.1`

## [0.2.0] - 2026-05-16

### Added
- New Rust modules and Swift bridge files for `AccessPoint`, `ChallengeDefinition`, `LeaderboardEntry`, `NotificationBanner`, `Score`, `SavedGame`, `Match`, `RealTime`, and `TurnBased`
- Expanded `LocalPlayer`, `Player`, `Leaderboard`, and `Achievement` coverage
- One runnable example per logical area under `examples/`
- Area smoke tests under `tests/area_smoke.rs`
- `COVERAGE.md` with an audited GameKit surface summary and documented gaps

### Changed
- Refactored the bridge into a per-area Swift/Rust layout modeled after `screencapturekit-rs`
- Updated `build.rs` to detect SDK version, forward newer-SDK defines, and build the Swift package in the same style as the reference crate
- Added `GameKitError::Unavailable` for SDK/OS-gated APIs such as `ChallengeDefinition`
- Updated crate metadata, README, and package contents for the `0.2.0` release

## [0.1.0] - 2024-01-01

### Added
- `LocalPlayer::local()` — snapshot of the authenticated local player
- `AuthObserver` — authenticate-handler guard with Rust closure callback
- `Leaderboard::load()`, `submit_score()`, `load_entries()`
- `Achievement::report()`, `Achievement::report_all()`
- `Matchmaker::shared()`, `find_match()`, `cancel()`
- `Match` with `connected_players()`, `send_data()`, `set_delegate()`
- `Player` struct with `game_player_id`, `alias`, `display_name`
