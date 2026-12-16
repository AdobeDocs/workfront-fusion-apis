---
title: Workfront Fusion API changelog
description: Added, modified, and removed endpoints in the Workfront Fusion public API.
---

# Changelog

## December 10, 2026

### Added

- `POST` **Create a data structure**
- `PATCH` **Update a data structure**
- `PATCH` **Update a hook**
- `GET` **List keys that depend on a resource**
- `POST` **Create a data store**
- `POST` **Create data store record**
- `GET` **Get data store record**
- `PATCH` **Update data store record**
- `PATCH` **Update a data store**
- `POST` **Clone a data store**
- `POST` **Create a hook**

### Modified

- `GET` **Get activity logs**
  - Added response field: `items[].actorType`
  - Changed response field type: `items[].action`
  - `items[].actorType` is now required in response body
  - `items[].teamName` is no longer required in response body
  - `items[].userId` is no longer required in response body
  - `items[].userName` is no longer required in response body
- `GET` **List data structures**
  - Added response field: `items[].createdAt`
  - Added response field: `items[].creator`
  - Added response field: `items[].updatedAt`
  - `items[].createdAt` is now required in response body
  - `items[].creator` is now required in response body
  - `items[].updatedAt` is now required in response body
- `GET` **Get a data structure by ID**
  - Added response field: `createdAt`
  - Added response field: `creator`
  - Added response field: `updatedAt`
  - `createdAt` is now required in response body
  - `creator` is now required in response body
  - `updatedAt` is now required in response body
- `POST` **Clone a data structure**
  - Added response field: `createdAt`
  - Added response field: `creator`
  - Added response field: `updatedAt`
  - `createdAt` is now required in response body
  - `creator` is now required in response body
  - `updatedAt` is now required in response body
- `GET` **List hooks**
  - Added response field: `items[].createdAt`
  - Added response field: `items[].creator`
  - Added response field: `items[].updatedAt`
  - `items[].createdAt` is now required in response body
  - `items[].creator` is now required in response body
  - `items[].updatedAt` is now required in response body
- `GET` **Get a hook by ID**
  - Added response field: `createdAt`
  - Added response field: `creator`
  - Added response field: `updatedAt`
  - `createdAt` is now required in response body
  - `creator` is now required in response body
  - `updatedAt` is now required in response body
- `POST` **Clone a hook**
  - Request body is no longer required
  - Updated response schema: `201`
- `GET` **List keys**
  - Added response field: `items[].dataStructureId`
  - Changed response field type: `items[].typeName`
  - `items[].dataStructureId` is now required in response body
- `GET` **Get a key by ID**
  - Added response field: `dataStructureId`
  - Changed response field type: `typeName`
  - `dataStructureId` is now required in response body
- `GET` **List Executions**
  - Removed response field: `items[].trigger`
  - `items[].trigger` is no longer required in response body
- `GET` **Get Execution**
  - Removed response field: `trigger`
  - `trigger` is no longer required in response body
- `GET` **List scenarios**
  - Added response field: `items[].createdAt`
- `GET` **Get scenario by ID**
  - Added response field: `createdAt`
- `GET` **List users**
  - Changed response field type: `items[].lastLogin`
- `GET` **Get user by ID**
  - Changed response field type: `lastLogin`
- `GET` **List data stores**
  - Added response field: `items[].createdAt`
  - Added response field: `items[].creator`
  - Added response field: `items[].updatedAt`
  - `items[].createdAt` is now required in response body
  - `items[].creator` is now required in response body
  - `items[].updatedAt` is now required in response body
- `GET` **List data store records**
  - Added parameter: `orderby`
  - Added parameter: `property`
  - Changed parameter schema: `start`
  - Added response: `400`
- `DELETE` **Delete data store**
  - Removed parameter: `authorization`
- `GET` **Get a data store by ID**
  - Added response field: `createdAt`
  - Added response field: `creator`
  - Added response field: `updatedAt`
  - `createdAt` is now required in response body
  - `creator` is now required in response body
  - `updatedAt` is now required in response body
- `GET` **List DLQs**
  - `scenarioId` parameter is no longer required
  - Added response: `503`
  - Added response: `504`

