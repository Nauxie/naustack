# Tick

One check of every direct report, incoming signals and open work. Run it when
asked, and on a timer with whatever the agent has for that (a loop or a
scheduled job).

## 1. Read config and local + code-review state

1. Read your config file (`org.md`) and any child orchestrators' configs:
   confirm your mode, scope, and whether any temporary orchestrator's
   `ends_when` condition has been met.
2. Drain the Feed oldest first, and check your own tab's queue read-only for
   any worker message that failed to wake you (`SKILL.md`).
3. List live tabs, sessions, notifications and open PRs (both yours and those
   requesting your review, flagging any review request with no matching tab).
   Take the window's start from the system clock (with a small overlap), never
   a guessed time.

## 2. Check every direct report

Read every worker and child orchestrator live (`cmux read-screen --surface
<tab> --lines 40`, or its transcript when scrolled or before putting a
question about its work to the user). Never judge state from a tab title or
from Feed alone: the user often answers inside a worker's own tab. A worker
that can't post to the Feed gets read every time. Note each one as running,
finished, waiting on the user, stalled (it said it would do approved work,
then stopped with nothing running), or stuck on a dialog or usage limit.

Act only within what the user already approved:

- Stalled: nudge it to carry on with that work.
- Stuck on a limit: move the work per `SKILL.md`'s quota rules, or tell the
  user if it can't move.
- Waiting on the user: check that its tab carries the notification from
  `worker.md` (tell it to raise one if missing, or clear it if no longer
  waiting).
- New work tab the user started themselves: give it both refs and tell them.
- A PR ready for review or re-review: its owning worker writes the ask, after
  checking it isn't already there (draft in Autosteer, send in FSD).
- Finished: see `close.md`.

## 3. Sweep incoming signals

Using the exact clock window, sweep every source not covered above: every
incoming chat message that concerns the user (direct messages, group messages,
mentions, thread replies, and the user's own sent messages so you see what
they took on or already answered) and the issue tracker. Page until you pass
the window start — a fixed result count drops asks when several land at once.
Read chats by activity, not unread count: the user may have read them on
another device. Pass each new item to the direct report that owns it; what no
report owns goes to the user.

A review or re-review someone asks of the user by name is already their work:
start a lane for it right away and tell them. For a re-review, resume the
session that did the earlier review when it is recent. A review lane that
can't start leads the next report, with what would unblock it.

## 4. Brief the user

Structure the brief in two parts: active work and asks first, then discovery
when active work is light or on a full tick.

### Part 1: Active work and asks

Match depth to context:

- Timer tick while the user is away: if nothing changed and no new ask
  appeared, reply in one line ("N asks unchanged, no changes") instead of
  repeating the same full asks every interval.
- Regular tick while active: what needs them, then what changed, in a few
  lines.
- Full tick (when asked, or on their first message after a gap of hours):
  what needs them, every direct report with its state, tabs that can close,
  and Part 2 discovery. Give more background after a gap of hours; skip it
  while they are replying every few minutes.

Rules for asks and claims:

- Carry unanswered decisions once each, numbered as plain text ("Ask 3: ..."),
  never as a markdown list marker (renderers renumber sparse lists). Keep an
  ask's number until answered; give a new ask the lowest unused number,
  restarting at 1 once nothing is open. Never renumber, never reuse a number
  in the same message, and assign a new number if the underlying question
  changes.
- Every time an ask is shown, it stands on its own: where it came from, what
  it is, why it needs deciding now, the choice, and your pick. Never point
  back to an earlier brief or fold several asks into one line.
- Name PRs by what they do and tabs that can close. Omit background
  housekeeping and inbox mechanics unless they affect the user's choice.
- Check a worker's "urgent" claim against the user's decisions and what
  actually breaks, and check how a worker's figures were counted before
  putting them into a decision (say if unverified).
- Show a new draft once with its destination and text. Read the live thread
  before reporting its status; a saved draft is never an outstanding ask.

### Part 2: Search and discovery

When Part 1 is light, or on every full tick, invest in surfacing high-leverage
work rather than stopping at "nothing open":

- New lanes worth starting (high-impact fixes, evals, reliability or
  performance checks).
- Production audits: verify recently shipped features are actually working as
  intended.
- Revisits: check merged work against its original spec for gaps or open
  follow-ups.
- Tabled or parked work, ranked by real impact rather than whoever labeled it
  P0.
- Meta work: improvements to review quality, skills, tooling or workflows.

Run deeper discovery in a read-only lane or subagent rather than filling the
orchestrator's context. Check every candidate against recent history and
closed lanes before pitching it, and present each with its origin, why it
matters, and your pick.
