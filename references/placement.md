# Placement: flags, edge cases, teardown syntax

Read this when you choose a `spawn-fleet.py` placement, need a non-default flag, or write the teardown by hand.

## All spawn flags

- `--placement split|workspace|window` — where the fleet appears (default: `split` for 1-3 peers, `workspace` for 4+, `workspace` when there is no pane to split)
- `--window` — alias for `--placement window`
- `--direction right|left|up|down` — where each new pane goes (default `right`)
- `--focus true|false` — move the UI to the fleet (default `false` for `split`, `true` otherwise)
- `--per-workspace 1|2` — sessions per workspace (default 2)
- `--prefix <name>` — workspace title prefix (default `fleet`)
- `--model <model>` — model for every session
- `--claude-arg <flag>` — repeatable escape hatch, passed to `claude` verbatim
- `--timeout <seconds>` — how long to wait for live sockets (default 120)
- `--permission-mode <mode>` — default `auto`; see SKILL.md before you change it

## Placement facts

- `split` needs a terminal in the detected backend, because it splits **your** pane (found via `cmux identify`, or `HERDR_PANE_ID` on herdr). An *explicit* `--placement split` outside one exits with an error; the *default* quietly falls back to `workspace`, so a defaulted call never fails on a surface it cannot see. Its teardown closes the new panes only. It never closes your workspace.
- `split` keeps `--focus false` so the user's keystrokes stay in their own pane.
- More than 3 side panes get too narrow to read. Use `--direction down`, or `--placement workspace`.
- `--placement window` opens the window with an extra empty shell workspace, and `cmux close-window` can return `OK` and leave the window open. Expect to ask the user for a Cmd+W. `split` and `workspace` tear down cleanly, so prefer them.

## herdr equivalents

The script handles these for you. Reach for them when you rig something by hand, and remember that `herdr` has no `--command` flag on create — you make the pane first, then start the agent in it.

| Job | cmux | herdr |
|---|---|---|
| Where am I | `cmux identify` | `$HERDR_WORKSPACE_ID`, `$HERDR_TAB_ID`, `$HERDR_PANE_ID` |
| Split my pane | `cmux new-split right --workspace W --surface S --focus false` | `herdr pane split --pane $HERDR_PANE_ID --direction right --ratio 0.5 --cwd DIR` |
| New workspace | `cmux new-workspace --name N --cwd DIR --command ...` | `herdr workspace create --cwd DIR --label N --no-focus` |
| Start a session | `cmux send` + `cmux send-key ... Enter` | `herdr agent start NAME --kind claude --pane P -- --name NAME --permission-mode auto` |
| Give focus back | `--focus false` at create time | `herdr pane focus --direction left --pane P` |
| Move a pane | — | `herdr pane move P --tab T --target-pane Q --split right --ratio 0.5` |
| Close | `cmux close-surface --workspace W --surface S` | `herdr pane close P` / `herdr workspace close W` |

`herdr agent start` waits for interactive readiness and confirms the agent was detected, so it replaces the send/send-key pair and the sleep that used to follow it. Both `agent start` and `pane move` take focus — hand it back explicitly, or the user's next keystrokes go to the peer.

`herdr pane move` keeps the running session, its context, and its socket address. That makes it the repair for a misplaced peer: move it, never respawn it. Moving the last pane out of a workspace closes that workspace on its own.

## Teardown syntax per placement

Teardown is off by default (SKILL.md section 4). These are the commands you hand the user, and the commands you run once the user asks.

The spawn script prints the exact teardown with real UUIDs. When you must write it by hand:

```bash
kill <pid> <pid>                                    # always first; pids from peer-addr.py

cmux close-surface --workspace <uuid> --surface <uuid>   # placement split, one per pane
cmux close-workspace --workspace <uuid>                  # placement workspace
cmux close-window --window <uuid>                        # placement window

python3 ~/.claude/skills/peer-sessions/scripts/peer-addr.py   # confirm gone
```

Use UUIDs, not refs. Refs are indexes: each close renumbers the rest, so a saved ref can point at another pane. Get UUIDs with `cmux --id-format both` (details in `manual-rig.md`).

A `split` fleet sits in the user's own workspace, so `close-workspace` there closes the user's work too. Close only what you made.
