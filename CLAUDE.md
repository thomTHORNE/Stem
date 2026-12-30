# Stem

Stem is a personal tool for thinking. Read `Lens/Lens.md` first: it says what the project is judged through and which document holds when two disagree.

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