<HorizontalLine />

## December 7, 2026

### Modified

- `GET` **List Executions**
  - Added response: `504`
  - Added response field: `items[].deactivated`
  - Added response field: `items[].deactivationReason`
  - Added response field: `items[].errorCode`
  - Added response field: `items[].errorMessage`
  - Added response field: `items[].modules[].module`
  - Added response field: `items[].modules[].operations`
  - Added response field: `items[].modules[].package`
  - `items[].modules[].module` is now required in response body
  - `items[].modules[].operations` is now required in response body
  - `items[].modules[].package` is now required in response body
  - Changed response field type: `items[].modules[]`
- `GET` **Get Execution**
  - Added response field: `deactivated`
  - Added response field: `deactivationReason`
  - Added response field: `errorCode`
  - Added response field: `errorMessage`
  - Added response field: `modules[].module`
  - Added response field: `modules[].operations`
  - Added response field: `modules[].package`
  - `modules[].module` is now required in response body
  - `modules[].operations` is now required in response body
  - `modules[].package` is now required in response body
  - Changed response field type: `modules[]`

<HorizontalLine />

## October 28, 2026

### Modified

- `GET` **Get Execution Details**
  - Changed response field type: `items[].level`
  - Changed response field type: `items[].message`
  - Changed response field type: `items[].source`
  - Changed response field type: `items[].timestamp`

### Removed

- `GET` **Get my UI preferences**
- `PATCH` **Merge my UI preferences**
- `DELETE` **Delete one of my UI preferences**

<HorizontalLine />

## October 21, 2026

### Added

- `POST` **Clone a connection**
- `DELETE` **Delete DLQs for a scenario**
- `PATCH` **Update DLQ blueprint or module**
- `GET` **Get DLQ blueprint**
- `GET` **Get DLQ data bundle**

### Modified

- `GET` **Get a connector asset**
  - Added response: `403`
- `GET` **Get a key type asset**
  - Added response: `403`

### Removed

- `DELETE` **Delete data store record**

<HorizontalLine />

## October 20, 2026

### Added

- `POST` **Clone a data structure**

<HorizontalLine />

## October 9, 2026

### Modified

- `GET` **List DLQs for a scenario**
  - Removed response: `404`
  - Removed response field: `items[].index`
  - Removed response field: `items[].storage`
- `GET` **Get DLQ by ID**
  - Removed response field: `index`
  - Removed response field: `storage`

<HorizontalLine />

## October 8, 2026

### Added

- `POST` **Clone a hook**
- `GET` **Get hook dependencies**
- `GET` **Get the current organization**
- `GET` **Get a connector asset**
- `GET` **List/search DLQs for a scenario**
- `GET` **Get a single DLQ by id**
- `GET` **Get a hook asset**
- `GET` **Get a key type asset**

### Modified

- `GET` **List the caller’s organizations**
  - Added parameter: `x-organization-id`
  - Removed response field: `items[].applicationName`
  - Removed response field: `items[].serviceName`
  - Removed response field: `items[].zone`
  - Changed response field type: `items[].license`
  - `items[].applicationName` is no longer required in response body
  - `items[].serviceName` is no longer required in response body
  - `items[].zone` is no longer required in response body
- `GET` **List teams in an organization**
  - Removed response field: `items[].activeApps`
  - Removed response field: `items[].activeScenarios`
  - Removed response field: `items[].created`
  - Removed response field: `items[].scenarioDrafts`
  - `items[].scenarioDrafts` is no longer required in response body
- `DELETE` **Delete a single team**
  - Added parameter: `x-organization-id`
  - Removed parameter: `x-gw-ims-org-id`
  - Removed response: `202`
- `GET` **Get a single team by id**
  - Added parameter: `x-organization-id`
  - Removed response field: `activeApps`
  - Removed response field: `activeScenarios`
  - Removed response field: `created`
  - Removed response field: `scenarioDrafts`
  - `scenarioDrafts` is no longer required in response body
- `GET` **List users in an organization**
  - Removed response field: `items[].created`
  - `items[].created` is no longer required in response body
