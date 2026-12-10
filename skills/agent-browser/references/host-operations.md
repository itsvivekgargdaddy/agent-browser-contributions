# Host operations

## Workstation and task operations

For an uncertain browser action, inspect its original with `agent-browser --json mcp task-operation TASK REQUEST`. After background reconciliation checks the available evidence, **Outcome unknown** includes the action and its original time. Agent Browser stops checking that action and the browser remains usable. New owner evidence or an operator's `reconcile` request checks the original again. A new attempt requires a fresh instruction and a new request ID.

Change operation, artifact, reconnect and lane budgets live: [capacity guide](cli-and-service.md#task-operation-capacity).

Use `task_operation new_request_id` before a retriable dispatch, then reuse its ID. Settled originals have a seven-day default retry window. An expired ID sends no input. Only a fresh instruction warrants a fresh ID.

For recovery, capacity and owner continuation, see [continuation](cli-and-service.md#continue-after-a-refusal).

Inspect an unfinished initial launch with `browser_command` using `action: "launch_status"` and `params.launchId` from the Open failure. This read works before a task exists. If Chrome occupies the profile, keep it open or close that exact window. Launch status reports the original worker boot evidence. A distinct Open can settle a legacy claim with no worker record once it verifies that the exact profile is vacant. A verified owner-host reboot clears prior-boot workers. Recovery checks current vacancy in both cases.

For MCP `browser_open`, supply an optional `requestId` when you need durable launch readback. Reuse the same arguments and request ID to check the original launch without dispatching another Open. Use a fresh request ID for a distinct Open.

For Native application-pool `remote_view_open`, use the top-level `openRequestId` for an initial Open. An identical retry returns launch readback. Existing-target selection uses its existing continuation.

For public refusal occurrence IDs and no-launch task error-log readback, see [the CLI and service reference](cli-and-service.md#recover-a-public-refusal).

Authelia supplies access; dashboard login, enrollment and roles are disabled.
If a dashboard startup script fails to load during an upgrade, the page reloads once.
If it still fails, use Reload dashboard to retry.

For enrolled Im Receipts profiles, use Open browser for viewing. Take control is available in the Browsers profile details and when you choose an existing profile in the Open browser dialog.

[Control and credentials](cli-and-service.md).

Builds: [defaults/readiness](cli-and-service.md#build-readiness).

`candidate status` exposes `coordinationLedger`; `candidate inspect` uses `--input-closure`; `candidate install` needs `--sealed-artifact`. [Guide](cli-and-service.md#sealed-candidate-maintenance).

Use `chromiumQ` when an explicit browser-build selection is needed. A missing
profile pin returns `browser_build_unavailable` before a new launch claim.
Inspect `browser_build` for the exact profile and review its `recovery.options`.
Use the chosen structured `cli` executable/arguments through the existing
explicit Remote View open path; current ChromiumQ comes from its ready manifest.
Preserve original tasks and inspect uncertain launch outcomes before selection.
Do not reset the profile or silently substitute another browser.
The legacy `stealthcdp_chromium` input continues to select the same browser
during migration. New service output uses `chromiumQ`.

When existing assignments have no observable viewing target, a fresh browser open requests another desktop until it finds a usable one or reaches the pool limit, provided the previous acquisition is confirmed. A confirmed replacement remains eligible if another desktop leaves the pool. Before reporting that no target is usable, a fresh open rechecks transient observation failures once. At the limit, restore a viewing target or make capacity available before opening again.

For `remote_view_pool_provisioning_failed`, Remote View exhausted both desktop reservations. Submit a fresh open for the same task once provisioning is available. If supplying a request ID, use a new one. An ambiguous acquisition keeps its original request for reconciliation.

If the open fails before creating a task, call `browser_command` with action `failure_log` and the returned `failure.occurrenceId` in `params.occurrenceId`. The matching record contains `details.providerCause` and `details.executableNextAction`.

New disposable-profile handoffs expire after seven days by default. Include the returned
handoff expiry when sharing the link. Durable-profile links default to perpetual validity.
The Handoffs drawer lets the operator extend a link or keep it indefinitely.

## Handoff creator context

A compatible Remote View gateway can open an administrator handoff directly on its verified desktop generation. Browser focus and usage registration are unnecessary for this redirect. Opening the desktop alone does not record first human use.


Immutable `serviceName`, `agentName` and concrete `taskName` attribute creation; they are not authenticated identity. [Creator context](cli-and-service.md#handoff-creator-context).

The dashboard rail lists browser windows and tabs while session labels load. Select a tab to connect its known native desktop immediately. Focus and background inventory updates preserve the open viewer. The dashboard renews an expired signed focus request once while the same tab is selected. The daemon owns session attachment and tab expiry. Use Reconnect to desktop on a failed tile and the toolbar refresh for inventory.

## Hosted workflow guidance v1

Read [host integration](host-integration.md) before placement,
attachment, sharing or takeover. Preserve existing task ownership. Discover
runtime schemas; visible pixels do not prove account or input ownership.
For advanced operations and recovery, read [workflow transport](cli-and-service.md#retained-workflow-transport).
Return, store, and reopen only `handoffUrl`, the opaque `/remote-view/<handoff-id>` URL.
Never send providerExternalUrl or raw Guacamole URLs.
Page actions require `taskId`; retries keep the same task and request identity.

## Operator workspace

Read [Workspace](cli-and-service.md#operator-workspace) for tabs, sharing and handoffs. Focus needs an owned tab; reviews are opt-in. Rail catches up once. Remote View owns view/auth. Terminal pool replay retains history. Inspect diagnostic age, byte budgets and background reclamation with `agent-browser runtime history retention --json`.

[Manual login](cli-and-service.md#manual-login) is CDP-free. For CDP, end the process with browser scope and actor/reason, then reopen that profile.

## Capture browser lessons

After a semantic browser task reveals a reusable success or failure, use
`writing-for-agents` and follow [Capture and consolidate browser lessons](playbooks.md#capture-and-consolidate-browser-lessons) before closeout.

## Sharing a profile between tasks

Use a separate task/session and tab per workflow. Shared profiles share login and
persistent site state. Successful activity refreshes the addressed task and tab.
The owner tracks inactivity across restarts and automatically reclaims eligible
idle browsers and unreferenced disposable profiles. Read [sharing and continuity](cli-and-service.md#shared-profile-workflow-continuity)
before coordinating peers, foreground input or lifecycle effects.

## Additional operations

For an operator-requested fresh start, [runtime reset](cli-and-service.md#explicit-runtime-reset)
ends production tasks and unsaved pages. Read its preview and recovery procedure before applying it.
Read [builds, modes, teaching and owner waits](cli-and-service.md#browser-mode-and-builds)
before those operations. Copies do not prove login; never replay pending or uncertain input.

Public task tools: `browser_snapshot`, `browser_screenshot`, `browser_click`,
`browser_fill`, `browser_navigate`, `browser_tab`, `browser_retention`,
`browser_reconnect`, `browser_policy`, `browser_artifact`.

Native saved entry/submit keeps exact-account, mask and ambiguity checks. `ownerTimeoutMs` (100..300000) and optional `ownerDeadlineAtMs` bound one invocation without renewing freshness or replaying input; see the Native workflow reference.

SDK:300s default. ACK-prefix resume keeps original clocks; never replay unknown input.

### Exact lost-task retirement

Read [exact retirement](cli-and-service.md#exact-lost-task-retirement) before browser `task_retirement`. Preserve task/operation IDs; never replay unknown input. Identity inspection accepts reconciled history; retirement remains strict.

[Window recovery](cli-and-service.md#replacement-placement).

Completed ordinary click/evaluate failures support original-request reconciliation
while the shared dispatcher supervisor remains alive. Exact producer completion,
current task/process/epoch and fresh target observation are required. Unknown
outcomes remain retained; this never permits replay or private/native input.


If the task has no tab (`mode_operation_tab_missing`), create one through `browser_tab` with `operation: "new"` and a stable `tabKey`, using `about:blank` or an explicitly requested read-only URL. This rejoins the verified browser without removing profile data. Then prepare the restart with the same operation ID. A recovery tab is a new action; it does not resolve or replay the original uncertain action.


## Evidence-backed login progress

Read [evidence-backed login progress](cli-and-service.md#evidence-backed-login-progress) for Auth progress, recovery, independent verification and continuation. Native ownership metadata never proves human activity.

Latency: [phases](cli-and-service.md#optional-command-latency-diagnostics).

[Login and grant continuation](cli-and-service.md#continued-login-and-scoped-override-capacity).

Time: [freshness and deadlines](cli-and-service.md#native-freshness-time).


For a configured CDP-free Auth Receipts route, `browser_command` with
`action: "native_paste_target"` returns the current native window binding to
the Auth owner. This is a read-only metadata action. Auth and Remote View
deliver the approved password privately. Use native input for focus and
submit only after acknowledged paste delivery.
