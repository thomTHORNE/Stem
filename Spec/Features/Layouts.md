# Layouts

The words used here are in the [Spec terms](../Terms.md) and the [Lens terms](../../Lens/Terms.md).

## What it is

A general way to display a form. Layouts come with Stem and work for any kind of thinking. What is made for one kind is a [pattern](Patterns.md).

## Behavior

### Each form has its own

| Form | Layouts |
|---|---|
| Item | Card, bookmark, picture |
| Database | Table, kanban, calendar |

An item starts as a card. Its layout counts while it stands on a board. Inside a database, the layout of the view decides how it is drawn.

**A pattern's design wins.** An item with a [pattern](Patterns.md) looks the way the pattern says, and its layout waits underneath.

### Switching

Switching the layout changes how something looks, and nothing about the thought.

### What the view decides and what the layout decides

| | The view | The layout |
|---|---|---|
| **Filter** | Which items show | Nothing |
| **Sort** | Their order | Nothing |
| **Group** | Which property they are grouped by | How the groups look |

### Grouping

Stem works out the groups once, the same way for every layout: each group, its order, and the items in it. Items without a value form a group of their own. The layout receives the finished groups and draws them its own way, such as columns in a kanban or headed rows in a table.

Each layout says what it does with groups:

| Layout | Groups |
|---|---|
| Kanban | Needs them |
| Table | Can show them |
| Calendar | Has no use for them. It places items by a date property |

## States

None. Which layout something has is part of the item or the view.

## Constraints

- A layout never works out filters, order or groups by itself.
- A layout stores nothing of its own in an item.

## Edge cases

| Scenario | Behavior |
|---|---|
| A grouped view switches to a layout with no use for groups | The grouping is kept, and is there again when you switch back |
| An item's pattern isn't there | The item shows in its layout |
| An item laid out as a bookmark moves into a database | The view draws it. Back on a board, it is a bookmark again |
