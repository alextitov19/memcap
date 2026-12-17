# AGENTS.md

Guidance for coding agents working in this repository. Human contributors want
[CONTRIBUTING.md](CONTRIBUTING.md) instead; everything there applies here too.

## What this tool is

memcap is a macOS daemon that sends `SIGTERM`/`SIGKILL` to processes unattended,
on other people's machines, every 60 seconds. A defect here does not produce a
stack trace — it kills a developer's work, or silently stops protecting them.
Both failure directions have already happened in this project's history.

Weight your judgment accordingly: prefer the change that fails closed, and treat
"the tests pass" as necessary rather than sufficient.

## Before you finish

```bash
shellcheck bin/memcap libexec/*.sh tests/*.bats tests/*.bash
for f in bin/memcap libexec/*.sh tests/*.bash; do /bin/bash -n "$f" || break; done
bats tests/
env HOME="$(mktemp -d)" bats tests/
```

Run all four. Report the actual counts, and report failures as failures.

## Cutting a release

A release is not done until every one of these agrees on the new version:

1. `MEMCAP_VERSION` in `libexec/common.sh` and a matching `CHANGELOG.md` entry
   (a test enforces the match).
2. The PR is merged, and the `vX.Y.Z` tag is pushed from the merge commit.
3. The tap formula (`alextitov19/homebrew-memcap`, `Formula/memcap.rb`) points
   at the new tag tarball with its sha256, and its caveats mention the change.
4. A GitHub Release exists for the tag, with the CHANGELOG entry as its notes.
5. The memcap page on alextitov.com matches the release. That page lives in the
   owner's `personal-website` repository: bump `version` in
   `content/tools/memcap.md`, add an entry at the top of
   `src/data/memcap-releases.ts` (one plain sentence on why the release
   happened; the site forbids em dashes), and correct any page copy the release
   made false. Validate that repository with its own checks. It deploys
   separately, and only when the owner asks.

## Safety rules while working in this repo

The machine you are running on very likely has memcap installed and enforcing,
plus real containers and real dev servers belonging to someone's job.

- **Never run `memcap watch`, `memcap clean`, or `memcap uninstall` for real.**
  Always `MC_DRY_RUN=1`. A test run must never terminate a real process.
- **Never run `memcap docker apply`**, never `--force`, never quit or start
  Docker, and never edit `settings-store.json`. That path restarts Docker
  Desktop and stops running containers.
- **Sandbox every CLI invocation** with `MEMCAP_CONFIG_HOME` and
  `MEMCAP_STATE_HOME`. Do not write to the real `~/.config/memcap/` or
  `~/.local/state/memcap/` — the state directory is a live audit log.
- **`export MC_DRY_RUN=1` belongs in `setup()`** of any test file that reaches
  enforcement. Do not remove it. It exists because a test suite run twice reached
  a real tier-2 kill decision on a live machine, stopped only by the age gate.

## Traps this codebase has already fallen into

Each of these shipped, passed review, and was found later. They are the reason
the constraints exist; do not re-derive them the hard way.

**`bash -n file1 file2` parses only `file1`.** The CI parse check silently
covered nothing for eleven changes. Loop over files one at a time. More
generally: when you add a check, verify it can actually _fail_ — write a
deliberate error and confirm it goes red. Five separate variants of "a check
that cannot fail" reached `main` in this repo.

**`ps -o etimes=` is Linux-only.** On macOS it prints the entire keyword list to
stdout and exits 0, so the variable holds a long non-numeric string, `[ -z ]` is
false, and the numeric comparison fails open. The tier-2 age gate — the only
thing protecting a running build from being killed — was inert for eight days.
Use `mc_etime_secs`.

**`ps` RSS is the wrong metric everywhere.** It counts shared pages once per
process and under-counts compressed memory. A booted simulator's 266 processes
summed to 16.18 GB of RSS against 6.42 GB of actual footprint, which left the
watchdog permanently over budget and firing every 60 seconds. Use
`mc_ps_snapshot`.

**Match `argv[0]`, not the whole command line.** Matching anywhere in the command
line classified `rg ms-playwright` as a browser and made it a kill candidate.

**Simulators are not descendants of the agent.** iOS Simulators belong to
`CoreSimulatorService` and Android emulators daemonize, so a process-tree walk
reports 0 GB while they hold 5 GB. They are matched by command pattern instead.

