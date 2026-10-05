# ISC Batch & Task APIs Deep Dive

For Identity Security Cloud (ISC / SailPoint Human Fabric) engineers and architects, batch execution and scheduling are mission-critical. Aggregations, provisioning retries, entitlement imports, identity profile recalculations, and compliance reports all run as **asynchronous background tasks**.

This page provides an architectural deep dive into ISC's batch ecosystem, documenting how Batch Manager interfaces with these services.

---

## 1. Asynchronous Execution Architecture in ISC

In Identity Security Cloud, bulk operations do not execute synchronously over HTTP. Instead, an API request enqueues an asynchronous execution job in SailPoint's backend:

```
[Administrator or Cron]
         |
         | POST /sources/v1/{id}/load-accounts
         v
+-------------------------------+
|  ISC Task Dispatcher Queue    |
+---------------+---------------+
                |
                | Dispatches to Cluster
                v
+-------------------------------+       Heartbeat & Status
|  Virtual Appliance (VA)       | -----------------------------> +----------------------------+
|  - Executes connector query   |                                | Task Management Service    |
|  - Streams identities/groups  | <----------------------------- | - Records execution state  |
+-------------------------------+       Status Updates           | - 90-day retention log     |
                                                                 +----------------------------+
                                                                                |
                                                                                | GET /task-status/v1
                                                                                v
                                                                 +----------------------------+
                                                                 | Batch Manager Console (UI) |
                                                                 +----------------------------+
```

---

## 2. The Core Batch Endpoints

### 1. Task Status API (`/task-status/v1`)
The central telemetry feed for all task executions in the tenant.

- **Endpoint**: `GET /task-status/v1`
- **Required Scope**: `idn:task-management:read`
- **Key Parameters**:
  - `sorters=-created`: Sorts results descending by creation timestamp (newest first).
  - `limit=250`: Maximum page size supported by ISC.
  - `offset=N`: Pagination cursor.
- **Completion States**:
  - `SUCCESS`: Task completed without errors.
  - `ERROR`: Task failed (detailed failure reason in `messages` array).
  - `TERMINATED`: Task was manually aborted by an administrator.
  - `IN_PROGRESS`: Currently executing on a worker or Virtual Appliance.
  - `PENDING`: Queued in the execution backlog.
- **Retention**: ISC automatically purges completed task records after **90 days**.

### 2. Operational Task Execution APIs

| Action | Endpoint | Scope | Notes |
|---|---|---|---|
| **Account Aggregation** | `POST /sources/v1/{id}/load-accounts` | `idn:sources:manage` | Triggers account discovery for a source. |
| **Entitlement Aggregation**| `POST /sources/v1/{id}/load-entitlements` | `idn:entitlement:manage` | Triggers group/entitlement discovery. |
| **Identity Refresh** | `POST /task-management/v1/tasks/identity-refresh` | `idn:task-management:write` | Re-evaluates identity attributes, lifecycle states, and roles. |
| **Task Termination** | `POST /task-management/v1/tasks/{id}/terminate` | `idn:task-management:write` | Terminates an active or stuck background task. |

### 3. Source Schedules API (`/sources/v1/{sourceId}/schedules`)
Defines the automatic cron schedules for connector aggregations.

- **Endpoint**: `GET /sources/v1/{sourceId}/schedules`
- **Required Scope**: `idn:sources:read`
- **Schedule Types**:
  - `ACCOUNT_AGGREGATION`
  - `GROUP_AGGREGATION`
- **Scheduling Model**: Quartz Cron expressions (6-field format):
  ```
  0 0 2 ? * MON-FRI
  │ │ │ │ │    │
  │ │ │ │ │    └─ Day-of-week (Monday through Friday)
  │ │ │ │ └────── Month (every month)
  │ │ │ └──────── Day-of-month (no specific day)
  │ │ └────────── Hour (02:00 / 2 AM)
  │ └──────────── Minute (00)
  └────────────── Second (00)
  ```
- **Timezone Nuance**: ISC returns the raw Quartz cron string without embedded timezone metadata. Schedules are evaluated relative to the tenant's base timezone or source connector host. Batch Manager provides an interactive timezone selector so operators can project schedules in their required local timezone.

### 4. Scheduled Searches API (`/scheduled-searches/v1`)
Automates periodic identity queries, policy audits, and compliance exports.

- **Endpoint**: `GET /scheduled-searches/v1`
- **Required Scope**: `sp:scheduled-search:manage`
- **Recurrence Types**: `DAILY`, `WEEKLY`, `MONTHLY`, `ANNUALLY`, and `CALENDAR`.
- Includes an explicit `timeZoneId` property (e.g. `America/Chicago`).

### 5. Infrastructure Telemetry (`/managed-clients/v1` & `/remote-clients/v1`)
Telemetry on the Virtual Appliances (VAs) executing connector queries on-premise.

- **Scopes**: `idn:managed-client-status:read`, `idn:remote-client:read`
- **Metrics Tracked**: Active client status, connection health, cluster membership, and VA software version.

---

## 3. Production Operational Best Practices

### Mitigating the "Midnight / Morning Pile-Up"
In large enterprise environments with hundreds of connected sources (Active Directory, Workday, SAP, Azure AD, ServiceNow), administrators frequently schedule aggregations at rounded hours (e.g., exactly midnight or 2:00 AM).

When multiple sources fire simultaneously:
1. Virtual Appliance clusters become CPU/memory saturated.
2. Target systems (especially rate-limited SaaS APIs) reject parallel connector requests.
3. Task queues back up, delaying identity synchronization across the enterprise.

**How Batch Manager Helps**:
The **Predictive Calendar View** highlights clustering and density. Administrators can visualize upcoming spikes, identify overlapping cron windows, and redistribute schedules evenly across the 24-hour cycle.

### Throttling & 429 Resilience
When iterating across hundreds of sources:
- Never query all source schedules simultaneously with `Promise.all()`.
- Batch Manager caps concurrent API calls to `SCHEDULE_CONCURRENCY = 4`.
- If an HTTP 429 response is encountered, backoff retry logic is applied with jitter.
