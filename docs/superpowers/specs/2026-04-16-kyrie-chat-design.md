# Kyrie Desktop Chat Design

## Goal

Build a local Codex-backed chat application with a React + Vite frontend and a Node backend. The app should support chatting through the locally installed `codex` CLI first, stopping an in-flight response, clearing the current conversation, and showing actionable error states.

## Product Summary

The user wants a browser-based chat page that can reuse the intent of the existing `config.codex-cli.yaml` file and call local Codex for chat first, without depending on DeerFlow at runtime. The solution should keep model configuration on the server side, bridge the local `codex` executable, and provide a clean local-tool UI rather than a generic SaaS marketing aesthetic.

## Constraints

- The existing `config.codex-cli.yaml` remains a reference source, not the runtime config.
- Runtime model access must happen through a local backend, not directly from the browser.
- The first runnable version must use the locally installed `codex` CLI as the chat engine.
- The implementation should work in the current Node environment.
- The UI should incorporate guidance from `ui-ux-pro-max`.
- UI icons and visual references should prefer the local Galaxy repository before external sources.

## Non-Goals

- No multi-session history in the first version.
- No authentication UI.
- No pure frontend model calls from the browser.
- No dark mode in the first version.
- No dependency on DeerFlow internals at runtime.
- No direct OpenAI API key flow in the first version.

## Architecture

### Overview

The application uses a split architecture:

- `web/` contains a React + Vite single-page app.
- `server/` contains a Node service that reads runtime config and bridges the local `codex` CLI.
- `config.codex-cli.yaml` stays as the model reference source.
- `config.local.yaml` becomes the backend-readable runtime config.

### Why This Structure

This keeps provider configuration on the server, which is required for safe local model usage. It also keeps the frontend focused on chat interaction and rendering instead of local process management or provider wiring.

## Configuration Design

### Reference Config

The existing `config.codex-cli.yaml` is treated as an input document that describes the desired model identity:

- `name`
- `display_name`
- `model`

The `use: deerflow.models.openai_codex_provider:CodexChatModel` field is not executed directly because the current environment does not include DeerFlow.

### Runtime Config

Add a new `config.local.yaml` that the backend reads directly. Expected fields:

```yaml
provider: codex_cli
model: gpt-5.4
displayName: GPT-5.4 (Codex CLI)
codexBin: codex
authMode: codex_auth_json
authFile: ~/.codex/auth.json
workdir: .
sandbox: read-only
systemPrompt: null
```

### Mapping Rule

On startup, the backend loads `config.local.yaml`. A setup utility also reads `config.codex-cli.yaml` to seed defaults for `model` and `displayName`, but the runtime path depends on the simplified server config plus the local `codex` binary and Codex auth file.

### Runtime Command Shape

The backend should construct a non-interactive Codex command equivalent to:

```bash
codex exec \
  --json \
  --skip-git-repo-check \
  --sandbox read-only \
  --cd <workdir> \
  -m <model> \
  -
```

The prompt body is written to stdin and contains the current conversation transcript plus any configured system prompt.

## Backend Design

### Responsibilities

The backend is responsible for:

- Reading and validating runtime config
- Checking whether the `codex` binary exists on `PATH` or at the configured path
- Checking whether the Codex auth file exists
- Exposing health and config metadata endpoints
- Spawning `codex exec --json` as a child process
- Parsing JSONL events from Codex stdout
- Forwarding normalized events to the frontend
- Aborting the Codex child process when the client disconnects

### Proposed Endpoints

#### `GET /api/health`

Returns service status, config validity, whether `codex` is available, and whether the auth file exists.

#### `GET /api/config`

Returns frontend-safe metadata only:

- `model`
- `displayName`
- `provider`
- `ready`
- `transport`

#### `POST /api/chat`

Accepts:

