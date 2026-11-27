# Product Brief

## Goal

Give a user a simple, installable app where they can talk to an AI agent in text and pick the conversation back up later.

## Intended experience

The app opens to a single chat screen showing the saved conversation. The user types a message and sends it. While the reply is pending, the screen shows a loading state. The reply appears in the conversation. If something fails, the user sees a clear error and can retry. Closing and reopening the app shows the same conversation.

## User journey (one conversation, text only)

1. The user installs the app (or opens it in a browser).
2. The chat screen opens. On first use the conversation is empty; afterwards it shows prior messages.
3. The user sends one message. They cannot send another until the current exchange finishes or fails.
4. The reply arrives, or an error with a retry action is shown.
5. The user closes the app and later reopens it. Offline, the app shell still opens; sending a message needs a connection. (Whether the saved conversation is also viewable offline is not required by this feature.)

## In scope

- Installable PWA with one text-chat screen.
- One persistent conversation, with stable conversation and message IDs.
- One message at a time; loading, error, and retry states.
- Retry without duplicating the user message.
- Offline app shell; AI replies require a connection.
- A single server-side agent interface; AI credentials kept server-side.

## Out of scope

Agent tools, autonomous actions, multi-step execution, long-term memory beyond the saved conversation, multiple conversations, file uploads, voice, image input, model selection in the UI, and offline AI replies. These are not built or specified now.

## Boundary for future advanced capabilities

Future capabilities may be added behind the single server-side agent interface (see [technical outline](technical-outline.md)) and may build on the stable conversation and message IDs. The client talks only to the server and sees only messages. Anything beyond a text reply to a text message is a separate future decision and is not designed here.

Related: [README](../README.md), [acceptance criteria](acceptance-criteria.md).
