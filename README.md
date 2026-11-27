# Aurum AI Agent

Aurum AI Agent is an installable Progressive Web App (PWA) for chatting with an AI agent.

## Status

**Planning only.** This repository currently contains documentation. No application code exists yet, so nothing described below is implemented or verified.

## First feature (planned)

One text-chat screen with one persistent conversation:

- The user sends one message at a time and receives an AI reply.
- The conversation is saved and can be continued after reopening the app.
- The app shell opens offline; AI replies require a network connection.
- Loading, error, and retry states are handled, and a retry never creates a duplicate user message.
- The AI is reached through a single server-side agent interface; AI credentials never reach the client.

## Explicitly out of scope for the first feature

Agent tools, autonomous actions, multi-step execution, long-term memory beyond the saved conversation, multiple conversations, file uploads, voice, image input, model selection in the UI, and offline AI replies.

## Chosen stack (decided, not yet built)

Vite + React + TypeScript PWA; Hono API; Vercel hosting; Neon Postgres; OpenAI API (server-side only); anonymous device ID for identity. The specific OpenAI model is not yet chosen. Details and open items are in the technical outline.

## Documents

- [Product brief](docs/product-brief.md): goal, user journey, scope, and the boundary for future capabilities.
- [Technical outline](docs/technical-outline.md): responsibilities, data model, message flow, PWA behavior, agent interface, deferred decisions.
- [Acceptance criteria](docs/acceptance-criteria.md): testable targets for the first feature.

## Planned vs. implemented

| Area | State |
| --- | --- |
| Documentation (this set) | Written |
| Stack decisions | Recorded in the technical outline |
| PWA shell, chat UI, server, storage, AI integration | Planned, not implemented |
