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

- [ ] **`#1.1` Whether an AI can read and add to a board**
    `BLOCKER` · `Card: CLB—First version #3`

- [ ] **`#1.2` What else the first version includes**
    `BLOCKER` · `Deps: #1.1` · `Card: CLB—First version #4`

    Includes whether boards made in Tether Board can be brought into Stem.

- [ ] **`#1.3` Which devices come first**
    `GAP` · `Card: CLB—First version #5`

### `#2` Data Model · [Spec/Data Model.md](Spec/Data%20Model.md)

- [ ] **`#2.1` Whether a property belongs to one database or can be shared**
    `BLOCKER`

    An item keeps its properties when it moves. If *Stage* belongs to one database, it means nothing in the next.

- [ ] **`#2.2` Whether a database has a title and an origin of its own**
    `GAP`

### `#3` Features · [Spec/Features](Spec/Features/)

- [ ] **`#3.1` What a copy does with links to things that weren't copied**
    `GAP`

- [ ] **`#3.2` What happens to items when a choice they use is removed from a select**
    `GAP`

- [ ] **`#3.3` What happens when a database is pasted into a database**
    `GAP`

- [ ] **`#3.4` Boards, links and groups have no feature document**
    `BLOCKER` · `Deps: #1.2`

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

- [ ] **`#4.5` Where the server runs, and whether it can read your boards**
    `BLOCKER` · `Card: CLB—First version #26, #30`

    Includes signing in and backups.

- [ ] **`#4.6` The contracts between modules are not specified**
    `BLOCKER` · `Deps: #4.1`

    How a change is described, which tools an AI gets and how much it may change at once, and how versions are kept apart.

- [ ] **`#4.7` What the design system is built with, and how a plugin uses it**
    `BLOCKER` · `Deps: #4.1`

    Includes its name, and where its project lives.

- [ ] **`#4.8` Whether a plugin is a description or code, and how it is kept apart**
    `GAP` · `Deps: #4.1`

    Includes what happens when a plugin makes the board slow.

- [ ] **`#4.9` How the runner works**
    `GAP` · `Deps: #4.5` · `Card: CLB—First version #27, #28, #29`

    Which agent programs come first, how it talks to them, what happens when the connection drops, and whether it can also run online.

---

## Later

Waits on research: AI.

### `#5` Patterns · [Spec/Features/Patterns.md](Spec/Features/Patterns.md)

- [ ] **`#5.1` The rules for AI patterns are not specified**
    `GAP`

- [ ] **`#5.2` Idea and Learning are not designed**
    `GAP`
