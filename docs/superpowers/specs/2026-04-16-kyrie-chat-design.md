# Kyrie Desktop Chat Design

## Goal

Build a local chat application with a React + Vite frontend and a Node backend. The app should support streaming assistant responses, stopping an in-flight response, clearing the current conversation, and showing actionable error states.

## Product Summary

The user wants a browser-based chat page that can reuse the intent of the existing `config.codex-cli.yaml` file without depending on DeerFlow or Python-only runtime classes. The solution should keep model configuration on the server side and provide a clean local-tool UI rather than a generic SaaS marketing aesthetic.

## Constraints

- The existing `config.codex-cli.yaml` remains a reference source, not the runtime config.
- Runtime model access must happen through a local backend, not directly from the browser.
- The implementation should work in the current Node environment.
- The UI should incorporate guidance from `ui-ux-pro-max`.
- UI icons and visual references should prefer the local Galaxy repository before external sources.

## Non-Goals

- No multi-session history in the first version.
- No authentication UI.
- No pure frontend model calls from the browser.
- No dark mode in the first version.
- No dependency on DeerFlow internals at runtime.

## Architecture

### Overview

The application uses a split architecture:

- `web/` contains a React + Vite single-page app.
- `server/` contains a Node service that reads runtime config and proxies model requests.
- `config.codex-cli.yaml` stays as the model reference source.
- `config.local.yaml` becomes the backend-readable runtime config.

### Why This Structure

This keeps secrets and provider configuration on the server, which is required for safe local model usage. It also keeps the frontend focused on chat interaction and rendering instead of runtime credentials or provider wiring.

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
provider: openai
model: gpt-5.4
apiKeyEnv: OPENAI_API_KEY
baseURL: null
systemPrompt: null
```

### Mapping Rule

On startup, the backend loads `config.local.yaml`. A setup utility may also read `config.codex-cli.yaml` to seed defaults for `model` and `display_name`, but the runtime path should only depend on the simplified server config.

## Backend Design

### Responsibilities

The backend is responsible for:

- Reading and validating runtime config
- Checking whether the required API key environment variable exists
- Exposing health and config metadata endpoints
- Streaming model output to the frontend
- Aborting an upstream request when the client disconnects

### Proposed Endpoints

#### `GET /api/health`

Returns service status, config validity, and whether credentials are available.

#### `GET /api/config`

Returns frontend-safe metadata only:

- `model`
- `displayName`
- `provider`
- `ready`

#### `POST /api/chat`

Accepts:

```json
{
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

Returns a streaming response that the frontend can append into the current assistant message.

### Error Handling

The backend must return clear messages for:

- Missing `config.local.yaml`
- Invalid YAML
- Missing required fields
- Missing API key env var
- Provider/network errors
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
- Append streaming text into that placeholder.
- Disable send while streaming.
- Enable stop only while streaming.
- Keep partial assistant output if the user stops generation.
- Clear only resets the current in-memory conversation.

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
- `server/src/openai.ts`

## Testing Strategy

### Backend

- Config parsing and validation tests
- Health endpoint tests
- Chat endpoint tests for invalid config and basic success path
- Stream abort behavior tests where feasible

### Frontend

- Component tests for send, stop, clear, and error state transitions
- Rendering tests for streaming assistant updates

### Manual Verification

- Start app locally
- Confirm config error state with missing API key
- Confirm successful message send
- Confirm stop preserves partial output
- Confirm clear resets current conversation
- Confirm responsive layout at small and desktop widths

## Delivery Sequence

1. Scaffold frontend and backend workspaces
2. Add runtime config format and loader
3. Implement backend health and config endpoints
4. Implement streaming chat endpoint
5. Build frontend chat UI
6. Wire frontend to backend stream handling
7. Add tests
8. Run local verification

## Risks And Mitigations

- Risk: runtime config drifts from reference config
  Mitigation: keep runtime config intentionally small and document the mapping clearly.

- Risk: streaming implementation becomes tightly coupled to one provider API
  Mitigation: isolate provider logic in a dedicated backend module.

- Risk: default Vite styling produces generic UI
  Mitigation: define explicit typography, spacing, and tokenized colors from the start.

## Open Questions Resolved

- Architecture: approved as frontend page plus local backend
- Scope: approved as practical single-session chat with streaming, stop, clear, and errors
- Frontend stack: approved as React + Vite
- Config strategy: approved as reference-plus-runtime mapping
- Visual direction: approved with `ui-ux-pro-max` influence
- Icon source: approved with Galaxy-first preference
