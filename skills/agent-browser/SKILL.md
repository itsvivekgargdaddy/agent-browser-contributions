---
name: agent-browser
description: Browser task workflows through Agent Browser MCP, with CLI fallback. Use for website navigation, forms, login, extraction, screenshots, testing and browser automation.
allowed-tools: Bash(agent-browser:*)
---

# Agent Browser

Use the MCP task workflow below for browser work. For workstation adoption, task recovery, request IDs, capacity, and operator handoffs, read [host operations](references/host-operations.md#workstation-and-task-operations).

Use `chromiumQ` when an explicit browser-build selection is needed. A missing
profile pin returns `browser_build_unavailable` before a new launch claim.
Inspect `browser_build` for the exact profile and review its `recovery.options`.
Use the chosen structured `cli` executable/arguments through the existing
explicit Remote View open path; current ChromiumQ comes from its ready manifest.
Preserve original tasks and inspect uncertain launch outcomes before selection.
Do not reset the profile or silently substitute another browser.
The legacy `stealthcdp_chromium` input continues to select the same browser
during migration. New service output uses `chromiumQ`.

## Handoff creator context

See [Handoff creator context](references/host-operations.md#handoff-creator-context).

## MCP task workflow

New Chromium launches retain normal popup blocking. Trigger expected popup
workflows through an ordinary user-activation click. A workflow that explicitly
needs unsolicited popups may opt out with the existing browser launch args;
changing launch args does not reconfigure a retained browser.

Unrelated session metadata updates do not block ordinary activity on an unchanged browser; admission checks the current browser identity and conflicting close operations atomically.

Writer custody survives executable unlink.

For a named account and service, resolve the profile in the registry before opening a task. Use `agent-browser service profiles lookup --account-id '<account>' --target-service-id '<service-id>' --json`. Confirm the selected record contains both the requested account and service, then pass its registry ID to `browser_open` with `profileMode: "existing"`. Use `--search` for free-text hints. If a display-label search misses, retry with the structured fields before reporting the profile missing.

Use `browser_open` with `{"serviceName":"my-app","agentName":"editor","taskName":"Edit draft","profile":"editorial","profileMode":"persistent","taskKey":"editing","url":"https://example.com"}`. Read `data.taskId`, `profileId`, `browserId`, `tabId`, `url`. Address actions with `taskId`. Reuse `taskKey` to preserve the page/edits without navigation; distinct keys separate tasks. `browser_close` ends only the addressed task. After a reattached browser closes, the service retries exit observations for up to five seconds. If the result is uncertain, use the recovery action returned with the error.

Use `task_briefing` to read the addressed tab's inactivity policy, deadline and current holds. Unattended Contacts Receipts tasks get the service idle window by default. An upload or unsaved work may need a longer finite window. Use the [tab lifetime control](references/cli-and-service.md#retained-handoff-recovery) and keep the original handoff link for resumption.

Clicks deliver pointer input; verify page state. [Profile rules](references/cli-and-service.md#task-clicks-and-profiles).

Installed viewers: [qualification](references/cli-and-service.md#native-journey-qualification).

Use `browser_handoff({ "taskId": "<task-id>" })` for human assistance. The eye controls human input independently of agent input. Require `operatorVisible.state=ready`, return complete `data.handoffUrl`, retain the task ID and never assemble provider URLs. For `remote_view_public_origin_missing`, review `AGENT_BROWSER_PUBLIC_ORIGIN`; reconnect MCP after configuration changes. See [handoff recovery and configuration](references/cli-and-service.md#retained-handoff-recovery).

Reuse the same handoff after a CDP-free exit; reconcile interrupted conversions explicitly.
A confirmed mode change restarts the same profile, retains its tabs and session names, and updates every attached task to the replacement process. After exit, the old PID and desktop assignment are historical records, not reasons to refuse the replacement. Use Stock Google Chrome or configured Chromium StealthCDP. If a retained executable points to Chrome for Testing, select an approved build before relaunch and check profile compatibility.
Retained handoff recovery: [guide](references/cli-and-service.md#retained-handoff-recovery).

The green arrow controls fresh agent input. Read it with `browser_control` operation `automation_status`. Change it using `enable_automation` or `block_automation` only on human instruction. A request to click while blocked does not authorize enabling input. Use `browser_continue` for fresh observation with the same `taskId`. Preserve edits and the [pending-mode boundary](references/cli-and-service.md#retained-handoff-recovery). With automation blocked, use a structured selector, text, URL or load-state wait to observe progress. JavaScript wait predicates can change the page and require enabled automation.

Nested login outlines require same-frame boundary or bounded connected-field proof; conflicting mask/value evidence stays unverified. Distinct controls retain ambiguity.

Saved login: use [native login controls](references/cli-and-service.md#native-login-controls) with the retained episode; no password export or input replay.

For an operator-requested stuck-browser restart, inspect `mode`, then use `mode_convert` with that same mode and one stable `operationId`: `prepare`, then `relaunch` with `ownerConfirmed: true`. Keep the profile and logical tasks; reconcile lost replies on that operation and verify the retained page with `browser_continue`. Browser-scope `browser_close` is not the shared-browser restart path.

A mode change keeps the desktop and generation of an existing Native handoff. If that desktop is unavailable, inspect the original mode operation. Once the same assignment is available and the operation reports `launch_absent`, confirm `relaunch` on that operation.

## Standalone authentication

For Iowa State Outlook, follow the [Iowa State sign-in steps](references/authentication.md#iowa-state-outlook-sign-in)
through native security-key dismissal, password entry and the SMS option under additional verification methods.

Follow explicit service authentication instructions and authorized credential paths. Keep credential pairs together and secrets inside private input channels. Read [standalone authentication](references/cli-and-service.md#standalone-authentication) before Auth discovery or saved-password use.

## Hosted workflow guidance v1

See [Hosted workflow guidance v1](references/host-operations.md#hosted-workflow-guidance-v1).

## Operator workspace

See [Operator workspace](references/host-operations.md#operator-workspace).

## Capture browser lessons

See [Capture browser lessons](references/host-operations.md#capture-browser-lessons).

## Sharing a profile between tasks

See [Sharing a profile between tasks](references/host-operations.md#sharing-a-profile-between-tasks).

## CLI fallback

If browser_open is absent, report missing MCP integration and use installed CLI help while configuring the client. Preserve task IDs, profiles, peers and uncertain originals. Read [CLI fallback](references/cli-and-service.md#cli-fallback) before maintenance, closed-task recovery or fallback commands.

## SiteGuide routines

For Outlook Online mail search or composition, calendar and Teams meetings,
Groups and membership, or contact lists, read the
[Outlook Online SiteGuide](references/outlook-online.md).

Discover `category:"playbooks"` and use `browser_command` in the existing task. Before login, hosted-helper use, guide development or bounded collection, read [SiteGuide routines](references/cli-and-service.md#siteguide-routines) and [the routine guide](references/playbooks.md). Verify the intended account/company; browser login and OAuth/API readiness are separate.

## References

Preserve peers and original task IDs during recovery. Discover advanced
operations with `browser_discover`. Read [commands](references/commands.md),
[auth and delivery recourse](references/authentication.md), [sessions](references/session-management.md)
and [diagnostics](references/cli-and-service.md#dashboard-summary-diagnostics).

## Additional operations

See [Additional operations](references/host-operations.md#additional-operations).

## Evidence-backed login progress

See [Evidence-backed login progress](references/host-operations.md#evidence-backed-login-progress).
