# Patterns

The words used here are in the [Spec terms](../Terms.md) and the [Lens terms](../../Lens/Terms.md).

## What it is

A way of working made for one kind of thinking, such as Idea or Learning, with its own purpose, sections, properties, rules and design. It is a layer on top of an item or a database, not a form of its own.

Patterns don't come with Stem. You add them. What comes with Stem is the [layouts](Layouts.md), which are general.

## Behavior

### What Stem handles and what a pattern brings

| Stem handles | The pattern brings |
|---|---|
| Items and their properties | Its purpose and design |
| Position, size, links, groups | Sections |
| Status, origin, comments | The properties it needs |
| [Layouts](Layouts.md) | Rules that guide |
| Undo and saving | |

**Every block gets the left side,** plain or not. A pattern can't change it, so no pattern can hide an origin or lose your undo.

**A pattern stores nothing outside its items.** Take the pattern away, and your thoughts are still there as a plain item or database.

**Anything beyond its own block, a pattern asks Stem for:** showing a database from elsewhere, or fetching something from the internet.

### Form, layout and pattern

| Block on the board | Its form | Its layout | Its pattern |
|---|---|---|---|
| A card | Item | Card | None |
| A bookmark | Item | Bookmark | None |
| A kanban | Database | Kanban | None |
| Your notes on Rust | Database | Kanban | Learning |

**A layout is not a pattern:**

| | Layout | Pattern |
|---|---|---|
| **Answers** | How do I want to see it? | What is this for? |
| **Made for** | Anything in that form | One kind of thinking |
| **Comes with Stem** | Yes | No, you add it |

### Base form

Every pattern has a base form. It follows from one question: *does this hold one thought or several?* One makes it an item, several make it a database.

**The choice is not a trap.** A pattern that starts with one thought can later hold several: the thought it had becomes the first item. Going back works as long as there is only one thought in it.

### Sections

A section is a part of a pattern with its own purpose. Moving a thought to another section changes one property and nothing else.

### Rules

Rules guide. They never act by themselves.

| A rule can | For example |
|---|---|
| **Expect** something | A source should have a web address or a file. If it is missing, the block shows that quietly. |
| **Show** something | A question reads as answered once an insight is linked to it. |
| **Offer** a next step | A doubt can become a question with one click. |

### Making and changing a pattern

You make a pattern off the board, usually with an AI that writes it for you. Once it is ready, it is there on every board. A pattern is a file you own, and can be exported and imported.

When a pattern changes, every block of that pattern follows. To keep the old version as well, make a copy under a new name.

### Working with other blocks

Any block can be linked, grouped and moved together with any other. That is up to Stem, and out of reach of a pattern. A block can show what another one holds: Stem does the reading, the pattern decides what to show.

### Reaching outside

This holds for layouts too.

- **Most** need no setup. You paste a link, Stem fetches the preview and the bookmark shows it. Pasting is your consent, and only the address is sent.
- **Those that rely on a service,** such as a map, share something with it by being used. Stem tells you once, the first time you use one.
- **AI patterns** need real access, such as files, the web and tools. Their rules are not yet specified.

## States

None. A pattern is defined, or it isn't there.

## Constraints

- A rule never stops you from putting a thought down or moving it, never changes a thought, and never marks something done.
- A pattern never reaches outside by itself.
- A block never contains other blocks.

## Edge cases

| Scenario | Behavior |
|---|---|
| A thought fits no section | It still has a place in the block |
| A new version of a pattern has no use for something a block holds | It is kept and stays readable |
| A block arrives on a device without its pattern | It shows in its base form, and nothing is lost |
| A pattern that holds one thought needs a second | The first becomes an item in a database |
| A question is answered by its rule | It reads as answered. Closing it is up to you |