**Canonical and raw paths are different strings.** `/tmp` and `/var` are symlinks
on macOS. Recorded sweep roots are canonicalized; process command lines are not.
Comparing one against the other fails silently, and silent failure in tier 1
means the tool simply stops working with no error anywhere.

**A test that stubs a function must define the stub _after_ sourcing.** Sourcing
redefines it. And a function stub cannot reach a subprocess at all — `bin/memcap`
re-sources its own libraries, discarding any override. Use an environment
variable (`MC_DOCKER_RUNTIME`, `MC_NO_TOP`, `MC_DRY_RUN`).

## A passing test can confirm the bug

The hardest defects in this project were not caught by tests, because the test was
written from the same misunderstanding as the code. Three instances so far:

- A measurement escape hatch (`MC_NO_TOP=1`, set deliberately) was treated as a
  fault. The test asserted the faulty behaviour and **passed** — it encoded the
  misunderstanding rather than the requirement. What broke it open was an external
  contract naming two signals where the author had assumed one.
- Test fixtures built paths from a raw `$HOME` while the code canonicalizes. Under a
  symlinked home the two never matched. Once, a fixture was canonicalized to make the
  test green and the production bug shipped anyway.
- Every tier-3 test set `SIMPIDS` to a pid the test itself owned, so `kill -0`
  always succeeded. The EPERM case — a root-owned process the daemon cannot signal —
  was unreachable by construction, and that one line kept the tier dead for the
  tool's entire life.

So: **when a test passes, ask what would have to be true for it to pass for the
wrong reason.** Concretely —

- Write the negative control. Break the fix deliberately and confirm the test fails.
  A guard nobody has watched fail is not a guard.
- Ask what your fixtures cannot express. If every fixture is a pid you own, a file
  you wrote, or a path you canonicalized, then permission errors, foreign ownership
  and symlinks are all outside the reachable space.
- Run the suite somewhere unlike your machine — `env HOME="$(mktemp -d)" bats tests/`
  is not optional here. Two real bugs were invisible in normal mode purely because a
  canonical `$HOME` makes raw and resolved paths coincide.
- A test that matches the live process table is a test whose result depends on what
  the developer happens to be running. Build the tree the test needs.

## Layout

| Path                  | Contents                                                           |
| --------------------- | ------------------------------------------------------------------ |
| `bin/memcap`          | Dispatcher. Sources `libexec/*.sh`, routes subcommands.            |
| `libexec/common.sh`   | Config/state paths, logging, throttling, pause check, notify.      |
| `libexec/budget.sh`   | Budget arithmetic. Pure functions, heavily unit-tested.            |
| `libexec/measure.sh`  | `mc_ps_snapshot` — the footprint-corrected process table.          |
| `libexec/classify.sh` | Splits a process table into agent/docker/orphan/sim buckets.       |
| `libexec/roots.sh`    | Learned sweep roots: canonicalize, safety-check, persist.          |
| `libexec/enforce.sh`  | The three tiers, and `mc_kill_pids` — the single kill choke point. |
| `libexec/jobs.sh`     | Confirmed oversized Claude/Codex child jobs; narrow protection exception. |
| `libexec/integrate.py` | Transactional profile installation and integration diagnostics. |
| `libexec/integration_probe.py` | Read-only Codex trust discovery over an existing local Unix WebSocket. |
| `libexec/feedback.sh` | Private job notices and agent lifecycle hook context.             |
| `libexec/scheduler.sh` | Queue config/sampling bridge and authorized cancellation.        |
| `libexec/scheduler.py` | Atomic admission, reservations and process-group supervision.     |
| `libexec/scheduler_policy.py` | Conservative hook classification and worker limits.         |
| `libexec/docker.sh`   | Runtime detection and the VM ceiling.                              |
| `libexec/notify.sh`   | Building the notification bundle that carries memcap's icon.       |
| `tests/`              | bats suite. `helper.bash` holds the assertion helpers.             |

Every kill routes through `mc_kill_pids`. If you are adding a code path that
terminates a process and it does not go through that function, that is the bug.

