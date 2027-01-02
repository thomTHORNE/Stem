# Stem

Stem is a personal tool for thinking. Read `Lens/Lens.md` first: it says what the project is judged through and which document holds when two disagree.

## Repo structure

```
Stem/
├── CLAUDE.md          ← this file
├── TASKS.md           ← every version's open work, in one place
├── Ideas.md           ← ideas worth revisiting, not committed to
├── Lens/              ← what Stem is judged through, with its own Terms.md
├── Spec/              ← what is built through it
│   ├── Terms.md       ← the words the Spec defines
│   ├── Scope.md       ← what each version includes and excludes
│   ├── Data Model.md  ← every record Stem keeps
│   ├── Features/      ← what each feature does
│   ├── Architecture/  ← technical decisions and why
│   │   └── Modules/   ← what each module is for, one file each
│   └── Integrations/  ← detail for outside systems
├── Research/          ← ideas developed in parallel to the Spec
└── Lab/               ← throwaway code that answers questions
    └── Log.md         ← every attempt and where it stands
```

## Where we work: Tether Board

The user and Claude think Stem through together in **Tether Board**, before anything is written in this repo.

Tether Board is a separate app, made by the user: an infinite canvas with cards, links, frames and comments. It is also the prototype Stem grew out of. It runs inside Claude, such as in Claude Desktop, as an artifact:

- **The app with our work in it:** https://claude.ai/artifact/6UtUDXvBcUsfAwyLKVFzRR. Only the user's own Claude account can open it.
- **Its code and documentation:** https://github.com/thomTHORNE/tetherboard

**Two kinds of board.** In this repo, *board* on its own always means a board in Stem, the product. A board we work on is always called a *Tether Board board*, or by its name, such as *CLB—First version*.

### What is there

Our boards are in the group **Stem**. One board holds one topic, and stays as the record when the topic is finished.

| Board | Topic |
|---|---|
| CLB—First version | What the first version can do, and how it is built |
| CLB—Cognition | What a cognition block is. Finished |
| CLB—Lens | The Lens. Finished |
| TRN | The user's own draft. Claude reads it and never changes it |

### How we use it

- Claude puts each question on a card, with a proposal. The user answers in the card's comments.
- **Focus** marks a card that needs the user. **Done** means settled, **Dropped** means turned down.
- A card is named by its board and number: *CLB—First version #3*.
- When the user says "check the board", Claude reads the cards and comments that changed since last time.

### How Claude reads and changes it

Claude uses the artifact's database, through the Claude artifacts tools.

- **Read** a board from `boards/<id>`. The group document in `groups` lists the boards and their ids.
- **Change** a board only by adding a change to its inbox, `boards/<id>/changes`. Never write to the board itself.
- **Check `lock` first.** A locked board refuses every change. Only the user locks or unlocks.
- **Check the result.** The board applies changes only while it is open in the user's browser. A change is done when its `state` is `applied`.

The format is in Tether Board's [board-format.md](https://github.com/thomTHORNE/tetherboard/blob/main/docs/board-format.md), and its features are in [claude-guide.md](https://github.com/thomTHORNE/tetherboard/blob/main/docs/claude-guide.md). Without these tools, such as in a session outside Claude's apps, ask the user for what the card says.

### From Tether Board to this repo

Tether Board is where things are worked out. This repo is where the result is kept, and it has to make sense without Tether Board.

- A decision made on a card or in conversation is written into the Lens or Spec before it counts as done.
- An open question that outlives its conversation gets an item in TASKS.md, naming the card where it is discussed.
- Nothing goes into the Lens or Spec that the user hasn't agreed to. A detail added while writing is named in the pull request.

## Spec

