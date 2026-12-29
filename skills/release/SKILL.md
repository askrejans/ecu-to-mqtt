---
name: release
description: Prepare an ecu-to-mqtt release — version, changelog, dependency updates and audit, smoke tests, packages (deb/rpm/zip/tar.gz), Docker image, Homebrew, licence.
---

# Release

1. `cargo update`, then check direct dependencies for new majors
   (`cargo search <crate> --limit 1`). Raise the minimums in `Cargo.toml`.
   Keep `rust-version` honest (`cargo update` warns when it holds versions back).
2. `cargo audit`. Fix by updating. Add exceptions to `.cargo/audit.toml` only
   with a written reason, and remove them when upstream fixes land.
3. `cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test`,
   `python3 -m unittest discover -s scripts -p 'test_can_gateway.py'`,
   `cargo build && python3 scripts/smoke_mqtt_bridge.py` (needs mosquitto).
4. Bump `version` in `Cargo.toml` and add a `CHANGELOG.md` entry (contract
   changes first, then added, fixed, changed).
5. Hardware check (hardware-validation skill), or say explicitly that it was skipped.
6. `docker build -t ecu-to-mqtt:<v> .` and `docker run --rm ecu-to-mqtt:<v> --check-config`.
7. `./scripts/build_packages.sh [target …]` writes every package and
   `SHA256SUMS` to `release/<version>/` (gitignored). Project details are in
   `scripts/package.env`; the script itself is identical in the five bridge
   repositories, so change all copies together. Install a DEB and an RPM in a
   container before uploading.
8. GitHub release with the packages; the package repository is refreshed with
   `crowfoundry/codebase/infrastructure/infra/deploy/scripts/publish-packages.sh
   --repo askrejans/ecu-to-mqtt --tag <v>` (run by the maintainer; credentials
   stay in their private locations).
9. Homebrew formula in `../../homebrew/homebrew-g86racing`: URLs, sha256,
   licence (separate repository).

Do not set `CARGO_CACHE_AUTO_CLEAN_FREQUENCY`. Licence: GPL-3.0-only
(`LICENSE`, `Cargo.toml`, `LICENSE` in `scripts/package.env`).
