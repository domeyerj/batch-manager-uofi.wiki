# Architecture & Technical Design

Batch Manager (UofI) is architected as an **Angular 21 micro-frontend** deployed as an Identity Security Cloud (ISC / SailPoint Human Fabric) **pro-code UI Plugin**.

This page details the sandboxed runtime model, the COIP handshake protocol, front-end design patterns, the typed API service layer, and the Quartz cron forecast engine.

---

## 1. High-Level System Topology

```
+-----------------------------------------------------------------------------------+
|                        SAILPOINT APP SHELL (HOST DOM)                             |
|                                                                                   |
|  +------------------------+   postMessage (COIP)   +----------------------------+ |
|  | ISC Navigation & Shell | <====================> | @sailpoint/ui-plugin-sdk   | |
|  | - Scoped OAuth Bearer  |                        | - Handshake initiation     | |
|  | - Token Rotation Event |                        | - App Shell route mirror   | |
|  +------------------------+                        +-------------+--------------+ |
|                                                                  |                |
|  ========================= IFRAME SANDBOX BOUNDARY ============= | =============  |
|                                                                  v                |
|  +---------------------------------------------------------------+--------------+ |
|  |                     BATCH MANAGER ANGULAR APPLICATION                        | |
|  |                                                                              | |
|  |  +-------------------------+  +--------------------------------------------+ | |
|  |  | Core Services & State   |  | PrimeNG 21 + SPDS Theme Preset             | | |
|  |  | - SailpointPluginService|  | - SPDS Typography tokens (.spds-h1..h6)    | | |
|  |  | - TaskManagerService    |  | - Sandboxed CSS variables                  | | |
|  |  | - ScheduleForecastSvc   |  | - PrimeNG Table, Select, Tag, Message      | | |
|  |  +------------+------------+  +---------------------+----------------------+ | |
|  |               |                                     |                        | |
|  |               v                                     v                        | |
|  |  +-------------------------+  +--------------------------------------------+ | |
|  |  | Feature Modules         |  | Quartz Cron Engine                         | | |
|  |  | - Task Monitor          |  | - Pure TS Quartz parser & projector        | | |
|  |  | - Task Launcher         |  | - IANA Timezone / DST awareness            | | |
|  |  | - Schedules & Calendar  |  | - High-frequency grouping logic            | | |
|  |  | - Infrastructure Health |  +--------------------------------------------+ | |
|  |  +-------------------------+                                                 | |
|  +------------------------------------------------------------------------------+ |
+-----------------------------------------------------------------------------------+
                                         |
                                         | Direct HTTPS (with Scoped Bearer Token)
                                         v
+-----------------------------------------------------------------------------------+
|                        SAILPOINT ISC REST APIs                                    |
|   /task-status/v1  |  /sources/v1  |  /scheduled-searches/v1  |  /managed-clients/v1|
+-----------------------------------------------------------------------------------+
```

---

## 2. Sandboxed Iframe & The COIP Handshake

UI Plugins in ISC run within a sandboxed `<iframe>` loaded inside the `full-page` slot.

### Sandbox Isolation Principles
1. **No Direct Host Access**: The plugin has no access to the host window DOM, host cookies, or session storage.
2. **COIP (Cross-Origin postMessage) Handshake**: Upon load, `@sailpoint/ui-plugin-sdk` sends a handshake ping to the parent window. The App Shell responds with:
   - Tenant context (Org name, Tenant ID, base API URLs).
   - User identity & administrator capabilities (`isOrgAdmin`, `isSourceAdmin`, etc.).
   - Initial scoped OAuth bearer token.
3. **Reactive API Readiness**: Components inject `SailpointPluginService` and wait for the `apiReady()` signal before initiating API traffic:
   ```ts
   constructor() {
     effect(() => {
       if (this.plugin.apiReady()) {
         void this.taskManager.loadTasks();
       }
     });
   }
   ```
4. **Token Rotation**: Scoped tokens expire periodically. The App Shell emits `onTokenUpdate` events through the COIP channel. The SDK updates its internal token reference automatically, ensuring ongoing REST calls receive valid credentials without page reloads.

