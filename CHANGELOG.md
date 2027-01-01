<p align="center"><a href="CHANGELOG.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lang-en-on-dark.svg"><img src="assets/lang-en-on-light.svg" alt="English" height="30"></picture></a><a href="CHANGELOG.zh-CN.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lang-zh-off-dark.svg"><img src="assets/lang-zh-off-light.svg" alt="简体中文" height="30"></picture></a></p>

# Changelog

Changes in each Prisel release.

## [0.10.71]

### Changed

- Native Fork and Explore subagents can delegate like General agents. Children inherit the caller's tool restrictions, and Explore keeps its descendants read-only. Each result returns automatically to the immediate caller.
- Native Prisel sessions keep cumulative lists of files read and modified in local metadata. Compaction and branch summaries omit those lists from model context and handoffs, including when reopening older sessions.

## [0.10.70]

### Fixed

- Native Prisel sessions using OpenAI Responses, including Codex, now save the sources and excerpts returned by hosted web search. The model can read them after reconnecting or reopening a chat, even with search disabled.

## [0.10.69]

### Fixed

- Native Prisel sessions using Codex or stored OpenAI and Azure Responses can continue incrementally after a hosted web search. A difference in JSON field order could make the next request upload the entire conversation, including images, again.

## [0.10.68]

### Fixed

- Stopping a native Prisel run saves queued subagent messages and results in the parent conversation. New reports still wake the parent, and editing queued drafts leaves agent messages intact.

## [0.10.67]

### Fixed

- Native Prisel sessions using OpenAI Codex upload one large full request at a time, giving interactive requests priority over waiting subagents. Small requests and incremental updates can still run in parallel. After a temporary disconnect, the next request tries WebSocket again.
- Resuming multiple forks of a large native session reuses one in-memory history index and reads active messages by file offset. A branch can recover its model when its last assistant reply predates compaction.

## [0.10.66]

### Added

- Native Prisel sessions now use incremental uploads by default for OpenAI and Azure OpenAI Responses, Claude Message Threads and Gemini Interactions. These providers can retain conversation history. Set `serverSideHistory` to `[]` in global settings to disable this or list specific providers. If a previous ID expires, Prisel resends the full context once. If the provider rejects storage, the branch uses ordinary requests.

### Fixed

- Native Prisel sessions using OpenAI Codex keep a separate WebSocket for each fork while sharing prompt cache affinity. Parallel subagents can send incremental updates without disrupting one another. Following a temporary HTTP fallback, the next request after five minutes tries WebSocket again.

## [0.10.65]

### Changed

- The iOS app hides the Previous, Next and Done bar above the system keyboard to leave more room for the conversation.
- Native Prisel subagents retain their conversations across restarts. Review them or follow up by name or task ID. Deleting the parent also removes its private native and cross-backend subagents.
- `list_agents` lists running agents and counts finished ones. Request history or search by name, ID or task summary for details. The Tasks panel keeps the five most recently finished tasks visible and pages back through earlier ones.

## [0.10.64]

### Changed

- On phones, tap the message field in New Chat or an existing chat to use the system keyboard. The terminal keeps its own keyboard. On iPhone Duo, the side button switches chat keyboards on both the cover and the wide inner display.

## [0.10.63]

### Fixed

- Native chats now retry “Request blocked.” when the provider gives only the generic `invalid_request_error` code. A specific rejection or non-retryable HTTP status still stops the request.

## [0.10.62]

### Changed

- Native Prisel chats now retry unfamiliar model errors, including a bare “Request blocked.”, using your existing retry settings. Prisel keeps provider error codes and HTTP status when available. Explicit policy refusals, authentication errors, exhausted credit and invalid requests stop immediately.

## [0.10.61]

### Changed

- **Delete session** in the sidebar or chat menu now deletes the whole Team, including its Board and interaction history, after you confirm the member list. Deleting a member in the Team panel still removes only that member.

### Fixed

- You can delete ordinary Antigravity chats from Prisel. Deleting a Team also handles empty chats that disappeared before their backend saved a first turn.
- Drag the Team network with the left mouse button or one finger at any zoom level. Previously it locked each axis where the graph fit the panel.

## [0.10.60]

### Breaking Changes

- Team discussions now happen on the Board. Replace `prisel_team` direct sends with `action: "post"` and optional `mentions` on a new post or reply. Only selected members receive a reminder. Earlier exchanges remain readable.

### Added

- Team members can use `prisel_team` with `action: "autonomous"` to switch automatic continuation on or off for themselves or a teammate. Switching it off lets the current turn finish.
- Ask another backend for a review or a second opinion in any chat with `prisel_subagent`. The answer comes back automatically. Follow up in the same task, watch its conversation or stop it from Tasks. Delegated chats stay out of the sidebar and Team.
- Type `@` in the Board editor to select members to notify. Team Network links invitations, mentions and replies. Select a Board interaction to open the original post or reply.

### Changed

- Native Prisel chats now summarize earlier user and Team messages without replaying them after compaction. Recent file snapshots and messages sent after the checkpoint remain available.
- Hosted chats now tell the agent which Prisel backend it is using and how sessions relate to each other. Cross-backend subagents also receive a separate description of their role and how their answers return to the caller.

## [0.10.59]

### Added

- Switch autonomous work on or off per chat, including from the Team network. A successful run can continue while the browser is closed. Stop, a failed run or restarting the Host turns it off.
- Zoom and pan the Team network with the mouse or touch. Fit the entire graph to a narrow panel with one click.

### Changed

- Team uses `invite` for a new member and `send` for an existing one. New members start with autonomous mode off. Select the checkbox or pass `autonomous: true` to enable it.
- Send and Team messages join a busy chat between model calls. The Codex process launched by Prisel keeps the current response intact. Native chats default to batch delivery. Choose **Send after this turn** in the web composer menu or press Alt+Enter to defer messages.
- Stop holds unsent and successfully recalled messages with their attachments until you edit or send them. The host keeps the paused queue in memory while the session stays loaded.
- Board rows use smaller, single-line previews so more discussions fit on screen. Full posts keep their reading size.

### Fixed

- A merged message in a reopened chat identifies Team members and user text separately. Claude Code delivery now follows individual message acknowledgments.

## [0.10.58]

### Added

- Team members can read opening posts alone with `rootOnly`, or include replies. Select one post, several IDs, all pins or the entire board, and optionally read only unread entries.

### Changed

- Dock Team and Board beside a chat or split them into separate views. Switching members keeps the current discussion and draft. In Team, drag the divider between the network and members, or open Status to check backend sign-ins, models and remaining quota.
- Agents use `overview` to browse titles, activity and unread counts without reading messages. `read` requires a post selection. Each page fits 40,000 UTF-8 bytes and offers an optional next call. A long entry stays unread until its last segment is returned. Agents must give new discussions a title.

## [0.10.57]

### Added

- Open the Team board in Tasks to post, quote replies and search discussions. Members can use `prisel_team` with `post`, `read` and `pin` without waking anyone. Anyone in the Team can pin a new or existing post and unpin it later. Each member and the user have separate unread counts.
- New Team members can start in a different working directory selected in the web client or passed as `cwd` to `send`.
- Team members can share their latest focus with `prisel_team`'s `status` action. The roster, Tasks and topology show it alongside the current action. The last focus remains visible when idle.

### Changed

- Team messages to busy members now follow their current turn by default. Use `priority: "urgent"` to steer a running member.
- The `prisel_team` description now includes a shared collaboration guide with examples for all eight actions, from a quick second opinion to an ongoing joint investigation.

## [0.10.56]

### Changed

- Resuming a Codex Team chat no longer adds extra instructions about Team messaging. Start a new Team chat or hand off with Team enabled to get the latest tool descriptions and parameters.

## [0.10.55]

### Breaking Changes

- Team messages are one-way. Remove `wait` from `prisel_team` calls and send reports explicitly to the sender. Ordinary answers stay in the member's chat. `list` now returns just the roster. Specify `backend: "all"` for a backend overview or a backend ID for its models and quota details.

### Changed

- Multiple peers can message a working Team member and exchange updates in both directions. The topology shows individual deliveries and preserves older exchanges. Team tool guidance covers organizing work, independent checks and reporting findings.

## [0.10.54]

### Changed

- Right-hand chat bubbles, including Team requests and replies, now show up to five wrapped lines by default. Expand them to read the full text. The current assistant's replies stay open.

## [0.10.53]

### Changed

- Team members can keep sending requests and adding peers without waiting for a user message after every 16 requests.

## [0.10.52]

### Added

- Open local files and preview images from assistant Markdown in web and mobile chats. Codex also shows image results from tools and loads referenced pictures on demand.
- Tasks lists Codex background commands alongside subagents. Open a command to see its directory, elapsed time and reported output, or stop that command alone.

### Fixed

- Web and mobile clients can start a new chat as soon as its settings arrive. Live chats appear while saved sessions load. The sidebar requests short previews and searches longer first messages on the host, so loading the workspace no longer downloads entire handoff records.

## [0.10.51]

### Fixed

- Prisel authenticates local requests and state streams with Antigravity CLI 1.6.1. Team no longer mistakes a local CSRF error for a signed-out account and blocks messages to Antigravity.

## [0.10.50]

### Fixed

