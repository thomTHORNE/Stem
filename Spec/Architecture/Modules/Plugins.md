# Plugins

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

What lets Stem display and hold new kinds of thinking without a new version of Stem. [Layouts](../../Features/Layouts.md) and [patterns](../../Features/Patterns.md) are both plugins. How they differ is in [Core and plugins](../Architecture.md#core-and-plugins).

## Role

**A plugin does**

- Say what it needs, such as a date property
- Read items through the core, and say how they are shown
- Ask the core to change an item

**It doesn't**

- Change anything by itself, or hide where a thought came from
- Reach your files, the network or another plugin

## Place

Inside the [app](App.md), behind a boundary. Layouts come with the app. A pattern is a file you own, and is on every device.

```mermaid
flowchart LR
    subgraph app["App"]
        subgraph boundary["Kept apart"]
            plugin["Plugin: layout or pattern"]
        end
        core["Core"]
        design["Design system"]
    end
    outside["Your files, the network, other plugins"]
    core -->|"items it may read"| plugin
    plugin -->|"asks for a change"| core
    design -->|"values and parts"| plugin
    plugin -.-x|"no way out"| outside
```

## Depends on

- **The core,** for what it may read and ask
- **The design system,** which it gets from the app

Never on another plugin.

## Affects

Only the blocks that use it.

## If it fails

A pattern's blocks show in their base form, and the rest of the board goes on. A mistake in a layout is fixed with a new version of the app. Nothing is lost in either case.

## Upkeep

Per plugin, and small. What plugins are promised is the costly part: once you have patterns of your own, a change to it can break them.

## Risks

| Risk | Answer |
|---|---|
| A pattern written by an AI does something you don't expect | It can only ask the core, which checks and can undo |
| A change in Stem breaks your patterns | What plugins are promised has a version, and grows instead of changing |
| A plugin makes the board slow | Stem has to be able to show such a block in its base form. Not yet specified |

## Not yet specified

Whether a plugin is a description, code or both, and how it is kept apart.
