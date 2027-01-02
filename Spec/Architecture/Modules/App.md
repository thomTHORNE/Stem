# App

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

What you open and work in. It brings the other modules together into Stem.

## Role

**It does**

- Draws the board and everything around it, with the [design system](Design%20System.md)
- Turns what you do into requests to the [core](Core.md)
- Loads [plugins](Plugins.md), and keeps them apart from your files and the network
- Keeps a full copy of your boards on the device, and exchanges changes with the [server](Server.md)
- Asks for your approval when an AI wants to change what you wrote
- Shows a chat that a [runner](Runner.md) passes on

**It doesn't**

- Decide whether a change is allowed. The core does
- Run an AI

## Place

On each of your devices: macOS, Windows, Linux, Android and iOS. It is the only module you see.

What you do goes to the core, and the board is drawn again from what the core holds:

```mermaid
flowchart LR
    you(["You"]) -->|"act"| app["App"]
    app -->|"asks for a change"| core["Core"]
    core -->|"what changed"| app
    app -->|"items to show"| plugins["Plugins"]
    plugins -->|"how they are shown"| app
    app -->|"draws, with the design system"| you
```

## Depends on

- **The core** and **the design system,** which are built into it
- **The layouts** that come with Stem

It uses the server and a runner when they are there, and works without them.

## Affects

What you can do on a device, and how fast a full board is. Other modules don't depend on it, so it can be rebuilt without touching them.

## If it fails

That device can't be used until it is fixed. Your other devices go on, and what was already exchanged is safe there.

## Upkeep

The highest of all modules. Five systems change on their own schedule, and each needs building, testing and installing.

## Risks

| Risk | Answer |
|---|---|
| A full board is slow on a phone | Tested before the tech stack is chosen |
| A system behaves differently from the others | What depends on a system stays in a thin layer, apart from the rest of the app |
| A device stays offline for long, and changes meet later | Part of [sync](../Architecture.md#sync), which is not yet specified |

## Not yet specified

The [tech stack](../Architecture.md#tech-stack) and [storage](../Architecture.md#storage).
