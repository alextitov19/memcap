# Changelog

## v0.32.8 — 2026-12-16

- Archive reports of accepted tradeoffs on this Mac instead of opening GitHub
  issues. Most agent reports described costs of memcap's safety policy that
  the owner has decided to keep: queue waits (`queue-stall`), queued light
  commands (`lightweight-queued`), polling (`polling-overhead`), and processes
  or simulators that memcap itself stopped. Those categories, and any
  `unexpected-termination` report filed within two hours of a memcap action,
  now save a timestamped copy under `~/.local/state/memcap/reports/archive/`
  (newest 500 kept) and return `archived`. Other categories publish as before.
  Nothing about admission, reservations, measurement or enforcement changed.
- Reports now say how long ago memcap last acted. The `memcap_*_30m` counts
  only covered 30 minutes, so a report about a dev server memcap had stopped
  50 minutes earlier said memcap did nothing. New `memcap_last_*_seconds`
  fields give the age of the most recent signal, cancellation, simulator
  shutdown and environment stop, and a termination report names the most
  recent one when the 30-minute window is empty.
- Remove a theoretical race in three `| grep -q` checks (the simulator target
  and readiness patterns, and `memcap service` status). Under `pipefail`, grep
  exiting at its first match could make the writer's SIGPIPE read as "no
  match". grep now reads all of its input; matches and exit codes are
  unchanged. Flagged by shellcheck's new SC2337.

## v0.32.7 — 2026-11-01

- Keep a simulator booted while an agent's queued job names it. The idle
  reaper shut a simulator down after 10 CPU-flat minutes unless a Maestro
  driver held it, so an agent whose `xcodebuild -destination id=<UDID>` (or
  `name=<device>`) was waiting in the queue lost its device and had to boot it
  again once admitted. Any live process under an agent session that names the
  device's UDID or exact destination name now holds it, including the waiting
  runner. This only ever retains a device; nothing new is shut down or killed.
- Termination reports now say whether memcap itself acted. memcap keeps a
  fixed-vocabulary record of its own process signals, queued-job cancellations,
  simulator shutdowns and watchdog environment stops (no pids, commands or
  paths), and every report includes `memcap_*_30m` counts. An
  `unexpected-termination` report states plainly when memcap did nothing in the
  30 minutes before it, so a failing test is not mistaken for a kill.

## v0.32.6 — 2026-10-27

- Make `memcap help` readable. It was a single 600-column usage line, and it is
  what `memcap` prints with no arguments. Commands are now grouped (get started,
  day to day, cleanup, diagnostics, service) and fit an 80-column terminal.
- `memcap init` now says how to add the agent hooks later when it finds no
  Claude Code or Codex profile. Before, it skipped them without a word.
- `memcap report status` no longer describes GitHub publishing after you decline
  it. It now says reports stay on this Mac and how to turn publishing on.
- Add a social preview card (`docs/social-preview.png`, rendered from
  `docs/social-preview.html`) and point questions to GitHub Discussions from the
  README and the new-issue page.

## v0.32.5 — 2026-10-27

- Let a running job's reservation shrink after its peak when the queue is busy.
  A job's allowance drops to its recent usage after 60 seconds of continuous
  fresh observations. Supervisors take their samples before acquiring the queue
  lock, so with several jobs waiting, a fresh sample often arrived slightly older
  than the newest one. The window treated that as a gap, restarted, and reseeded
  itself with the job's lifetime peak, so the peak stayed reserved until the job
  ended. On October 27 a `go test ./...` that peaked at 4.5 GiB kept 5.6 GiB
  reserved for eight minutes while using 0.25 GiB, and held 15 queued jobs at
  "headroom" under green pressure. In the previous day, 21 of 45 jobs that ran
  longer than two minutes never shrank. Slightly older fresh samples now fold
  into the window, which can only raise its peak. Real gaps, stale or incomplete
  samples and red pressure behave as before.

## v0.32.4 — 2026-10-27

- Keep queued jobs moving across an upgrade. `brew upgrade` deletes the previous
  installation while queued jobs are still waiting on it. Those supervisors
  measured memory through their own, now deleted, copy of `memcap`, so every
  sample failed. Each failure also reset the shared "healthy since" clock, which
  held waiters from the new version at "stabilizing". On October 27 one upgrade
  stalled nine jobs across several sessions for about 25 minutes at green
  pressure. A supervisor now falls back to the installed `memcap` for sampling
  and cancellation when its own copy is gone; the line-based protocols involved
  have not changed since the queue was introduced. It also loads every module it
  imports lazily when it starts, and computes the digest of its own code once
  instead of re-reading every file on each measurement.

## v0.32.3 — 2026-10-27

- Retire disposable test environments whose containers no longer exist. With
  v0.32.2 the watchdog could reach Docker again, which exposed environments
  whose containers had been removed outside memcap, for example by an engine
  reset. Cleanup refused them on every pass because the empty container set
  did not match the recorded one. When no container carries the environment's
  exclusive project label at all, nothing remains to stop or protect, so the
  environment is now marked stopped. A surviving container that is still
  running or no longer matches its recorded identity is still refused.

## v0.32.2 — 2026-10-27

- Give the watchdog the Homebrew tools it calls. launchd starts `memcap watch`
  with only the system directories on PATH, so `docker` was never found and
  cleanup of finished disposable test environments failed on every pass,
  writing about 70,000 identical errors to `memcap.err`. The watchdog now
  appends `/opt/homebrew/bin` and `/usr/local/bin` to its PATH. It appends
  rather than prepends, so tools that already resolved, `python3` included,
  keep resolving to the same binary.
- Restart a stale analytics collector after an upgrade. `brew upgrade`
  replaces the code on disk but never restarts the long-lived collector, so
  one kept running 0.31.0 for two releases and silently dropped every event
  field added since, including v0.32.1's "refreshed under lock" counter. The
  collector now records which installation it loaded, and the next watch pass
  restarts it if that differs from the installed one. It restarts at most once
  per installation, so a collector that cannot adopt new code is never
  restarted in a loop, and dry runs only log the restart.
- Stop `memcap doctor` warning when CLAUDE.md or AGENTS.md differs from the
  managed guidance only in whitespace, for example a blank line added by an
  editor. Any change to the guidance text itself still warns.

## v0.32.1 — 2026-10-20

- Stop queued work from losing its turn to sample expiry under lock
  contention. Waiters sample memory before taking the queue's registry lock;
  with about 40 waiters the lock wait alone exceeded the two-second freshness
  limit, so admission denied with "sampling" over and over while other
  supervisors were publishing fresh samples. v0.32.0 recorded 21,445 such
  denials, and short jobs waited about an hour on October 19. After taking the
  lock, a waiter now adopts a newer published sample of the same configuration
  that is still under two seconds old. It only reads the cache and never probes
  under the lock. A failed measurement is never replaced, and red pressure,
  headroom, slots and the launch-time pressure recheck are unchanged.
  `memcap analytics today` reports how often this happens as "refreshed under
  lock".
- Fix `memcap analytics today` crashing when a retained job had no build, for
  example a pending job whose queued row was evicted. Such jobs now report
  their build from any surviving row, or as "unknown".

## v0.32.0 — 2026-10-14

- Stop counting exited, unreaped (zombie) processes as missing footprint rows.
  `top` never lists them and they hold no memory, but an Android emulator that
  never reaps its children left 135 of them, crossed the 10% missing-rows
  threshold and marked every sample faulty. That held all heavy admission at
  green pressure. Zombies stay in the process table at zero memory, and
  `memcap status` shows how many were excluded. Processes `top` genuinely lost
  still count as missing and still fault at the same threshold.
- Register dev servers launched through an explicit `memcap run` wrapper, or
  backgrounded with a single trailing `&`, as persistent resources instead of
  finite jobs that hold a finite slot indefinitely. Wrappers with `--memory`,
  `--resource` or `--shell`, and `&` followed by further commands, stay finite.
- Queue `simctl bootstatus` as a simulator start only with `-b`; without it the
  command only reports boot status. `simctl boot` is unchanged.
- Log a process that exited after SIGTERM but awaits reaping as exited, not as
  PID reuse. No SIGKILL is sent in that case. A changed command line with an
  unchanged start time is logged separately and still not escalated, because
  one-second start times cannot exclude reuse.
- Store analytics events in compact rowid tables; most rows previously took
  their own overflow page, so the page cap held about 90 minutes of events.
  Existing files convert once at collector startup and fall back to the old
  layout on failure. Eviction reclaims pages incrementally and removes routine
  events before high-rate sampling events, then incident evidence. The page cap
  is unchanged, so retention grows but does not reach 14 days.
- Hold the swap-used warning until swap drops 1 GB below the threshold, and
  notify once per episode, with no repeat within an hour.
- Prune job-feedback guidance receipts, orphaned locks and notices older than
  seven days, hourly from the watchdog pass. Held locks and notices for jobs in
  the queue registry are kept; the pass stops while memcap is paused.
- Admission, pressure, reservation and termination policies are unchanged.

## v0.31.0 — 2026-10-10

- Keep exact Android emulator listings native; actual emulator launches remain managed.
- Explain positive heavyweight classification in compound commands and distinguish
  explicit completion waits from independent inspection delays.
- Record supervisor cancellation signals and guarded attempt outcomes without
  inferring the sender, workload exit, or new cancellation authority.
- Preserve bounded action and job checkpoints for up to 90 days, prioritize rare
  incident evidence, and allow private tool-call selection in incident reports.
- Include observed finite-slot occupants and blocker durations in diagnostics;
  retry sampling-only admission handoffs within 500 ms without relaxing freshness.
- Support bounded local Node/TypeScript compiler prediction and explain incomplete
  learning. Give single-process compiler recovery guidance without raising limits.
- Add matched-workload comparisons to immutable release analytics. Historical
  cancellation provenance remains unknown where the host supplied no evidence.
- Preserve memory, concurrency, pressure and termination policies.

## v0.30.0 — 2026-10-08

- Keep Xcode's version-only query native, including in compound inspections and
  through xcrun; actual builds and executable substitutions retain admission.
- Keep shell executable lookups native instead of treating the named tool as
  a workload launch. Real launches and nested builds still require admission.
- Preserve original lightweight commands in isolated Claude agents so optional
  passive observation does not obstruct the host's worktree guard. Unknown-call
  telemetry is omitted there; heavy classification and admission are unchanged.
- Preserve Codex's tool execution directory when its Bash-compatible hook only
  exposes the session directory. Explicit tool workdirs remain authoritative.
