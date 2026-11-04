# RFDRepoMan

An MCP server that gives an AI agent scoped git and GitHub operations, and nothing broader. Every action is a named, typed tool. There is no shell passthrough, no force push, and anything consequential refuses to run until the caller passes `confirmed=True`.

It was built so coding agents could push branches, open and merge pull requests and check CI across several repositories and accounts, without being handed a terminal.

## The guardrails

| Guardrail | How it works | Where |
|---|---|---|
| No shell passthrough | No tool accepts a raw command string or concatenates caller text into a command. Each operation is its own function. | ADR-001, `repoman/git_actions.py` |
| No force push | Force push is not exposed at all. | ADR-002 |
| Confirmation gate | `push`, `merge`, `merge_pr`, `create_pr`, `set_visibility` and `delete_remote_branch` return a refusal unless `confirmed=True`. | `repoman/gate.py` |
| Opt-in merge policy | A repo can declare `require_ci_pass`, `min_coverage` and `protected_branches` in its state file. Merges that fail the policy are refused. An override needs `override_policy=True` and a written reason, and is recorded as an audit event. | `repoman/policy.py`, ADR-003 |
| Credentials from the environment only | Tokens are read per account from environment variables, never from tool arguments or files in the repo. The GitHub CLI fallback is off unless explicitly enabled, and its logs redact token-shaped strings. | `repoman/config.py`, ADR-004 |
| Bounded reconciliation | Status sweeps across many repos run under per-account and global time budgets, with a cache, so one slow account can't hang the agent. | `repoman/reconcile_cache.py`, ADR-005 |

`SECURITY.md` explains the threat model: a tool that can read code, reach GitHub and act for you is exactly the combination to treat carefully.

## Tools

37 tools in five groups:

- **Local git:** `repoman_fetch`, `repoman_status`, `repoman_pull`, `repoman_commit`, `repoman_create_branch`, `repoman_checkout`, `repoman_push`*, `repoman_merge`*
- **GitHub:** create*, merge*, close and comment on PRs; request reviews; list PRs, forks and remote branches; create forks and branches; delete remote branches*; set visibility*; issues and milestones; update a project item's status
- **CI:** list workflow runs, latest status for a branch, read coverage, check branch protection
- **Verification:** read a repo's state file, verify its test floor, verify the working tree is clean, record a manual proof, and check a repo's local phase against GitHub
- **Setup:** `generate_token_setup_url`, which builds a GitHub fine-grained token page with the minimum permissions pre-filled (it makes no network call and stores nothing), and `github_reconcile_status` across configured accounts

\* needs `confirmed=True`

## Setup

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/rfd62794/RFDRepoMan
cd RFDRepoMan
uv sync
```

Configure with environment variables (see `.env.example`):

```bash
RFD_REPOMAN_ROOT=/absolute/path/to/your/repositories
RFD_REPOMAN_ACCOUNTS=your-github-account
RFD_REPOMAN_GH_TOKEN_YOUR_GITHUB_ACCOUNT=<fine-grained token>
```

`docs/TOKEN_SETUP.md` covers which token permissions it needs.

Add it to an MCP client such as Claude Desktop:

```json
{
  "mcpServers": {
    "repoman": {
      "command": "uv",
      "args": ["--directory", "/absolute/path/to/RFDRepoMan", "run", "python", "-m", "repoman.server"]
    }
  }
}
```

## Tests

```bash
uv run pytest
```

75 tests, grouped by build phase. The last recorded certified floor was 74 passing, at Phase 12.

## Status

Phase 12 is implemented. GitLab and Bitbucket are stubs only. Live checks of the GitHub CLI fallback were still pending at the last update.

## License

MIT
