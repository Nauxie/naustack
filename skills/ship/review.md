# Review

A review loop on your own branch, so a bot or a person doesn't have to catch
it. For someone else's PR, use the `say` skill instead.

1. Pin down the target: branch, base, PR, changed files, check status,
   existing comments.
2. Map the diff by subsystem and risk, and name the invariants it touches: API
   contracts, data shape, auth, error handling, migrations, background jobs,
   tests. Size the review:
   - Hefty: over ~300 changed lines, touches a shared package/crate other code
     depends on, changes a schema, contract, tool surface or model-facing
     text, or adds state that outlives a request (a row, cache, timer, retry).
   - Light: everything else.
3. Give each subagent one lane (correctness, data flow, security, tests, or
   one subsystem), at high effort, and ask for concrete findings only: where,
   the reachable failure, how severe, the smallest fix. Have one reviewer
   search outside the diff for every reader of changed versions, constants or
   contract values. On a hefty change, give each reviewer its own detached
   worktree checkout (`git worktree add --detach`) so it can run owning,
   database-backed and downstream tests — and, for stateful changes, restart a
   local stack. Clean up each checkout when the round ends.
4. For a non-trivial change, add a pass from another model family (below).
5. Verify every finding against the code before editing. On a hefty change, a
   finding or dismissal ("not reachable", "harmless") counts once a failing
   test or reproduction shows it; mark read-only arguments as such.
6. Fix what is real and in scope with the smallest change that keeps
   behaviour, and fix each finding for its whole class: name the rule it
   breaks, find every sibling variant, caller, renderer or file type where
   that rule applies, and fix and test all of them — not only the example
   named. A structural fix (a new datastore, dependency, config or flag, or
   state moved between processes) is a new feature, not a patch: check its
   access and deploy wiring, test a partial rollout, and correct any PR claim
   it makes false.
7. Run type-check, lint and the tests for what you touched.
8. On stateful changes (sends and acknowledgments, retries, timers, streams,
   handoffs, resumes), run one interruption sweep after the first round's
   fixes and before the review ask. List each asynchronous boundary the diff
   adds, and check what happens when it is interrupted, retried, arrives late,
   or lands after context changed (another tab/view/turn, a restarted server).
   Send that list to other model families, and give every reachable case a
   failing test or an end-to-end step.
9. Commit, then hand the whole branch diff, not only the fixes, to a reviewer
   with fresh context, and have it report the base and head commits it read.
   Don't tell it what was already found: a reviewer told what was found tends
   to confirm it.

Stop when a fresh reviewer finds no blocker and nothing that should be fixed.
Narrow edge cases and nits don't start another round: either fix them or list
them in the PR body, not in an unread chat summary. Run the repo's pre-push
checks on the final commit (and record a review receipt for that commit if
your setup enforces a pre-push review gate). Run the end-to-end check once,
on the final head. The ask for a human review doesn't wait for later rounds:
once required checks are green and the first round's blockers are fixed, it
can go out.

Before calling it done, check every existing review thread, review body and
bot comment, old rounds included, against the current head.

Stay in scope. Fix what the branch introduced, not what looks imperfect nearby.

## Another model family

One family misses what another catches. Pick the reviewer for each change
from the families that are not yours (Claude, GPT through Codex, Gemini
through Antigravity), by what the change needs and how that reviewer's
findings held up before. A hard change (large, concurrent, money, auth) gets
both other families. Run it headless in the background, in a checkout of the
head, told not to edit files. Ask it only for defects it can show are
reachable, with the failing input and the smallest fix: no style or
speculative hardening. If it's out of usage, use the other, or skip it and say
so. Never block on it. Say which kept findings came from which family.