- `GET` **Get the authorised user**
  - Added parameter: `x-organization-id`
  - Added response: `400`
  - Removed response field: `created`
  - Removed response field: `forceSetPassword`
  - Removed response field: `hasPassword`
  - Removed response field: `ssoOrganizations`
  - `created` is no longer required in response body
  - `forceSetPassword` is no longer required in response body
  - `hasPassword` is no longer required in response body
  - `ssoOrganizations` is no longer required in response body
- `GET` **Get a single user in an organization**
  - Removed response field: `created`
  - `created` is no longer required in response body
- `GET` **List organizations**
  - Removed response field: `items[].teams[].externalId`
- `GET` **Get the current organization**
  - Removed response field: `teams[].externalId`
- `GET` **List teams in an organization**
  - Removed response field: `items[].deleted`
  - Removed response field: `items[].externalId`
  - `items[].deleted` is no longer required in response body
  - `items[].externalId` is no longer required in response body
- `GET` **Get a team by ID**
  - Removed response field: `deleted`
  - Removed response field: `externalId`
  - `deleted` is no longer required in response body
  - `externalId` is no longer required in response body
- `GET` **List users**
  - Removed response field: `items[].type`
  - `items[].type` is no longer required in response body
- `GET` **Get the authorised user**
  - Removed parameter: `includeHeadlessOrgs`
- `GET` **Get user by ID**
  - Removed response field: `type`
  - `type` is no longer required in response body

### Removed

- `GET` **Get a single organization by id**
- `DELETE` **Delete multiple teams**

<HorizontalLine />

## October 1, 2026

### Added

- `DELETE` **Delete a connection**
- `GET` **List data stores that depend on a resource**
- `DELETE` **Delete multiple data store records**
- `DELETE` **Delete a data store record by key**
- `DELETE` **Delete a data store by ID**
- `DELETE` **Delete data structure by ID**
- `GET` **List hooks that depend on a resource**
- `DELETE` **Delete a hook by ID (V3)**
- `DELETE` **Delete a key**
- `GET` **List the caller’s organizations**
- `GET` **Get a single organization by id**
- `GET` **List scenarios that depend on a resource**
- `DELETE` **Delete scenario**
- `DELETE` **Delete multiple teams**
- `GET` **List teams in an organization**
- `DELETE` **Delete a single team**
- `GET` **Get a single team by id**
- `GET` **List users in an organization**
- `GET` **Get the authorised user**
- `GET` **Get a single user in an organization**

### Modified

- `DELETE` **Delete a hook queue**
  - Added parameter: `except`
  - Removed parameter: `excludeId`
  - Added response: `423`
  - Changed response field type: `failed[].reason`
- `GET` **List scenarios**
  - Added parameter: `fields`
- `GET` **Get scenario by ID**
  - Added parameter: `fields`
- `POST` **Clone scenario**
  - Changed request field type: `replacements[].kind`
- `GET` **Get scenario dependencies**
  - Changed response field type: `items[].kind`
- `GET` **Get user regions, organizations**
  - Added response: `400`

<HorizontalLine />

## September 25, 2026

### Added

- `GET` **List data store records**
- `GET` **List data structures**
- `GET` **Get a data structure by ID**
- `DELETE` **Delete a hook queue**
- `GET` **List hook queue**
- `GET` **Get hook queue statistics**
- `GET` **Get a hook queue item by ID**
- `GET` **List keys**
- `GET` **Get a key by ID**
- `GET` **List scenario versions**
- `GET` **Get scenario version blueprint**
- `GET` **Get user regions, organizations**

### Modified

- `GET` **Get activity logs**
  - Changed response field type: `items[].action`
  - Changed response field type: `report`
- `GET` **Export activity logs**
  - Changed response field type: `report`
- `GET` **List connections**
  - Removed response: `404`
  - Changed response field type: `report`
- `GET` **Get connection by ID**
  - Changed response field type: `report`
- `GET` **List scenarios for a connection**
  - `_links` is now required in response body
  - `_page` is now required in response body
  - Changed response field type: `report`
- `GET` **List data stores**
  - Removed parameter: `x-organization-id`
  - Removed parameter: `teamId`
  - Added response field: `items[].dataStructureId`
  - Added response field: `items[].spec`
  - Added response field: `items[].strict`
  - Removed response field: `items[].datastructureId`
  - `items[].spec` is now required in response body
  - `items[].strict` is now required in response body
  - Changed response field type: `report`
