# Server

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

The place online where your devices and an AI meet. It lets you go on with the same board on another device, and lets an AI reach it while your computer is off.

## Role

**It does**

- Exchange changes between your devices
- Hold the [AI connection](AI%20Connection.md), with the core behind it
- Pass chat messages between the app and a [runner](Runner.md)
- Start only once you set it up and agree to it, because your boards then leave your device. ([Ownership](../../../Lens/Foundation.md#ownership))
- Let in only your own devices and the AIs you signed in

**It doesn't**

- Have a screen of its own
- Replace the copy on your devices. Each keeps a full one
- Run an AI

## Place

Online and always on. It is yours, for you alone.

```mermaid
flowchart LR
    devices["App, on your devices"] <-->|"changes"| core
    devices <-->|"chat"| post
    ai["An AI in the cloud"] -->|"boards"| door
    subgraph server["Server"]
        door["AI connection"] --> core["Core"]
        post["Passes messages on"]
    end
    post <-->|"chat"| runner["Runner"]
```

## Depends on

- **The core,** and **the AI connection,** which run inside it
- **A host,** the company whose machines it runs on

## Affects

Whether devices agree with each other, whether an AI in the cloud can reach a board, and whether a phone can show a chat.

## If it fails

| | |
|---|---|
| **Your boards** | Stay complete on every device, and can be changed |
| **Other devices** | Receive the changes once it is back |
| **An AI in the cloud** | Can't reach your boards |
| **A chat in Stem** | Can't reach a runner on another device |

## Upkeep

Depends on the host: none of the machine with a ready-made service, regular updates with a machine of your own. Backups and the cost need an eye in both cases.

## Risks

| Risk | Answer |
|---|---|
| The host changes its price or stops | Everything is on your devices too. What belongs to one host stays in a thin layer |
| Your boards can be read by the host | Not yet specified. An AI in the cloud can only reach boards the server can read |
| A mistake spreads to every device | The record of changes allows going back. Backups are not yet specified |

## Not yet specified

Where it runs, whether it can read your boards, how [sync](../Architecture.md#sync) works, and how you sign in.
