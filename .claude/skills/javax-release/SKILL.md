---
name: javax-release
description: Release the javax variant of glsp-server and glsp-eclipse-integration, from picking the mainline PRs to the published update site.
disable-model-invocation: true
---

# javax release

The javax variant (`X.Y.Z.javax`) serves adopters who have not migrated yet: an older Eclipse target platform, Jetty 10 with `javax.*` websockets, and a JDK 17 build (`glsp-eclipse-integration` pins Tycho 2.7.5, which fails on JDK 21). It lives on the long-lived `javax` branch of `glsp-server` and `glsp-eclipse-integration`. Each javax release mirrors a published mainline release `vX.Y.Z`: it **picks** the mainline PRs that apply safely onto `javax`, gets a changelog section and a version bump, and is published by the `release.yml` on `javax` when the signed tag `vX.Y.Z.javax` is pushed.

The picking is your judgement; the user approves it. The CLI owns what must be exact: `prepare` bumps the version and opens the release PR into `javax`, `tag` pushes the signed tag. The **gate** is the committer's **rebase merge** of the release PR (a rebase merge keeps every pick as its own commit). The javax variant has no GitHub release and no switch to a next version.

## Inputs

- **repos**: `glsp-server`, `glsp-eclipse-integration`, or both (the **train**: server first, since the eclipse target platform points at `server/p2/releases/X.Y.Z.javax`).
- **version**: the mainline version `X.Y.Z`; the release is `X.Y.Z.javax`.

## Setup

Follow the Setup of the [release skill](../release/SKILL.md) (worktrees of the user's checkouts, rehearsal clones, CLI build), with `javax` in place of `<default>`. Then:

- Reset `<dir>` to `origin/javax` only before Step 3 and before `tag`. `prepare` runs on top of your picks, so never reset before it.
- Point `JAVA_HOME` at a JDK 17 for every Maven run and every CLI command; `prepare` refuses another JDK for `glsp-eclipse-integration`.
- `<prev>` is the mainline version of the latest javax tag: `git describe --tags --exact-match origin/javax` gives `v<prev>.javax`.

## Per repo

Find the phase from GitHub, act, and loop until the repo is done. Keep a checklist of repos and phases in your replies.

| Phase | How you see it | Action |
| --- | --- | --- |
| **idle** | No tag `vX.Y.Z.javax`, no PR from `release-vX.Y.Z.javax` | Preconditions, then Pick (below) |
| **pr-open** | `gh pr list --repo <slug> --head release-vX.Y.Z.javax` | Red checks: Failures. Green: ask the committer to review and **rebase merge** the PR |
| **merged** | The PR is merged, `gh api repos/<slug>/git/ref/tags/vX.Y.Z.javax` is a 404 | Wait for green `ci.yml` on the head of `javax`, tell the user, then `glsp tag X.Y.Z.javax` |
| **publishing** | `gh run list --repo <slug> --event push --branch vX.Y.Z.javax` | Red runs: Failures |
| **published** | All of these runs are green | Done: report `https://download.eclipse.org/glsp/<server or ide>/p2/releases/X.Y.Z.javax` (and Maven Central for `glsp-server`) |

`tag` signs with the user's key and can prompt for the passphrase in the foreground; tell the user before you run it. Waiting and watchers work as in the release skill.

## Preconditions

- **Mainline released**: tag `vX.Y.Z` exists and its publishing runs are green.
- **Branch state**: `origin/javax` is exactly on `v<prev>.javax`, or a commit after it that is a fix merged into `javax` on purpose (ask the user about anything else). The latest push run of `ci.yml` on `javax` is green.
- **Not released yet**: no tag `vX.Y.Z.javax` and no open PR from `release-vX.Y.Z.javax`; otherwise continue at that phase.
- **Dependencies** (`glsp-eclipse-integration` only): `glsp-server` `X.Y.Z.javax` is published (`server/p2/releases/X.Y.Z.javax/p2.index` exists), and `@eclipse-glsp/client@X.Y.Z` is on npm.
- **Environment**: as in the release skill, plus a JDK 17.

## Pick

### Step 1: List the candidates

```bash
git log --reverse --first-parent --format='%H%x09%an%x09%s' v<prev>..vX.Y.Z
```

Drop the PRs `javax` already has: its subject `(#n)` appears in `git log --format=%s $(git merge-base origin/javax vX.Y.Z)..origin/javax`.

### Step 2: Classify every candidate

The **javax delta** is what keeps `javax` apart from mainline: the files in `git diff --name-only v<prev> v<prev>.javax`, ignoring hunks that only change the version.

- **skip**: version switches, release and changelog commits, `dependabot[bot]`, PRs that touch only `.github/**`, `.claude/**`, `.agents/**` or agent docs, and upgrades of what the javax delta pins (Jetty, target platforms, Tycho, the JDK, the p2 releng).
- **flag**: PRs that touch a javax delta file, PRs mixing a skipped concern with a wanted one (a partial pick), PRs that build on a PR you skip (tests relying on new test tooling, code relying on an upgraded dependency), and doc-only PRs.
- **pick**: bug fixes, features and API changes in plugin, example and client code outside the javax delta. Client toolchain changes in `glsp-eclipse-integration` usually apply, since its client is the same as mainline's.

Read the PR (`gh pr view <n> --repo <slug> --json title,body,files`) whenever its subject does not decide the class. Show the user one table of every candidate with class and reason, and resolve each flag with them. The step is done when every candidate is pick or skip and the user approved the table.

### Step 3: Apply

Create a local branch from `origin/javax` and pick in mainline order:

```bash
git cherry-pick -x <sha>
```

- **Conflict** in a javax delta file: keep the javax side and port the mainline intent onto it if that is mechanical. A conflict you cannot resolve mechanically: `git cherry-pick --abort`, then ask the user whether to skip or adapt the PR.
- **Partial pick**: `git cherry-pick -x -n <sha>`, restore the excluded files with `git checkout HEAD -- <files>`, commit with the original message plus one line naming what was left out.

Build after the last pick with the Maven steps of the branch's `.github/workflows/ci.yml` under JDK 17; fix or drop the pick that breaks it, with the user. The client of `glsp-eclipse-integration` may fail to compile until `prepare` bumps the `@eclipse-glsp/*` dependencies to `X.Y.Z`; that is expected here, and `prepare` builds it again.

### Step 4: Changelog

Insert a section above the first `## ` heading of `CHANGELOG.md`, keeping its format:

```markdown
## vX.Y.Z.javax - active

### Changes

### Potentially Breaking Changes
```

For each picked PR copy its entry, sub-items included, verbatim from `git show vX.Y.Z:CHANGELOG.md` (find it by `pull/<n>)`), under the same subsection. Rewrite the entry of a partial pick to what was picked. A PR without a mainline entry gets none. Drop a subsection that stays empty. Commit with `Update changelog`.

### Step 5: Review and prepare

Show the user `git log --oneline origin/javax..HEAD` and the changelog diff. After their approval:

```bash
glsp prepare custom X.Y.Z.javax
```

Run it in the background: it bumps the version, builds the whole repository, and pushes `release-vX.Y.Z.javax` with the PR into `javax` only after a green build. If it fails after the push, delete the remote branch before you rerun it. The repo is now **pr-open**.

## Failures

Diagnose and handle red runs as in the Failures section of the release skill. A fix for the open release PR goes onto `release-vX.Y.Z.javax`; anything else goes through a PR into `javax`.

## Rehearsal

As in the release skill. The fork needs a `javax` branch with the javax workflows: push `origin/javax` of the upstream repository to it first.
