# ADR 0002: MCP Apps support (interactive UIs for workflows)

- **Status:** Proposed
- **Date:** 2026-11-29
- **Depends on:** ADR 0001 (workflows as tools of an MCP server)

## Context

### What MCP Apps is

MCP Apps (`io.modelcontextprotocol/ui`, SEP-1865) is the official MCP extension
for interactive UIs. Its spec revision `2026-01-26` is marked Stable. It merges
MCP-UI and the OpenAI Apps SDK. Claude, ChatGPT, VS Code and Goose render it.

The parts that matter here:

| Piece | Wire format |
|---|---|
| Negotiation | The host declares `capabilities.extensions["io.modelcontextprotocol/ui"]` with `mimeTypes: ["text/html;profile=mcp-app"]` in `initialize`. |
| UI resource | `ui://…` URI, `mimeType: "text/html;profile=mcp-app"`, HTML5 in `text`/`blob`. `_meta.ui` carries `csp` (`connectDomains`, `resourceDomains`, `frameDomains`, `baseUriDomains`), `permissions`, `domain` and `prefersBorder`. Resources are **predeclared**: the spec says to keep the template static and send data through tool results. |
| Tool → UI link | `_meta.ui.resourceUri` on the tool in `tools/list`. `_meta.ui.visibility` is `["model"]`, `["app"]` or both (default both). `"app"` tools can be called by the View but are hidden from the model. |
| View ⇄ Host | JSON-RPC over `postMessage`. Host → View: `ui/notifications/tool-input`, `tool-input-partial`, `tool-result`, `tool-cancelled`, `host-context-changed`, `ui/resource-teardown`. View → Host: `ui/initialize`, `tools/call`, `resources/read`, `ui/message`, `ui/update-model-context`, `ui/open-link`, `ui/request-display-mode` (`inline` / `fullscreen` / `pip`), `size-changed`. |
| Security | Sandboxed iframe behind a proxy on another origin. The host enforces the declared CSP; the default is `connect-src 'none'`. |
| View state | Not specified. Persistence and restore are deferred to future spec work. |

What the SDK has today:

- `mcp-server` (`packages/mcp-server/src/server.ts`) uses the **low-level**
  `Server` from `@modelcontextprotocol/sdk@1.32`. It declares only
  `capabilities: { tools: {} }`, sets no `_meta` on tools, and has no
  `resources/*` handlers.
- Workflow results already come back as `structuredContent` with
  `completed | failed | suspended` (`WorkflowToolResult`), which is the data a
  View needs. `suspended` already carries `runId`, `resumeToken` and
  `request.schema`.
- `mcp` (client side) drops `_meta` from `RemoteToolDescriptor` and `Resource`
  (`packages/mcp/src/types.ts`).
- `workflow` and `state` are protocol-free (rule from ADR 0001).

### The goal

A developer using the SDK can:

1. Attach a UI to a workflow-tool, and have the host render it with the run's
   input and result.
2. Let the UI **drive** workflows: answer `needs_input`, resume, start other
   workflows, refresh.
3. Manage UIs as server assets (registration, versioning, CSP, lifecycle),
   without having to write HTML for the common cases.

## Decision

### 1. Implement the wire format in `mcp-server`, with no new runtime dependency

The extension is mostly metadata: some `_meta` keys, one MIME type, and the
`resources/list` and `resources/read` handlers. We write that ourselves on top
of the low-level `Server` we already use.

- `@modelcontextprotocol/ext-apps@2.x` requires the split SDK v2
  (`@modelcontextprotocol/server@^2`). Adopting it would force an SDK migration,
  which deserves its own ADR.
- `ext-apps@1.7.x` accepts `@modelcontextprotocol/sdk@^1.29`. Its `./server`
  helpers target the high-level `McpServer`, and we use `Server` +
  `setRequestHandler`, so they don't fit as they are. *(Verify the helpers' API
  names before closing this point.)*
- `ext-apps` is still useful as a **dev/build dependency**: the `App` class
  (browser side) for the built-in View, and `AppBridge` for an end-to-end test
  host.

`core`, `workflow` and `state` stay unaware of UI. UI configuration lives in
`mcp-server`.

### 2. Public API (in `mcp-server`)

```ts
// UI resources are server assets, registered once.
interface UiResource {
  uri: `ui://${string}`;
  html: string | (() => Promise<string>);   // static template; data arrives through tool-result
  csp?: { connectDomains?: string[]; resourceDomains?: string[]; frameDomains?: string[]; baseUriDomains?: string[] };
  permissions?: { camera?: {}; microphone?: {}; geolocation?: {}; clipboardWrite?: {} };
  prefersBorder?: boolean;
  domain?: string;
}

