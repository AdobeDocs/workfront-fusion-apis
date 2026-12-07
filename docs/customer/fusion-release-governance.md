# Partner Meeting: Fusion Release Governance with v3 APIs

**Topic:** Governing and tracking Fusion deployments with Workfront Planning, Fusion v3 APIs, Fusion MCP and GitHub
**Date:** _TBD_
**Attendees:** _Partner_, _Fusion Automation & Integration team_

---

## 1. Partner context

> Two of my clients need ways to improve governance and track their Fusion deployments. I'm developing a design concept that will involve Workfront Planning, Fusion, Fusion MCP, and GitHub.
>
> The Fusion team requests and tracks releases in Planning, builds and tests in DEV/STAGE, then approves for PROD. Fusion saves the approved blueprint and Fusion MCP-generated documentation to GitHub and links it back to Planning. The team manually deploys to PROD, validates it and marks the release complete.

### Goals

- A single **system of record** for release requests and status (Planning)
- **Versioned, auditable** blueprints and docs (GitHub)
- **Repeatable promotion** from DEV → STAGE → PROD
- **Post-deploy validation** and an audit trail of who changed what

---

## 2. What the public v3 API supports today

Base URL: `https://fusion.adobe.io`

| Need | Endpoint | Notes |
|---|---|---|
| Discover region/org | `GET /api/v3/users/me/regions` | First call. Needs only the token. Returns `{ region, organizationId }` per org |
| Find scenarios | `GET /api/v3/scenarios` | Filter with `property=teamId==…`, `name~…`, `folderId==…`, `isActive==true` |
| Scenario metadata | `GET /api/v3/scenarios/{scenarioId}` | |
| Version history | `GET /api/v3/scenarios/{scenarioId}/versions` | Filter by `version`, `createdAt`, `comment` |
| Blueprint for a specific version | `GET /api/v3/scenarios/{scenarioId}/versions/{version}` | Use this to pin the **approved** version |
| Export blueprint(s) | `POST /api/v3/scenarios/export` | Body `{ "scenarioIds": [..] }`, up to 100 per request |
| Dependencies | `GET /api/v3/scenarios/{scenarioId}/dependencies` | Connections, keys, data stores, hooks, data structures |
| Promote within an org | `POST /api/v3/scenarios/{scenarioId}/clone` | Target `teamId`/`folderId` plus `replacements[]` (`kind`, `sourceId`, `targetId`) |
| Map connections | `GET /api/v3/connections`, `/keys`, `/data-stores`, `/data-structures`, `/hooks` | Look up target IDs for `replacements` |
| Folder structure | `GET/POST/PATCH/DELETE /api/v3/folders` | e.g. `Released`, `Pending approval` folders |
| Audit trail | `GET /api/v3/activity-logs` (and `/export`) | Filter by `entity`, `entityId`, `action`, `userId`, `teamId`, `timestamp` |
| Post-deploy validation | `GET /api/v3/logs?scenarioId=…` and `/logs/{executionId}` | `property=status==3` returns failed runs, `status==2` returns runs with warnings |
| Usage | `GET /api/v3/operations`, `/operations/summary` | Optional: operations used per release |

**Required headers on every call (except `/users/me/regions`):**

```http
Authorization: Bearer <IMS access token>
x-api-key: <Client ID>
x-organization-id: <Fusion org ID>
x-gw-region: <region, e.g. or2>
```

### Current gaps (be upfront)

- **No public endpoint to create, import or update a scenario from a blueprint**, or to activate or deactivate one. Deploying to PROD in a **different org** is a manual import in the Fusion UI. This matches the partner's "manual deploy" step.
- **Promotion is possible through the API if DEV, STAGE and PROD are separate _teams_ in the _same_ org**, using `clone` with `replacements`. Across teams, connections can't be reused, so every connection needs a replacement.
- There's no API to diff blueprints. Diff the exported JSON in GitHub, where the PR review becomes the approval artifact.

---

## 3. Recommended setup

### 3.1 Environment topology (decide first)

| Option | Layout | Promotion |
|---|---|---|
| **A. Teams in one org (recommended if possible)** | `DEV`, `STAGE`, `PROD` teams in one Fusion org | API-driven `clone` with `replacements` |
| **B. Separate orgs** | One Fusion org per environment | Export with the API, then import manually in the UI |

