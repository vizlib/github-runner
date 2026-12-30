---
name: update-github-runner
description: Sync this fork (vizlib/github-runner) with upstream actions/runner and cut a matching custom release. Use whenever asked to "update the runner", "sync with upstream", "check for a new runner version", or "release the latest runner version". Mirrors https://github.com/vizlib/terraform-aws-fiplana/blob/main/docs/runbooks/github-runner-release.md and docs/upstream.txt in this repo.
---

# Update GitHub Runner (fork sync + release)

This repo is Vizlib's fork of `actions/runner`. Custom releases are cut by
rebasing `main` onto upstream `main` and then tagging a release that matches
the upstream version. This skill automates that end to end.

Always determine which **mode** applies before doing anything (see below),
since the destructive step (force-push to `main`) is only appropriate when a
human is present to confirm it.

## 0. Setup check

```bash
git remote -v
```

If `upstream` isn't configured:

```bash
git remote add upstream https://github.com/actions/runner.git
```

## 1. Check whether an update is needed

```bash
git fetch upstream --tags
git fetch origin

LATEST_UPSTREAM=$(git tag -l 'v*' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
CURRENT=$(git show origin/main:src/runnerversion)
```

Compare `LATEST_UPSTREAM` (strip the leading `v`) against `CURRENT`
(`origin/main`'s `src/runnerversion`) and against `origin/main`'s
`releaseVersion`:

```bash
git show origin/main:releaseVersion
```

- If `src/runnerversion` and `releaseVersion` both already equal the latest
  upstream version → **up to date, nothing to do.** Report this and stop.
- If `src/runnerversion` == latest upstream but `releaseVersion` differs →
  a sync happened but the release was never cut. Skip to step 3.
- Otherwise → a new upstream version exists. Continue to step 2.

**Patch releases on an upstream release branch.** Upstream sometimes tags a
patch release on `releases/m<minor>` and leaves `src/runnerversion` on its
`main` at the previous version (v2.339.1: tagged 2026-12-16, `main` stayed at
2.339.0). Then step 2 finds nothing to rebase, `src/runnerversion` never
reaches the latest tag, and the checks above would repeat "new upstream
version" forever while no release is cut. Detect it:

```bash
git merge-base --is-ancestor upstream/main origin/main && echo "main is synced"
git show "upstream/main:src/runnerversion"      # lower than LATEST_UPSTREAM
git diff --stat "${LATEST_UPSTREAM}" origin/main -- src
```

If `main` is synced, upstream `main`'s `src/runnerversion` is below
`LATEST_UPSTREAM`, and the diff shows only this fork's own patches plus
changes that upstream `main` has on top of the tag (every fix named in the
tag's `releaseNote.md` is on `main`), skip step 2 and cut the release in
step 3 with `TAG` set to `LATEST_UPSTREAM` without the leading `v` instead of
`$(cat src/runnerversion)`. If a fix of the tag is missing on `main`, stop
and ask a human.

## 2. Sync fork with upstream

```bash
git checkout main
git pull origin main --ff-only   # or --rebase if origin has moved
git rebase upstream/main
```

**Conflict handling — do not guess blindly.** This fork intentionally strips
upstream's community/CI-management workflows and files that don't apply to a
private fork (issue templates, dependabot config, stale-bot, close-bugs-bot,
close-features-bot, docker-buildx-upgrade, dotnet-upgrade, codeql.yml — see
commit `fd9d20e8` "chore: allow to build own fork"). When upstream modifies
one of these files after we deleted it, the rebase will hit a modify/delete
conflict. In that case:

1. Diff upstream's version of the file against what it looked like when we
   deleted it (`git show <upstream-commit>:<path>` vs `git show
   fd9d20e8^:<path>`). If it's a routine version bump / no functional change
   relevant to us, resolve by keeping it deleted (`git rm -f <path>`).
2. If upstream added genuinely new, relevant behavior to a file we deleted,
   stop and ask a human before resolving — don't silently drop new upstream
   functionality.
3. For any other conflict (not one of the known intentionally-removed
   files), stop and ask a human. Do not resolve unfamiliar conflicts alone.

After resolving each conflict: `git add/rm <file>` then `git rebase --continue`.

Verify the rebase fully caught up:

```bash
git merge-base --is-ancestor upstream/main main && echo "synced" || echo "NOT fully synced"
cat src/runnerversion
```

### Mode A — Interactive (human present)

```bash
git push origin main --force
```

This is a force-push to a shared branch — always confirm with the user
before running it, even if they invoked this skill directly.

### Mode B — Unattended / automated (e.g. from a scheduled job)

Never force-push directly. Instead, open a PR for a human to review:

```bash
git checkout -b sync/upstream-$(cat src/runnerversion)
git push origin HEAD
gh pr create --repo vizlib/github-runner \
  --base main \
  --title "Sync with upstream actions/runner $(cat src/runnerversion)" \
  --body "Automated upstream sync. Rebases main onto upstream/main $(git rev-parse upstream/main). Review the diff, then land it (see note below on how), and re-run this skill's release step afterwards."
```

**Do not rely on GitHub's merge button for this PR — none of the three
strategies (Merge, Squash, Rebase and merge) will work.** This branch already
contains replayed copies of this fork's own historical commits (version
bumps, Dockerfile tweaks, etc.) under new hashes, from rebasing onto
upstream. Any GitHub-side merge/rebase replays the PR's commits against
`main`'s *current* tip from scratch — which hits the exact same conflicts
already resolved locally, so GitHub reports the PR as not mergeable
(`mergeable`/`rebaseable` both `false`) regardless of strategy. A regular
merge commit does not sidestep this either, since the content conflicts
are real, not a rebase artifact.

Once the PR is reviewed and approved, land it by pushing the
already-resolved branch directly onto `main`:

```bash
git push origin <branch>:main --force
```

This is a force-push to a shared branch — always confirm with the user
before running it. GitHub will auto-detect that the PR's head commit is
now reachable from `main` and mark it merged automatically.

Stop here in Mode B — do not cut the release until the sync PR is landed,
since the release step must run against the real `main` afterwards.

## 3. Cut the release

Only after `main` (local, matching `origin/main`) has the target version in
`src/runnerversion`:

```bash
git checkout main
git pull origin main --rebase
git branch -D release 2>/dev/null || true

export TAG=$(cat src/runnerversion)   # or the upstream patch version, see step 1
git tag -d "v${TAG}" 2>/dev/null || true
git checkout -b release

echo "${TAG}" > src/runnerversion
echo "${TAG}" > releaseVersion
git commit -am "chore: release of ${TAG}"
git tag -a "v${TAG}" -m "chore: release of ${TAG}"
```

### Mode A — Interactive

```bash
git push origin "v${TAG}"
git checkout main
git merge --ff-only release
git push origin main
```

The merge-back is required, not optional: the tag push alone publishes the
release, but the version-bump commit only exists on the throwaway `release`
branch. Without merging it into `main`, `main`'s `releaseVersion` stays
stale forever, and the next sync/check will wrongly report "release not
cut" even though the release already shipped (this happened for real with
v2.337.0 — see PR #3, `release-2.337.0` → `main`).

### Mode B — Unattended / automated

Pushing a release tag directly is also unattended-unsafe (it immediately
triggers the public release build/publish). Instead open a PR carrying the
version-bump commit and let a human merge it:

```bash
git push origin release:release-${TAG}
gh pr create --repo vizlib/github-runner \
  --base main \
  --head release-${TAG} \
  --title "chore: release of ${TAG}" \
  --body "Bumps src/runnerversion and releaseVersion to ${TAG} to match upstream. Merging this PR is itself the publish trigger (see note below) — nothing further to push."
```

**Merging this PR is the one and only authorization point for the public
release — do not also push the `v${TAG}` tag afterward.** `release.yml`
triggers on any push that changes `releaseVersion`, and its `check` job runs
whenever the ref is `main` (not only on a tag push). So the merge itself
puts the bumped `releaseVersion` on `main`, which immediately runs
`check` → `build` → `release` → `publish-image` and publishes the release;
`softprops/action-gh-release` creates the `v${TAG}` tag itself as part of
that. A manual tag push after merging is redundant at best (it retriggers
`check`, which now fails fast on "release already created") and a race at
worst if it overlaps the merge-triggered run. Treat the merge as
irreversible: once it lands, the release is going out.

## 4. Verify (interactive mode only, after pushing the tag)

```bash
gh run list --repo vizlib/github-runner --limit 3
gh run view <run-id> --repo vizlib/github-runner
gh release view "v${TAG}" --repo vizlib/github-runner
```

Confirm: `check` job passes, all platform builds succeed (especially
`win-x64` / `win-arm64` — these are what Vizlib's self-hosted Windows
runners consume), `release` job publishes artifacts, and the tag shows up
under [releases](https://github.com/vizlib/github-runner/releases).

## After a release: the lab's Windows runners

The Windows machines of the lab do not update themselves (self-update is off,
because GitHub's package cannot run Windows containers). The workflow
`lab-runner-update.scheduled.yml` in `vizlib/fiplana-write` installs this
fork's latest release on them each night, one canary runner first, and runs a
job in a Windows container on the canary before the others follow. Its
runbook is `docs/runbooks/lab-runner-update.md` in that repository.

GitHub refuses runners that stay behind (documented: update within 30 days of
a new version; 2.337.0 was refused 10 days after 2.339.0 came out), and a
refused runner's Windows service stops for good. So a release PR that waits
for weeks is an outage in the making: that workflow opens an issue when this
fork is 5 days or more behind an upstream release.

A Linux build says nothing about the Windows container patch: 2.339.0 built
and released fine and failed every Windows container job at "Initialize
containers" (ServiceController 11.x without a net8.0 build).

## Rollback

If a bad release was tagged and pushed:

```bash
git push origin ":refs/tags/v${TAG}"
git tag -d "v${TAG}"
```

Then delete the GitHub Release from the Releases page if one was created,
and re-run step 3 with the correct version.
