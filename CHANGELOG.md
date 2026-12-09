# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Move to the ledger 9 SDK: `wallet-sdk` 2.0.1 and `midnight-js` 6.0.0 (era-named `v9` imports, era-aware testkit wallet provider, new `config` provider block), matching the [support matrix](https://docs.midnight.network/relnotes/support-matrix).
- Import Midnight packages from the renamed `@midnightntwrk/*` npm scope (was `@midnight-ntwrk/*`); declare `midnight-js-types` directly.
- Compile with `compact` 0.37.0 (language 0.29.0, runtime 0.22.0) and a `>= 0.23` pragma (CI, README). `midnight-js` 6 rejects artifacts from toolchain 0.36.x, so recompile existing contracts.
- Local stack: proof server 9.0.2, indexer 4.4.101, node 2.1.101.
- Pin `effect` to one version (3.22.6) to avoid a duplicate Effect runtime; drop a stale, shadowed `wallet-sdk` resolution.

### Added

- Skip the ledger 8 dust history on a fresh start (`MIDNIGHT_FULL_DUST_HISTORY=1` to opt out).
