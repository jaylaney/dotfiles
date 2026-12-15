---
description: Review a spec that lives in one of the repo's worktrees, against that worktree's code, and commit the findings next to the spec as a new numbered round. Manual only.
argument-hint: <path-to-spec>
disable-model-invocation: true
allowed-tools: Bash(git:*), Bash(cd:*), Bash(ls:*), Bash(test:*), Bash(date:*), Read, Grep, Glob, Write, Edit, Agent
---

Review the spec at: $ARGUMENTS

A "stop" means: say in one sentence what failed, and write and commit nothing.

## 1. Resolve the spec and its worktree

1. Clean up the argument: strip surrounding quotes, a leading `@`, a leading `file://`, and a trailing `:<line>` or `#L<line>`; expand `~`. A relative path is relative to the current directory. If no argument was given, stop and ask for the spec path.
2. Stop if the file doesn't exist. Save its absolute path as SPEC.
3. WT = `git -C "$(dirname "SPEC")" rev-parse --show-toplevel` (quote paths throughout; they may contain spaces). Stop if this fails (the spec is not in a git worktree).
4. BRANCH = `git -C WT branch --show-current`. If it is empty (detached HEAD), carry on with the review and write the file in step 4, but skip step 5 (commit); say so in the report.
5. `cd WT`. From here on, WT is the codebase under review: read code, docs and config only from WT, never from the checkout you started in, which is usually on a different branch. If `cd` doesn't persist between Bash calls (it won't when WT is outside the session's working directories), use absolute paths under WT and `git -C WT` instead.
6. REVIEW = the spec's path with its extension replaced by `.review.md`, in the same directory (`docs/specs/auth-redesign.md` → `docs/specs/auth-redesign.review.md`).
7. ROUND = 1 if REVIEW doesn't exist; otherwise 1 + the highest `## Round N` heading in it. When it exists, read it: the earlier rounds are input to this one.
8. Record what is being reviewed: SPEC_SHA = `git -C WT log -1 --format=%h -- SPEC` (empty if the spec was never committed), and whether `git -C WT status --porcelain -- SPEC` shows uncommitted changes.

## 2. Decide who reviews

Use your judgment, in favor of the review that isn't anchored on this conversation. Three options:

- **Review it yourself** only when both hold: this session had no part in writing or discussing the spec, and it is small enough to check thoroughly in one pass.
- **One fresh subagent**: when this session wrote, edited or discussed the spec (your read is anchored), or when the spec is too big for you to check thoroughly in one pass, but one reviewer can still hold the whole spec and the code it touches.
- **Several subagents, one lens each**: when the spec is large or spans several subsystems, so one reviewer would spread thin, or when it carries high-stakes design (concurrency or ordering, security, data migration or rollback) that deserves a dedicated adversarial pass. This costs several times a single review, so reserve it for those cases. The anchoring rule still holds: an anchored session never picks "yourself".

**Subagent brief** (both subagent options). Give each subagent the model alias of the tier you are running as (`fable`, `opus`, `sonnet` or `haiku`): the same tier, never higher, never lower. The brief contains: SPEC, WT, ROUND, REVIEW if a previous round exists, the review instructions and severity scale in step 3, and the parts of step 4's format it fills in (Earlier findings, Findings, Open questions); you write the round's header and summary. Also put these lines in the brief: "Read code only from WT." "Deliver at the scope of this brief; don't widen it." "Don't spawn subagents." Don't add instructions to double-check its work, and don't filter findings by severity.

**Lenses** (several subagents only). Use 2-4 lenses. Partition step 3's checks among them so every check has exactly one owner. Default split:

- **Code ground truth**: checks 1 (ground truth) and 6 (project invariants).
- **Design gaps**: check 3, adversarial; it constructs concrete failure scenarios.
- **Spec coherence**: checks 2 (internal consistency), 4 (ambiguity), 5 (testability), and 7 (earlier rounds) when ROUND > 1.

Change the split when the spec warrants it: carve a heavy check into its own lens (a dedicated security or concurrency lens out of gaps), or cut lenses by subsystem instead of by check when the spec covers independent parts of the code. Ownership of every check must stay explicit. Each lens subagent gets the single-subagent brief plus its lens (the checks it owns, named) and this line: "Focus on your lens, but also report anything outside it that you notice in passing." Only the lens that owns check 7 fills in Earlier findings; the others fill in Findings and Open questions only. Their numbering is provisional. Launch all lens subagents in one message so they run concurrently.

