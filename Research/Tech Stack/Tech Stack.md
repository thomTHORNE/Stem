Status: Open

# Tech Stack

What Stem is built with, so that it runs on five systems, stays fast on a full board, and can take in a new cognition type without an update.

## Settled

- Stem runs on macOS, Windows, Linux, Android and iOS.
- Performance is among the top requirements.

## Candidates

| | Computers | Phones | New types | Main risk |
|---|---|---|---|---|
| **Tauri** | System web view | System web view | Web code, loaded at any time | Linux |
| **Electron with Capacitor** | Its own Chromium | System web view | Web code, loaded at any time | Memory, and two shells to maintain |
| **Flutter** | Its own engine | Its own engine | Hard to add after the build | Custom types |
| **Compose Multiplatform** | Its own engine | Its own engine | Hard to add after the build | Custom types |

## Open questions

- **Speed.** Does a board with 500 cards stay smooth in a web view, on a phone above all? Lab: A full board in a web view.
- **Linux.** Is Tauri usable there, and on which machine is that tested?
- **The App Store.** Do your own types fit Apple's rule for mini apps, if Stem is ever published there?
- **Memory.** How much more does Electron use than Tauri with the same board?

## Findings

- **The choice has two steps.** Web tech or its own engine comes first, and your own types decide it. Which shell holds the web app comes second, and can be measured, because the same app runs in both.
- **Plugins are equally easy in Tauri and Electron.** Both show web code. The difficulty belongs to Flutter and Compose, which build their code in advance.
- **Electron covers computers only.** Phones need a second shell such as Capacitor, around the same web app. [Electron](https://github.com/electron/electron)
- **Apple limits code that is added later.** Its review rules bar an app from downloading code that changes its features (2.5.2), but allow HTML5 and JavaScript mini apps under conditions (4.7). Web tech has a way in, but no guarantee. This concerns the App Store. [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- **On phones, Tauri and Capacitor draw the same way,** in the system's web view. Electron doesn't help there.
- **On Windows, Tauri uses WebView2, which is built on Chromium** like Electron. Electron's gain is on Linux, and to a lesser degree on macOS.
- **Tauri warns about Linux.** Some graphics setups, most often NVIDIA, give glitches or a slow path. [Tauri: Linux graphics](https://v2.tauri.app/develop/debug/linux-graphics/)
- **Tauri's makers said at the 2.0 release that mobile isn't first-class yet.** That was in 2024. [Tauri 2.0](https://v2.tauri.app/blog/tauri-20/)
- **Electron uses more memory, but reports differ widely.** One small test on macOS measured 409 MB against Tauri's 172 MB, with almost the same startup time. [Comparison](https://dev.to/gethopp/tauri-vs-electron-performance-bundle-size-and-the-real-trade-offs-1el4)
- **Flutter draws with its own engine on all five systems.** [Impeller](https://docs.flutter.dev/perf/impeller)
- **Most of the slowness in Tether Board, the prototype, comes from its design.** It draws every card. In one rough measurement, a scroll step took 12 ms with 48 cards and 462 ms with 480. No shell fixes that, only drawing what is on screen.

## Dependencies

- **Requires:** none.
- **Required by:** AI, because access to files depends on the shell.
