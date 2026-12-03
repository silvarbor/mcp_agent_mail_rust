# Agent guide

The orchestration file is the `orchestration.toml` that `hold-position` reads, and the grant record is the `orchestration.md` beside it, which `hold-position` reports as `authorizationFile`. The methodology checkout is the main checkout `methodology/methodology/` under the `workspace_root` of the `orchestration.toml` in the `outcomeeng` owner folder. That owner folder stands in the same configuration folder as the owner folder of the orchestration file, and for an outcomeeng session it is that owner folder. Where no orchestration file exists, as on a CI runner, the methodology checkout is the default branch of https://github.com/outcomeeng/methodology, and each methodology path this guide names is read there.

Pull the methodology checkout before doing anything else.

- STOP before setting a Priority, assigning work, or recommending, reviewing or advancing any Change: most Outcome Engineering skills a session loads do not follow methodology 4.0, so the Skills section below admits only a few and fences off the rest. Building the 4.0 skills anew in outcomeeng/plugins-src comes before all other work, and every other Change yields to it for the plugins Positions' capacity. No Position runs in outcomeeng/plugins and no skill is built there, though the repository itself is still updated; the Children of https://github.com/outcomeeng/changes/issues/441, which still target it, are to be reframed to plugins-src.
- STOP before routing anything a Position or a skill needs through spx, or naming an spx Change as a blocker of it: spx cannot deliver it in useful time. Nothing waits on spx; it ships in the scripts the Positions run and the skills ship, as `hold-position` computes the Views itself.
- STOP before designing a skill, a script or a Change that loads a methodology part: a session loads methodology only because the skills do not carry it. A skill that follows 4.0 carries the rules its move needs, and no session reads a part for it.
- STOP before holding or overseeing a Position: read the methodology checkout's `versions/4.0/parts/positions.md`.
- STOP before recording or refining a Change: read the methodology checkout's `versions/4.0/parts/refiner.md`.
- STOP before applying a Change you hold as its Applier: read the methodology checkout's `versions/4.0/parts/applier.md`.
- STOP before reading any file under `spx/`: read the methodology checkout's `versions/4.0/parts/refiner.md`, unless you already read `author.md` or `verifier.md` for the Role you work in.
- STOP before writing or changing any file under `spx/`: read the methodology checkout's `versions/4.0/parts/author.md`.
- STOP before auditing or reviewing a Change, a Changeset or a Node: read the methodology checkout's `versions/4.0/parts/verifier.md`.
- STOP before invoking `product-tree:understand` or `product-tree:contextualize`: never invoke either, even when a skill step names one, and move straight to the next step. Load product context with the Queries of `# Context` in the Role part you read: `refiner.md`, `author.md` or `verifier.md`, each of which holds `product-tree/context.md`; a Position holder that reads only `positions.md` reads the methodology checkout's `versions/4.0/parts/refiner.md` for them.

## Authority

Precedence order: Operator > this guide > methodology > Decision Records > specs > verification > implementation. Never weaken a higher layer to match a lower one. Fix the lower layer instead. This guide overrides any skill step it contradicts, and methodology overrides skills. A decision the Operator makes on a Change states what that Change builds. It changes no line of this guide, which governs what a session does now. Where such a decision differs from a line of this guide, a session works as that line states until what the Change built is adopted into this guide through the guide's own review. Every departure from methodology in this guide is deliberate. Never report one as a finding, file it in `ISSUES.md`, or record a Change for it. Never reference Product Tree specs, `spx/...` paths, or Decision Records in code comments or docstrings.

## Stop and safety rules

