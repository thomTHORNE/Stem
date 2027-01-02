# Tasks

All of Stem's open work, by version. Version → Goal → Item. The conventions are in [CLAUDE.md](CLAUDE.md#tasksmd).

- `[ ]` unresolved · `[x]` drafted, waits for review
- `Deps` names items it waits on · `Card` names the card in [Tether Board](CLAUDE.md#where-we-work-tether-board) that discusses it
- `BLOCKER` can't be built without it · `GAP` would lead to a wrong assumption · `MINOR` can wait

A resolved item is removed.

---

## First version

[Scope](Spec/Scope.md#first-version)

Waits on research: Tech Stack.

### `#1` Scope · [Spec/Scope.md](Spec/Scope.md)

- [ ] **`#1.1` How an AI connects to Stem**
    `BLOCKER` · `Card: CLB—First version #22, #26, #29`

- [ ] **`#1.2` Whether boards made in Tether Board can be brought into Stem**
    `GAP` · `Card: CLB—First version #4`

- [ ] **`#1.3` Whether bookmarks and your own patterns are in the first version**
    `GAP` · `Card: CLB—First version #4`

### `#2` Data Model · [Spec/Data Model.md](Spec/Data%20Model.md)

- [ ] **`#2.1` Whether a property belongs to one database or can be shared**
    `BLOCKER`

    An item keeps its properties when it moves. If *Stage* belongs to one database, it means nothing in the next.

- [ ] **`#2.2` Whether a database has a title and an origin of its own**
    `GAP`

- [ ] **`#2.3` Where the text of a card is kept**
    `BLOCKER`

    Scope includes formatted text and checklists on a card. An item has a title and properties, and no field for a longer text.

### `#3` Features · [Spec/Features](Spec/Features/)

- [ ] **`#3.1` What a copy does with links to things that weren't copied**
    `GAP`

- [ ] **`#3.2` What happens to items when a choice they use is removed from a select**
    `GAP`

- [ ] **`#3.3` What happens when a database is pasted into a database**
    `GAP`

- [ ] **`#3.4` Boards, links, groups, lanes, comments and search have no feature document**
    `BLOCKER`

### `#4` Architecture · [Spec/Architecture/Architecture.md](Spec/Architecture/Architecture.md)

- [ ] **`#4.1` The tech stack is not specified**
    `BLOCKER` · `Card: CLB—First version #6`

- [ ] **`#4.2` The 500-card test has not been run**
    `BLOCKER` · `Card: CLB—First version #9`

    The entry is in [Lab/Log.md](Lab/Log.md).

- [ ] **`#4.3` Storage is not specified**
    `BLOCKER` · `Deps: #2.1` · `Card: CLB—First version #7`

- [ ] **`#4.4` Sync is not specified**
    `BLOCKER` · `Deps: #4.3` · `Card: CLB—First version #8`

---

## Later

Waits on research: AI.

### `#5` Patterns · [Spec/Features/Patterns.md](Spec/Features/Patterns.md)

- [ ] **`#5.1` Idea and Learning are not designed**
    `GAP`

### `#6` AI · [Research/AI/AI.md](Research/AI/AI.md)

- [ ] **`#6.1` What an AI may access, and how you grant it**
    `GAP`

    AI is not a pattern: it comes with Stem and isn't made of items.

- [ ] **`#6.2` How the chat, sessions and artifacts look, and where they sit**
    `GAP`

    Waits for the design of the interface. The architecture doesn't depend on it.
