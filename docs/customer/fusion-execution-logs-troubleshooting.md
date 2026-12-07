# Troubleshooting Workfront Fusion Scenario Failures with the Public API

This guide shows how to use the **Workfront Fusion v3 Public API** to:

- Find failed runs of your critical scenarios as soon as they happen.
- Identify the module that failed and the reason it failed.
- Inspect the data that module received and returned.
- Recover runs that were stored as incomplete executions.
- Send all of this into your own observability platform, such as Datadog, Splunk, Elastic or an OpenTelemetry collector, so your team can alert and triage without contacting Adobe Support.

---

## Contents

1. [Solution overview](#1-solution-overview)
2. [Prerequisites](#2-prerequisites)
3. [Key concepts](#3-key-concepts)
4. [Troubleshooting workflow](#4-troubleshooting-workflow)
5. [Forwarding failures into your observability platform](#5-forwarding-failures-into-your-observability-platform)
6. [Quick recipes](#6-quick-recipes)
7. [Reference: codes and values](#7-reference-codes-and-values)
8. [Best practices and limitations](#8-best-practices-and-limitations)
9. [Coming soon: Fusion as the polling platform](#9-coming-soon-fusion-as-the-polling-platform)

---

## 1. Solution overview

```mermaid
flowchart LR
  A[Fusion v3 API<br/>/logs, /dlqs, /scenarios] -->|poll every 1-2 min| B[Your poller<br/>cron / serverless / container]
  B -->|enriched failure events| C[Observability platform]
  C --> D[Alerts / on-call]
  C --> E[Engineer triage<br/>using the API drill-down]
```

| Need | API |
|---|---|
| Which runs failed? | `GET /api/v3/logs` |
| Summary of a single run | `GET /api/v3/logs/{executionId}` |
| Which module failed, and why? | `GET /api/v3/logs/{executionId}/details` |
| What data did the module receive or produce? | `GET /api/v3/logs/{executionId}/bundles` |
| Runs waiting to be retried (incomplete executions) | `GET /api/v3/dlqs`, `/dlqs/{id}`, `/dlqs/{id}/blueprint`, `/dlqs/{id}/bundle` |
| What changed or what the scenario depends on | `/scenarios/{id}/versions`, `/scenarios/{id}/dependencies`, `/connections/{id}` |

---

## 2. Prerequisites

### 2.1 Credentials and access

1. In the **Adobe Developer Console**, create a project with an **OAuth Server-to-Server** credential for Workfront Fusion.
2. Give the technical account access in Fusion. By default it can't see any data.
   - **Recommended:** add it as a **team member** of each team that owns critical scenarios (least privilege).
   - **Alternative:** make it an **Organization Owner** if it must reach every team.
   - Admin access in the Adobe Admin Console is needed only if you also want to read **activity logs**.

See [Getting Started](https://developer.adobe.com/workfront-fusion-apis/getting-started/) for step-by-step instructions.

### 2.2 Get an access token

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  -d "grant_type=client_credentials&client_id=$CLIENT_ID&client_secret=$CLIENT_SECRET&scope=openid,AdobeID,profile,additional_info.projectedProductContext"
```

Tokens are valid for **24 hours**. Cache the token and reuse it, and request a new one shortly before it expires.

### 2.3 Required headers

Send these headers on every request:

| Header | Value |
|---|---|
| `Authorization` | `Bearer <access_token>` |
| `x-api-key` | Your Client ID |
| `x-organization-id` | Your numeric Fusion organization ID |
| `x-gw-region` | Your Fusion region, for example `or2` |

If you don't know your region or organization ID, call `GET /api/v3/users/me/regions`. It needs only the token.

All examples below assume these variables are set:

```bash
export BASE=https://fusion.adobe.io/api/v3
export H=(-H "Authorization: Bearer $TOKEN" -H "x-api-key: $CLIENT_ID" \
          -H "x-organization-id: $ORG_ID" -H "x-gw-region: $REGION")
```

---

## 3. Key concepts

| Concept | Meaning |
|---|---|
| **Execution** | One run of a scenario. It has an `id` (a 32-character string), a `status`, a `timestamp`, a `duration`, an error code and message, and per-module operation counts. |
| **Execution status** | `0` running, `1` success, `2` warning, `3` error. |
| **Deactivated** | `deactivated: true` means this run **turned the scenario off**. The reason is in `deactivationReason`. Treat it as the highest severity. |
| **Details (events)** | The step-by-step event log of a run. Each event has a `level` (`4` = error, `5` = fatal), a `source` (the module that emitted it) and error `details`. |
| **Bundles** | The input and output data of each module operation in a run. |
| **Incomplete execution** | A failed run that Fusion stored so it can be retried. It's created only when the scenario setting **Allow storing of incomplete executions** is on. In the API it's called a DLQ. |
| **Execution kind** | `scenario` for a normal run, or `dlq` for a retry of an incomplete execution. |

---

## 4. Troubleshooting workflow

### Step 1: Identify your critical scenarios

Mark your critical scenarios in one consistent way, for example by putting them in a dedicated folder or giving them a name prefix such as `[P1]`. Then list them:

```bash
# By folder
curl -G "$BASE/scenarios" "${H[@]}" \
  --data-urlencode 'property=folderId==501' \
  --data-urlencode 'fields=id,name,teamId,hookId,isActive,isPaused,isInvalid' \
  --data-urlencode 'orderby=+id' --data-urlencode 'limit=200'

# By name prefix
curl -G "$BASE/scenarios" "${H[@]}" --data-urlencode 'property=name~^\[P1\]'
```

Keep this list cached and refresh it every 10–15 minutes. While you do, check `isActive`, `isPaused` and `isInvalid`. If a critical scenario is no longer active, raise an alert even when no failed run has been recorded.

---

### Step 2: Find failed executions

#### Option A: Per scenario (recommended for critical scenarios)

```bash
curl -G "$BASE/logs" "${H[@]}" \
  --data-urlencode 'scenarioId=123' \
  --data-urlencode 'property=status==3' \
  --data-urlencode 'property=timestamp>=2026-10-29T00:00:00.000Z' \
  --data-urlencode 'orderby=-timestamp' \
  --data-urlencode 'limit=50'
```

#### Option B: Across the organization (one call for many scenarios)

```bash
curl -G "$BASE/logs" "${H[@]}" \
  --data-urlencode 'property=status==3' \
  --data-urlencode 'property=teamId==88,89' \
  --data-urlencode 'property=timestamp>=2026-10-29T00:00:00.000Z' \
  --data-urlencode 'orderby=+timestamp' \
  --data-urlencode 'limit=200'
```

Each item's `kindId` is the scenario ID. Use it to keep only your critical scenarios.

> Organization-wide queries can only be sorted by `timestamp`. They can only be filtered on `id`, `kind`, `teamId`, `status`, `timestamp`, `deactivated`, `type`, `trigger`, `errorCode` and `errorMessage`. For more filters, use Option A.

#### Useful filters

| Goal | `property` value |
|---|---|
| Errors only | `status==3` |
| Errors and warnings | `status==2,3` |
| Runs that turned the scenario off | `deactivated==true` |
| A specific error code | `errorCode==TIMEOUT` or `errorCode==TIMEOUT,LIMIT` |
| Error message contains text | `errorMessage~timeout` (case-insensitive, literal text) |
| Webhook-triggered runs only | `trigger==webhook` |
| Exclude manual test runs | `type==auto` |
| Time window | `timestamp>=…` together with `timestamp<…` |
| Slow runs (per scenario only) | `duration>60000` |

#### Example response item

```json
{
  "id": "62672b87ce5a449dae743947962da8b7",
  "kind": "scenario",
  "kindId": "123",
  "teamId": 88,
  "status": 3,
  "type": "auto",
  "trigger": "webhook",
  "timestamp": "2026-10-29T10:12:01.000Z",
  "duration": 2331,
  "operations": 4,
  "errorCode": "TIMEOUT",
  "errorMessage": "Connection timeout",
  "deactivated": false,
  "processing": false,
  "modules": [{ "package": "workfront", "module": "updateRecord", "operations": 1 }]
}
```

#### Paging

- The response includes `_page.next`. Pass it back as `start` without changing it, and keep the same `orderby`.
- When `next` is missing, you have reached the last page.

---

### Step 3: Read the execution summary

```bash
curl -G "$BASE/logs/62672b87ce5a449dae743947962da8b7" "${H[@]}" \
  --data-urlencode 'scenarioId=123'
```

The summary returns the full run record, including:

- `config`: the scenario settings at run time, such as `timeout`, `sequential`, `dlq` and `maxFileSize`.
- The per-module operation counts.
- `deactivationReason`, when the run turned the scenario off.

If `processing` is `true`, the run is still being written. Check it again shortly.

---

### Step 4: Find the failing module and the error

Ask only for error and fatal events:

```bash
curl -G "$BASE/logs/62672b87ce5a449dae743947962da8b7/details" "${H[@]}" \
  --data-urlencode 'scenarioId=123' \
  --data-urlencode 'property=level>=4' \
  --data-urlencode 'limit=50'
```

Example item:

```json
{
  "id": 14,
  "type": 23,
  "level": 4,
  "timestamp": "2026-10-29T10:12:03.207Z",
  "time": 2246,
  "source": {
    "type": "module",
    "id": 7,
    "app": "workfront",
    "name": "updateRecord",
    "version": "3.2.1"
  },
  "details": [
    {
      "name": "DataError",
      "desc": "Field 'DE:Cost Center' is not valid for object type TASK",
      "suberrors": []
    }
  ]
}
```

How to read it:

| Field | Tells you |
|---|---|
| `source.id` | The module number in the scenario. It matches the number shown on the module in the scenario editor. |
| `source.app` / `source.name` | The app and module, for example `workfront` / `updateRecord`. |
| `details[].name` | The error class, for example `DataError`, `ConnectionError`, `RateLimitError` or `InvalidConfigurationError`. |
| `details[].desc` | The human-readable error message. |
| `details[].suberrors` | Nested errors that caused this one. |
| `type` | `23` = module error, `22` = module warning, `17` = error handler invoked. The full list is in [Reference](#7-reference-codes-and-values). |

Other useful filters:

- `property=type==17`: shows whether an error handler route ran.
- `property=type==22`: shows warnings only.
- `property=message~timeout`: searches event messages.

---

### Step 5: Inspect the data the module received and produced

When the error depends on the data, for example a missing field, a bad format or an unexpected value, look at the failing module's bundles. Use the module number from Step 4:

```bash
# What module 7 received
curl -G "$BASE/logs/62672b87ce5a449dae743947962da8b7/bundles" "${H[@]}" \
  --data-urlencode 'scenarioId=123' \
  --data-urlencode 'property=module==7' \
  --data-urlencode 'property=input==true'

# What the previous module (6) produced
curl -G "$BASE/logs/62672b87ce5a449dae743947962da8b7/bundles" "${H[@]}" \
  --data-urlencode 'scenarioId=123' \
  --data-urlencode 'property=module==6' \
  --data-urlencode 'property=input==false'
```

- Each item's `data` is an array of **JSON-encoded strings**. Parse each one to read the bundle.
- `cycle`, `operation` and `error` tell you which iteration the bundle belongs to, and whether it came from the error-handler run.
- If a bundle was too large to store, it's replaced by a JSON string containing an `error` message and a truncated preview.

> **Data sensitivity:** bundles contain your business data and may include personal information. Fetch them only when you need them during triage. Don't send them to your observability platform unless your data policy allows it.

---

### Step 6: Work with incomplete executions

If **Allow storing of incomplete executions** is on for a scenario, a failed run is kept so it can be retried.

#### List unresolved incomplete executions

```bash
curl -G "$BASE/dlqs" "${H[@]}" \
  --data-urlencode 'scenarioId=123' \
  --data-urlencode 'property=resolved==false' \
  --data-urlencode 'orderby=-created'
```

Each item includes:

- `reason`: why the run failed.
- `attempts`: how many retries have been made.
- `retry`: whether the item can still be retried.
- `executionId`: the original failed run. Use it with Steps 3–5.

#### Inspect an incomplete execution

```bash
curl "$BASE/dlqs/84a63c7308cf48abb63dbf935b1aa22f"           "${H[@]}"  # status, reason, attempts
curl "$BASE/dlqs/84a63c7308cf48abb63dbf935b1aa22f/blueprint" "${H[@]}"  # failing moduleId + blueprint snapshot
curl "$BASE/dlqs/84a63c7308cf48abb63dbf935b1aa22f/bundle"    "${H[@]}"  # data being processed, keyed by module ID
```

#### See the logs of retry attempts

```bash
curl -G "$BASE/logs" "${H[@]}" --data-urlencode 'dlqId=84a63c7308cf48abb63dbf935b1aa22f'
```

Across the organization: `GET /logs?property=kind==dlq&property=status==3`.

#### Fix it before retrying

You can correct the stored blueprint or change which module the run resumes from:

```bash
curl -X PATCH "$BASE/dlqs/84a63c7308cf48abb63dbf935b1aa22f" "${H[@]}" \
  -H 'Content-Type: application/json' \
  -d '{ "moduleId": 7 }'
```

Then retry the incomplete execution from the Fusion UI. To clear items you no longer need, call `DELETE /dlqs?scenarioId=123&id=a,b`.

---

### Step 7: Look for related causes

| Question | Call |
|---|---|
| Did someone change the scenario just before it started failing? | `GET /scenarios/123/versions?orderby=-createdAt&limit=5`, then compare with `GET /scenarios/123/versions/{version}` |
| Which connections, keys, data stores and hooks does it use? | `GET /scenarios/123/dependencies` |
| Is the connection broken or about to expire? | `GET /connections/{connectionId}`, then check `valid` and `expire` |
| Is the webhook queue backing up? | `GET /hooks/{hookId}/queue/stats`, then compare `queue` with `limit` and check `enabled` |
| Who turned the scenario off? (needs admin access) | `GET /activity-logs?property=entity==scenario&property=entityId==123&orderby=-timestamp` |

---

## 5. Forwarding failures into your observability platform

### 5.1 Polling loop

Run a small scheduled job every **1–2 minutes**:

1. Load the critical-scenario list from Step 1, cached for 10–15 minutes.
2. For each scenario, call `GET /logs` with `status==2,3` and `timestamp>={watermark - 2 min}`, sorted by `+timestamp`.
3. Skip runs you've already sent (dedupe on execution `id`) and runs that are still `processing`.
4. For each new failure, call `/details?property=level>=4` to get the failing module and error.
5. Send one normalized event to your platform.
6. Save the highest `timestamp` you've seen as the new watermark.

### 5.2 Suggested event schema

```json
{
  "source": "workfront-fusion",
  "severity": "error",
  "fusion.team_id": 88,
  "fusion.scenario.id": 123,
  "fusion.scenario.name": "[P1] SAP to Workfront sync",
  "fusion.execution.id": "62672b87ce5a449dae743947962da8b7",
  "fusion.execution.status": 3,
  "fusion.execution.trigger": "webhook",
  "fusion.execution.duration_ms": 2331,
  "fusion.execution.deactivated": false,
  "fusion.error.code": "TIMEOUT",
  "fusion.error.message": "Connection timeout",
  "fusion.error.module": "workfront:updateRecord#7",
  "fusion.error.details": [{ "name": "DataError", "desc": "Field 'DE:Cost Center' is not valid..." }],
  "timestamp": "2026-10-29T10:12:01.000Z"
}
```

Set severity this way:
- `deactivated: true` → **critical**
- `status 3` → **error**
- `status 2` → **warning**

### 5.3 Reference implementation (Python)

```python
import time
from datetime import timedelta
import requests

BASE = "https://fusion.adobe.io/api/v3"

def headers():
    return {"Authorization": f"Bearer {get_cached_token()}", "x-api-key": CLIENT_ID,
            "x-organization-id": ORG_ID, "x-gw-region": REGION}

def get(path, params):
    for attempt in range(5):
        r = requests.get(f"{BASE}{path}", headers=headers(), params=params, timeout=60)
        if r.status_code in (429, 502, 503, 504):
            time.sleep(2 ** attempt)
            continue
        r.raise_for_status()
        return r.json()
    r.raise_for_status()

def paged(path, params):
    while True:
        page = get(path, params)
        yield from page["items"]
        nxt = page["_page"].get("next")
        if not nxt:
            return
        params = {**params, "start": nxt}

def to_event(scenario, ex, errors):
    first = errors[0] if errors else {}
    src = first.get("source", {})
    return {
        "source": "workfront-fusion",
        "severity": "critical" if ex.get("deactivated") else ("error" if ex["status"] == 3 else "warning"),
        "fusion.team_id": ex["teamId"],
        "fusion.scenario.id": scenario["id"],
        "fusion.scenario.name": scenario["name"],
        "fusion.execution.id": ex["id"],
        "fusion.execution.status": ex["status"],
        "fusion.execution.trigger": ex.get("trigger"),
        "fusion.execution.duration_ms": ex.get("duration"),
        "fusion.execution.deactivated": ex.get("deactivated", False),
        "fusion.error.code": ex.get("errorCode"),
        "fusion.error.message": ex.get("errorMessage"),
        "fusion.error.module": f"{src.get('app')}:{src.get('name')}#{src.get('id')}" if src else None,
        "fusion.error.details": first.get("details", []),
        "timestamp": ex["timestamp"],
    }

def poll(critical_scenarios, state):
    since = (state.watermark - timedelta(minutes=2)).isoformat().replace("+00:00", "Z")
    for scenario in critical_scenarios:
        sid = scenario["id"]
        for ex in paged("/logs", {"scenarioId": sid, "orderby": "+timestamp", "limit": 200,
                                  "property": ["status==2,3", f"timestamp>={since}"]}):
            if ex["id"] in state.seen or ex.get("processing"):
                continue
            errors = get(f"/logs/{ex['id']}/details",
                         {"scenarioId": sid, "property": ["level>=4"], "limit": 50})["items"]
            forward(to_event(scenario, ex, errors))  # Datadog / Splunk HEC / Elastic / OTLP
            state.mark_seen(ex["id"], ex["timestamp"])
```

### 5.4 Suggested alerts

| Alert | Condition | Action |
|---|---|---|
| Critical scenario failed | Any `error` event for a P1 scenario in 5 minutes | Page |
| Scenario turned off | Any `critical` event (`deactivated: true`), or `isActive` became false | Page |
| Incomplete executions piling up | Unresolved count above 0 for 15 minutes | Ticket |
| Webhook backlog | `queue / limit > 0.8`, or `enabled == false` | Page |
| Scenario went quiet | No run within 2× its expected interval (`GET /logs?scenarioId=…&orderby=-timestamp&limit=1`) | Page |
| Poller is down | No heartbeat from the poller for 10 minutes | Page |

Attach a link to [Section 4](#4-troubleshooting-workflow) to each alert as the triage runbook.

---

## 6. Quick recipes

| I want to… | Request |
|---|---|
| See today's failures for one scenario | `GET /logs?scenarioId=123&property=status==3&property=timestamp>=2026-10-29T00:00:00.000Z&orderby=-timestamp` |
| See all failures across my teams in the last hour | `GET /logs?property=status==3&property=teamId==88,89&property=timestamp>={now-1h}&orderby=-timestamp` |
| Find runs that turned a scenario off | `GET /logs?property=deactivated==true&orderby=-timestamp` |
| Find all timeouts | `GET /logs?property=errorCode==TIMEOUT&orderby=-timestamp` |
| Search error messages | `GET /logs?property=errorMessage~invalid token&orderby=-timestamp` |
| See only the errors inside one run | `GET /logs/{executionId}/details?scenarioId=123&property=level>=4` |
| See what module 7 received | `GET /logs/{executionId}/bundles?scenarioId=123&property=module==7&property=input==true` |
| List unresolved incomplete executions | `GET /dlqs?scenarioId=123&property=resolved==false&orderby=-created` |
| Check the last run of a scenario | `GET /logs?scenarioId=123&orderby=-timestamp&limit=1` |
| Find the slowest runs | `GET /logs?scenarioId=123&orderby=-duration&limit=10` |

Remember to URL-encode `property` values (for example `>=`, spaces and `~`) when you build URLs by hand.

---

## 7. Reference: codes and values

### Execution `status`

| Value | Meaning |
|---|---|
| `0` | Running |
| `1` | Success |
| `2` | Warning |
| `3` | Error |

### Execution `trigger`

`webhook`, `scheduled`, `chat`, `a2a`, `mcp`

### Execution `type`

`auto` (scheduled or automatic run), `manual` (run once from the editor)

### Event `level` (details)

| Value | Meaning |
|---|---|
| `1` | No status |
| `2` | Success |
| `3` | Warning |
| `4` | Error |
| `5` | Fatal |

### Event `type` (details)

| Value | Event | Value | Event |
|---|---|---|---|
| 1 | Initialize | 14 | Bundle filtered out |
| 2 | Finalize | 15 | Aggregation failed |
| 3 | Cycle start | 16 | Operation directive |
| 4 | Cycle end | 17 | Error handler invoked |
| 5 | Operation start | 18 | Bundle passed the filter |
| 6 | Operation end | 20 | Message |
| 7 | Commit start | 21 | Module message |
| 8 | Commit end | **22** | **Module warning** |
| 9 | Rollback start | **23** | **Module error** |
| 10 | Rollback end | 24 | Scenario started |
| 11 | Routing start | 25 | Scenario completed |
| 12 | Module initialize | 26 | Scenario metadata |
| 13 | Module finalize | | |

---

## 8. Best practices and limitations

### Best practices

- **Reuse tokens.** A token lasts 24 hours, so don't request a new one per call.
- **Handle rate limits.** On `429 Too Many Requests`, wait and retry with exponential backoff.
- **Narrow your queries.** If you get `504 Gateway Timeout`, use a smaller time window, add filters, or query per scenario.
- **Use the cursor as given.** Always pass `_page.next` back as `start` without changing it, with the same `orderby`.
- **Overlap your polling window** by about 2 minutes and dedupe on execution `id`, so late-written runs aren't missed.
- **Protect sensitive data.** Error messages and especially bundles can contain business data. Decide what you send to your observability platform.
- **Use least privilege.** Give the technical account access only to the teams that own critical scenarios.
- **Include the request ID** (`report.request-id` from the error response) and the execution ID whenever you contact Adobe Support.

### Limitations

- **Polling only.** Execution events aren't pushed to you, so alert delay equals your polling interval.
- **Organization-wide `/logs` has limits.** Without `scenarioId`, you can sort only by `timestamp`, use only a subset of filters, and list only one `kind` at a time.
- **Retry happens in the UI.** You can inspect, patch and delete incomplete executions through the API, but you retry them from the Fusion UI.
- **Page size is limited.** `limit` must be between 1 and 200.

---

## 9. Coming soon: Fusion as the polling platform

> **Coming soon.** The **Adobe Fusion connector**, available inside Workfront Fusion, will support **watching for relevant records**. A watch trigger will start a scenario whenever new matching records appear, such as failed executions or new incomplete executions.

With this trigger, **Fusion itself can be the polling platform** described in this document. You won't need to host, schedule or maintain your own poller (Section 5.1). A typical monitoring scenario would work like this:

1. **Watch records:** a watch trigger on execution logs, filtered to your critical scenarios and to `status==3`. The connector keeps track of what it has already returned, so you don't need to manage a watermark or dedupe.
2. **Read records:** fetch the error details (`level>=4`) for each failed run to get the failing module and error message.
3. **HTTP module:** send the normalized event (Section 5.2) to your observability platform, for example Datadog, Splunk HEC, Elastic or an OTLP endpoint.

Recommendations for when this becomes available:

- **Use an IMS Server-to-server connection,** so the monitoring scenario runs as the technical account and doesn't depend on one person's account.
- **Put the monitoring scenario in its own team or folder,** and exclude it from the scenarios it watches.
- **Keep an external heartbeat check** in your observability platform. The monitor runs on the same platform it watches, so you should also be alerted if the monitor itself stops sending events.
- **Plan for operations usage.** The monitoring scenario's runs consume operations like any other scenario.

Until the watch trigger is released, use the API-based poller in [Section 5](#5-forwarding-failures-into-your-observability-platform).