- Team handoffs, member creation and messages now reach the backend even when the plan quota reads zero. The backend can accept requests using available credits. Tasks and the Team tool still show quota and reset times.

## [0.10.49]

### Added

- Open Team topology from Tasks to see who is talking, how long a member has been waiting and which peers just replied. Select a member to open its chat or a connection to browse the two members’ requests and replies. The host saves new exchanges locally and loads their text one page at a time.

## [0.10.48]

### Changed

- Tasks now follows Team activity through host notifications without polling every five seconds. The panel checks current activity when opened, after reconnecting and when the page returns to the foreground.

## [0.10.47]

### Breaking Changes

- Team uses one tool, `prisel_team`, replacing `prisel_team_members` and `prisel_team_chat`. Messages now return asynchronously by default. Pass `wait: true` to wait for an answer.

### Added

- Check login and remaining quota with `list` or in Tasks. Confirmed sign-out and exhausted applicable limits block Team dispatch. Members can stop peers and permanently delete any other idle member's history, including user-created chats. Tasks also offers manual stop, delete and unlink controls.

### Fixed

- Team activity refreshes without opening the member. Newer activity notifications take precedence over late session list responses.

## [0.10.46]

### Added

- Start a Team in New Chat to collaborate across Prisel, Claude Code, Codex and Antigravity. Switch between full member chats in Tasks, keep one sidebar entry and let members exchange requests and replies within that Team.
- Team defaults to Full access, allowing members to run commands and edit files without approval. You can choose a more restrictive mode for each member. Ordinary chat defaults are unchanged.

### Fixed

- During connection, the host now sends its feature list before broadcasting plugin and Team changes.

## [0.10.45]

### Fixed

- In the web terminal, Ctrl+V pastes text and Ctrl+C copies and clears a selection. Without a selection, Ctrl+C still interrupts. Right-click copies a selection or pastes in a shell. The terminal asks before pasting line breaks when the program has not enabled bracketed paste.

## [0.10.44]

### Fixed

- Switching back to a running chat or reconnecting restores the original start time and cumulative output token count across all four backends. Tool calls and steering keep the same totals. The web and terminal clients mark estimates with ≈ until the backend reports usage.

## [0.10.43]

### Fixed

- A message sent into a running Antigravity chat leaves the queue as soon as the agent takes it up, and shows before the agent's answer to it. While a command the agent had sent to the background ran on, the message stayed queued until the command finished, minutes after the agent had answered it, and then showed after the answer.

## [0.10.42]

### Fixed

- Antigravity chats show their background commands and subagents in the tasks panel, their compactions, and their context against Antigravity's own limit in the installed Prisel too. Since 0.10.40 the host stopped following an Antigravity chat's state as soon as it started to: under the runtime the installed Prisel runs on, the request closes once sent, which the host took for the end. It then opened the stream again and again without closing the old one, which in a long chat made the host's memory climb.
- A long Antigravity chat (thousands of steps) is followed as well: the host now asks Antigravity only for the chat's latest steps. Asked for all of them, Antigravity took longer to send them than it waits for a slow reader, and gave up on the host every time.
- A message sent into a running Antigravity chat can be edited again until the agent takes it up: Edit on the queued messages takes it back from Antigravity and puts it in the message box, as Antigravity's own interface does. Messages sent into the turn could not be taken back at all since 0.10.40.
- `/btw` in a long Antigravity chat reads only the chat's latest steps, not all of them, so it starts at once.

## [0.10.41]

### Fixed

- `/btw` works in an Antigravity chat whose agent started a subagent. It used to fail with "forking is not supported for conversations that have invoked subagents": Prisel forked the chat at its latest answer, which Antigravity refuses for such a chat. It now starts the side question on the chat as Antigravity's own `/btw` does.

## [0.10.40]

### Added

- Antigravity chats take messages while the agent works: one sent then goes to the agent, which takes it up at its next step, and nothing stops for it. It shows in the conversation where the agent took it up. It used to wait for the turn's end.
- Antigravity chats list the commands their agent runs in the background and the subagents it starts in the tasks panel, as Claude Code and Codex chats do: a command with its output, a subagent with its own conversation (its thinking, tool calls and results) and what it reported. A subagent that is done shows in the chat with its report.
- An Antigravity chat shows where Antigravity compacted it, with the summary it wrote, as it happens and in a chat opened again.

### Fixed

- Stopping an Antigravity chat stops the model only: the commands its agent runs in the background and its subagents go on until they are done, and the chat shows as working until then. Stopping used to end them too, and their work was lost. While only they run, stopping again ends everything.
- An Antigravity chat's context usage is shown against the limit Antigravity compacts at for the model (512K tokens for Gemini 4 Carbon, for instance), not the model's full window of 1M, which made a chat look far from compacting when it was close.

## [0.10.39]

### Fixed

- A chat's title that cannot be renamed (an Antigravity chat's) stays on one line in the chat's header, cut short with an ellipsis, as other titles do. A long one used to wrap and make the header taller, which on a phone took room from the conversation. The whole title shows on hover.

## [0.10.38]

### Fixed

- An Antigravity chat opened again also keeps its mode, full access included, as a Claude Code chat does. It used to start at Antigravity's default mode. A mode Antigravity moved to itself during a turn (planning, say) is kept too.

## [0.10.37]

### Fixed

- An Antigravity chat opened again keeps the model and thinking level chosen for it in Prisel. Antigravity forgets them when it loads a chat again, so every reopened chat went back to its defaults (Gemini 4 Neon, high) and had to be set again. Prisel now keeps them for each chat. Modes are not kept: a reopened chat starts at Antigravity's default mode.

## [0.10.36]

### Fixed

- `/usage` in an Antigravity chat shows the usage as it is when you ask. It used to show what Antigravity had last fetched, often from before the chat's latest turns, until you refreshed.
- `/usage` in an Antigravity chat lists the limits as Antigravity does: under each model group, with the models it covers, its weekly limit and its 5-hour limit, each with how much is used. It used to call the 5-hour limit "Current session".

## [0.10.35]

### Added

- `/usage` in Antigravity chats: each model group's 5-hour and weekly limits (Gemini, and Claude and GPT), how much of each is used and when it resets, and the plan, as Antigravity's own `/usage` shows them.
- `/btw` in Antigravity chats: a side question answered from everything said so far, as Antigravity's own `/btw` answers it, without the chat seeing it or going on. It may read files and search the web, and changes nothing.
- Full access for Antigravity chats: Antigravity runs in its automatic mode and Prisel allows, once, whatever it still asks about, for that chat.

### Fixed

- An Antigravity chat no longer fails on every message when a plugin offers a tool with a list whose items are not described (Gemini refused the whole request: `items: missing field`). Prisel now says they can be anything.

## [0.10.34]

### Added

- Antigravity as a fourth backend: chats run in the `agy` installed on the host's computer (Google's Antigravity CLI), beside Prisel, Claude Code and Codex. Start one from the backend control, open the chats `agy` keeps, including those started in `agy` itself, and go on with them. Its answers and thinking stream, its tools show as cards, and its permission requests ask with its own choices. Choose its model, thinking level and mode (ask, accept edits, decide automatically, plan); they stay as chosen when Antigravity restarts. Images, its slash commands, automatic titles, context usage and messages queued while it works are all there, and so are plugins' tools and creator mode. Sign in with `agy` in a terminal on the host's computer. Steering into a running turn, compaction, forks, renaming, `/usage` and signing in from Prisel are not there yet.

## [0.10.33]

### Fixed

- A Claude Code chat opened again keeps the effort it last ran with. It used to go at its model's own default when its CLI started again, which for Fable 5.2 is medium (Claude Code applies no settings' effort to it), and stayed there after `/model`.

## [0.10.32]

### Added

- Codex's Fast speed in the model and effort control (the lightning button): Standard or Fast, for a chat and for a new one, with what Fast gives and costs as Codex says. The lightning fills while a chat goes at Fast, including when Codex's own configuration chose it, which Prisel did not show before.

## [0.10.31]

### Added

- Light visuals, in Settings → Appearance: no 3D scene and no frosted glass, for when the graphics card is busy and the page stutters. New Chat shows the phone's living mark beside its heading and the archive its printed cards, as on a touch screen, and what was frosted is a plain panel. Kept per browser.

### Fixed

- Opening a chat no longer shows an empty file view that its close button could not close: a file shows only while one is open, and closing its view always closes it.
- The chat's tasks, changes and session details stay beside it: they can be moved and floated but no longer closed, and those closed before come back.

## [0.10.30]

### Added

- Plugins can talk to a chat as someone typing in it does: `plugin.chat({ backend, sessionId }).send(text, …)` puts a message into the chat (starting it working, steering a run in progress or following it, opening a chat that is not loaded) and resolves with the agent's answer once the run that took it up ends, telling the plugin along the way when the chat took the message up and each thing the agent says, so it can pass on more than the last answer. What the chat asks meanwhile, such as an approval, goes to the plugin as well as to the page, and the first answer counts; `interrupt()` stops it. A message from elsewhere (`source: "wechat"`) reaches the agent as Claude Code's channels send theirs, and the page shows it with where it came from. A messenger plugin can so connect WeChat to one chat.

## [0.10.28]

### Added

