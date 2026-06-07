# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **reverse-engineered / decompiled** version of Anthropic's official Claude Code CLI tool. The goal is to restore core functionality while trimming secondary capabilities. Many modules are stubbed or feature-flagged off. The codebase originally had ~1341 tsc errors from decompilation (mostly `unknown`/`never`/`{}` types); systematic fixes have brought this down to ~294. These remaining errors do **not** block Bun runtime execution — see `RECORD.md` for the history of fixes and `TODO.md` for outstanding work.

## Commands

```bash
# Install dependencies
bun install

# Dev mode (direct execution via Bun)
bun run dev
# equivalent to: bun run src/entrypoints/cli.tsx

# Pipe mode
echo "say hello" | bun run src/entrypoints/cli.tsx -p

# Build (outputs dist/cli.js, ~25MB single-file bundle)
bun run build

# Lint / format (Biome)
bun run lint
bun run lint:fix
bun run format

# Tests (Bun's built-in test runner)
bun test

# Find unused exports/files/deps (knip)
bun run check:unused

# Repo health check
bun run health

# Local Mintlify docs preview (reads mint.json + docs/)
bun run docs:dev
```

- **Linter**: Biome (`biome.json`). Recommended rules are mostly on, but many style/suspicious rules are turned **off** specifically to avoid huge diffs in decompiled code (`noExplicitAny`, `noNonNullAssertion`, `useConst`, `noConsole`, etc.). Run `bun run lint` before committing — a git hook also enforces this (see below).
- **Formatter**: Biome, 2-space indent, 80-char line width, enabled but used sparingly to limit diff noise on decompiled files.
- **Tests**: `bun test` runs Bun's native test runner. Test coverage is currently minimal (`src/utils/__tests__/*.test.ts`) — don't assume broad coverage exists.
- **Git hooks**: `bun install` runs `prepare`, which sets `core.hooksPath` to `.githooks/`. The `pre-commit` hook runs `biome lint` on staged `src/**/*.{ts,tsx,js,jsx}` files and blocks the commit on lint errors (bypass with `--no-verify` only if you know what you're doing).
- **CI**: `.github/workflows/ci.yml` runs on push/PR to `main`/`feature/*` — installs deps, lints, tests, and builds on `ubuntu-latest` with Bun.

## Architecture

### Runtime & Build

- **Runtime**: Bun (not Node.js). All imports, builds, and execution use Bun APIs.
- **Build**: `build.ts` drives `bun build src/entrypoints/cli.tsx --outdir dist --target bun` — produces a single-file bundle (`dist/cli.js`, ~25MB), then strips sourcemaps via `scripts/remove-sourcemaps.mjs`.
- **Module system**: ESM (`"type": "module"`), TSX with `react-jsx` transform.
- **Monorepo**: Bun workspaces — internal packages live in `packages/` and `packages/@ant/*`, resolved via `workspace:*`. The root `package.json` has **no runtime `dependencies`** — everything is in `devDependencies` (this is how the original was structured; don't "fix" it).

### Entry & Bootstrap

1. **`src/entrypoints/cli.tsx`** — True entrypoint. Injects runtime polyfills at the top:
   - `feature()` always returns `false` (all feature flags disabled, skipping unimplemented branches).
   - `globalThis.MACRO` — simulates build-time macro injection (VERSION, BUILD_TIME, etc.).
   - `BUILD_TARGET`, `BUILD_ENV`, `INTERFACE_TYPE` globals.
2. **`src/main.tsx`** (~4700 lines) — Commander.js CLI definition. Parses args/flags, registers all subcommands, initializes services (auth, analytics, policy), then launches the REPL or runs in pipe mode (`-p`).
3. **`src/entrypoints/init.ts`** — One-time initialization (telemetry, config, trust dialog).

### Core Loop

- **`src/query.ts`** — The main API query function. Sends messages to the Claude API, handles streaming responses, processes tool calls, and manages the conversation turn loop.
- **`src/QueryEngine.ts`** — Higher-level orchestrator wrapping `query()`. Manages conversation state, compaction, file history snapshots, attribution, and turn-level bookkeeping. Used by the REPL screen.
- **`src/screens/REPL.tsx`** — The interactive REPL screen (React/Ink component). Handles user input, message display, tool permission prompts, and keyboard shortcuts.
- **`src/Task.ts`** / **`src/tasks/`** — Background/agent task abstractions (`LocalAgentTask`, `LocalShellTask`, `LocalWorkflowTask`, `RemoteAgentTask`, `DreamTask`, `InProcessTeammateTask`, `MonitorMcpTask`, etc.) used by sub-agents, workflows, and scheduled jobs.

### API Layer

- **`src/services/api/claude.ts`** — Core API client. Builds request params (system prompt, messages, tools, betas), calls the Anthropic SDK streaming endpoint, and processes `BetaRawMessageStreamEvent` events.
- Supports multiple providers: Anthropic direct, AWS Bedrock, Google Vertex, Azure, Foundry.
- Provider selection in `src/utils/model/providers.ts`.

### Tool System

- **`src/Tool.ts`** — Tool interface definition (`Tool` type) and utilities (`findToolByName`, `toolMatchesName`).
- **`src/tools.ts`** — Tool registry. Assembles the tool list. Many tools are conditionally loaded via `feature()` flags (always `false` here, so dead) or `process.env.USER_TYPE === 'ant'` checks (Anthropic-internal-only tools like `REPLTool`, `SuggestBackgroundPRTool`).
- **`src/tools/<ToolName>/`** — Each tool in its own directory, e.g. `BashTool`, `FileEditTool`, `FileReadTool`, `FileWriteTool`, `GlobTool`, `GrepTool`, `AgentTool`, `TodoWriteTool`, `TaskCreateTool`/`TaskGetTool`/`TaskListTool`, `WebFetchTool`, `WebSearchTool`, `MCPTool`, `SkillTool`, `EnterPlanModeTool`/`ExitPlanModeTool`, etc. (60+ tool directories total).
- Tools define: `name`, `description`, `inputSchema` (JSON Schema), `call()` (execution), and optionally a React component for rendering results in the REPL.

### UI Layer (Ink)

- **`src/ink.ts`** — Ink render wrapper with ThemeProvider injection.
- **`src/ink/`** — Custom Ink framework (forked/internal): custom reconciler, hooks (`useInput`, `useTerminalSize`, `useSearchHighlight`), virtual list rendering.
- **`src/components/`** — React components rendered in terminal via Ink. Key ones:
  - `App.tsx` — Root provider (AppState, Stats, FpsMetrics).
  - `Messages.tsx` / `MessageRow.tsx` — Conversation message rendering.
  - `PromptInput/` — User input handling.
  - `permissions/` — Tool permission approval UI.
- Components use React Compiler runtime (`react/compiler-runtime`) — decompiled output has `_c()` memoization calls throughout. This is normal; don't try to "clean it up."

### State Management

- **`src/state/AppState.tsx`** — Central app state type and context provider. Contains messages, tools, permissions, MCP connections, etc.
- **`src/state/store.ts`** — Zustand-style store for AppState.
- **`src/bootstrap/state.ts`** — Module-level singletons for session-global state (session ID, CWD, project root, token counts).

### Context & System Prompt

- **`src/context.ts`** — Builds system/user context for the API call (git status, date, CLAUDE.md contents, memory files).
- **`src/utils/claudemd.ts`** — Discovers and loads CLAUDE.md files from project hierarchy.

### Commands & Slash Commands

- **`src/commands.ts`** — Registry of in-REPL slash commands.
- **`src/commands/<name>/`** — Individual command implementations (100+), e.g. `agents`, `bridge`, `compact`, `config`, `mcp`, `model`, `permissions`, `plan`, `resume`, `review`, `session`, `skills`, `statusline.tsx`, `theme`, `vim`, `workflows`. Some are simple `.ts`/`.tsx` files, others are directories with their own submodules.

### Higher-Level Services (`src/services/`)

Notable subsystems beyond the core API client:
- `compact/`, `contextCollapse/`, `extractMemories/`, `SessionMemory/` — conversation compaction & long-term memory.
- `mcp/`, `oauth/`, `mcpServerApproval.tsx` — MCP server integration & auth.
- `lsp/` — Language Server Protocol client (mostly removed/stubbed per the table below).
- `analytics/`, `plugins/`, `skillSearch/`, `tips/`, `toolUseSummary/` — secondary features, several are empty/stub implementations.
- `settingsSync/`, `remoteManagedSettings/`, `teamMemorySync/` — settings synchronization across machines/teams.

### Other Notable Top-Level Subsystems (`src/`)

| Directory | Purpose |
|-----------|---------|
| `bridge/` | "Bridge" remote-control protocol between CLI and companion apps/devices |
| `coordinator/` | Multi-agent coordinator mode (`coordinatorMode.ts`, `workerAgent.ts`) — gated by feature flags |
| `daemon/` | Background daemon process & worker registry |
| `remote/`, `ssh/` | Remote/SSH session management (`RemoteSessionManager`, `SessionsWebSocket`) |
| `server/` | Headless/direct-connect server backends |
| `tasks/`, `jobs/` | Background task & job execution/classification |
| `memdir/`, `migrations/` | On-disk memory storage and one-time settings migrations |
| `skills/`, `plugins/`, `outputStyles/` | Skill/plugin/output-style loading (bundled + user-defined) |
| `keybindings/`, `vim/` | Keybinding resolution and Vim-mode motions/operators |
| `buddy/`, `moreright/`, `proactive/` | Misc UI/companion features, several behind feature flags |
| `assistant/` | Session discovery/history for the "assistant" chooser UI |
| `native-ts/` | Pure-TS reimplementations of native modules (`yoga-layout`, `file-index`) |
| `environment-runner/`, `self-hosted-runner/`, `upstreamproxy/` | Execution environment & proxy infrastructure |

### Feature Flag System

All `feature('FLAG_NAME')` calls come from `bun:bundle` (a build-time API). In this decompiled version, `feature()` is polyfilled to always return `false` in `cli.tsx`. This means all Anthropic-internal features (COORDINATOR_MODE, KAIROS, PROACTIVE, AGENT_TRIGGERS, MONITOR_TOOL, etc.) are disabled, and any code behind them is dead in this build.

### Stubbed/Deleted Modules

| Module | Status |
|--------|--------|
| Computer Use (`@ant/computer-use-*`, `@ant/claude-for-chrome-mcp`) | Workspace packages in `packages/@ant/`, mostly stubs (some macOS-only implementations exist for `computer-use-swift`/`computer-use-input`) |
| `*-napi` packages (`audio-capture-napi`, `image-processor-napi`, `url-handler-napi`, `modifiers-napi`) | Workspace packages in `packages/`, implemented as stubs |
| `color-diff-napi` | Fully implemented in pure TS (`packages/color-diff-napi/`, moved from `src/native-ts/color-diff/`) |
| Analytics / GrowthBook / Sentry | Empty implementations |
| Magic Docs / Voice Mode / LSP Server | Removed or stubbed (`src/voice/`, `src/services/lsp/`) |
| Plugins / Marketplace | Removed/simplified (`src/plugins/`, `src/commands/plugin/`) |
| MCP OAuth | Simplified |

### Key Type Files

- **`src/types/global.d.ts`** — Declares `MACRO`, `BUILD_TARGET`, `BUILD_ENV` and internal Anthropic-only identifiers.
- **`src/types/internal-modules.d.ts`** — Type declarations for `bun:bundle`, `bun:ffi`, `@anthropic-ai/mcpb` (declarations for packages now living in the monorepo were removed from here — see `RECORD.md` §5.5).
- **`src/types/message.ts`** — Message type hierarchy (UserMessage, AssistantMessage, SystemMessage, etc.).
- **`src/types/permissions.ts`** — Permission mode and result types.

## Documentation

- **`docs/`** + **`mint.json`** — Mintlify-based documentation site (sections: `introduction`, `agent`, `tools`, `conversation`, `context`, `extensibility`, `safety`). Preview locally with `bun run docs:dev`.
- **`RECORD.md`** — (Chinese) detailed log of the decompilation/restoration effort: what was stubbed, key fixes (type stubs, runtime polyfills, monorepo conversion), and current status.
- **`TODO.md`** — (Chinese) checklist of remaining package/engineering work.

## Working with This Codebase

- **Don't try to fix all tsc errors** — they're from decompilation and don't affect runtime.
- **`feature()` is always `false`** — any code behind a feature flag is dead code in this build.
- **React Compiler output** — Components have decompiled memoization boilerplate (`const $ = _c(N)`). This is normal.
- **`bun:bundle` import** — In `src/main.tsx` and other files, `import { feature } from 'bun:bundle'` works at build time. At dev-time, the polyfill in `cli.tsx` provides it.
- **`src/` path alias** — tsconfig maps `src/*` to `./src/*`. Imports like `import { ... } from 'src/utils/...'` are valid.
- **`process.env.USER_TYPE === 'ant'` gates** — guard Anthropic-internal-only tools/commands; treat code behind them as inactive in this build, same as `feature()` flags.
- **Lint before committing** — the pre-commit hook runs Biome on staged files and will block commits with lint errors.
