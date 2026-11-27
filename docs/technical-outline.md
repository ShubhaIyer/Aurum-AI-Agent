# Technical Outline

This outline is intentionally high-level. Stack decisions and remaining open items are listed near the end. Everything here is planned, not implemented.

## Responsibilities

**Client (PWA)**
- Render the single chat screen: message list, input, loading, error, and retry.
- Allow one in-flight message at a time.
- Generate the client-side message ID (see Retry) and send it with each message.
- Provide the web app manifest and cache the app shell for offline opening.
- Never hold or see AI credentials.

**Server**
- Expose an API to load the conversation and send a message.
- Own the AI credentials; call the AI provider only through the agent interface.
- Validate requests, persist messages, and deduplicate retried sends by message ID.
- Return clear errors for provider failures, timeouts, and invalid input.

**Storage**
- Durably persist the one conversation and its messages so it survives reopening the app.
- The server's store is the source of truth. Whether the client also keeps a local copy for offline viewing is an open detail, not a requirement for the first feature beyond the acceptance criteria.

**AI provider**
- Generates the reply text for the supplied conversation history. Reached only from the server.

## Data (minimal)

**Conversation**
- `id`: stable, unique, never reused.
- `createdAt`.

**Message**
- `id`: stable, unique; assigned by the client for user messages so retries are idempotent, by the server for agent replies.
- `conversationId`: references the conversation.
- `role`: `user` or `agent`.
- `content`: text.
- `createdAt`.

Only one conversation exists in the first feature, but IDs are stored so more can be supported later without reshaping messages. No other fields are required.

## Message flow

1. The user submits text. The client creates a user message with a new `id` and shows it in the list as pending.
2. The client sends `{conversationId, message id, content}` to the server. Loading state is shown.
3. The server stores the user message (if that `id` is not already stored) and calls the agent interface with the conversation history.
4. The agent interface returns reply text. The server stores it as an agent message with its own `id` and returns it.
5. The client appends the reply and clears the loading state.

## Errors and retry

- If the request fails (offline, timeout, provider error), the client shows an error and a retry action; the user's message stays in the conversation, marked as not answered.
- Retry resends the **same** message `id`. The server treats an already-stored `id` as the same message: it does not store a second user message, and it returns the existing reply if one was already produced, otherwise it generates one.
- Offline: the client reports that a connection is required instead of sending.
- Input is blocked for new messages while one is in flight or unresolved.

## AI credentials

Credentials live only in server-side configuration, are never sent to the client, never appear in client bundles, responses, logs, or the repository, and are not committed. The client calls the server, never the AI provider directly.

## PWA, app shell, and offline

- A web app manifest (name, icons, start URL, display mode) makes the app installable. Installability generally requires a secure origin (HTTPS), which constrains hosting but does not choose it.
- A service worker caches the static app shell so the app opens offline.
- API calls for sending messages are not served from cache and are not answered offline; offline sends fail with the error/retry behavior above.

## Single server-side agent interface

One server-side interface is the only place the server asks for a reply. Conceptually: given a conversation ID and its message history, return the reply text for one user message. The chat endpoint depends only on this interface, so the provider behind it (OpenAI for now) can change and future capabilities can be added behind it without changing the client contract or message IDs. No plugin system, tool definitions, or multi-step behavior are defined now.

## Stack decisions

Chosen in Step 2 (decisions only; nothing is implemented):

| Area | Decision |
| --- | --- |
| Frontend | Vite + React + TypeScript, built as a PWA |
| Server | Hono (TypeScript) API |
| Hosting | Vercel (HTTPS by default, satisfying the secure-origin need for installability) |
| Database | Postgres via Neon |
| AI provider | OpenAI API, called only from the server |
| Authentication | Anonymous device ID, no accounts |

**Authentication detail.** The server issues a random, unguessable device ID on first use; the client stores it and sends it with each request. The one conversation is owned by that ID, and the server rejects requests for conversations the ID does not own. Known limitation: clearing site data or switching device starts a new empty conversation, and the old one is not recoverable. Real accounts are a future decision.

**AI provider detail.** The specific OpenAI model is not chosen. It is a server-side configuration value, never exposed in the UI and never chosen by the user. The agent interface stays provider-neutral so the provider can change later.

## Still deferred

- Specific OpenAI model
- Exact Vercel runtime/function configuration for Hono
- Whether the client keeps a local copy of the conversation for offline viewing
- Real accounts and cross-device conversations

Related: [README](../README.md), [product brief](product-brief.md), [acceptance criteria](acceptance-criteria.md).
