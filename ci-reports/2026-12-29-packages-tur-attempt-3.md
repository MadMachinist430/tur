# Packages-TUR Attempt 3: Findings and Next-Run Handoff

**Report prepared:** 2026-12-30 (UTC)  
**Scope:** Evidence from workflow run 52418901257, attempt 3, plus a separately timestamped upstream tag check. This report records findings and recommendations; it does not change package recipes.

## Executive result

The workflow completed package linting, then began the package build list with `anicraft`. Its configured source URL for version `0.4.0` returned HTTP 404 on three tries in each of the four architecture jobs. All four jobs failed in `Build packages` before the list reached `look`.

| Metric | Observed result |
|---|---:|
| Architecture build jobs failed | 4/4 |
| Failed `anicraft` source requests | 12/12 (3 per architecture) |
| `look` lint checks passed | 15/15 |
| Architecture jobs that reached `look` compilation | 0/4 |
| Upload job | Skipped |

**Interpretation:** this attempt validated `look`'s package metadata/lint rules, but did not build `look`. The observed blocker was the earlier `anicraft` source fetch.

## Run identity

- Repository: `MadMachinist430/tur`
- Workflow: `Packages-TUR` (`.github/workflows/packages.yml`)
- Attempt: 3; push event on `master`
- Commit: `e1176628f60495647a07fe5bfc08effe1cf2d9d8`
- Commit title: `addpkg(tur/look): 0.7.6 (#3435)`
- Overall conclusion: failure
- Run page: https://github.com/MadMachinist430/tur/actions/runs/52418901257/attempts/3

## Timeline: observed workflow actions

All times are UTC on 2026-12-29. Per-job intervals below come from the job records; final errors are confirmed in those jobs' logs.

| Job | Job-recorded interval | Last source failure | Conclusion |
|---|---|---|---|
| `x86_64` | 14:27:07–14:31:36 | 14:31:31 | Failed |
| `i686` | 14:27:09–14:31:09 | 14:31:04 | Failed |
| `aarch64` | 14:27:13–14:31:30 | 14:31:22 | Failed |
| `arm` | 14:31:57–14:36:59 | 14:36:53 | Failed |
| `upload` | 14:36:59 | — | Skipped |

The log records show each architecture retrying the download three times at roughly 60-second intervals. Preparation steps and package linting completed before the build step. The package list began `anicraft cadcraft ...`; `look` appeared later. `Build packages` ended at the `anicraft` source failure with exit code 1, so subsequent package builds were not reached.

After that failed step, the jobs reported artifact-generation, checksum, and artifact-storage steps as successful. Those step results do not mean that `look` was compiled. The workflow's final `upload` job was skipped.

**Timestamp discrepancy:** run-level metadata says `run_started_at` 14:31:47, whereas the job records show three jobs starting between 14:27:07 and 14:27:13. These values conflict. This report preserves the per-job times as reported and does not infer a single run-wide duration from the inconsistent timestamps. Run metadata reports an update at 14:37:00.

## Confirmed package findings

### `anicraft` source fetch

At the run's commit, `tur/anicraft/build.sh` declares `TERMUX_PKG_VERSION="0.4.0"` and constructs:

```text
https://github.com/storytold/anicraft/archive/refs/tags/v0.4.0.tar.gz
```

The recipe declares SHA-256 `6fa962bbdfa65d34095ea796672664c893f628bced044cb3cfc04b75feaadc71`, but the archive fetch failed. **The attempt therefore did not verify that checksum against downloaded bytes.**

Each architecture log records HTTP 404 responses and then:

```text
Failed to download https://github.com/storytold/anicraft/archive/refs/tags/v0.4.0.tar.gz
Process completed with exit code 1.
```

### `look` lint

The lint log records these 15 checks as passing: layout, package name, end-of-line, file permissions, indentation, syntax, trailing whitespace, homepage, description, license, maintainer, API level, version/source URL, SHA-256 field, and build-in-source setting.

The version/source URL lint reported a tag/HTTPS check for `github.com/kunkka19xx/look`. This is a lint result, not evidence that the workflow downloaded or compiled `look`.

## Run-time evidence vs. later check

**At run time:** the job logs show the `anicraft` archive request returning 404 on 2026-12-29. The logs establish that the requested source was unavailable to those jobs; they do not establish why it was unavailable.

**Later check:** at approximately 00:48 UTC on 2026-12-30, the upstream `storytold/anicraft` tag list did not contain `v0.4.0`; `v0.3.0` was the highest stable tag shown. This was checked after the workflow. It is consistent with the 404s, but does not prove what tags existed at run time or that downgrading is appropriate.

## Next-attempt actions (recommendations, not actions already taken)

1. Confirm the intended AniCraft source/version with the package maintainer or upstream. Determine whether the expected `v0.4.0` release should be published, whether another release is intended, or whether the recipe should use a specific commit/archive.
2. Only after that decision, align the recipe version and source URL. Recompute the archive SHA-256 and verify it against the exact downloaded source. Do not substitute `0.3.0` without confirming recipe and patch compatibility.
3. Before rerunning the full matrix, verify the chosen URL is reachable, the archive is the intended source, the checksum matches, and `anicraft` builds on the required architectures.
4. Then rerun the package workflow and confirm that `look` is reached by the build step.

## Success criteria for an equivalent four-architecture attempt

- The selected `anicraft` source downloads and matches its declared checksum.
- The `anicraft` build passes on all four target architectures, or the run's explicitly intended scope excludes it.
- The `look` build step is reached and succeeds in all four target architecture jobs if all four remain in scope.
- The upload job runs successfully and the workflow concludes successfully.

## Documentation-commit trigger note

This report is placed under `ci-reports/`. The `Packages-TUR` workflow's push path filters cover `tur/**`, `tur-multilib/**`, `tur-hacking/**`, and `tur-nightly/**`; they do not cover `ci-reports/**`. Therefore, this documentation-only commit should not trigger `Packages-TUR`. This says nothing about other workflows that may have different triggers.
