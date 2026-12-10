# Review comment

For someone else's PR. Lead with the merge call: merge ready, mergeable with
nits, needs author follow-up, or not merge ready.

1. Check the PR's state: changed files, commits, comments, reviews, checks.
2. Read only the files and call sites needed to judge the risk.
3. For each finding, confirm the failure can actually be reached.
4. Run the narrowest useful check. For a non-trivial change, add a pass from
   another model family, as in the `ship` skill's review step.

Prefer one real blocker to several speculative concerns. Don't block on style
unless it can cause a defect or real confusion. A migration, an artifact to
publish, or a deploy order that the PR spells out and that can be coordinated
is rollout work, not a blocker.

Checks still running never hold the verdict. Give it now, assuming CI passes
at that commit.

Post the review on the PR itself, with inline comments for specific findings.
If the ask came through chat, reply there too: a few words and a link.

- Merge ready, and the user asked for sign-off: approve in a few words. Keep
  the list of what you checked for your report to the user.
- Nits: approve if they truly don't block, otherwise comment.
- A verified blocker: request changes. Name the issue, why it matters, and the
  smallest fix.
- An earlier approval that no longer holds: withdraw it before adding a new
  comment.

On a re-review, read the whole PR rather than only commits since the last
review (start with the new commits, but earlier code stays in scope), and read
earlier reviews and replies so you neither repeat nor contradict them.

A finding another reviewer already raised gets a "+1" or nothing. Don't
approve over their open request for changes unless you checked that the
blocker is fixed at this head, or wrong, and say which.

When a finding comes from a state change or ordering of events, name the rule
it breaks and check every case of that rule, not only the sequence you found.
Back a blocker with a failing test in your checkout when cheap so one fix
covers the whole class.

Write the way the user does in a quick review: short, direct, calm, specific.
No praise sandwich, and no hedging unless the doubt is real.
