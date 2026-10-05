# Security & Permissions Model

Security is paramount when developing extensions for enterprise identity platforms. Because **Batch Manager (UofI)** runs within Identity Security Cloud (ISC / SailPoint Human Fabric), it adheres to SailPoint's zero-trust **pro-code UI Plugin Security Architecture**.

This page outlines the sandboxed iframe security model, Content Security Policy (CSP) enforcement, and the least-privilege OAuth scope matrix.

---

## 1. Sandboxed Iframe Isolation Model

UI Plugins run inside an isolated `<iframe>` within the ISC App Shell. The iframe is sandboxed by the browser, enforcing strict isolation boundaries:

```
+-------------------------------------------------------------------------+
|                  HOST: SAILPOINT IDENTITY SECURITY CLOUD                |
|                                                                         |
|  - Host DOM, document, window                                           |
|  - Session cookies, admin session storage                               |
|  - Host authentication tokens                                           |
|                                                                         |
|          postMessage (COIP Handshake & Token Refresh Only)              |
|                              |                                          |
|  ============================|========================================  |
|  IFRAME SANDBOX BARRIER      v                                          |
|  =====================================================================  |
|                                                                         |
|  +-------------------------------------------------------------------+  |
|  |                 BATCH MANAGER (UofI) SANDBOX                      |  |
|  |                                                                   |  |
|  |  - No access to host DOM or cookies                               |  |
|  |  - No window.parent traversal                                     |  |
|  |  - Only holds temporary, scoped OAuth bearer token                |  |
|  |  - Communicates to ISC REST APIs using declared scopes only       |  |
|  +-------------------------------------------------------------------+  |
+-------------------------------------------------------------------------+
```

### Security Guarantees:
1. **Zero Host Credential Leakage**: The plugin never receives the administrator's primary session cookie, refresh tokens, or password hashes.
2. **Short-Lived Scoped Bearer Tokens**: The App Shell supplies a short-lived OAuth bearer token minted specifically for the plugin's declared scopes.
3. **Automatic Token Rotation**: As tokens approach expiration, the App Shell emits an `onTokenUpdate` postMessage event. `@sailpoint/ui-plugin-sdk` automatically rotates the bearer token in memory.
4. **Sandboxed CSS & DOM**: Styles and scripts cannot penetrate or modify the host navigation bar, header, or tenant branding.

---

## 2. Least-Privilege OAuth Scope Matrix

Rather than requesting broad wildcard permissions (`sp:scopes:all`), Batch Manager declares an explicit, audited list of **11 OAuth scopes** in `sp-ui-plugin.json`. Calls to undeclared endpoints are blocked by the ISC API gateway.

| Scope | Operations & Endpoints | Justification |
|---|---|---|
| `idn:task-management:read` | `GET /task-status/v1`<br>`GET /task-status/v1/{id}` | Read asynchronous task execution history, statuses, and error messages for the Task Monitor. |
| `idn:task-management:write` | `POST /task-management/v1/tasks/identity-refresh`<br>`POST /task-management/v1/tasks/{id}/terminate` | Trigger manual identity refreshes and terminate stuck or hanging background tasks. |
| `idn:sources:read` | `GET /sources/v1`<br>`GET /sources/v1/{id}/schedules` | List tenant sources and read aggregation cron schedules for the calendar forecast. |
| `idn:sources:manage` | `POST /sources/v1/{id}/load-accounts` | Trigger manual account aggregations from the Task Launcher. |
| `idn:entitlement:manage` | `POST /sources/v1/{id}/load-entitlements` | Trigger manual group/entitlement aggregations from the Task Launcher. |
| `idn:identity-profile:read` | `GET /identity-profiles/v1` | List identity profiles to populate the Task Launcher targets. |
| `idn:identity-profile:manage` | `POST /identity-profiles/v1/{id}/refresh-identities` | Trigger targeted identity profile refreshes. |
| `idn:remote-client:read` | `GET /remote-clients/v1` | Read remote client topology for the Infrastructure health monitor. |
| `idn:managed-client-status:read` | `GET /managed-clients/v1` | Check Virtual Appliance (VA) connectivity and cluster heartbeat status. |
| `sp:scheduled-search:manage` | `GET /scheduled-searches/v1` | Read enabled scheduled searches to project recurrence events onto the forecast calendar. |

---

## 3. Content Security Policy (CSP) & Permissions Policy

The plugin manifest enforces strict web security headers:

### Content Security Policies
- **`connect-src`**: Restricted strictly to the tenant's base API URLs (e.g. `https://<org>.api.identitynow.com`). Outbound connections to unauthorized third-party domains are blocked by the browser.
- **`script-src` / `style-src`**: Configured to load only local bundled assets compiled in `dist/`. No external CDNs (such as unpkg or cdnjs) are permitted.

### Sandboxed Permissions
The plugin explicitly disables intrusive browser APIs via `permissionPolicy`:
- Geolocation: `disabled`
- Camera / Microphone: `disabled`
- Payments / WebUSB: `disabled`

---

## 4. Destructive Action Guardrails

To prevent accidental outages or denial-of-service on connected target systems:
1. **Interactive Confirmations**: Manual triggers (e.g., source account aggregation, task termination) require explicit user confirmation via modal dialogs detailing the target source and potential impact.
2. **Rate-Limiting & 429 Protection**: All API calls implement exponential backoff retry algorithms to respect ISC rate-limiting policies and prevent Virtual Appliance CPU exhaustion.
3. **Per-Item Error Reporting**: Bulk operations report granular success/failure states per target rather than failing silently.