```json
{
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

Returns an NDJSON streaming response with content type `application/x-ndjson`.

Normalized events:

```json
{"type":"status","phase":"starting"}
{"type":"status","phase":"running"}
{"type":"assistant_delta","delta":"partial text"}
{"type":"assistant_final","text":"final reply"}
{"type":"error","message":"human-readable error"}
{"type":"done"}
```

The backend should translate Codex JSONL events into this smaller protocol. If Codex only yields a final assistant message and no token deltas, the backend may emit `assistant_final` without any prior `assistant_delta` frames.

### Streaming Protocol Decision

Use NDJSON over chunked HTTP, not SSE. The chat request needs a POST body with the full conversation, and the frontend can parse newline-delimited events with `fetch` plus `ReadableStream`. `Stop` is implemented by aborting the fetch request, which also terminates the backend child process.

### Error Handling

The backend must return clear messages for:

- Missing `config.local.yaml`
- Invalid YAML
- Missing required fields
- Missing `codex` binary
- Missing Codex auth file
- Codex process startup failure
- Unknown or malformed Codex JSONL events
- User-aborted stream

Errors should be normalized into concise frontend-safe messages.

## Frontend Design

### Core Features

The first implementation must include:

- Message list with user and assistant bubbles
- Multi-line text input
- Send action
- Stop action for streaming
- Clear conversation action
- Status indicator (`Idle`, `Streaming`, `Error`)
- Inline error display

### Interaction Rules

- When the user sends a message, append the user message immediately.
- Create an empty assistant message placeholder before the stream begins.
- Append any `assistant_delta` text into that placeholder.
- Replace or finalize that placeholder when `assistant_final` arrives.
- Disable send while streaming.
- Enable stop only while streaming.
- Keep partial assistant output if the user stops generation.
- Clear only resets the current in-memory conversation.
- The UI must also work when the backend emits only a final assistant message and no intermediate text deltas.

## Visual Direction

### Style

The UI should follow an `editorial tool` direction:

- light theme by default
- strong readability
- restrained accent usage
- subtle layered surfaces instead of heavy glassmorphism

### Typography

- Headings: `Newsreader`
- Body and UI text: `Roboto`

### Color System

- Light neutral background
- Dark readable text
- Cool blue primary accent
- Restrained orange only for selective emphasis if needed
- Semantic tokens for surface, border, text, accent, error, and muted states

### Layout

- Header area with title, model/status info, and clear action
- Main scrollable chat region
- Bottom composer with textarea and action buttons
- Comfortable desktop width with mobile-safe collapse

### Motion

- Small fade/slide transitions only
- Press feedback on buttons
- Respect `prefers-reduced-motion`

### Icon Strategy

- Prefer local Galaxy repository as the first source of icon or visual reference material
- Use simple inline SVG icons when Galaxy does not provide a directly reusable asset
- No emoji-based UI icons

## File Structure

Expected top-level project shape:

- `web/`
- `server/`
- `docs/superpowers/specs/`
- `config.codex-cli.yaml`
- `config.local.yaml`

Likely frontend files:

- `web/src/App.tsx`
- `web/src/components/ChatHeader.tsx`
- `web/src/components/MessageList.tsx`
- `web/src/components/Composer.tsx`
- `web/src/styles.css`

Likely backend files:

- `server/src/index.ts`
- `server/src/config.ts`
- `server/src/routes/chat.ts`
- `server/src/codex.ts`
- `server/src/protocol.ts`
- `server/src/process.ts`

## Runtime And Startup Flow

Use a root workspace layout so the project can start from one command:

- root `package.json` with workspaces for `web` and `server`
- `npm run dev` starts both frontend and backend concurrently
- frontend runs on `5173`
- backend runs on `8787`
- Vite proxies `/api/*` to `http://localhost:8787`

This avoids CORS work in the first version and gives a single development entrypoint.

## Testing Strategy

### Backend

- Config parsing and validation tests
- Codex command builder tests
- Codex JSONL parsing tests
- Health endpoint tests
- Chat endpoint tests for invalid config and basic success path
- Stream abort behavior tests
- Event normalization tests for final-only replies and delta-plus-final replies

### Frontend

- Component tests for send, stop, clear, and error state transitions
- Rendering tests for streaming assistant updates
- Rendering tests for final-only assistant completion without deltas

### Manual Verification

- Start app locally
- Confirm config error state with missing Codex auth file
- Confirm config error state with missing `codex` binary path override
- Confirm successful message send
- Confirm stop preserves partial output
- Confirm clear resets current conversation
- Confirm responsive layout at small and desktop widths

## Delivery Sequence

1. Scaffold root workspace, frontend, and backend startup scripts
2. Write config loader tests and implement runtime config parsing
3. Write Codex command builder and JSONL parser tests
4. Implement backend health and config endpoints
5. Implement Codex process bridge and NDJSON normalization
6. Build frontend chat UI around the normalized event protocol
7. Wire frontend stop and clear behavior to the backend stream lifecycle
8. Run automated tests
9. Run local verification

## Risks And Mitigations

- Risk: runtime config drifts from reference config
  Mitigation: keep runtime config intentionally small and document the mapping clearly.

- Risk: Codex CLI event shape changes over time
  Mitigation: isolate Codex JSONL parsing and normalize only a small supported subset of events.

- Risk: Codex CLI emits warnings or logs outside the normalized protocol
  Mitigation: read stdout and stderr separately; parse only stdout as JSONL and treat stderr as diagnostics.

- Risk: default Vite styling produces generic UI
  Mitigation: define explicit typography, spacing, and tokenized colors from the start.

## Open Questions Resolved

- Architecture: approved as frontend page plus local backend
- Scope: approved as practical single-session chat with streaming, stop, clear, and errors
- Frontend stack: approved as React + Vite
- Config strategy: approved as reference-plus-runtime mapping
- Provider priority: approved as local Codex CLI first
- Visual direction: approved with `ui-ux-pro-max` influence
- Icon source: approved with Galaxy-first preference
