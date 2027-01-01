# Data Model

Every record Stem keeps, its fields and its rules. The words used here are in the [Spec terms](Terms.md) and the [Lens terms](../Lens/Terms.md).

The model is written as tables until the tech stack gives it a language of its own.

---

## Item

| Field | Holds | Rule |
|---|---|---|
| Title | Text | May be empty |
| Home | A board or a database | Exactly one |
| Properties | Values | Any number, none to begin with |
| Layout | Card, bookmark, picture or another item layout | Exactly one, a card to begin with |
| Pattern | One, or none | None means plain |
| Status | Focused, active, done or dropped | Stem's own. A pattern may go without |
| Origin | Authored or contributed | Never changes |
| Comments | A conversation | Moves with the item |
| Created time | Date and time | Recorded by Stem |
| Last edited time | Date and time | Recorded by Stem |

## Property

| Kind | Holds |
|---|---|
| Text | Text |
| Number | A number |
| Select | One choice from a list |
| Multi select | Several choices from a list |
| Date | A date, optionally with an end date, a time and a time zone |
| Files and media | Files, pictures |
| Checkbox | Yes or no |
| Phone | A phone number |
| Web address | A link |
| Relation | A connection to another item |
| Place | A location on a map |

- A relation and a link on a board are one record.
- Created time and last edited time can be shown like any property.
- Whether a property belongs to one database or can be shared is not yet specified.

## Database

| Field | Holds | Rule |
|---|---|---|
| Home | A board | Exactly one |
| Items | Items | Never another database |
| Views | Views | At least one |
| Pattern | One, or none | None means plain |

A block that shows a database from elsewhere holds only a reference to it and views of its own.

## View

| Field | Holds |
|---|---|
| Name | Text |
| Layout | Table, kanban, calendar or another database layout |
| Layout options | What only that layout needs, such as the date a calendar places items by |
| Filter, sort, group | Rules over properties and status. What a layout does with groups is in [Layouts](Features/Layouts.md#grouping) |
| Color | How items are colored |
| Visible properties | Which ones show |

- A view holds no items and no values.
- How a value is written, such as *yesterday* or *30 December*, is the view's.

## Pattern

| Field | Holds |
|---|---|
| Name | Text |
| Base form | Item or database |
| Properties | The ones it needs |
| Sections | Each with a purpose. Only on a database |
| Rules | Expect, show or offer |
| Design | How it looks |

- A section is stored as a property of the items in it.
- A pattern holds no thoughts.
