# Runner

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

What makes a chat in Stem possible. An agent program such as Claude Code can only be used on the computer it runs on. The runner stands beside it and connects it to Stem, so the chat appears on every device.

## Role

**It does**

- Start and stop an agent program, in the project you choose
- Pass on your messages and its answers
- Pass on its requests for permission, which you answer in Stem
- List its sessions, and continue an earlier one

**It doesn't**

- Think. It has no AI of its own
- Change the agent program, or handle your sign-in to it
- Touch a board. The agent program does that through the [AI connection](AI%20Connection.md)

## Place

On a computer with your project on it, as a small program without a window. The [app](App.md) shows the chat. To another device, the messages go through the server.

A message from your phone, to an agent program on your computer:

```mermaid
sequenceDiagram
    participant You as You, in the app
    participant Server
    participant Runner
    participant Agent as Agent program
    You->>Server: Fix the login bug
    Server->>Runner: Passes it on
    Runner->>Agent: Hands it over, in your project
    Agent-->>Runner: May I run this command?
    Runner-->>Server: Passes it on
    Server-->>You: Asks you
    You->>Server: Allow
    Server->>Runner: Passes it on
    Runner->>Agent: Allowed
    opt The work concerns a board
        Agent->>Server: Changes it, through the AI connection
    end
    Agent-->>Runner: The answer
    Runner-->>Server: Passes it on
    Server-->>You: Shows it in the chat
```

## Depends on

- **An agent program,** installed and signed in by you

It uses [the server](Server.md) to reach your other devices. On the same computer, the app can talk to it directly.

It doesn't depend on the core, because it never handles a thought.

## Affects

Only the chat in Stem. It also affects the computer it runs on, because an agent program can change files and run commands there.

## If it fails

The chat in Stem stops. Your boards, and an AI that runs in its own app, go on as before. It also stops when its computer is off.

## Upkeep

Moderate. Agent programs are updated often, and the runner follows when one changes how it is controlled.

## Risks

| Risk | Answer |
|---|---|
| Whoever reaches it can have commands run on your computer | It accepts only your own signed-in devices, starts with few rights, and every further one is asked for |
| An agent program changes or forbids this kind of use | The chat is an addition. Working with an AI in its own app never depends on it |
| The connection drops in the middle of an answer | The session goes on, and the app catches up. How is not yet specified |

## Not yet specified

Which agent programs it supports first, how it talks to them, and whether it can also run online.
