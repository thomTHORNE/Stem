# Items

The words used here are in the [Spec terms](../Terms.md) and the [Lens terms](../../Lens/Terms.md).

## What it is

One thought. On a board it is a block, and the plain card is its simplest form. In a database it is one of many.

## Behavior

### Starting

A new item is a single text field, its title. Everything else is optional, and it never asks for any of it.

### How it looks

On a board an item has a [layout](Layouts.md): a card to begin with, or a bookmark or picture. If it has a pattern, the pattern's design decides instead.

### Where it lives

An item lives in one place: on a board or in a database. It can move between them and stays the same item. It keeps its properties, status, origin, comments and relations.

### Relations

A relation and a link are the same connection. On a board it is a line, inside a database it is a property.

### Copying

A copy is a new item with the same layout, pattern and properties. Changing it never changes the original. A copy of a contribution is a contribution.

### Plain text

Every item can be read as plain text. Search, AI and export rely on it. A picture gives its description and annotations.

## States

| State | Kind | Meaning |
|---|---|---|
| Focused, active, done, dropped | Stored | How much attention it gets |

They mean the same everywhere. How far something is in your own process, such as *idea, writing, published*, is a property and not a status.

## Constraints

- An item is never in two places.
- Nothing but its title is there from the start, and the title may stay empty.
- Origin never changes.

## Edge cases

| Scenario | Behavior |
|---|---|
| An item moves to a database that doesn't show one of its properties | It keeps the property |
| An item leaves a database for a board | It becomes a block with everything it had |
| An item is copied out of Stem | It pastes as its plain text |
| An item with a pattern that isn't there | It shows as a plain item, and nothing is lost |
| A contribution is rewritten word by word | It stays a contribution |
