<!--
GitHub Actions syncs these instructions from bureauofmissingtools/.github/ORG-AGENTS.md
into participating repositories. For setup and manual updates, see
https://github.com/bureauofmissingtools/.github/blob/main/README.md
-->

# Bureau of Missing Tools engineering standards

## Organization accounts

- [Bureau of Missing Tools website](https://missingtools.dev)
- [GitHub organization](https://github.com/bureauofmissingtools)
- [Hugging Face organization](https://huggingface.co/missingtools)
- [Linear workspace](https://linear.app/missing-tools) · team `BUE`
- PyPI organization `missingtools` was requested. Confirm approval before using it for releases.

## Work tracking

- Use the initiative linked in the repository’s own instructions. Search for matching issues and projects before creating records. Track exploration separately from delivery commitments.
- Automatically update issue and project statuses, blockers and milestones as work progresses. On completion, record the outcome, date and links to relevant commits, pull requests or experiments. If Linear is unavailable, report what remains to sync.

## Engineering and interfaces

- Preserve strict type checks. Fix compiler and linter errors. Avoid suppressions and justify any necessary exception at the narrowest scope.
- Test behavior changes, including error paths and edge cases. Never weaken tests, coverage requirements or lint rules just to pass CI.
- Prefer event-driven updates for real-time progress and state changes. Restore current state on reconnect.
- Keep interfaces keyboard accessible, make focus visible and expose meaningful names, roles, values, states and actions to assistive technology. Check web layouts at phone and desktop widths.

## Performance and design

- Make the fastest correct implementation the default. Measure representative workloads before and after changes, including startup, repeated use and resource consumption. Verify correctness and coverage with the regression suite.
- Challenge existing architecture when it limits performance. Seriously evaluate a ground-up rewrite alongside incremental changes. Replace slower designs when measurements justify it. Keep compatibility layers only for a demonstrated need, and document breaking changes and migration steps.

## Infrastructure and releases

- Manage web infrastructure through OpenTofu. Run production plans, infrastructure changes and deployments only through the designated GitHub Actions workflows. Never run a production plan or apply locally, deploy directly with Wrangler or edit production through a dashboard.
- Keep credentials, infrastructure state and saved plans out of Git and logs.
- Before reporting deployment success, verify the deployed revision and live service. Where the workflow checks the plan and runs a follow-up plan, confirm the guard passed and no unexpected changes remain.
