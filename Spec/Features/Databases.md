# Databases

The words used here are in the [Spec terms](../Terms.md) and the [Lens terms](../../Lens/Terms.md).

## What it is

A block that holds many items and shows them through views: as a table, a kanban, a calendar. Empty, it holds no thoughts.

## Behavior

### Home

A database lives in one place. Other blocks can show it with views of their own, on the same board or another one. Editing an item there changes the item itself, because there is only one.

### Views

A database can have many views. Switching or changing one never changes an item.

The controls sit inside the block's own chrome, tucked away until needed. A database works before you have touched them.

A view that leaves items out says so, and says what it is showing, even while its controls are tucked away.

A view can filter and group by status as if it were a property. How groups are drawn is up to the [layout](Layouts.md#grouping).

### Deleting

When you delete a database, Stem asks what happens to its items: put them on the board, or delete them too. It says where else the database is shown. Undo brings everything back.

### Copying

A copied database is pasted as a database, with its pattern, views and copies of its items. Showing the same database in a second place is a separate act.

## States

| State | Kind | Meaning |
|---|---|---|
| Narrowed | Worked out | The view leaves items out |

## Constraints

- A database never holds another database.
- No view changes an item.

## Edge cases

| Scenario | Behavior |
|---|---|
| A block that only shows a database is deleted | The database and its items stay |
| An item is changed in two blocks that show it | Both show the change |
| A database with a pattern that isn't there | It shows as a plain database, and nothing is lost |
