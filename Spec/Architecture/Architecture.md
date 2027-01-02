# Architecture

Stem's technical decisions and the reasons behind them.

---

## What the decisions answer to

- Runs on macOS, Windows, Linux, Android and iOS.
- A full board is as fast as a new one. ([Keeping has no price](../../Lens/Principles.md#keeping-has-no-price))
- Works without a connection, and no failure loses a thought. ([A thought is never lost](../../Lens/Principles.md#a-thought-is-never-lost))
- A new pattern can be used without a new version of Stem. ([Patterns](../Features/Patterns.md#making-and-changing-a-pattern))

## Built from modules

This is the first decision, and the others answer to it. Stem is made of modules, each with one purpose, a clear boundary and a stated way to talk to the others.

```mermaid
flowchart TB
    subgraph app["App, on every device"]
        core1["Core"]
        design["Design system"]
        plugins["Plugins"]
    end
    subgraph server["Server, online"]
        core2["Core"]
        door["AI connection"]
        post["Passes chat on"]
    end
    subgraph computer["Computer with your project"]
        runner["Runner"]
        agent["Agent program"]
    end
    ai["An AI in its own app"]
    app <-->|"changes and chat"| server
    post <-->|"chat"| runner
    runner <--> agent
    door <-->|"boards"| agent
    door <-->|"boards"| ai
```

An agent program that wants to change a board goes through the AI connection, like any other AI.

| Module | Purpose | Runs | If it fails |
|---|---|---|---|
| **[Core](Modules/Core.md)** | Knows what a board is and how it may change | In the app and the server | Nothing works |
| **[Design system](Modules/Design%20System.md)** | One design, for Stem, plugins and later projects | In the app | Something looks or reacts wrong |
| **[App](Modules/App.md)** | What you open and work in | On every device | That device stops, the others go on |
| **[Plugins](Modules/Plugins.md)** | New ways to display and hold thoughts | In the app | Their blocks show in their base form |
| **[AI connection](Modules/AI%20Connection.md)** | The door for an AI to your boards | In the server | An AI can't reach your boards |
| **[Server](Modules/Server.md)** | Where your devices and an AI meet | Online | Each device goes on by itself |
| **[Runner](Modules/Runner.md)** | Connects an agent program to Stem | On a computer with your project | The chat in Stem stops |

**Who depends on whom**

| Module | Needs | Uses if it is there |
|---|---|---|
| Core | Nothing | |
| Design system | Nothing | |
| Plugins | Core, design system | |
| App | Core, design system, the layouts that come with Stem | Patterns, server, runner |
| AI connection | Core | |
| Server | Core, AI connection | |
| Runner | An agent program | Server |

A solid arrow means *needs*, a dotted one *uses if it is there*. An agent program isn't part of Stem.

```mermaid
flowchart TD
    app["App"] --> core["Core"]
    app --> design["Design system"]
    app --> layouts["Plugins: layouts"]
    app -.-> patterns["Plugins: patterns"]
    app -.-> server["Server"]
    app -.-> runner["Runner"]
    layouts --> core
    layouts --> design
    patterns --> core
    patterns --> design
    server --> door["AI connection"]
    server --> core
    door --> core
    runner -.-> server
    runner --> agent(["Agent program"])
```

**The rules**

- **The core and the design system depend on nothing else in Stem,** and not on each other.
- **Only the core changes a thought.** Every other module asks it.
- **Modules talk through a contract,** the agreed list of what one may ask of another. What is inside a module is its own business.
- **A contract has a version,** because modules are updated at different moments.
- **Thinking never waits for a module that can be missing.** The app works without the server, a runner and any pattern.
- **A module is split off for a reason:** it runs somewhere else, something other than Stem uses it, or it has to be replaceable or kept apart. Being a separate topic is not enough.

**How a change travels.** Whoever asks for a change, it ends at the core. What you do is saved on your device first, and reaches the others through the server.

```mermaid
flowchart TB
    you["You, in the app"] --> core{"Core: is it allowed?"}
    plugin["A plugin"] --> core
    ai["An AI, through the AI connection"] --> core
    core -->|"yes"| saved["Saved, with its origin and undo"]
    core -->|"an AI changes what you wrote"| ask["Waits for your approval"]
    core -->|"no"| refused["Refused, with the reason"]
    ask -->|"you approve"| saved
    ask -->|"you turn it down"| refused
    saved --> others["Your other devices"]
```

**Where they live.** The design system is a project of its own, because other projects use it. Stem's other modules share this repository, so one change can reach several of them at once. Patterns are files you own.

**Why:** the same rules have to hold on a phone, on a server and for an AI. A part can be replaced without starting over, such as the host of the server or the agent program. And a failure stays where it happens.

**What it costs:** every contract has to be designed, tested and kept compatible. That is why there are few modules, and why a new one needs a reason.

Rejected: one app that holds everything, because an AI in the cloud and a phone couldn't use its rules. Many small services online, because Stem serves one person and has to work without a connection.

## Core and plugins

Items and databases are Stem's core. Layouts and patterns are plugins, and use the same plugin system.

| | Core | Plugins |
|---|---|---|
| **What** | Items, databases, properties, views with their filter, sort and groups, undo, saving | Layouts and patterns |
| **Can be missing** | Never | A pattern can. Its block then shows in its base form |

A plugin reads items through the core, draws them, and asks the core to change one. Plugins come from two places:

| | Built in | Added |
|---|---|---|
| **Stored** | Inside the app | As a file you own |
| **Holds** | Layouts | Patterns |
| **Changes** | With a new version of Stem | When you change the file |

**Why items and databases are core:** patterns are built on them, and a block whose pattern is missing falls back to them.

**Why layouts are plugins:** they need the same things from the core as patterns do, so they test the plugin system before the first pattern uses it.

Rejected: databases as plugins, because one plugin would then depend on another. Layouts wired straight into the core, because the plugin system would stay untested until the first pattern.

## Tech stack

Not yet specified.

## Storage

Not yet specified.

## Sync

Not yet specified.
