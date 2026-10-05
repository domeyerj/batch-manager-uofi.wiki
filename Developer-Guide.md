# Developer Guide & Operational Playbook

This guide covers everything required to set up, develop, test, and deploy the **Batch Manager (UofI)** UI Plugin for Identity Security Cloud (ISC).

---

## 1. Prerequisites & Environment Setup

| Requirement | Supported Version | Notes |
|---|---|---|
| **Node.js** | `>= 24.15.0` | Node 24 LTS recommended. |
| **npm** | `>= 11.12.0` | Bundled with modern Node releases. |
| **SailPoint CLI** | `>= 2.6.0` | Install via official SailPoint developer docs (`sail version`). |
| **ISC Tenant** | Cloud | Org Admin or developer credentials in target tenant. |

### Installing Dependencies
```bash
git clone https://github.com/domeyerj/batch-manager-uofi.git
cd batch-manager-uofi
npm install
```

---

## 2. Local In-Tenant Development Loop

UI Plugins run in a browser sandbox inside the live SailPoint App Shell. The development loop connects your local Angular server directly into an authenticated tenant session:

### Step 1: Start the HTTPS Dev Server
```bash
npm start
```
*Note: The dev server runs on `https://localhost:4200` with SSL (`ng serve --ssl`). The App Shell iframe rejects insecure HTTP.*

### Step 2: Bind the Local Server with the SailPoint CLI
In a second terminal, execute:
```bash
sail ui-plugins link
```
The CLI registers your local development session with the tenant and prints a Developer URL:
```
https://<your-org>.identitynow.com/ui/d/home?spPluginDev=batch-manager-uofi
```

### Step 3: Open the Developer URL
1. Open the URL in your browser while logged into your ISC tenant.
2. The App Shell will load your local code inside the iframe, marked with a **Local Dev** badge.
3. Code modifications in `src/` hot-reload instantly.

> [!IMPORTANT]
> **CSP Synchronization**: Running `sail ui-plugins link` synchronizes tenant Content Security Policies (CSP) into `angular.json` under `serve.options.headers`. If `link` updates `angular.json`, restart `npm start` for headers to apply.

---

## 3. Testing Architecture & Practices

Batch Manager uses **Angular 21 Application Builder with Vitest** and `jsdom`.

### Running Tests
```bash
# Run all unit tests
npm test

# Run a specific test suite
npm test -- --include src/app/features/schedules/schedules.component.spec.ts
```

### Test Configuration (`src/test-setup.ts`)
`jsdom` omits certain browser APIs required by PrimeNG components and Angular animations. `src/test-setup.ts` supplies global mocks:
- `ResizeObserver`: Required by PrimeNG tables, tabs, and overlay panels.
- `window.matchMedia`: Required for motion reduction checks and animation guards.
- `localStorage`: Polyfilled for Node 22/24 environments where `globalThis.localStorage` is uninitialized without CLI flags.

### Key Testing Patterns
1. **Mocking Translations**: Components using `TranslatePipe` must import `provideTranslateTesting()` or configure `TranslateService` with `public/i18n/en.json`.
2. **Mocking Plugin Context**: Stub `SailpointPluginService` to supply `apiReady: signal(true)` and avoid timeouts waiting for postMessage handshakes:
   ```ts
   { provide: SailpointPluginService, useValue: { apiReady: signal(true), status: signal('ready') } }
   ```
3. **Official SDK Test Harness**: Use `mockSdkContext` from `@sailpoint/ui-plugin-sdk/testing` when testing token rotation or App Shell route updates.

---

## 4. Production Build & CDN Requirements

Compile the production bundle:
```bash
npm run build
```
The output is generated in `dist/batch-manager-uofi/browser`.

### Immutable CDN Rules:
- **Strictly Relative Paths**: SailPoint hosts UI Plugin assets on an immutable CDN managed by UMS. All asset references in `index.html` and stylesheets must use relative paths (`./`), never root-absolute paths (`/`).
- `angular.json` enforces:
  ```json
  "baseHref": "./",
  "deployUrl": "./"
  ```

---

## 5. Deploying to Identity Security Cloud

Deploying publishes the compiled static assets and manifest directly to your tenant:

### 1. Configure the Target Environment
```bash
sail env list
sail env use <target-environment>
```

### 2. Validate the Manifest (Offline Check)
Verify syntax and scopes before touching the tenant:
```bash
sail ui-plugins validate-manifest
```

### 3. Register or Update the Plugin Manifest
- **First-time registration**:
  ```bash
  sail ui-plugins create
  ```
- **Updating permissions or scopes**:
  ```bash
  sail ui-plugins push-manifest
  ```

### 4. Upload Assets to the CDN
```bash
sail ui-plugins upload
```
*(Or use `sail ui-plugins deploy` which compiles and uploads in one step).*

### 5. Verify & Enable
```bash
sail ui-plugins enable
sail ui-plugins list
```

---

## 6. Helper CLI Commands

The repository includes custom developer utilities in `scripts/`:

```bash
# Search local OpenAPI specs for ISC endpoints, scopes, and schemas
npm run api:find -- "task-status"

# List changelog entries and view open claims
npm run changelog -- list

# Validate changelog format and integrity
npm run changelog -- validate

# Synchronize agent skills between .agents/skills/ and .claude/skills/
npm run skills:sync
```
