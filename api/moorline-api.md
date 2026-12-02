# Moorline Status API

**Moorline Backup Co.** · Version 1.2 · Updated 21 October 2026

Read-only REST API for a Moorline customer to read the status of its own devices, backup jobs and alerts with a personal access token.

The Status API lets a Moorline customer read the backup status of its own account: which devices and cloud accounts are protected, how their backup jobs went and which alerts are open. Use it to feed a monitoring tool, a status dashboard or a weekly report.

The API is read-only. It cannot create accounts, subscribe, change plans, add devices, start backups or restores, or read billing information. Those tasks are done in the Moorline app.

| Environment | Base URL |
| --- | --- |
| Production (US region) | `https://api.moorline.example/status/v1` |
| Production (EU region) | `https://eu.api.moorline.example/status/v1` |

> **Note:** Moorline does not offer a partner API, reseller ordering or partner billing at this time. See the section For partners.

## Contents

1. Getting started
2. Authentication
3. Devices
4. Backup jobs
5. Alerts
6. Versioning and changelog
7. For partners

## 1. Getting started

_Conventions, pagination, rate limits and errors._

### Conventions

- All requests are `GET` over HTTPS and return JSON, UTF-8. Dates are ISO 8601 in UTC.
- Identifiers are opaque strings prefixed by type: `dev_`, `job_`, `alt_`.
- Lists are paginated with `limit` (default 50, max 200) and `cursor`; the response holds `next_cursor`, `null` on the last page.
- Use the base URL of your account's data region, shown in the app under Settings → Account.

### Rate limits

Each token can make 120 requests per minute. Every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers. Exceeding the limit returns `429` with a `Retry-After` header in seconds. Status data refreshes every minute, so polling more often does not return newer data.

### Errors

```json
{
  "error": {
    "code": "token_revoked",
    "message": "This access token was revoked on 2026-10-12."
  }
}
```

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | `invalid_parameter` | A query parameter is not valid; see `message` |
| 401 | `token_missing`, `token_invalid`, `token_revoked`, `token_expired` | Authentication failed |
| 403 | `wrong_region` | The account lives in another region; use the base URL in the message |
| 404 | `not_found` | The resource does not exist in your account |
| 405 | `method_not_allowed` | Only `GET` is supported |
| 429 | `rate_limited` | Too many requests |
| 500 | `internal_error` | Try again; contact support if it persists |

## 2. Authentication

_Personal access tokens created in the Moorline app._

The Status API uses personal access tokens. An account owner or administrator creates a token in the Moorline app under Settings → Access tokens, gives it a name and an expiry (30, 90 or 365 days, or no expiry) and copies it once. A token reads the whole account it was created in and nothing else. Every token is read-only.

Send the token in the `Authorization` header of every request:

