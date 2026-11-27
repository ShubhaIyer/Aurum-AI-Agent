# Acceptance Criteria

These are targets for the first feature, written to be testable. They are not results; none has been run or passed. See [technical outline](technical-outline.md) and [product brief](product-brief.md).

## Installation
- AC-1: A valid web app manifest is served and the browser offers installation (on a secure origin).
- AC-2: The installed app launches into the chat screen.

## Chat
- AC-3: Submitting non-empty text adds the user message to the conversation and produces one agent reply.
- AC-4: Empty or whitespace-only input is not sent.
- AC-5: Only one message can be in flight; a second send is blocked until the first succeeds or fails.
- AC-6: User and agent messages are distinguishable and ordered by time.

## Loading state
- AC-7: From send until reply or failure, a visible loading indicator is shown and sending is disabled.

## Errors and retry
- AC-8: When the AI call fails (simulated provider error or timeout), an error and a retry action are shown and the user message remains.
- AC-9: Activating retry reuses the original message ID; afterwards the conversation contains exactly one copy of that user message.
- AC-10: Retrying after the server already stored the message (e.g. response lost) still yields one user message and at most one agent reply.
- AC-11: Sending while offline shows a connection-required error without losing the typed message.

## Persistence
- AC-12: After closing and reopening the app, the same conversation and all prior messages are shown in order.
- AC-13: Conversation and message IDs are unchanged across reopening.
- AC-14: Only one conversation exists; there is no UI to create or switch conversations.

## Offline app shell
- AC-15: With the network disabled after a first online load, the app shell opens without errors.
- AC-16: Offline, no AI reply is generated or faked.

## AI credential protection
- AC-17: Client bundles, network responses, and client-visible storage contain no AI credentials.
- AC-18: The client makes no requests to OpenAI's hosts; all AI calls originate from the server.
- AC-19: The repository contains no committed credentials.

## Identity
- AC-25: A request without a valid device ID cannot read or write a conversation.
- AC-26: A device ID cannot read or write a conversation owned by another device ID.
- AC-27: Clearing site data starts a new empty conversation (documented limitation, not a bug).

## Out-of-scope features are absent
- AC-20: No UI or API for tools, autonomous actions, or multi-step execution; each user message yields at most one reply.
- AC-21: No memory beyond the saved conversation.
- AC-22: No multiple conversations, file upload, voice, image input, or model-selection UI.
- AC-23: No offline AI replies.

## Extension boundary
- AC-24: The chat endpoint obtains replies only through the single server-side agent interface.