- Plugins: what you add to Prisel for yourself. A plugin is a folder in `plugins` under Prisel's folder (`~/.prisel/plugins`), with a part that runs on the computer and keeps going (its state, actions, background work) and a part that adds views to the web client; either can be TypeScript or JavaScript with JSX, and Prisel compiles them. A plugin can give the agents of every backend tools of its own (Prisel's own as tools, Claude Code through the host's MCP server `prisel`, Codex as dynamic tools for chats started after) and bring one of its views up for the chat that called. A change to its files loads it again at once. Plugins show only on pages the computer serves itself, not on remote or phone pages. The sidebar's Plugins lists them with their views; from each one's menu it can be turned off and on, put back as an earlier version (each version that loaded is kept, and going back keeps the files as they were first), or deleted (its folder goes to `plugin-trash`, its data and versions stay). Pause all plugins is a safe mode in which none runs; a page opened with `?safe` after its address shows no plugin's views; and a plugin whose start hung the host is turned off when the host starts again, saying why. The Watchlist example in `examples/plugins` shows quotes and lets an agent change the list.
- Creator mode, for writing plugins with an agent: choose it on a new chat before its first message, or on a handoff, or start one with Let the agent write a plugin in the sidebar's Plugins. The chat keeps it, marked under its title. Its agent, on any backend, gets the guide to writing plugins, a look at every plugin as the computer and your pages have it (why one failed to load, with file and line; its views open on the page, where they are, how much room they have and their text as rendered; its log and saved versions), a way to open a plugin's view in front of you, and a way back to a saved version once you agree. It writes the plugin's files itself, and you see each change at once.
- The main area is a workbench: the chat, tasks, changes, session details, files and plugins' views are tabs in groups, in rows and columns. Drag a tab onto another group to join it, onto a group's edge to split it, or out to float it; resize, maximize and close them, and open any view from Views in the top bar or a group's +. Each project keeps its own arrangement. On a narrow screen views open in a drawer beside the chat.

## [0.10.27]

### Changed

- A handoff brings what the chat's agent sees of its history, as Claude Code and Codex see theirs after compacting: the last compaction's summary and everything after it. Nothing from before goes; a long chat compacted many times had come to millions of tokens.

### Fixed

- A new chat on Claude Code or Codex shows the model and reasoning effort it will start with, instead of "Default model": the one chosen in Prisel's settings, else the one Claude Code's or Codex's own configuration gives.

## [0.10.26]

### Added

- A project can link folders: chats whose working directory is one of them, or inside one, show in it, chats started in Claude Code's or Codex's own terminal or editor included, and a new chat from the project starts in its first folder. A chat moved by hand stays where it was put, and one taken out of a project by hand stays out.
- A chat can be handed to another backend, or to its own for a fresh context, with Hand Over beside a chat's tasks, from a sidebar row's menu or with `/handoff`: a new chat opens, not yet sent, in the same directory and project, offering to carry on in words you can change, and its backend (where the last handoff went, unless that is the chat's own), model and reasoning effort are chosen as any new chat's. Sending it puts the whole history ahead of your words. Whether the reasoning the chat showed goes along too is a choice that is remembered. Nothing is cut unless the receiving model's context is known and the record would not fit it; then the compacted past, older reads and older long output give way first, and the complete record is kept on the host. Where the context is not known, as with Claude Code and Codex, the whole history goes and the new chat shows about how big it is. Like a fork, the new chat stands on its own and the source chat is left as it was; the record shows as a card.

### Changed

- A computer and a page or terminal of different releases keep working together: they settle on the newest protocol both speak, and new features are announced by name instead of by a new protocol version. When they truly cannot talk, the page says which side to update — run `prisel update` on the computer, or reload the page — instead of reconnecting forever, and the terminal names the command. `prisel host stop` stops any host from this release on, even one it cannot talk to.
- The sidebar lists every backend's chats in one list, grouped by projects every backend now shares, each chat marked with its backend's logo: Prisel's knot, Claude's spark for Claude Code, OpenAI's blossom for Codex. The tab under the brand chooses whose chats are listed, every backend's (the default) or one's, and each browser remembers it. Opening a chat brings its backend on screen; New Chat starts on the backend listed, or with all of them listed, on the one you chose for a new chat last, and a new chat can change backend until its first message. Pins are one list too. The projects and pins Claude Code and Codex kept of their own merge in once, a project of the same name becoming one; their former files are left untouched.

## [0.10.25]

### Added

- A third backend: Codex. Prisel drives the `codex` installed on the host's computer through its own app-server, and every client shows and drives a Codex chat as it does the others: streamed answers and reasoning, commands with their output, file changes with their diff before and after, and approvals with Codex's own choices (once, for the session, always for a command, or deny and tell the agent what to do instead). Messages sent while it works steer the running turn or wait for it; it stops on demand. Five permission modes map to Codex's approval policies and sandboxes, plan mode ends with a plan to approve, and the agent's questions take a choice or a typed answer. Chats started in Codex's own terminal or editor are listed and continue here, and the other way round. `!` commands, compaction, forks, renaming, deletion, subagents as background tasks with their own conversation, Codex's skills as `/` commands and `/review`, models and reasoning effort, Codex's rate limits in `/usage`, and signing in (with a code from any device, a browser on the host's computer, or an OpenAI API key) all go through Codex. Prisel never writes Codex's configuration; until a default permission mode is chosen in Prisel, new chats start as Codex is configured.

### Changed

- Update glob to 14.0.3 and minimatch to 11.0.3 for advisories GHSA-3g3m-2fjr-6pw4 and GHSA-g3hv-75wg-m249.

### Fixed

- Refreshing the model catalog works again when it has not changed since the last check: Models.dev then answers that it has not, and the installed `prisel` took that answer for a redirect and failed with `UnexpectedRedirect fetching "https://models.dev/catalog.json"`. The cached models were kept either way. A redirect is still refused, not followed.

## [0.10.24]

### Fixed

- A computer whose environment sets an HTTP proxy (`HTTPS_PROXY`) is assigned the relay that is nearest to it. It timed the relays through that proxy while its relay connections go direct, so a relay quicker only by way of the proxy could win: in China, through a proxy abroad, Hong Kong over Shanghai. Relays are now timed directly, as the computer connects to them; only when none answers directly are they timed through the proxy, and the computer then connects to its relay through the proxy too.

### Changed

- In the iPhone app on iPhone Duo held open, the split keyboard's halves sit nearer the edges, g and v are on both halves as on the system's split keyboard, the pinyin candidates show over the right half, under the right thumb, and the row of arrows lines up with the halves. Whole or split, the keyboard there reaches down to the bottom edge as the system's does, instead of leaving a band empty under it.

## [0.10.23]

### Added

- In the iPhone app on iPhone Duo held open, a microphone in the bar at the side of the inner display, under the status bar, dictates: a tap listens, another ends, and what is heard goes into the field being typed into, or the composer, as it is heard, revised as the recognizer revises it. The inner display types with the system keyboard, so it has no app keyboard and no microphone key of its own.
- In the iPhone app on iPhone Duo held open, a keyboard button in the same bar puts up the app's own keyboard (Rime pinyin, dictation, Ctrl, Esc and the arrows) in place of the system's, and its fold key slides it away again. It spans the display, or, with the key right of `/` in its bottom row, splits in two halves, one under each thumb. The composer and the terminal type with it, the one tapped last when both are on screen. The outer display's keyboard is unchanged.

### Fixed

- The iPhone app's keyboard keeps up with fast typing: a quick tap no longer goes missing, and keys pressed close together no longer swap (`nihao` came out as `niho` or `nihoa`). Its keys are pressed through one touch layer, as the system keyboard's are, in the order the fingers come down; the tap you feel comes at once; and a letter no longer redraws the whole keyboard.

## [0.10.22]

### Changed

