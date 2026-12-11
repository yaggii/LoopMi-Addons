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

## [0.548.0] - 2026-12-06

### Added

- (Cloud) The phone's credential is replaced each time it gets an app token: the old one works once more for 2 minutes (a lost answer) and is then retired; a replaced credential used again disconnects the phone for safety (reason kept, the person e-mailed in their language). Every revoke keeps its reason (Azure Boards #563).

## [0.547.0] - 2026-12-06

### Added

- (Cloud) Location tablets paired in the app hold a signing key of their own: the tablet pairing exchange and a one-time registration store its public key, so a copied tablet credential of an app tablet is useless without the tablet; browser tablets are unchanged (architecture 15.11, Azure Boards #562).

## [0.546.0] - 2026-12-06

### Added

- (Cloud) Requests tied to the phone: a paired phone can hold a signing key of its own (EC P-256, Android Keystore); pairing and a one-time registration store its public key, and the app token is bound to it (claim `cnf.jkt`), so a copied credential or app token is useless without the phone (architecture 15.9 (4), Azure Boards #561).

## [0.545.0] - 2026-12-05

### Changed

- (Cloud) A change of an Equipment's temperature limits applies from the moment it is made: reports keep judging earlier readings with the limits that applied then (Azure Boards #554). Organization archive format 1.35.
