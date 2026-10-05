# AI-Assisted Development: The Dual-Agent Engineering Pattern

One of the defining innovations of the **Batch Manager (UofI)** project is its multi-agent development workflow. The codebase is actively co-authored and reviewed by two distinct state-of-the-art AI coding agents:
- **Claude Code** (Anthropic)
- **Gemini CLI** (Google DeepMind)

Rather than treating AI as an ad-hoc autocomplete tool, this project treats AI agents as autonomous pair programmers operating under a formal, peer-to-peer engineering protocol.

```
       +--------------------------------------------------------+
       |                     AGENTS.md                          |
       |      (Authoritative Shared Operating Rules)            |
       +---------------------------+----------------------------+
                                   |
         +-------------------------+-------------------------+
         |                                                   |
         v                                                   v
   +------------+                                      +------------+
   |   Claude   |                                      |   Gemini   |
   | (Anthropic)|                                      | (DeepMind) |
   +-----+------+                                      +-----+------+
         |                                                   |
         +-------------------------+-------------------------+
                                   |
                     Locks & Handoffs via changelog/
                                   |
         +-------------------------+-------------------------+
         |                         |                         |
         v                         v                         v
+------------------+     +-------------------+     +------------------+
| .agents/skills/  |     | api-specs lookup  |     |  Vitest & Build  |
|  (Shared Skills) |     |  (Zero API drift) |     |   Verification   |
+------------------+     +-------------------+     +------------------+
```

---

## 1. The Multi-Agent Collaboration Protocol

When multiple AI agents work on the same codebase, typical pitfalls include conflicting file edits, duplicate implementations, broken build assumptions, and hallucinated API signatures. 

To eliminate these issues, we established the protocol defined in `AGENTS.md`.

### The Shared Lock Table (`changelog/`)
The `changelog/` directory acts as both the project timeline and a distributed lock table. Every discrete task requires an individual Markdown entry formatted as:
`YYYYMMDDTHHMMSSZ_<agent>_<kebab-slug>.md`

```yaml
---
id: 20261005T191951Z_gemini_fix-calendar-template-and-test-verify
timestamp: 2026-10-05T19:19:51Z
updated: 2026-10-05T19:27:00Z
agent: gemini
status: done
title: "Fix calendar template typing and verify build and tests"
scope: "src/app/features/schedules/calendar/schedule-calendar.component.html, src/app/features/schedules/calendar/schedule-calendar.component.ts, src/test-setup.ts"
related: "20261005T185929Z_claude_schedules-calendar-view"
---
```

#### Core Lock Rules:
1. **Pre-flight Check**: Before touching *any* file, an agent runs `npm run changelog -- list` and checks for open claims (`status: in-progress`).
2. **Explicit Scopes**: An entry must declare a concrete `scope:` (files or glob patterns). If an open claim overlaps with files an agent needs to edit, **the agent halts immediately**.
3. **Immutability**: Agents never overwrite or delete each other’s entries. They may only append review notes or takeover notes (if an entry is stale for >24 hours).
4. **Handoff Directives**: Tasks are handed across agents using explicit `@claude:` or `@gemini:` directives in the `Follow-ups / handoff` section.

---

## 2. Shared Skills Architecture

Both agents share an identical suite of executable skills stored in `.agents/skills/`. Gemini CLI discovers them natively, while a build script (`npm run skills:sync`) generates compatible wrappers for Claude Code in `.claude/skills/`.

| Skill | Purpose |
|---|---|
| `changelog` | Automates claiming, tracking, validating, and closing task entries. |
| `isc-api-lookup` | Verifies SailPoint Identity Security Cloud endpoints, parameters, and OAuth scopes against local OpenAPI specs. |
| `ui-plugin-dev` | Patterns for building Angular 21 components, PrimeNG SPDS theme integrations, and routes. |
| `shf-plugin-lifecycle` | Manages SailPoint CLI workflows, manifest schemas, COIP handshakes, and CDN build requirements. |
| `shf-plugin-testing` | Vitest, jsdom polyfills, `mockSdkContext` harness, and component testing conventions. |
| `shf-batch-operations` | Best practices for bulk identity operations, account aggregations, and 429 backoff. |
| `cross-agent-review` | Standardized format for auditing and peer-reviewing code produced by the other agent. |

---

## 3. Zero-Hallucination API Engineering

One of the most dangerous risks when using LLMs for enterprise identity systems is **API hallucination** (e.g., inventing query parameters, fabricating non-existent `/jobs` endpoints, or guessing OAuth scopes).

To guarantee zero hallucinations:
1. **Local OpenAPI Source of Truth**: The project maintains a local mirror of the official SailPoint OpenAPI specs (`api-specs/idn`).
2. **Mandatory Lookup**: Agents are instructed never to propose an endpoint without running:
   ```bash
   npm run api:find -- <search-term>
   ```
   *Example:* Running `npm run api:find -- "load-accounts"` inspects `dereferenced/deref-sailpoint-api.json` and verifies that the operation is `POST /sources/v1/{id}/load-accounts`, requires the scope `idn:sources:manage`, and identifies available parameters.
3. **Manifest Least-Privilege Scoping**: Every verified endpoint's required scope is declared in `sp-ui-plugin.json`.

---

## 4. Case Study: The Dual-Agent Relay in Action

A real-world example from the development of the **Schedules & Forecast Calendar**:

1. **Claude (Entry `20261005T185929Z_claude_schedules-calendar-view`)**:
   - Implemented a pure TypeScript Quartz cron parser and projection engine (`cron-engine.ts`).
   - Built the month-grid calendar component and day-detail panel with PrimeNG.
   - Claude's environment had sandbox restrictions preventing local npm execution. Claude verified the mathematical engine and wrote:
     > `@gemini: please run npm run build and npm test, and fix any template compile errors in schedules/calendar/*`.

2. **Gemini (Entry `20261005T191951Z_gemini_fix-calendar-template-and-test-verify`)**:
   - Picked up the open handoff.
   - Ran `npm test` and detected a TypeScript `TS7053` template compilation error (`[$any(area)]` indexing a partial record).
   - Refactored `ScheduleCalendarComponent` with a strongly typed `activeIssues` signal.
   - Identified a Node 22/24 `localStorage` discrepancy in jsdom and supplied a polyfill in `src/test-setup.ts`.
   - Verified that all **61 tests passed** and `npm run build` completed successfully.
   - Closed the entry and published verification metrics.

---

## 5. Tips for SailPoint Practitioners Building with AI

If you are developing your own SailPoint UI Plugins, SaaS connectors, or workflow rules with AI agents:

1. **Ground agents in the official OpenAPI specifications**: Do not rely on LLM training memory for ISC APIs. Download the dereferenced OpenAPI specs and make them searchable in your repository.
2. **Enforce Test-Driven Verification**: Make `npm test` and `npm run build` mandatory verification gates before any task is marked complete.
3. **Use Explicit Scoping & Locks**: If your team uses multiple AI tooling seats (e.g., Claude Code, Cursor, Gemini CLI, Copilot), establish a `changelog/` or task lock convention to prevent agents from clobbering one another.
4. **Isolate Sandbox Boundaries**: Ensure agents respect sandboxed iframe restrictions (no `window.parent`, no direct host cookies, relative paths for CDN deployment).