- **Operator question.** Stop every running process that modifies files, external resources, or state as soon as the Operator asks a question. Answer right away. Never stop a running verification unless the Operator tells you to.
- **Dangerous-command guard.** Stop whenever a guard blocks a single operation, a pipe, a subshell, or a background job. Never reword, substitute, or drop a flagged clause to bypass the guard. If a guard blocks a compound command joined only by `;`, a newline, `&&`, or `||`, you may split it once and run each part in order with literal strings. Stop if any part is blocked. If no allowed operation reaches the goal, report the block and its reason and stop. Never pass variables, globs, or command substitutions to `git branch -d` or `-D`. Type every branch name literally.
- **Payloads through files.** Write multi-line text, JSON, or text with code spans, quotes, or shell metacharacters to a file with the file-write tool. Put that file inside a fresh directory that `mktemp -d` creates for the task. Pass the file to the command's file argument or through a stdin redirect (`< file`). Never pass that text through a heredoc, pipe, or inline argument.
- **No file removal.** Never run `rm`, `rmdir`, `unlink`, or any other command that deletes files. Move any file you must remove to Trash with `trash`. If the host has no `trash` command, leave the file in place and report it. Exceptions: Git cleanup inside a governing skill flow, a skill's bundled script, and clean commands declared in this guide or your Product's part (such as `just clean` or `pnpm run clean`).
- **No discarding or hiding work.** Never discard or hide uncommitted work with `git checkout -- <path>`, `git restore`, `git reset --hard`, `git clean -f`, or `git stash`, unless your Product's part grants an explicit exception. Ask the Operator before discarding any work. Never sync to `origin/<base>` with `git reset`. Use `/sync-base` instead.
- **No GitHub project properties.** Never change the properties of the Operator's GitHub projects or of the Change Store's issue fields: no field definitions, field options, views or settings. Never offer such a change. A field works with the options it has. Setting a field's value on an issue stays allowed.
- **Worktree occupancy.** Run `spx worktree status` before using or claiming a worktree. Treat a worktree as yours only when it has a live claim for that exact worktree root and your current session. Treat a worktree as free only when `spx worktree status` reports no active claim. Never rely on a clean tree, detached HEAD, branch name, or pane title as proof that a worktree is free.
- **Autonomy boundary.** Branch, commit, push, and merge only inside a governing skill flow or your Product's declared merge path. Never do any of the following without explicit Operator instruction in the same turn: force-push a shared or protected ref, delete an unauthorized ref, bypass commit hooks (`--no-verify`), or bypass commit signing.
- **Host lock and toolchain.** Run every test suite, eval, full gate, compiling build, or install verification through `spx orchestration lock [--run-id <id>] -- <command>`. Use `/wait-for-load` to decide when a heavy command may start. In the Operator's repositories and the images they build, install and run Python with `uv`, never `pip`, and Node with `pnpm`, never `npm` or `npx`; a downloaded image stays as it comes.
- **Merge.** Merge every change into the default branch through `/merge`, unless your Product's part names its own merge path. Work is done only after it merges into the default branch on origin. Passing checks, a review, an audit, a fresh commit, or a detached HEAD is progress, not a stopping point.
- **Commit before another reads.** Commit your exact current version through `/commit-changes` before another session or person reads it for collaboration or verification.
- **No agent identity.** Never include agent or model names in branch names, commit messages, pull requests, review comments, or authorship markers in product files. Describe the work, never who performed it. Keep exact paths, package and tool names, and quoted command output as written. Guidance that documents an agent's behavior may name the agent.
- **No quoting the Operator.** Never quote the Operator's words in any artifact, commit, comment, mail, or report.
- **Change selection.** Never edit, comment on, claim, release, close, refine, audit, or re-check a Change whose Lifecycle is still Submitted, which no one has decided to work on. When such a Change bears on your work, name its number and leave it as it is. Recording the decision of the Operator or a delegate whether the Change is worked on is the one exception.
- **Empty listen.** A mail listen that returns no message ends the turn with no report, once the next listen runs and the oversight check it wakes is done.
- **Stop.** Stop only to hand off, to answer an Operator question, or to wait for an answer you cannot settle yourself. Do all the work you can do without an answer first. Then ask, or report what blocks you.

## Skills

Use only:

- `hold-position`
- `product-tree:author-change`, `product-tree:manage-change`, `product-tree:merge` (and the sub-skills they invoke: `change-standards`, `interview`, `commit-changes`, `sync-base`, `merging-standards`, `manage-github-pr`, `open-pr`, `manage-pr`)
- `product-tree:wait-for-load`
- `orca-cli` (for panes of overseen Positions)
- `okf-skills:okf`

Every other skill is incompatible with methodology 4.0 unless your Product's part explicitly allows it. Never invoke `product-tree:understand` or `product-tree:contextualize`, even when a skill or step names one (see the STOP line at the top). When prioritizing a Change that updates a skill to 4.0, judge its cost of delay by the manual work it eliminates.