### 3.2 Credentials and access

1. Adobe Developer Console: create an **OAuth Server-to-Server** credential (Client ID and Secret).
2. Add the **technical account** to Fusion:
   - Read access on DEV and STAGE teams (export, versions, dependencies, logs)
   - Write access on PROD team only if using Option A clone
3. Store the secrets in a Fusion keychain (if Fusion orchestrates) or a GitHub Actions secret (if GitHub orchestrates).
4. Cache the IMS token, which lasts 24h. Don't request a new token per call.

### 3.3 Workfront Planning model

Record type **Fusion Release** with fields:

| Field | Type | Purpose |
|---|---|---|
| Scenario ID (DEV) | Number | Source scenario |
| Approved version | Number | Pinned `version` from `/versions` |
| Target environment | Single select | STAGE / PROD |
| Status | Single select | Requested → In Dev → In Stage → Pending Approval → Approved → Deployed → Validated → Complete |
| Dependencies | Long text | Snapshot from `/dependencies` |
| GitHub PR / commit URL | URL | Link back to the artifact |
| PROD scenario ID | Number | Set after deploy |
| Validation result | Single select / text | From `/logs` |
| Approver / approved at | User / date | Governance |

### 3.4 GitHub repo layout

```text
fusion-releases/
  scenarios/
    <scenario-slug>/
      blueprint.json          # exported, approved version
      dependencies.json       # from /dependencies
      README.md               # Fusion MCP-generated documentation
      release.json            # planning record id, version, approver, timestamps
```

Use a branch per release, open a PR, and require reviewers. The merge is the approval of record.

---

## 4. Suggested API call order

```mermaid
sequenceDiagram
  autonumber
  participant P as Workfront Planning
  participant O as Orchestrator (Fusion scenario or GitHub Action)
  participant F as Fusion v3 API
  participant M as Fusion MCP
  participant G as GitHub

  P->>O: Release record moved to "Pending Approval"
  O->>F: GET /users/me/regions
  O->>F: GET /scenarios/{id}
  O->>F: GET /scenarios/{id}/versions?orderby=-version&limit=1
  O->>F: GET /scenarios/{id}/versions/{version}
  O->>F: GET /scenarios/{id}/dependencies
  O->>M: Generate scenario documentation
  O->>G: Create branch + commit blueprint, deps, README + open PR
  O->>P: Update record (version, PR URL, deps)
  G-->>O: PR approved & merged
  O->>P: Status = Approved
  alt Option A: same org
    O->>F: GET /connections, /keys, /data-stores (PROD team)
    O->>F: POST /scenarios/{id}/clone (teamId=PROD, replacements)
    O->>P: PROD scenario ID, Status = Deployed
  else Option B: separate org
    Note over P,G: Team imports blueprint.json manually in the PROD org UI
    P->>P: Team enters PROD scenario ID, Status = Deployed
  end
  O->>F: GET /logs?scenarioId={prodId}&property=status==3
  O->>F: GET /activity-logs?property=entityId=={prodId}
  O->>P: Validation result, Status = Validated / Complete
```

### Phase 1: Request and build (DEV/STAGE)

1. **Planning:** create the *Fusion Release* record with the DEV scenario ID.
2. `GET /api/v3/users/me/regions`: resolve `x-gw-region` and `x-organization-id`.
3. `GET /api/v3/scenarios?property=teamId==<DEV>&property=name~<name>`: confirm the scenario exists, or look up its ID.

### Phase 2: Package for approval

4. `GET /api/v3/scenarios/{id}/versions?orderby=-version&limit=1`: get the latest saved version. Ask builders to save with a **comment** referencing the Planning record so you can filter with `property=comment~REL-123`.
5. `GET /api/v3/scenarios/{id}/versions/{version}`: get the **exact** blueprint being approved, pinned by version rather than "latest".
   - Alternative for bulk releases: `POST /api/v3/scenarios/export` with up to 100 IDs.
