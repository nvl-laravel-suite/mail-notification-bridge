# Changelog

## [Unreleased]

## [8.0.2] - 2026-12-10

<!-- NVL GENERATED CHANGES START -->
### Changed

- support monitored-database durable queue driver across mail-notification-bridge, mail-notifications, and csv
<!-- NVL GENERATED CHANGES END -->

## [8.0.1] - 2026-12-10

<!-- NVL GENERATED CHANGES START -->
### Changed

- harden all 26 packages, sync v8 docs and Boost skills for production
<!-- NVL GENERATED CHANGES END -->

## [8.0.0] - 2026-12-09

### Breaking Changes

- Advance to NVL Light family 8.0.0 and remove multi-tenant `nvl/ownership` isolation, adoption adapters, and `HasOwnership` model coupling.

## [7.2.0] - 2026-12-03

<!-- NVL GENERATED CHANGES START -->
### Changed

- support sender_identity_id in Mailable preparation
- Waves 1-3 correctness, security, curl reuse, and skill fixes across 15 packages
<!-- NVL GENERATED CHANGES END -->

## [7.1.0] - 2026-11-17

### Fixed

- The history guide lists only the message types the service accepts, `transactional` and `marketing`; `notification` was never valid.
- The webhook receipt and inbox storage tests run on the database engine selected for the run, including a separate inbox connection, instead of always using in-memory SQLite.

<!-- NVL GENERATED CHANGES START -->
### Changed

- consumer-audit fixes across the suite, UTC timestamps, core/forms release ordering
<!-- NVL GENERATED CHANGES END -->

## [7.0.3] - 2026-11-13

### Fixed

- Dispatch webhook receipt jobs via per-connection commit callbacks on the configured inbox connection and isolate receipt deduplication writes safely.

<!-- NVL GENERATED CHANGES START -->
### Changed

- harden package runtime safety, PostgreSQL portability and test performance
<!-- NVL GENERATED CHANGES END -->

## [7.0.2] - 2026-11-11

### Fixed

- Accept Symfony Mailer 7.4.12+ and MIME 7.4.22+ beside the Symfony 8 line, so an application that Laravel 13 resolves to Symfony 7.4 can install the bridge. The bridge uses no Symfony 8-only API.
- The client key, the connection configuration and webhook signing secrets are marked sensitive, so exception traces and error reporters no longer carry them when argument capture is enabled.

<!-- NVL GENERATED CHANGES START -->
### Changed

- correct bridge configuration and packaging
<!-- NVL GENERATED CHANGES END -->

## [7.0.1] - 2026-11-05

### Fixed

- Reject redirected and other non-successful API responses, including void mutations, and reject empty JSON lists as object envelopes while preserving HTTP exceptions and nested response arrays.
- Require patched Symfony HTTP Foundation 7.4.23+/8.1.11+ and MIME 8.1.10+ for the bridge's direct runtime dependencies.

<!-- NVL GENERATED CHANGES START -->
### Changed

- reject unsuccessful API outcomes
<!-- NVL GENERATED CHANGES END -->

## [7.0.0] - 2026-11-03

- Adopt the reviewed NVL 7 family for PHP 8.4+ and Laravel 13, with compatible required and optional NVL peers. Review the package upgrade guide before deployment.

- Clarify remote-consumer versus embedded-delivery package selection and responsibility boundaries.
- Split setup, bilingual Laravel recipes, scoped history, signed callbacks and operations into canonical guides with generated portable skill references.
- Execute published examples in regressions and verify skill link closure, syntax and aggregate parity.

- Extract the prepared-content consumer SDK into the NVL suite.
- Preserve HTTP payloads, response envelopes, idempotency and client boundaries.
- Add host Mailable preparation and submission.
- Use canonical configuration and an optional, configurable callback inbox.
