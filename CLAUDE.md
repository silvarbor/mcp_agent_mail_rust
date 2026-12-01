@AGENTS.md

# Silvarbor fork

This checkout is the Silvarbor fork of MCP Agent Mail, `silvarbor/mcp_agent_mail_rust`. `AGENTS.md` above is upstream's file, and the fork keeps it identical to upstream. Where the fork departs from it, the rules below apply. The README section "Maintaining the Silvarbor fork" holds the fork's procedures.

## Repositories

- Pass `--repo silvarbor/mcp_agent_mail_rust` to every `gh` command. Without it, `gh` targets upstream.
- Upstream, `Dicklesworthstone/mcp_agent_mail_rust`, merges no outside pull requests. Report a fix to upstream as an issue through `contribute:open-upstream-issue`, and only on the Operator's yes naming that repository.
- The fork has one long-lived branch, `main`, and no `master`. Skip `git push origin main:master`.
- ACFS checksums, crates.io publishing and upstream releases belong to upstream. Skip them.

## Changes, merges and deployments

- Changes for the fork live in `silvarbor/changes`, Product `agent-mail`, as `spx/local/changes.md` declares.
- `spx/local/merging.md` declares how a change reaches `main`. A merge into `main` needs the Operator's yes.
- Create the branch, commit and open the pull request without asking. Only the merge takes the Operator's yes.
- Never ask whether to do work that your assignment, your rank, or an authorization already gives you. Do the work and report it.
- Merge upstream in when one of its changes brings a benefit, as one fixed upstream commit, by the README procedure.
- When you observe a problem, first read upstream's commits since the commit in `.github/fork-ci/upstream-base`. If upstream fixed it, take the fix by an upstream merge. If not, fix it in the fork and check it for an upstream report.
- The live Agent Mail service on `127.0.0.1:8765` changes only on the Operator's yes. A test instance gets its own port, storage root, database and an empty configuration directory.

## Builds on this host

- `rch`, `br` and `ubs` are not installed. Builds run locally.
- Run builds with `nice -n 19`, two build jobs and two test threads.
- Always set `CARGO_TARGET_DIR` to the shared target directory `upstream-integration/target` next to the bare repository, also for `am e2e run` and the suite scripts.
- Never build a second source tree into the shared target.

## Disk space

Every session and the live service share one volume, `/System/Volumes/Data`. You manage its space yourself.

- Before a build, a seed, a copy or a test run, estimate what it writes and check `df -h /System/Volumes/Data`. Start it only when at least 50 GB stay free after it.
- Keep a test store small: a few hundred messages, and extrapolate from there. An archive takes about 0.7 MB of Git data for each message to 20 recipients.
- When you no longer need them, remove the test stores, scratch copies and build outputs your session created. For these files this departs from RULE NUMBER 1 of `AGENTS.md`.
- Remove them only with `trash` (`/usr/bin/trash`), never with `rm`, `cargo clean` or any other permanent delete. The Trash stays on the same volume, so its space returns only when the Operator empties it; count the Trash in your `df` check.
- The shared target holds every session's build outputs. Move a build output of it to the Trash only while no other session builds into it, and check `ps` for a running `cargo` or `rustc` first.
- Remove nothing another session or the Operator created.
