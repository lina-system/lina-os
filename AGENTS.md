# LINA OS development guide

LINA OS is a Linux OS with [LINA](https://github.com/lina-system/lina) installed. Start with
[docs/definition.md](docs/definition.md) and the [roadmap](https://github.com/lina-system/lina-os/issues/1).

- **Scope:** this repository holds the OS layer only. Changes to LINA itself go to `lina-system/lina`.
- **Artifacts:** `manifest/lina-os.toml` pins each one by version, source and sha256. Never pin an unverified digest.
- **Language:** issues, pull requests, commits and docs are in English. Titles follow Conventional Commits.
- **Branches:** work on a short-lived branch in its own worktree. Pull requests target `main` and land as merge commits.
- **Changelog:** a change users get adds one line under `## [Unreleased]` in `CHANGELOG.md`; anything else
  carries the `no-changelog` label.
- **Public repository:** no credentials, personal data, machine names, personal paths or internal URLs.
- **Security:** report vulnerabilities privately through GitHub Security Advisories, never in a public issue or pull request.