- `GET` **Get a data store by ID**
  - Removed parameter: `x-organization-id`
  - Added response field: `dataStructureId`
  - Added response field: `spec`
  - Added response field: `strict`
  - Removed response field: `datastructureId`
  - `spec` is now required in response body
  - `strict` is now required in response body
  - Changed response field type: `report`
- `GET` **Get folders**
  - Removed parameter: `teamId`
  - Added response field: `items[].teamId`
  - `items[].teamId` is now required in response body
  - Changed response field type: `report`
- `POST` **Create a folder**
  - Changed response field type: `report`
- `DELETE` **Delete folder**
  - Changed response field type: `report`
- `PATCH` **Update folder**
  - Added response field: `teamId`
  - `teamId` is now required in response body
  - Changed response field type: `report`
- `GET` **List hooks**
  - Removed parameter: `teamId`
  - Added response field: `items[].data`
  - `items[].data` is now required in response body
  - Changed response field type: `report`
- `GET` **Get a hook by ID**
  - Changed response field type: `report`
- `GET` **List Executions**
  - Added response field: `items[].trigger`
  - `items[].trigger` is now required in response body
  - Changed response field type: `report`
- `GET` **Get Execution**
  - Added response field: `trigger`
  - `trigger` is now required in response body
  - Changed response field type: `report`
- `GET` **Get operations count**
  - Removed parameter: `x-organization-id`
  - Removed parameter: `organizationId`
  - Changed response field type: `report`
- `GET` **Get operations summary**
  - Removed parameter: `x-organization-id`
  - Removed parameter: `organizationId`
  - Changed response field type: `report`
- `GET` **List scenarios**
  - Added response field: `items[].deleted`
  - Added response field: `items[].deletedBy`
  - Changed response field type: `report`
- `POST` **Export scenario blueprints**
  - Changed response field type: `report`
- `GET` **Get scenario by ID**
  - Added response field: `deleted`
  - Added response field: `deletedBy`
  - Changed response field type: `report`
- `POST` **Clone scenario**
  - Added request field: `continueFromLastProcessed`
  - `teamId` is no longer required in request body
  - Changed response field type: `report`
- `GET` **Get scenario dependencies**
  - Changed response field type: `report`

<HorizontalLine />

## April 14, 2026

### Modified

- `GET` **Get activity logs**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `GET` **Export activity logs**
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `406`
  - Updated response schema: `500`
