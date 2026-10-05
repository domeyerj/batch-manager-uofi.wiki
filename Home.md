# Batch Manager (UofI) — SailPoint Identity Security Cloud UI Plugin

![SailPoint ISC AI Batch Operations](images/batch_manager_hero.jpg)

> **An enterprise command center for batch orchestration, asynchronous task monitoring, and predictive scheduling in SailPoint Identity Security Cloud (ISC / SailPoint Human Fabric).**

---

## Welcome to the Batch Manager Wiki

**Batch Manager (UofI)** is a specialized pro-code **UI Plugin** built for the University of Illinois (UofI) Identity and Access Management team. It runs directly inside the SailPoint Identity Security Cloud host interface as a sandboxed micro-frontend loaded in the `full-page` slot.

Rather than navigating fragmented administrator menus across ISC, Batch Manager consolidates batch execution observability, manual operational triggers, Quartz cron scheduling, and infrastructure cluster health into a single unified workspace.

Furthermore, this repository serves as a flagship blueprint for **dual-agent autonomous software engineering**: built, tested, and maintained through continuous collaboration between **Claude Code** and **Gemini CLI**.

---

## Core Capabilities

```
+---------------------------------------------------------------------------------------------------+
|                                 BATCH MANAGER (UofI) CONSOLE                                      |
+-------------------------+-------------------------+-----------------------+-----------------------+
|    📊 Task Monitor      |    ⚡ Task Launcher     |  📅 Schedules/Forecast| 🖥️ Infrastructure     |
| - Real-time task feeds  | - Account aggregations  | - Quartz cron engine  | - VA cluster topology |
| - Filter by status      | - Entitlement syncs     | - Month calendar grid | - Managed client telemetry
| - 90-day execution logs | - Identity refreshes    | - Predictive timeline | - Health & connectivity
| - Error diagnostics     | - Rate-limit backoff    | - IANA timezone calc  | - Remote client stats |
+-------------------------+-------------------------+-----------------------+-----------------------+
```

### 1. 📊 Task Execution Monitor
- Streams asynchronous ISC execution statuses via `/task-status/v1`.
- Categorizes jobs by state (`SUCCESS`, `ERROR`, `TERMINATED`, `PENDING`, `IN_PROGRESS`).
- Provides deep execution metadata: launch arguments, target source IDs, duration, completion timestamps, and full error logs.
- Features multi-column sorting and localized search across active and past executions.

### 2. ⚡ Operational Task Launcher
- Safe, audited triggering of batch operations across connected sources and identity profiles.
- Trigger Account Aggregations (`load-accounts`), Group Aggregations, Entitlement Aggregations, and Identity Profile Refreshes.
- Built-in guardrails: confirmation dialogs, parameter inspection, and 429 rate-limiting backoff to protect tenant and Virtual Appliance (VA) capacity.

### 3. 📅 Schedules & Predictive Forecast
- **Quartz Cron Engine**: Zero-dependency parser and recurrence projector with full IANA timezone conversion and daylight saving time (DST) support.
- **Interactive Month Calendar**: Visualizes historical task executions alongside future forecasted aggregation runs and scheduled searches.
- **Cadence Descriptions**: Translates complex Quartz expressions (e.g. `0 0 2 ? * MON-FRI`) into human-readable descriptions in real time.
- **Multi-Source Layer Toggles**: Filter forecast layers by account aggregation, group aggregation, scheduled searches, and built-in ISC identity processing (08:00 & 20:00 tenant cycle).

### 4. 🖥️ Infrastructure Health
- Real-time status of Virtual Appliance (VA) clusters via `/managed-clients/v1` and `/remote-clients/v1`.
- Visibility into VA connectivity, active client health, and cluster distribution.

---

## Wiki Navigation

Explore the in-depth documentation across the following sections:

| Section | Description |
|---|---|
| **[AI-Assisted Development](AI-Assisted-Development)** | How Claude Code & Gemini CLI co-author, peer-review, and coordinate features using `.agents/skills` and `changelog/`. |
| **[Architecture & Design](Architecture)** | Sandboxed iframe isolation, COIP handshake, Angular 21, PrimeNG SPDS preset, and Quartz cron engine internals. |
| **[Developer Guide](Developer-Guide)** | Local development loop with HTTPS dev server (`sail ui-plugins link`), Vitest unit testing, and production builds. |
| **[ISC Batch & Task APIs](ISC-Batch-and-Task-APIs)** | Deep dive into SailPoint ISC's asynchronous execution architecture, endpoints, retention policies, and rate limits. |
| **[Security & Permissions](Security-and-Permissions)** | Least-privilege OAuth scope matrix (11 scopes), CSP headers, iframe sandbox policies, and token rotation. |

---

## The University of Illinois (UofI) & SailPoint Community

This project originated during the **SailPoint Hack Day UI Plugins Track** and was designed to solve real-world identity operations challenges encountered in higher education and large enterprise environments:
- Managing hundreds of disparate authoritative and target sources.
- Preventing aggregation pile-ups that saturate on-premise Virtual Appliances.
- Providing helpdesk and operations staff with clear, intuitive task telemetry without requiring full Org Admin access to raw REST APIs.

*All source code, manifests, and documentation are designed in strict accordance with the SailPoint UI Plugin Specification.*