6. `GET /api/v3/scenarios/{id}/dependencies`: list the connections, keys, data stores, hooks and data structures that PROD needs.
7. **Fusion MCP:** generate human-readable documentation from the blueprint.
8. **GitHub:** commit `blueprint.json`, `dependencies.json`, `README.md` and `release.json` on a release branch, then open a PR.
9. **Planning:** write the version, PR URL and dependency summary to the record, and set Status to *Pending Approval*.

### Phase 3: Approve

10. Reviewers approve the PR. The diff against the previous release is the change review.
11. When the PR merges, set Planning Status to *Approved* and record the approver and timestamp.

### Phase 4: Deploy to PROD

**Option A (same org, API-driven):**

12. `GET /api/v3/connections?property=teamId==<PROD>` (also `/keys`, `/data-stores`, `/data-structures`, `/hooks`): find the PROD equivalents for each dependency from step 6.
13. `POST /api/v3/scenarios/{id}/clone`

    ```json
    {
      "teamId": 300,
      "folderId": 42,
      "name": "Invoice Sync (REL-123 v7)",
      "replacements": [
        { "kind": "connection", "sourceId": 1001, "targetId": 2001 },
        { "kind": "datastore",  "sourceId": 55,   "targetId": 77 }
      ]
    }
    ```

    The response contains the new scenario `id`, and the `Location` header points to it.
14. Activate the scenario in the UI. There's no public activate endpoint yet.

**Option B (separate orgs, manual):**

12. The team imports `blueprint.json` from GitHub into the PROD org through the Fusion UI and maps connections using `dependencies.json`.
13. The team enters the PROD scenario ID on the Planning record.

### Phase 5: Validate and close

15. `GET /api/v3/scenarios/{prodId}`: confirm `isActive`, `isInvalid` and `isPaused`.
16. `GET /api/v3/logs?scenarioId={prodId}&property=status==3`: check for failed executions since deploy. Use `/logs/{executionId}` to drill into one.
17. `GET /api/v3/activity-logs?property=entityId=={prodId}&property=timestamp>=<deployTime>`: audit trail showing who deployed and changed what.
18. **Planning:** write the validation result, set Status to *Complete*, and optionally tag the commit in GitHub (`release/REL-123`).

### Ongoing governance (scheduled)

- **Drift detection:** a nightly job calls `GET /scenarios/{prodId}/versions?property=createdAt>=<lastRelease>`. Any new version in PROD that isn't in GitHub is unapproved drift, so flag it in Planning.
- **Inventory:** `GET /scenarios?property=teamId==<PROD>`, compared with Planning records, finds untracked PROD scenarios.
- **Health:** `GET /logs?property=status==3` per PROD scenario for weekly reports.

---

## 5. Where to run the orchestration

| Option | Pros | Cons |
|---|---|---|
| **Fusion scenario** (Adobe Fusion connector + Workfront Planning + GitHub modules) | Low-code; native Planning triggers; dogfoods Fusion | The governance scenario itself needs governance |
| **GitHub Actions** | Code-reviewed; easy to version; good PR/merge triggers | Needs a Planning API integration and secret management |
| **Hybrid** | Planning triggers handled in Fusion, packaging and approval in GitHub | Two places to maintain |

---

## 6. Discussion questions for the partner

1. Are DEV, STAGE and PROD **teams in one org** or **separate orgs**? This determines whether promotion can be automated.
2. Is the approval gate a **GitHub PR**, a **Planning approval**, or both?
3. How should builders link a Fusion version to a release? Is a version comment convention like `REL-123` acceptable?
4. What should Fusion MCP document: module list, data flow, connections, error handling?
5. How many scenarios per release? Single scenario or bundles (export supports up to 100)?
6. What does "validated" mean for them? Zero failed runs for N hours, or a smoke-test execution?
7. Do they need drift detection, or only release tracking?

## 7. Follow-ups / asks for the Fusion team

- [ ] Share the public v3 API docs and the Postman collection
- [ ] Confirm roadmap for public **scenario create/import**, **update** and **activate** endpoints, which are needed for fully automated PROD deploys across orgs
- [ ] Connect the partner with the Fusion MCP owners for documentation generation
- [ ] Connect the partner with the Workfront Planning API contacts
- [ ] Optional: build a reference "release packager" scenario together