- Stop queue feedback from manufacturing lightweight/polling incidents after
  completed builds and tests. Real inspection delays still require reports.
  Handle lane-labelled pending messages without an extra memory probe and use
  the final tool status instead of waiting again on completed work.
- Admit known Expo startup/build operations and limit Metro startup workers,
  preserving smaller explicit limits. Track known persistent Expo servers in explicit
  runners as well as hook launches so finite completion waits can finish.
- Track supported direct Android emulator launches as persistent resources too;
  they retain admission and memory accounting without occupying a finite-work
  slot until shutdown. Unknown options and mixed commands remain finite.
- Keep memory budgets, headroom, pressure gates and termination rules unchanged.
  Existing servers and supervisors are not restarted or adopted.

## v0.29.0 — 2026-10-07

- Preserve diagnostic events ahead of routine hook/API volume under the existing
  disk cap. Show per-event coverage and save bounded private incident bundles
  separately from rolling raw history; never publish raw commands.
- Record the direct runner's actual memory-demand decision, including native
  execution, so hook classification can be distinguished from explicit wrappers.
- Inspect Python script contents instead of treating a `test_` filename as heavy
  evidence. Actual test-framework invocations and nested builds remain managed.
- Separate hook and runner decision counts and report complete/incomplete learning
  for successful jobs independently from nonzero exits.
- Allow sampler handoff up to one second outside the registry lock, covering
  measured probe duration without duplicate probes or extending sample freshness.
- Recover complete learning after a child born during a probe is subsequently
  measured. Missing/exited/reused children and incomplete reads retain protection.
- In adaptive mode, assess requests above the planning target using physical
  capacity and pressure. Strict mode retains its hard single-request limit.
- Protect exact-device drivers owned directly by live agents as well as drivers
  attached through MCP. Preserve foreign ownership, uncertainty and idle guards.
- Distinguish disabled, mismatched and untrusted/modified Codex runtime hooks.
  The installer never approves trust. Show trace expiry and retire expired raw
  records through collector maintenance without renewing capture.
- Correct stale 30-minute wait documentation. Existing supervisors retain loaded
  code; new commands adopt this release. Refresh only an enabled analytics
  collector for the new retention behavior. No VM or owner policy changes.

## v0.28.2 — 2026-10-06

- Add private sampler call, cache/handoff path and busy-retry timing to distinguish
  probe cost from the delay before a supervisor observes a ready sample. Report
  sample-ready-to-retry as an observed upper bound, not proven wasted time.
- Measure the macOS queue hook from dispatcher process birth through response
  flush, including Bash/Python startup without another timer process. Keep final
  teardown, feedback hooks and missing observations explicitly outside coverage.
- Preserve these measurements in local release snapshots and comparisons. Keep
  admission, pressure/headroom, freshness, reservations, cleanup and VM settings
  unchanged. Existing trusted hooks need no profile rewrite; old supervisors
  retain their loaded code. Refresh an enabled analytics collector for new fields.

## v0.28.1 — 2026-10-05

- Report the selected running Colima profile's VM memory ceiling using a bounded,
  read-only runtime query. Match the selected socket to its profile, preserving
  Docker context/host precedence. Missing, stopped, ambiguous or invalid runtime
  reports remain unverified instead of using edited YAML or Desktop's cache.
- Keep admission, cleanup, VM settings and owner-selected policy unchanged.

## v0.28.0 — 2026-10-05

- Account for OrbStack VM/helper footprint, including migrations where Docker
  Desktop and OrbStack coexist. Match runtime executables instead of incidental
  command arguments. Follow the selected local Docker context; remote, unknown
  or malformed endpoints must not select Desktop settings or mutation paths.
- Stop displaying Docker Desktop's cached VM ceiling for another selected engine.
- Inspect supported mise, just, hyperfine, Docker-context and developer-tool
  wrappers without executing them. Positive build/test/media/scanner demand uses
  admission; lightweight help and unknown-demand calls retain native execution.
- Distinguish Homebrew's Goose database migration CLI from the Goose agent while
  preserving ambiguous agent protection.
- Keep admission limits, pressure/headroom checks, session fairness, fixed-memory
  floors, ownership, cancellation and cleanup policy unchanged. Existing jobs keep
  their loaded runner; new calls use the upgraded implementation.

## v0.27.0 — 2026-10-04

- Invoke memcap-owned Bash bridges and generated hooks through an explicit
  interpreter, avoiding nested shebang dispatch implicated in a macOS kernel
  allocation leak. Homebrew's wrapper must use the same form. This mitigates a
  trigger; it cannot reclaim existing kernel allocations or attribute their owner.
- Report signed kernel-bucket growth with same-boot/build/policy coverage;
  missing samples, reboot and release changes do not imply a zero growth rate.
- Keep environment help and redirected documentation heredocs native. Actual
  environment workloads and executable interpreter heredocs still use admission.
- Retain a pending measurement obligation for children discovered after a paired
  probe. Only a later complete identity-matched measurement settles it; unmeasured
  exits, PID reuse and missing readings still prohibit downward learning.
- Recognize literal system-shell aliases and `exec` compiler wrappers. Preserve
  startup injection guards, complete-run requirements and fixed memory floors.
- Briefly await a shared sampler's publication outside the registry lock while
  preserving the two-second freshness limit. Record decision-normalized contention
  and useful handoffs separately from observation failures and capacity refusal.
- Put sustained capacity-block diagnostics first in wait output. Permit abandoned
  simulator runtime leaves to enter idle observation during a stuck shutdown,
  while live mobile tools, booted devices, activity, network and ownership checks
  retain protection. Configured grace, pause, dry-run and kill authorization remain.

## v0.26.0 — 2026-10-04

- Keep an authenticated high footprint reading when a child exits before the
  paired read. Partial observations still cannot lower estimates or certify a
  complete run; unknown and reused kernel identities remain excluded.
- Count compiler source envelopes through bounded metadata inspection instead
  of reading unused source contents. Preserve configuration hashes/read limits,
  source growth checks and the three-complete-run requirement for lower estimates.
- Record awake and sleep-inclusive queue/runtime durations separately. Report
  historical wall/monotonic divergence without inventing missing sleep evidence.
  Admission deadlines retain their existing clock behavior. No change to live
  pressure, headroom, ownership, cancellation or cleanup policy.

## v0.25.0 — 2026-10-04

- Preserve previously learned exact-command estimates when reusable compiler
  evidence is unavailable; v0.24 could incorrectly restore the startup default.
  Independently observed growth and fixed, strict and orphaned floors remain.
- Recognize bounded literal directory/environment prefixes, Go `-C`, and local
  package compiler scripts for reusable compiler contexts. Custom shell startup,
  lifecycle hooks, arbitrary script bodies and uncertain inputs remain unsupported.
  Prediction inspection does not rewrite or execute the original command.
- Preserve complete owned-process measurements when the measured group exits
  before registry refresh. Distinguish a verified terminal empty probe from
  missing live usage; genuine gaps and missing readings still prohibit lowering.
- Re-read a freshly published compatible memory sample after sampler-lock
  contention while retaining the two-second admission freshness limit.
- Record exact-estimate reuse, compiler scope rejection reasons, and separate
  observation failure counters. Older missing fields remain unknown. Faster probe
  measurements alone are not evidence of improved developer completion time.

## v0.24.0 — 2026-10-03

- Reuse conservative compiler memory predictions across bounded source edits while
  keeping command targets, tool/dependency configuration and worker contexts separate.
  Require three complete observations, reject excessive growth, and preserve partial
  upward evidence, explicit reservations and ordinary pressure/headroom admission.
- Observe owned macOS workloads directly with identity-checked physical-footprint
  probes so short commands can be measured independently of full-host sampling.
  Missing processes, PID reuse, observation gaps and detached work retain uncertainty.
- Keep equivalent shared measurement contexts compatible across session metadata;
  distinguish busy sampling, expired observations and incompatible cached contexts.
- Report actual admissions below their startup prior, compiler-profile reuse/misses,
  observation coverage and measurement cost. Preserve historical unknowns and compare
  matching compiler contexts without claiming a controlled productivity improvement.
- Add deterministic admission replay and deliberately broken safety controls to the
  regression suite. No change to signal eligibility, physical headroom, red-pressure
  admission, fixed-request floors or cancellation ownership.

## v0.23.0 — 2026-10-02

- Learn future automatic estimates from fixed-memory jobs using their actual
  launch worker fingerprint. Fixed reservations remain unchanged; incomplete
  observations can only raise estimates. Fixed-request tests/scripts/container
  clients remain upward-only because their external allocations are unknown;
  only direct Go builds and TypeScript compiler calls can teach lower estimates.
- Explain automatic sizing versus intentional fixed memory floors in agent
  guidance and stalled-job notices. Sampling contention retains the last valid
  headroom explanation instead of printing a false zero.
- Save private release snapshots with sanitized event archives, checksums,
  recorded version/build/policy cohorts and immutable baselines. Compare saved
  snapshots with `analytics release-compare`; unknown coverage remains unknown.
- Report completed-only wait/amplification, long waits, fixed requests and
  learning coverage separately from pending and cancelled work. New learning
  diagnostics distinguish missing processes, sample faults and detached work.

## v0.22.0 — 2026-10-01

- Reclassify automatic and explicit wrappers without memory/resource overrides;
  ordinary reads, remote calls and cleanup retain native execution. Separate
  supported literal shell stages so preparation does not wait behind a build.
- Preserve original child glob expansion when binding wrappers to agent scopes;
  avoid passing literal wildcard filenames to tools such as ShellCheck.
- Condition estimates on source identity and worker allocation. Only complete
  exact evidence can lower a pending request for a different allocation.
- Diagnose sustained headroom blocks when no finite managed work can drain;
  preserve large pending jobs and show their actual capacity requirement.
- Add disposable Compose environments: reserve the whole stack plus workload
  before startup, run within one lease, and stop verified owned containers after
  completion. Recover abandoned environments with identity/grace checks. Pins,
  live claims, unknown ownership and pause retain protection; volumes survive.
- Add a long-lived completion observer for notification-capable hosts, retaining
  bounded waits for legacy hosts and Stop hooks. Update Claude/Codex guidance
  about combined environment budgets and shared memory.
- Preserve compact job lifecycle records across raw-sample eviction. Report
  pending ages, actual admissions, native tool latency and separate monitoring
  cohorts; expose retention limits instead of hiding missing history.

## v0.21.1 — 2026-09-30

- Apply managed worker limits at supported Jest, Vitest and Playwright CLI startup,
  including launches inside compound shells, nested helpers and package scripts.
  Preserve serial execution, tighter numeric/percentage limits, unrelated Node
  applications and existing Node options. Lightweight/native execution stays native.
