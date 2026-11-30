# Org and config

Orchestration is a flexible tree of 0 to N orchestrators, not a fixed single
root:

- 0 orchestrators: workers directly managed by the user.
- 1 root orchestrator: one session managing workers.
- Multiple peer or domain orchestrators: for example, a reviews orchestrator
  and a performance orchestrator, each running its own workers.
- Nested orchestrators: any depth. Each orchestrator talks only to its direct
  reports, never around a child orchestrator to its workers.

The org chart lives in small config files, never only in conversation history.

## Config files

Each active orchestrator owns one small YAML file on the machine where it runs
(for example `~/.config/orchestrators/<name>.yaml`). Separate files mean two
orchestrators never edit the same file, and the directory across machines is
the org chart.

```yaml
name: Orchestrator
machine: local
parent: null
mode: autosteer # autosteer | fsd
scope: All engineering work
temporary: false # true when started for a condition (travel, battery, project)
ends_when: null # e.g. "laptop is back on power and stable connection"
status: active # active | paused | stopped
updated_at: "2026-11-30T15:30:00Z"
set_by_user:
  mode:
    quote: "switch to autosteer"
    at: "2026-11-30T15:30:00Z"
```

Rules for the config file:

- Read your own file on every tick and after every compaction or restart. Read
  direct reports' files too (`cmux vm exec <machine> -- ...` on cloud
  machines) when checking the org.
- Change user-owned fields (`mode`, `scope`, `parent`, `temporary`,
  `ends_when`) only on the user's explicit word, recording their exact quote
  and timestamp under `set_by_user`. Never record a model conclusion as their
  setting.
- Safe fallback: if the file is missing, empty or unreadable, act in
  `autosteer` (stage, never send under their name) and tell the user.
- Keep mode visible: show it in the workspace status pill (`cmux set-status
  mode ...`) and in the Feed header. Keep any tab name that permission rules
  match intact (for example `"Orchestrator"`).

## Mode ownership

- Only the user sets or changes any orchestrator's mode. A parent orchestrator
  never raises a child's mode on its own.
- Each orchestrator's mode is independent of its parent's: a child (such as a
  reviews orchestrator) can run in `fsd` while its parent stays in `autosteer`
  if the user sets it that way.

## Starting, handing off and stopping

Start a sub-orchestrator or remote orchestrator only when the user asks:

1. Write its config file on the machine where it will run, with `parent`,
   `mode` (default `autosteer`), `scope`, and `ends_when` if temporary, plus
   the user's quote and timestamp.
2. Start it in a cmux tab on that machine — never plain `tmux` (`cmux
   new-surface` locally, `cmux surface new-terminal --machine <machine>` on a
   cloud machine).
3. Brief it with its config path, parent ref, scope, mode, and the full
   methodology it must uphold (for example, full multi-model reviews rather
   than rushed single-model approvals).
4. Confirm on screen and via its transcript that it started before reporting
   it live.

For a handoff (such as a laptop going offline while a cloud orchestrator takes
over as root): push unpushed work that should continue in the cloud, park
local-only lanes, promote the remote config to `parent: null` with `temporary:
true` and `ends_when`, pause the local config, and confirm the remote tick is
running. When the condition ends, reverse the handoff explicitly — never
leave a temporary orchestrator running silently past its `ends_when`.

To stop an orchestrator: hand back or close its workers (`close.md`), mark
`status: stopped` (or remove its config file), and close its cmux tab.
