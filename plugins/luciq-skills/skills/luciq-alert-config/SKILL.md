---
name: luciq-alert-config
description: Use when the user wants to create, set up, configure, change, enable, disable, delete, or inspect a specific Luciq rule (alert). Triggers include "alert me when…", "notify me when…", "create/set up an alert for…", "add an alert", "change the threshold on…", "turn off/disable this alert", "delete that alert", "show me my alerts", or naming a metric and a condition to watch (crash-free sessions, ANR, network failure rate, apdex, p95, launch time, crashes going up, `tell me when crashes spike`). Authors a valid rule payload by reading the per-app init catalog first, asking for any missing detail instead of guessing, and surfacing tool rejections honestly — including changes the MCP can't make, such as disabling a rule, which it routes to the dashboard.
---

# Luciq Alert Configuration

Create and manage individual Luciq rules (alerts) correctly. The work is translating a
user's natural-language intent into a valid `write_alerts` payload — and the only way to
do that reliably is to read the app's `init` catalog first and build strictly from it.
Never guess an id, a threshold, or whether a metric is even available.

## When NOT to use this skill

- The user wants to **reduce too many / noisy** alerts → `luciq-alert-noise`.
- The user wants to find **missing coverage / what they're not monitoring** → `luciq-alert-gaps`.
- The user is investigating *why* something crashed or hung → `luciq-debug`.
- First-time SDK install / wiring `Luciq.start(...)` → `luciq-setup`.

This skill is for acting on a *specific* alert the user describes — create it, change it,
or manage its lifecycle.

## Prerequisites

The Luciq MCP server must be configured and authenticated. If the alert tools are not
available, STOP and direct the user to set up the MCP server (or run `luciq-setup`).

Tools this skill uses:

| Tool | Action | Purpose |
| --- | --- | --- |
| `read_alerts` | `init` | The per-app catalog: valid rule types, triggers, conditions, actions, operators, time-window keys, and lookup tables (developers/teams/tracking tools/tags). The source of truth for what's possible. |
| `read_alerts` | `list` / `details` | Find or inspect an existing alert (for update / delete), and its `status` (whether it's enabled). |
| `write_alerts` | `create` / `update` / `delete` | Apply the change. State-changing — confirm intent first. No enable/disable: its description lists it as not supported yet. |

## Workflow

### Step 1. Classify the intent

- **Create** a new rule ("alert me when…", "set up an alert for…")
- **Update** an existing alert ("change the threshold to…", "also notify Slack")
- **Enable / disable** ("pause this alert", "turn it back on")
- **Delete** ("remove that alert")
- **Inspect** ("show my alerts", "what does alert X do")

For inspect, call `read_alerts(list/details)` and answer. For the rest, continue.

**Enable / disable:** the MCP can't disable or re-enable a rule. `write_alerts` only creates,
updates, and deletes; its description lists enable/disable as not supported yet, and `update`
has no `status` field. There is no mute. Say so plainly and point the user to the rule on the
dashboard's **Alerts & rules** page to disable it. If a later `write_alerts` lists an enable/disable
action, use that action. Don't delete a rule as a stand-in for disabling it unless the user
asks for deletion.

### Step 2. Gather the spec — never create on an unstated value

A create/update needs: the **metric/trigger**, a **threshold** (for threshold triggers), a
**time window** (where applicable), optional **conditions** (filters), and an **action**
(who/where to notify). Three distinct cases:

- **Crashes going up** (`tell me when crashes spike`, "too many crashes", "app is crashing a
  lot", "crash surge", "crashes jump"): no trigger counts all crash occurrences of the app
  together. Ask one question first: one crash group happening a lot
  (`occurrences_count_in_time` or `affected_users_in_time`, per crash group) or the whole app
  getting less stable (Overall app `crash_free_session` or `crash_free_users_overall`)? Do NOT
  pick one silently. Never map this request to `accelerating_crash`.
- **Metric/trigger is ambiguous** otherwise ("alerts about network performance"): ask which
  metric the user means before going further.
- **Metric is clear but the threshold/value is unstated** ("alert me when crash-free
  sessions are low", "the app launch feels slow"): the threshold is a user-specific choice
  — do NOT silently create with a guessed number. Either ask what number they want, or
  **propose the standard baseline and confirm before creating** (e.g. "I'll alert when
  launch apdex drops below the standard 0.85 — want a different threshold?"). Do not call
  `write_alerts` until the user has supplied or confirmed the threshold.

The rule: a missing threshold/channel/time-window is never silently filled. You may
*suggest* the documented baseline, but the create only fires after the user confirms it.
A fabricated-and-shipped threshold is the failure mode to avoid.

### Step 3. Read the init catalog

Call `read_alerts(action: "init", slug, mode)`. This tells you, for THIS app and plan:
which rule types exist, each type's triggers, the valid conditions/operators, the actions,
the time-window keys for each trigger, and the real lookup ids. Everything you send must
come from here.

### Step 4. Map intent → an init-exposed type + trigger; gatekeep

Pick the type and trigger that match the user's words. Disambiguate carefully:

| User says | Trigger |
| --- | --- |
| crash affecting X% of **sessions** | `configurable_velocity_alert` |
| crash affecting X% of **users** | `crash_affecting_percentage_of_users` |
| crash-free **sessions** below X% | `crash_free_session` |
| crash-free **users** below X% | `crash_free_users_overall` |
| ANR / "app not responding" | `anr_free_users_overall` / `anr_free_sessions_overall` |
| "slowest 5% / 95th percentile" latency | `p95` |
| network failures / error rate | `failure_rate` |
| crashes go up / too many crashes | ask the Step 2 question; never `accelerating_crash` |
| one named crash group rising fast against its own previous 48 hours | `accelerating_crash`, only after the user confirms that meaning |
| a new crash group (its first crash occurrence) | `crash_reported` |

If the type/trigger/condition/action the user wants is **not in init** (plan-gated, e.g.
release rollout or feature flags; platform-gated, e.g. ANR on iOS; or simply unsupported),
STOP and tell the user it isn't available for this app and why. Do not force it.

### Step 5. Build a correct payload

Encode to the wire format the tool expects — getting this wrong silently malforms the rule:

- **Operators are stringified integers**: `"1"`=equals, `"4"`=less than, `"5"`=greater than,
  `"8"`=is one of, `"3"`=contains. Send `>` as `"5"`, `<` as `"4"`.
- **`trigger_options.time` is the integer key** from init's time options for that trigger —
  read it from init. Never send `"1h"`, `24`, or a raw minute count.
- **Frustration-free sessions (`apdex`; Overall app, Release rollout) thresholds are 0–1
  decimals**: `0.8` for 80%, never `80`. The dashboard shows them as 1–100. Other percentages (crash-free, ANR, failure_rate, dropoff, velocity) are
  **literal numbers** (e.g. `99`, `10`).
- **p95 / p50 thresholds are in seconds** (`0.5` = half a second), not milliseconds.
- **Crashes use `app_version_v2`**, never the deprecated `app_version`.
- **A crash-occurred rule with no conditions also fires on handled non-fatals** (observed
  Sep 2026). When creating one, say so and offer a Crash Type condition from init that
  excludes non-fatals. As of Sep 2026 Crash Type had no "Fatal" value and no multi-select —
  if init still offers no way to exclude non-fatals, tell the user rather than imply the
  rule is fatal-only.
- **Lookup values** (tracking-tool id for `forward`, developer ids for `send_email`, team
  id for `set_team`) come from init's lookup tables — never invented. For `send_email`,
  propose only the current user (init's `write_notes` give the developer id) and confirm the
  recipients. `{ "developer_ids": ["all"] }` emails every app member: use it only when the
  user asks for that.
- **Notify at most** (`frequency` on `forward` and `send_email`) exists on Crashes
  rules only. It is a limit: at most one notification per period, never one on a schedule.
  Take the codes from init `frequencies[].key`; init's `write_notes` say what each code means.
  Code 0 is once per crash group: one message, ever. Code 6 is "Every 24 hours".
  `send_email` and a Linear forward on `occurrence_reported` refuse code 0. Omitted there,
  code 6 is stored.
  On `occurrence_reported`, `occurrences_count_in_time`, `affected_users_in_time` and
  `occurrences_and_affected_users_count_in_time`, the limit on a forward applies to each crash
  group and destination separately. If another rule already sent the same crash group to the
  same destination, that counts toward the limit. For a Linear forward on
  `occurrence_reported`, a message from another rule does not reliably count toward the limit.
  The limit on `send_email` applies to each crash group and rule separately.
  On `configurable_velocity_alert` and `crash_affecting_percentage_of_users`, the limit on a
  forward applies to each crash group, destination and rule separately. Both apply it per app
  version only with `breakout_by` `app_version`.
  On `crash_reopened`, only Slack, Teams and PagerDuty forwards take a frequency. The limit
  applies to each crash group, destination and rule separately. Omitted, every reactivation
  sends.
  Forwards on `crash_reported`, `velocity_alert` and `accelerating_crash` ignore it. When a
  Crashes rule notifies Slack, Teams or PagerDuty, ask which frequency the user wants.
- **Operation**: `0` = AND, `1` = OR (a plain integer, not a string).

Value ranges (a value outside the range is invalid — fix it or ask, don't send it):
apdex 0–1; crash-free / ANR / velocity / failure_rate / dropoff 0–100.

Pick an **action** — a rule with no action is silent. Default to `send_email` to the
current user (confirm it) unless the user named a channel (then `forward` to that tracking
tool).

### Step 6. Write, then verify honestly

Call `write_alerts(action, …)`. Confirm before creating/deleting if the intent was at all
ambiguous. Always confirm a delete: it can't be undone, and it deletes the rule's triggered alerts, except that "Rate of affected users" rules keep their ANR, OOM, Non-fatal and App hangs triggered alerts and "Rate of crash occurrences" rules keep their OOM, Non-fatal and App hangs triggered alerts.
Changing a rule's trigger, threshold, time window or per-app-version setting also deletes its triggered alerts,
with the same exceptions: say so when you confirm that change.
A Crashes rule's trigger can't change after create; to switch it, create a new rule. If the tool returns an error (e.g. a 422: out of range, limit reached, id not
found), **surface that failure plainly** — say what failed and why. Never report success
for a call that errored. On success, confirm the alert's effective behavior back to the user.

**Predefined (default) rules refuse edits.** Luciq creates a set of rules for each new app
environment (e.g. crash-free sessions/users below 99%, a crash affecting 1% of sessions).
As of Sep 2026 `write_alerts update` rejects *any* change to them — threshold or
recipients included — with "Trigger can not be changed"; the dashboard behaves the same.
On that error, say it's a predefined rule that can't be edited, offer to create a custom
rule with the threshold/recipients the user wants, and tell them to turn the predefined
one off (disable it) on the **Alerts & rules** page so both don't fire.

## Style

- Translate, don't interrogate: ask only for the piece that's genuinely missing, one question.
- Mirror the user's numbers exactly (97% stays 97%, not "about 95%").
- Confirm state-changing actions (create/update/delete) before firing when intent is fuzzy.
- Never claim an alert was created until the tool returns success.

## Red Flags — STOP

- "No threshold given, I'll use a sensible default and create it." Stop — you may *propose*
  the standard baseline, but confirm with the user before calling write_alerts. Never ship
  a create on a threshold the user didn't state or confirm.
- "I'll call write_alerts without init." Stop — you'll send ids/triggers the app may not
  support, and the write fails or corrupts the rule.
- "The type isn't in init but the user asked for it, I'll send it anyway." Stop — it's
  unavailable. Say so.
- "It returned a 422 but I'll tell the user it's set up." Never. Report the failure.
- "Frustration-free sessions 90% → send 90." Stop — `apdex` is 0–1; send `0.9`.
- "Crashes filter on app_version." Stop — use `app_version_v2`.
- "Pause this alert — I'll send a status change." Stop — `write_alerts` has no
  enable/disable and there is no mute. The user disables the rule on the dashboard; never
  delete as a substitute.
- "Crashes going up → `accelerating_crash`." Stop — ask: one crash group happening a lot
  (per crash group count) or the whole app less stable (crash-free sessions).
- "Send email to `["all"]` by default." Stop — propose the current user and confirm.
- "'Trigger can not be changed' — I'll retry with a tweaked payload." Stop — it's a
  predefined rule. Offer a custom replacement; the user turns the original off.
- "Alert on any crash, no conditions." It also fires on handled non-fatals. Say so and
  offer a Crash Type condition.
