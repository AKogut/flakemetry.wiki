# Branching & Git Workflow

Flakemetry uses **trunk-based development**: `main` is always releasable, and all work lands
on it through short-lived branches merged by pull request. The rules a contributor needs are in
[CONTRIBUTING.md](https://github.com/AKogut/flakemetry/blob/main/CONTRIBUTING.md); this page
adds how `main` is protected and how the repository is set up to merge.

## Branch model

```
main  ──●──────●──────●──────●───────►   (protected, always green, always releasable)
         \      \      \
          feat/  fix/   chore/           short-lived, one concern, deleted on merge
```

- `main` takes changes only through a pull request. Direct pushes, force pushes and deletion are
  blocked.
- Branches are short-lived and scoped to one issue or one concern.
- Every pull request is squash-merged, and its branch is deleted on merge.

## Branch naming

```
<type>/<issue-number>-<short-kebab-summary>
```

| Prefix | For |
|---|---|
| `feat/` | new capability |
| `fix/` | bug fix |
| `perf/` | a change made to be faster or cheaper |
| `test/` | tests only |
| `chore/` | tooling and maintenance |
| `refactor/` | internal change, no behaviour change |
| `docs/` | documentation and ADRs |
| `ci/` | build, CI and release |
| `spike/` | throwaway exploration |

Examples from the history: `feat/341-teams`, `fix/404-matrix-jobs-lose-results`,
`perf/358-rollups-in-sql`, `docs/78-contributor-program`. A change with no issue behind it
drops the number, as in `fix/partial-outage-scoring`. Dependabot's branches start with
`dependabot/`, and a version pull request is cut from `release/<date>` (see
[Release flow](#release-flow)).

## Commits and pull request titles

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <summary>
```

A squash merge uses the PR title as the commit title and the PR body as the commit body, so the
PR title is the line that lands on `main`. Titles are a plain lower-case sentence that says what
changed. From the history:

```
fix: a full-size suite could not be ingested at all
perf: score a run in a fixed number of queries, not one per test
test(worker): give the history query test time to process its runs
build(deps): lift glob to 14.0.2 for GHSA-3g3m-2fjr-6pw4
```

Types: `feat`, `fix`, `perf`, `test`, `chore`, `refactor`, `docs`, `ci`, `build`. The scope, when
there is one, is the package, app or area (`worker`, `deps`, `api`).

## Pull request rules

Every change lands through a pull request that:

- links its issue with `Closes #NN` when there is one;
- passes the required checks, `ci (node 22)` and `ci (node 24)`;
- has every review conversation resolved;
- includes a [changeset](https://github.com/AKogut/flakemetry/blob/main/CONTRIBUTING.md#changesets)
  when it touches a published package;
- is squash-merged.

## How `main` is protected

`main` is protected by a repository ruleset named `main`, which replaced classic branch
protection in [#395](https://github.com/AKogut/flakemetry/pull/395).

| Rule | Setting |
|---|---|
| Require a pull request | on |
| Required approvals | `0` |
| Dismiss stale approvals on new commits | on |
| Require conversation resolution | on |
| Allowed merge method | squash only |
| Required status checks | `ci (node 22)` and `ci (node 24)`; the branch does not have to be up to date with `main` |
| Linear history | required |
| Force pushes and deletion | blocked |
| Bypass | repository admins, on a pull request only, never with a direct push |

Not enabled yet: required approvals above zero and signed commits.

## Repository merge settings

- **Squash merge only.** Merge commits and rebase merges are disabled.
- **Delete branch on merge.**
- **Auto-merge** is enabled, so a pull request can be queued to merge once its checks pass.
- **Squash commit** title is the PR title; body is the PR body.

## Release flow

1. Pull requests land on `main` with their changesets, which accumulate there.
2. Someone cuts a release by hand, so the version pull request runs CI like any other:

   ```bash
   git switch -c release/$(date +%F) origin/main
   pnpm changeset version
   git commit -am "chore: version packages"
   gh pr create --title "chore: version packages" --fill
   ```

3. Merging it publishes every bumped `@flakemetry/*` package to npm with provenance, tags it and
   creates its GitHub release. The `release` workflow does this with the built-in
   `GITHUB_TOKEN`, never opens pull requests itself
   ([#488](https://github.com/AKogut/flakemetry/pull/488)), and runs in the `release`
   environment, which only `main` can deploy to
   ([#473](https://github.com/AKogut/flakemetry/pull/473)).
4. The same run creates the product release, a dated tag such as `v2026.12.16.2` that covers the
   whole repository. It gives the container images that name, moves the `v1` tag the GitHub Actions
   are used by, and publishes a snapshot of the documentation
   ([Versions and compatibility](https://akogut.github.io/flakemetry/reference/versioning)).
5. Changesets merged after a version pull request was cut wait for the next one.

The pytest plugin is released separately, by pushing a `pytest-flakemetry-v*` tag.

The development setup, the map of the repository and how the tests work are in the
[development guide](https://akogut.github.io/flakemetry/contributing/development).
