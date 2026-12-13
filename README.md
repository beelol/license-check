# license-check

One licence check for a repository's Rust crates, npm packages and files. It runs standard tools,
joins what they write into `THIRD_PARTY_NOTICES.md` and a coverage report,
`docs/licenses/COVERAGE.md`, and fails when a shipped package or file is missing from the notices,
has no licence text or has a licence the repository does not allow.

| Source | Tools (pinned in `license-check`) | The repository's own config |
| --- | --- | --- |
| Rust crates (`Cargo.lock`) | cargo-deny 0.21.0 (licences, bans, advisories, sources), cargo-about 0.9.3 (the texts) | `deny.toml`, `about.toml` |
| npm packages: every folder with a `.licensee.json` | licensee 12.0.2, license-checker-rseidelsohn 5.0.1 | each `.licensee.json` |
| Every file in the repository | reuse 6.3.0 | `REUSE.toml`, `LICENSES/` |

This repository holds the script (`license-check`), the cargo-about template the notices are
written with (`about.hbs`), the GitHub Actions step (`action.yml`) and starting points for a new
repository's config (`templates/`). A repository using it keeps only its config, the generated
`THIRD_PARTY_NOTICES.md` and `docs/licenses/COVERAGE.md`, and a few-line wrapper.

## Using it in a repository

It needs `bash`, `git` and `jq`; `cargo` for Rust crates; Node with `npm`, and `curl`, for npm
packages; and `uv`, or `pipx` to install it, for the check of the files.

1. Copy `templates/licenses` to `scripts/release/licenses`, and the templates the repository needs
   to its root: `deny.toml` and `about.toml` for a Cargo workspace, `REUSE.toml.example` as
   `REUSE.toml` (with the licence texts in `LICENSES/`), and `.licensee.json.example` as
   `.licensee.json` in each npm package folder that ships. Add `/target/` to `.gitignore`.
2. Add the step to a CI job, pinned to a commit of this repository, with the tag as a comment:

   ```yaml
   steps:
     - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
     - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable (Cargo workspaces)
       with:
         toolchain: stable
     - uses: beelol/license-check@8a868f0d36b984651ab06de949770aa3d1091a33 # v1.0.0
   ```

   Inputs: `mode` (`check`, the default, or `generate`) and `keep` (`rust` keeps the committed Rust
   sections, for CI that cannot fetch a private git dependency). Set up Node first when the
   repository has npm packages. The step caches the pinned tools, and the crates, advisory database
   and npm packages by lockfile, so only a run after a version change builds cargo-deny and
   cargo-about.
3. Run `scripts/release/licenses install` once (cargo-deny and cargo-about at their pinned
   versions, and uv through pipx when it is missing; the npm tools run through `npx`), then
   `scripts/release/licenses generate`, and commit what it writes. After a dependency change,
   run it again; `scripts/release/licenses check` (what CI runs) fails until the files are current.

The wrapper reads the commit from that `uses:` line, fetches this repository at that commit into
`target/license-check/<commit>` once, and runs its script, so a local run and CI run the same code.
To update, move the `uses:` line to a newer commit and tag, run `generate`, and commit both.

## Why a GitHub Action

The runner fetches the action at the pinned commit itself: no token, secret or submodule, and the
pin is an ordinary SHA-pinned `uses:` line like every other action. Locally the wrapper fetches the
same commit, the way Cargo fetches a git dependency. A crate or npm package would need a rewrite of
the script; a reusable workflow would fix the whole job, when callers need their own steps around
the check.

## What the script adds to the tools

Each is a gap no standard tool fills; nothing else in the script reads licences.

1. **NOTICE files.** Apache-2.0 asks that a package's NOTICE file be passed on. cargo-about does
   not read them and license-checker only names them, so the script adds their text.
2. **Packages that ship no licence file.** Some npm packages declare a licence but ship no file.
   The script gives them the standard text of the licence they declare, from the SPDX licence list
   at a pinned tag, and the coverage report says so.
3. **The expected counts and the join.** The crates `cargo tree` lists for each workspace member
   (for `about.toml`'s targets, or every target when it names none, with `deny.toml`'s
   `[graph] all-features`), the lockfile entries an install without dev dependencies gets on
   darwin/arm64 (`LICENSES_NPM_OS` and `LICENSES_NPM_CPU` override), git's files without the ones
   the REUSE specification exempts; then each package's status from the tools' JSON.

The committed coverage report keeps the per-package tables and gives the files as a verdict, with
no file count, so adding or removing a file never makes it stale. Each run writes its full report,
with a row for every file, to `target/licenses/COVERAGE.md`; the action puts it in the job summary
and keeps it as the `licence-coverage` artifact.

## License

Dual-licensed under either the MIT License
([LICENSE-MIT](LICENSE-MIT)) or the Apache License, Version 2.0
([LICENSE-APACHE](LICENSE-APACHE)), at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in
the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.