interface WorkflowToolOptions {
  mode?: InputMode;                 // gains "ui" (see §3)
  description?: string;
  ui?: {
    resource: string | UiResource | "builtin:run-view";
    visibility?: ("model" | "app")[];   // ["app"] = workflow callable only by the UI
  };
}

interface McpWorkflowServerOptions {
  // …
  uiResources?: UiResource[];
  /** App-only tools for the UI to manage runs (§4). Default: on whenever some workflow has a UI. */
  runTools?: boolean;
}
```

How the server behaves:

- `capabilities.resources = {}` when there is at least one `UiResource`.
- `tools/list` adds `_meta.ui` **only when the client declared the extension**.
  Otherwise the tool comes out exactly as it does today. Text fallback is
  always present, since `content[].text` already exists.
- `resources/list` lists the `ui://` resources. `resources/read` returns them
  with `mimeType` and `_meta.ui`.
- A tool with `visibility: ["app"]` is still listed, with that marking. Hiding
  it from the model is the host's job (the spec says so).

### 3. Input mode "ui": `needs_input` answered by the View

This adds a Mode C next to A (elicitation) and B (suspend) from ADR 0001.

- The run suspends (Mode B) and returns the `suspended` result as usual.
- The View receives that result through `ui/notifications/tool-result`. It
  renders a form from `request.schema` and calls `resume_workflow` through
  `tools/call`. The resume tool gets visibility `["model","app"]`.
- The result of the resume comes back to the View. A run can therefore go
  through N `needs_input` steps inside one UI without the LLM in the middle.
- Elicitation stays flat-only (primitive properties). With Mode C the View can
  accept richer schemas (arrays, nested objects). `validateInput` must accept
  that profile when the answer comes from the View.
- `"auto"` resolves in this order: `ui` (extension + UI on the workflow), then
  `elicitation`, then `suspend`.

Nothing changes in the executor. The existing checkpoint, resume and
single-use token mechanism covers it.

### 4. App-only tools for managing runs from the UI

These are registered only when at least one workflow has a UI, all with
`visibility: ["app"]`:

| Tool | Purpose |
|---|---|
| `workflow_run_status` | `{ runId }` → current status, completed steps, outputs, pending request. The View uses it to re-mount after a reload or `ui/resource-teardown`. This fills the view-state gap in the spec. |
| `workflow_run_cancel` | Cancels a suspended run (invalidates the token, discards the checkpoint). |

This requires a **run read-model**: a `RunStore` in `mcp-server` (in-memory
default, pluggable like `SuspensionStore`), fed by `onEvent`. For durable
storage it can reuse `@mcp-orchestrator/state` as the backend. Every call checks
that the `runId` belongs to the same connection/session. Otherwise any View
could read any run.

### 5. Built-in View: `builtin:run-view`

A generic UI shipped by the SDK, so a developer gets a UI without writing HTML:

- It shows the input (`tool-input`), progress, the form for `needs_input`
  (from the JSON Schema), outputs (table/JSON) and errors.
- It sends `ui/update-model-context` with a run summary, so the model knows
  what happened inside the UI.
- It is a single self-contained HTML file (inlined JS/CSS) with CSP at its
  default (no external domain). It is built with the `App` class from
  `ext-apps@1.7.x` and bundled at build time, so no runtime dependency.
- Outputs are rendered with `textContent` and never as HTML (XSS).

Custom UIs use the same contract: `structuredContent` + `resume_workflow` +
`workflow_run_*`. The SDK documents the contract and offers a small optional
browser helper (`@mcp-orchestrator/app`) wrapping `App` with typed calls.

### 6. Managing UIs (versioning and lifecycle)

- **Versioning:** hosts can prefetch and cache `ui://` resources. The server
  adds a content hash to the URI (`ui://srv/run-view?v=<hash>`) or emits
  `notifications/resources/list_changed` + `tools/list_changed` when a
  template changes.
- **Templates generated by a workflow:** **not** supported in the first
  version. A workflow step that produces HTML per run goes against the spec's
  "static template + dynamic data" model, breaks caching, and turns workflow
  output into executable code inside the host. A developer who needs variation
  should parameterize the template through `structuredContent`.
- **Teardown:** the built-in View answers `ui/resource-teardown` after it
  persists nothing locally. State lives in the `RunStore`.

## Implementation plan

