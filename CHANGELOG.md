# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-28

### Changed

- Built with 1Password Go SDK 0.5.0. Reading and writing items works as before.

## [0.2.1] - 2026-12-27

### Changed

- The Go module path is `github.com/frederikberg/tandemvault`; repository links in the docs and package metadata follow the new owner.
- Built with age 1.4.0. Existing vaults and keys work as before.
- The manual setup of a sealed vault in the docs asks `age-keygen` for an X25519 key, which age 1.4 no longer makes by default.

### Security

- Built with Go 1.27.5, which fixes denial-of-service issues in the standard library's JSON and HTTP code (GO-2026-6859, GO-2026-7038, GO-2026-7052).
- `golang.org/x/crypto` 0.59.0. Its SSH fixes (GO-2026-6354, GO-2026-6355) concern code tandemvault does not use.

## [0.2.0] - 2026-10-28

### Added

- Leases: `link --lease` pulls an item for one job, `return` gives it back. Unchanged entries are deleted at once without 1Password; changed ones are written back by the next sync, which checks 1Password holds them before it deletes the vault copy.
- `unlink --keep none` retires an item: write back, check, 1Password item to Recently Deleted, vault entries deleted.
- Link lookup falls back to titles containing the search; the plan names the chosen item and says when it was a best match.
- `vault verify NAME` compares a value on stdin with an entry and prints only `match` or `differs`.
- `status --local` lists leases not returned yet.

## [0.1.1] - 2026-10-28

### Fixed

- The `.rpm` and Arch packages of a release are listed in `checksums.txt` and carry a build provenance attestation, like the `.deb` and the tarballs.

## [0.1.0] - 2026-10-28

### Added

- `sync` with plan, confirmation and `--dry-run`; compare-and-swap before every write; refuses to run while file-sync conflict copies exist.
- `link` (by title or item ID), `link --create` (new 1Password item from vault entries) and `unlink --keep op|vault|both`.
- `vaults` lists 1Password vault IDs; vaults are always referenced by ID.
- `status` and `status --local`, the latter without 1Password or any key.
- `vault init|names|get|set|unset|run` for the `sops-dotenv` and `age-dir` vault formats, with a trash instead of deletion.
- 1Password backends: the Go SDK with desktop app integration (field-level edits that keep passkeys), and the `op` CLI, which edits only items mapped with `passkey: false`.
- One-time password secrets compared by secret and parameters across raw base32 and `otpauth://` forms.
- Release packages for linux amd64 and arm64 (`.deb`, `.rpm`, Arch, tarball) with checksums and build provenance attestations.

[Unreleased]: https://github.com/frederikberg/tandemvault/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/frederikberg/tandemvault/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/frederikberg/tandemvault/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/frederikberg/tandemvault/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/frederikberg/tandemvault/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/frederikberg/tandemvault/releases/tag/v0.1.0