Disposable Compose environments reserve the stack plus workload before startup.
`environments.py` records a private unique project and immutable container IDs
before starting services; it never stops containers itself. The `environment`
scope in `mc_kill_pids` delegates only to the fresh-identity shell bridge and must
never send host PID signals. Preserve local endpoint binding, pins, live claims,
pause, dry-run, continuous orphan grace and parent-lease budget verification.
Existing untracked stacks are not adopted. Do not delete volumes or restart
Docker Desktop. Fake Docker/identity fixtures are mandatory in environment tests.

The `idle-gc` exception requires a fresh lifecycle collector authorization, not
just low CPU or a live-agent ownership guess. Keep the default `GC_MODE=observe`,
all tests dry-run, and the session/subagent, PID identity, network and active-job
checks. Missing hooks or failed lifecycle markers must retain helpers. Python's
collector never sends signals itself. `tests/test_idle_gc.py` uses synthetic
process trees and also runs through Bats.

The oversized-job policy intentionally permits killing an active Claude/Codex child
above `AGENT_JOB_MAX_GB` after fresh footprint and ownership checks. It must never
become a general protection bypass. It still spares the agent CLI and memcap's
ancestry. Orphan, age and mobile gates remain unchanged for the cleanup tiers.

The queue's `scheduled` scope is only for cancellation by a live, registered
supervisor. It requires fresh PID start identity, ownership and group membership,
and still excludes agent CLIs and memcap ancestry. Never use it for pressure
cleanup. Keep test cancellation dry-run gated. The queue behavioral suite
(`python3 tests/test_scheduler.py`) also runs through Bats.
After launch, a transient registry lock timeout must retain supervision and retry
without releasing the reservation. Registry corruption remains a distinct error;
never treat it as contention or infer that an already-started command was denied.

The `boot-timeout` scope is a separate, narrow watchdog deadline for registered
standalone Apple `simctl boot UUID` attempts older than 180 seconds. Never infer
eligibility from a shell argument mentioning simctl. Validate the complete group,
agent ancestry, UID and PID start identities; builds and unknown descendants veto.
Plans expire after 30 seconds. Escalation permits only unchanged original
survivors. Python never signals or edits queue reservations. Do not extend this
to arbitrary command timeouts or simulator-service termination.

## Queue throughput and hook compatibility

Allow needed builds up to 24 hours for admission: use `memcap run --wait 86400`
when specifying a queue deadline. Managed Claude commands need background mode,
`timeout=86400000`, and a profile `BASH_MAX_TIMEOUT_MS` ceiling at least that high
(Claude Code 2.1.285+). Queue waiting consumes the outer command timeout too.
Keep status polls at 60 seconds and lifecycle hook timeouts unchanged. Codex
`yield_time_ms` controls a response yield, not the job's lifetime. Do not abandon
or duplicate a needed job just because it has waited ten minutes. Read the
existing task's final output and exit status; respect cancellation and explicit
shorter runner deadlines. Existing host tasks retain their original deadlines;
updating memcap cannot revive expired work. Do not end a foreground subagent
while its required background commands are pending.

Lightweight classification is a memory policy, never tool authorization.
`demand_policy.py` implements two outcomes: native lightweight execution and
managed heavyweight execution. Only positive memory-demand evidence queues a
call. Unknown syntax or execution capability alone is not that evidence. Inspect
local scripts, package scripts and Git hooks without executing them. Preserve
original shell text, output, exit status, deadlines and single execution. Tests
must pair ordinary commands with heavy workloads using the same wrappers.
`native_observer.py` can promote exact fingerprints after observing high physical
footprint; incomplete observations never certify a low peak. Its PID identities
authorize observation only, never signals or reservations. First-run unknown
allocations can exceed estimates; neither observation nor admission is a hard cap.
Legacy inspection modules remain for previously generated wrappers; new hooks
must not require a proof of harmless execution to keep lightweight work native.

