# Cognition types

The words used here are in the [Spec terms](../Terms.md) and the [Lens terms](../../Lens/Terms.md).

## What it is

A pattern for a kind of thinking, such as Idea or Learning, with its own purpose, sections, properties, rules and design. It is a layer on top of an item or a database, not a form of its own.

## Behavior

### What Stem handles and what a type brings

| Stem handles | The type brings |
|---|---|
| Items and their properties | Its purpose and design |
| Position, size, links, groups | Sections |
| Status, origin, comments | The properties it needs |
| Layouts: table, kanban, calendar | Rules that guide |
| Undo and saving | |

**Every block gets the left side,** plain or not. A type can't change it, so no type can hide an origin or lose your undo.

**A type stores nothing outside its items.** Take the type away, and your thoughts are still there as a plain item or database.

**Anything beyond its own block, a type asks Stem for:** showing a database from elsewhere, or fetching something from the internet.

### Form and type

| Block on the board | Its form | Its type |
|---|---|---|
| A card | Item | None |
| A bookmark | Item | Bookmark |
| A kanban | Database | None |
| Your notes on Rust | Database | Learning |

**A layout is not a type.** A kanban is a way to draw items. Learning is a way to think.

### Base form

Every type has a base form. It follows from one question: *does this hold one thought or several?* One makes it an item, several make it a database.

**The choice is not a trap.** A type that starts with one thought can later hold several: the thought it had becomes the first item. Going back works as long as there is only one thought in it.

### Sections

A section is a part of a type with its own purpose. Moving a thought to another section changes one property and nothing else.

### Rules

Rules guide. They never act by themselves.

| A rule can | For example |
|---|---|
| **Expect** something | A source should have a web address or a file. If it is missing, the block shows that quietly. |
| **Show** something | A question reads as answered once an insight is linked to it. |
| **Offer** a next step | A doubt can become a question with one click. |

### Making and changing a type

You make a type off the board, usually with an AI that writes it for you. Once it is ready, it is there on every board. A type is a file you own, and can be exported and imported.

When a type changes, every block of that type follows. To keep the old version as well, make a copy under a new name.

### Working with other blocks

Any block can be linked, grouped and moved together with any other. That is up to Stem, and out of reach of a type. A block can show what another one holds: Stem does the reading, the type decides what to show.

### Reaching outside

- **Ordinary types** need no setup. You paste a link, Stem fetches the preview and the bookmark shows it. Pasting is your consent, and only the address is sent.
- **Types that rely on a service,** such as a map, share something with it by being used. Stem tells you once, the first time you use one.
- **AI types** need real access, such as files, the web and tools. Their rules are not yet specified.

## States

None. A type is defined, or it isn't there.

## Constraints

- A rule never stops you from putting a thought down or moving it, never changes a thought, and never marks something done.
- A type never reaches outside by itself.
- A block never contains other blocks.

## Edge cases

| Scenario | Behavior |
|---|---|
| A thought fits no section | It still has a place in the block |
| A new version of a type has no use for something a block holds | It is kept and stays readable |
| A block arrives on a device without its type | It shows in its base form, and nothing is lost |
| A type that holds one thought needs a second | The first becomes an item in a database |
| A question is answered by its rule | It reads as answered. Closing it is up to you |