```text
GET https://api.moorline.example/status/v1/devices
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Revoke a token at any time from the same page. Tokens of a user who is removed from the account are revoked automatically.

### Check a token

`GET /me`

Returns the account and the token's details. Use it to check a token when you configure a tool.

**Example response**

```json
{
  "account": {
    "id": "acc_6TQ1R",
    "name": "Pinecrest Dental",
    "region": "us"
  },
  "token": {
    "name": "Monitoring dashboard",
    "created_by": "nora@pinecrestdental.example",
    "created_at": "2026-09-14T15:20:00Z",
    "expires_at": "2027-09-14T15:20:00Z",
    "access": "read_only"
  }
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | token_invalid | The token is unknown or malformed |
| 401 | token_expired | The token passed its expiry date |

## 3. Devices

_Protected laptops, desktops, servers and cloud accounts, with their backup status._

A device is anything Moorline backs up: a laptop or desktop with the Endpoint Backup agent, a server with the Server Backup agent, or a Microsoft 365 or Google Workspace user protected by Cloud-to-Cloud Backup.

| `type` | Meaning |
| --- | --- |
| `endpoint` | Windows or macOS laptop or desktop |
| `server` | Windows or Linux server |
| `cloud_user` | Microsoft 365 or Google Workspace user |

| `health` | Meaning |
| --- | --- |
| `protected` | Last backup succeeded within the expected interval |
| `warning` | Last backup completed with skipped files, or is overdue by less than 24 hours |
| `at_risk` | No successful backup for more than 24 hours |
| `offline` | The agent has not contacted Moorline for more than 7 days |
| `paused` | Backup paused by an administrator |

### List devices

`GET /devices`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| type | query | string | no | `endpoint`, `server` or `cloud_user` |
| health | query | string | no | Filter by health |
| search | query | string | no | Name or owner contains |
| limit | query | integer | no | Page size, max 200 |
| cursor | query | string | no | Cursor from the previous page |

**Example response**

```json
{
  "data": [
    {
      "id": "dev_3K9QX",
      "type": "endpoint",
      "name": "FRONTDESK-LT02",
      "owner": "maria@pinecrestdental.example",
      "os": "Windows 11 Pro 24H2",
      "agent_version": "5.8.2",
      "health": "protected",
      "last_backup_at": "2026-10-21T08:45:12Z",
      "protected_bytes": 48318382080
    },
    {
      "id": "dev_7PL2M",
      "type": "server",
      "name": "PCD-SRV01",
      "owner": null,
      "os": "Windows Server 2022",
      "agent_version": "5.8.2",
      "health": "warning",
      "last_backup_at": "2026-10-21T02:10:44Z",
      "protected_bytes": 612887420928
    },
    {
      "id": "dev_1CZ8A",
      "type": "cloud_user",
      "name": "nora@pinecrestdental.example",
      "owner": "nora@pinecrestdental.example",
      "platform": "microsoft365",
      "health": "protected",
      "last_backup_at": "2026-10-21T06:00:31Z",
      "protected_bytes": 21474836480
    }
  ],
  "next_cursor": null
}
```

### Get a device

`GET /devices/{id}`

Returns the device with its backup selection, schedule and the last successful and last failed job.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| id | path | string | yes | Device ID |

**Example response**

```json
{
  "id": "dev_7PL2M",
  "type": "server",
  "name": "PCD-SRV01",
  "os": "Windows Server 2022",
  "health": "warning",
  "schedule": {
    "files": "hourly",
    "image": "daily 02:00 local"
  },
  "selection": [
    "C:\\",
    "D:\\PracticeData"
  ],
  "local_cache": true,
  "last_success": {
    "job_id": "job_88Q1T",
    "finished_at": "2026-10-21T02:10:44Z"
  },
  "last_failure": null,
  "registered_at": "2025-03-02T11:12:00Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 404 | not_found | No device with this ID in your account |

## 4. Backup jobs

_Backup runs per device, with their result, size and duration._

Each backup run of a device is a job. Jobs are kept for 90 days.

| `status` | Meaning |
| --- | --- |
| `running` | In progress |
| `succeeded` | Completed; every selected item was backed up |
| `partial` | Completed with skipped items (for example locked files); see `skipped_items` |
| `failed` | Did not complete; see `error` |
| `cancelled` | Stopped by a user or by shutdown |

### List jobs

`GET /jobs`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| device_id | query | string | no | Jobs of one device |
| status | query | string | no | Filter by status |
| from | query | string | no | Started on or after (ISO 8601) |
| to | query | string | no | Started before (ISO 8601) |

**Example response**

```json
{
  "data": [
    {
      "id": "job_88Q1T",
      "device_id": "dev_7PL2M",
      "kind": "image",
      "status": "partial",
      "started_at": "2026-10-21T02:00:03Z",
      "finished_at": "2026-10-21T02:10:44Z",
      "uploaded_bytes": 3221225472,
      "skipped_items": 3,
      "error": null
    }
  ],
  "next_cursor": "c_02J8"
}
```

### Get a job

`GET /jobs/{id}`

Returns the job with the list of skipped items and, for failed jobs, the error.

**Example response**

```json
{
  "id": "job_88Q1T",
  "device_id": "dev_7PL2M",
  "kind": "image",
  "status": "partial",
  "skipped_items": [
    {
      "path": "D:\\PracticeData\\imaging.lock",
      "reason": "file_locked"
    }
  ],
  "error": null
}
```

| `error.code` | Meaning |
| --- | --- |
| `no_connection` | The device could not reach Moorline |
| `disk_read_error` | A source disk could not be read |
| `vss_failed` | The Windows snapshot could not be created |
| `auth_revoked` | Access to the Microsoft 365 or Google Workspace tenant was revoked |
| `quota_exceeded` | The device exceeded the storage of its plan |

## 5. Alerts

_Open and resolved alerts for the account._

Moorline raises an alert when a device needs attention, and resolves it automatically when the problem goes away. Alerts are acknowledged and muted in the app; the API only reads them.

| `severity` | Examples |
| --- | --- |
| `critical` | No successful backup for 3 days; tenant access revoked; ransomware pattern detected |
| `warning` | Backup overdue; skipped files; agent out of date |
| `info` | New device registered; restore completed |

### List alerts

`GET /alerts`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| state | query | string | no | `open` (default) or `resolved` |
| severity | query | string | no | Filter by severity |
| device_id | query | string | no | Alerts of one device |

**Example response**

```json
{
  "data": [
    {
      "id": "alt_5RW2",
      "device_id": "dev_3H1KP",
      "severity": "critical",
      "code": "backup_overdue_72h",
      "message": "RECEPTION-PC has not completed a backup for 3 days.",
      "state": "open",
      "opened_at": "2026-10-18T09:00:00Z",
      "resolved_at": null
    }
  ],
  "next_cursor": null
}
```

### Get an alert

`GET /alerts/{id}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| id | path | string | yes | Alert ID |

### Get the account summary

`GET /summary`

The same counts as the daily summary email, for a dashboard tile.

**Example response**

```json
{
  "generated_at": "2026-10-21T09:00:00Z",
  "devices": {
    "total": 48,
    "protected": 45,
    "warning": 2,
    "at_risk": 1,
    "offline": 0,
    "paused": 0
  },
  "alerts": {
    "critical": 1,
    "warning": 2
  }
}
```

## 6. Versioning and changelog

_How the API changes and what changed recently._

The version is part of the base URL. New fields and new values of enumerations can be added at any time, so ignore fields you do not know. Breaking changes ship in a new version, and the previous version is supported for 12 months after it.

| Version | Date | Changes |
| --- | --- | --- |
| 1.2 | 21 October 2026 | `GET /summary`; `cloud_user` devices for Google Shared Drives |
| 1.1 | 3 June 2026 | EU region base URL; `skipped_items` on jobs |
| 1.0 | 9 February 2026 | First release: devices, jobs and alerts |

Questions and feedback: developers@moorline.example. Service status: status.moorline.example.

## 7. For partners

_What Moorline offers IT providers and resellers today._

Moorline does not offer a partner API, reseller ordering or partner billing at this time. Customers subscribe directly in the Moorline app and pay by card; Moorline bills each customer directly.

- There is no way to create customer accounts, place orders or change subscriptions on behalf of a customer, by API or otherwise.
- There is no partner price list, product code list or partner billing file.
- An IT provider who looks after a customer can be invited as an administrator of that customer's account, and can create a Status API token there to monitor the customer's backups.

The Moorline partner program is planned for 2027. Join the waitlist on the partners page or write to partners@moorline.example to hear when it opens.

---

© 2026 Moorline Backup Co.. Status API support: developers@moorline.example.
