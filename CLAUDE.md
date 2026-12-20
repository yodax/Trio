# Trio (personal build fork)

This repository is `yodax/Trio`, a personal fork of [nightscout/Trio](https://github.com/nightscout/Trio) —
an open-source automated insulin delivery (AID) iOS app. It exists solely so that GitHub Actions can
build the app and ship it to TestFlight for a family member with T1 diabetes.

**No manual code changes are made here.** The `dev` branch is kept in sync with upstream automatically.
Claude's job in this repo is to help diagnose and fix failed GitHub Actions workflow runs and Fastlane
build/signing issues — not to write app features.

**Exceptions, all shipped only as files in `patches/` (never as edits to app sources on `dev`):**

- `patches/0001-drop-future-dated-cgm-sensor-start.patch` — drops future-dated CGM sensor starts.
- `patches/0002-trio-settings-upload.patch` — Michael-approved (2026-10-17) feature: attaches the full settings
  (the Settings -> Export CSV plus raw preferences/settings JSON) to the Nightscout profile document Trio already
  uploads, for the dynisf-tuner and the watcher. The payload contract is `docs/trio-settings-upload.md`; change
  it there and bump `schemaVersion` if the shape changes. The patch must stay read-only with respect to dosing and
  must never be able to throw into or delay the profile upload (errors are logged and the profile goes without the field).
- `patches/0003-skip-enact-on-empty-reservoir.patch` — does not enact a determination while the pump reports an empty
  reservoir (treated like a suspended pump), so SMBs and temp basals are not recorded as delivered (phantom IOB). An unknown
  reading or the Omnipod "above 50 U" value passes.
- `patches/0004-raise-autosens-max-to-250.patch` — raises the Autosens Max picker limit from 200% to 250%.
- `patches/0005-settings-advice-channel.patch` — Michael-approved (2026-12-13) feature: a separately keyed settings-advice
  channel (APNs key `advice_data`, QR pairing, Ed25519 + AES-GCM + TOTP) that can stage a change to a short allowlist of
  therapy settings within percentage limits; nothing takes effect until the user taps Apply on the phone. The contract is
  `docs/advice-channel.md` inside the patch, with the shared test vectors in
  `TrioTests/SettingsAdviceTests/advice-vectors.json`; change the contract there (and in the sender's copy) and bump
  `schemaVersion` if the shape changes. It must never touch Trio Remote Control (`encrypted_data`, its shared secret), never
  bolus or enter carbs, and Trio's own checks must stay at least as strict as the contract. This patch changes dosing
  settings: any change to it needs an independent verifier and Michael's OK before it reaches `dev`.
  Apply, Reject and Back to previous carry what the screen showed, and do nothing when something else waits by then. The
  state with the rate clock, the previous value and a record of the write is stored before the setting; `applied` is
  reported only after the setting was read back from disk and the record was removed on disk, so no other result follows it.
  `SettingsAdviceLiveWriteTests` writes every setting on the app's own paths with the pump simulator: add a new setting
  there, because a stubbed store hid a crash once (`Broadcaster.notify` must be called on the queue it is given).
  Creating the service settles an unfinished write, so `TrioApp`
  creates it at the start, without `await`: the start must not wait for the pump. Never write a
  setting of this channel another way (`write` and `writeAndReadBack` in `SettingsAdviceService+Writing.swift`, in 0007).
  It also holds the calls into 0007 (the version check, the state, the service and the advice screen), so it compiles only
  together with 0006 and 0007.
- `patches/0006-meal-buttons.patch` — two meal buttons on the home screen: each gives a fixed bolus and, once the pump
  confirmed it, starts a temporary target, after a confirm screen, Face ID and a second check. Off by default; a button
  without values is disabled, and the patch carries no values. Never weaken its rules: unknown data refuses, nothing is
  retried, and the press is stored before the bolus is sent. Once the pump was called, every error counts as maybe given:
  the press stays and blocks both buttons, because not every driver tells a lost answer from a refusal. This patch gives insulin: any change to it needs an
  independent verifier and Michael's OK before it reaches `dev`. Keep its hunks clear of lines 0001-0005 add, because
  `git apply --check` tests every patch against the unpatched file.
  Every text it shows is a `MealButtonText` case with a Dutch translation in its own table `MealButtons.xcstrings`.
  Every press leaves one Nightscout note, kept in a file until a 2xx answer; that queue only sends notes and must never
  reach the pump or the result of a press.
- `patches/0007-meal-button-advice.patch` — lets the channel of 0005 propose a new bolus or target for one button of 0006
  (`schemaVersion` 2 with kind `mealButton`; version 1 is unchanged). The contract is `docs/advice-channel-meal-buttons.md`
  inside the patch, with the shared vectors in `TrioTests/SettingsAdviceTests/advice-vectors-v2.json`, which the sender runs
  too. It can never press a button, switch the buttons on, or change a hard maximum; every value is checked against the hard
  maximum, max bolus, max IOB and the pump's own rounding, at receipt, at Apply, and when going back. Never loosen that or
  add its keys to `SettingsAdviceKey`, whose cases make up the version 1 fingerprint. It only adds files: a change to a file
  that 0005 creates goes into 0005, because `git apply --check` cannot see files another patch creates.
  It replaces the settings screen of 0006 by `MealButtonGuardedSettingsView`, through a typealias inside
  `TreatmentsSettingsView`, because an open draft put an applied value back. The `MealButtonSettingsView` of 0006 is no longer
  shown: make a change to that screen in the replacement too.
  All text of the advice screen, also for version 1, is in `SettingsAdviceMealButtonText` with a Dutch translation.
  `advice-v1-state.json` and `advice-v1-notes.json` are what the build before it stored and posted; keep them as they are.
  This patch changes what a button doses: any change to it needs an independent verifier and the owner's OK before it
  reaches `dev`.

`build_trio.yml` applies them with `git apply ./patches/*`. When the weekly upstream sync makes a patch stop applying,
`.github/workflows/patch_guard.yml` fails right after the sync and the build fails at "Customize Trio" (before anything
is archived or uploaded). The fix is to rebase the patch onto current `dev` (`git apply --check patches/*` to verify),
not to edit app sources on `dev`. Patch changes need compile evidence from a simulator build that has no TestFlight step
(see `.github/workflows/compile_check_settings_upload.yml` for the pattern) and Michael's OK before they reach `dev`.

## How the build pipeline works

Four workflows in `.github/workflows/`, chained together, using [Fastlane](https://fastlane.tools) lanes
defined in `fastlane/Fastfile`:

1. **`validate_secrets.yml`** ("1. Validate Secrets") — checks that `GH_PAT` is valid, that a private
   `Match-Secrets` repo exists (auto-created if missing), and validates the Fastlane/App Store Connect
   secrets (`TEAMID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY_ID`, `FASTLANE_KEY`, `MATCH_PASSWORD`). Runs
   `fastlane validate_secrets`.
2. **`add_identifiers.yml`** ("2. Add Identifiers") — manual-only (`workflow_dispatch`). Creates the App
   Store Connect bundle IDs and capabilities via `fastlane identifiers`. One-time setup step, rarely needs
   re-running.
3. **`create_certs.yml`** ("3. Create Certificates") — checks/creates the distribution certificate and
   provisioning profiles via `fastlane certs`, then `fastlane check_and_renew_certificates`. If the cert is
   expired/missing and the repo variable `ENABLE_NUKE_CERTS=true`, it nukes and recreates everything via
   `fastlane nuke_certs`. Called by `build_trio.yml` as a prerequisite job.
4. **`build_trio.yml`** ("4. Build Trio") — the main pipeline:
   - `check_status` job: validates `GH_PAT`, syncs the fork's target branch from upstream
     (`aormsby/Fork-Sync-With-Upstream-action`), and figures out if this is the "2nd Sunday of the month"
     (forced monthly build).
   - `check_certs` job: calls `create_certs.yml`, gated on manual dispatch, monthly schedule, or new
     upstream commits being synced.
   - `build` job (macOS runner): applies any patches in `patches/`, runs `fastlane build_trio` (archives +
     signs the IPA via `match`/`gym`), then `fastlane release` (uploads to TestFlight via
     `upload_to_testflight`). Build artifacts (IPA, dSYM, logs) are always uploaded even on failure.
   - Runs on a schedule (`43 6 * * 0`, i.e. Sundays) — builds if there are new upstream commits, or
     unconditionally on the 2nd Sunday of the month. Can also be run manually.

**Two workflows never run on this fork and can be ignored:** `unit_tests.yml` and `auto_version_dev.yml`
are both explicitly gated with `if: github.repository_owner == 'nightscout'` — they only execute on the
upstream repo, not on forks. Don't chase failures there; they should simply show as skipped/not-triggered.

## Secrets & variables this repo depends on

Repository secrets (Settings → Secrets and variables → Actions → Secrets):
`GH_PAT`, `TEAMID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY_ID`, `FASTLANE_KEY`, `MATCH_PASSWORD`.

Repository variables (Settings → Secrets and variables → Actions → Variables), all optional:
`ENABLE_NUKE_CERTS`, `FORCE_NUKE_CERTS`, `SCHEDULED_BUILD`, `SCHEDULED_SYNC`.

Full first-time setup instructions (what each secret is and how to generate it) live in
`fastlane/testflight.md` — point there for setup questions, not just failure diagnosis.

## Diagnosing failed workflows

Use the **`diagnose-build`** skill (`.claude/skills/diagnose-build/SKILL.md`) for any "why did the build
fail" / "check the last Action run" style request. It knows how to pull failed run logs with `gh` and map
common Fastlane/Match/App Store Connect error strings to their fix.

`gh` is already authenticated against this fork (`yodax/Trio`) — prefer `gh run list` / `gh run view --log-failed`
over guessing from memory.

## Working conventions

- This is a config/CI-only repo from Claude's perspective — do not propose Swift/app code changes, except
  maintaining the patches in `patches/` listed above.
- Prefer read diagnosis first; only change repo variables or re-run workflows once the root cause from the
  logs is clear.
- Never print or persist secret values (`GH_PAT`, `MATCH_PASSWORD`, `FASTLANE_KEY`, etc.) into logs, files,
  or commit messages.
