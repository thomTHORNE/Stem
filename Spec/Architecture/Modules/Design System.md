# Design system

The words used here are in the [Spec terms](../../Terms.md).

## Purpose

One design and one visual language, for Stem, its plugins and projects that come after Stem. It is a project of its own.

## Role

**It holds**

- **Values:** colours, type, spacing, corners, motion, in light and dark
- **Parts:** buttons, fields, menus, dialogs and the like, with their states and keyboard use
- **Guidance:** when to use which part, and how text in the interface is written

**It doesn't**

- Know what a board, an item or an AI is. A part that needs to know belongs to the app or a plugin
- Hold the board itself, with its panning and zooming
- Decide what a pattern looks like. A [pattern's design](../../Features/Patterns.md) is its own, and can use the values and parts

## Place

Outside Stem. The [app](App.md) is built with a fixed version of it. [Plugins](Plugins.md) get it from the app and never bring a copy, so a plugin follows when the app's design changes.

```mermaid
flowchart LR
    subgraph ds["Design system, a project of its own"]
        values["Values"] --> parts["Parts"]
        guidance["Guidance"]
    end
    ds -->|"a fixed version"| app["App"]
    app -->|"passes it on"| plugins["Plugins"]
    ds -.->|"its own version"| later["Later projects"]
```

## Depends on

Nothing in Stem. Without that, no other project could use it.

## Affects

How the app and every plugin look and feel. It can't affect a thought. Later, it affects other projects too, so a change made for Stem may be wrong for them.

## If it fails

A mistake shows, or a control can't be used. No thought is lost. The app stays on its earlier version until it is fixed.

## Upkeep

Steady. Each change is released as a version, and each project decides when to take it. The values rarely change, the parts more often.

## Risks

| Risk | Answer |
|---|---|
| It is designed for projects that don't exist yet | A part enters when Stem needs it. It becomes general when a second project does |
| One change needs work in two projects | Something new is tried in the app first, and moves here once it has settled |
| The parts are tied to one interface framework | The values are kept apart from the parts, in a form every framework can read |
| The tech stack changes to one that isn't web | The values and the guidance carry over. The parts are built again |

## Not yet specified

What the parts are built with, and how a plugin uses them. Its name.
