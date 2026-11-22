## Branches

`main` is the default branch. Every change reaches it through a pull request, and every merge to `main` publishes a release.

## Workflows

| Workflow | File | Runs on | Does |
|---|---|---|---|
| Build | `debug_build.yml` | Pushes and pull requests to `main`, except Markdown-only changes; manual runs | Validates the Gradle wrapper, builds debug and release, and uploads the APKs, companion packages and unstripped native libraries as run artifacts. Merges Dependabot pull requests that stay within the same major version. |
| CD / Release | `cd-release.yml` | Pushes to `main` | Tags the next version and attaches the APKs and companion packages to its release. |
| Sync with Termux:X11 | `sync-upstream.yml` | Mondays at 06:30 UTC; manual runs | Merges Termux:X11's `master` and opens a pull request. |
| Clean up workflow runs | `cleanup-runs.yml` | Sundays at 03:41 UTC; manual runs | Deletes runs older than 13 weeks and Dependabot runs with no pull request in this repository. Manual runs only list them unless `dry_run` is turned off. |

The `Update Nightly Release` step in `debug_build.yml` only runs in `termux/termux-x11`, so it does nothing here.

## Releases

`cd-release.yml` runs in two jobs:

1. **Release** calls the shared action `ixyzdev/gitops-public/actions/release`, which picks the next version from the commit messages since the last tag and publishes a `v<version>` tag and release. When it publishes no version, the next job is skipped.
2. **Attach the APK** checks out that tag, writes the version into `lorie/version.gradle` (only inside the runner), runs `./gradlew assembleRelease :shell-loader:buildCompanionPackage` and uploads:
   - `quest-x11-<version>-universal.apk`
   - `quest-x11-<version>-universal-sharedUid.apk`
   - `quest-x11-<version>-all.deb`
   - `quest-x11-<version>-any.pkg.tar.xz`

   It then adds to the release notes the Termux:X11 version the build is based on and a link to the tagged source, as GPL-3.0 asks.

The second job exists because a tag pushed with `GITHUB_TOKEN` does not start other workflows. Release runs are queued (`queue: max`), so each merge gets its own release even when several land close together.

## Commit messages

Versions come from commit messages, so they follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:` for a new feature, `fix:` for a bug fix, and `feat!:` or a `BREAKING CHANGE:` footer for a breaking change.

## Staying in sync with Termux:X11

quest-x11 follows Termux:X11's `master` and keeps its own changes small so merges stay easy.

Every Monday, `sync-upstream.yml` fetches `termux/termux-x11` `master` and:

- if `main` already contains it, closes any open "Sync with Termux:X11 needs a manual merge" issue;
- if the merge is clean, commits it on `sync/upstream`, opens or updates the pull request `chore: sync with termux-x11` against `main`, and starts the Build workflow on that branch;
- if the merge conflicts, or upstream changed its workflows and the repository has no `SYNC_DEPLOY_KEY` secret, opens (or comments on) the manual-merge issue with the exact commands to finish it.

After each merge the workflow deletes `.github/dependabot.yml` and `.github/workflows/update-wrapper.yml` again. quest-x11 removed them on purpose, and a merge would bring them back.

`GITHUB_TOKEN` cannot push commits that touch `.github/workflows`. To let the sync push those too, add a deploy key with write access and store its private key as the `SYNC_DEPLOY_KEY` secret.

## Differences from Termux:X11

| Change | Issue |
|---|---|
| XR pointer touch mode | [#1](https://github.com/ixyzdev/quest-x11/issues/1) |
| Own README, issue template and security policy; Termux's automation turned off | [#2](https://github.com/ixyzdev/quest-x11/issues/2) |
| Own package `dev.ixyz.questx11`, name and companion package `quest-x11` | [#3](https://github.com/ixyzdev/quest-x11/issues/3) |
| Weekly sync with Termux:X11 | [#4](https://github.com/ixyzdev/quest-x11/issues/4) |
| Releases with the APK attached | [#5](https://github.com/ixyzdev/quest-x11/issues/5) |

The XR pointer mode is also proposed to Termux:X11 in [termux/termux-x11#1176](https://github.com/termux/termux-x11/pull/1176). If it is merged there, the official app is enough for the Quest.

## License

quest-x11 is distributed under the GPL-3.0, like Termux:X11. The README keeps the dated list of changes that section 5a of the license asks of a modified version.