**Adjudication** (both subagent options). When the subagents return, check each finding against the code in WT, drop the ones that are wrong, and mark the ones you can't settle as `confidence: low`. Add any finding you noticed that they missed. With several lenses, also merge duplicates found by more than one lens into one finding, and settle the final order and numbering across all lenses yourself.

## 3. Review

Read the spec in full, then the worktree's `CLAUDE.md` / `AGENTS.md` if present, then the code the spec touches. Check:

1. **Ground truth.** Every claim the spec makes about the existing code (files, functions, types, behavior, config keys, flags, data shapes) against the worktree. Cite `path:line`. A claim you couldn't confirm or refute is itself a finding, with low confidence.
2. **Internal consistency.** Contradictions between sections, and names, numbers or interfaces that don't match from one place to the next.
3. **Gaps.** Unhandled cases the design needs: error paths, edge cases, ordering and concurrency, migration and rollback, security, compatibility. Include only those the spec's subject actually raises. A gap whose relevance depends on context the spec doesn't give (deployment, callers, scale) goes under Open questions.
4. **Ambiguity.** Requirements two competent implementers would build differently.
5. **Testability.** Success criteria that can't be observed or checked.
6. **Project invariants.** Conflicts with the rules in the worktree's `CLAUDE.md` / `AGENTS.md`.
7. **Earlier rounds** (ROUND > 1). For each earlier finding, whether the current spec resolves it.

Report every finding, whatever its severity; severity and confidence are what the reader filters on. Don't edit the spec.

Severity:
- **critical**: implementing the spec as written would build the wrong thing or break existing behavior, or the spec rests on a false premise about the code that the design depends on.
- **major**: implementers would have to guess, or would likely diverge, on something that matters (contradictions, missing decisions, untestable requirements).
- **minor**: a real defect with a small blast radius or an obvious fix.
- **nit**: wording, naming, formatting.

Settle the findings and their order (by severity, critical first) before numbering them, so cross-references between findings use final numbers.

## 4. Write the round

If REVIEW doesn't exist, create it with the heading `# Review: <spec filename>` and a blank line. Append this round at the end of the file:

```markdown
## Round <ROUND> — <YYYY-MM-DD>

Spec reviewed: `<spec path relative to WT>` at `<SPEC_SHA>` (add "+ uncommitted changes" when there were any; "uncommitted" when SPEC_SHA is empty)
Reviewed by: <this session | subagent (<tier>), adjudicated by this session | <n> lens subagents (<tier>; <lens names>), adjudicated by this session>

<two or three sentences: overall verdict, and the findings that matter most, including earlier critical or major findings that are still open>

### Earlier findings
<Round 2 and later only. One line per earlier finding: `R<n>-<m>` (its severity) resolved / still open / partly resolved, with a short reason. Don't repeat a still-open finding under Findings; it keeps its original ID.>

### Findings

#### R<ROUND>-1. <short title>
- **Severity:** critical | major | minor | nit
- **Confidence:** high | medium | low
- **Where:** <spec section or line>
- **Evidence:** <`path:line` in the worktree, or the spec passages that conflict>
- **Problem:** <what is wrong and why it matters>
- **Suggestion:** <the change to the spec>

<more findings, numbered on, ordered by severity, critical first>

### Open questions
<questions for the spec's author that the review couldn't settle; omit the section when there are none>
```

When there are no findings, write `No findings.` under `### Findings`.

## 5. Commit

Skip this step when BRANCH is empty.

Commit only REVIEW, on BRANCH in WT, leaving anything else that is staged or modified alone:

1. `git -C WT add -- REVIEW`
2. `git -C WT commit --only -m "<message>" -- REVIEW`. Message: first line `Add spec review round <ROUND> for <spec filename>`, then a blank line, then the commit attribution lines this session's instructions specify, if any.

Don't push. Don't bypass hooks; if a hook rejects the commit, leave REVIEW uncommitted and report the hook's output.

## 6. Report

Briefly: REVIEW's path, the round number, who reviewed (with the lenses, when several subagents were used), new finding counts by severity, the titles of critical and major findings (new ones, and earlier ones still open or partly resolved), and the commit SHA (or why nothing was committed).
