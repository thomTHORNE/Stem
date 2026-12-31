# Cognition

What a cognition block is, what it is made of and how it behaves. Everything on a board is a cognition block, so everything built on a board answers to this document. It answers to the [Lens](../Lens/Lens.md).

## Contents

- [Terms](#terms)
- [Two forms](#two-forms): item and database
- [Properties](#properties)
- [Views](#views)
- [Cognition types](#cognition-types)
- [What Stem handles and what a type brings](#what-stem-handles-and-what-a-type-brings)
- [Status](#status)
- [Origin](#origin)
- [Blocks together](#blocks-together)
- [Copying and pasting](#copying-and-pasting)
- [Plain text](#plain-text)
- [Reaching outside](#reaching-outside)
- [Not in the first version](#not-in-the-first-version)
- [Open](#open)

---

## Terms

| Term | Means |
|---|---|
| **Block** | One thing placed on a board. Everything on a board is a block. |
| **Form** | What a block is underneath: an item or a database. |
| **Item** | One thought, with a title and any properties. On the board it is a block, inside a database it isn't. |
| **Database** | A block that holds items. |
| **Property** | A named value on an item, such as a date. |
| **View** | A saved way to look at a database. |
| **Layout** | How a view draws its items: table, kanban, calendar. |
| **Cognition type** | A pattern for a kind of thinking, with its own purpose, rules and design: Idea, Learning. |

A layout is not a type. A kanban is a way to draw items. Learning is a way to think.

---

## Two forms

Every block has one of two forms, whatever its type.

### Item

An item exists by itself. It has a title, which is a text field with a more prominent style. Everything else is optional.

An item lives in one place: on a board or in a database. It can move between them, and it stays the same item. It keeps its properties, origin, comments and relations.

### Database

A database holds items, and never another database. It has no content of its own: empty, it holds no thoughts.

**One home.** A database lives in one place. Other blocks can show it with views of their own, on the same board or another one.

- Editing an item there changes the item itself, because there is only one.
- Deleting a block that only shows a database never touches its items.

**Deleting the home.** Stem asks what happens to the items: put them on the board, or delete them too. It says where else the database is shown. Undo brings everything back.

---

## Properties

An item can have any number of them. A new item has none, and never asks for one.

| Property | Holds |
|---|---|
| Text | Text |
| Number | A number |
| Select | One choice from a list |
| Multi select | Several choices from a list |
| Date | A date, optionally with an end date, a time and a time zone |
| Files and media | Files, pictures |
| Checkbox | Yes or no |
| Phone | A phone number |
| Web address | A link, used by bookmarks |
| Relation | A connection to another item |
| Place | A location on a map |
| Created time | Recorded by Stem |
| Last edited time | Recorded by Stem |

**A relation and a link are the same connection.** On the board it is a line, inside a database it is a property.

**A property holds the value, a view decides how it is written.** The date belongs to the item. Whether it reads *yesterday* or *30 December* belongs to the view.

---

## Views

A view has a name, a layout, and its own filter, sort, group, color and visible properties. A database can have many.

Changing a view never changes an item.

**The controls sit inside the block's own chrome,** tucked away until needed. A database works before you have touched them.

**A view that leaves items out says so,** and says what it is showing, even while its controls are tucked away.

---

## Cognition types

A type is a layer on top of a form, not a form of its own. The form says what is stored. The type says what it is for.

| Block on the board | Its form | Its type |
|---|---|---|
| A card | Item | None |
| A bookmark | Item | Bookmark |
| A kanban | Database | None |
| Your notes on Rust | Database | Learning |

A block without a type is **plain**.

### Base form

Every type has a base form. It follows from one question: *does this hold one thought or several?* One makes it an item, several make it a database.

**The choice is not a trap.** A type that starts with one thought can later hold several: the thought it had becomes the first item. Going back works as long as there is only one thought in it.

### Sections

A section is a part of a type with its own purpose. Underneath, it is a property of the items in it, so moving a thought to another section changes that property and nothing else.

A thought that fits no section still has a place in the block.

### Rules

Rules guide. They never act by themselves.

| A rule can | For example |
|---|---|
| **Expect** something | A source should have a web address or a file. If it is missing, the block shows that quietly. |
| **Show** something | A question reads as answered once an insight is linked to it. |
| **Offer** a next step | A doubt can become a question with one click. |

A rule never:

- stops you from putting a thought down or moving it
- moves or changes a thought
- marks something done

### An example: Learning

An illustration of the model, not a design for the type.

| Section | Holds | Rule |
|---|---|---|
| What I want to understand | Questions | Stays open until an insight is linked to it |
| Where I look | Sources | Expects a web address or a file |
| What I found | Insights | Can answer a question |
| What still confuses me | Doubts | Can become a question |

Underneath, it is one database.

### Making and changing a type

You make a type off the board, usually with an AI that writes it for you. Once it is ready, it is there on every board. A type is a file you own, and can be exported and imported.

A type has one definition. When it changes, every block of that type follows, and nothing they hold is lost. What the new version has no use for is kept and stays readable. To keep the old version as well, make a copy under a new name.

---

## What Stem handles and what a type brings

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

---

## Status

Focused, active, done and dropped belong to Stem, not to a block or its properties. They mean the same everywhere. A type may go without a status, but never gives one another meaning.

How far something is in your own process, such as *idea, writing, published*, is not a status. It is a property.

A database can filter and group by status as if it were a property.

---

## Origin

Authored or contributed. Stem records it on every item, inside a database too. It travels with the item and never changes.

---

## Blocks together

Blocks act within and outside their own domain to keep thought flowing.

- **Side by side.** Any block can be linked, grouped and moved together with any other. This is up to Stem, and out of reach of a type.
- **Reading.** A block can use what another one holds. Stem does the reading, the type decides what to show.
- **Never inside.** A block doesn't contain other blocks. A database holds items, and each can leave it.

---

## Copying and pasting

**What you paste is what you copied.** Stem recognizes its form and its type, on the same board or another one.

| You copy | You paste |
|---|---|
| An item | An item, with its type and properties |
| A database | A database, with its type, items and views |

- **A paste is a copy.** It has items of its own, and changing them never changes the originals. Showing the same database in a second place is a separate act.
- **Origin comes along.** A copy of a contribution is a contribution.
- **When the type isn't there,** the block arrives in its base form, and nothing it holds is lost.
- **Outside Stem,** it pastes as its plain text.

---

## Plain text

Every block can give a plain text version of what it holds. Search, AI and export rely on it, and it is what you see when a type is missing or broken.

Because Stem keeps the items, it can write this version itself. A picture gives its description and annotations.

---

## Reaching outside

A type never reaches out by itself. It asks Stem.

- **Ordinary types** need no setup. You paste a link, Stem fetches the preview and the bookmark shows it. Pasting is your consent, and only the address is sent.
- **Types that rely on a service,** such as a map, share something with it by being used. Stem tells you once, the first time you use one.
- **AI types** need real access, such as files, the web and tools. Their rules are strict and still to be settled.

---

## Not in the first version

- Automations, AI autofill and formulas
- Reminders
- A store, or types made by strangers

---

## Open

- **Content that isn't made of items.** A drawing and an AI conversation fit neither form. Both are parked, and the model has to answer them before either is built.
- **Changing the type of a block** that already holds something.
