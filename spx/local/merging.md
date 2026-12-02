# Merging

The fork's changes reach `main` of `silvarbor/mcp_agent_mail_rust` through a pull request.

## Transport

transport: manage-github-pr

Pass `--repo silvarbor/mcp_agent_mail_rust` to every `gh` command. Without it, `gh` targets upstream.

## Local deterministic verification

Before the push that opens or updates a pull request, run from the worktree root, with `nice -n 19`, two build jobs and `CARGO_TARGET_DIR` set to the shared target directory:

```bash
cargo check --workspace --all-targets
cargo check --workspace --lib --bins
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --check
```

Run the tests of the crates the change touches with `cargo nextest run`. The full suite runs on CI, not locally.

## Merge readiness

`MERGE_READINESS` requires, on the pull request's current head:

- every job of `.github/workflows/fork-ci.yml` terminal-green, the jobs started only by hand excepted;
- a Review of that head by Agent Mail Advisor 1, sealed `approved` with no finding.

## Merge command

The default: `gh pr merge <pr-number> --repo silvarbor/mcp_agent_mail_rust --merge --delete-branch=false`, then delete the branch on the fork and locally.

The fork has no `master`. Push nothing to `master`.

## Deployment

The live Agent Mail service on `127.0.0.1:8765` runs a fork build from a tagged commit on `main`, as the README's "Publishing a fork build" describes. No deployment runs as part of a merge.
