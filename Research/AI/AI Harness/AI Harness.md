Status: Open

# AI Harness

How an AI reads and changes a board in Stem, and what makes that reliable. A harness is everything around the model: the loop that calls it, the tools it is given, and the checks on what it does.

Three approaches are compared:

- **AI-native:** Stem runs the loop itself and calls a model directly.
- **MCP:** Stem offers its boards as tools, and an AI app such as Claude Desktop runs the loop. MCP, the Model Context Protocol, is the open standard between the two.

- **Hosted harness:** Stem starts the AI provider's own agent program, such as Claude Code or Codex, and shows the conversation in its own window. The provider's program runs the loop, and reaches the board through the same MCP tools.

The first two came first, and the comparison table covers only them. The third is in [Chat, sessions and artifacts](#chat-sessions-and-artifacts).

## Settled

The requirements in the table come from the Lens and the Spec. Every option has to meet them.

| Requirement | Source |
|---|---|
| Any AI service works on a board | [Foundation § Scope](../../../Lens/Foundation.md#scope) |
| What an AI adds is a contribution, and stays one | [Origin never changes](../../../Lens/Principles.md#origin-never-changes) |
| AI edits contributions freely, and asks before it changes what you authored | [Foundation § Ownership](../../../Lens/Foundation.md#ownership) |
| Settling things is yours | [Some acts are only yours](../../../Lens/Principles.md#some-acts-are-only-yours) |
| A change waits while you work on the block, lands whole or not at all, and one undo takes it back. Where both changed the same thing, yours holds | [Changes from outside wait for you](../../../Lens/Principles.md#changes-from-outside-wait-for-you) |
| You can see what an AI did | [AI's work is visible](../../../Lens/Principles.md#ais-work-is-visible) |
| Nothing leaves without your informed consent, and you know exactly what is sent | [Foundation § Ownership](../../../Lens/Foundation.md#ownership) |
| No failure loses a thought, offline included | [A thought is never lost](../../../Lens/Principles.md#a-thought-is-never-lost) |
| An AI can read any item as plain text | [Items § Plain text](../../../Spec/Features/Items.md#plain-text) |

**Through MCP, it is enough for now that Stem shows what it gave the AI app.** Stem can't see what the app sends on to its model, and says so when you give an app access. This keeps MCP as the first way in.

## Proposal

**A hybrid, built in a fixed order. The guarantees live in Stem, not in either way of connecting.**

```
AI apps ───────────── MCP ────┐
Hosted harness ────── MCP ────┼──► Change core ──► Storage
Stem's own loop ──── direct ──┘    checks, origin, approval,
                                   undo, log
```

1. **The change core.** One small set of typed operations, and the only way any AI changes a board.
2. **MCP, on a small server of your own.** The first way in, because the user's daily work needs the board online. See [A door on the internet](#a-door-on-the-internet). MCP on the computer itself follows, for working offline.
3. **The hosted harness,** after the browser window in [Order](#order) has been tried, with the chat space, sessions and artifact preview. Through a [runner](#a-runner), so a phone can show it too.
4. **Stem's own loop,** if it is still needed: for phones, or for a service without an agent program. It calls the core directly and not through MCP.
5. **Stem as an MCP client,** for files, the web and other outside tools. Only Stem's own loop needs it, because a hosted harness brings these.

Only the order and the core are firm parts of the proposal. Which SDK is used is a preference, and waits for the tech stack.

### Why the core comes first

Neither approach makes a model predictable. The same request can lead to different tool calls on two runs. What can be made predictable is how a change is checked and applied, so that part belongs to Stem and is shared by both.

The prototype reached the same answer. In Tether Board an AI first wrote whole boards, and its writes were lost when the app saved over them. The fix was an inbox of small changes that are safe to repeat and apply all or nothing. ([Change inbox](https://github.com/thomTHORNE/tetherboard/blob/main/docs/proposals/agent-change-inbox.md))

### Why not MCP alone

- **Phones.** Claude's mobile app reaches your own MCP server only from Anthropic's cloud, so the server has to be on the public internet and able to read your boards.
- **AI conversations inside Stem.** MCP had a way for a server to borrow the AI app's model, called sampling. It is deprecated, and the specification says to call model services directly instead.
- **Consent.** Stem sees what it hands to the AI app, not what the app sends on or which other tools it has. That is enough for now, and Stem's own loop closes the gap later.

### Why not AI-native alone

- **It rebuilds what you already have.** Chat, model choice, history and web search exist in the AI apps you use.
- **It needs API keys.** Anthropic doesn't let third-party products offer claude.ai login without approval.
- **Every AI service needs its own adapter,** tested separately.

## Ways to use an AI

What decides whether a way works is where the harness runs, not where the model runs. A harness on your computer reaches Stem directly. One in the provider's cloud needs a door to Stem on the internet.

| Way | Harness runs | How it reaches the board | Chat in Stem | Feasible |
|---|---|---|---|---|
| **A local open-weight model,** through a harness such as OpenCode | Your computer | Local MCP | Yes, through ACP | Yes. Works offline, and nothing leaves the computer. How well such a model handles a board has to be tested |
| **A frontier model,** through an app on your computer such as Claude Desktop | Your computer | Local MCP | No, in the app | Yes |
| **A frontier model,** through a hosted harness such as Claude Code | Your computer | Local MCP | Yes | Yes, with the open question on subscriptions |
| **An AI in the cloud,** from an app on a computer or phone | The provider's cloud | A door on the internet | No, in the app | Yes, with a server that can read your boards |
| **A phone that controls a session on your computer** | Your computer | Local MCP | No, in the provider's app | Yes with Claude Code, while the computer is on and Stem runs |
| **A browser window in Stem,** opened on the provider's page | The provider's cloud, or your computer | Nothing by itself. Local MCP, when the page steers a session on your computer | Yes, as the provider's page | Probably. Not tested |

A normal chat in Claude Desktop counts as local: the model is in the cloud, but the app on your computer makes the connection.

### A browser window in Stem

Proposed by the user. Stem opens a page such as claude.ai in a window of its own.

- **What it brings:** chat, sessions, artifacts and ordinary chats, without building any of them.
- **What it doesn't:** a way to the board. Claude's page for code sessions can steer a session on your computer, and that session reaches the board through local MCP. Together they give a chat inside Stem that can change a board.

**Limits**

- It looks like the provider's page, and each provider has its own.
- Stem can't see the conversation, and doesn't read it. Text copied from it arrives as a paste.
- Google blocks its sign-in inside other apps, so another way to sign in is needed.
- The provider can change the page or not allow this. No statement from Anthropic was found.
- The page has to be unable to reach Stem, as with artifacts and patterns.
- Tauri marks several web pages in one window as unstable, so Electron is stronger here.

### A door on the internet

| Option | Gain | Cost |
|---|---|---|
| **A relay to your computer.** It passes requests on to the running Stem and stores nothing | Boards stay on your devices | The computer has to be on, and there is a public address to protect. The AI service sees what it asks for, as always |
| **A server that holds your boards readable** | Works with every device off | Gives up sync that the server can't read |
| **None** | Nothing to protect | No AI in the cloud |

Proposal: a small server of your own that holds your boards readable. The user's daily work on *CLB—First version #24* starts with a cloud session and goes on from a phone, with the computer off. Only this option supports that.

- **One server does two jobs.** It keeps your devices in sync, and it is the connector an AI uses.
- **It covers local sessions too.** A connector on your Claude account is also there in Claude Code on your computer.
- **Every device keeps a full copy** and works offline.
- **The change core runs on the server as well,** with the same rules as in the app. That favours one language for both.
- **The price:** you and the host can read your boards. Nothing in the Lens forbids that, as long as you agree to it knowingly.

**What the server is.** A computer that is always on and online, usually a rented one.

| Kind | Upkeep | A runner on it |
|---|---|---|
| **A small rented Linux machine** | Updates | Possible |
| **A ready-made service,** such as Cloudflare | None | Not possible |
| **A computer at home** | All of it | Possible |

Proposal: the Linux machine. It keeps every route open and isn't tied to one provider. Prices were not compared.

A synced folder such as Google Drive is no place for the database itself. It copies whole files and doesn't know that one is open, so devices can overwrite each other or damage the file. It does suit backups.

### Approving from a phone

Approval is given only in Stem. When you control a session from a phone, a change to something you authored waits until you open Stem. To approve it on the phone, sync has to carry waiting changes too, and not only boards. With a server of your own, it does.

### Order

1. **A small server of your own** brings sync, an AI in the cloud, an app on your computer, and a phone that controls a session. The chat stays in the AI's app.
2. **The browser window,** if the test passes, shows the AI app's own cloud sessions in Stem. The provider keeps running them.
3. **The hosted harness,** with a [runner](#a-runner) on your computer, brings a chat that Stem draws on every device, for local sessions.
4. **A runner on your server,** only if the browser window isn't enough for cloud sessions.
5. **Local MCP** adds working offline, with a local model.

The user's workflow works from the first step on, through the AI's own app. So the chat can take its time.

## Chat, sessions and artifacts

MCP alone gives none of the three: the conversation stays in the AI app. With a hosted harness all three are possible on computers.

| | MCP alone | Hosted harness | Who does what |
|---|---|---|---|
| **Chat space** | No. You talk in the AI app's window | Yes | The harness streams text, tool calls and permission requests. Stem draws them |
| **Sessions** | No. They belong to the AI app | Yes | The harness stores, lists, resumes, renames, forks and deletes them. Grouping them, and tying one to a board, is Stem's |
| **Artifact preview** | In the AI app only | Yes | The AI writes a file or sends a page through a tool. Stem shows it in a closed-off frame |

**What it keeps.** The loop, the models and the sign-in are the provider's. The board is still changed only through the change core, so every guarantee below holds.

**What it costs**

- **The agent program has to be installed,** and you sign in to it once.
- **A phone can't start such a program.** It shows a session that runs elsewhere, through a [runner](#a-runner).
- **The program brings tools of its own,** such as files and commands. Stem has to pass its permission requests to you, and start it with as few rights as possible.
- **Stem still can't see everything that is sent.** The program talks to the AI service itself, as an AI app does.
- **Stem sees only the sessions of that program,** not your chats in the Claude or ChatGPT app.
- **The programs change often,** and each has its own way of talking.

### A runner

A small program of Stem's that starts the agent program and passes the conversation on through your server.

```
Stem on any device ↔ your server ↔ runner → agent program → project files
                                                          → board
```

The phone never runs the AI. It shows the chat, as the computers do. Where the runner stands decides what it can do:

| Where the AI runs | Computer off | Paid with | For |
|---|---|---|---|
| **Runner on your computer** | No | Your subscription | Your files, running build and browser |
| **Runner on your server** | Yes | Your subscription | Work on a remote repository |
| **Anthropic's service for apps,** Managed Agents | Yes | API key | Only Claude, in beta |
| **Claude's own cloud sessions** | Yes | Your subscription | Not for a chat in Stem. They can be started and sent a message, but no documented way to list or read them was found |

Proposal: a runner on the computer, for local sessions. For cloud sessions, the browser window comes first, because a runner on the server rebuilds what the provider already runs: fresh workspaces, sessions kept apart, and upkeep.

**Artifacts** are kept on the server, so every device can list them.

**A runner can reach files and run commands.** It starts with few rights, and every further one is asked for in Stem. On the server it also has to be kept apart from your boards.

### Two ways to talk to the program

| Way | Gain | Cost |
|---|---|---|
| **Each provider's own interface** | Everything it can do | One adapter per provider |
| **ACP,** the Agent Client Protocol, an open standard between an editor and an agent | One connection for Claude Code, Codex, Gemini CLI and GitHub Copilot CLI | Claude Code and Codex need an adapter in between, and a second version of the standard is being drafted |

Proposal: ACP, because Stem should work with any AI service. The adapter for Claude is built on the Agent SDK, so the finding on subscriptions has to be settled for it first.

### What is left to design

Where the chat sits, and how it, the list of sessions and the artifacts look, is decided when Stem's interface is designed. Stem draws all of it from what the harness sends, so none of the architecture here depends on the answer.

### What it asks of the tech stack

- **Starting a program on the computer.** An installed web app can't.
- **A frame that can't reach Stem,** for artifacts. This is the same question as [keeping a pattern separate](../../Tech%20Stack/Tech%20Stack.md#keeping-a-pattern-separate), so one answer serves both.

## Comparison

| | AI-native | MCP | Hybrid |
|---|---|---|---|
| **Predictability** | Stem controls the prompt, the model and the loop | The AI app controls all three | The core behaves the same for both |
| **Tool-call accuracy** | Strict schemas, where the service supports them | Depends on the AI app, so Stem has to check everything | The core checks everything |
| **Error recovery** | Stem decides when to retry and when to stop | The app decides, and a lost reply can repeat a write | Repeating a change is safe in both |
| **State** | Stem keeps the conversation | The app keeps the conversation, Stem keeps the board | Board state in one place |
| **Any AI service** | One adapter per service | Any app that supports MCP | Both |
| **Phones** | Yes | Not with a server on your computer | Yes, once the loop exists |
| **Consent** | Stem knows the exact request | Stem knows only what it handed over | The strict path exists for when it is needed |
| **Isolation** | Stem decides every tool the model has | The app may have files, web and other servers | Strict in the loop, limited through MCP |
| **Tracing** | The full run | Only Stem's side | One log for both |
| **Evaluation** | Fully automatic | Has to be run per AI app | One set of tasks for both |
| **Speed and tokens** | Stem controls context and caching | Tool definitions and one local step are added | Depends on the path |
| **Extending it** | New tools and services are Stem's work | New AI apps come for free | New tools are written once |
| **Maintenance** | Highest | Lowest | Medium, as long as there is one core |

Speed has not been measured. The local step is expected to be small beside a call to a model.

## Blueprint

### Tools

| Tool | Does | Changes the board |
|---|---|---|
| `list_boards` | Lists the boards this AI app was given | No |
| `read_board` | An outline: titles, layouts, patterns, status, links, origin | No |
| `read_items` | The plain text of chosen items, in pages | No |
| `search` | Finds items on those boards | No |
| `propose_change` | Sends one change, made of one or more operations | Yes |
| `get_change` | Says what became of a change | No |

There is one tool that writes, so there is one place to check. The operations it accepts can start with adding a card and adding a comment, and grow without a new tool.

Few tools also keep the instructions short. To write to Tether Board safely, an AI reads a format document of 48 KB first. Typed tools carry those rules themselves.

### What happens to a change

| Outcome | Meaning | What the AI can do |
|---|---|---|
| Applied | It is on the board, as one undo step | Go on |
| Waiting | You are working on that block | Go on, and ask later |
| Needs approval | It touches something you authored | Go on, and ask later |
| Declined | You said no | Not send it again |
| Rejected | It broke a rule. Nothing changed | Read the reason, correct it once |

### Guarantees

| Guarantee | How |
|---|---|
| **Checked** | The core checks every change against its schema and rules, whatever the AI app or model says about it |
| **Origin** | The core stamps it. No operation has a field for it, and sending one is rejected |
| **Approval** | Asked and answered only in Stem. An AI app's own confirmation comes on top and never counts as yours |
| **Settling** | No operation resolves a conversation or approves a change |
| **Safe to repeat** | A change has an id, kept in the same save as its effect. The same id again returns the first outcome |
| **No doubles** | A model that starts over may invent a new id. An identical change sent shortly after is flagged, not applied twice |
| **No overwriting** | A change names the version it read. If you changed the same thing since, yours holds |
| **Approval stays valid** | If the item changed between the request and your answer, Stem asks again with the new text |
| **Access** | Per board and per AI app, off until you give it |
| **Hostile text** | Board content is returned as data, labelled with its origin. Stem's own tools never reach the internet |

### Failures

| Failure | Behavior |
|---|---|
| The reply to a change is lost | The AI sends it again with the same id, and gets the first outcome |
| Stem crashes while applying | The save is whole or absent, so the change is too |
| Stem is closed | The tool says so at once. Whether it should work anyway is an open question |
| No connection, or the AI service is down | The board works as usual. Nothing is half applied |
| The model sends an invalid change | Rejected with a reason. After repeated rejections it stops and tells you |
| The AI app uses an older MCP version | Stem answers in that version |
| In Stem's own loop, a service fails | It retries the same service. Another service needs your consent, because your thinking would go somewhere new |
| In Stem's own loop, a reply is cut off or refused | None of its tool calls run |

### What you can see

A log on your device holds what each AI app read, what it changed, and the outcome. It serves three purposes: AI's work is visible, problems can be traced, and you know what was handed over.

The log stays on the device. Trace export is off, because traces carry the content of your boards.

### Evaluation

1. **Without a model.** The rules, MCP's own conformance tests, and forced crashes in the middle of a save. All of it passes, every time.
2. **With a scripted model.** Known bad calls, doubles and outdated edits are replayed.
3. **With real models.** Start with 20 to 50 tasks taken from real work in Tether Board. Each runs several times per AI app, from a clean board, and counts only if every run passes. The board at the end is judged, not the route to it.
4. **Never acceptable.** One wrong origin, one unapproved change to something authored, or one lost thought fails the version.

The third step runs again when a tool description, an SDK or a model changes.

## Open questions

- **Where does the server run, and what does it cost?** It has to be able to run programs, if a runner is to stand there.
- **Do Anthropic's terms cover a subscription on a server of your own?** They don't address it directly.
- **How do you sign an AI in to your server,** and take its access away again?
- **Does an AI need Stem to be open?** One program writing to storage is the simplest way to lose nothing. Working while Stem is closed needs a part that always runs.
- **Can the AI app's connection reach the running Stem safely?** Lab candidate. Pass: one writer and no lost or doubled change after 100 forced crashes, on macOS, Windows and Linux.
- **Do different AI apps use the same tools well?** Lab candidate. Pass: two apps, every task, five of five runs.
- **Does a subscription cover ACP's adapter for Claude?** See the finding on subscriptions. The fallback is to start the Claude Code program directly.
- **Can the hosted program be limited to Stem's tools?** Lab candidate. Pass: with no other rights given, it reads a board, proposes a change, and fails to read a file or run a command.
- **Does the browser window work?** Lab candidate, for both Tauri and Electron. Pass: you can sign in to claude.ai, steer a session on the computer that changes a board, and the page can't reach Stem.
- **Is a local model good enough?** Lab candidate. Pass: the same tasks as in [Evaluation](#evaluation), on one of the user's computers, five of five runs.
- **Can a session hosted in Stem be continued from a phone?** Claude's docs name the terminal, the desktop app and VS Code as places to start from, and no other apps.
- **How does approving feel while you talk to the AI in another window?**
- **Can Stem's own loop run on a phone,** inside the shell that is chosen?
- **What is text you copy from an AI app into Stem?** With MCP the conversation is outside Stem, so this happens more. Discussed in *CLB—Lens #37*.
- **May an AI act without being asked?** Discussed in *CLB—Lens #36*. Nothing here depends on the answer.

## Findings

**For the Data Model.** The proposal needs things it doesn't define:

- A comment has no origin. An AI that comments needs one.
- A link has no origin.
- Nothing holds a change: its id, its outcome, and what undoes it.
- Nothing holds which AI app may reach which board.
- Nothing holds the version an edit was based on.

**MCP**, checked on 1 January 2027:

- **The current version, 2026-07-28, broke with the ones before it.** It dropped sessions and the opening handshake. Since then a deprecated feature stays for at least twelve months. [Changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [Deprecated](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- **A lost reply is not a failed change.** The specification says the tool may already have run, and that calling it again can repeat its effect. It no longer has a way to resume a broken reply. [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- **Both versions have to be supported.** Claude Code uses the new one where it can and the older one otherwise. Anthropic's Agent SDK still depends on the older package. A server that only knows one fails with an app that only knows the other. [Versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [Claude Code](https://code.claude.com/docs/en/mcp)
- **The SDKs are stable but move fast.** TypeScript is at 2.6.0 and Rust at 3.17.1, both in the top support tier. The older TypeScript package is promised fixes only until about the end of January 2027. [TypeScript](https://www.npmjs.com/package/@modelcontextprotocol/server) · [Older TypeScript](https://www.npmjs.com/package/@modelcontextprotocol/sdk) · [Rust](https://crates.io/crates/rmcp)
- **Its own way of asking you something can't carry approval.** An AI app may not support it, and Claude Code can be set to answer without showing it.
- **A tool's own description of itself is only a hint.** Whether it reads or writes is not guaranteed by the protocol.
- **A local connection is not a wall.** The AI app and the local part run with the same rights on your computer. [Local servers](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security)
- **Large replies leave the conversation.** Claude Code moves a text result over 50,000 characters into a file by default. *CLB—Cognition* is already 59 KB, so boards have to be read in parts.
- **Claude connects to your own remote server from its cloud, on every client.** A server set up locally in Claude Desktop is separate and stays on your computer. [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

**Building the loop**, checked on 1 January 2027:

- **Vercel's AI SDK is the strongest candidate.** It works with many services and has approvals and a fake model for tests. Its last three major versions came about six months apart. Once tracing is set up, it records inputs and outputs unless told not to. [AI SDK](https://www.npmjs.com/package/ai)
- **Claude Agent SDK ties Stem to one service.** It runs the Claude Code program underneath. [Overview](https://code.claude.com/docs/en/agent-sdk/overview)
- **OpenAI Agents SDK is still below 1.0.** [Package](https://www.npmjs.com/package/@openai/agents)
- **Strict schemas aren't a full guarantee.** With Claude they hold only when the reply ends in a tool call, and other services differ. The core has to check regardless. [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- **Text an AI reads can carry instructions.** Anthropic's advice is to return it as labelled data, give the AI the least access that works, and test with hostile text. [Prompt injection](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)
- **20 to 50 tasks from real failures are enough to start evaluating.** [Agent evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

**Remote and cloud use**, checked on 1 January 2027:

- **A phone that controls Claude Code keeps the computer's files and MCP servers.** The computer has to stay on. It needs a paid plan, not an API key, and the conversation is stored with Anthropic while connected. [Remote Control](https://code.claude.com/docs/en/remote-control)
- **A cloud session of Claude Code runs on Anthropic's machines** and goes on when your computer is off. It can use your connectors. [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- **Connectors work in cloud sessions and in local ones.** With a Claude account they are there in Claude Code without setting up anything more. That a connector of your own works in a cloud session is implied by the docs and not said outright. [MCP](https://code.claude.com/docs/en/mcp)
- **Connectors reach a server from Anthropic's cloud, on every client,** so it has to be on the public internet. A private tunnel exists only for organizations on Enterprise. [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- **A cloud session can use a folder on your computer** through Claude Desktop. Whether it could reach Stem that way isn't stated. [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)

**Hosting a harness**, checked on 1 January 2027:

- **Anthropic lets a product run Claude Code with your own subscription, under conditions.** The program is unmodified, you sign in through Anthropic's own flow, and the product doesn't pass on or resell the use. Claude.ai login inside another app is not allowed. [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- **Products built on the Agent SDK should use an API key,** the same page says. The permission above names the Claude Code program, not the SDK. Whether an app only you use falls under this isn't stated.
- **Claude's sessions can be managed from outside.** The Agent SDK lists, reads, renames, tags, forks, resumes and deletes them. They are files on your computer. [Sessions](https://code.claude.com/docs/en/agent-sdk/sessions)
- **Claude Code can be driven by another program without changing it.** It takes and returns a stream of messages, continues an earlier session, and hands permission requests over. [Headless](https://code.claude.com/docs/en/headless) · [Command line](https://code.claude.com/docs/en/cli-reference)
- **Claude's cloud sessions can be started and sent a message from outside.** Listing or reading them isn't documented. [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web)
- **Permission requests can be answered by the app around it,** except where a rule has already allowed or denied the call. [Permissions](https://code.claude.com/docs/en/agent-sdk/permissions)
- **ACP's adapters are active.** Claude's is at 0.120.1 and Codex's at 2.18.0, both under Apache 2.0. [Claude](https://www.npmjs.com/package/@agentclientprotocol/claude-agent-acp) · [Codex](https://www.npmjs.com/package/@agentclientprotocol/codex-acp)

**Not verified.** These come from search summaries, because the pages couldn't be opened:

- ACP works with Claude Code, Codex, Gemini CLI and GitHub Copilot CLI. Listing and resuming sessions is optional in its first version, and required in the draft of its second. [Agents](https://agentclientprotocol.com/get-started/agents.md) · [Session list](https://agentclientprotocol.com/protocol/v1/session-list)
- Codex offers a local server for other apps, with sign-in through ChatGPT and a list of stored conversations. [App server](https://learn.chatgpt.com/docs/app-server)
- Zotero warns that keeping its database in a synced folder is extremely likely to damage it. [Zotero](https://www.zotero.org/support/kb/data_directory_in_cloud_storage_folder)
- Cloudflare's free plan includes small servers with an SQLite database of their own, and MCP. A candidate, not compared with others. [Cloudflare](https://blog.cloudflare.com/building-ai-agents-with-mcp-authn-authz-and-durable-objects/)
- Open apps with a chat and sessions for Claude Code exist, such as CloudCLI. Its license (AGPL) makes it something to learn from, not to copy. [CloudCLI](https://github.com/siteboon/claudecodeui)
- Anthropic's Managed Agents let an app create, list and stream sessions. In beta. [Sessions](https://platform.claude.com/docs/en/managed-agents/sessions)
- Google blocks its sign-in in embedded web pages, in apps on computers too. [Explanation](https://browserinsight.net/blog/google-sign-in-disallowed-useragent)
- Adding a web page to a Tauri window needs a feature marked unstable. Nothing was found on phones. [Webview](https://v2.tauri.app/reference/javascript/api/namespacewebview/)
- OpenCode speaks ACP, and uses the MCP servers from its own settings. [ACP support](https://opencode.ai/en/docs/acp)
- Codex on a computer can be controlled from the ChatGPT app on a phone. It is set up in ChatGPT's desktop app on macOS or Windows, not from Codex's command line. [Remote connections](https://learn.chatgpt.com/docs/remote-connections)
- Open-weight models that handle tools are said to start at about 8 GB of memory, with better ones at 16 GB. The sources are blogs and disagree on models. [Local models](https://localaimaster.com/blog/best-ollama-models-tool-calling)
- An MCP server can show a small interface of its own inside Claude. A board preview could appear there. [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)

- ChatGPT's desktop app can run local MCP servers. Confirm this before counting on it as the second AI app. [ChatGPT](https://learn.chatgpt.com/docs/extend/mcp?surface=desktop)
- In one large test with real MCP servers, the best model completed 62.3% of the tasks when it was published, and most failures were in reasoning and not in the tool calls. It measures models, not MCP. [MCP-Atlas](https://arxiv.org/html/2602.00933)

## Dependencies

- **Requires:** Tech Stack, because it decides the language of the core and how a local part is shipped. Storage, because a change and its effect are saved together.
- **Required by:** AI.
- **Informs:** how an AI connects to Stem in the first version, in [TASKS.md](../../../TASKS.md) `#1.1`.
