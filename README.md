# pr-agent-settings

Org-wide Qodo Merge configuration. Every repo in this account/org that has the
Qodo GitHub app installed inherits:
- `.pr_agent.toml`  → tool configuration (review/describe/improve behavior)
- `codebase_standards/` → coding standards enforced on every PR

Precedence: repo-local `.pr_agent.toml` > this repo's global config > Qodo defaults.

## Setup
1. Create a repo named EXACTLY `pr-agent-settings` in the same account/org as
   your demo forks (name and default branch root location are hardcoded).
2. Push these files to the default branch.
3. Ensure the Qodo GitHub app's installation covers this repo too.
4. Open any PR in a covered repo → run `/review` → standards violations appear
   tagged as organization rules.

Directory names under `codebase_standards/` are hardcoded by Qodo:
`global/`, `groups/`, `metadata.yaml`, and files named `best_practices.md`.
