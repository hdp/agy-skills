---
name: reviewing-prs-to-convergence
description: Use when asked to review a pull request iteratively until it is ready to merge or needs human escalation, including long-running or autonomous review loops with async or bot authors.
---

# Reviewing PRs to Convergence

Run a round-based PR review loop until **convergence** (diminishing returns, zero blocking defects, green CI → approve and merge unless told otherwise) or **escalation** (human judgment needed → stop without approving or merging).

**Core principle:** One batched review per HEAD SHA, calibrated patience between rounds, and convergence judged by *remaining risk*—never by diff size or elapsed time alone.

Works with **either** connected GitHub plugin/MCP tools (e.g., Remote Projects) **or** `gh` CLI (local/SSH), plus `git` on the cloned repo. If neither GitHub toolset is connected/authenticated with review & merge access, escalate immediately.

## 1. Baseline Intake (Read-Only)
1. Inspect PR metadata (`state`, `draft`, `author`, full 40-char `head` SHA, `base`/`head` branches, `mergeable`/`mergeable_state`, commits, reviews, review comments, top-level comments, checks/statuses), review threads, and the authenticated GitHub user.
2. Verify repo merge conventions from **both** repo settings (`allow_merge_commit`, `allow_squash_merge`, `allow_rebase_merge`, `delete_branch_on_merge`) **and** recent base-branch history (`git log -n 5 --format='%h %P %s' origin/<base>`). Never guess `merge` vs `squash` vs `rebase`, or branch deletion.
3. **Unanswered-HEAD guard:** If your authenticated GitHub account already reviewed the current HEAD SHA with no subsequent author commit or reply, **do not post another review or ping**. Keep extra findings in local notes for the next push and jump to Step 2.
4. **Calibrate cadence:** Inspect timestamps from earlier rounds on this PR (and recent PRs by the same author if available). Set wait backoff and timeout thresholds from observed turnaround—never hardcode a short timeout (e.g., 60m) when the author takes 2–3 hours.

## 2. Non-Blocking Wait Loop
- Wait with one-shot `schedule` timers (`DurationSeconds`) and end the turn to wake reactively. Never run shell `sleep` loops.
- Step backoff toward observed cadence (e.g., 5m → 10m → 15–20m, or 15–30m for multi-hour bots).
- On wakeup, run a lightweight read-only check (PR state, `draft`, HEAD SHA, `updated_at`, reviews/comments, check statuses).
- If the author posted partial replies within the last 1–2 minutes without pushing yet, wait a 3–5m grace timer instead of racing mid-turn.

## 3. Review Round & Ledger
1. Fetch the branch (`git fetch`) and inspect **both** the incremental delta (`<last_reviewed_sha>..<head_sha>`, falling back to commit log + full diff against base on force-push/rebase) **and** surrounding code/specs/tests, author replies, and failed CI logs/check-run outputs.
2. Maintain a per-round ledger: `(round, head_sha, blocking_count, non_blocking_count, files_affected, delta_lines)`.
3. Post **one batched review** pinned to `commit_id: <head_sha>` (never scatter standalone comments that re-trigger bot runs mid-review). If your GitHub tool uses pending reviews (`create` → `add comments` → `submit`), only create it once ready to submit and attach all inline comments before submitting once. Verify diff line numbers before posting. Match the PR's existing review event (`COMMENT` vs `REQUEST_CHANGES`; GitHub rejects `APPROVE`/`REQUEST_CHANGES` on self-authored PRs).
4. Acknowledge resolved items explicitly, drop purely cosmetic or out-of-scope nits once severity drops, and name the exact remaining blocker(s).

## 4. Decide: Continue, Converge, or Escalate

| Outcome | Condition | Action |
|---|---|---|
| **Converged** | Zero blocking defects; severity/scope dropped; `OPEN`, non-draft, `MERGEABLE`; all CI checks/statuses `SUCCESS`. | Go to Step 5. Drop style nits; note fail-safe unspecified edge cases as non-blocking follow-ups at most. |
| **Continue** | At least one genuine blocking defect or regression remains AND author is making forward progress. | Post one batched review on `<head_sha>`, update ledger, return to Step 2. |
| **Escalate** | Any trigger below fires. | Cancel pending timers; stop **without** approving or merging; send escalation report. |

