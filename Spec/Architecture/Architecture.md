# Architecture

Stem's technical decisions and the reasons behind them.

---

## What the decisions answer to

- Runs on macOS, Windows, Linux, Android and iOS.
- A full board is as fast as a new one. ([Keeping has no price](../../Lens/Principles.md#keeping-has-no-price))
- Works without a connection, and no failure loses a thought. ([A thought is never lost](../../Lens/Principles.md#a-thought-is-never-lost))
- A new pattern can be used without a new version of Stem. ([Patterns](../Features/Patterns.md#making-and-changing-a-pattern))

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