| Domain | Purpose |
|---|---|
| **Scope** | What each version includes and excludes, and why. |
| **Data Model** | Every record Stem keeps, with its fields and rules. If a field isn't defined here, it doesn't exist. Features reference it and never redefine it. |
| **Features/** | What each feature does: its rules, states, constraints and edge cases. No implementation detail. |
| **Architecture/** | Tech stack, storage, sync. Each decision with its reason and what was rejected. |
| **Integrations/** | Detail for one outside system: endpoints, tokens, payloads, limits. Features stay about behavior and link here. |

### Feature format

Every file in `Features/` has these parts:

1. **What it is:** one paragraph, plain English
2. **Behavior:** the rules, in named subsections
3. **States:** the states it can be in, and whether each is stored or worked out
4. **Constraints:** hard limits
5. **Edge cases:** a table of scenario and behavior

### Module format

Stem is [built from modules](Spec/Architecture/Architecture.md#built-from-modules). Every file in `Architecture/Modules/` has these parts:

1. **Purpose:** why it exists
2. **Role:** what it does, and what it doesn't
3. **Place:** where it runs, and what it talks to
4. **Depends on:** what it can't work without
5. **Affects:** what a change to it reaches
6. **If it fails:** what stops, and what goes on
7. **Upkeep:** how much work it is to keep
8. **Risks:** a table of risk and answer
9. **Not yet specified:** what is still open

A new module states why it is split off, and is added to the overview in the same edit.

### Writing rules

- **One owner per rule.** A term, field or rule is defined once, in the file that owns it, and linked everywhere else.
- **Terms per domain.** [Lens/Terms.md](Lens/Terms.md) and [Spec/Terms.md](Spec/Terms.md) are for a quick look: what a word means, and what it is easily confused with. The full explanation stays in the document the entry links to. A term has one entry, in the domain whose documents explain it, and a new word gets one in the edit that introduces it. Another domain gets a file once it has words of its own.
- **Decisions are facts.** "A paste is a copy." Not "A paste could be a copy."
- **No todos in the Lens or Spec,** and no mention of TASKS.md. An open question is settled, deferred to Ideas.md, or stated as **not yet specified**, which always has an item in TASKS.md.
- **No padding.** A part without content says so in a word.
- **A diagram follows the text.** Where they disagree, the text holds. Both change in the same edit. In `Architecture/` diagrams are written in Mermaid, which GitHub draws.

## TASKS.md

All open work, by version. Version → Goal → Item.

- A version is a `##` heading and names the research it waits on. A goal is a `###` heading with an ID and a link to the file it covers. Items are numbered within their goal.
- `[ ]` is unresolved. `[x]` is drafted and waits for review.
- The line under an item carries its severity, then `Deps:` for items it waits on and `Card:` for the Tether Board card that discusses it.
- A resolved item is removed in the pull request that resolves it.

## From idea to Spec

**Ideas.md** holds possibilities. Each entry says what the idea is, why it is parked, and what would bring it back.

**Research/** develops an idea that has outgrown Ideas.md. It carries no authority.

- A topic is a folder with `<Topic>/<Topic>.md`. Topics that are worth more together can share a parent folder with a document of its own.
- Topics are split by what they wait for, not by subject, so one never holds up another.
- A topic that started as an idea keeps the original beside it as `Origin.md`, never edited. The entry leaves Ideas.md.
- Every topic has what is settled, open questions, findings and dependencies. A finding belongs to the document it changes.

| Status | Meaning |
|---|---|
| `Open` | Being researched |
| `Ready` | Cleared for the Spec, held by a dependency. It has an item in TASKS.md |
| `Promoted` | Landed in the Lens or Spec, which now holds |

A topic is ready when its questions are answered, not only listed, and its conclusions can be written as decisions.

**Lab/** answers what can't be settled by reasoning.

- Every attempt starts with an entry in `Lab/Log.md`: one question, what counts as a pass, and a time limit. The user approves the entry before any code.
- Running out of time is an answer.
- The verdict goes into the log and into the research or Spec that asked.
- The code is never built on.

## Verification

Limits, version numbers and platform facts are checked against official documentation. What couldn't be checked is marked as such.

## Pull requests

- Every feature or fix gets its own pull request to `main`. Never commit a feature or fix to `main` directly.
- One pull request holds one feature or one fix. Something unrelated that you notice along the way goes in its own.
- Open the pull request when the work is ready for review, without waiting to be asked.
- Merging is up to the user.

## Branches

Start each branch from the latest `main` and name it `<type>/<short-description>`.

| Type | For | Example |
|---|---|---|
| `feature/` | Something Stem couldn't do before | `feature/card-block` |
| `fix/` | Something that didn't work as intended | `fix/offline-save` |
| `docs/` | The Lens, specs and other documents | `docs/lens-scope` |
| `refactor/` | Code restructured with no change in behaviour | `refactor/board-store` |
| `chore/` | Tooling, dependencies and setup | `chore/update-dependencies` |
| `spike/` | An experiment to learn from, not meant to be merged | `spike/block-plugins` |

- Write the description in lowercase with hyphens, two to four words, naming the result rather than the activity.
- When a branch does more than one of these, name it after its main purpose.
- If a tool assigns a generated branch name, rename the branch before opening the pull request.
