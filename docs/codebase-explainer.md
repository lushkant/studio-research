# WordPress Studio — Codebase Explainer

A friendly tour of the major components and inner workings of WordPress Studio for anyone coming to the codebase for the first time.

---

## What is WordPress Studio?

WordPress Studio is an Electron desktop application that lets developers run local WordPress sites on their own machine. Instead of setting up a web server stack (Apache, MySQL, PHP), it uses [WordPress Playground](https://wordpress.github.io/wordpress-playground/) — a WebAssembly build of PHP — to run WordPress entirely inside a Node.js process. This is the core magic that makes Studio fast to install and cross-platform.

---

## Repository layout

```
/
├── apps/
│   ├── studio/       # Electron desktop app (main product)
│   └── cli/          # Standalone CLI (also embedded in the desktop app)
├── tools/
│   └── common/       # Shared library used by both studio and cli
├── docs/             # Design docs and guides
├── specs/            # Playwright end-to-end tests
└── scripts/          # Build & release automation
```

---

## The three-process Electron model

Electron apps always consist of multiple operating-system processes. Studio uses three:

```
┌──────────────────────────────────────────────────────────────┐
│  Main Process  (Node.js / Electron)                          │
│  apps/studio/src/index.ts                                    │
│  - Creates the BrowserWindow                                 │
│  - Registers IPC handlers (ipc-handlers.ts)                  │
│  - Manages site servers (site-server.ts)                     │
│  - Controls storage (storage/)                               │
│  - Spawns CLI child processes (modules/cli/)                 │
└────────────────────┬─────────────────────────────────────────┘
                     │ contextBridge (IPC)
┌────────────────────▼─────────────────────────────────────────┐
│  Preload Script  (sandboxed Node.js)                         │
│  apps/studio/src/preload.ts                                  │
│  - Exposes window.ipcApi and window.ipcListener to the page  │
└────────────────────┬─────────────────────────────────────────┘
                     │ window.ipcApi.*
┌────────────────────▼─────────────────────────────────────────┐
│  Renderer Process  (Chromium / React)                        │
│  apps/studio/src/renderer.ts → components/app.tsx           │
│  - React UI with TailwindCSS                                 │
│  - Redux Toolkit stores for state management                 │
│  - Calls window.ipcApi.* for everything that needs Node.js   │
└──────────────────────────────────────────────────────────────┘
```

The renderer is fully sandboxed — it has **no direct access** to Node.js APIs. Every operation that touches the filesystem, network, or operating system goes through IPC.

---

## IPC — how the UI talks to the backend

### The flow

1. The React component calls `window.ipcApi.someHandler(args)`.
2. `preload.ts` forwards this through `ipcRenderer.invoke()` to the main process.
3. The main process IPC handler in `ipc-handlers.ts` does the work and returns a result.
4. For push notifications from main → renderer (e.g. site started), `ipc-utils.ts` sends an event that the renderer subscribes to via `window.ipcListener.subscribe(channel, callback)`.

### Key files

| File | Role |
|---|---|
| `apps/studio/src/ipc-handlers.ts` | ~2 000-line file; every `ipcMain.handle()` registration lives here |
| `apps/studio/src/preload.ts` | Exposes a typed `IpcApi` object on `window.ipcApi` |
| `apps/studio/src/constants.ts` | Handler name constants shared between preload and main |
| `apps/studio/src/ipc-types.d.ts` | TypeScript declarations for `IpcHandlers` and `IpcApi` |
| `apps/studio/src/ipc-utils.ts` | Helper to push events from main → renderer |

**Rule:** All IPC handlers must be `async` and return a `Promise`.

---

## Site lifecycle — `site-server.ts`

`SiteServer` is the object that represents a running (or stopped) local WordPress site.

```
SiteServer
 ├── details        — SiteDetails (id, name, path, port, customDomain, …)
 ├── start()        — delegates to CliServerProcess.start() → CLI `site start`
 ├── stop()         — delegates to CliServerProcess.stop()  → CLI `site stop`
 ├── executeWpCli() — runs WP-CLI commands inside the site
 └── thumbnail()    — captures a screenshot for the sidebar
```

A `Map<siteId, SiteServer>` is kept in memory. When the app quits, `stopAllServers()` is called which runs `studio site stop --all` via the CLI before the process exits.

The actual PHP/WordPress runtime lives **inside the CLI process** (described below), not in the Electron main process. The main process just orchestrates it.

---

## The CLI — `apps/cli/`

The Studio CLI is a standalone Node.js application bundled with the desktop app. It is the component that actually runs WordPress using PHP-WASM (WebAssembly PHP).

```
apps/cli/
├── index.ts                    # yargs entry-point
├── commands/
│   ├── site/                   # create, start, stop, delete, list, set, status
│   ├── preview/                # preview site commands
│   └── auth/                   # WordPress.com OAuth
├── playground-server-child.ts  # spawns @wp-playground/cli to serve a site
└── php-server-child.ts         # lower-level PHP server child
```

### Two modes of operation

1. **Standalone** — a user runs `studio site start` in their terminal. Output is pretty-printed.
2. **Spawned by the desktop app** — `CliServerProcess` (main process) forks the CLI as a child process. They communicate via Node.js IPC (`process.send` / `process.on('message')`). The CLI emits JSON events; the desktop app validates them with `zod` and forwards them to the renderer as Electron IPC events.

### Why PHP in the CLI and not the main process?

WordPress Playground (PHP-WASM) runs best as an isolated Node.js process. By keeping it in the CLI child process, the main Electron process stays responsive and a crashed PHP worker doesn't kill the entire desktop app.

---

## Storage — `~/.studio/`

Studio stores data in the user's home directory, not in the Electron platform-specific app data directory.

| File | Owned by | Contents |
|---|---|---|
| `~/.studio/app.json` | Desktop app | UI prefs, sync metadata, per-site metadata, onboarding state |
| `~/.studio/cli.json` | CLI | Site list, snapshots |
| `~/.studio/shared.json` | Both | Locale setting, current user ID |

**File locking** is mandatory for every write. Each file has its own lock helpers:

- `lockAppdata()` / `unlockAppdata()` for `app.json`
- `lockCliConfig()` / `unlockCliConfig()` for `cli.json`
- `lockSharedConfig()` / `unlockSharedConfig()` for `shared.json`

Path helpers live in `tools/common/lib/well-known-paths.ts`.

### Migrations

When the data schema changes, `apps/studio/src/migrations/` contains numbered migration scripts (e.g. `02-migrate-to-split-config.ts`). They run automatically on startup via `runMigrations()`.

---

## React UI — `apps/studio/src/components/` and `hooks/`

### Top-level layout (`app.tsx`)

```
App
 ├── Onboarding  (first-run experience)
 ├── MainSidebar  (list of sites)
 ├── TopBar       (search, sync, profile)
 └── SiteContentTabs  (content area — the main panel)
      ├── ContentTabOverview
      ├── ContentTabAssistant  (AI chat)
      ├── ContentTabPreviews   (live preview sites)
      ├── ContentTabSettings
      └── ContentTabImportExport
```

### Key hooks

| Hook | What it does |
|---|---|
| `useSiteDetails` | Loads all local sites from the main process; the single source of truth for site data |
| `useAuth` | Manages the WordPress.com OAuth token and `wpcom` client instance |
| `useSiteDetails` | Subscribes to IPC events to keep site state fresh |
| `use-sync-states-progress-info` | Maps running sync operations to UI progress state |
| `useOnboarding` | Controls whether the first-run onboarding modal is shown |

---

## Redux stores — `apps/studio/src/stores/`

| Store / Slice | Contents |
|---|---|
| `chat-slice` | AI assistant message history per site |
| `sync/sync-slice` | Pull/push operation status |
| `sync/sync-operations-slice` | Active upload/download tasks |
| `sync/connected-sites` | Which WordPress.com sites are linked to local sites |
| `snapshot-slice` | Live preview site (snapshot) list |
| `onboarding-slice` | Whether onboarding has been completed |
| `beta-features-slice` | Feature flags |
| `ui-slice` | Transient UI state (Wapuu World open, etc.) |

RTK Query APIs (`wpcom-api.ts`, `installed-apps-api.ts`, `wordpress-versions-api.ts`) handle data fetching and caching from remote endpoints.

---

## WordPress.com Sync — `apps/studio/src/modules/sync/`

Sync lets you pull a live WordPress.com or Pressable site to your local machine and push changes back.

### Pull flow

1. User clicks **Pull** → Studio calls the WPcom API to trigger a backup job.
2. Studio polls until the backup `.tar.gz` is ready, then downloads it.
3. The archive is extracted into the local site directory (respecting the user's file/DB selection).
4. The site is restarted so WordPress picks up the new database.

### Push flow

1. Studio exports the local site as a `.tar.gz` archive.
2. The archive is uploaded to WPcom's import API in chunks.
3. WPcom applies the backup to the remote site.

State is tracked in Redux (`sync-slice`, `sync-operations-slice`). The IPC handlers in `ipc-handlers.ts` that handle `pullSiteFromLive`, `pushArchive`, `downloadSyncBackup`, etc. bridge the renderer to the actual sync logic.

---

## AI features — `apps/studio/src/modules/ai-agent/` and `modules/studio-code/`

### AI Assistant (chat tab)

The **Content Tab Assistant** is a conversational AI chat that helps with WordPress development questions. Messages are stored in AI sessions (`~/.studio/ai-sessions/`), one JSON file per conversation. The `chat-slice` Redux slice tracks the in-memory message history.

### Studio Code

**Studio Code** is an agentic AI that can take actions on a local site (edit files, run WP-CLI, etc.). Each "turn" spawns a new CLI child process (`studio-code-process.ts`):

```
Renderer → ipcApi.studioCodeSendMessage()
         → Main: spawnTurn() in studio-code-process.ts
         → CLI child process: runs the AI agent turn
         → Streams events back via readline/stdout
         → Main forwards events to Renderer as IPC events
```

Sessions are keyed by `siteId`. Only one active turn per site is allowed; sending a new message kills the previous child process first.

---

## Preview Sites (Snapshots) — `apps/studio/src/modules/preview-site/`

Preview sites let you share a public URL for your local site, powered by WordPress.com hosting. Internally these are called "snapshots".

- Creating a snapshot exports the site and uploads it to WordPress.com.
- The snapshot URL is shown in the **Previews** content tab.
- The CLI handles the actual export/upload steps (`apps/cli/commands/preview/`).
- The main process subscribes to a persistent `_events` CLI process that relays snapshot state changes back to Studio, keeping the snapshot list up-to-date.

---

## Custom Domains and SSL — `apps/studio/src/modules/add-site/`

Sites can be accessed via a friendly domain name (e.g. `mysite.test`) with HTTPS instead of the default `http://localhost:<port>`.

- A self-signed root CA certificate is created at first launch.
- The user is prompted to trust it in the OS keychain.
- Per-site TLS certificates are generated and stored in `~/.studio/`.
- A local proxy maps the custom domain to the site's port.

See `docs/design-docs/custom-domains-and-ssl.md` for full details.

---

## MCP (Model Context Protocol) — `apps/studio/src/modules/mcp/`

Studio can expose local site context to external AI tools (like Claude Desktop or Cursor) via an MCP server. This lets external AI editors query the local WordPress environment directly.

---

## The `tools/common/` shared library

Both the desktop app and the CLI import from `@studio/common`. This package contains:

- **`lib/`** — Utilities: `fs-utils`, `oauth`, `shared-config`, `port-finder`, `well-known-paths`, `lockfile`, `sync/`, and many more.
- **`types/`** — Shared TypeScript type definitions.
- **`translations/`** — i18n string bundles (GlotPress-generated).

The `@wordpress/i18n` package (`__()`) is used throughout for localization.

---

## Key data flow: creating a new site

To ground the above concepts in a concrete example, here is what happens when a user clicks **Add Site**:

```
1. User fills in site name & path in the renderer UI
2. Renderer calls window.ipcApi.createSite(path, config)
3. preload.ts → ipcRenderer.invoke('createSite', ...)
4. ipc-handlers.ts createSite() handler:
   a. Validates/sanitizes the path
   b. Calls createSiteViaCli() → spawns CLI `site create --path ... --name ...`
   c. CLI creates the site directory, initializes WordPress via Playground
   d. CLI sends IPC events back; Studio updates UI progress
5. On completion, Studio registers a new SiteServer in the servers Map
6. ipc-handlers.ts calls startServer() → SiteServer.start()
7. Site is now accessible at http://localhost:<port>
8. Renderer receives a site-started IPC event and updates Redux state
9. The new site appears in the sidebar
```

---

## Developer reference

| Task | Command |
|---|---|
| Start in dev mode | `npm start` |
| Run unit tests | `npm test` |
| Run e2e tests | `npm run e2e` |
| Lint & format | `npx eslint --fix <files>` |
| Type check | `npm run typecheck` |
| Build CLI | `npm run cli:build` |
| Test CLI command | `node apps/cli/dist/cli/main.mjs <command>` |
| Package app | `npm run make` |

**Remember:** Changes to the Main process (IPC handlers, site-server, etc.) require a full app restart — hot reload only covers the renderer.