- A chat shows more of the conversation on a touch screen. In the desktop layout (iPhone Duo held open, an iPad), the top bar and the brand sit nearer the top and the chat starts 34 px higher, its header is 48 px instead of 60, and the project line over its composer is gone. On a phone (iPhone Duo's outer display), the project and number over a chat's title and the project line over its composer are gone, its header is 48 px instead of at least 64, and the chat starts just under the top row. Moving a chat to another project stays in the sidebar's row menu; New Chat keeps its project and folder.

### Fixed

- In the iPhone app on iPhone Duo held open (and an iPad), closing the system keyboard leaves the page whole and in place instead of shifted: while the keyboard is up the page's window ends above it, rather than WebKit scrolling the whole page to the field, and once it is gone the view is back at its top.

## [0.10.21]

### Changed

- On a touch screen in the desktop layout (iPhone Duo held open, an iPad), the conversation has more of the screen: the status bar at the bottom (the connection, Powered by Prisel) is gone, a lost connection showing beside the composer as on a phone; so are the key hints under the composer and the project and number over a chat's title, the chat's header is shorter, and the brand at the top left smaller. A computer's layout is as it was.

## [0.10.20]

### Changed

- On a touch screen in the desktop layout (iPhone Duo held open, an iPad), the scene behind the interface (the mark's plate with its rulers, the archive's cards in their drawers) gives way to the phone's living mark, beside New Chat's heading: the same particle knot, drawn on a small canvas only while New Chat shows, instead of the whole window every frame. The archive is the printed card beside the detail; on iPhone Duo, where the card has no room, the detail takes the width.

### Fixed

- On a large touch screen (iPhone Duo held open, an iPad), scaling a chat's or a file's text (a pinch, or Ctrl/⌘ with + −) changes its size, instead of leaving the letters as they were and squeezing or spreading only the lines: iOS's text autosizing no longer puts their size back.

## [0.10.19]

### Changed

- The mobile layout is for widths up to 840 px, from 900: iPhone Duo held open (866 points beside its status bar) gets the desktop layout, as a browser window 841 to 900 px wide now does; an iPad held upright keeps the mobile one.
- Up to 1200 px wide, the side panel (tasks, changes, the session) opens over the conversation and starts closed, instead of taking room beside it, where a pinned sidebar left the conversation too narrow.
- On a touch screen in the desktop layout (iPhone Duo held open, an iPad), the app ends above the system keyboard, as the mobile layout does; while the keyboard is up, the top bar, the composer's project and folder lines and its key hints give way to the conversation, and New Chat is its composer.

### Fixed

- On iPhone Duo, the iPhone app fills both displays instead of a phone-sized window (beside the outer display's status bar, centred on the inner one, with the keyboard's sides cut off): it is built with the iOS 27.1 SDK. Opened, the inner display shows the desktop layout, typed into with the system keyboard; closed, the outer one is a phone as before, with the app's keyboard, which spans the display's whole width under the page. The page keeps clear of the status bar and camera at the outer display's side.
- In the iPhone app, the keyboard's bottom strip (← → − microphone / ↑ ↓) narrows its keys on screens under 412 points instead of pushing the whole keyboard off the screen's left edge.

## [0.10.18]

### Added

- A conversation's text scales on its own, apart from the page and from files: two fingers pinching on it on a phone, Ctrl/⌘ with + − 0 or Ctrl with the wheel over it on a computer. The column keeps its width while the text in it grows or shrinks, so smaller text fits more on a line; the scale shows while it changes, a click on it puts it back to 100%, and it is remembered.
- On a phone, two fingers pinching on a text or Markdown file scale it, as Ctrl with the wheel does on a computer.

### Changed

- Scaling a file's text changes its size, not the size of everything: the text flows anew in the same width, so smaller text fits more on a line (before, a Markdown file's column narrowed with it and a line held as much as ever). A Markdown file now fills the view's width on a computer, in place of a column at most 860 px wide.

### Fixed

- In a Claude Code chat, a background agent that ends shows as Prisel's own subagents do: its description, completed, failed or stopped, opening to its report (and to its conversation while the task list still has it). It showed nothing as it ended, and once the chat reloaded only a line of its summary.

## [0.10.17]

### Added