**Escalation triggers:**
- **Unsettled trade-off:** Author pushes back on a product, security, or architectural choice **not** settled by repo specs/ADRs. *(If pushback contradicts an existing repo spec/test, cite it once and continue; escalate if they still dispute it or claim the spec is outdated.)*
- **Thrashing:** Same blocker unfixed across 2 consecutive rounds, or A↔B regression oscillation.
- **Unresponsive past cadence:** Silent >2× observed turnaround or broken automation—inspect workflow runs/checks first; never spam PR pings.
- **External / high-risk blocker:** Persistent unrelated or opaque CI failure, unresolved merge conflicts, missing GitHub auth/permissions/CODEOWNERS, PR closed/drafted, or irreversible high-risk change needing human sign-off.

**Escalation report (required fields):** PR status (explicitly not approved/merged), per-round convergence ledger, exact blocker(s) with evidence, and concrete options/decisions for the human.

## 5. Safe Approval & Merge
Unless told approve-only:
1. **Wait for green CI before approving and merging** (via short `schedule` timers—or timed `gh pr checks --watch` if using `gh`) so an approval never sits on a failing SHA.
2. Re-verify `state == open`, `draft == false`, exact 40-char HEAD SHA unchanged, `mergeable` (and `mergeable_state` not `dirty`/`blocked`/`unstable`), and all checks/statuses `SUCCESS`. If HEAD moved, stop and review the delta.
3. Submit `APPROVE` pinned to `<FULL_40_CHAR_SHA>`.
4. Merge with the verified repo strategy (`merge`, `squash`, or `rebase`) and exact SHA pin (`sha` / `--match-head-commit "<FULL_40_CHAR_SHA>"`). Delete the head branch only when repo convention deletes branches and it is not a fork. Never bypass branch protection (`--admin`).
5. Re-read PR state to confirm `merged`, clean up any scratch files, and report the convergence summary + merge commit.

## GitHub Tool Mapping

| Operation | GitHub Plugin / MCP Tools (Remote Projects) | `gh` CLI (Local / SSH) |
|---|---|---|
| PR & checks | PR get + reviews/comments + check runs tools (also check `mergeable_state` for legacy statuses) | `gh pr view <n> --json ...` + GraphQL `reviewThreads` |
| Repo merge policy | Repo get tool + `git log -n 5 origin/<base>` | `gh api repos/<o>/<r>` + `git log -n 5 origin/<base>` |
| Auth check | Authenticated-user tool | `gh auth status` |
| Batched review / approve | Create review pinned to `commit_id` (pending + add comments + submit once) | `gh api repos/<o>/<r>/pulls/<n>/reviews -X POST` |
| Failed CI logs | Check-run outputs/annotations (or reproduce in cloned repo) | `gh run view <id> --log-failed` |
| SHA-pinned merge | Merge PR tool with `merge_method` and `sha` | `gh pr merge <n> --<merge\|squash\|rebase> --match-head-commit "<SHA>"` |

## Red Flags

| Excuse | Reality |
|---|---|
| "Only 18 lines changed in Round 4—diminishing returns!" | A tiny delta introducing a race or regression is a severity spike, not convergence. |
| "I spotted 2 extra bugs on the already-reviewed HEAD—I'll add them now." | Double-reviewing an unanswered HEAD breaks turn-taking and can restart an in-flight bot. Note locally for next push. |
| "No reply in 60m—escalate." | Calibrate to observed author cadence first; bots/async authors often take 2–3h. |
| "CI takes 90s and diff is tiny—merge now." | Never merge with in-progress CI or without pinning `<FULL_40_CHAR_SHA>`. |
| "One more round for a rename and doc comment." | Drop cosmetic/out-of-scope nits once blockers are gone. Approve and merge. |
| "Author says product wants this trade-off—I'll trust them." | Unverified trade-offs with no repo spec require human escalation. |
