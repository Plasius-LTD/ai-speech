# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.14] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.13] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.12] - 2026-11-29

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-11-29).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.11] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.10] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.9] - 2026-10-20

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Versioned TTS cache scope keys now keep global and actor identities disjoint and preserve distinct opaque actor identifiers.

- **Security**
  - (placeholder)

## [1.0.8] - 2026-10-20

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - TTS near-reuse fingerprinting now preserves multilingual letters and safely falls back to exact caching when text contains no reusable lexical content.

- **Security**
  - (placeholder)

## [1.0.7] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.6] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.5] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.4] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.3] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.2] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Restored exact branch and main validation on explicit GitHub-hosted runners with package-manager caching disabled and public-package integrity enforced.
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.1] - 2026-08-30

- **Added**
  - (placeholder)

- **Changed**
  - Restored exact-main npm publication on a GitHub-hosted runner through
    short-lived OIDC, with an enforced Node/npm runtime and no long-lived
    write-token fallback.
  - Moved public package CI to GitHub-hosted capacity so internal and external
    branches cannot queue on or execute against company-managed runners.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - (placeholder)

## [1.0.0] - 2026-07-15

- **Added**
  - (placeholder)

- **Changed**
  - **Breaking:** replaced the exported Player System audio rollout value from `isekai.player-system.audio.enabled` to `harmony.player-system.audio.enabled`. The next release is a major version and intentionally provides no alias, dual-read parsing, or legacy runtime fallback.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-07-12

- **Added**
  - Player System audio contracts for narrated responses, localized cues, repeating warnings, priority/ducking policy, and combat-safe delivery under `isekai.player-system.audio.enabled`.

- **Changed**
  - (none)

- **Fixed**
  - (none)

- **Security**
  - Audio contracts use opaque utterance/cue identifiers and bounded warning delivery; raw speech text and provider credentials remain outside the package.

## [0.1.6] - 2026-06-28

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to `@types/node@26.0.1`, `@typescript-eslint/*@8.62.0`, `eslint@10.6.0`, `globals@17.7.0`, and `vitest@4.1.9`.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - rollout-control, player-address, cache-planning, and voice-tier contracts for tracked TTS caching work

- **Changed**
  - the package descriptor now points at the tracked TTS cache feature flag instead of the original scaffold placeholder

- **Fixed**
  - default player-address rendering now redacts user/account identifiers before cache planning

- **Security**
  - near-text reuse is now fail-closed for private, moderated, or identifier-bearing speech unless the caller narrows scope safely

## [0.1.1] - 2026-05-13

- Added initial public package scaffold with governance, legal, docs, build, test, and pack-check baselines.


[0.1.1]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v0.1.1
[0.1.4]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v0.1.7
[1.0.0]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.0
[1.0.1]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.1
[1.0.2]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.2
[1.0.3]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.3
[1.0.4]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.4
[1.0.5]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.5
[1.0.6]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.6
[1.0.7]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.7
[1.0.8]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.8
[1.0.9]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.9
[1.0.10]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.10
[1.0.11]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.11
[1.0.12]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.12
[1.0.13]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.13
[1.0.14]: https://github.com/Plasius-LTD/ai-speech/releases/tag/v1.0.14
