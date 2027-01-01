Status: Open

# Tech Stack

What Stem is built with, so that it runs on five systems, stays fast on a full board, and can take in a new pattern without an update.

Facts were checked on 1 January 2027. How well each one was checked is under [Sources](#sources).

## Settled

- Stem runs on macOS, Windows, Linux, Android and iOS.
- Performance is among the top requirements.

## Recommendation

A proposal, not a decision. It holds only if the test in [Lab/Log.md](../../Lab/Log.md) passes on phones.

**Stem is a web app written in TypeScript, held by Tauri 2 on all five systems, with its own SQLite file on each device.**

| Layer | Proposal | How firm |
|---|---|---|
| Interface | Web tech, in TypeScript | Firm, unless phones fail the test |
| Shell | Tauri 2 | Likely. The test decides |
| Board | Stem's own canvas, which draws only what is on screen | Firm |
| Storage | One SQLite file, written by the native side, with a record of every change | Firm |
| Interface framework | Svelte 5. React 19 would do as well | A preference |
| Sync | Chosen when the second device comes | Open |

**If the test fails, the result says where to go:**

| Result | Then |
|---|---|
| Passes everywhere | Tauri 2 |
| Fails on Linux only | Tauri 3 with its own Chromium on computers, if it is stable by then. Otherwise Electron for computers and Capacitor for phones |
| Fails on macOS or Windows | The same |
| Fails on a phone | Web tech is out. Flutter, and how patterns work has to be thought through again |

**A wrong choice of shell is cheap, a wrong choice of web tech is not.** The same web app runs in Tauri, Electron and Capacitor, so changing the shell replaces only its native side. Moving to Flutter starts over. That is why the phones are tested first.

## What decides it

| Requirement | From | What it asks of the stack |
|---|---|---|
| Five systems | [Scope](../../Spec/Scope.md#platforms) | One codebase, or as close to it as possible |
| A full board is as fast as a new one | [Keeping has no price](../../Lens/Principles.md#keeping-has-no-price) | The cost follows what is on screen, not what is on the board |
| No failure loses a thought | [A thought is never lost](../../Lens/Principles.md#a-thought-is-never-lost) | Storage that no system clears by itself, and that saves a change completely or not at all |
| A new pattern without a new version | [Patterns](../../Spec/Features/Patterns.md#making-and-changing-a-pattern) | Code or a description that loads while Stem runs, on phones too |
| A pattern can't hide an origin, break undo or reach outside | [Patterns](../../Spec/Features/Patterns.md#what-stem-handles-and-what-a-pattern-brings) | A pattern runs separated from Stem |
| Nothing leaves without consent | [Ownership](../../Lens/Foundation.md#ownership) | Sync that the server can't read, or no server |
| An AI can reach files later | [AI](../AI/AI.md) | A native part on the computer |

Your own patterns may come after the first version, but they decide the stack now. In web tech they can be added later. In Flutter or Compose, adding them later may mean building Stem again.

## Candidates

| | Computers | Phones | New patterns | Main risk |
|---|---|---|---|---|
| **Tauri 2** | System web view | System web view | Web code, loaded at any time | Linux |
| **Tauri 3** | System web view or its own Chromium | System web view | Web code, loaded at any time | Still alpha |
| **Electron with Capacitor** | Its own Chromium | System web view | Web code, loaded at any time | Memory, and two shells to maintain |
| **Flutter** | Its own engine | Its own engine | Hard to add after the build | Custom patterns |
| **Compose Multiplatform** | Its own engine | Its own engine | Hard to add after the build | Custom patterns |
| **Installed web app** | The browser | The browser | Web code, loaded at any time | Storage belongs to the browser, and no access to files for an AI |

**When each would win**

- **Tauri 3:** once it is stable, if the system web view fails on a computer.
- **Electron with Capacitor:** if a computer fails before Tauri 3 is stable. Every computer then has the same Chromium.
- **Flutter:** if web tech is too slow on a phone.
- **Compose Multiplatform:** in the same case, if Kotlin is preferred to Dart. It has the same problem with patterns.
- **Installed web app:** to have Stem on the iPhone early, without a paid Apple account.

## Analysis

### Web tech or an engine of its own

Patterns decide this. Web code can be loaded while an app runs, and that is how it is meant to work.

Flutter has two ways around its limit, and neither is enough today:

- **`flutter_eval`** runs Flutter code that is loaded later, on all five systems. It supports only part of Flutter and has a single publisher.
- **Loading code later as part of Flutter itself** is something its 2026 roadmap explores. It isn't promised, and the platforms aren't named.

Showing patterns in a web view inside Flutter doesn't help either: Flutter's own web view package lists Android, iOS and macOS, not Windows or Linux.

What Flutter has in its favour is drawing. Its own engine is now the default on all three computer systems, so a board would look and move the same everywhere.

### Which shell

**Tauri is one shell for five systems.** Its plugins for SQL, files, dialogs, opening links and being opened by a link all list Android and iOS. The updater doesn't, so phones get new versions another way.

**Linux is its weak spot.** Tauri uses WebKitGTK there. Its docs describe blank windows, flicker and crashes, mostly with NVIDIA. One common fix gives up the faster way of drawing.

**Tauri 3 may remove the need for Electron.** It lets an app carry its own Chromium on macOS, Windows and Linux. Phones keep the system web view.

- The first alpha came out on 12 September 2026, and no date for a stable version was found.
- It makes the app hundreds of megabytes larger and uses more memory.
- An app runs one or the other, so computers with Chromium and phones without need separate setups.

**Electron is mature, and asks for upkeep.** Six major versions came out between January and October 2026. Each is supported for about half a year, so Stem would have to follow along to stay secure. It also needs Capacitor for phones, which means two native sides for storage, files and links.

### The board

- **Draw only what is on screen.** In Tether Board, the prototype, every card is drawn. No shell fixes that.
- **Move the whole canvas as one layer while it pans or zooms,** and redraw the cards once it settles. Felt describes the same approach for its maps.
- **Cards coming in at the edge can stutter too.** Obsidian users report it at around 100 cards. So the test should pan fast across a full board, and not only look at a still one.
- **Ready-made canvases are a fallback.** tldraw needs a licence key in production, and its free hobby licence shows a watermark. xyflow is MIT and free.

### Interface framework

This is a preference, and matters less than the rest. Patterns don't depend on it if they use plain web standards.

Svelte 5 is proposed because changing one item in a long list leaves the others alone, which suits a board. React has the larger ecosystem. Solid 2 works like Svelte here, but only came out on 17 November 2026.

### Storage

- **One SQLite file per device.** An item can move between boards, and a database can be shown on another one, so one file per board breaks easily. Other programs can open SQLite.
- **The native side writes it, not the web view.** What a browser stores is under the browser's rules: WebKit clears a site's storage after seven days of use without a visit, with an exception for web apps on the home screen. How this applies inside an app's web view was not checked. A file of Stem's own avoids the question.
- **Stem's own commands, not Tauri's SQL plugin.** One action often changes several records, and has to be saved completely or not at all. The plugin offers no way to group changes from the web side.
- **Every change is recorded by field,** with its time and device, and a deletion is a record too. Sync, undo and the trace of an AI's edit can all build on that. It is cheap at the start and hard to add later.

### Sync

If two devices changed the same thing, the Lens asks that neither one's thoughts disappear. Most sync tools keep the newest version and hide the other. **So whichever one is chosen, Stem has to show that there were two.**

| | For | Against |
|---|---|---|
| **Evolu** | Encrypted from device to device, with a small server you can run yourself. Keeps every change. Stores in SQLite | Newest edit of a field wins. Lists browsers, React Native and Electron, but not Tauri. One main author, and three major versions since June 2025 |
| **Loro, Automerge or Yjs** | Merge text, so two edits of one card both survive. Maintained, and free | Each brings its own format beside SQLite. Encryption and the server are for Stem to add. Yjs lists a provider that encrypts |
| **Stem's own** | Fits the record of changes above, and nothing more than needed | The hardest part of Stem to get right, and to keep right |

Evolu is the closest to an encrypted server of your own. Two things stand in the way in Tauri: it keeps its data in the browser's storage, and one other project reports that this storage is missing in Tauri on Linux.

Ruled out: **cr-sqlite** has had no stable release since January 2024 and **Triplit** none since July 2025. The package **electric-sql** is deprecated in favour of a different one.

### Keeping a pattern separate

A pattern is written by an AI and runs beside your thoughts. Even your own needs limits, because the Spec says no pattern can hide an origin, break undo or reach outside.

**A plain frame is not enough in Tauri.** Its docs say that on Linux and Android it can't tell a request from an embedded frame apart from one by the app itself. A pattern in such a frame could reach whatever Stem can.

| Way | Gain | Cost |
|---|---|---|
| **Description only.** A pattern is a file that names its properties, sections, rules and look, and Stem draws it | Nothing to contain. The safest, and the fastest on a full board | A pattern can only look the way Stem allows |
| **Its own small JavaScript engine,** such as QuickJS. The pattern says what to draw, and Stem draws it | Real code, with no access to anything Stem doesn't hand over | Slower, and Stem needs a language for what to draw |
| **A locked frame** | A pattern can use the whole web | The gap above has to be closed first. Hundreds of frames on one board are probably slow |

Proposal: start with a description, and add the small engine when a pattern needs more. Figma moved the code of its plugins to QuickJS after a security problem with its earlier approach.

### Getting Stem onto your own devices

| | What it takes |
|---|---|
| **iPhone** | With a free Apple account, an app stops working after 7 days and has to be installed again. A paid account registers up to 100 devices of a kind a year |
| **Android** | Google is extending developer verification to all apps worldwide in 2027. Installing by cable stays exempt, and a free account covers up to 50 devices without ID |
| **App Store** | Only if Stem is ever published. See the finding on Apple below |

## Open questions

- **Speed.** Does a board with 500 cards stay smooth in a web view, on a phone above all? Lab: A full board in a web view.
- **Linux.** Is Tauri usable there, and on which machine is that tested?
- **The App Store.** Do your own patterns fit Apple's rule for mini apps, if Stem is ever published there?
- **Memory.** How much more does Electron use than Tauri with the same board?
- **Separation.** Can a pattern that is loaded later be kept from files, the network and the rest of Stem, on all five systems?
- **Description or code.** Can Idea and Learning be written as a description only?
- **Tauri 3.** When is it stable, and does its Chromium fix Linux?
- **Two versions.** How does Stem show that two devices changed the same thing?

**The Lab entry doesn't cover three of these yet.** Proposed additions: a loaded pattern tries to reach a file and the network and fails, the board is panned fast and not only step by step, and Linux also runs Tauri 3 with Chromium.

## Findings

- **The choice has two steps.** Web tech or its own engine comes first, and your own patterns decide it. Which shell holds the web app comes second, and can be measured, because the same app runs in both.
- **Patterns are equally easy to load in Tauri and Electron.** Both show web code. The difficulty belongs to Flutter and Compose, which build their code in advance.
- **Electron covers computers only.** Phones need a second shell such as Capacitor, around the same web app. [Electron](https://github.com/electron/electron)
- **On phones, Tauri and Capacitor draw the same way,** in the system's web view. Electron doesn't help there.
- **On Windows, Tauri uses WebView2, which is built on Chromium** like Electron. Electron's gain is on Linux, and to a lesser degree on macOS.
- **Apple limits code that is added later.** Its review rules bar an app from downloading code that changes its features (2.5.2), but allow HTML5 and JavaScript mini apps and plug-ins under conditions (4.7). Giving them native features needs Apple's permission (4.7.2). Web tech has a way in, but no guarantee. This concerns the App Store. [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- **Tauri's makers said at the 2.0 release that mobile isn't first-class yet.** That was in 2024. The main plugins list both phone systems today, but no newer statement was found. [Tauri 2.0](https://v2.tauri.app/blog/tauri-20/)
- **Electron uses more memory, but reports differ widely.** One small test on macOS measured 409 MB against Tauri's 172 MB, with almost the same startup time. [Comparison](https://dev.to/gethopp/tauri-vs-electron-performance-bundle-size-and-the-real-trade-offs-1el4)
- **Most of the slowness in Tether Board comes from its design.** In one rough measurement, a scroll step took 12 ms with 48 cards and 462 ms with 480.
- **Tether Board is TypeScript, with its logic kept apart from its interface,** by its own guide. Parts of that logic may carry over. Its code was not reviewed for this.

## Versions

From the package registries, on 1 January 2027.

| | Stable version | Published |
|---|---|---|
| Tauri | 2.13.1 | 13 December 2026 |
| Tauri 3 | None. 3.0.0-alpha.7 | 13 December 2026 |
| Electron | 45.8.3 | 30 December 2026 |
| Capacitor | 9.2.1, from iOS 16 and Android 8 | 22 December 2026 |
| Svelte | 5.64.0 | 30 December 2026 |
| React | 19.3.1 | 14 October 2026 |
| Solid | 2.0.6 | 20 December 2026 |
| rusqlite, SQLite for Rust | 0.44.0 | 10 December 2026 |
| Evolu | 8.30.0 | 21 November 2026 |
| Loro | 1.21.4 | 29 December 2026 |
| Automerge | 3.6.0 | 18 December 2026 |
| Yjs | 13.6.33 | 23 September 2026 |
| tldraw | 5.7.0 | 2 December 2026 |
| xyflow for Svelte | 2.1.0 | 10 December 2026 |
| flutter_eval | 1.0.1 | 30 November 2026 |

## Sources

**Read at the source**

- The npm, crates.io and pub.dev registries, for the versions above
- The published packages of Tauri's plugins, Capacitor and Evolu, for supported systems, transactions, and how Evolu keeps and merges changes
- [Tauri releases](https://github.com/tauri-apps/tauri/releases)
- [flutter_eval](https://pub.dev/packages/flutter_eval) and [webview_flutter](https://pub.dev/packages/webview_flutter)
- [Apple: developer accounts](https://developer.apple.com/support/compare-memberships/)
- [Android: developer verification](https://developer.android.com/developer-verification) and its [questions and answers](https://developer.android.com/developer-verification/guides/faq)
- [Yjs](https://github.com/yjs/yjs), for its encrypted provider

**Seen only as a summary or search extract.** To be read in full before the Spec relies on them.

- Tauri: [runtimes](https://v3.tauri.app/develop/webview-runtime/), [Chromium](https://v3.tauri.app/develop/cef/), [capabilities](https://v2.tauri.app/security/capabilities/), [Linux graphics](https://v2.tauri.app/develop/debug/linux-graphics/)
- Flutter: [2026 roadmap](https://flutter.dev/blog/flutter-darts-2026-roadmap), [version 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47), [Impeller](https://docs.flutter.dev/perf/impeller)
- [Electron: schedule](https://releases.electronjs.org/schedule)
- Evolu: [sync](https://www.evolu.dev/docs/sync), [supported systems](https://www.evolu.dev/blog/evolu-runs-its-own-sqlite-everywhere)
- [Missing browser storage in Tauri on Linux](https://github.com/tjdav/atoll-chat/pull/549), one project's report
- [Svelte: runes](https://svelte.dev/blog/runes)
- [tldraw: licence key](https://tldraw.dev/sdk-features/license-key)
- [Felt: making the map faster](https://felt.com/blog/from-svg-to-canvas-part-1-making-felt-faster)
- [Obsidian: slow canvas](https://forum.obsidian.md/t/canvas-sluggish-performance-issue-when-multiple-nodes-enter-exit-the-view/68609)
- [Figma: plugin security](https://madebyevan.com/figma/an-update-on-plugin-security/)
- [WebKit: storage limits](https://webkit.org/tracking-prevention/)
- [Apple: devices](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple's rule 4.7. Rule 2.5.2 was read at the source

**Not checked**

- Speed or memory of any candidate. Nothing was built or measured for this.
- React's side of the framework comparison, which is general knowledge.
- How well Tauri works on phones in daily use.

## Dependencies

- **Requires:** none.
- **Required by:** AI, because access to files depends on the shell.