| Phase | Delivers | Main files |
|---|---|---|
| 0. Spike (½ day) | Confirm that `@modelcontextprotocol/sdk@1.32` keeps `capabilities.extensions` in `getClientCapabilities()` (it may strip it in Zod parsing), and that `_meta` on `Tool` / `resources/read` survives the schemas. If not, read the raw `initialize` or upgrade the minor version. | `mcp-server/src/server.ts` |
| 1. Static UI per workflow | `UiResource`, `resources/*` handlers, `_meta.ui` on tools, capability gating, `visibility` | `mcp-server/src/ui.ts` (new), `server.ts`, tests |
| 2. Mode C | `mode: "ui"`, resume with `app` visibility, `"auto"` order, rich schema validation | `server.ts`, `input-schema.ts` |
| 3. Run management | `RunStore`, `workflow_run_status` / `workflow_run_cancel`, session ownership check | `mcp-server/src/run-store.ts` (new) |
| 4. Built-in View | `builtin:run-view` bundled; example `examples/src/ui-workflow.ts` | `packages/mcp-server/ui/` (new), build script |
| 5. Client side (optional) | `mcp` keeps `_meta` on `RemoteToolDescriptor`/`Resource` and `readResource` returns `_meta` | `packages/mcp/src/types.ts`, `client.ts` |
| 6. Docs | `docs/mcp-features.md` (support matrix), `docs/mcp-apps.md` (View contract) | `docs/` |

**Testing:**

- Unit tests with `InMemoryTransport`: one client that declares the extension
  and one that doesn't (asserting `_meta` present/absent), `resources/read`
  (MIME, CSP), a Mode C round trip (call → suspended → resume through the
  "View" → completed), and the ownership check on `workflow_run_status`.
- E2E (optional, CI): `ext-apps` `basic-host` + Playwright, rendering
  `builtin:run-view` and filling in the form.

## Alternatives considered

| Alternative | Pros | Cons | Verdict |
|---|---|---|---|
| **A. MCP Apps native (this ADR)** | Official, Stable standard; multi-host (Claude, ChatGPT, VS Code, Goose); reuses `structuredContent` and resume | The host decides rendering and caching; View state isn't specified | **Adopted** |
| **B. Elicitation only (today)** | Zero work; already implemented | Flat forms, no rich output, no UI-driven flow | Kept as a fallback |
| **C. Elicitation `mode: "url"` + our own web app** | Full freedom (heavy UIs, long runs, auth of its own); works in clients without Apps | We host and secure a web app; leaves the chat; token in a URL | Optional extension (phase 7) for heavy UIs |
| **D. MCP-UI (`@mcp-ui/server`, `UIResource` embedded in the result)** | Supports legacy hosts | Superseded by MCP Apps, which it was merged into | No |
| **E. OpenAI Apps SDK (`text/html+skybridge`, `window.openai`)** | ChatGPT-specific features | ChatGPT only; OpenAI itself recommends MCP Apps first | No, at most extra `openai/*` metadata later |
| **F. A2UI (Google, declarative JSON, native rendering)** | No executable code; native look and feel; A2UI 1.0 stable | Not an MCP extension; host support is limited to Google surfaces | Not now. `builtin:run-view` already follows the same "UI from data" idea. Revisit if MCP hosts adopt it (Google has published A2UI inside MCP Apps). |
| **G. AG-UI (CopilotKit)** | State sync for apps of your own | It's an agent↔frontend transport, not MCP; the SDK is an MCP server | Out of scope |
| **H. Migrate to SDK v2 + `ext-apps@2` helpers** | Official helpers, less code of our own | Migrating the whole server layer at the same time; the v2 ecosystem is younger | Separate ADR; the wire format doesn't change between ext-apps 1.x and 2.x, so this ADR doesn't block it |

## Consequences and risks

- **Security:** calls from the View carry the same authority as calls from the
  model. Hosts MAY require approval, but we can't count on it. So:
  `workflow_run_*` is limited to the session's own runs, the `resumeToken`
  stays single-use, and the built-in View doesn't render HTML from outputs.
  Declared CSP should be minimal and audited (log it on `resources/read`).
- **Uneven host support:** a host may render the UI and ignore `visibility` or
  `ui/update-model-context`. The text fallback and Modes A/B stay functional
  without a UI.
- **Spec in motion:** the flat `_meta["ui/resourceUri"]` form is deprecated, and
  a `draft` revision exists. Centralize the constants in `ui.ts` and pin
  `protocolVersion: "2026-01-26"`.
- **New state:** `RunStore` is one more store to make durable in production,
  as with `CheckpointStore` and `SuspensionStore`.

## Out of scope

- HTML generated by a workflow at runtime (see §6).
- Proxying another downstream MCP server's UI through the orchestrator. The
  spec requires `resourceUri` to exist on the same server. It's doable by
  proxying `resources/read` and the app's `tools/call`, but it's a separate
  decision.
- Acting as an MCP Apps *host* (rendering iframes).

## References

- Spec 2026-01-26: https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx
- SEP-1865: https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp
- ext-apps SDK: https://github.com/modelcontextprotocol/ext-apps · API: https://apps.extensions.modelcontextprotocol.io/api/documents/Overview.html
- MCP Apps in ChatGPT: https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt
- A2UI + MCP Apps: https://developers.googleblog.com/en/a2ui-and-mcp-apps/
- A2UI ecosystem comparison: https://a2ui.org/introduction/agent-ui-ecosystem/