Automatic reservations hold the startup estimate for 30 seconds, then may shrink
with complete measurements to at least 512 MB or 125% of observed peak usage.
Adaptive mode may retire old peaks only after more than 60 seconds of complete,
fresh observations with no gap above five seconds. Keep the lifetime peak for
learning; use the recent window for admission. Strict mode retains lifetime peaks.
Actual growth increases the allowance immediately. Incomplete, stale and orphaned
measurements retain the previous effective allowance, not merely the initial estimate.
An intervening stale cached read must not erase a previously complete window.
Busy/faulty/incomplete samples retain a reduced automatic adaptive allowance too;
never inflate it back to the original startup request without observed growth.
Explicit requests, strict policy and orphaned groups keep their existing floors.
Once a complete adaptive window retires a peak, later gaps must retain the current
admission peak and allowance rather than reinstate the lifetime learning peak.
Partial growth and an uncertain owner's floor survive recovery until another
complete fresh window permits reduction.
It cannot advance that window or release capacity; the next fresh sample still
checks the five-second maximum gap before using it. Keep this negative control:
fresh samples interleaved with stale reads must eventually retire an old peak.
Explicit `--memory`, orphaned groups and incomplete measurements retain their
allowances. Do not equate a smaller reservation with process termination or reclaim
capacity by deleting leases. A lease remains until its managed group exits.

`orphan_recovery.py` is a narrow exception for measurement recovery: the watchdog
renews a 90-second observation lease only for unchanged, owned registered groups
without escaped descendants. It never transfers cancellation ownership. Complete
fresh observations still need the ordinary adaptive window before retiring peaks.
Cleanup separately requires verified originating-agent death, two minutes of
continuous eligibility, known dev-server commands, lifecycle and network evidence,
and no live claims or pins. Legacy origin gaps retain cleanup protection. Every
signal uses `mc_kill_pids` with fresh authorization; pause stops maintenance.
Pins/claims protect ordinary cleanup, not configured oversized-child enforcement or
supervisor cancellation. Do not weaken these distinctions to clear a queue.

Rotate new admissions across sessions and resource types. The aged-request gate
and lane preferences must preserve turns across fitting sessions. Prefer a fitting
session without finite running work before another job from a busy session;
subagents share their parent's turn. This is admission fairness, not preemption:
never suspend a running process to pretend its resident memory became available.
The aged-request gate
may hold back new work while finite jobs drain, but must not leave smaller jobs
blocked when no running finite job can free capacity. Never implement rotation by
suspending builds or terminating another session's active work.

Generated Stop hooks pair `feedback --wait` with a 75-second timeout and wait
locally up to 60 seconds. Clear lifecycle activity markers before waiting; hold no
collector locks while waiting. Other hooks remain prompt. Legacy five-second
hooks must remain compatible and must not acquire a hidden minute-long wait.
Document hook replacement, separate Claude profiles, session reload and Codex
trust whenever changing this contract. Existing runners retain their loaded code;
a daemon upgrade is not evidence that every old session has adopted new behavior.

## Agent configuration installation

Hook admission and completion must share `session_identity.py`: supplied subagent
IDs distinguish siblings, and bare session waits rewritten by the hook carry that
same private key. Hosts without subagent IDs retain process/session-wide behavior.
Never release or cancel another scope's leases to make completion appear finished.

Incomplete peak measurements may raise learned estimates, never lower them or
increment complete-run counts. When workers change at launch, train the actual
worker fingerprint rather than silently losing the observation. Public telemetry
must remain numeric/fixed-vocabulary; blocker elapsed intervals are observations,
not causal attribution. Early shared-sample refresh does not extend the two-second
admission freshness deadline.

Memory attribution in `workload_members.py` may include identity-checked owned
descendants outside the supervised process group. Never use `footprint_members`
to authorize signals, waits or cancellation: `members` retains that narrower scope.
Preserve per-job deduplication, PID-reuse and foreign-UID exclusions. An old cached
sample must not roll the shared paging controller back after a newer observation.

`integrate` is an explicit user-facing mutation of agent profiles, not an enforcement
operation. Preserve unrelated hooks, permissions, Markdown and symlinks. Validate
all selected profiles before writing, keep private original-byte backups, and
refuse malformed/ambiguous input and concurrent changes. Managed hooks use stable
Homebrew opt paths. Repeated installation must not change bytes, timestamps or
create more backups. Never approve Codex hook trust from the installer.

Tests must use temporary HOME/profile/config/state directories; init's optional
integration prompt defaults to no, including EOF. Do not remove that consent gate:
older tests and unattended setup must never start editing real agent profiles.
Doctor reports unavailable trust as unverified. Its Codex probe may only connect
to an existing user-owned local daemon socket; it must not start/stop agents or
change trust/config. An API report is not proof that an old session reloaded hooks.

