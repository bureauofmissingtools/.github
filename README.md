# Bureau of Missing Tools agent instructions

[ORG-AGENTS.md](ORG-AGENTS.md) contains the public instructions shared by
participating repositories. Keep project details and private configuration in
the repositories that own them. The file has a distinct name so it does not
serve as this repository’s own `AGENTS.md`.

## Publish an update

Edit [ORG-AGENTS.md](ORG-AGENTS.md) on `main`. Each participating repository
checks for changes every six hours. For an immediate update, open **Actions**
in the destination repository, choose **Sync organization agent instructions**,
select **Run workflow**, and run it on `main`.

The first sync prepends a marked block to the root `AGENTS.md`. Subsequent
runs replace only the text inside that block and skip unchanged files. Keep
local guidance outside the markers. Nested instruction files stay untouched.
If a marker is missing, duplicated or out of order, restore the pair and rerun.

## Review changes

By default the workflow commits directly to `main` using the destination
repository’s built-in Actions token. It needs no personal token or deploy key.

[Pancake](https://github.com/bureauofmissingtools/pancake/actions/workflows/sync-org-agents.yml)
uses a review branch. When policy allows, the workflow opens a pull request.
Otherwise, follow the comparison link in the run summary to open it. Check
the diff and merge through the required checks. Repeated syncs reuse the same
branch for identical output. If the source changes while review is pending,
use the latest branch and close superseded pull requests.

## Add a repository

1. Create a root `AGENTS.md` with the local guidance on `main`.
2. Copy [Strato’s caller](https://github.com/bureauofmissingtools/strato/blob/main/.github/workflows/sync-org-agents.yml)
   to `.github/workflows/sync-org-agents.yml`. If the branch requires pull
   requests, copy [Pancake’s caller](https://github.com/bureauofmissingtools/pancake/blob/main/.github/workflows/sync-org-agents.yml)
   instead. Use the review option whenever updates must run checks before merging.
3. Commit the workflow, run it manually, and compare the managed block with
   [the source](ORG-AGENTS.md). Run it again to check that it skips the commit.

The [reusable workflow](.github/workflows/sync-org-agents.yml) supports Bureau
repositories with a `main` default branch. Callers pin the workflow code by
commit, but always read the latest Markdown on `main` as data. To roll out a
workflow code change, review it and update the pinned commit in each caller.