- Bound adaptive worker allocation by available physical headroom as well as CPU
  sharing. Retain admission checks and reservation floors; lower concurrency does
  not imply a proportional memory reduction or authorize extra jobs.
- Retain pending commands through transient process-identity probe and registry
  contention failures, respecting their admission deadlines and cancellation.
  Corrupt registries still fail explicitly; no work starts without fresh identities.
- Recognize Django test launches through Python/uv wrappers as heavy; persistence
  alone does not make development servers heavy. Checks and metadata remain native.
- Include the runtime worker controller in build fingerprints and separate its
  workload estimates from earlier uncapped launches. Worker telemetry describes
  allocated concurrency, not universal enforcement across arbitrary descendants.

See [nested worker controls](docs/nested-worker-limits.md). Final validation is
recorded on the release pull request.

## v0.21.0 — 2026-09-30

- Replace proof-of-safe-execution admission with binary memory-demand routing.
  Lightweight and unfamiliar calls without positive heavyweight evidence execute
  natively; known builds, tests and memory-intensive work enter the shared queue.
  Inspect local helpers, package scripts and Git hooks without executing them.
  Preserve tool permission checks and original native execution settings.
- Observe unfamiliar native work through the analytics collector without queue
  reservations or signal authority. Identity-checked high physical footprint can
  promote future exact workloads; incomplete samples cannot certify low memory.
  First-run unknown allocations remain a limitation, not a hard memory guarantee.
- Add `memcap classify` explanations and labeled offline replay. Record decision
  reasons, classifier cost and partial native-memory coverage in local analytics.
- Rotate fitting heavy jobs across parent sessions, preferring sessions without
  finite running work. Subagents do not receive extra turns. New managed work uses
  one heavy queue; legacy lane records remain compatible during upgrades.
- Keep retired adaptive peaks from reappearing after sampling gaps. Retain
  supervision and reservations across transient registry-lock contention.
- Allow needed managed commands up to 24 hours for admission and execution;
  update selected Claude timeout ceilings and session guidance transactionally.
- Recognize more finite diagnostics and noninteractive GitHub operations as
  lightweight. Clarify that wait output counts only the requested wait scope.
- Add temporary owner-enabled local command tracing, including exact commands,
  queue decisions and outcomes. Keep trace data separate from public reporting,
  expire capture after 24 hours, bound storage and provide explicit deletion.
- Recover analytics recording at its SQLite page cap through bounded retention
  before writes, and update heartbeat health even after a write failure. Add
  per-lane delay reporting; unavailable historical observations remain unknown.

See [local validation](docs/dev-notes/v0.21-validation.md) and [memory routing](docs/demand-classifier.md).
CI and publication status are recorded on the release pull request.

## v0.20.0 — 2026-09-30

- Add opt-in, local performance analytics with bounded SQLite retention, private
  numeric events, build/policy comparisons and standalone HTML reports. Track
  queue exposure, job outcomes, memory pressure, reservation slack, hook overhead
  and collector cost; retain unknown coverage rather than inventing causality.
- Add an independent analytics service and authenticated loopback Claude OTLP
  receiver. Existing sessions gain hook observations; native Claude API/token
  telemetry starts in newly launched processes after explicit setup. Codex API
  and token usage remain unknown. No transcript scraping or public analytics upload.
- Add bounded, isolated paired benchmarks and explicit work outcome markers.
  Comparisons are observational unless supported by matched benchmark evidence.
- Keep validated option-prefixed reads, searches, status calls, SSM parameter
  reads and remote controls outside workload admission. Unknown execution remains
  managed. Preserve shell output, exit status and single execution.
- Bind guarded session waits to the calling scope and resolve the installed
  executable even when Homebrew is absent from PATH. Preserve other sessions'
  leases and all existing enforcement protections.

See [analytics](docs/analytics.md), [validation](docs/dev-notes/analytics-validation.md) and
[issue evidence and remaining unknowns](docs/dev-notes/issues-259-266.md).

## v0.19.0 — 2026-09-29

- Recover observation of abandoned queue groups from the regular watchdog. Keep
  identity checks, fresh measurement windows, explicit floors and pause behavior.
- Clean up only verified disposable development servers after a two-minute grace;
  retain unknown work, live claims, pinned servers and active network clients.
- Add `memcap claim` and show effective reservations, measurement age, recovered
  ownership and cleanup blockers in queue output.
- Persist measured peaks before completion, so a supervisor lost to session
  termination cannot discard the evidence. Reuse a script's measured peak across
  changing tag arguments, with content/worker/dependency identity checks, and
  raise already-waiting automatic requests when new evidence arrives.
  Stamp numeric runner versions into
  admission telemetry to distinguish installed updates from old supervisors.
- Keep hosted Benmore inspection, formatted Docker stats, Git searches, image
  metadata, grouped reads and guarded finite remote helpers outside admission.
  Preserve shell validation branches and execute checked script bytes once.

See [issue evidence](docs/dev-notes/open-issues-0.19.0.md).

## v0.18.4 — 2026-09-29

- Recognize bounded AWS retry settings, SSO authentication, hosted Benmore
  uploads/description, archive inspection, source formatting, command lookup
  built-in GitHub CLI help and finite jq grouping/extrema without workload
  admission. Unknown executable options and local builds still queue; tool
  permissions are unchanged.
- Preserve home-directory aliases and finite file:line inspection/upload loops.
  Prove arithmetic from literal line numbers and check expanded consumers again
  before execution. Negative cases retain admission.
- Claim session guidance atomically so concurrent hooks send the full policy
  once per session/version/pause state. Queue transitions then use a short
  reminder; SessionStart still refreshes after resume or compaction.
- Retain measured peaks from failed jobs for upward-only learning, without
  complete-run credit. Updating an existing estimate now refreshes its cache
  retention order instead of allowing a recently trained estimate to be evicted.

See [issue reproductions and release evidence](docs/dev-notes/open-issues-0.18.4.md).

## v0.18.3 — 2026-09-28

- Keep finite filename/read loops, streaming awk excerpts, paste and socket
  inspection out of workload admission. Expanded consumers still pass runtime
  argument checks; arbitrary loops and execution-capable options remain managed.
- Recognize finite jq conditionals and null-input constructors, SSM parameter
  reads and the checked `ssm()` shell helper. Malformed report arguments now
  reach usage validation immediately, without queuing or changing report consent.
- Recognize Python HTTP/Django servers under literal exec/uv wrappers as
  persistent resources. Completion can identify an old runner's foreground
  server using its recorded PID identity, UID and live supervisor ancestry;
  reservations and cancellation scope stay intact.
- Retain valid single/partial observed peaks for upward-only estimate learning.
  Complete-run counters and downward learning still require complete samples;
  completion telemetry no longer labels unsampled runs complete.
- Protect the specific iOS device held by a same-user Maestro driver connected
  through an MCP server to a live agent. Check that cross-tree ownership again
  immediately before shutdown; unrelated and abandoned devices remain eligible
  under the existing idle and mobile gates.
- Bound Docker settings reads when Python is available so macOS consent stalls
  cannot hang status/watch diagnostics. Preserve unknown/permission-error states
  and explicitly labeled cached ceilings; Docker settings are never changed.
- Treat an old installation version in otherwise matching metadata as
  informational. Doctor still checks actual hooks, timeouts, guidance and trust;
  a release bump alone no longer reports broken integration or requests profile edits.

See [investigation, evidence and limits](docs/dev-notes/remaining-issue-investigation.md).

## v0.18.2 — 2026-09-28

- Fix cross-conversation Stop blocking on shared agent daemons. Explicit and
  cached runners now receive the calling hook's session/subagent identity.
  Scoped completion no longer claims legacy unkeyed jobs from other projects;
  their reservations, supervision and enforcement remain intact.
- Scope absolute-path, redirected and composed session waits consistently, and
  preserve the Codex permission contract when rewriting native tool input.
- Keep Git remote/ref inspection and finite jq object projections/string arguments
  out of admission. Unknown jq programs and executable options remain managed.
- Check relative shell helpers in the requested tool working directory and
  guard data-only shell fallback parameters in remote API arguments. Executable
  fallbacks still queue; native output, exit status and single execution remain.
- Isolate Docker settings in the test harness so dry-run watchdog tests never
  read the developer's real Docker settings or wait on macOS file consent.

See [issue audit and activation details](docs/dev-notes/completion-0.18.2.md).

## v0.18.1 — 2026-09-28

- Include verified owned descendants that change process groups in job memory
  observations, reservations and learned peaks. Retain observed detached identities
  while the job is supervised; reject PID reuse and foreign ownership, and avoid
  counting nested managed groups twice. This does not expand cancellation targets
  or make detached services hold foreground completion open.
- Do not let an older cached observation erase newer paging/recovery evidence.
  Concurrent readers of the early-refresh cache must advance controller state in
  observation order, not lock-acquisition order.
- Preserve lightweight command handling and the existing memory policy. These are
  accounting/protection fixes, not a guarantee that macOS can never enter red.

See [incident evidence and limits](docs/dev-notes/pressure-accounting-0.18.1.md).

## v0.18.0 — 2026-09-28

- Keep Git branch inspection, finite jq formatting/interpolation, document text
  extraction and finite GitHub comment calls out of workload admission. Validate
  environment-variable arguments and inline remote helper assignments at runtime.
  Unknown scripts, generators and execution-capable options remain managed.
- Scope subagent jobs, Stop hooks and hook-generated session waits consistently;
  sibling subagents no longer share a completion scope when agent IDs are supplied.
- Refresh shared observations before expiry and allow concurrent readers to use
  still-valid data. Preserve the two-second deadline and fresh pressure checks.
- Preserve observed large peaks when incomplete measurements prevent downward
  learning. Train reduced-worker runs under their actual worker configuration.
- Record numeric classification, estimate provenance, reservation changes,
  sampling duration and per-blocker elapsed intervals. Public reports remain
  opt-in and contain no commands, paths or process identities.

See [investigation and limitations](docs/dev-notes/queue-productivity-0.18.md).

## v0.17.1 — 2026-09-25

