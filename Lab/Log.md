# Lab log

Every attempt and where it stands. The conventions are in [CLAUDE.md](../CLAUDE.md#from-idea-to-spec).

Status is parked, running, done or retired. Done means the verdict is in. Retired means the product covers the same ground and the code is deleted.

---

## A full board in a web view

Parked

Question: does a board with 500 cards stay smooth when only what is on screen is drawn?
Pass: moving around takes at most 16 ms per step and typing has no visible delay, on the MacBook Air, a Windows PC, an Android phone and the iPhone.
Time limit: two days.
Needs: builds run on the user's devices.
Feeds: Research/Tech Stack.
Code: Lab/full-board/
Stakes: a fail on phones rules out web tech, and with it both Tauri and Electron.
Notes: one web app, in Tauri and in Electron on the computers, so speed and memory are compared on the same board. A new pattern is loaded while it runs. Linux needs a machine first.
