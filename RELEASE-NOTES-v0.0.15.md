<!-- SPDX-FileCopyrightText: 2026 vrd contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# vrd v0.0.15 - Release Notes

Raises the minimum supported Rust version to 1.89, hardens the CI
and container supply chain, and moves three dependencies off a
yanked or advised version. Seeded output does not change.

## Highlights ⭐️

* **Rust 1.89 is the new minimum (breaking)**: the MSRV moves from 1.70 to 1.89, the floor shared with the maintainer's other Rust crates. The code changes it brings (`as_chunks`, `is_multiple_of`, `div_ceil` and similar) are equivalent rewrites, so a given seed still produces the same output.
* **Pinned and least-privilege CI**: every GitHub Action and reusable workflow is pinned to a commit SHA, the `pkg/docker` base images to their digests, workflow tokens default to `contents: read`, and checkouts no longer persist credentials.
* **Dependency fixes**: `chacha20` moves off the yanked 0.10.0 to 0.10.2, the dev-only `rustix` moves to 1.1.6 for RUSTSEC-2026-0486, and `rand` moves to 0.10.4.
* **One security policy**: `SECURITY.md` is the single policy and names GitHub private vulnerability reporting as the first channel; the README shows the OpenSSF Best Practices badge.

## Breaking changes

- **MSRV 1.89** (was 1.70). Projects building vrd on Rust 1.70 to
  1.88 must stay on an earlier vrd or upgrade their toolchain.
  `pkg/docker` images now build on 1.89 instead of 1.85.

## What ships

### Changed

- MSRV 1.89 in `Cargo.toml`, the crate docs, README,
  GETTING_STARTED, GLOSSARY, `doc/POLICIES.md` and the comparison
  table; `make msrv` reads it from `Cargo.toml`.
- CI coverage uses tarpaulin's `llvm` engine, so a dependency-only
  change cannot move the Codecov figure.
- Actions, reusable workflows (`sebastienrousseau/pipelines` at
  v0.0.5) and Docker base images are pinned (Scorecard
  Pinned-Dependencies).
- Workflow tokens default to `contents: read`; only the CodeQL,
  Trivy and Pages jobs get write scopes, and `CODECOV_TOKEN` is
  passed by name instead of `secrets: inherit` (Scorecard
  Token-Permissions).
- The Pages docs build no longer restores a cargo cache.
- The nightly CI job runs on nightly, not on the pinned stable
  toolchain.

### Fixed

- `pkg/docker` images build on Rust 1.89.
- `chacha20` 0.10.0 (yanked) to 0.10.2 (#129).
- Dev-only `rustix` 1.1.4 to 1.1.6 (RUSTSEC-2026-0486).

### Dependencies

- `rand` 0.10.3 to 0.10.4 (#131).
- `proptest` 1.11.0 to 1.12.0 and `serde_json` 1.0.151 to 1.0.154
  (#127).
- `ossf/scorecard-action` 2.4.4 to 2.6.0 (#128, #130).

## Documentation

- [`CHANGELOG.md`](CHANGELOG.md) - full per-version diff.
- [`SECURITY.md`](SECURITY.md) - security policy and supported
  versions.
- [`doc/POLICIES.md`](doc/POLICIES.md) - MSRV, SemVer and
  output-stability policies.
- API docs: https://doc.vrdlib.com/vrd/.

## Verification

This is a library-only release; no signed binaries ship yet.
crates.io: https://crates.io/crates/vrd/0.0.15.

---

vrd · Sebastien Rousseau · <https://vrdlib.com>
