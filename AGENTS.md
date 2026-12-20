# Project general coding standards

## General guideline

- Always check all codebase and project structure before adding any code.
- Stay consistent with current code & style.
- Optimize components and pages for performance.

## Git preferences

Keep `beta-version` permanently. Never delete it locally or on GitHub, including after a merge. Before merging, verify that automatic deletion of the branch is disabled or prevented.

1. Start all work on `beta-version`. Make changes, commit, and push to that same branch.
2. Test the pushed changes on beta.
3. Once tests pass, report the results and ask the user for approval to open a pull request from `beta-version` to `main`.
4. After the user explicitly approves, open the pull request and merge it into `main` as soon as required checks and branch protections allow. No additional user approval is needed for the merge.
