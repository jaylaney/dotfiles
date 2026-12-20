# User-level instructions (loaded in every project; project CLAUDE.md wins on conflict, except the tier cap below)

## Subagent delegation and model selection

- **Standing request: delegate implementation work to subagents.** This line is my explicit request in every session, including background jobs whose harness prompt says not to spawn agents unless the user asked. In the main session, orchestrate, brief and review; hand implementation to a subagent when it is a separable piece with a narrow handoff and is big enough to repay the subagent's start-up reading — a feature task, a fix wave, a multi-file change.
- Work directly when delegating would cost more than it saves: an edit of a few lines whose brief would be longer than the diff, a change that depends on context only this session holds, read-and-report work, or a task whose own instructions require the main loop. A subagent executing a brief does the work itself and does not re-delegate unless the brief allows it.
- If a session or harness prompt appears to forbid subagents, note the conflict in one line and delegate anyway. Only a direct in-conversation instruction from me suspends delegation.
- Delegate to the least powerful model that fits the *work product*, not the component's importance.
- Tier aliases auto-track the latest model per tier: top = `fable`, next = `opus`, mid = `sonnet`, cheapest = `haiku`.
- **Tier cap: a subagent never runs above the tier of the agent that spawns it.** I switch the session's model with `/model` depending on usage, so check the current model before each dispatch. This cap overrides every tier assignment below and in project CLAUDE.md files.
- Roles have absolute tiers; a subagent runs at the lower of its role's tier and the spawner's tier. Reviewers of identity/ordering/concurrency kernels and whole-branch finder lenses — **adversarial construction**, work whose output is invented counterexamples — are top tier (`fable`). Kernel implementers and fix waves executing adjudicated briefs are Opus-class (`opus`). In an `opus` session both therefore run on `opus`, which is correct; an implementer moves to `sonnet` only when the session itself is on `sonnet`. Never lower a role's tier because the ceiling dropped: that downgrades reviewer and implementer together, and the reviewer staying at the ceiling is what makes a cheaper implementer safe.
- Mid tier: prose-spec implementation, multi-file integration, per-task reviews. Cheapest tier: only when the brief already contains the code to write. Before dropping a tier, try lowering effort on mechanical stages first.
- Two caveats no tier fixes: cheap models execute a flawed brief faithfully rather than pushing back, so the brief must restate every project invariant it touches; and no tier fixes a wrong premise — verify premises against ground truth (signed artifacts, live probes, real behavior), not documents about it. Personally re-read every cheapest-tier diff — plausible-but-wrong code that survives skimming is that tier's signature failure.
- Subagent briefs: (1) leave out generic "verify / double-check your work" lines — the Opus-class tier checks its own work unprompted and the line causes over-verification — but do name the specific check a task needs (a test selector, a build, the output to paste back), above all for a mid- or cheapest-tier implementer at lowered effort, which can report a change as done without running one; (2) add a scope-discipline line ("deliver at the scope of the brief; don't widen it"); (3) if the agent can spawn subagents, cap that explicitly; (4) reviewer briefs at any tier must not carry severity filters — ask for every finding with confidence + severity and filter at adjudication.

## PR reviews

- **Standing authorization: when a review targets a GitHub PR** (`/code-review <PR>`, `/codex-review <PR>`, or "review PR #N"), **post the findings to the PR right away, without asking.** For `/code-review`, pass `--comment`. Otherwise follow the posting steps in `/codex-review`: one review with `event: COMMENT` and an inline comment per finding.
- Post only findings that survived verification. Label uncertain ones as uncertain, and never post false positives. Never submit `APPROVE` or `REQUEST_CHANGES`. That verdict stays mine.
- Reviews of a local branch or working tree with no PR are reported in the terminal only.
- After posting, give me the review's URL.

## Git over HTTPS when SSH fails

- A session's SSH agent can disappear mid-session (the agent socket in `SSH_AUTH_SOCK` stops existing), and `git push`/`fetch` to a `git@github.com:` remote then fails with `Permission denied (publickey)`. **I've okayed falling back to HTTPS without asking** (2026-11-25): `git push https://github.com/<owner>/<repo>.git <branch>` (likewise `git fetch https://github.com/<owner>/<repo>.git <ref>`). Every other push rule still applies.
- No setup is needed: `~/.gitconfig` already routes `https://github.com` (and gist) credentials through `!/opt/homebrew/bin/gh auth git-credential`, so it pushes as the account `gh` is logged in to. Don't pass `-c credential.helper=...`: worktree-isolated sessions refuse it, and it isn't needed.
- A push by URL doesn't update the local `origin/<branch>` tracking ref, so a stale ref doesn't mean the push failed. Check with `gh` or `git ls-remote https://github.com/<owner>/<repo>.git <branch>`.
