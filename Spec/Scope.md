# Scope

What each version of Stem includes and excludes, and why.

[Foundation](../Lens/Foundation.md) and the [principles](../Lens/Principles.md) stay fixed across versions. Scope is what changes. A version may withhold a pillar, but never break one of its refusals.

---

## First version

For the user's own use, alongside an AI.

### What it is measured by

Two ways of working that the first version aims to support:

1. **In the cloud.** You start a cloud session in the Claude app, on a computer or a phone, pointed at a remote repository. You and the AI work together in the chat and on a board. You pick up the same session and the same board on another device.
2. **On your computer.** You start a local session in the Claude app, pointed at a project on your machine, with its files, running build and browser. You and the AI work on it together, and you can go on from your phone through remote control.

### Included

| | |
|---|---|
| **Boards** | Blocks in both forms: [items](Features/Items.md) and [databases](Features/Databases.md). |
| **AI** | An AI can read a board and change it. Required. Every change it makes is checked the same way, whichever AI it is, and can be undone. How it connects is not yet specified. |
| **What Tether Board does today** | Everything that fits the Lens, [listed below](#what-comes-from-tether-board). |
| **Cards** | A plain item on a board. |
| **Kanban** | A database in a kanban layout. |
| **Calendar** | A database in a calendar layout. |

Whether bookmarks and your own patterns are included is not yet specified.

### What comes from Tether Board

[Tether Board](../CLAUDE.md#where-we-work-tether-board) is the prototype. Each part was held against the Lens. A part without a note comes over as it works there.

| Part | What it covers | Different in Stem |
|---|---|---|
| **Boards** | Many boards, grouped under one name. An endless canvas to pan and zoom | |
| **Locking a board** | Nothing on it can be changed until you unlock it | |
| **Cards** | Title, formatted text, checklists, resizing, duplicating, a number to refer to it | A new card starts as one text field |
| **Pictures** | Pasting, dropping, notes pinned to a spot, copying | A picture is a layout of an item |
| **Status** | Focused, active, done, dropped, for cards and groups | |
| **Types and tags** | Marking what a card is, with a colour | They are properties. Colours come from a small fixed set |
| **Links** | Between cards, also across boards, with a direction and a label | A link and a relation are one thing |
| **Groups** | Frames that hold cards, which can leave at any time | |
| **Lanes** | Titled lines that divide a board and hold nothing | |
| **Comments** | A conversation on a card with an AI, which only you resolve | |
| **Contributions** | What an AI added is marked, and stays marked | |
| **One place to ask** | One key to do, find or show anything | |
| **Finding your way** | Filters, fading what is finished, folding groups, showing one group alone, a list of links, open comments and what is in focus, and the scanner, which finds cards along a line | None of it changes the board |
| **Tidying** | Lining up cards when you ask for it | |
| **Undo and redo** | Every change to a board | Includes what an AI did |
| **Saving** | It happens by itself, and a problem is shown at once | |
| **Import and export** | Files you can read and keep | |
| **Light and dark** | Follows your system, or your choice | |

**What stays behind**

| Part | Why |
|---|---|
| **Choosing any colour for a tag** | The board has a small fixed set. ([Constraint over configuration](../Lens/Principles.md#constraint-over-configuration)) |
| **Files for passing changes to and from an AI** | An AI connects to Stem itself. |
| **Viewing someone else's board** | A board belongs to one person. ([Foundation](../Lens/Foundation.md#scope)) |

### Excluded

| | |
|---|---|
| **Automations, formulas, AI autofill** | Each makes a database act or calculate by itself. None is needed to think with one. |
| **Reminders** | Stem would have to reach you while it is closed. |
| **Drawings** | The prototype works without them. |
| **Other database layouts,** such as table, list and timeline | Kanban and calendar come first. |
| **Patterns made by strangers, and a store** | They need far stricter protection than patterns you made yourself. |

## Platforms

macOS, Windows, Linux, Android and iOS.

macOS, Windows and Android come first, starting with a MacBook Air M1, a Windows computer and a Galaxy Z Fold 8. Linux and iOS follow.
