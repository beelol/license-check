# Licence coverage

Written by `scripts/release/licenses` every time it runs, from the tools' own output. Each source's
expected count comes from its lockfile or from git, not from the tool that writes the notices, so a
package the notices leave out shows up as missing. Missing, without a licence text and not allowed must
all be 0.

This committed copy lists every shipped package. For the files it keeps the verdict only, so adding or
removing a file never makes it stale: each run writes its full report, with the counts and a row for
every file, to `target/licenses/COVERAGE.md`, and CI keeps that report as the `licence-coverage` artifact.

| Source | Expected | Covered | Missing | Without a licence text | Not allowed | Gate | Result |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| Files (REUSE) | every file | all | 0 | 0 | 0 | reuse lint ok | ok |

**PASS**: every package and file is in the notices with a licence text, and every licence is allowed.

Expected: Rust from `cargo tree` (normal and build dependencies for the targets in `about.toml`); npm from
`package-lock.json` (the entries an install without dev dependencies gets on darwin/arm64); files from
`git ls-files` (without the files the REUSE specification exempts). Not allowed: cargo-deny (`deny.toml`) and
licensee (each `.licensee.json`); a file's licence is the one its `REUSE.toml` annotation names, so there
it counts licences that are not valid or are deprecated SPDX ids.