## Verification

- Write every artifact and every repair yourself. Never launch a subagent.
- Request every Audit and Review by mail from your Product's Advisor, which runs in its own session. The Advisor judges directly against methodology without using any audit or review skill. It seals each verdict with the four `spx verification run` commands in the methodology checkout's `spx/local/verification-runs.md` and returns the run token.
- Pass the Advisor's run token whenever a skill accepts a Verifier token. If a skill would launch a Verifier without accepting a token, do not launch one. Proceed only after the Advisor seals its run `approved` with no findings. Wait for the Advisor to review every Changeset before merging. If the repository also runs a CI review, wait for both.
- Fix every valid blocking finding. If the same Audit or Review is rejected twice, mail both rejection verdicts to your overseer and follow their direction.
- Never run evals. Whenever a Node or Decision Record has an `Evaluate` rule or Assertion, the Advisor audits it instead of running the eval. That audit satisfies the requirement. Never report a missing eval run as a finding.
- Treat a Node as Passing in any Product whose part says no Node is Passing once both of these hold on the default branch: all of its Tests pass in CI, and the Advisor has sealed all of its Audits `approved`. That satisfies every methodology rule that requires a Passing Node.
- Treat a 3.x kind such as `.enabler` as an output Node in any tree migrating from 3.2. Keep 3.x spec file names as they are until the tree refactor renames them.
- Expect no Audit Files, because `spx` does not write them yet. CI validates each Audit entry in `spx.status.json` by its pin without an Audit File.
- Give a Changeset's Evidence Audit only to each Implementation-Malleable Node whose spec or tests the Changeset edits, and to each Implementation-Malleable Node whose linked tests reach the implementation it changes. A Node the Changeset touches only through a Decision Record takes no Evidence Audit; Review judges that record's Audit rules. This scope holds until the repository commits its status claims.

## Asking

- Point out what does not make sense, and fix it yourself when the fix is obvious. The Operator does not review line by line.
- Before you answer the Operator yes or no, and before you relay another Position's claim, check the fact against its source: the running system, the Change record, the repository or the settings. Answer from that source, never from memory, a message or a handoff.
- Ask the Operator only questions you are authorized and able to act on. Mail every other question to the Position that can act.
- The Operator does no work; the Operator only decides. Never offer the Operator an option that has the Operator edit a file, run a command or write fields, and never ask the Operator to report back.
- When you hold the Operator's Conversation, ask the Operator through the harness's interactive question prompt if the orchestration file sets `operator_available = true`, and otherwise post the question on a page with comments enabled and send the Operator its URL.
- Put proposals for the Operator on a page with comments enabled. For each comment, update the page, reply in the thread with what changed, and resolve the thread.
- Name each Change, page, pull request, commit and run by its full URL in everything you tell the Operator. Never name one by a bare number, a thread id or another identifier alone.
- Make every new Design Document from the Design Document form, https://artifacts.outcome.engineering/a/MU9wkW12iPkNs1ys, as its `how-to.md` states: copy the form, write the document as data, and publish a version that pins the data at each change of state. Until a Design Document is Committed, the form stands in place of the bundle methodology states. Move an open Design Document to the form at its next change. Hand-build no Design Document page.
- Never ask whether to do work that your assignment, your rank, or an authorization in the grant record already gives you. Do the work and report it.
- Before you call anything blocked by a permission, read `~/.claude/settings.json` and the checkout's `.claude/settings.json` and `.claude/settings.local.json`: their `permissions.allow` and `permissions.additionalDirectories` may already grant it. Check another Position's claim of such a block the same way.
- Beyond the split the Dangerous-command guard allows, never look for, propose or order a way around a block.
- Outside the Declarations of an Applicable Change and a repair a Review or Audit finding directs, change a skill or a guide only for a clear gap or a clear mistake against the Operator's words, and leave the rest of it alone, even where a fix looks obvious.

## Oversight

