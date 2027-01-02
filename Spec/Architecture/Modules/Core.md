# Core

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

The part that knows what a board is and how it may change. Everything in Stem that reads or changes a thought goes through it, so the rules are written once and hold for everyone.

## Role

**It does**

- Holds items, databases, properties and views, as the [Data Model](../../Data%20Model.md) defines them
- Checks every change, whoever asks: you, a plugin or an AI
- Records where a thought came from, and keeps an AI from changing what you wrote without your approval
- Keeps undo and the record of changes
- Works out filters, order and groups
- Decides what a plugin may read and ask for

**It doesn't**

- Draw anything
- Know which system it runs on, or how a file is written there. The module around it provides that
- Know whether an AI or a person is behind a request, beyond the origin it records

## Place

Inside the [app](App.md) on every device, and inside the [server](Server.md). It is the same code in both, so an AI in the cloud meets the same rules as you do on your computer. It has no window, and you never start it.

```mermaid
flowchart TB
    subgraph app["App, on each device"]
        ui["What you see"] --> c1["Core"]
        pl["Plugins"] --> c1
        c1 --> s1[("The device's copy")]
    end
    subgraph server["Server"]
        door["AI connection"] --> c2["Core"]
        c2 --> s2[("The server's copy")]
    end
    app <-->|"changes"| server
```

## Depends on

Nothing in Stem. This is what allows it to run in two places and be tested without an app.

## Affects

Everything except the [design system](Design%20System.md). A change to a record or a rule reaches the app, the server, the AI connection and the plugins.

## If it fails

Nothing works. A wrong rule here can damage thoughts on every device, which no other module can do.

## Upkeep

Low once the Data Model settles. Changes are rare, and each one needs tests and a way to bring existing boards along.

## Risks

| Risk | Answer |
|---|---|
| The app and the server run different versions of the core | The versions of a contract are checked before anything is exchanged. How they are kept apart is not yet specified |
| Rules end up in the app because it is quicker | A rule about a thought belongs here, or an AI can walk around it |
| It grows until it holds everything | What only one layout or pattern needs belongs in that plugin |

## Not yet specified

Its language, which has to run in both the app and the server. How a change is described.
