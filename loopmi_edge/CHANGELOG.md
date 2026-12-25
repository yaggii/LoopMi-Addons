# Changelog

All notable changes to the LoopMi Edge Home Assistant add-on are documented here.

This file follows [Keep a Changelog](https://keepachangelog.com/) conventions and the
project's [Semantic Versioning](../../deployment/VERSIONING.md) policy. **Every version
tag pushed through `.github/workflows/addon-ghcr.yml` must add an entry here first** -
the workflow checks for a matching `## [X.Y.Z]` heading and fails the release if one
isn't found. See `addons/loopmi_edge/README.md` for the packaging model this supports.

Entries are platform-wide (this repo publishes the Edge add-on and the Cloud shared
kernel from the same tag), so each item is marked with what it actually affects: the
Edge add-on itself, or the Cloud Portal/API only.

**Keeps only the 10 most recent releases** - Home Assistant Supervisor surfaces this
file to end users when offering an update, and 130+ versions of history is noise, not
information, for that audience. When adding a new entry, drop the oldest one so the
file never holds more than 10 - the full history remains in git (`git log -p --
addons/loopmi_edge/CHANGELOG.md`) for anyone who needs it. The release pipeline fails
the build if this file ever exceeds 10 entries, so trim before tagging, not after.

## [0.564.0] - 2026-12-25

### Added

- (Cloud) Location tablets: the app on a wall tablet now tells the Cloud which version it runs with every status refresh. **Manage tablets** in the Portal has a new **App version** column and the app's **Tablets** screen shows it under the tablet's name, so support can see what runs on each wall. A browser tablet reports none. No change for the Edge add-on.

## [0.563.0] - 2026-12-21

### Added

- (Cloud) Time clock: an Owner or Admin can add a clock-in or clock-out the tablet never recorded (an internet failure, a forgotten clock-in), in the Portal report and in the My LoopMi app. A reason is required, the time must be in the last 30 days, and the entry must fit the person's other entries. It is marked "Added manually" with who added it and why in the report, CSV, PDF and inspection pack, has no selfie, and is sealed like every entry. Organization archive format 1.40 (Azure Boards #575).

## [0.562.0] - 2026-12-19

### Added

- (Cloud) Time clock: after three wrong PINs (or while locked out) the tablet offers to record the clock-in or clock-out without the PIN. The selfie is then mandatory, the entry is marked "No PIN" in the report, CSV, PDF and inspection pack, and the person can ask for a PIN reset, which e-mails the Owners and Admins. Organization archive format 1.39 (Azure Boards #573).

## [0.561.0] - 2026-12-17

### Changed

- (Edge) An unused connection to the cloud is now kept for up to 2 minutes instead of 30 seconds. The gateway sends every 30 seconds, so the two limits raced and whether a connection was reused was random; now a connection carries about two sends and is always replaced after one minute.

## [0.560.0] - 2026-12-17

### Fixed

- (Edge) When the cloud answers "busy" (429, 502, 503 or 504), the gateway tries once more after 2 seconds and then drops that connection; it also opens a new connection at least every minute. Before, one connection was kept for as long as the add-on ran, and a gateway could be refused for 10-27 minutes while the other gateways got through. The full answer, with its headers, is now in the log.
- (Cloud) The ingestion service builds only the 13 tables it uses instead of all 115 when it starts, so it is ready sooner after each cold start.

## [0.559.0] - 2026-12-15

### Fixed

- (Cloud) The wall tablet's status no longer waits for the compressor efficiency reports: the cards show temperatures and door status at once and the efficiency verdict joins on a later poll. The reports are computed in the background and are not lost when the tablet gives up, so the first load after a quiet night (cold start) no longer leaves the tablet on its loading screen.

## [0.558.0] - 2026-12-14

### Fixed

- (Cloud) Door charts no longer show "0 openings" for days on which nothing was received from the equipment: those days are left blank, and a door left open when the equipment fell silent is counted only up to an hour after its last reading.
- (Cloud) On a phone the Portal's top bar shows the logo without the title, which wrapped over the page.

## [0.557.0] - 2026-12-14

### Changed

- (Cloud) Compressor efficiency: a new short cycling warning judges each fridge against its own run length - a typical run under a third of its normal (learned from its own days), or under 3 minutes, on 3 of the last 5 days. How often it starts no longer matters, so a heavily used fridge is not warned about (#569).

### Removed

- (Cloud) The "more starts than usual without more running time" warning is no longer raised; warnings already stored stay in the report.

## [0.556.0] - 2026-12-14

### Added

- (Cloud) Email notifications can be switched off for an Owner or Admin, all of them or one kind at a time (alerts, summaries, the Energy report, assigned actions, module notices). App notifications are not affected; sign-in, security and inspector emails are always sent (Azure Boards #566).
- (Cloud) The Members page shows and changes these settings, with the history of who changed what and when (#567). The account menu links to your own settings and email notifications (#568).

## [0.555.0] - 2026-12-11

### Fixed

- (Cloud) The cycle count of a compressor that rested over midnight no longer drops its first run of the day: the resting reading from the evening before now counts, so a fridge that ran at 01:40 and 07:02 shows 2 finished cycles instead of 1.
