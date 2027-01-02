# Spec terms

A quick reminder of the words the Spec defines. Each links to where it is explained in full.

A term has one entry, in the domain whose documents explain it. Words such as *board*, *block* and *pattern* are [the Lens's](../Lens/Terms.md). Where an entry and the document it links to disagree, the document holds.

---

## Items and databases

| Term | Means | Not to be confused with |
|---|---|---|
| **[Form](Features/Patterns.md#form-layout-and-pattern)** | What a block is underneath: an item or a database. | [Pattern](../Lens/Terms.md#thinking), which sits on top of a form |
| **[Item](Features/Items.md)** | One thought, with a title and any properties. On a board it is a block. | |
| **[Database](Features/Databases.md)** | A block that holds items. | |
| **[Property](Data%20Model.md#property)** | A named value on an item, such as a date. | Status, which belongs to Stem |
| **[Status](Features/Items.md#states)** | How much attention something gets: focused, active, done or dropped. | A stage in your own process, such as *writing*, which is a property |
| **[Home](Features/Databases.md#home)** | The one place an item or a database lives. | A block that only shows a database |

## Views and layouts

| Term | Means | Not to be confused with |
|---|---|---|
| **[Layout](Features/Layouts.md)** | A general way to display a form, such as a bookmark for an item or a kanban for a database. Comes with Stem. | [Pattern](../Lens/Terms.md#thinking), which is made for one kind of thinking and added by you |
| **[View](Features/Databases.md#views)** | A saved way to look at a database. | Layout, which is one part of a view |

## Patterns

| Term | Means | Not to be confused with |
|---|---|---|
| **[Plain](Features/Patterns.md#form-layout-and-pattern)** | Without a pattern. | |
| **[Base form](Features/Patterns.md#base-form)** | The form a pattern is built on. | |
| **[Section](Features/Patterns.md#sections)** | A part of a pattern with its own purpose. | |
| **[Rule](Features/Patterns.md#rules)** | What a pattern expects, shows or offers. It guides and never acts. | An automation, which acts by itself |

## Technical

You never meet these words while using Stem.

| Term | Means | Not to be confused with |
|---|---|---|
| **[Module](Architecture/Architecture.md#built-from-modules)** | A part of Stem with one purpose and a clear boundary, such as the app or the server. | [Plugin](Architecture/Modules/Plugins.md), which adds to Stem. All plugins together are one module |
| **[Contract](Architecture/Architecture.md#built-from-modules)** | The agreed list of what one module may ask of another. | |
| **[Core](Architecture/Modules/Core.md)** | The module that knows what a board is and how it may change. | The app, which you see |
| **[Design system](Architecture/Modules/Design%20System.md)** | The design and the interface parts that Stem, plugins and other projects share. | A pattern's design, which is its own |
| **[AI connection](Architecture/Modules/AI%20Connection.md)** | The door through which an AI reaches your boards. | Runner, which brings a chat into Stem |
| **[Server](Architecture/Modules/Server.md)** | The module online where your devices and an AI meet. | |
| **[Runner](Architecture/Modules/Runner.md)** | The small program that connects an agent program to Stem. | The agent program, which does the work |
| **[Agent program](Architecture/Modules/Runner.md)** | A program that runs an AI on a computer, such as Claude Code. Not part of Stem. | |
| **[Plugin](Architecture/Architecture.md#core-and-plugins)** | What a layout and a pattern both are underneath: a part that connects to Stem's core. | |