- On a computer, the sidebar's right edge drags to widen it, the chat making room, so a long name in the file tree can show whole; the width is remembered, a double click brings back the usual 300 px, and it never takes more than half the window.
- The file viewer shows a Markdown file's images by their path on the computer, relative to the file (`![…](../fig.png)`) or absolute, read from the computer as the viewer reads an image file; a click opens the image viewer. One that is missing or not an image keeps its alt text. Chats still show images from `https:` and `data:` only.
- The file viewer scales a text or Markdown file on its own, apart from the page: with the pointer over the file, Ctrl/⌘ with + − 0, or Ctrl with the wheel (a trackpad's pinch), from 50% to 200%, the text under the pointer staying where it is. The scale is remembered; while it is not 100% it shows beside the file's buttons, and a click puts it back. Images and PDFs keep their own viewers.

### Changed

- A chat's column and its composer are up to 800 px wide, from 760.
- The file tree shows VS Code's Material Icon Theme icons for files and folders (Python, TypeScript, Markdown, images, tables, PDF, notebooks, Docker, `src`, `docs`, `node_modules` and so on), in place of a few plain shapes.

## [0.10.16]

### Fixed

- On a computer, a file's or folder's menu in the file tree (Download, Copy path, Make workspace) opens above the rows under it. It was drawn under them, so it looked transparent and a click on it went to the row beneath: the row's actions were centred with a transform, which kept the menu inside them under the later rows.
- In the iPhone app, the top row's keys and labels move with the keyboard as it folds or unfolds. Keys that changed their look in the moment the keyboard began to move (the microphone and ^C, Backspace and paste, the fold key lit or not) did not follow the motion: their labels stayed pinned to the screen and only showed where a moving key passed. The row now changes only while the keyboard is still (unfolding, just before it slides up; folding, once it has landed), and the fold key no longer shows a press, as on the web.
- In the iPhone app, dictating with the keyboard folded, the wave and its glow stay in the row instead of sweeping over the page above the keyboard.

## [0.10.15]

### Changed

- Dictating with the phone keyboard folded, the row no longer turns into a framed bar: a wave from the microphone wipes its keys, as the unfolded keyboard's microphone does, leaving only the threads of gold light; a touch ends it and a second wave brings the keys back. On the light keyboard the threads are a deeper gold.

### Fixed

- In the iPhone app, folding or unfolding the keyboard no longer leaves the top row's right-hand keys hanging where they were, nor the folded row's microphone and Backspace fading at the bottom: the keys that change between the two rows now move with the keyboard.

## [0.10.14]

### Changed

- Dictating with the phone keyboard folded, its row becomes a dark glass bar with threads of gold light in it, in place of the plain breathing bar: it unfurls from the microphone and folds back into it; quiet, the threads are almost one still line, breathing, and as speech is heard they swing wider and brighten, and the bar glows around (in the app with the voice's loudness).

## [0.10.13]

### Changed

- The phone keyboard, folded, dictates and backspaces: its one row is Esc, Tab, the microphone, Backspace and unfold, in the browser and in the app alike (unfolded it is as before, with ^C and paste). Dictating with it folded turns the row into one breathing bar of the accent, without words; a touch on it ends.
- Dictation shows what it hears as it hears it, where the text will go: in the composer as marked text at the caret, in a terminal at its cursor, as pinyin being composed does. The recording panel no longer repeats it. Dictation that ends by itself (the recognizer stopping) now closes the bar or the panel.
- A Backspace straight after a dictation takes all of it back, in the composer and in a terminal, as a swipe-typed word goes whole; once anything else is typed, or the caret moves, Backspace deletes a character as usual.

### Fixed

- In the iPhone app, folding the keyboard under a dark page no longer shows a light band while the page takes the room back, nor one by the home indicator: the page reports its paper again once its stylesheets apply, the app falls back to the theme's own paper, and the strip under the keyboard is the keyboard's colour.

## [0.10.12]

### Fixed

- On a phone, New Chat's mark no longer runs into the recent chats when the page is shortened (a keyboard open under it, in the app or the browser, or a small phone). The mark and its wordmark take the room actually left above the recent chats and the composer: as it shrinks, the wordmark goes first, then the mark shrinks, then the recent chats show fewer rows, then the mark goes. Chats or a computer arriving still never move it, and the keyboard comes in once the entrance has ended.

## [0.10.11]

### Added

- The phone keyboard's pinyin learns on the computer: a word or sentence chosen, or a phrase chosen in pieces (我想 then 去), comes first under its pinyin and its initials next time, and builds longer sentences. Every phone and browser typing into the computer shares what it has learned, and a browser clearing its storage loses none of it. A dot marks a learned candidate; a long press forgets it.
- Pinyin can be typed by initials and in part: each syllable in full, by its initial (zh, ch and sh count as one) or, the last one, cut short, so `nih`, `fwq`, `zhd` and `wm` find 你好, 服务器, 知道 and 我们 first, and what was chosen before comes first by its initials too (我不知道 for `wbzd`, once typed). The candidates start with the three likeliest sentences, so a wrong first guess usually has the right one beside it.
- The web client and prisel.app are ready for the Prisel iOS app, now in testing: in the app, its own native keyboard (Rime pinyin, dictation, a tap back the moment a key goes down) types into the conversation and the terminal in place of the built-in one, and Google or GitHub sign-in runs in the system's browser sheet and comes back signed in. prisel.app names the app for its domain and trades the sheet's one-time sign-in code (good once, for a minute) for a session in the app.

### Changed

- The phone keyboard's keys take the accent colour while pressed and fade back as the finger lifts, so even a quick tap shows.

### Fixed

- On a phone, New Chat's mark stood still once the built-in keyboard folded: it showed again but no longer moved.

## [0.10.10]

### Added

- On a phone the conversation types with the terminal's built-in keyboard too, kept under it instead of the system keyboard: letters, pinyin (its letters stand in the field until a candidate replaces them), dictation and paste go in at the composer's caret, which stays a real field for placing the caret, selecting, copying and pasting. Esc stops a run or closes the / menu, Tab takes the highlighted command, ↑ ↓ go through earlier messages, Return starts a new line and Ctrl+Return sends; ^C empties the field. Folding leaves the top row and gives the conversation the room. Holding 中/英 hands the field to the system keyboard until it lets go of the focus. Its folding is remembered apart from the terminal's; 中/英 is one setting for both.

### Changed

- New Chat on a phone shows just PRISEL under its mark: "Start a new conversation" ran into the recent chats.

### Fixed

- On an iPhone the folded keyboard showed the top of its letter row under the top row, in the strip by the home indicator; that strip is now plain keyboard glass.
- On an iPhone the keyboard's fold key and microphone worked once: as the keyboard moved away (or the dictation panel covered the key), the finger's lift went missing and the key stayed held. A key's lift now counts wherever it lands, and a new touch ends a press whose lift never came.
- Holding 中/英 acts as the finger lifts, so the terminal's one-line composer can bring up the phone's keyboard; the key shows when it has been held long enough.

## [0.10.9]

### Added

- Terminals in the web client: **TERM**, beside LAB / PRTS (Ctrl/⌘+`), opens shells on the host's computer, locally and remotely. They belong to the computer and keep running when the page closes or the phone drops its connection; coming back shows the screen as it is now, scrollback included. Tabs hold up to 16 per computer; each starts in the Files workspace. On a computer they are a resizable panel along the bottom. On a phone they fill the screen with a built-in keyboard laid out as Atria's iPhone keyboard (Esc, Tab, ^C, arrows, Ctrl and Alt held or tapped, numbers and symbols, a foldable layout), pinyin with candidates and an offline dictionary, dictation, and touch gestures: tap to click, a finger to scroll, a long press to select and copy, a pinch for the font size, with scrolling and selecting going to programs that use the mouse. Keys tap back (on an iPhone as the finger lifts). The terminal in front draws with WebGL like VS Code's, so block and box characters (Claude Code's logo, program frames) join up. Linux and macOS hosts only for now; pages receive a terminal's output only while showing it.

## [0.10.8]

### Fixed

- The web sidebar's menus open above the list again: with animations on, the search field, the chat list and later chat rows drew over the backend menu and the chats' … menus, so the list showed through and clicks landed on it (Prisel could not be chosen in the backend menu). The entrance animations no longer stay applied once they end.

## [0.10.7]

### Fixed

- With the Claude Code backend, Stop ends only the current turn: background agents and background shells keep running, and Claude can still send messages to them. Stop used to kill every one of them, and Claude Code then refused to resume an agent stopped that way.

## [0.10.6]

### Fixed

- The web sidebar and the side panel keep their place when they close: on a phone, opening a file or a chat from the drawer and opening the drawer again shows the file tree or the chat list where it was scrolled, with what was expanded and shown; switching between the chats and Files tabs, Hide sidebar on a computer, and showing the archive or a file over the side panel do the same. Each backend's chat list keeps its own place. Closing used to remove them from the page and rebuild them from the top.

## [0.10.5]

### Fixed

- The web sidebar's menus (the backend menu, a chat's or a file's …, the workspace menu) are opaque: the list under them no longer shows through their text.

## [0.10.4]

### Added

- Files in the web sidebar, on computers and phones: its top now has two tabs, the backend on screen (clicked again, a menu of the backends, which used to be side by side) and Files, a read-only tree of the computer's files from a folder you anchor as the workspace (the open chat's directory at first; the workspace menu has the recent ones and any other folder, and a folder's menu makes it the workspace). A file opens in place of the chat: code highlighted, Markdown rendered or as source, images, PDFs in the browser's reader on a computer (Open PDF on a phone), Download for anything up to 32 MB. Ctrl/⌘+Shift+E shows it. The protocol adds `files/list` and `files/read`; the host and the entry allow the page to frame a PDF it made itself (`frame-src blob:`).
- Images open in a full-screen viewer: in chats (what you sent, what a tool read, the composer's thumbnails) and in Files. Click to see actual pixels and back, wheel or pinch to zoom, drag to pan, step through a message's images, download.
- Attach any file in the web composer: pick, drop or paste a PDF, a spreadsheet, a larger image. Images a model can look at still travel in the message; any other file up to 32 MB shows as a chip, is saved on the session's computer in the project's `.prisel/attachments` (which git ignores) when the message is sent, and the message lists its path for the agent to read. Claude Code reads PDFs itself; Prisel's own read tool does not read PDFs yet. The protocol adds `session/upload`.

### Fixed

- On phones, prisel.app's mark no longer comes out squeezed after reloading the page. Safari could run the page's script before its stylesheet sized the drawing, and nothing measured it again; the drawing now follows its own size.
- With the Claude Code backend, a subagent that `SendMessage` resumes after it finished runs again in the tasks panel, on the web and in the terminal, instead of staying under Finished with its old times.
- Picking or dropping several images at once into a new chat attached only the first.

## [0.10.3]

### Breaking Changes

- Remote access lets a browser in only after the computer trusts it, whatever account it is signed in to. Pair each browser once per computer: scan the code `prisel host remote pair` prints (`enable` prints it while the computer trusts no device), or let a device the computer already trusts scan the code the browser shows. An entry ticket alone now reaches only that pairing step, so neither the entry nor its signing key can let a device in. Browsers that connected before pair once. The browser and the computer must both run this release: the computer's first message on a remote channel now says whether the device is trusted, which older browsers do not understand, and a browser from this release reports an older computer's Prisel as too old. The browser keeps its device key in WebCrypto, which signs with it but never hands it to the page, so script that gets into the page cannot carry the device away. Signing out in a browser forgets its pairings; adding the computer to an account anew and `host remote logout` clear the computer's trusted devices.
- A computer joins an account from one code, and the entry's device-code page `/device` is gone. `prisel host remote login` shows a QR code; a browser signed in to the account that opens it asks first, then adds the computer to the account and pairs with it, and the computer turns on remote access and connects. Only a self-hosted entry needs `--server`: the default is prisel.app. `enable` now only turns remote access back on for a computer that is logged in. The entry adds `POST /api/computers/enroll`, `/api/computers/enroll/collect` and `/api/computers/claim`, and drops device authorization and `/api/computers/bind`, so an older Prisel can no longer be added to an account. The website, the READMEs and Add a computer on prisel.app show the two commands.
- Prisel is proprietary software: all rights reserved, used under the Prisel Terms (https://prisel.app/terms), which now cover the software as well as the prisel.app service. It is no longer under the MIT License. Every package ships `THIRD_PARTY_NOTICES.txt` with the license of each bundled third-party component, including pi (MIT), from which Prisel was forked; the web client serves it at `/licenses/THIRD_PARTY_NOTICES.txt` and prisel.app's footer links to it. 0.10.0 and 0.10.1, and the Linux and macOS platform packages of 0.9.0, were withdrawn from npm.

### Added

- Devices in the host menu, on the local web and remotely: the computer's trusted devices with their fingerprints and dates, revoking one (its connections close at once), a one-time code for adding a device, and Scan to approve a device by the code it shows. The computer list has Scan for either kind of code. Scanning uses the camera, or a photo where the browser cannot use one. In the terminal, `prisel host remote pair` prints the code as a QR code and waits for a device, and `prisel host remote devices [revoke <fingerprint>]` lists and revokes. The protocol adds `host/remote/devices`, `host/remote/devices/revoke`, `host/remote/devices/approve`, `host/remote/pairing` and the `host/remote/devicesChanged` notification.
- The web app can be installed on phones and computers. The entry and the local host serve a manifest and icons; under the computer list, Install shows the browser's prompt where it has one, and on iPhone and iPad the page explains Share → Add to Home Screen. The installed app opens at `/app`, full screen, and on iPhone keeps its pairings even when it is not opened for a while.
- Delete your prisel.app account from the web's Account dialog: the account, its sign-in methods, every signed-in browser and every bound computer go at once, and the relays drop its computers and browsers. It asks for the password, or, for Google, GitHub and email-code accounts, a sign-in within the last 10 minutes (`POST /api/account/delete`).

### Changed

- prisel.app's sign-in joins the entrance instead of replacing it. Signed out, the stage stays: on the desktop the card with the particle knot remains on the right, tilting with the pointer, and the sign-in panel takes the entrance's readout on the left; on phones the mark and its PRISEL line move up and the form follows, centred under them. The readout's request line follows the sign-in (sign-in required, sending a code, code sent, verifying, not accepted), decoding each change, and a refused attempt scatters the knot and condenses it again. Buttons and fields follow the product page's square style, and a status line names the entry and its encryption.
- The privacy policy says what the program itself contacts (the configured model and MCP services, the web search service, models.dev, npm and, with remote access, prisel.app); it has no telemetry. Accounts are deleted in the web instead of by asking on GitHub. The terms say that using Prisel or signing in means accepting them, set the clauses that exclude or limit liability in bold, and warn that an agent may run commands and change or delete files. The sign-in page says signing in or registering accepts the terms and the privacy policy, and the host menu's "Signed-in devices" is now "Account", like the dialog it opens.
- Prisel's changelog, help and feedback links, prisel.app's GitHub link, the terms' feedback link and the npm package's repository and issue links point to the public [nerslm/prisel-release](https://github.com/nerslm/prisel-release) repository (changelog, issues and release notes; the source stays private). npm's package page shows a README for users instead of the source workspace's notes, and OpenRouter attribution names https://prisel.app.
- Prisel calls itself an agent rather than a coding agent: the terminal's startup header and prisel.app's first page read "TERMINAL SERVICE FOR AGENTS", and the site's title, description and headline drop "coding" (in Chinese, 编程), as does the npm package's description.

## [0.10.1]

### Changed

- On phones, the app's mark is the living particle knot of the desktop stage and prisel.app instead of a Canvas2D sketch that froze into a static logo: it condenses during startup and keeps drifting, breathing and pulsing on New Chat, larger than before (up to 196 px). It pauses when New Chat is hidden, behind the keyboard or in the background; tapping it condenses it again, and without WebGL the static mark stands in.
- prisel.app's product page fits each page on one phone screen. Phones get a compact header, the page's number and name with page ticks along the bottom, the devices as a row of tabs with one device in front at a time, the entry's ledger side by side, and sideways swipes to move through devices, backends, the remote steps and features. A page that would not fit its phone's screen, measured with whatever the browser's toolbars leave, tightens and then drops secondary sentences rather than scrolling, and a swipe that starts at a page's edge always turns it (iOS rubber-banding no longer swallows it). The particle canvas and the pages take the visible viewport's size instead of `100vh`, which on iPhone Safari stretched the mark over the words. Desktop is unchanged.
- The entry serves prisel.app's product page at `/` and the app at `/app`; a signed-in browser opening `/` goes straight to the app, and the app's old addresses there (`/?computer=…`, `/?error=…`) are forwarded with their query. `/device`, `/privacy`, `/terms` and `/admin` are unchanged, and a Web build without the product page still shows the app at `/`. Google and GitHub sign-in failures, and the monitor's sign-in link, lead to `/app`.

## [0.10.0]

### Breaking Changes

- The npm launcher is published as `@nerslm/prisel` (`npm install -g @nerslm/prisel`), because npm refuses the unscoped name `prisel` as too similar to `prisma`. The installed command is still `prisel`, the platform packages keep their names, and updates follow the new package name.

### Added

- A backend the host's computer cannot run is dimmed in the Web switch, and choosing it explains why instead of switching. For Claude Code that is not installed, it gives Claude Code's own install commands for that computer's system, each with Copy, a link to the installation guide, and Check again, which opens the backend once the host finds it; from a phone it says the commands run on the computer. `/backend` in the terminal marks it not installed and prints the same commands. Backend descriptors carry them as `install`.
- Run remote relays as their own processes, on any machine, and let the entry assign them (`packages/remote`). A relay registers with `add-relay` on the entry and runs with `relay --config`. It reports its load, connected computers and held authorizations every 10 seconds, and at once when a computer connects or leaves. The entry stops assigning a relay that is shutting down, draining, full or silent for 30 seconds. Sign-outs and revoked computers close on the relay with its next report; if the entry is unreachable, current connections continue. The relay inside the entry stays available (`embeddedRelay`).
- A computer going online times a request to each relay the entry offers, and the entry assigns the closest one it reached unless that relay is much busier; browsers meet the computer on its relay. A relay the computer cannot reach is never assigned, and older computers or entries without the choice keep working.
- Let the entry sit behind a local TCP balancer that shares port 443 by TLS host name (`proxyProtocol`): it reads each visitor's address from the balancer's PROXY protocol header (version 1 or 2) for its rate limits and terminates TLS itself. Headers are accepted only on a loopback listener, from a loopback peer, and required on every connection.
- Sign in to the remote entry with a code sent by email (through Resend), or with Google or GitHub. The first sign-in creates the account, and one verified email address is one account however it signs in. Codes are 6 digits, last 5 minutes and three tries, and their sending is budgeted per recipient, per requesting address and per day; Google and GitHub tokens are discarded. Existing username accounts keep their passwords and can link Google or GitHub from the Account dialog. `passwordSignIn: false` turns username/password sign-in off and `passwordRegistration: false` stops only new password accounts. The entry serves a privacy policy (`/privacy`) and terms (`/terms`); the monitor page uses the site's sign-in instead of its own form, and the entry's sign-in and account pages have no language switch (the language follows the browser). `monitor-access` also takes an account's email address.
- The Web build includes prisel.app's product page (`site.html`): one screen per page over a particle field, with the mark condensing from Halvorsen's system on the first and last pages, replicas of the real terminal, Web and phone clients playing one session, the remote-access path with its packets, and installation. It follows the system's LAB/PRTS choice and shares the app's `prisel.theme` setting.
- Fenced blocks labelled `latex`, `tex` or `katex` show their formulas: each blank-line-separated paragraph becomes a display equation, with or without its own delimiters. A whole document, or a paragraph KaTeX cannot render, stays a code block; the message's copy button keeps the source.
- Show each relay in the administrator monitor: its state, region and current load, plus history charts of connections, forwarding rate, CPU and memory over the last hour, day, week, month or everything recorded. The entry keeps one row per relay per minute (14 days) and per hour (kept) in its own SQLite file, and the page fetches history only for relays on screen, once a minute.

### Changed

- The mark on the Web stage is drawn by particles instead of a glass tube: they swirl on Halvorsen's attractor while `a` rises from 1.4 to 1.89, settle on its periodic orbit, and then drift along it with the same breathing and light pulses. Boot timing is unchanged.

### Fixed

- Show the model and effort a Claude session will really use from the start, as Claude Code's `get_settings` reports them (its messages never report the effort): asked once of a temporary CLI for new sessions and once when a session's own CLI starts. A new session no longer shows no model, and choosing a model keeps the effort slider. When the effort is still unknown, the effort control offers the model's levels with none marked instead of calling the level fixed.
- Name Claude Code's "Default" after the model it runs ("Default (Opus 5.5)") and list Claude's own description of each model instead of its alias. A stored session shows the model it ran ("Opus 5.5") rather than "Default", which today resolves to the same model; context variants such as `claude-opus-5-5[1m]` show as their model.
- Find Claude Code where its native installer puts it (`~/.local/bin`) when that directory is not on the host's PATH, as for a host started before the install.

## [0.9.3]

### Breaking Changes

- Session protocol version 2 is a display and control protocol shared by every backend. Clients receive display entries (`session/history` appends and resets, with `replaces` ending a stream) and display events (`run_*`, `stream_*`, `tool_*`) instead of a session log replica and runtime events; every session request and notification carries `backend` with `sessionId`; sessions declare capabilities, and the host refuses undeclared operations with `Unsupported` (1006) and unavailable backends with `BackendUnavailable` (1007). Settings, projects, pins, model lists and session listing are per backend; native settings use `defaultModel: { provider, id }`. Version 1 clients are refused at `initialize`.

### Added

- Run sessions on a locally installed Claude Code through the same host as native sessions. The host drives `claude` over stream-json and its control protocol (permission prompts as shared questions, model, effort and Claude's permission modes, interrupts, compaction, `!` commands, `/btw`, forks, renames, background tasks, slash commands, statistics, deletion with confirmation) and reads stored transcripts as display history without starting the program. Plan approval shows the plan, the agent's own questions are answered in the shared question card, a subagent's conversation can be watched, and a `!` command run during a turn joins the conversation when it ends. Choosing bypass mode (Full access) restarts Claude Code able to enter it, declaring a sandbox for that process so it also works as root. Claude Code reads its own settings files as usual. Claude Code is never used as a model provider; when it is not installed the backend is listed as unavailable with the reason and nothing falls back to the native runtime. Claude Code's own configuration is never written.
- Switch backends in the terminal with `/backend` (remembered for new terminals) and in the Web/phone client with a switch under the brand; each backend keeps its own workspace of chats, projects, pins, drafts and settings, and the Web settings page configures either backend.
- Add bounded Web history subscriptions with current-branch cursor pages, explicit chunked content reads and viewport-triggered image loading. Keep compact boundaries navigable, preserve live updates and scroll anchors while prepending history, invalidate stale branch cursors, and leave model context unchanged. Retain only the active browser view in memory; no persistent conversation cache or account-server history store.
- Add independent account/device entry and opaque relay source (`packages/remote`), entry-signed one-use admissions, computer-held identities and authenticated Noise channels. Node/Bun/bytecode fixtures cover concurrent clients and live revocation. Add shared-Web account login, device approval, remembered sessions and independent computer switching; isolate browser state and retain per-computer drafts without reloading or replaying commands.
- Add opt-in `host remote login|enable|disable|status|logout` and outbound Host reconnection. Remote enable/disable uses the existing Host without restarting sessions; local startup stays account-independent when remote is off. Remove the superseded computer-password, per-computer HTTPS and callback routes rather than maintaining incompatible login systems.
- Add entry-served Web assets with negotiated compression and font ETags, plus a lightweight administrator-only monitor with aggregate traffic/resource counters and no chat/3D bundle.
- Adapt the shared Web client to the mobile design: Canvas2D knot on the shared boot clock, session/task drawers, keyboard-aware layout, touch model/effort/context sheets and remote device management. Phone Enter inserts a newline; desktop behavior is unchanged.
- Sign in to and out of either backend from any client, including a phone. The host runs the sign-in (`auth/providers`, `auth/login`, `auth/cancel`, `auth/logout`; capability `auth`) and keeps the credentials on its own computer; only the client that started a sign-in sees its links, device codes and questions, and every client learns when someone signed in or out. Claude Code signs in with its own `claude auth` (Claude subscription or Anthropic Console); native providers use their subscription and API-key flows, with ChatGPT's device code offered first to clients on other devices. `/login` and `/logout` now work in Claude sessions too, and the Web client adds an Accounts settings page and a sign-in dialog (`/login` and `/logout` in the composer open it).
- Show a backend account's plan limits and recent usage with `/usage`, in a terminal panel and a Web dialog (`usage/get`; capability `usage`). Claude Code reports its session window, weekly and per-model weekly limits with their reset times, and this computer's usage over the last day and week.

### Changed

- Share one session mirror between the terminal and the Web client and render both from display types. Edit previews, cache-miss notices, `/session` statistics, `/btw`, the model list and the branch tree come from the host; clients no longer rebuild execution context, read working files for previews or match streamed messages by timestamp. Tools of other backends render by their declared kind. A draft's first Web send creates the session with its model, effort and permission mode.
- Anchor mobile startup decoding below the large logo in the final title area, with 12px of extra clearance; slide the Prisel title and subtitle into that area after decoding while retaining the shared boot timing and desktop layout.
- Accept 10–128 character account passwords with matching registration-form and server validation.
- Use device system fonts for Web interface body text and Chinese, including 3D archive labels; retain Montserrat and JetBrains Mono while removing the bundled MiSans downloads.
- Make folded operation segments summary-only in the terminal and Web client: hide all tool cards, file previews, delegated tasks and errors until expanded, preserving manual disclosure state.
- Remove automatic per-turn changed-file summaries from Web conversations; keep the session changes side panel available.
- Display Web activity token counts in trailing parentheses without a down-arrow prefix.
- Replace the hand-written Node WebSocket handshake/frame parser with pinned `ws`, retaining a small Bun-native adapter and shared JSON envelope validation. Add Node/Bun/bytecode transport regressions and an isolated real-native browser acceptance command.
- Distinguish terminal user messages with an adaptive warm surface and expanded tool groups with a lighter surface. Click group whitespace to collapse without resetting individual tool details or intercepting text selection and image rows.
- Trust projects by default: `defaultProjectTrust` now defaults to `always`, so a project's `.prisel` resources load without a prompt and a new installation never stops at one. A project saved as not trusted stays excluded, and `ask` restores the prompt. Claude sessions no longer show the native project-trust warning.
- Never open a browser for a sign-in. The terminal shows the link and copies it to the clipboard; the Web client offers Open and Copy, so a link can be opened on whichever device holds the account. ChatGPT's sign-in methods are named by where they work ("Browser sign-in", "Device code (sign in from any device)"); from another device, the browser sign-in ends on a page whose address is pasted back.

### Fixed

- List only the built-in tools that exist (read, bash, edit, write) in `--help`, with a working read-only example, and say how the default provider is chosen instead of naming one.
- Keep a settings menu (the default permission mode, queue delivery) above the setting cards after it, on an opaque surface, instead of under them.
- Show Web subagent completion and incoming agent messages as independent, initially folded notice rows, outside consecutive-tool groups. Reveal full reports only on opening the notice, preserve sender/completion metadata for referenced history bodies, and leave tool calls and model delivery unchanged.
- Keep the mobile New Chat project menu above recent sessions by lifting only its open picker and containing mobile App. Retain its original anchored placement and all other menu, dialog and keyboard behavior.
- Keep the page-level mobile logo/title behind session and task drawers and settings. Lift the containing mobile App above the external hero while an overlay or its exit scrim is present, without hiding the hero or changing startup timing.
- Own Web startup at the top-level page before access discovery, account lookup or remembered-computer selection. Initialize those routes behind the first-render visibility gate, keep one scene/clock through the handoff, and suppress the intermediate empty computer chooser while restoration is pending. Retain the approved mobile geometry, copy timing and reduced-motion behavior.
- Remove the Web transport-preview/full-content disclosure layer. Deliver complete ordinary page content, automatically fetch large referenced bodies when visible or expanded, keep images viewport-loaded and tool groups folded, and preserve the reading position while details arrive. Retain true history paging, bounded chunk transport, branch guards and unchanged model context/logs.
- Consolidate remote computer switching, signed-in device management and account sign-out into the existing sidebar Host menu. Remove the duplicate computer/account rows without changing local token-based access or stopping computer-owned tasks.
- Keep mobile tool code/diff rows at their declared text size instead of allowing per-row browser inflation. Reserve independent touch-layout space for sidebar session timestamps/status indicators and the always-visible More button, without its desktop overlay or highlight background.
- Make the mobile entrance entirely page-local: a resident logo/title slot exists before Host authentication or remote metadata, so offline connections, slow lists and historical routes cannot consume or hide the animation. Keep the decoder in that stable slot, finish text 240ms before the knot handoff, and reveal the title without relocating the logo or restarting on data arrival.
- Use Noise's maintained WASM ChaCha20-Poly1305 backend when the native runtime lacks that cipher, preventing Bun/bytecode remote channels from disconnecting on session/model responses above the library's small-packet threshold. Retain the protocol, authentication, message limits and Node acceleration; test threshold-sized and multi-frame payloads across all three runtimes.
- Detect silently broken outbound relay connections with Host-initiated, matching-pong heartbeats and bounded timeouts; reconnect automatically instead of reporting stale online status after a network or proxy change.
- Show running shell activity to observing Web clients from shared Host state, not only the browser that launched the command.
- Probe apparently open connections when a browser resumes after suspension; reconnect dead paths without replaying commands or interrupting host-owned work.
- Use Bun's native HTTP/WebSocket upgrade API in native builds instead of writing raw handshakes through Bun's Node HTTP compatibility sockets. Preserve token checks, security headers and the shared session protocol.
- Bound WebSocket connection/initialization attempts and show connecting/reconnecting text while the startup animation awaits the host, rather than leaving an unexplained blank entrance. Ignore stale connection callbacks, reject pending requests without replaying uncertain work, and close upgraded peers during host shutdown.
- Update a Claude session's context usage with every model call of a run, from what that call was sent, instead of only when the run ends; the end of a run still settles it with Claude Code's own count.
- Return from `prisel host stop` only once the host process has exited. `prisel host stop && prisel host run` could start the new host while the old one was still closing its sessions; the old one then removed the new host's socket on its way out, leaving a host that kept serving the web port but that no command could reach.

### Removed

- Remove the unused deprecation-warning helper and superseded Web tool-kind/exploration-summary helpers. Keep the active tool grouping and labels unchanged.

## [0.9.2]

### Changed

- Group consecutive tool calls into operation segments in the terminal and Web client, independent of tool type or assistant-message boundaries. Preserve narration order, manual expansion and hidden thinking; keep file-change previews, delegated tasks and failures visible inside folded segments instead of collapsing whole turns.
- Bound write previews to 10 lines and edit diffs to 20 lines, with explicit expansion and single-column Web diff line numbers. Failed edits show their error rather than speculative successful change counts.
- Show Web thinking, tool execution, retries, approvals and manual/automatic compaction in one bottom-of-transcript activity line. Display growing output-token estimates during generation and reconcile them with provider usage, using the terminal's shared progress tracker.

### Added

- Browse host-side folders from New Chat's working-directory picker, with parent/home navigation, hidden folders, paging, recent locations and explicit selection. Browsing is read-only and does not create/trust a session or change project membership.

### Fixed

- Use the same model-and-reasoning control in Web New Chat and existing sessions. Resolve default-model capabilities without creating a runtime, normalize effort like the host, and apply the chosen pair only on first send.
- Keep typed directory destinations intact when earlier directory listings arrive late.

## [0.9.1]

### Fixed

- Reserve a dedicated history-scroll footer above the terminal composer instead of overwriting a transcript row. Keep it bottom-aligned for short histories, account for resizing and editor/task height changes, and exclude footer/padding rows from transcript selection and mouse routing.

## [0.9.0]

### Breaking Changes

- Rename the product from atria to Prisel (普瑞塞尔). The npm package and command are `prisel`, platform packages are `prisel-<platform>`, global and project configuration use `.prisel`, project instructions use `.prisel/PRISEL.md`, package manifests use the `prisel` key, and environment variables use `PRISEL_*`.
- Prisel has no automatic atria configuration migration or browser-storage import. It does not move `~/.atria`, rename project `.atria/` or `ATRIA.md`, import `atria.*` browser keys, or stop or wait for an atria process. A manual configuration copy must be converted to an independent Prisel configuration.
- Extensions import `prisel`, `prisel-ai`, `prisel-agent`, and `prisel-tui` instead of the atria package names. Internal workspace libraries are not separately published SDK packages.
- Interactive sessions run in a session host and the terminal attaches as a client. Extensions see `ctx.mode === "rpc"`; component-based UI, custom editors, autocomplete providers, and raw terminal input hooks do not render in the attached terminal. Dialogs, notifications, status text, string widgets, working messages, and tool/message/entry renderers remain supported. See the `docs/session-host.md` bundled reference.
- `ask_user` in the interactive terminal uses the select-and-input fallback. Direct users of the internal subagent factory and in-process child entry point must pass a tree-local agent registry; `liveAgentIds()` takes that registry.
- Custom `modelCatalogUrl` mirrors must serve a Models.dev-compatible `catalog.json` containing `providers` and canonical `models`. Legacy provider shards and `provider-catalog.json` are not read by this runtime.

### Added

- A shared session host with terminal and Web clients, synchronized output and settings, background shells, subagents, workflows, and cross-client approvals. `prisel --daemon` keeps sessions running when a terminal disconnects; `prisel attach`, `prisel sessions`, and `prisel host start|run|stop|status` manage them.
- `prisel web` serves the Web client from the session host; `prisel host run --listen [host:]port` enables it at startup. WebSocket clients authenticate with the token under `~/.prisel/host/web-token`.
- Shared Web configuration for new-chat defaults, model selection, reasoning, compaction, retries, queued messages, transport, and model-directory updates. Host update controls can install a newer release and restart the host explicitly.
- A documented session protocol and client API for additional clients, with read-only archive inspection separate from opening or executing sessions. `sessions/inspect` uses current-branch selection, storage-root isolation, and explicit partial results.
- Manually named projects independent of working directories. Create or rename collections, assign each session to at most one project, and transfer or remove membership without moving files or opening historical sessions. Revisioned host storage synchronizes clients; new sessions are unclassified unless explicitly assigned, and forks inherit membership.
- Confirmed deletion for Web projects and sessions. Deleting a project returns its sessions to unclassified without stopping them. Deleting an idle session removes only its own record; busy/approval and concurrent-operation checks protect active work. Cleanup warnings distinguish record deletion from metadata cleanup failures.
- Web appearance settings for Chinese and English, applied immediately and stored per browser without changing the TUI language or model replies.
- An interactive Web context ring with hard-threshold and Context Archive launch markers, actual usage, and keyboard-accessible threshold controls saved through the session protocol.
- Local KaTeX rendering for explicit inline/display math and `math` fences, with bundled fonts, restricted commands, bounded expansion, and escaped-source fallback. Ordinary code and Unicode text are not reinterpreted as formulas.
- `SessionSummary.live.isWorking` and global approval-state notifications keep archive cards, sidebar markers, and activity counts current without requiring model streaming or a session attachment.
- A skippable Prisel knot startup animation using the terminal header. Quiet, resumed, non-interactive, and `PRISEL_NO_ANIMATION=1` starts remain immediate; ordinary typing is preserved.
- Automatic model-directory checks, enabled by default through `autoModelUpdates`, run without blocking startup and hourly while a session or host is active. Manual `prisel model update`, Web Settings → Configuration → Models, and host `models/refresh` remain available when automatic updates are off. Status exposes refresh progress, last attempt, last successful check, and errors; failures retain usable data and make the CLI exit nonzero.

### Changed

- Precompile native releases with Bun ESM bytecode to reduce startup latency while retaining the default terminal opening animation. Bytecode and minification do not encrypt the bundled JavaScript.
- Rebuild the Web client around the approved LAB/PRTS design: local licensed fonts, the Prisel knot, a resident Three.js stage, real session archive, chat/tasks/approvals, and matching settings/host controls. Reduced motion, narrow screens, and unavailable WebGL retain usable static views.
- Synchronize Web startup text, the corner logo, and the resident 3D stage on one timeline with a transparent overlay and a single interface entrance. Restore view/list entrances and retained-panel/popover exits without replaying animations during streaming or clock updates.
- Make Web New Chat an immediate local draft. The host session is created only on first send, and the resident home scene does not wait for runtime initialization. Draft text, images, and choices survive clear failures; prepared sessions are reused for retries. Stale navigation responses cannot steal focus, and uncertain disconnected sends require verification before retrying.
- Replace cwd-based Web project groups with explicit projects and unclassified chats, including the 3D archive. Browser-local file numbers use a host-wide index stable across project transfers, remain display-only, and stay unassigned for drafts. Simplify the Web brand to the knot and PRISEL, and replace canned homepage suggestions with the three most recent real sessions.
- Replace the terminal's large getting-started frame with the unframed knot lockup and live HOST/MODEL/DIR/CONTEXT/SESSION fields. Keep project guidance compact, with full help and release notes available separately.
- Refresh built-in terminal palettes with copper/amber accents and adaptive secondary colors while inheriting the terminal background and main foreground. Custom themes retain their explicit colors. Use the Prisel knot as the working indicator and retain `AGENT` labels for delegation and communication without adding message role headers.
- Display clipboard images as compact `[image #N]` attachment labels instead of temporary paths. Labels retain their underlying file references for submission and external editing; supported custom editors can opt into the attachment API.
- Read Models.dev directly instead of relying on a Prisel-hosted catalog or scheduled pi-ai catalog generation. Matching canonical capabilities take precedence over service defaults; absent or unrecognized metadata retains existing values. New providers still require a locally supported protocol.
- Store public metadata in `~/.prisel/model-catalog.json`, separately from native discovery in `models-store.json`. A bundled, reviewable Models.dev capability snapshot complements the AI package's transport/model snapshot for offline use.
- Newly discovered providers do not read environment variables declared by remote metadata. Log in to the provider or configure its `apiKey` in local `models.json` before use. Built-in and user-configured providers retain their environment mappings, OAuth, and transports.
- Separate human guides in root `docs/` from embedded agent references in `agent-docs/`. Keep `docs/...` and `examples/...` tool lookups, derive the bundled README from the agent reference index, and exclude repository policies, design guides, and the roadmap from the bundle. Correct outdated configuration, permissions, SDK, and development instructions.
- Rename native Windows source launchers from `pi-test.bat` / `pi-test.ps1` to `dev.bat` / `dev.ps1`, and resolve source aliases through the repository TypeScript configuration. `--no-env` clears selected environment variables; it does not disable credential-file loading.
- Route repository and workspace tests through a shared offline runner with temporary home/state/config directories, an environment allowlist, bounded concurrency, explicit live-suite exclusions, and Web test/typecheck coverage. The shell wrapper no longer moves user credentials. Test-only OAuth access requires explicit opt-in and never writes refreshed credentials to disk.
- Audit root/workspace development, production, optional, and peer dependencies, with installed-package signature checks and a separate push/PR/scheduled/manual audit workflow. Explicit flags prevent inherited workspace or offline settings from narrowing or skipping the audit.
- Refresh reviewed dependencies to Undici 8.11.2, minimatch 10.2.6, Vitest/coverage 4.1.11, and patched transitive versions of brace-expansion, PostCSS, nanoid, protobufjs, and shell-quote. Retain existing SDK/framework major versions and update the sandbox example's independent lockfile.
- Replace shx build operations with fixed-workspace Node filesystem tasks, removing the shelljs/fast-glob/micromatch/braces build-only chain without replacing runtime glob matching.

### Removed

- The scheduled pi-ai fallback-update workflow. Model-directory refreshes do not require a Prisel-owned generation job; release snapshots remain manually reviewable.

### Fixed

- Isolate subagent registries by session tree and extension-module caches by project. Contain exceptions in `AgentSession.subscribe()` listeners, and load finished subagent transcripts from saved sessions when needed.
- Keep persistent runtime-test sessions in explicit temporary storage and make host session creation default to its own agent directory rather than the process-global directory.
- Prevent release preparation from overwriting existing version artifacts. Serialize preparations with a repository lock, reserve version paths exclusively, promote validated tarballs without replacement, and expose the manifest only after the entire batch is ready. Retain incomplete reservations for inspection and reject source changes during a build.
- Resolve each workspace's actual Vitest installation in both package-local and npm-hoisted layouts without falling back outside the repository. Align coding-agent's production TypeScript build with NodeNext for JSON import attributes on the supported Node baseline.
- Keep the terminal startup guide at the beginning of the scrollable transcript rather than deleting it on first send. Fill short views below their content so the editor remains aligned above the footer/tasks area.
- Gate terminal input/footer chrome before the first startup paint to prevent flashing before the opening animation. Early input or skip gestures during theme detection neither replay the animation nor lose typed text.
- Route complete empty bracketed-paste notifications to image paste, covering terminal Paste actions that do not send a raw Ctrl+V key. Preserve nonempty and whitespace pastes as text and handle fragmented framing without changing terminal, Bash, or WSL configuration.
- Improve WSL clipboard image/text reads through a direct Windows memory bridge, preserve text fallback after image-read failures, provide safe diagnostics, and support Alt+V alongside Ctrl+V. Image attachments remain private temporary files.
- Make terminal drag selections visible with paired high-contrast foreground/background colors without repainting normal content; custom selection backgrounds remain respected.
- Keep the built-in knot indicator synchronized with theme changes without replacing custom frames or restarting a disposed indicator. Place shell summaries before workflows/subagents and preserve task selection by ID as entries change.
- Keep focused No/Deny buttons authoritative for keyboard approvals, and prevent archive navigation shortcuts from intercepting PIN/export/tab controls. Preserve drafts and failed approvals, roll back failed pin changes, and invalidate stale archive inspections and deleted records across clients.
- Return 404 for missing, directory, and prototype-key static asset requests instead of crashing the Web host.
- Use canonical total context (`limit.context`) and independent output limits rather than treating input limits or 272K pricing thresholds as context-window caps. Apply explicit `models.json` model overrides last, including after custom entries and extension updates.
- Refresh same-ID model capabilities immediately for idle sessions or at safe turn boundaries for busy sessions, without changing selection or history. Compaction continues using the configured ratio and refreshed context window.
- Update Codex effort/context metadata for known and newly discovered IDs, prefer `max_context_window` over `context_window`, and preserve cached capabilities when fields are absent. OpenAI canonical metadata enriches subscription entries without adding API-only models to discovery.