## Assertions

Use `assert_contains` / `assert_not_contains` / `assert_matches` from
`tests/helper.bash`. Do not write bare `[[ ]]` conditions as assertions — a bare
`[[ ]]` as the final statement of a bats test reports a pass on failure. The
whole suite was once audited and rewritten for exactly this.

A test that cannot fail is worse than no test: it reports safety that does not
exist.

## Reporting

State what you verified and how. If you ran the suite locally but not in the
no-Docker configuration, say that. If CI status is unknown to you, say it is
unknown rather than inferring it from a local pass — this project shipped five
consecutive red CI runs while local commands were green.

## Queue storm recovery

`memcap wait` is read-only and never acquires the registry lock or reserves RAM.
Do not interpret its successful observation as workload success. Host sample reuse
is limited to two seconds and a matching configuration; every launch still needs
a current pressure check and atomic reservation accounting.

`poll_cleanup.py` only plans known waiting-only scripts in the queue registry.
Queued supervisors need live agent ancestry; orphan shell groups need an unchanged
registered root, age gate and exclusively owned sleep children. Revalidate before
TERM and KILL through `mc_kill_pids`; never delete reservations to create capacity.

## Shared total policy

Default `BUDGET_MODE=shared` measures Docker plus agents/sims under TOTAL_BUDGET_GB.
The Docker VM ceiling is not a reservation. Legacy split-policy tests select
`BUDGET_MODE=split` explicitly; shared-budget tests exercise the default. Do not
trigger dev-server cleanup for simulator-only excess or Docker alone over the cap.
The aggregate budget is not a kernel hard cap; never claim it is one.

## Public agent reports

`memcap trace on` is separate, explicitly owner-enabled local command evidence.
It records raw commands only in a private bounded trace, never analytics or public
reports. Do not enable it without owner authorization. `trace clear` disables
capture and deletes its records. Tests use temporary state and fake commands;
trace failures must never alter admission, cancellation or workload exit status.
Do not paste raw trace contents into GitHub issues or release notes.

`ARCHIVED_KINDS` in `report.py` (queue waits, queued light commands, polling, and
terminations within two hours of a memcap action) are tradeoffs the owner chose to
keep on 2026-12-16. They are archived locally, never published. Do not move a
category in or out of that set without the owner.

`report.py` publishes only after explicit reporting consent; memory pause state
is unrelated and must remain unchanged. Default/EOF setup consent is no. Keep
numeric allowlisting, fixed categories, private drafts, same-host GitHub URLs,
nonblocking local locking and uncertain-POST persistence. Never pass raw logs,
commands, paths or tool output to GitHub. All tests use temporary config/state
and a fake transport; do not create public test issues. Reporting must not acquire
the scheduler registry lock or consume a workload slot. Agents may report once
but must not enable reporting on a user's behalf or retry reports in a loop.

`report_metrics.py` collects allowlisted numeric hardware, OS, memory/load and
aggregate queue facts. Keep raw identities/commands out of reports. Queue ages and
blocker counts describe stored entries and last decisions, never proven liveness
or a history of pressure. Missing probes remain unknown; simulator/browser memory
is already in the agent subtotal. The reporting sampler must never emit PID rows.

Performance incidents do not require command failure: report delayed lightweight
inspection as `lightweight-queued`, wasted polling as `polling-overhead`, and
excessive waits/starvation as `queue-stall`, once per incident. Do not dismiss them
as ordinary capacity waiting. `--wait-seconds` is a bounded, agent-supplied numeric
observation, not a measured duration; omit unknown values. Preserve consent,
deduplication and uncertain-submission protection. Memcap has no publication
quota or retry cooldown. Both pending and successfully admitted queue output
must carry this instruction, without publishing the original command.

Keep reporting details in the fixed `--symptom` vocabulary. Never upload arbitrary
notes or commands as a shortcut to reproduction. A deduplicated result must say
that the new snapshot stayed local, rather than claiming it became a comment.
Report timestamps/versions identify reporting time, not a retrospective incident.
Send full hook guidance once per session/version/pause state; subsequent prompts
get a short reminder. SessionStart must refresh full guidance after compaction or
resume. Inspection output quoting errors is not a new failure.