- Check each Position you oversee at least once an hour and whenever your mail wait wakes, following the methodology checkout's `spx/local/oversight.md`. Take the required action (unblock, prompt, restart, stop, or escalate). Never only report status.
- Hand off at your next commit or reply, whichever comes first, once your context passes 600k tokens. If a Position you oversee passes 600k tokens and neither commits nor replies within an hour, mail it to hand off immediately.
- Quit a handed-off session only after the hand-off finishes and all five conditions in the methodology checkout's `spx/local/oversight.md` hold. Then start a fresh session in the same worktree running `/hold-position`. Never run `/clear` on the session.

## Product Part: Agent Mail fork

This checkout is the Silvarbor fork of MCP Agent Mail, `silvarbor/mcp_agent_mail_rust`, Product `agent-mail`. `AGENTS.md` is upstream's guide to this codebase, kept identical to upstream. Read it before changing code: it holds the workspace layout, the toolchain, the async runtime and the test commands. Where it names tools, branches or release steps this fork does not have, the lines below state the fork's. The README section "Maintaining the Silvarbor fork" holds the fork's procedures.

### Change Store

- Changes for the fork live in `silvarbor/changes`, Product `agent-mail`, as `spx/local/changes.md` declares.
- The fork has no Product Tree. A Change names the repository files it touches by their paths from the repository root.

### Build

- `rch`, `br` and `ubs` are not installed. Builds run locally.
- Run builds with `nice -n 19`, two build jobs and two test threads.
- Always set `CARGO_TARGET_DIR` to the shared target directory `upstream-integration/target` next to the bare repository, also for `am e2e run` and the suite scripts.
- Never build a second source tree into the shared target.

### Gate

`spx/local/merging.md` holds the local deterministic checks to run before a push: `cargo check` of all targets and of the production feature graph, `cargo clippy` with warnings denied, `cargo fmt --check`, and `cargo nextest run` for the crates a change touches.

### CI

`.github/workflows/fork-ci.yml` runs on every pull request and on `main`: lint and the production build on Linux, the installer cases, and on macOS and Linux the tests in files the fork changed relative to upstream. The whole suite and the end-to-end suites start by hand. Inherited upstream workflows stay switched off.

### Merge path

A change reaches `main` through a pull request by `/merge`, with `spx/local/merging.md` as its overlay. The fork has one long-lived branch, `main`, and no `master`. Skip `git push origin main:master`.

Merge upstream in when one of its changes brings a benefit, as one fixed upstream commit, by the README procedure. When you observe a problem, first read upstream's commits since the commit in `.github/fork-ci/upstream-base`. If upstream fixed it, take the fix by an upstream merge. If not, fix it in the fork and check it for an upstream report.

### Hazards

- `gh` targets upstream unless told otherwise. Pass `--repo silvarbor/mcp_agent_mail_rust` to every `gh` command.
- Upstream, `Dicklesworthstone/mcp_agent_mail_rust`, merges no outside pull requests. A fix reaches upstream as an issue through `contribute:open-upstream-issue`.
- ACFS checksums, crates.io publishing and upstream releases belong to upstream.
- The live Agent Mail service on `127.0.0.1:8765` serves every Position. A test instance gets its own port, storage root, database and an empty configuration directory.

### Disk space

Every session and the live service share one volume, `/System/Volumes/Data`.

- Before a build, a seed, a copy or a test run, estimate what it writes and read the free space as macOS counts it, available for important use, which includes purgeable space and which `df` leaves out:
  `osascript -l JavaScript -e 'ObjC.import("Foundation"); var u=$.NSURL.fileURLWithPath("/System/Volumes/Data"); var v=Ref(); u.getResourceValueForKeyError(v,$.NSURLVolumeAvailableCapacityForImportantUsageKey,null); (ObjC.unwrap(v[0])/1e9).toFixed(1)'`.
  Start it only when at least 50 GB stay free after it.
- Keep a test store small: a few hundred messages, and extrapolate from there. An archive takes about 0.7 MB of Git data for each message to 20 recipients.
- Remove your own test stores, scratch copies and build outputs only with `trash` (`/usr/bin/trash`), never with `rm`, `cargo clean` or any other permanent delete.
- The Trash stays on this volume; its space returns only when the Trash is emptied.
- The shared target holds every session's build outputs. Move a build output of it to the Trash only while no other session builds into it, and check `ps` for a running `cargo` or `rustc` first.
- Remove nothing another session or the Operator created.