---

## 3. Front-End Architecture & Design System

### Modern Angular 21 Architecture
- **Standalone Components**: 100% standalone components; no legacy `NgModules`.
- **Angular Signals**: State is managed with Angular Signals (`signal()`, `computed()`, `effect()`), providing zoneless-friendly reactivity.
- **Hash-Based Routing**: Configured with `withHashLocation()` in `app.config.ts`. This ensures browser reloads inside the ISC iframe maintain route state. Routes are synchronized to the parent shell via `plugin.setRoute(subPath)`.
- **Internationalization (i18n)**: All UI strings reside in `public/i18n/en.json` and are rendered using the `translate` pipe. Zero hardcoded copy in templates.

### PrimeNG 21 + SailPoint Design System (SPDS)
- Styled using the official **SPDS Prime Theme Preset** (`src/app/core/spds-prime-theme.ts`), ensuring visual parity with native SailPoint navigation, buttons, and tables.
- Standardized typography classes (`.spds-h1` through `.spds-h6`, `.spds-body-small`).
- Sandboxed CSS containment preventing styles from bleeding into the parent App Shell.

---

## 4. Typed ISC API Service Layer

Batch Manager connects to SailPoint REST endpoints using typed services from `@sailpoint/angular-sdk`:

```ts
import { TaskManagementService } from '@sailpoint/angular-sdk/task_management';
import { SourcesService } from '@sailpoint/angular-sdk/sources';
import { ScheduledSearchService } from '@sailpoint/angular-sdk/scheduled_search';
```

### Resiliency & Rate-Limiting Guardrails
- **Pagination**: List endpoints in ISC enforce a 250-record cap. Batch Manager leverages typed pagination (`Paginator.paginate()`) to read full result sets safely.
- **Controlled Concurrency**: Source schedules are loaded with a concurrency ceiling (`SCHEDULE_CONCURRENCY = 4`) to prevent HTTP 429 (Too Many Requests) rate limiting.
- **Backoff & Error Classification**: Errors are inspected and categorized into `forbidden` (HTTP 403), `failed`, or `rate_limited` (HTTP 429), rendering contextual UI alerts rather than silent failures.

---

## 5. Quartz Cron & Predictive Forecast Engine

ISC defines aggregation schedules using Quartz cron expressions (e.g., `0 0 2 ? * MON-FRI`). To present a unified month calendar of upcoming runs alongside completed tasks, Batch Manager implements an in-browser Quartz projection engine:

### 1. Quartz Cron Parser (`cron-engine.ts`)
- Dependency-free parser supporting the full 6-field Quartz syntax:
  `[Seconds] [Minutes] [Hours] [Day-of-Month] [Month] [Day-of-Week]`
- Supports special Quartz operators: `L` (last day), `LW` (last weekday), `W` (nearest weekday), `#` (nth day of month, e.g. `2#1`), ranges (`-`), steps (`/`), and lists (`,`).

### 2. Timezone & DST Projection
- In ISC, source schedules are evaluated in the tenant’s or connector’s configured timezone, but the API returns raw cron expressions without an embedded timezone identifier.
- The engine supports user-selectable IANA timezones (e.g. `America/Chicago`, `America/New_York`, `UTC`), persisted in local storage.
- Accurately accounts for Daylight Saving Time (DST) spring-forward skips and fall-back overlaps.

### 3. Unified Forecast Merging (`forecast-events.ts`)
- **Past Days (< Now)**: Populated with actual completed task executions fetched from `GET /task-status/v1`, color-coded by terminal status (`SUCCESS` = green, `ERROR` = red).
- **Future Days (>= Now)**: Populated with projected occurrences generated by projecting active source schedules and enabled scheduled searches.
- **High-Frequency Aggregation Grouping**: Sources running multiple times per day (e.g. hourly delta aggregations) are collapsed into grouped badges (e.g. `"Workday HR x24"`) to preserve calendar readability.
