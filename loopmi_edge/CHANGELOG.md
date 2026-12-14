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

## [0.554.0] - 2026-12-11

### Fixed

- (Edge) (Cloud) When a plug or sensor is regrouped onto its Home Assistant device, the single-channel Devices it was first filed as are cleaned up on their own: a Channel that never reported anything and is not monitored is removed, and a Device left with no Channel and no Equipment goes with it. Anything with readings, monitoring or Equipment stays.

## [0.553.0] - 2026-12-10

### Fixed

- (Edge) (Cloud) A device renamed in Home Assistant (for example a Zigbee2MQTT friendly name set after the first pairing) now shows its new name in the Portal instead of the name it was first filed under. A name you chose yourself in the Portal is never overwritten.

## [0.552.0] - 2026-12-10

### Fixed

- (Edge) A plug or sensor whose entities were first seen before Home Assistant linked them to their device (a Zigbee2MQTT plug that showed up as eleven separate Devices) is now regrouped onto one Device with its Channels; the moved Channels get new identities, so Equipment assignments and monitoring flags on them need to be set again in the Portal. Option `RegroupDeviceLessEntities` (default on) switches it off.

## [0.551.0] - 2026-12-07

### Added

- (Cloud) The export of an Organization carries the time clock selfies that still exist, the records of the removed ones and the photo settings, and a restore brings them back. A selfie past the retention is not restored, and the selfie of a removed Employee never comes back, even from an export made before the removal.

## [0.550.0] - 2026-12-07

### Fixed

- (Cloud) An export of an Organization with time clock records can be restored again: the check before a restore now verifies the sealed clock-ins, clock-outs and corrections, instead of refusing them as an unknown record type.

## [0.549.0] - 2026-12-06

### Added

- (Cloud) Each phone keeps what Google Play Integrity and the Android key attestation last said about it (verdict and time), for the Portal and for enforcing them; the integrity checks can read whose a pairing code is before it is redeemed, and whether a user belongs to the Play review Organization (exempt) (Azure Boards #564).