- Describe an expired but otherwise valid adaptive observation as waiting for
  fresh sampling, rather than an invalid memory measurement (#143). Preserve the
  two-second freshness deadline and continue denying heavy admission until data
  is fresh. Malformed and future timestamps still report measurement failures.
- Resolve direct `memcap wait` calls to the hook's installed absolute executable
  (#144). Preserve native task mode, timeout and permissions while removing
  dependence on the caller's PATH and the global Homebrew bin symlink.

## v0.17.0 — 2026-09-25

- Broaden lightweight classification by command family: routine filesystem work,
  metadata, read-only find predicates, finite sed transformations/edits, Git
  inspection, Benmore remote APIs, curl, GitHub API and Docker inspection.
- Validate lightweight command-substitution producers and their consumers' actual
  expanded arguments. Preserve quoting, output, status and single execution;
  local builds and executable arguments still use admission (#138).
- Keep supported Benmore log, SQL, environment and probe calls native (#139).
- Inspect finite Bash/sh helper contents so small SSM wrappers and streaming
  transforms can run without workload reservations (#142). Validate expanded
  arguments again at runtime and execute the checked script text. Unknown
  commands, loops, dynamic executables and shell startup settings remain managed.
- Recognize small straight-line Python text reads and regex/HTML cleanup (#140).
  Check actual input sizes in the command's working directory, bound intermediate
  text estimates and use isolated standard-library imports. Unknown scripts and
  large/unavailable inputs remain managed.
- Update global agent guidance. Memory classification never grants permission
  for filesystem changes, deletion, remote mutations or deployment.

## v0.16.7 — 2026-09-25

- Keep bounded literal note appends followed by lightweight confirmation or
  inspection native (#135). Validate the entire suffix; executable substitutions,
  scripts, nested heredocs and mixed workloads still require admission.
- Document the difference between native CI status watching and a compound
  command that also pushes Git changes (#136).

## v0.16.6 — 2026-09-25

- Keep filename searches piped into sequential `xargs wc -l` native (#133).
  Other find actions, xargs programs and parallel execution remain managed.
- Retain running-job supervision through transient process-identity failures and
  retry guarded cancellation failures (#131). Identity checks remain fresh and
  locked; retry waits release the lock and keep uncertain reservations.
- Recognize the fixed file/line excerpt helper with a bounded literal call list
  (#130). Unknown function bodies and dynamic calls remain managed.
- Keep single read-only sed substitutions with escaped slash delimiters native
  (#129). Execution/write flags, additional scripts and in-place edits remain
  managed; expanded support does not evaluate shell expressions.
- Correct the Stop-hook notification contradiction reported after v0.16.5:
  once Stop has blocked ending the turn, use the existing task's blocking wait
  instead of trying to end the turn to receive a native notification.
- Explain this boundary in installed and runtime guidance. Native completion
  notifications remain preferred when the client can suspend without a blocked
  Stop. Admission, pending-work ownership and cancellation rules are unchanged.

## v0.16.5 — 2026-09-25

- Retain reduced adaptive allowances during sampler contention and incomplete
  observations, instead of repeatedly restoring the original startup estimate.
  Fresh measurement/pressure gates and explicit reservation floors still apply.

- Keep GitHub issue/PR inspection, finite JSON selectors, bounded inspection loops, literal note appends and
  guarded filename-search consumers out of unnecessary workload admission.
- Validate every `memcap wait` usage error immediately, including invalid timeouts.
- Prefer native completion consistently across hooks and queue output. Routine
  queue transitions now carry concise context without redundant host probes.
- Explain direct report submission and prevent instructions from encouraging
  duplicate retrospective reports when versions or symptom options change.
- Audit follow-up reports #104–122 and #124 and today’s retained logs through 11:10 PDT.

## v0.16.4 — 2026-09-25

- Keep current-home reads, literal path aliases, additional device/cloud status
  calls and bounded log excerpts native. Invalid wait IDs reach usage validation
  immediately; Git hooks, opaque scripts and arbitrary execution remain managed.
- Recognize wrapped dev servers and streaming device logs as persistent resources
  so finite-work Stop hooks do not wait for them to exit. Admission still applies.
- Preserve valid reservation history across intervening stale cache reads without
  releasing capacity from stale evidence. The next fresh sample must still pass
  the continuity gate before an old peak can retire.
- Send full operational guidance once per session/version/state, suppress false
  diagnostics from successful inspection, and distinguish running/queued work in
  fallback wait output. Native completion notifications remain preferred.
- Add fixed report symptoms and explicit deduplication outcomes. Reporting time is
  no longer presented as proof of when an older incident occurred.
- Distinguish shared-sampler contention from a failed memory measurement in
  admission notices, queue blockers and numeric event code 10.
- Audit September 25 logs and reports #82–102, including retrospective incidents
  and proposed improvements, in `docs/dev-notes/feedback-2026-09-25.md`.

## v0.16.3 — 2026-09-24

- Keep redirected waits, literal regex end anchors, regex-range file reads,
  process lookups, version aliases and `tr` inspection pipelines out of admission.
  Preserve redirection adjacency and quoted operators; execution and mixed build
  stages still require admission. Legacy managed waits cannot await themselves.
- In adaptive mode, retire old reservation peaks after a complete minute of fresh
  measurements. Retain effective allowances during incomplete samples or owner
  loss; immediately reserve observed growth. Strict and explicit policies remain.
- Explain headroom arithmetic in queue output and emit correlated, numeric queue
  events. Distinguish application exits, signal exits and supervisor cancellation.
- Separate reporting-probe failures from queue-sample failures, and report effective
  reservations instead of making users infer them from original requests.
- Audit the September 24 logs and reports #58–80; document reproduced fixes and
  remaining limits of historical attribution in `docs/dev-notes/feedback-2026-09-24.md`.

## v0.16.2 — 2026-09-23

- Make owner pause preserve native command foreground/background behavior. Hooks
  no longer force background tasks or issue misleading queue instructions while
  paused; new paused runs avoid registry locks, reservations and worker limits.
- Preserve original worker arguments/environment for queued work released by an
  owner pause, while retaining supervision and disabling estimate learning for
  that unrestricted run. Existing running processes retain their launch settings.
- Refresh runtime guidance once per pause/resume transition as well as per version.
- Recognize finite AWS log reads, GitHub workflow control with literal repository
  aliases, single-file cleanup plus inspection, and checked pathname brace reads.
  Persistent streams, recursive cleanup, substitutions and mixed builds stay managed.
- Address reports #49–55 with concrete reproductions and owner-pause regressions.

## v0.16.1 — 2026-09-23

- Run reported glob searches and narrow path-query/file-read commands immediately
  after validating the actual shell-expanded arguments. Execution options still
  enter normal admission. Newly invoked cached wrappers gain the same behavior.
- Recognize the reported finite directory-status loop and process diagnostics as
  lightweight inspection; preserve foreground output and exit status, including
  127/126 for missing or non-executable tools instead of queue-failure 75.
- Teach all agent integrations that Docker’s ceiling is not reserved RAM, VM and
  container figures cannot be subtracted to promise reclaim, and accumulated swap
  is not current paging. Paused admission is not a refusal to execute.
- Stop directing agents back to memcap wait when no managed work remains; native
  background tasks need their own completion notification and final status.

## v0.16.0 — 2026-09-23

- Add owner-selected adaptive admission: allow green/yellow launches above the
  footprint planning target while retaining physical headroom, staged starts,
  fresh measurement, explicit reservations and red-pressure blocking.
- Move host sampling out of the shared registry lock; status and wait remain
  read-only. Busy sampling no longer makes ordinary queue observation contend.
- Learn private workload estimates from completed sampled runs, allocate workers
  from shared CPU capacity, and bound large-job fairness drain windows.
- Keep adaptive watchdog behavior consistent with its planning target; preserve
  existing termination exclusions and explicitly configured oversized-job limits.
- Add numeric bounded local events and sanitized policy/paging/sample-age reports.
  New setup selects adaptive; existing settings and paused state remain untouched.

- Scope the agent protection guidance (#43): hook context and diagnostics previously forbade any change to memcap protection, which also blocked explicitly owner-authorized memcap development. Hooks and the integrated profile block now share one wording: never weaken protection to unblock unrelated work; development, testing, releases and installation of memcap itself are permitted only when the user explicitly authorizes them.

## v0.15.1 — 2026-09-23

- Remove memcap’s shared five-report daily publication cap and one-hour retry cooldown. Existing ledgers no longer prevent new reports after an upgrade.
- Keep publishing consent, duplicate suppression, private sanitized drafts, bounded network calls and uncertain-POST protection. No automatic retry loop or replay of saved drafts.
- Refresh agent guidance and reporting status to explain that memcap has no publication quota; GitHub/network/authentication errors can still defer a report.

## v0.15.0 — 2026-09-23

- Fix unnecessary 2 GB reservations for multiline and finite file-loop inspection, literal locale/AWS prefixes, Git directory options and SSM control calls. Keep unknown execution and heavy stages managed.
- Add read-only `memcap wait --session --timeout 60`, avoiding queued shell pipelines for job lookup. Explain cancellation of obsolete owned tasks without abandoning needed work.
- Refresh running agents’ guidance once per installed version on their next tool call; reclassify newly launched cached automatic wrappers. Existing running supervisors retain their code.
- Add fixed `--context` report details and include them in deduplication, retaining separate read/wait/remote/Stop-hook incidents without uploading commands or free text.
- Cover the failures reported in #19, #20, #22, #23 and #24. Real heavy-work capacity waits still honor pressure, total budget, headroom and reservations; snapshots alone do not prove deadlock.

## v0.14.2 — 2026-09-23

- Require agents to report memcap-caused productivity regressions even when commands succeed: queued lightweight inspection, excessive waiting/starvation, and wasteful polling.
- Add `lightweight-queued` and `polling-overhead` report categories, plus optional bounded `--wait-seconds` observations. Keep these reporting commands outside workload admission.
- Deliver the policy through global guidance, session/prompt hooks, queue interception and pending/completed admission feedback. Preserve consent, deduplication and publication rate limits; never report on every poll.

## v0.14.1 — 2026-09-22

- Include sanitized machine capacity, macOS version, CPU load, swap/disk availability, enforcement pause state and measured memory subtotals in agent reports.
- Add aggregate queue ages, session counts, requested memory and configured admission limits. Persist fixed last-admission blocker codes for read-only reporting without taking the queue lock.
- Explain measurement freshness and unknown values; instruct agents to report suspected excessive throttling with `queue-stall`. No hostnames, project identities or raw diagnostics are published.

## v0.14.0 — 2026-09-22

- Add `memcap report CATEGORY` with private local drafts and one-time opt-in to public GitHub reporting using the user's own GitHub CLI login.
- Publish only fixed error categories and allowlisted numeric diagnostics. Never upload raw logs, commands, project paths, source or tool output.
- Reuse matching issues across installations, add at most one report per installation/category/version, and bound submissions with a local lock, daily limit, cooldown and uncertain-submission handling.
- Keep reporting outside the workload queue, update Claude/Codex guidance, and offer opt-in during setup with a default of no. Reporting does not change memory enforcement or its pause state.

## v0.13.0 — 2026-09-22

- Cover the later semicolon and bounded output-file polling variants observed in the affected Claude session.
- Default to one shared measured-use budget across Docker, agents and simulators. A configured Docker VM maximum no longer reserves an agent-budget slice.
- Keep admission reservations, live pressure checks, headroom and guarded cleanup. Report shared usage without attributing queue delays to Docker's separate ceiling.
- Preserve the legacy watchdog split via explicit `BUDGET_MODE=split`; no Docker restart or VM setting change during upgrade.

## v0.12.1 — 2026-09-22

- Add read-only `memcap wait JOB_ID --timeout 60` for agent builds without TaskOutput; hooks and managed guidance explain the fallback.
- Refuse recognized synthetic polling loops and retire verified legacy queued/orphaned wait-only jobs through the watchdog, with fresh identity checks and notices.
- Share host samples for at most two seconds across waiters, retain atomic reservation accounting, and recheck current pressure before admission.
- Distinguish lock failures and integration health from memory admission reasons.

## v0.12.0 — 2026-09-21

- Add `memcap integrate` to discover Claude/Codex profiles, merge memcap hooks,
  and maintain a small global instruction block. Back up changed files, preserve
  user settings and symlinks, refuse malformed profiles, and make reruns idempotent.
- Offer integration during `memcap init` with explicit opt-in. Use stable Homebrew
  opt paths so hooks survive upgrades; support custom profile directories.
- Add `memcap doctor` for missing/stale hooks, timeouts, integration versions,
  disabled Claude hooks and Codex trust. A running Codex daemon can report trust;
  unavailable runtime verification is explicitly unverified, never assumed healthy.
- Do not alter agent permissions or automatically approve hook trust.

## v0.11.0 — 2026-09-21

- Reduce unused automatic reservations after the 30-second startup window using
  measured demand plus growth allowance; keep explicit and uncertain reservations.
- Avoid blocking smaller work behind an aged request when no finite job can finish
  to free capacity. Generated Stop hooks wait locally up to a minute, with a matching
  75-second timeout, preventing rapid read/Stop/model loops after hook updates.

- Ask agents to use a blocking 60-second task poll while pending, and reduce
  queue reminders to once per minute. Local admission checks still run every two
  seconds without model calls.

- Rotate new admissions between sessions across jobs and persistent resources.
  A request waiting at the front for 60 seconds can hold back newer admissions
  while existing work finishes, preventing continuous small jobs from starving it.
- Cancel confirmed standalone simulator boot attempts after three minutes via
  the watchdog, including older registered runners. Fresh identity, whole-group
  ownership and narrow command checks protect active builds and simulator services.
  Keep reservations until managed processes exit and report preparation failure.
- Keep bounded `sed -n '1,20p'` reads from stdin outside the heavy-work queue.

## v0.10.1 — 2026-09-21

- Deliver queue, polling and verification guidance through standard agent hooks,
  including fresh sessions and separate Claude profiles, without custom Markdown.
- Add bounded read-only diagnostics when tool results mention simulator boot,
  memory allocation or queue problems. Report current measurements and device
  states without inferring a past cause or declaring tests passed/failed.
- Explain live waiting versus expired waiters directly in queue output, and
  report when a waiting command starts. Never automatically retry or reset devices.

## v0.10.0 — 2026-09-21

- Add lifecycle-based garbage collection for idle agent-owned Playwright
  browsers and recognized development servers, plus abandoned iOS runtime
  leaves. Completion hooks, subagent state, CPU history, TCP connections and
  fresh process identities guard a narrow exception to live-tree protection.
  Agent CLIs, MCP/language servers and Docker are retained. Default mode is
  observation; `GC_MODE=on` enables automatic collection after a ten-minute grace.
- Let the oldest waiting job that fits run, so an oversized reservation cannot
  stall smaller jobs. Document a throughput preset for 24 GB Macs: eight possible
  jobs, 20 GB combined budget, 2 GB headroom, two workers and yellow permitted.
- Keep grep searches and quoted ripgrep regex/glob patterns outside the build
  queue. Shell substitutions, execution hooks and heavy pipeline stages still queue.
- Claude launches managed tasks in the background with an unlimited queue wait.
  Lifecycle feedback asks it to keep polling pending finite jobs and read their
  final result. The host retains control of cancellation and tool deadlines.

## v0.9.1 — 2026-09-21

- Keep lightweight search pipelines, bounded sed reads, memcap diagnostics and
  GitHub run watchers out of the expensive-job queue. A remote CI watcher no
  longer occupies a build slot or reserves 2 GB. Every stage of a recognized
  lightweight shell chain must qualify; builds and unknown stages remain queued.
- Add `QUEUE_MAX_PRESSURE=yellow` for users who want to admit work at warning
  memory pressure. Green-only admission remains the default; critical/red,
  unknown pressure and faulty measurements always block new jobs.
- Keep job slots, combined-budget reservations and host headroom enforced under
  both policies. Document why a green pressure graph can still leave jobs queued
  and when waiting runners pick up configuration changes.

## v0.9.0 — 2026-09-21

- Queue expensive agent work before it starts with `memcap run`. Participating
  Claude/Codex sessions share two finite-job slots, 2 GB reservations per job,
  and a 3 GB host-headroom gate by default. Admission also requires normal
  macOS memory pressure and healthy footprint measurements.
- Account for outstanding reservations and observed workload memory atomically
  across sessions. Waiting requests expire after 30 minutes by default; ordinary
  background children retain their reservation after the launch shell exits.
- Reuse registered persistent resources by project and name, and bound workers
  for supported build/test tools. Add `memcap queue` and queue status summaries.
- Generate opt-in queue hooks with `memcap agent-hooks codex|claude --queue`.
  Hooks preserve existing permission handling; commands outside supported hooks
  and arbitrary internal workers are not universally contained. Python 3.9+ is
  required for the queue; the watchdog remains independent of Python.
- Route explicit managed-job cancellation through the existing kill choke point
  with fresh ownership, process-start and group checks. Agent CLIs, memcap's
  ancestry and `memcap off` remain protected; cleanup-tier gates are unchanged.

## v0.8.0 — 2026-09-13

- Stop confirmed oversized Claude/Codex child processes, including live Python
  test jobs previously protected by the entire agent tree. Default per-process
  threshold is 4 GB (`AGENT_JOB_MAX_GB`); fresh footprint and ownership checks are
  required, and agent CLIs, memcap ancestry, Docker and sims remain protected.
- Add project-scoped agent feedback hooks with batching and worker-limit guidance.
  `memcap agent-hooks codex|claude` prints mergeable configuration; `memcap feedback`
  consumes supported lifecycle input. Hook installation/trust is separate.

## v0.7.0 — 2026-09-09

Pressure diagnostics and safer cleanup after the September watchdog-panic audit.

- Watch host disk availability and used swap independently of the agent budget.
  Defaults warn below 10 GB disk or at 8 GB used swap; an unavailable reading is
  reported as unknown, and full *allocated* swap alone is not treated as exhaustion.
- Keep twelve private, bounded pressure snapshots, at most once every five minutes
  during sustained pressure. Each records the largest twenty processes across the
  whole machine, including unclassified Python workers, parent ancestry, start
  identity, memory metric, command and protection reason. Common credential
  arguments are redacted. `memcap diagnostics` reads the latest saved snapshot.
- Always report combined over-cap usage, including when agents exceed their own
  allocation and tier 2 declines. Status distinguishes an over-budget sample, host
  pressure, and failed state writes from a healthy completed pass.
- Preserve counters and heartbeats through atomic writes; failed state writes
  include timestamps and paths on stderr. Failed audit writes also send the
  original event to stderr instead of losing the explanation.
- Withhold tier 2 on unexpected footprint-measurement faults. Carry health beside
  the sample so an unwritable state directory cannot substitute stale health.
  Deliberate `MC_NO_TOP=1` remains supported; orphan and idle-resource checks retain
  their independent safety gates. Correct status text that claimed no tier ran.
- Mobile veto diagnostics identify the blocking processes. Search commands that
  merely mention Maestro, Expo or a simulator app no longer count as mobile work.
  An idle browser may bypass a mobile veto only when it belongs to a different
  known agent from **every** blocker. Unknown ownership, same-session work,
  mobile simulators, held MCP resources and all existing kill safeguards remain
  protected. Tier 2 retains its mobile veto.
- When Docker's ceiling differs from configuration, status shows the resulting
  agent-plus-Docker allowances and headroom at current Docker usage. No Docker
  settings or agent budgets are automatically changed.
- New settings: `HOST_MIN_DISK_GB`, `HOST_MAX_SWAP_GB`, `PRESSURE_SNAPSHOT_SEC`.
  Existing configuration is preserved. Generic Python workers are diagnosed, not
  made automatic kill targets.

## v0.6.0 — 2026-09-04

Found by auditing nine days of `actions.log` (1,463 lines) on the author's machine
since v0.5.1 shipped, and confirmed live: a device was booted and shut down by hand to
read what `launchd_sim` actually carries in its argv, and a throwaway launchd job was
run to see what the daemon can and cannot read.

### Tier 3 shut down a simulator out from under a live Maestro run, 38 times

- **The evidence that "a device is idle" was a process with no device.**
  `MC_SIM_IOS_EXE` matched `launchd_sim|SimulatorTrampoline`, and one machine-wide
  flag was set by any ready pid matching either. SimulatorTrampoline is a
  CoreSimulator helper with no device affinity — measured on the author's machine at
  40 hours alive, 11 CPU-seconds total, the same pid across a device booting _and_
  being shut down — so "a simulator is idle" was permanently true and permanently
  CPU-flat. The moment `simctl list devices booted` showed anything Booted,
  `xcrun simctl shutdown all` took every device on the machine. Between 2026-08-27
  and 08-29 that ran 38 times in bursts a minute apart against the simulator a live
  Maestro run was driving: Maestro re-booted the device, memcap shut it down again
  on the next pass, and the user stopped the daemon with `memcap off` at 01:48 on
  the 28th.
- **Devices are now judged one at a time, by their own process.** CoreSimulator
  starts a `launchd_sim` per device whose argv names that device's data directory —
  `.../CoreSimulator/Devices/<UDID>/data/var/run/launchd_bootstrap.plist` — so the
  pid, its idle clock and the UDID `simctl shutdown` takes are one fact. Booted
  devices are enumerated with `simctl list devices booted -j` (with a plain-text
  fallback for a machine without jq, the same shape as docker.sh's), and a device is
  shut down individually only when a `launchd_sim` naming its UDID is in the ready
  set. `shutdown all` is gone. SimulatorTrampoline still counts toward the budget in
  `classify.sh`; it is simply never evidence about a device.
- **Both ways of not knowing mean not touching it.** A booted device whose
  `launchd_sim` is tracked but still inside its grace is held, and the existing
  tier3-holding line names the blocking pid. A booted device with nothing in the
  snapshot mapping to it gets its own line, throttled per UDID, saying memcap will
  not shut down a device it cannot prove is idle.
- **The shutdown's result was never recorded.** The old line was written _before_
  the command ran and named no device, so `actions.log` could not distinguish a
  device memcap took down from one that refused. Each device now gets one line
  either way, carrying the pid that spoke for it and how long that pid had been
  flat, or the rc and the first line of stderr (`simctl shutdown` on an already-down
  device exits 149 with `Unable to shutdown device in current state: Shutdown`).

### The tooling veto flapped, because its window was shorter than one pass

- **`MOBILE_TOOLING_IDLE_SEC` defaulted to 60 seconds, and an enforcement pass takes
  about 64.** A 60-second veto window bought no hysteresis at all: an idle `maestro`
  MCP server that handled a single request switched the tier-3 veto on, and the very
  next pass switched it back off. A state change clears the throttle key, so every
  flap logged — **544 `tier3: declining -- active mobile tooling detected` lines in
  nine days**, alternating minute-to-minute with the hands-on veto. It is also the
  gap the shutdown loop above fired through: on the passes where the veto was off.
- **The rationale behind 60 was wrong too.** It read "a CLI tool going quiet for a
  minute is likelier idle than a simulator is." A Maestro run goes quiet for a minute
  between flows: that quiet minute is the middle of a test suite. The default is
  **300** now, in `memcap init`'s template and in the code's own fallback — which a
  test pins to each other, since they are two copies of one number. An existing
  `memcap.conf` keeps whatever it already says; edit it by hand to pick this up.

### `watch` could not read Docker's settings store, and said nothing about it

- **The drift warning v0.5.1 shipped logged zero times in eight days and roughly
  ten thousand passes**, while `memcap status`, typed in a terminal, showed the
  drift every single time. macOS denies LaunchAgents access to
  `~/Library/Group Containers`: from the daemon, `settings-store.json` tests as
  present and every read of it fails with "Operation not permitted" (reproduced
  with a transient launchd job under the daemon's own PATH). memcap treated that
  permission error exactly as it treats a missing file — a silent "no Docker
  Desktop here" — so the one process that needed the warning was the one process
  structurally unable to produce it. Unreadable is now its own outcome.
- **`status` and `docker apply` run from a terminal, so their reads are cached** in
  `docker-ceiling` in the state directory; `watch` falls back to that and says how
  old the number is rather than stating a ceiling in the present tense on the
  strength of a file it cannot open. With nothing cached it logs, once, that the
  check is blind. **Run `memcap status` once after upgrading** — that is what gives
  the background service a value to work from.
- Both readers now run in-process and leave their diagnosis in globals: capturing
  them through a command substitution was how the difference between "no Docker"
  and "launchd cannot open the file" got thrown away in the first place.

### The "combined over cap" line blamed simulators when Docker was the excess

- **186 of these lines in eight days, every one naming simulators.** On 09-04:
  combined 17.20 GB against a 16 GB cap, agents net of sims 9.45 GB, sims about
  1.15 GB — and Docker holding 6.6 GB against a 4 GB budget, because the ceiling
  had never been applied. Tier 3 could have reclaimed every simulator on the
  machine and it would still have been over the cap, so the line promised a
  reclaim that could not happen and never named the one action that would have
  fixed it (`memcap docker apply`). The overage is now attributed to Docker, to
  the simulators, or to both, and each version promises only what the tier that
  owns it can actually do. The notification matches. An unmanaged Docker
  (`DOCKER_BUDGET_GB=0`) is told to set a budget first, since `docker apply` with
  that config would write a 0 MiB ceiling.

### memcap can say which memcap it is

- **`memcap version` was "unknown command", and nothing memcap wrote carried a
  version at all.** That is the problem when the evidence for a bug is nine days of
  someone else's `actions.log`. `memcap version` (also `--version`, `-v`) prints
  `memcap 0.6.0`; `status`'s header reads `memcap 0.6.0 — <conf>`; the liveness line
  is now `watch: alive (memcap 0.6.0, 48 passes in 3604s -- one every 75s)`.
- A release-guard test extracts the top `## vX.Y.Z` heading from this file and
  asserts it equals `MEMCAP_VERSION`, so a release cannot bump one without the other.

### `status` names the LaunchAgent

- **`brew services info memcap` reports `Running: false` on a perfectly healthy
  install**, because memcap writes and owns its own LaunchAgent and Homebrew only
  tracks plists it created itself. The row now reads
  `LaunchAgent loaded (com.alextitov19.memcap -- memcap's own, not a brew service)`,
  with the label taken from `service.sh` rather than a second copy of the string.

## v0.5.1 — 2026-08-27

Found by auditing 14 days of `actions.log` (4,738 lines) on the author's machine,
two days after v0.5.0 shipped.

### The Docker ceiling was a number nothing checked

- **`DOCKER_BUDGET_GB` is only a request until `memcap docker apply` writes it into
  Docker's own settings, and nothing ever read it back.** memcap has written
  `MemoryMiB` since v0.1.0. On the author's machine the config said 4 GB while
  Docker was enforcing 6144 MiB — `apply` had never actually run there, which the
  absent `settings-store.json.memcap.bak` proves — so every agent budget memcap
  computed on that machine subtracted a ceiling nothing honored, and the machine
  had 2 GB more in play than the config described. `status` rendered it as
  `6.39 GB / 4 GB ceiling`, which reads as Docker overrunning a limit rather than
  as there being no limit at all.
- `status` now reads the enforced value and names both, and `watch` logs the same
  line throttled so the audit trail carries it. **Reported, never silently
  adopted**: 16 GB total with 4 GB for Docker is the policy the user chose, and
  enforcing against 6 instead would be memcap choosing a different one. An
  unreadable settings file, no Docker Desktop, or a `DOCKER_BUDGET_GB` of 0 all
  produce silence — an unknown ceiling must never be reported as a wrong one.
- **`MC_DOCKER_STORE` could not be overridden from the environment.** It was a
  plain assignment, and `bin/memcap` re-sources `docker.sh` on every invocation,
  so an override set beforehand was discarded — the same clobbering AGENTS.md
  records for function stubs. It is `${MC_DOCKER_STORE:-…}` now, like
  `MC_DRY_RUN` on the line below it.

### Tier 2 no longer reclaims what tier 3 is still judging

- **A browser subtree ranks first precisely because it is the biggest thing on the
  machine.** On 2026-08-26 at 21:10:30 tier 2 killed a Playwright driver, a headed
  Chrome carrying `--user-data-dir=…playwright_chromiumdev_profile-…`, and its six
  helpers — eight processes in one event. That Chrome was sim-classified, i.e.
  tier 3's population, which tier 3 only reclaims after measuring CPU flatness
  across the whole grace, and which it holds indefinitely while a live server is
  using it. Tier 2 selects by inference and has no idleness test of any kind, so
  the subtree expansion took a browser out from under every one of those rules.
- A candidate holding a sim that has not cleared `SIM_IDLE_GRACE_SEC` is now
  skipped, and the walk continues **down** the ranking rather than stopping — one
  protected browser must not turn into tier 2 never acting at all. **"Orphaned" is
  not "idle":** a Playwright run whose shell has exited is reparented to init while
  its tests are still running, which is exactly the shape tier 2 ranks first. A sim
  with no readable idle stamp blocks as well, because tier 3 stamps every sim pid
  on every pass — an unstamped one is a pid memcap has not seen yet, not one it has
  watched sit still.

### Logging

- **The one repeating decline v0.4.0 forgot to throttle.** `tier2: over budget but
  no candidate is both older than 300s and measurable` was written on every pass
  that reached it: 79 identical lines in 42 hours, the most frequent line in the
  file, on a machine that is chronically over budget with only young processes
  running. Every other per-pass decline has been throttled since v0.4.0. Its key
  clears the moment tier 2 finds a candidate again, so consecutive quiet spells
  still get their own lines.
- **The liveness line assumed a cadence the machine does not have.** It reported
  `alive (N passes since last mark)`, and the code's own comment called 60 passes
  "a healthy hour". Measured on an awake machine (0 seconds of sleep since boot),
  two consecutive intervals were **73 seconds** apart, not 60: `StartInterval` is
  a request and launchd coalesces timers. Healthy hours in the log ran 46–58
  passes, so anyone reading the count against the documented baseline would
  diagnose a stalling daemon that was working perfectly. The line now states its
  own window — `alive (48 passes in 3604s -- one every 75s)` — so a real stall is
  visible without outside knowledge.
- **The first pass after install logged `alive (1 passes since last mark)`**, with
  "last mark" being the epoch. It now says the clock started, and reports nothing
  it cannot derive.

## v0.5.0 — 2026-08-25

### Notifications carry memcap's own icon

- **Every memcap notification was attributed to Script Editor.** A notification's
  icon belongs to the app that posts it — `display notification` has no icon
  parameter, and a plain `osascript` call is Script Editor as far as Notification
  Center is concerned. So the alert saying memcap had just killed a dev server
  arrived wearing the icon of a text editor the user had never opened, and could
  only be silenced by silencing Script Editor for everything.
- `memcap init` now compiles a bundle for memcap to post through: an AppleScript
  applet carrying an `.icns` rendered from a single emoji (`NOTIFY_ICON`, default
  🧠). Everything it uses ships with macOS — `osacompile`, AppKit through JXA,
  `sips`, `iconutil`, `codesign` — which is what keeps a binary icon out of a repo
  that is otherwise entirely shell. `memcap notify` rebuilds it and posts a sample;
  `NOTIFY_ICON=none` removes it.
- **It is not load-bearing.** Rendering an icon needs a window server, so a machine
  without one (an ssh session, a headless runner) cannot build the bundle at all.
  That path logs why and posts exactly the way every previous version did, and the
  same fallback covers a bundle that exists but will not launch.
- **A failed build is recorded, not rediscovered.** The stamp holds the icon, the
  memcap that built it, and whether the build worked. Inferring "not built" from the
  app's absence would have made a machine that can never render an icon re-attempt a
  ~4-second `osacompile`/`sips`/`codesign` build on all 1,440 passes a day — the
  same shape as the tier 1 root-scan cost fixed in v0.4.0. A changed `NOTIFY_ICON`,
  an upgraded memcap, or `memcap notify` are what ask for a retry.
- Two things found while building it, both of which would have shipped silently:
  `open --args` does not reach an applet's `run` handler on macOS 26 (it surfaces as
  a **modal dialog** the user has to dismiss, which is worse than no notification),
  so the message travels through a file written atomically before `open` is called;
  and `osacompile` ships an `Assets.car` whose `CFBundleIconName` **wins over** the
  `.icns` next to it, so replacing the icon file alone leaves the stock AppleScript
  icon in place and looks exactly like a rendering failure.
- `NOTIFY_ICON` is validated as bytes, not characters: `[[:cntrl:]]` classifies
  ZERO WIDTH JOINER in a UTF-8 locale, so the first version of that check rejected
  👨‍👩‍👧‍👦 — an ordinary icon — as a control character.

### Fixed

- **Two `set -e` fragilities in the same shape as the config bugs.** `have=$(cat
  stamp)` on a missing file, and a bare `PlistBuddy -c Delete` for a key that is not
  there, both fail ordinarily and both would abort a caller running under `set -e`.
  Neither could bite `bin/memcap`, which does not set it; both bit the test suite,
  which does. They are written as `|| have=""` and `|| :` now.

## v0.4.0 — 2026-08-25

A six-agent forensic audit of eleven days of production logs (4,002 lines) found
ten defects. Every one of them failed **silently** — a value became wrong, or a
guard failed open, and nothing anywhere said so. That is the same shape as every
defect in this project's history, so the theme of this release is that memcap
now tells you when it is not doing its job.

### Consent and configuration

- **Answering "no" to enforcement did not stop enforcement.** `memcap init`
  wrote its pause marker with `touch "$(mc_state_dir)/paused"` while only the
  *config* directory had been created. On a fresh install the state directory
  did not exist yet, the `touch` failed silently, and memcap killed processes
  the user had explicitly declined. Only new installs were affected — exactly
  the population that could not tell.
- **`"n"` was not "no".** Every yes/no prompt compared against the literal
  string, so answering `n` to the same question also got you enforcement.
  Anything unrecognised now lands on the side that kills nothing.
- **A one-character config typo silently disabled everything.** The config was
  sourced without checking the result, so on a syntax error the keys *before*
  the error applied and the keys *after* it did not. A stray quote produced an
  87 GB agent budget on a 24 GB machine: nothing was ever over budget, no tier
  ever fired again, and the heartbeat reported it healthy. The file is now
  parsed before it is sourced, so a broken config changes nothing at all, and
  memcap refuses to enforce rather than acting on a policy the user never chose.
- **Every numeric knob failed open.** `[` returns status 2 on a non-integer and
  each gate sat to the left of an `&&`, so a bad value did not fail the gate —
  it removed it. `TIER2_MIN_AGE_SEC="5m"` was not a long minimum age, it was no
  minimum age, and a one-second-old process became a kill target. That is the
  Linux-only-`etimes` bug of v0.1.3 reborn through configuration. Leading zeros
  were also read as octal, so `016` silently meant a 20% tighter budget.

### What gets killed

- **An agent's own tooling was unprotected.** `AGENTPIDS` held only *direct*
  agent-CLI matches; the ancestry propagation fed memory accounting but never
  the protection list, while the dev-server list excluded only the CLI itself.
  Every MCP server, hook, and tool subprocess under a live session was both
  unprotected and classified as a dev server. Six of the ten real tier-2 kills
  in the audited window were `chrome-devtools-mcp` watchdogs running as
  grandchildren of a live `claude` session.
- **`EXTRA_AGENTS` was spliced into a regex unvalidated.** The README advised
  avoiding metacharacters; it is now enforced. An `a|` matched **every process
  on the machine**, making all of them agent-classified and every working
  directory a sweep root; a `foo,bar` matched nothing at all and left the user
  believing they had added protection.

### Measurement

- **A failed measurement silently halved every total.** `top`'s exit status was
  never checked and neither was `mktemp`, so any failure dropped every process
  to `ps` RSS — combined 12.60 GB became 7.28 GB, a 42% under-measurement with
  no log line and nothing in `status`. `SIM_KB` moved the *opposite* way in the
  fallback, so the degraded state was not even a consistent bias.
- **`mc_free_pct` returned a hardcoded 100 when `sysctl` was unavailable**,
  permanently disabling tier 1's low-memory trigger. It now reports 0 and says
  so — the one signal grounded in real physical memory rather than footprint.

### Growth

- **The learned sweep-roots file only ever grew.** Nothing pruned it; this
  machine reached 40 rows and every new project added one permanently. Tier 1
  costs roughly 5 ms per (orphan × root) pair, so 388 orphans against 40 roots
  already exceeded the 60-second service interval. Roots are now bounded by
  `ROOT_TTL_DAYS` and `ROOT_MAX`; a wrongly-dropped root is re-registered within
  one pass, which is what makes a short TTL safe.

### The enforcement tiers

- **Tier 3 had never fired — not once, in the tool's entire life.** Eleven days of
  logs: 1,973 declines, zero reclaims. The cause was `kill -0` used as a liveness
  test, which fails for **EPERM** ("alive, but not yours to signal") exactly as it
  does for **ESRCH** ("dead"). Root-owned `simdiskimaged` is listed in the simulator
  pattern and appears on any Mac with Xcode installed, so every pass declared it
  dead, deleted its idle stamp, re-saw it as never-tracked, and returned — through
  the one unlogged return in the function. A process that is not even in the
  reclaim pattern, and could never have been killed if selected, blocked the tier
  permanently. It predates both the v0.3.0 and v0.3.1 "fixes", which addressed the
  vetoes standing in front of it.

- **The invariant that came out of unblocking it: memcap never reaps a process its
  own vetoes count as evidence of active work.** With tier 3 working, the first
  thing it selected was a Chrome browser held open by a live `@playwright/mcp`
  server under an active session — idle *by design* between requests — while the
  same pass counted the author's `maestro` servers as proof that mobile work was
  happening. A resource cannot be both proof someone is working and reclaimable
  garbage. Enforced once at the kill choke point, over whatever the veto matchers
  return, rather than by excluding one vendor from one pattern.

- **Simulator protection now has three bands**, because the populations genuinely
  differ: a resource held open by a live server under an agent session is exempt
  while its holder lives; a session-owned process that is *not* server-held gets a
  longer clock (`TIER3_AGENT_TREE_GRACE_SEC`, default 1800) rather than immunity;
  anything unowned keeps the ordinary grace. Every exclusion is logged with its
  reason — the difference between this and the original bug is not that tier 3
  reclaims more, but that when it reclaims nothing it says why.

- **Tier 2 killed live work, reclaimed nothing, and misreported it.** Ten kills in
  the audited window recovered 126 MB against overages of 0.5–6 GB. It never
  consulted the mobile vetoes, so it killed the Metro bundler feeding a simulator
  one second after tier 3 had declined to touch that simulator because the
  developer was driving it. It ranked candidates by their own footprint and then
  killed the whole subtree, so a fat worker outranked the server that owned the
  worker pool — memcap fighting a supervisor that respawns. It now consults both
  vetoes, ranks by subtree total, protects an agent's whole tree, names what it
  actually killed, and can be switched off with `TIER2_ENABLED`.

- **Tier 1 had no age gate**, while tier 2's documentation claimed an age gate
  "keeps builds from ever being the victim" — a guarantee that existed in only one
  of the two tiers that can kill a build. `npm run build &` reparented to init was
  an instant target. `TIER1_MIN_AGE_SEC` (default 300) closes it. Still open, and
  documented rather than papered over: `ppid == 1` is also what `nohup` and
  `disown` produce, so a deliberately daemonized production server is
  indistinguishable from a leak — a real kill of `npm exec next start -p 3100`
  is the counter-example, and an age gate does not help because such a server is
  old by definition.

- **The 2-second SIGTERM→SIGKILL window killed recycled pids.** The recheck asked
  "is *a* process alive at this number", not "is it the one I signalled", and fed
  the survivors to SIGKILL **without passing back through the protection filter**.
  At 135 pids allocated per 2-second window, a 388-orphan sweep carries roughly
  half an expected wrong-process kill. Identity is now confirmed by start time and
  argv, and the filter is re-applied before the kill.

- **Tier 1 was on course to exceed its own service interval again.** Three process
  forks remained inside the per-(orphan × root) loop, including canonicalizing the
  same path twice. At 40 roots, 388 orphans measured 79 seconds against a
  60-second interval. The inner loop now forks zero times.

- **Kill records were truncated where they became informative.** All 376 records in
  the audited window collapse to four distinct strings, because the `node` binary
  path plus the `--require` shim consumed the entire 160-character budget and the
  script actually executed always fell past the cut.

- **An hourly liveness line is back.** The 28-hour outage was detectable only
  because a line happened to fire every 30 minutes; v0.3.0 removed it, so the same
  outage today would be indistinguishable from a quiet week.

### Knowing whether it works

- **`status` reported activity, not outcome.** It printed a heartbeat whether or
  not the pass had enforced anything, so the states where memcap deliberately
  refuses — an unparseable config, a Docker ceiling leaving agents no budget —
  stamped the heartbeat and were certified healthy. The heartbeat added in
  v0.1.4 to make non-enforcement visible had become what concealed it. `status`
  now reports the outcome, the measurement basis, and whether the LaunchAgent is
  actually loaded, each with its own remedy.
- **Freshness never proved the service ran the pass** — any manual
  `memcap watch` stamps it. `status` now asks `launchctl` directly, and reports
  `unknown` rather than `no` when it cannot ask.
- **A sleeping laptop produced false alarms.** Staleness is judged on a
  monotonic clock that does not advance during sleep, so a closed lid no longer
  reads as a dead daemon. False alarms are how a real one gets ignored.
- **`memcap off` and `on` wrote nothing to the log**, so a paused week and a
  dead week were indistinguishable in the audit trail forever. Both are logged,
  and `status` says how long it has been paused.


## v0.3.1 — 2026-08-19

### Fixed

- **v0.3.0 swapped one permanent tier-3 veto for another.** The
  active-mobile-tooling check added in v0.3.0 matched a tool's mere
  existence, not it actively driving a simulator — and `maestro`'s own MCP
  server idles for days between requests as one of the author's registered
  MCP servers, matching the maestro pattern and permanently vetoing tier 3 on
  the exact machine whose 1,643 dead declines motivated the whole change.
  Fixed post-ship, on the real process, not caught by the tests that shipped
  with it.

  Active mobile tooling (`maestro`, `xcodebuild`, `expo`, `react-native`,
  `detox`) is now CPU-checked the same way simulators are, reusing
  `mc_cputime_secs` and the same stamp-file shape in a new `tooling-idle/`
  directory: a pid matching one of these patterns that stays CPU-flat for
  `MOBILE_TOOLING_IDLE_SEC` (default 60s, shorter than `SIM_IDLE_GRACE_SEC`
  since a quiet CLI tool or server is more likely genuinely idle than a quiet
  simulator) no longer vetoes; real work — an actual `maestro` flow,
  `xcodebuild`, or `detox` run — keeps vetoing for as long as it burns CPU.
  Hands-on mobile work (Xcode, Android Studio, Simulator.app) is unchanged —
  a plain presence check, since those are GUI apps a human has open and CPU
  is not the signal there.

  New tests assert against `mc_reap_sims` itself with a long-lived,
  CPU-idle, maestro-shaped fixture — not against the matcher in isolation,
  which is exactly what let the first version ship with this bug still live.

- **A real bug found while building the above:** `pgrep -f` returns multiple
  matches newline-separated, not space-separated. When two processes matched
  the same active-mobile-tooling pattern at once (a test fixture alongside
  the real `maestro` MCP server), the newline between their pids broke the
  prune step's `case " $pids " in *" $pid "*)` presence check — which
  pattern-matches on a literal space boundary — so a still-alive, still-
  matching pid's stamp was wrongly deleted and recreated on every single
  pass, discarding its accumulated idle history each time. Fixed by
  normalizing `pgrep`'s output to spaces before concatenating.

### Configuration

- Added `MOBILE_TOOLING_IDLE_SEC` (default `60`).

## v0.3.0 — 2026-08-19

### Changed

- **Tier 3 no longer declines just because an agent session is alive.**
  Production data: it fired zero times in 1,643 real opportunities on a
  machine that always has a session open, while `rm -rf` on every decline
  reset every tracked simulator's idle clock to zero on every single pass —
  tier 3 could not fire even in principle, despite simulator memory counting
  against the budget the whole time. "An agent session is alive" was chosen
  as a conservative stand-in because a simulator can't be attributed to a
  session by process tree, not because it was ever the right proxy for "a
  simulator is in use."

  Idleness is now measured directly: each tracked simulator's own accumulated
  CPU time is sampled (`ps -o time=`, parsed by a new `mc_cputime_secs` —
  confirmed empirically that this is a different shape than `etime`, never
  rolling into an hour/day segment). A pid whose CPU stays flat for the full
  `SIM_IDLE_GRACE_SEC` grace period is reclaimed; real CPU work resets its
  clock. Two vetoes still block a reap outright, independent of CPU
  idleness — active mobile tooling actually driving a simulator (`maestro`,
  `xcodebuild`, `expo`, `react-native`, `detox`) and hands-on mobile work
  (Xcode, Android Studio, or Simulator.app open, unchanged from before) — and
  neither a veto nor an unready pass erases accumulated idle history anymore;
  only an actual reclaim does. A reclaim now logs which pid, how long it was
  idle, and its flat CPU baseline, for auditing after the fact.

  `TIER3_REQUIRE_NO_SESSION=1` restores the original, maximally conservative
  behavior for anyone who wants it back.

### Fixed

- **Discovered while building the above:** two of tier 3's mobile-tooling
  patterns depend entirely on the real process table, with no way to make
  them deterministic in an environment that happens to run one of those
  processes for an unrelated reason — confirmed on this very development
  machine, whose maestro MCP server (`java ... maestro.cli.AppKt mcp`,
  unrelated to any simulator) matched the maestro veto pattern and made the
  test suite's result depend on which MCP servers or IDEs happen to be
  running. Added `MC_ACTIVE_MOBILE_TOOLING`/`MC_HANDS_ON_MOBILE` escape
  hatches (same pattern as `MC_DOCKER_RUNTIME`), forced to a known value for
  every test.

### Configuration

- Added `SIM_ACTIVE_CPU_SEC` (default `2`) and `TIER3_REQUIRE_NO_SESSION`
  (default `0`).

## v0.2.0 — 2026-08-18

### Changed

- **memcap now installs and owns its own LaunchAgent**, instead of Homebrew
  managing it via the formula's `service do` block. `brew upgrade` was found to
  _remove_ that plist outright, not just unload it — confirmed twice, including
  a 28-hour outage on the author's own machine with no paused marker, no crash
  evidence, and uptime of 5 days. Because `RunAtLoad` lived in a plist that no
  longer existed, the service did not come back at login either. The v0.1.4
  heartbeat reported this correctly, which is how it was caught, but reporting
  a dead daemon isn't the same as having one.

  New commands: `memcap service install`, `memcap service uninstall`, `memcap
service status`. `memcap init` installs the service as part of setup;
  `memcap uninstall` removes it. The label (`com.alextitov19.memcap`) is never
  `homebrew.mxcl.memcap` — a plist Homebrew never created is one it cannot
  delete. An existing Homebrew-owned plist from an older install is detected
  and migrated away from automatically (`brew services stop`, then the plist
  removed) so a machine is never left with both agents loaded racing separate
  `watch` passes every 60 seconds. Plist content is unchanged: `RunAtLoad`
  true, `StartInterval` 60, and `ProgramArguments` resolved via `brew --prefix`
  at write time so it works on both Apple Silicon and Intel and always points
  at the stable `opt/memcap` symlink, never a versioned Cellar path.

  `status`'s stale/absent remedy text now says `memcap service install`
  instead of `brew services start` accordingly.

  `brew services start/stop memcap` is no longer part of the supported
  workflow — the formula's `service do` block is being dropped in the tap.

### Fixed

- **`memcap uninstall` called `brew services stop memcap` for real,
  unsandboxed, in every test run.** `tests/uninstall.bats` invokes the real
  `bin/memcap uninstall`, so every `bats tests/` run on a machine with memcap
  actually installed via Homebrew was quietly attempting to stop that
  machine's real enforcement. Both `launchctl` and `brew` invocations are now
  routed through `MC_LAUNCHCTL_BIN`/`MC_BREW_BIN` (same escape-hatch pattern as
  `MC_DOCKER_RUNTIME`), stubbed to fake binaries for every test via
  `MEMCAP_LAUNCHAGENT_DIR` and the test harness, not only the new
  service-specific tests.

## v0.1.4 — 2026-08-18

### Added

- **`status` now reports whether memcap is actually running.** A stopped
  service looked exactly like a quiet one: `status` still printed a full
  budget, nothing errored, and no notification fired. The author's own machine
  went 28 hours without enforcement before this was noticed, by chance — no
  paused marker, no crash evidence, nothing but a stale `actions.log`.

  `watch` now stamps `last-pass` with epoch seconds on every pass it
  completes, including the paused and misconfigured-budget early returns, and
  `status` renders how long ago that was: fresh ("`12s ago`"), stale past
  `STALE_PASS_SEC` (default 300) with the exact command to restart the
  service, or never run since install. A paused service with a fresh
  heartbeat still reads as paused, not dead. `status`'s exit code is
  unchanged either way — it stays an informational command.

### Configuration

- Added `STALE_PASS_SEC` (default `300`).

## v0.1.3 — 2026-08-17

**The first release with passing CI.** Use this one. Every earlier tag ships at
least one of the defects below.

### Fixed

- **The test suite assumed Docker Desktop was installed**, so CI failed on every
  run from v0.1.0 onward. GitHub's macOS runners have no Docker runtime, so
  `mc_docker_runtime` returned `none`, `mc_docker_apply` took its
  unsupported-runtime branch, and seven tests failed. The production code was
  correct throughout — that branch is the documented degradation path. Added
  `MC_DOCKER_RUNTIME` as an escape hatch so runtime-dependent tests are
  deterministic anywhere.

- **Sweep roots were silently rejected under a symlinked `$HOME`.**
  `mc_root_is_safe` and `mc_record_root` compared canonicalized paths against
  the raw `$HOME`. `/tmp` and `/var` are symlinks on macOS, so under such a home
  every candidate resolved to `/private/...`, matched neither pattern, and was
  discarded as "not under HOME" — leaving tier 1 with no roots at all and no
  error anywhere.

- **Tier 1 missed orphans behind a symlinked project path.** Roots are recorded
  from the kernel's resolved cwd (always canonical) but were matched against
  `ps -o command=` (argv, whatever string launched the process). For a project
  behind a symlink those never match. `mc_reap_orphans` now also compares the
  orphan's own canonical cwd against the canonical root.

  This widens tier 1 on every machine, not only symlinked ones: an orphan
  launched with a relative path (`node server.js`) has argv that contains no
  absolute root, so it was previously spared everywhere. Such processes are now
  reaped. They still must clear `ppid == 1`, the dev-server pattern, and a
  learned safe root.

- **`mc_pid_cwd` ran once per (orphan × root).** It spawns `lsof`, measured at
  35.8 ms. At 388 orphans against 12 recorded roots — the leak that motivated
  this tool — that is 4,656 spawns and a 167-second pass against a 60-second
  service interval, i.e. slowest exactly when the leak is worst. Both per-pid
  facts are now resolved once per pid, with the cwd lookup lazy so the common
  case pays nothing.

### Testing

- Replaced fixed `sleep 0.2` calls after spawning fixtures with `wait_spawned`,
  which polls until the process is visible to `ps`. Between fork and exec, `ps`
  still reports the forking shell, so tests raced under full-suite load: one
  tier-3 test failed one run in three while passing 6/6 in isolation.
- The suite must now pass with no Docker Desktop installed. Verify with
  `env HOME="$(mktemp -d)" bats tests/`.

### Documentation

- README rewritten for readers who have not seen the tool before: badges, the
  incident that motivated it, sample `memcap status` output, requirements, and
  the budget proposed for 16/24/32/64 GB machines.
- Added `CONTRIBUTING.md`, `AGENTS.md` (for coding agents working in this
  repository), issue forms, a pull-request template, and `CODEOWNERS`.

### Packaging

- The formula now uses a release tarball with a `sha256` instead of the git
  download strategy. That strategy existed only because the repository was
  private and Homebrew fetches tarball URLs with unauthenticated curl.

## v0.1.2 and earlier — withdrawn

v0.1.0 (2026-08-15), v0.1.1, and v0.1.2 (both 2026-08-16) were tagged during
development, never had a passing CI run, and carry the defects listed above.
They are left in place so the history is honest, but no one should install them.
