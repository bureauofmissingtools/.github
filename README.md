# Bureau of Missing Tools agent instructions

[ORG-AGENTS.md](ORG-AGENTS.md) contains the public instructions shared by
participating repositories. Keep project details and private configuration in
the repositories that own them. The file has a distinct name so it does not
serve as this repository’s own `AGENTS.md`.

## Publish an update

Push a change to [ORG-AGENTS.md](ORG-AGENTS.md) on `main`. The
[publisher](.github/workflows/publish-org-agents.yml) dispatches each registered
repository’s sync workflow on `main`. Each consumer reads the latest source at
run time. Dispatch success confirms that GitHub accepted the requests. Check
the destination runs for commit or pull request results. To retry, dispatch the
publisher manually on `main`, or run **Sync organization agent instructions**
in a single destination. Repeating a dispatch is safe.

The first sync prepends a marked block to the root `AGENTS.md`. Subsequent
runs replace only the text inside that block and skip unchanged files. Keep
local guidance outside the markers. Nested instruction files stay untouched.
If a marker is missing, duplicated or out of order, restore the pair and rerun.

## Review changes

By default the workflow commits directly to `main` using the destination
repository’s built-in Actions token. It needs no personal token or deploy key.

[Pancake](https://github.com/bureauofmissingtools/pancake/actions/workflows/sync-org-agents.yml)
uses a review branch. The workflow verifies the signed Actions commit,
checks that only `AGENTS.md` changed and matches its content to the expected
digest. A fine-grained token in the `agent-instructions` environment opens the
pull request so GitHub runs CI. The built-in Actions token requests a squash
merge once the required checks pass. No automated review is submitted.

If a check fails, inspect the pull request. A closed PR stays closed. If a sync
branch has been edited by hand, the workflow stops to protect those changes.
For a credential error, renew `ORG_AGENTS_PR_TOKEN` in the environment restricted
to the `main` branch. Grant the token **Pull requests** read and write on Pancake
only, with the required read-only metadata access. Never commit the token.

## Add a repository

1. Create a root `AGENTS.md` on `main` with local guidance and a direct link
   to the repository’s Linear initiative outside the sync markers. Keep the
   workspace link and team key in `ORG-AGENTS.md`.
2. Copy [Strato’s caller](https://github.com/bureauofmissingtools/strato/blob/main/.github/workflows/sync-org-agents.yml)
   to `.github/workflows/sync-org-agents.yml`. If the branch requires pull
   requests, copy [Pancake’s caller](https://github.com/bureauofmissingtools/pancake/blob/main/.github/workflows/sync-org-agents.yml)
   instead. For the latter, configure a main-only environment and a separate
   fine-grained token scoped to that repository as described above. Enable
   auto-merge and allow squash merges while retaining required checks.
3. Register the repository in the publisher environment below. Grant the
   corresponding private GitHub App access to the new destination.
4. Commit the workflow, run it manually, and compare the managed block with
   [the source](ORG-AGENTS.md). Run it again to check that it skips the commit.

The [reusable workflow](.github/workflows/sync-org-agents.yml) supports Bureau
repositories with a `main` default branch. Callers pin the workflow code by
commit, but always read the latest Markdown on `main` as data. To roll out a
workflow code change, review it and update the pinned commit in each caller.

## Publisher access

Keep the `agent-publisher` environment restricted to the `main` branch. The
publisher runs without checkout or repository permissions. Its environment
secrets are:

- `AGENT_TARGETS` holds whitespace-separated `owner/repo` names. Keep private
  names out of this public repository and its logs. Failure numbers refer to
  the sorted, deduplicated list for that owner, starting at 1.
- Each account owns a private GitHub App installed only on its participating
  repositories. Grant Actions read/write and the required metadata read access.
  Disable webhooks. Store the installation owner login, app client ID and signing
  key as `BUREAU_OWNER`, `BUREAU_CLIENT_ID` and `BUREAU_PRIVATE_KEY`. Use the
  `EXTERNAL_` prefix for the second owner. Rotate keys by updating the secret,
  testing a dispatch and revoking the previous key.

Each job mints a short-lived installation token for its owner. The pinned
token action revokes it during job cleanup. A failure for one owner does
not cancel delivery to the other.

The publisher only sends a workflow dispatch for `sync-org-agents.yml` on
`main`. Destinations retain ownership of writes and review policy. An external
consumer needs its own owner-guarded sync implementation. If delivery fails,
check app installation, repository selection and workflow availability, then rerun.
