# arosl/repo_updater: the fork

This fork of
[Dicklesworthstone/repo_updater](https://github.com/Dicklesworthstone/repo_updater)
runs ru's agent sessions on [herdr](https://herdr.dev) through
[nhm](https://github.com/arosl/nhm), in place of tmux and ntm. It is part of
the [ACFS fork](https://github.com/arosl/agentic_coding_flywheel_setup), which
replaces ntm with nhm (ACFS bead acfs-9hkh.29).

The fork follows upstream closely. It carries only the changes below, keeps
them small, and merges upstream regularly. It adds no features of its own.

## Merge point

Upstream `main` at
[`15ef77c`](https://github.com/Dicklesworthstone/repo_updater/commit/15ef77cd3e3f8b45f9ebb110c1c831e4d364801b)
(2026-11-24, v1.7.1 and two commits), merged on 2026-11-28 (fork bead
bd-nbfx). The merge before it forked from `48f5583` (v1.5.0). The delta is
written against nhm 0.1.20, the nhm that ACFS installs.

On a host with nhm, run a merge's tests with a stub `nhm` ahead of the real
one on `PATH` until every new test has the nhm mock: an upstream test that
mocks only ntm reaches the real nhm, and in this merge one started real
agents (bd-iyp2).

## The delta

ru calls ntm in three places: `ai-sync` and `dep-update` (through
`spawn_ai_session`), `agent-sweep`, and the review driver `ntm`. Each call
now goes to nhm. The function names (`ntm_*`), the driver name `ntm` and the
`--mode=ntm` flag stay, so the diff stays small and upstream merges stay
easy. The local driver (tmux and stream-json) is upstream's, unchanged.

| Where in `ru` | Upstream | The fork |
|---|---|---|
| `ntm_check_available`, `detect_review_driver`, `doctor`, the `ai-sync` and `dep-update` checks | `ntm`, `ntm --robot-status` | `nhm`, `nhm --robot-status` |
| `ntm_spawn_session` | `ntm --robot-spawn=S --spawn-cc=1 --spawn-wait --spawn-dir=D` | the same flags on `nhm` |
| `ntm_send_prompt` | `--robot-send=S --msg=…`, in 3.5 KB chunks above 4 KB | one `nhm --robot-send=S --type=claude --msg-file=-`, the prompt on stdin. nhm has no tmux SendKeys limit, and each chunk would be a prompt of its own. `ntm_send_prompt_chunked` is gone |
| `ntm_wait_completion` | `--robot-wait=S --condition=idle --transition` | `nhm --robot-ack=S --timeout=…`: it waits for the completion of the session's latest send. ru's exit codes come from its answer: 0 only when every confirmation is `prompt_returned`; 1 `timed_out`, or an agent that only started (`output_started`, which nhm reports with exit 0); 3 an entry in `failed`; 2 otherwise |
| `ntm_interrupt_session`, `ntm_driver_interrupt_session` | `--robot-interrupt=S`, `tmux send-keys C-c` | `nhm interrupt S` (each agent's own interrupt key) |
| `ntm_kill_session`, `ntm_driver_stop_session`, `kill_ai_session`, `stop_owned_ai_session` | `ntm kill S -f` (`--force`), `tmux kill-session` | `nhm kill S -f` (`--force`): nhm 0.1.20's kill is ntm's. It has no `--no-beads` (v1.5.0-nhm.2 passed it, so its kills failed on nhm 0.1.20) |
| `cleanup_agent_sweep_sessions`, `ntm_driver_list_sessions` | grep on `"name":"ru_sweep_…"`, `.sessions \| keys[]` | jq on `.sessions[].name`: ntm's status lists sessions in an array |
| `cmd_agent_sweep`'s preflight | `tmux` required, after the ntm check | no tmux check: nhm runs the sweep's sessions in herdr (`ntm_check_available` checks nhm) |
| `cmd_agent_sweep --attach-on-fail` | `tmux attach-session -t S` | `nhm attach S`: it focuses the session's workspace, so a herdr client shows it |
| `capture_pane_output`, `capture_pane_tail` | `tmux capture-pane -t S:0.1` | `nhm --robot-tail=S --lines=N`, slot `0.1`, else the first pane |
| `ntm_driver_get_session_state`, `ntm_driver_stream_events` | `--robot-activity=<pane>` `.state` | `nhm --robot-activity=S` `.agents[0].state` (ntm's `ActivityOutput`) |
| `ntm_driver_stream_events` health | `--robot-health=S` `.alerts` | `nhm health S --json`: the session's own health, when it is not `healthy`, is the alert |
| `ntm_driver_start_session` | `--robot-spawn S --dir D --prompt P`, `.panes[0]` | `nhm --robot-spawn=S --spawn-cc=1 --spawn-wait --spawn-dir=D`, then one send of the prompt; the pane is `.agents[0].pane` |
| `ntm_driver_send_to_session` | `--robot-send --pane=P`, then `tmux send-keys` | `nhm --robot-send=S --type=claude --msg-file=-`; it succeeds when `.successful` names the agent. There is no tmux session to fall back to |
| a session exists | `tmux has-session [-t =S]` | `nhm_session_exists`, with tmux has-session's codes: 0 when `nhm --robot-status` lists it, 1 when it lists no such session, 2 when it gives no session list |
| `spawn_ai_session`, `run_ai_session_workflow` | `NTM_PROJECTS_BASE=<parent> ntm spawn <repo> --label=L --cc=1 --no-user --safety --pane-env GIT_ALLOW_PROTOCOL=`, `--robot-wait` (ready, then `--transition`), `--robot-send --msg`, `--robot-tail`; `tmux` required | the same calls on `nhm`, which takes them; `--project=<repo>` in place of `NTM_PROJECTS_BASE`. No tmux check: nhm runs the session in herdr |
| `error_ntm_spawn_failed` | `ntm doctor`, `ntm list` | `nhm doctor`, `nhm list` |
| `RU_REPO_OWNER` (`self-update`), the robot-docs install line | `Dicklesworthstone` | `arosl`: ru updates from the fork's releases |
| `VERSION=`, `VERSION` | `1.7.1` | `1.7.1-nhm.1`, the fork's release version (see Releases) |

Installer and workflows:

| File | Change |
|---|---|
| `install.sh` | `REPO_OWNER="arosl"`: it installs the fork's releases. `maybe_install_ntm` never installs ntm; it reports nhm, or says that ACFS installs it |
| `.github/workflows/notify-acfs.yml` | the job runs only in upstream's repository; the fork has no `ACFS_DISPATCH_TOKEN`, and the ACFS fork pins ru by tag |

Tests:

| File | Change |
|---|---|
| `scripts/test_bin/nhm` | new: a mock of nhm 0.1.20. The call forms nhm shares with ntm (`spawn`, `--robot-wait`, `--robot-send --msg`, `kill -f`) go to the ntm mock beside it, so upstream's scenarios and delay stages apply; nhm's own forms answer with nhm's shapes, cut to the fields ru reads. It refuses kill's `--no-beads`, as nhm 0.1.20 does |
| `scripts/test_e2e_framework.sh` | `e2e_create_mock_ntm` copies the nhm mock beside the ntm and tmux mocks |
| `scripts/test_unit_ntm_driver.sh` | the `ntm_check_available` mocks are named `nhm`; the controlled AI endpoint gets the nhm mock, and the preflight tests ask for nhm in place of ntm and tmux (`missing_nhm`, no `missing_tmux`); nine tests of the driver functions against the nhm mock (ACFS rehearsal step E21.b) |
| `scripts/test_unit_dep_transactions.sh` | the controlled endpoint gets an nhm in front of its ntm: nhm's session list, and spawn's `--project` |
| `scripts/test_e2e_session_driver.sh` | the controlled endpoint gets the nhm mock |
| `scripts/test_e2e_install.sh` | the mock curl answers for the fork's release URLs |
| `scripts/test_e2e_robot_docs.sh` | the version test reads the fork's suffix (`1.7.1-nhm.1`); the README harness stubs nhm beside ntm |
| `scripts/test_e2e_agent_sweep.sh` | one test: a dry run on a host without tmux passes the preflight |
| `FORK.md` | this file |

## Releases

The fork tags `v<upstream version>-nhm.<n>` (for example `v1.5.0-nhm.1`) on
its `main`. Upstream's `release.yml` requires that `VERSION=` in `ru` and
the `VERSION` file equal the tag, so the version changes in a commit before
the tag. On this fork, a tag push starts no workflow run, and `release.yml`
has no manual trigger. So a release is made by hand, exactly as the
workflow does: check the two versions against the tag, make
`checksums.txt`, `ru.sha256` and `install.sh.sha256` from the tag's own
`ru` and `install.sh`, and publish the five files as the tag's release
(`v1.5.0-nhm.1` was made this way). Upstream's release notes name
upstream's URLs; a fork release does not copy them. `install.sh` and
`ru self-update` take the fork's latest release. The ACFS fork pins the
tagged `install.sh` in `checksums.yaml` and runs it with `RU_VERSION` set,
so "latest" never decides the version it installs (ACFS bead
acfs-9hkh.64).

## Gaps

These need a later nhm. Until then, the call fails, and ru handles it as it
handles any failed ntm call:

- **Ownership.** Before ACFS's takeover (`nhm admin takeover`), ACFS's Bash
  owns the herdr server, and nhm refuses to spawn, send or interrupt.
- **gemini.** nhm has no gemini kind (its spawn has no `--gmi`).
  `--agent=gemini` fails in `spawn_ai_session` with "unknown agent type".
  The help text still lists gemini, as upstream's does.

nhm 0.1.20 closed the two gaps of v1.5.0-nhm.2: it has `--robot-spawn` and
the `spawn` verb (ACFS bead acfs-9hkh.19), and its kill takes `-f` again
(acfs-9hkh.91).

## Not changed, on purpose

- **The docs** (README, `SKILL.md`, the plan documents, the help text) still
  name ntm and tmux. Renaming them would conflict with nearly every upstream
  merge. Read "ntm" there as nhm.
- **The names** `ntm_*`, the driver `ntm`, `--mode=ntm` and the mock's
  `NTM_MOCK_*` variables keep upstream's spelling, so scripts that call ru
  keep working.
- **`scripts/test_bin/ntm`** stays upstream's: the nhm mock answers ntm's
  call forms through it, so upstream's changes to it apply.
- **Tests that read the host's ntm.** `test_e2e_agent_sweep.sh` (the
  `--repos` dry run) and `test_toon_e2e.sh` (the agent-sweep round trip)
  run `ru agent-sweep` with the host's ntm, or here nhm, and no mock; they
  pass where a working nhm is installed. Upstream's fail the same way
  without ntm and tmux (fork bead bd-w8if).

A change to this list gets a bead first, so the delta stays listed.