- `GET` **Get operations count**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `GET` **Get operations summary**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `GET` **List scenarios**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `GET` **Get scenario by id**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `POST` **Clone scenario**
  - Updated response schema: `400`
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`
- `GET` **Get scenario dependencies**
  - Updated response schema: `401`
  - Updated response schema: `403`
  - Updated response schema: `500`

<HorizontalLine />

## October 29, 2026

### Modified

- `GET` **List Executions**
    - `scenarioId` and `dlqId` can be omitted for organization-wide search
    - Added response field: `items[].errorCode`
    - Added response field: `items[].errorMessage`
    - Added response field: `items[].deactivated`
    - Added response field: `items[].deactivationReason`
    - Changed response field type: `items[].modules[]` (now an object with `package`, `module`, `operations`)
- `GET` **Get Execution**
    - Added response field: `errorCode`
    - Added response field: `errorMessage`
    - Added response field: `deactivated`
    - Added response field: `deactivationReason`
    - Changed response field type: `modules[]` (now an object with `package`, `module`, `operations`)

## October 23, 2026

### Added

- `POST` **Validate a blueprint**
- `POST` **Clone a connection**
- `GET` **Get a connector asset**
- `GET` **Get a key type asset**
- `GET` **Get a hook asset**
- `GET` **Get Execution Details**
- `GET` **Get Execution Bundles**
- `DELETE` **Delete DLQs for a scenario**
- `PATCH` **Update DLQ blueprint or module**
- `GET` **Get DLQ blueprint**
- `GET` **Get DLQ data bundle**

## October 12, 2026

### Added

- `GET` **List scenarios that depend on a resource**
- `DELETE` **Delete scenario**
- `DELETE` **Delete connection**
- `DELETE` **Delete key**
- `GET` **List hooks that depend on a resource**
- `POST` **Clone a hook**
- `DELETE` **Delete hook**
- `GET` **Get hook dependencies**
- `GET` **List data stores that depend on a resource**
- `DELETE` **Delete data store**
- `DELETE` **Delete data store records**
- `DELETE` **Delete data structure**
- `POST` **Clone a data structure**
- `GET` **Get the authorised user**
- `GET` **Get user by ID**
- `GET` **List users**
- `GET` **List teams in an organization**
- `GET` **Get a team by ID**
- `DELETE` **Delete team**
- `GET` **List organizations**
- `GET` **Get the current organization**
- `GET` **List DLQs for a scenario**
- `GET` **Get DLQ by ID**

### Modified

- `GET` **Get scenario by ID**
    - Added parameter: `fields`
- `GET` **List scenarios**
    - Added parameter: `fields`
- `GET` **Get scenario dependencies**
    - Changed response field type: `items[].kind` (added allowed value: `scenario`)


## September 2, 2026

### Added

- `GET` **List data store records**
- `GET` **List data structures**
- `GET` **Get a data structure by ID**
- `GET` **List hook queue**
- `DELETE` **Delete a hook queue**
- `GET` **Get hook queue statistics**
- `GET` **Get a hook queue item by ID**
- `GET` **List keys**
- `GET` **Get a key by ID**
- `GET` **List scenario versions**
- `GET` **Get scenario version blueprint**
- `GET` **Get user regions, organizations**

### Modified

- **All endpoints** — Error response field renamed: `report.x-gw-ims-org-id` → `report.x-organization-id`
- `GET` **Get scenario by ID**
    - Added response field: `deleted`
    - Added response field: `deletedBy`
- `GET` **List scenarios**
    - Added response field: `deleted`
    - Added response field: `deletedBy`
- `POST` **Clone scenario**
    - Added request body field: `continueFromLastProcessed`
    - `teamId` is no longer required in request body
- `GET` **Get folders**
    - Removed parameter: `teamId`
    - Added response field: `teamId`
- `PATCH` **Update folder**
    - Added response field: `teamId`
- `GET` **List hooks**
    - Removed parameter: `teamId`
    - Added response field: `data`
- `GET` **List data stores** and **Get a data store by ID**
    - Added response field: `spec`
    - Added response field: `strict`
    - Added response field: `dataStructureId`
    - Removed response field: `datastructureId`


## June 17, 2026

### Added

- `GET` **List connections**
- `GET` **Get connection by ID**
- `GET` **List scenarios for a connection**
- `GET` **List data stores by team**
- `GET` **Get a single data store by ID**
- `GET` **Get folders**
- `POST` **Create a folder**
- `DELETE` **Delete folder**
- `PATCH` **Update folder**
- `GET` **List and search hooks**
- `GET` **Get a hook by ID**
- `GET` **List Executions**
- `GET` **Get Execution**
- `GET` **List scenarios**
- `POST` **Export scenario blueprints**
- `GET` **Get scenario by ID**
- `POST` **Clone scenario**
- `GET` **Get scenario dependencies**

### Modified

- `GET` **Get operations count**
    - Removed parameter: `groupBy`
    - Removed parameter: `orderBy`
    - Added parameter: `groupby`
    - Added parameter: `orderby`
    - Added parameter: `x-organization-id`
    - `organizationId` parameter is no longer required
- `GET` **Get operations summary**
    - Removed parameter: `orderBy`
    - Added parameter: `orderby`
    - Added parameter: `x-organization-id`
    - `organizationId` parameter is no longer required
- `GET` **Get activity logs**
    - Removed path parameter: `orgId`
    - Added parameter: `x-organization-id`
- `GET` **Export activity logs**
    - Removed path parameter: `orgId`
    - Added parameter: `x-organization-id`


## February 1, 2026

### Added

- `GET` **Get activity logs**
- `GET` **Export activity logs**
- `GET` **Get operations count**
- `GET` **Get operations summary**