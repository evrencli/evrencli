<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/evren-logo-koyu.svg">
    <img alt="EVREN CLI" src="assets/site/evren-logo-acik.svg" width="420">
  </picture>
</h1>

<sub><b>AN AI CODING AGENT FOR THE TERMINAL</b></sub>

### Your code. Your terminal. Your voice.

An AI coding agent that lives in your terminal. **Say it, approve it, hear it.**<br>
evren is a single binary that reads, edits and runs commands in your project. No Node, Python or other CLI required.

[![Latest release](https://img.shields.io/github/v/release/evrencli/evrencli?include_prereleases&label=release&color=0ea5e9)](https://github.com/evrencli/evrencli/releases/latest)
[![Platforms](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20%7C%20Linux%20x86__64%20%7C%20Linux%20arm64-4b5563)](#installation)
[![Status](https://img.shields.io/badge/status-alpha-f59e0b)](#known-limitations)
[![License](https://img.shields.io/badge/license-freeware-9ca3af)](LICENSE.txt)

[In four steps](#in-four-steps) · [Features](#features) · [How it works](#how-it-works) · [Installation](#installation) · [FAQ](#frequently-asked-questions) · [Releases](https://github.com/evrencli/evrencli/releases) · [Türkçe](README.md)

</div>

> [!NOTE]
> **EVREN CLI is an independent community project. It is not an official client published by SSYZ or EVREN.**
> It works with your own EVREN API key; model calls spend credits from your account.

> [!IMPORTANT]
> This is an **alpha** release (`0.2.0-alpha.9.3`); commands, settings and behaviour may change in later releases. See
> [Known limitations](#known-limitations). **The user interface is in Turkish in this release.**

<div align="center">

https://github.com/user-attachments/assets/7185aac7-cefb-49b1-b0b5-9b9a8c279c68

▶ Play it above (3 min, Turkish audio, burned-in Turkish subtitles) · [Download 1080p](media/evren-tanitim.mp4) · [Subtitle file (SRT)](media/evren-tanitim.srt)<br>
<sub>The people and voices in the video are AI-generated; the terminal screen recordings are real (macOS).</sub>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/hero-dark.png">
    <img src="assets/site/en/hero-light.png" width="100%" alt="An evren terminal window titled ‘evren — ~/projeler/site’ (interface text in Turkish). evren was typed in the shell; the welcome card shows version 0.2.0-alpha.9.2, model deepseek-v4.1-flash, permission mode accept-edits (edits automatic, commands need approval), project ~/projeler/site and ‘key: system keychain’. The request: ‘Run an SEO, GEO and rich-results audit, then run the tests.’ Three subagents are listed as done: general#1 SEO audit, 7 tools, 48 seconds; general#2 GEO audit, 5 tools, 1 minute 2 seconds; general#3 rich results, 4 tools, 39 seconds. Then ‘Run npm test, exit 0’ and evren's summary: missing meta descriptions added, JSON-LD schema fixed, tests passed. At the bottom: the input box and a status line with model, permission mode, context 18 percent, about 0.0123 credits and the seatbelt sandbox.">
  </picture>
</p>
<p align="center"><sub>Real interface text (shown in Turkish); the scene is illustrative.</sub></p>

## In four steps

### Works without a keyboard. Works in parallel.

Say it, split it, approve it, undo it. The terminal scenes below are drawn with evren's real (Turkish) interface text; the
clips next to them come from a real session in the demo video. The clips are silent; what is said is written underneath,
translated.

### 01 · Say — Speak. evren listens.

In voice mode evren listens while idle, sends your request on its own once you stop talking, and reads the answer aloud in a
spoken-friendly form. Designed for people with low vision.

`evren --sesli` · Listening → Speech detected → Transcribing → “Working on it.”

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/story-1-say-dark.png">
    <img src="assets/site/en/story-1-say-light.png" width="720" alt="Say scene: a voice waveform across the top of the evren terminal. The welcome card shows model deepseek-v4.1-flash and the default permission mode. The spoken request has been transcribed: ‘Fix the README title, then run the tests.’ (in Turkish). Below it, a ‘thinking, 1 second, esc cancel’ line and, in the input box, ‘speaking, esc interrupts’. The status line ends with ‘voice’. A bubble under the window reads ‘EVREN SPEAKS: Working on it.’ (in Turkish).">
  </picture>
</p>
<p align="center"><sub>Scene: the request is spoken; evren answers “Working on it.”</sub></p>
<p align="center">
    <img src="assets/sesli-gorev.gif" width="720" alt="Recording from a real session: evren in voice mode. The developer gives the task by voice; evren says ‘Working on it’ and two subagents start: one scans the form buttons, one writes button-label tests.">
</p>
<p align="center"><sub><b>Heard:</b> “Work with two subagents: one scans the form, the other writes tests.” → “Working on it.” → both subagents start.</sub></p>

### 02 · Split — Big jobs, split and run in parallel.

The model hands work to subagents with their own context through the task tool; tasks in the same reply run in parallel.
Each subagent's steps stream to the main screen, and the one awaiting approval comes to the front. `/ps` lists them all as
plain text.

Work is split → 2 running · 1 queued → 1 awaiting approval → All done

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/story-2-split-dark.png">
    <img src="assets/site/en/story-2-split-light.png" width="720" alt="Split scene: the request ‘Run an SEO, GEO and rich-results audit of the site.’ (in Turkish). Three subagent rows: general#1 SEO audit running, 14 seconds, 5 tools, with steps ‘read index.html’, ‘search meta src’ and ‘read robots.txt running’; general#2 GEO audit awaiting approval; general#3 rich results running, searching for application/ld+json. Activity line: ‘3 subagents: 2 running, 1 awaiting approval’.">
  </picture>
</p>
<p align="center"><sub>Scene: three subagents, one awaiting approval.</sub></p>
<p align="center">
    <img src="assets/terminal.png" width="720" alt="The real evren interface: the user's request, a four-step plan and two subagents running in parallel (explore#1 scans the form, general#2 writes tests). At the bottom, the input box and a status line with model, permission mode, context, sandbox and voice mode.">
</p>
<p align="center"><sub>Real session: a four-step plan and two parallel subagents.</sub></p>

A subagent can run on a cheaper model for easy work or a stronger one for hard work; a much more expensive model asks you
first.

### 03 · Approve — Nothing happens behind your back.

When a tool call needs approval, a four-option card replaces the input box; file changes show a diff. Dangerous commands
such as `git push` are asked in every mode. Commands run in a sandbox: seatbelt on macOS, bubblewrap on Linux (no sandbox on Windows).

`evren --mode plan` · Diff preview → Yes → edited → Dangerous command: git push → No, stop

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/story-3-approve-dark.png">
    <img src="assets/site/en/story-3-approve-light.png" width="720" alt="Approve scene: the request ‘Fix the README title and push the change.’ (in Turkish). README.md has been edited, plus 1 minus 1. Then a red-framed approval card: ‘Run command: git push origin main’, a sandbox note saying it can only write to the project and temp folders, and the red warning ‘Warning: pushing to a remote repository’. Options: 1. Yes, 2. Yes, always: bash(git push*), 3. No, stop (selected), 4. No, write a note to the model. Under the card, a bubble ‘EVREN SPEAKS: Run command. Run: git push origin main. Do you approve? Say yes, no or always allow.’">
  </picture>
</p>
<p align="center"><sub>Scene: <code>git push</code> is asked in every mode, and the question is read aloud.</sub></p>
<p align="center">
    <img src="assets/sesli-onay.gif" width="720" alt="Recording from a real session: an approval card asks to write a test file. The developer says ‘Yes’; evren answers ‘Approved’ and the subagent continues.">
</p>
<p align="center"><sub><b>Heard:</b> “Say yes, no, or always allow.” → “Yes.” → “Approved.”</sub></p>

Whatever the permission mode (including `bypass`), dangerous commands such as `git push`, recursive deletes, `sudo`, remote
`curl`/`ssh` and `… | sh` wait for your approval. In voice mode the warning is read before the question.

<p align="center">
  <img src="assets/guvenlik.gif" width="720" alt="Recording from a real session: even in bypass mode, git push opens an approval card with a ‘Warning: pushing to a remote repository’ notice. The developer says ‘No’; evren rejects the command and asks how to continue.">
</p>
<p align="center"><sub><b>Heard:</b> “Warning: pushing to a remote repository. Run command.” → “No.” → “Denied. How should I continue?”</sub></p>

### 04 · Undo — Changing your mind is fine.

Before each turn evren keeps the files as they were; `/undo` restores the last turn that changed them. Even after you close
the session, `evren -c` picks up the last session in this project where you left off.

`/undo` → Files restored → Leave the session → Resume with `evren -c`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/story-4-undo-dark.png">
    <img src="assets/site/en/story-4-undo-light.png" width="720" alt="Undo scene: at the top, a leftover line from /undo with a restore symbol and ‘src/seo.ts’. Then ‘evren -c’ typed in the shell; the welcome card (model deepseek-v4.1-flash, default mode, project ~/projeler/site, key in the system keychain) and a green ‘Session resumed (24 messages).’ line (in Turkish). The last request is redrawn: ‘Fix the README title, add SEO meta tags.’ An empty input box and the status line follow.">
  </picture>
</p>

#### The result: the screen reader now says the button's name

<p align="center">
  <img src="assets/voiceover-oncesi-sonrasi.gif" width="720" alt="Before: VoiceOver only says ‘Button’ on the submit button. After the fix: ‘Show password, toggle button’ and ‘Sign up, button’ (in Turkish).">
</p>
<p align="center"><sub><b>Before</b> VoiceOver: “Toggle button.” · “Button.” — <b>After</b> VoiceOver: “Show password. Toggle button.” · “Sign up. Button.”</sub></p>

## Features

### Everything an agent needs, in one binary.

From installation to voice, everything a coding agent needs.

#### Highlights

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/highlights-dark.png">
    <img src="assets/site/en/highlights-light.png" width="100%" alt="Six highlight cards, each with a short description and a small terminal example. 1) One binary. Nothing else: no Node, Python or other CLI; example ‘sh install.sh’ and ‘evren doctor’ (offline environment check). 2) Just talk. evren listens: your request is sent when you stop talking and the answer is read aloud; example ‘evren --sesli’ and approving by voice with yes, no, always. 3) Nothing changes without you: an approval card opens before a file is written or a command runs; example diff changing ‘let limit = 10’ to ‘40’ and four options. 4) One turn back. One command: /undo restores the last turn; example src/lib.rs and tests/api.rs restored. 5) No telemetry. Key in the keychain: known secrets in output are masked; example ‘token: [GİZLİ]’. 6) See your spend at any time: the status line shows estimated credits, /cost breaks down tokens, cache and quota.">
  </picture>
</p>

#### Up close

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/features-dark.png">
    <img src="assets/site/en/features-light.png" width="100%" alt="A grid of eight feature cards. Turkish-first, voice-ready: interface, commands and answers in Turkish; hands-free with evren --sesli, approve by voice; dictate with Ctrl+R in the full interface. Parallel subagents: work is split across subagents with their own context; built-in general and read-only explore; /agents. Permission modes and sandbox: default, accept-edits, plan, bypass; dangerous commands confirmed in every mode; commands run inside seatbelt on macOS or bubblewrap on Linux with network off. Sessions, resume and undo: evren -c, /resume, /undo, /diff. MCP, hooks and skills: tools from MCP servers, hooks on events, skills in Markdown; project definitions only run after evren trust. Headless and JSON: evren -p with --output-format json or stream-json. Web reading: web_fetch asks permission per domain and marks content as untrusted; web search is off by default. Developer trace: evren --dev writes API traffic to a file only you can read, with the key masked; evren trace list, diff, check.">
  </picture>
</p>

Also: **looking at the screen and images** (`look`: “what's on the screen?”, “what does this error say?”; PNG/JPEG/WebP/GIF/PDF),
**resilience to connection problems** (waits and retries while the server is busy; an interrupted reply continues with Enter
or `devam`, and the request is never resent on its own), **project memory** (`EVREN.md`, `#note`), **smart routing** and
**credit tracking**. All of it is in the catalogue below.

## How it works

### From install to first task.

Install, enter your key, then type or say what you need.

1. **Install.** A single binary, installed with a package or a portable archive. No Node, Python or other CLI required.<br>`sh install.sh` · `evren --version`
2. **Type evren.** Open it in your project folder. If no key is found, a three-step wizard starts: API key, default model, permission mode. The key goes to your OS keychain, not to disk.<br>`evren`
3. **Type or say what you need.** Write it in plain words. Or turn on voice chat: your request is sent when you stop talking and the answer is read aloud. In the full interface, <kbd>Ctrl</kbd>+<kbd>R</kbd> lets you dictate.<br>`evren "fix the tests"` · `evren --sesli`
4. **It plans and splits the work.** For multi-step work it keeps a task plan. Independent parts go to subagents with their own context; tasks in the same reply run in parallel. Long commands keep running in the background.<br>`/todos` · `/agents` · `/ps`
5. **You approve.** Before writing a file or running a command, an approval card opens and shows the change as a diff. The permission mode sets how much freedom it has; <kbd>Shift</kbd>+<kbd>Tab</kbd> cycles modes.<br>`/mode plan` · `/mode accept-edits`
6. **It tests and sums up.** It runs your tests and summarises what it did. Review the diff; if you don't like it, undo the last turn with one command. Pick up where you left off tomorrow.<br>`/diff` · `/undo` · `evren -c`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/site/en/how-it-works-dark.png">
    <img src="assets/site/en/how-it-works-light.png" width="720" alt="How-it-works timeline: steps 1 to 6 on a vertical line, with each step's title and description on the left and copyable command boxes on the right. Step 1 Install: sh install.sh, evren --version. Step 2 Type evren: evren. Step 3 Type or say what you need: evren &quot;fix the tests&quot;, evren --sesli. Step 4 It plans and splits the work: /todos, /agents, /ps. Step 5 You approve: /mode plan, /mode accept-edits. Step 6 It tests and sums up: /diff, /undo, evren -c.">
  </picture>
</p>

**Example — test, fix, test again:** evren runs the test, sees red, fixes the code and runs the test again. File changes are
shown as a coloured diff on the approval card.

<p align="center">
  <img src="assets/kirmizi-yesil.gif" width="720" alt="Recording from a real session: first a red test run: FAILED, three buttons have no accessible name. Then a diff in index.html adding aria-label to three buttons. Finally a green run: 5 tests passed.">
</p>
<p align="center"><sub>Red: 3 buttons without an accessible name → <code>index.html</code> fix → green: 5 tests passed.</sub></p>

## Feature catalogue

**All in one catalogue.** 96 features in 23 categories, each with a one-line summary and its related
command or shortcut. Click a category name to open it.

<details>
<summary><b>Installation and removal</b> · 3</summary>

_A single binary, evren. Install it from a package or a portable archive; no Node, Python or other CLI is required._

- **Install from a package or archive**: Install with the macOS `.pkg`, the Debian/Ubuntu `.deb`, the Windows `.msi`, or the installer in the portable archive.
- **Uninstall**: The uninstaller depends on the install method; ~/.evren is left untouched. — `evren logout`
- **Version and help**: evren --version shows the version; evren --help and evren &lt;subcommand&gt; --help show usage. — `evren help` `--version` `-V` `--help` `-h`

</details>

<details>
<summary><b>First-run wizard and key management</b> · 2</summary>

_On first launch, EVREN asks for your API key, default model and permission mode. The key is kept in the OS credential store (keychain) and never written to disk in plain text._

- **First-run wizard**: If no key is found, evren runs a three-step wizard at startup: API key, default model, permission mode.
- **Sign in and sign out (login / logout)**: evren login validates the key and stores it in the OS credential store; evren logout deletes that entry. Inside a session, /login and /logout do the same. — `/login` `/logout` `evren login` `evren logout`

</details>

<details>
<summary><b>Interactive UI (TUI)</b> · 13</summary>

_An inline interface that opens inside your terminal, with a fixed input box and a status bar. Without a terminal, or when EVREN_SIMPLE_UI=1 is set, it falls back to line mode._

- **Start an interactive session**: Run evren with no arguments to open a session; evren "prompt" opens one with a first prompt. — `-m` `--mode` `-C`
- **Screen layout and status bar**: Completed output is written to the terminal scrollback; at the bottom sit a live area, a multi-line input box (or the approval card) and the status bar. — `/status`
- **Keyboard shortcuts (full-screen UI)**: Shortcuts in the input box for editing, history, cancel, exit and voice. — `/help` <kbd>Enter</kbd> <kbd>Shift</kbd>+<kbd>Enter</kbd> <kbd>Alt</kbd>+<kbd>Enter</kbd>
- **Switch permission mode with Shift+Tab**: Shift+Tab cycles the permission mode default → accept-edits → plan → default. If the session was started with bypass, the cycle is plan → bypass → default. — `/mode` `--mode` `--bypass` <kbd>Shift</kbd>+<kbd>Tab</kbd>
- **Slash command menu**: When input starts with '/', matching built-in commands, custom commands and skills are listed in a menu. — `/help` <kbd>Tab</kbd> <kbd>↑</kbd> <kbd>↓</kbd>
- **Approval card**: When a tool call needs approval, a four-option card replaces the input box; file changes show a diff preview. — <kbd>PgUp</kbd> <kbd>PgDn</kbd> <kbd>Esc</kbd>
- **Cancel, exit and message queue**: Esc or Ctrl+C cancels the running reply; while busy, Enter queues your message. — `/exit` <kbd>Esc</kbd> <kbd>Ctrl</kbd>+<kbd>C</kbd> <kbd>Ctrl</kbd>+<kbd>D</kbd>
- **Resuming an interrupted reply (Enter / continue)**: If a reply stops mid-stream because the connection dropped or the stream stalled, the request is not resent automatically; an empty Enter, or typing or saying “devam” (continue), picks it up where it left off in one step. — `/compact` <kbd>Enter</kbd>
- **!command and #note input**: !command runs in the shell and its output is attached to your next request; #note adds a note to the project's EVREN.md. — `/memory`
- **Line mode (simple UI)**: With EVREN_SIMPLE_UI=1, TERM=dumb or no full terminal, a classic line editor is used. — <kbd>Shift</kbd>+<kbd>Tab</kbd> <kbd>Tab</kbd> <kbd>Ctrl</kbd>+<kbd>R</kbd>
- **Live tool and subagent activity**: An indicator while tool arguments are being prepared, tool start/finish cards, and live streaming of subagent steps to the main screen. — `/agents`
- **Subagent cards, status badges and task board (/ps)**: Each subagent appears on a card matched by the call_id of its task call, with an explicit status badge. /ps (alias /gorevler) prints the task board immediately, even while the model is working. — `/ps` `/gorevler`
- **Characters typed with Option / AltGr**: On macOS, with the terminal's “Use Option as Meta key” setting on, Option+key combinations type the correct character (Option+3 = # on a Turkish-Q keyboard). — `/hafiza` <kbd>Alt</kbd>+<kbd>B</kbd> <kbd>Alt</kbd>+<kbd>F</kbd>

</details>

<details>
<summary><b>Subcommands and global flags</b> · 3</summary>

_evren provides 15 subcommands (plus help) and root flags. -m, --mode, --bypass, -C, -v and --dev can be combined with any subcommand._

- **Subcommand overview**: login, logout, doctor, models, quota, sessions, trust, init, update, ask, dinle, seslendir, mcp, karar, trace and help. — `evren login` `evren logout` `evren doctor` `evren models` `evren quota`
- **Global flags**: -m/--model, --mode (alias --permission-mode), --bypass (alias --yolo), -C/--cd, -v/--verbose and --dev can go before or after the subcommand. — `-m` `--model` `--mode` `--permission-mode` `--bypass`
- **Guard against subcommand names being sent as prompts**: If a one-word prompt such as evren -- models is a subcommand name, no paid request is sent and a descriptive error is shown. — `-p`

</details>

<details>
<summary><b>Slash commands</b> · 6</summary>

_35 built-in commands starting with / in an interactive session; custom commands and skills are also invoked with /. Full list: `/help`._

- **Session commands**: /help, /clear, /compact, /resume, /sessions, /export, /exit. — `/help` `/clear` `/compact` `/resume` `/sessions`
- **Model and mode commands**: /model, /mode, /effort, /reasoning. — `/model` `/mode` `/effort` `/reasoning`
- **File, undo and security commands**: /diff, /undo, /init, /memory, /hafiza, /todos, /ps, /gorevler, /permissions, /allow, /sandbox. — `/diff` `/undo` `/init` `/memory` `/hafiza`
- **Extension commands**: /skills, /agents, /mcp, /hooks list the configured extensions. — `/skills` `/agents` `/mcp` `/hooks`
- **Voice and routing commands**: /oku [on|off] reads replies aloud; /sesli [on|off] turns hands-free voice chat mode on/off; /routing [on|off] turns smart routing on/off for this session. — `/oku` `/sesli` `/routing`
- **Account and status commands**: /status, /cost, /login, /logout, /doctor. — `/status` `/cost` `/login` `/logout` `/doctor`

</details>

<details>
<summary><b>Models and model selection</b> · 4</summary>

_The built-in catalog works offline; the live list is fetched from the free /models endpoint. Choose a model on the command line, via the environment, in config, or with /model._

- **Model catalog**: evren models lists the chat models usable as an agent, with context window and price. — `/model` `evren models` `--refresh` `--all`
- **Model selection and precedence**: Precedence: -m &gt; EVREN_MODEL &gt; model in config.toml &gt; deepseek-v4.1-flash. A resumed session continues with its own model. — `/model` `-m` `--model`
- **Fallback models**: Only if fallback_models is explicitly set, its models are tried in order when the primary model returns 503/429/5xx, a stalled stream, or model not found.
- **Reasoning effort and thinking text**: Set low/medium/high with /effort or reasoning_effort; the parameter is not sent to models that do not support it. /reasoning shows the thinking text. — `/effort` `/reasoning`

</details>

<details>
<summary><b>Permission modes and rules</b> · 5</summary>

_Four permission modes plus allow/ask/deny rules. Dangerous commands require approval in every mode._

- **Permission modes**: default: writes and commands need approval. accept-edits: in-project edits are automatic, commands need approval. plan: read-only. bypass: everything runs without approval (except dangerous commands). — `/mode` `/permissions` `--mode` `--permission-mode` `--bypass` <kbd>Shift</kbd>+<kbd>Tab</kbd>
- **allow / ask / deny rules**: Rules take the form tool or tool(pattern), with * and ? wildcards. Evaluation order: deny → plan restriction → ask/dangerous → allow and session permissions → mode default. — `/allow` `/permissions` `--allow` `--deny`
- **Dangerous command checks**: Recursive deletes, sudo, nested shells (bash -c), piping into a shell (… | sh, base64 -d … | bash), eval/source, inline code (python -c, perl -e, ruby -e, node -e, php -r, deno eval, osascript -e), xargs, find -delete / find -exec rm, mv/cp/rm/truncate/tee/sed -i or &gt; / &gt;&gt; redirection that touches hidden files and directories in the home directory (~/.ssh, ~/.gnupg, ~/.aws, ~/.config, ~/.zshrc…), fork bombs, remote curl/wget/ssh/scp/rsync/nc, git push/reset --hard/clean, package publishing, disk operations, launchctl/systemctl, crontab and dynamic command names require approval in every mode.
- **Compound and unparseable commands**: For commands joined with ; && || | &, each part must match an allow rule on its own; harmless filters such as | tail and | grep are exempt.
- **In-session 'always allow'**: Choosing 'Evet, hep' ("Yes, always") on an approval adds a narrow session rule, previewed on the card. — `/permissions`

</details>

<details>
<summary><b>Command sandbox</b> · 2</summary>

_The bash tool and !command run inside the OS sandbox: seatbelt on macOS, bubblewrap on Linux. Network access is off by default._

- **Sandbox modes**: auto: sandbox if available, otherwise none. strict: commands are rejected if no sandbox is available. off: no sandbox. — `/sandbox` `/status`
- **In-session control with /sandbox**: /sandbox off turns isolation off for this session, /sandbox on turns it back on, and /sandbox status shows the backend, network state and writable paths. — `/sandbox`

</details>

<details>
<summary><b>Model tools</b> · 10</summary>

_Built-in tools the model can call: files, search, shell, background processes, git, task plan, web fetch and search, skills and subagents. MCP tools are added separately._

- **Reading and listing files (read_file, list_dir)**: read_file reads with line numbers (2000 lines by default, paginated with offset/limit); list_dir respects .gitignore and lists up to 5 levels deep and 500 entries.
- **Writing and editing files (write_file, edit_file, multi_edit)**: write_file creates or replaces a file, edit_file replaces text by exact match, and multi_edit changes several files atomically. — `/undo` `/diff`
- **Search (grep, glob)**: grep searches contents with Rust regex (content / files_with_matches / count, context lines, case sensitivity); glob finds files by name pattern (up to 200, newest first).
- **Shell (bash)**: Runs commands in the project root with bash/sh; returns stdout+stderr and the exit code.
- **Background processes (run_in_background, bash_output, kill_bash, /ps)**: Long-running commands (dev servers, watchers) start in the background; read their output with bash_output and stop them with kill_bash. — `/ps`
- **Git tools (git_status, git_diff, git_log, git_commit)**: Status, diff, log and local commits. There is no push. — `/diff`
- **Task plan (todo_write, /todos)**: For multi-step work, the model keeps a pending / in_progress / completed list, visible on screen and via /todos. — `/todos`
- **Reading web pages (web_fetch)**: The model fetches the page at a given URL and reads it as plain text. Each domain needs approval; 'always allow' allows only that domain.
- **Web search (web_search)**: Returns titles, URLs and short snippets from the configured search provider (your own SearXNG or the Brave Search API). Off by default: no query leaves your machine until a provider is set.
- **Vision tool (look): looking at the screen and at images**: For requests such as "what's on the screen", "what does this error say", "where is that button" or "look at this picture", the model takes a screenshot or looks at the given image/PDF file and returns a short description in Turkish that reads well aloud. There is no command; the tool is called automatically from natural language.

</details>

<details>
<summary><b>Diff, undo and checkpoints</b> · 2</summary>

_File changes are saved before each turn; /undo reverts the last turn and /diff shows the changes._

- **Per-turn checkpoints and /undo**: Before write_file, edit_file and multi_edit, the file's state at the start of the turn is saved; /undo restores the last turn that made changes. — `/undo`
- **Diff preview and /diff**: A colored unified diff on the approval card; /diff shows git diff HEAD in a git repository, otherwise the files changed in the session. — `/diff`

</details>

<details>
<summary><b>Sessions and resuming</b> · 3</summary>

_Each session is stored as append-only JSONL under ~/.evren/sessions; resume with -c, -r or /resume._

- **Persistent session log**: Messages, usage, compaction and the title are written line by line to JSONL; --no-session saves nothing. — `--no-session`
- **Resuming (-c, -r, /resume)**: -c resumes the latest session in this project, -r &lt;id&gt; a specific session (a unique prefix is enough), and -r with no argument the latest session. The last 30 messages are redrawn on screen. — `/resume` `/sessions` `evren sessions` `-c` `--continue`
- **Export and new session**: /export [dosya] saves the conversation as markdown inside the project; /clear starts a new session with the same settings. — `/export` `/clear`

</details>

<details>
<summary><b>Context management and compaction</b> · 3</summary>

_Context usage is tracked; at the threshold, old tool output is trimmed first, and if that is not enough, the model writes a summary._

- **Automatic compaction**: Compaction runs automatically when usage reaches the compact_threshold ratio (default 0.8); if the server reports a context overflow, EVREN compacts once and retries. — `/status`
- **Manual compaction (/compact)**: /compact [odak] summarizes the conversation; the optional focus text says what the summary should preserve. — `/compact`
- **Prompt caching**: The system prompt and tool order are kept byte-for-byte stable and history is append-only, so the server cache achieves a high hit rate. — `/cost`

</details>

<details>
<summary><b>EVREN.md and project memory</b> · 3</summary>

_EVREN.md files are loaded into the system prompt in every session; add notes with #&lt;note&gt;._

- **EVREN.md load order**: ~/.evren/EVREN.md → EVREN.md files in parent directories (up to the git root) → &lt;root&gt;/EVREN.md → &lt;root&gt;/.evren/EVREN.md → &lt;root&gt;/EVREN.local.md. — `/memory`
- **Adding notes (#&lt;note&gt;, /memory add, /hafiza)**: #&lt;note&gt;, /memory add &lt;note&gt; or /hafiza &lt;note&gt; appends a bullet to the ## Notlar ("Notes") section of EVREN.md in the project root. — `/memory` `/hafiza`
- **Creating EVREN.md (evren init, /init)**: evren init writes a template offline; /init asks the model to examine the codebase and prepare the file. — `/init` `evren init`

</details>

<details>
<summary><b>Configuration and trust model</b> · 4</summary>

_Layered settings: defaults → ~/.evren/config.toml → (trusted) .evren/config.toml → EVREN_MODEL → command line. Settings from other tools are never read._

- **User directory (~/.evren)**: config.toml, EVREN.md, trusted.json, history.txt, models.json, sessions/, skills/, commands/, agents/, updates/, traces/ (only when the developer trace is on). Can be changed with EVREN_HOME.
- **config.toml layers and rules**: For single values the higher layer wins; permissions, hooks and mcp_servers are merged; an unknown key is an error. — `evren doctor`
- **Trust model (evren trust)**: A project's .evren/config.toml is read in restricted form until the project is marked trusted with evren trust. — `evren trust` `-C`
- **Environment variables**: EVREN_LLM_API_KEY, EVREN_MODEL, EVREN_HOME, EVREN_CREDENTIAL_STORE, EVREN_SIMPLE_UI, EVREN_UPDATE_MANIFEST, EVREN_DEV, NO_COLOR; for testing and recording, EVREN_VOICE_INPUT and EVREN_TTS_SAVE_DIR.

</details>

<details>
<summary><b>Skills, custom commands, subagents, hooks and MCP</b> · 8</summary>

_Skills, slash commands and subagents are defined as Markdown files; hooks are defined in config.toml. MCP servers (local stdio or remote HTTP) are added to config.toml by hand or with evren mcp._

- **Skills**: ~/.evren/skills/&lt;name&gt;/SKILL.md or .evren/skills/&lt;name&gt;/SKILL.md; the model loads a skill with the skill tool when a request fits, and the user invokes it with /&lt;name&gt;. — `/skills`
- **Custom slash commands**: ~/.evren/commands/*.md or .evren/commands/*.md; a subdirectory becomes dir:name. The $ARGUMENTS and $1…$9 placeholders are filled in. — `/help`
- **Subagents (task tool)**: Using the task tool, the model delegates work to a subagent with its own context. Built-in: general (all tools) and explore (read-only). Multiple task calls in the same response run in parallel. — `/agents`
- **Subagent model choice (task model field)**: With the optional model field of the task tool, the model runs a subagent on a different model: a cheap model for mechanical work, an expensive one for hard design, a vision model for visual work.
- **Hooks**: Runs a program on the session_start, user_prompt_submit, pre_tool_use, post_tool_use and stop events; no shell interpretation. — `/hooks`
- **MCP servers (stdio and remote HTTP)**: Tools of local (stdio) or remote (Streamable HTTP) servers defined with [mcp_servers.&lt;name&gt;] are exposed as mcp__&lt;server&gt;__&lt;tool&gt;. — `/mcp`
- **Remote MCP servers (Streamable HTTP, OAuth)**: With transport = "http", evren connects to an MCP server at an https URL; it authenticates with a static header (e.g. Authorization = "Bearer ${TOKEN}") or with an OAuth 2.1 sign-in via evren mcp login.
- **evren mcp (add, list, get, remove, login, logout)**: Adds, lists, shows and removes MCP servers without editing the config file by hand, and performs the OAuth sign-in for remote servers. — `evren mcp` `-t` `--transport` `-s` `--scope`

</details>

<details>
<summary><b>Headless mode and JSON output</b> · 4</summary>

_evren -p, stdin piping and evren ask for scripts and CI; output as text, JSON or line-delimited JSON._

- **Headless runs (-p and stdin)**: evren -p "prompt" runs, prints and exits. Headless mode turns on automatically when stdin is not a terminal. — `-p` `--print` `--max-turns` `-v` `--verbose`
- **JSON and stream-json output**: --output-format json writes a single result object; stream-json writes one JSON line per event and a result object at the end. — `--output-format`
- **evren ask**: Asks a single question; headless, text-only output, and the session is not saved. — `evren ask` `-m` `--mode`
- **Exit codes**: 0 completed; 1 error, budget/turn-limit/watchdog stop, missing API key or empty prompt; 2 invalid argument; 130 cancelled with Ctrl+C.

</details>

<details>
<summary><b>Credit tracking, budgets and quota</b> · 3</summary>

_Tokens and estimated credits are tracked live; per-task and per-session budgets can be set; account quota can be queried for free._

- **Credit and token tracking (/cost)**: Estimated credits in the status bar; /cost shows request count, input/output/reasoning tokens, cache hit rate, per-model breakdown and account quota. — `/cost`
- **Budget limits**: [budget] sets limits on tokens per task, credits per task and credits per session.
- **Account quota (evren quota)**: evren quota prints the account quota and remaining credits as JSON (free request). — `/cost` `evren quota`

</details>

<details>
<summary><b>Smart routing (laya)</b> · 2</summary>

_At the start of each task, the decision model laya classifies the request (question, small edit, multi-file, architecture, visual) and picks a model if needed. Off by default._

- **Routing at task start**: Enabled with [routing] mode = "auto" or /routing on; at the start of every user request, the decision and confidence are shown on screen as '↳ laya: type · confidence → model'. — `/routing`
- **evren karar**: Shows the routing decision for a request (type, model, tool requirements, confidence, rationale, cost), independent of settings. — `evren karar` `--gorsel` `--json`

</details>

<details>
<summary><b>Voice: dictation and spoken replies</b> · 6</summary>

_Hands-free voice chat, speech-to-text from the microphone (qwen3-asr, ~0.011 CR/min) and spoken replies (voxcpm2, ~0.0023 CR/min)._

- **Hands-free voice chat mode (--sesli, /sesli)**: Listens while idle, sends your text automatically when you stop speaking (on detected silence), and reads the reply aloud in a form suited to spoken language. Designed for users with visual impairments. — `/sesli` `/oku` `--sesli` `--voice` <kbd>Ctrl</kbd>+<kbd>R</kbd> <kbd>Esc</kbd>
- **Voice dictation with Ctrl+R**: In the full-screen UI, Ctrl+R starts recording; Ctrl+R again or Enter stops it, and Esc cancels. The transcribed text is inserted into the input box, where you can edit it and send it with Enter. — <kbd>Ctrl</kbd>+<kbd>R</kbd> <kbd>Enter</kbd> <kbd>Esc</kbd>
- **evren dinle**: Transcribes speech from the microphone or an audio file and writes the text to stdout. — `evren dinle` `--sure` `--dosya` `--dil` `--ipucu`
- **Spoken replies with /oku**: With /oku on, the reply is read aloud when a task finishes; code blocks, tables, URLs and markdown syntax are not read. — `/oku` <kbd>Esc</kbd>
- **evren seslendir**: Converts text to speech; without -o it plays the audio, with -o it writes a .wav or .mp3 file. — `evren seslendir` `-o` `--cikti` `--hiz` `--ses`
- **Voice-mode test and recording hooks (EVREN_VOICE_INPUT, EVREN_TTS_SAVE_DIR)**: For testing and recording only: in voice chat, plays WAV files instead of using the microphone, and saves every spoken audio clip to a directory. Turned on only through environment variables; end users do not need it. — `--sesli`

</details>

<details>
<summary><b>Updates and signature verification</b> · 2</summary>

_evren update checks for new versions against a signed manifest and updates portable installs atomically. No update channel is configured in this build._

- **evren update**: --check only checks; with no arguments it checks and installs after confirmation. — `evren update` `--check`
- **Signature and integrity verification**: The manifest is verified by its minisign signature, and the binary by size and SHA256; the new binary is test-run with --version and then swapped in atomically. — `evren update`

</details>

<details>
<summary><b>Environment check (doctor)</b> · 1</summary>

_evren doctor runs offline checks; --online also queries the free API endpoints._

- **evren doctor**: Version/platform, home directory, configuration, model, key, sandbox, git, project and trust status, ignored project settings, invalid definitions, EVREN.md count and MCP server count. — `/doctor` `evren doctor` `--online`

</details>

<details>
<summary><b>Developer trace (--dev and evren trace)</b> · 3</summary>

_For debugging, records every request to and from the API on the local disk and inspects it offline. Off by default; only the user can turn it on._

- **Developer trace recording (--dev, EVREN_DEV, [dev])**: evren --dev (or EVREN_DEV=1, or [dev] trace = true in the user config) writes every HTTP attempt to and from the API to ~/.evren/traces/&lt;date&gt;/&lt;time&gt;-&lt;pid&gt;.jsonl. — `/dev` `--dev`
- **evren trace (list, show, diff, check, export, oturumlar, serve)**: Inspects recorded traces offline: no key needed, no credits spent, only ~/.evren/traces is read. — `evren trace` `-n` `--sayi` `--oturum` `--session`
- **Local dev UI (--dev-open, evren trace serve)**: A small, read-only web UI that shows the developer trace in the browser. It listens on 127.0.0.1 only and requires an access token. It opens live with --dev, and for recorded traces with evren trace serve. — `/dev` `evren trace` `--dev` `--dev-open` `--port`

</details>

<details>
<summary><b>Privacy and security</b> · 4</summary>

_Your key is never written to disk, secret values are masked, and there is no telemetry; model and tool output is treated as untrusted input._

- **Secret masking**: In tool and !command output, the API key and known secret patterns (GitHub, AWS, Slack and GitLab tokens, sk- keys, private key blocks) are replaced with [GİZLİ] ("secret").
- **Key and environment security**: The key is never written in plain text or logged, and is never passed to bash, hook or MCP processes. Environment variables with secret-looking names are stripped from child processes.
- **Workspace path policy**: Escaping the workspace root, symlink escapes, control characters and sensitive files (.env, *.pem, *.key, id_rsa*, .npmrc, .netrc…) are rejected.
- **Data flow and telemetry**: There is no telemetry. Prompts, files read, command output and EVREN.md content are sent to the EVREN API. Beyond that, the program connects only to: the update URL if configured, MCP servers you defined, web addresses you allowed when the model wants to read them with web_fetch, and the search provider if [web] search is set.

</details>

## Installation

A single binary, installed with a package or a portable archive. Download from [GitHub Releases](https://github.com/evrencli/evrencli/releases/latest).

**One-line install:**

```sh
# macOS, Linux
curl -fsSL https://evrencli.github.io/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://evrencli.github.io/install.ps1 | iex
```

**Or download a file yourself:**

| System | Package | Portable archive |
|---|---|---|
| macOS, Apple Silicon (M1 and later, macOS 11+) | [`evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg) | [`evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz) |
| macOS, Intel (macOS 11+) | [`evren-0.2.0-alpha.9.3-x86_64-apple-darwin.pkg`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-apple-darwin.pkg) | [`evren-0.2.0-alpha.9.3-x86_64-apple-darwin.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-apple-darwin.tar.gz) |
| Linux x86_64 (glibc 2.30+: Debian 11+, Ubuntu 20.04+ …) | [`evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz) |
| Linux arm64 (same distributions) | [`evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.deb`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.deb) | [`evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-unknown-linux-gnu.tar.gz) |
| Windows x64 (Windows 10/11) | [`evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi) | [`evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip) |
| Windows ARM64 (experimental) | [`evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.msi`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.msi) | [`evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.zip`](https://github.com/evrencli/evrencli/releases/latest/download/evren-0.2.0-alpha.9.3-aarch64-pc-windows-msvc.zip) |

### 1. Verify the download

Every release ships `SHA256SUMS.txt` with the SHA256 digests of all files. Check your download before installing:

```sh
# macOS
grep 'aarch64-apple-darwin.pkg$' SHA256SUMS.txt | shasum -a 256 -c

# Linux
grep 'x86_64-unknown-linux-gnu.deb$' SHA256SUMS.txt | sha256sum -c
```

```powershell
# Windows
(Get-FileHash evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi).Hash -eq (Select-String 'x86_64-pc-windows-msvc.msi$' SHA256SUMS.txt).Line.Split()[0]
```

You should see `OK` (`True` on Windows). On Linux, to check every file you downloaded at once: `sha256sum -c --ignore-missing SHA256SUMS.txt`.

### 2a. macOS

**Package (recommended):** double-click the `.pkg`, or install from the terminal:

```sh
sudo installer -pkg evren-0.2.0-alpha.9.3-aarch64-apple-darwin.pkg -target /   # use the x86_64 file on an Intel Mac
```

`evren` is installed as `/usr/local/bin/evren`.

> [!WARNING]
> Packages are not yet signed or notarized by Apple. If macOS says a `.pkg` you downloaded with a browser “cannot be
> verified”, right-click it in Finder and choose **Open**; on macOS 15 and later use **Open Anyway** under **System Settings ›
> Privacy & Security**. Only do this after the SHA256 check passes. The `installer` command above does not show this prompt.

**Archive (no admin rights needed):**

```sh
tar xzf evren-0.2.0-alpha.9.3-aarch64-apple-darwin.tar.gz
cd evren-0.2.0-alpha.9.3-aarch64-apple-darwin
sh install.sh            # ~/.local/bin/evren; adds a PATH line to your shell profile once
```

### 2b. Linux

**Debian / Ubuntu package:**

```sh
sudo apt install ./evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.deb   # use the aarch64 file for arm64
```

`apt` installs the audio dependency `libasound2` (`libasound2t64` on Ubuntu 24.04 and later) for you.

**Archive (other distributions, no admin rights needed):**

```sh
tar xzf evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu.tar.gz
cd evren-0.2.0-alpha.9.3-x86_64-unknown-linux-gnu
sh install.sh            # ~/.local/bin/evren
```

With the archive, the ALSA library must be installed (`libasound2`; `alsa-lib` on Fedora). Installing `bubblewrap` is
recommended for the command sandbox.

### 2c. Windows

**One line (recommended, no admin rights needed):** run in PowerShell. It downloads the package, verifies SHA256 and updates PATH:

```powershell
irm https://evrencli.github.io/install.ps1 | iex
```

**Package:** double-click the `.msi`, or install from the terminal (needs admin rights):

```powershell
msiexec /i evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.msi
```

**Archive (no admin rights needed):**

```powershell
Expand-Archive evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc.zip .
cd evren-0.2.0-alpha.9.3-x86_64-pc-windows-msvc
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

> [!WARNING]
> Windows packages are not signed yet, so Windows may show an “unknown publisher” warning. Continue only if the SHA256 check
> passes. The ARM64 packages have not been tried on a real ARM device.

To remove a one-line or archive install:

```powershell
& ([scriptblock]::Create((irm https://evrencli.github.io/install.ps1))) -Uninstall
```

### 3. Check the installation

**Open a new terminal** (PATH changes only show up in a new terminal):

```sh
evren --version          # evren 0.2.0-alpha.9.3
evren doctor             # environment check; stays offline
```

`install.sh` options: `--prefix DIR`, `--no-modify-path`, `--dry-run`, `--upgrade`, `--uninstall`.
Uninstall: macOS package `sudo sh /usr/local/share/evren/uninstall.sh`, Linux package `sudo apt remove evren`,
archive `sh install.sh --uninstall`; on Windows, Settings › Apps for the .msi or `install.ps1 -Uninstall` for the archive. The `~/.evren` folder is not removed; running `evren logout` first is recommended.

## Quick start

Get your personal EVREN API key from the EVREN panel (<https://evren.ssyz.org.tr/api-keys>).

```sh
evren login                         # enter the key; validated with a free call and stored in the OS keychain
cd ~/my-project
evren                               # interactive session
evren --sesli                       # hands-free voice session
evren -p "summarize the tests"      # headless: run, print, exit
evren -c                            # continue the last session in this project
```

If there is no key on first launch, evren opens a setup wizard: key, default model and permission mode. After that, it is
one sentence.

Common in-session commands:

| Command / key | What it does |
|---|---|
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | Cycle the permission mode: `default` → `accept-edits` → `plan` |
| `/model` | Pick a model (default `deepseek-v4.1-flash`; `evren models` lists all with prices) |
| `/mode` | Permission mode: `default`, `accept-edits`, `plan`, `bypass` |
| `/undo` | Undo the file changes of the last turn |
| `/ps` | Subagents and background processes |
| `/sesli on`, `/oku on` | Turn on voice chat, or only reading answers aloud |
| `/cost`, `/status` | Spending and session status |
| <kbd>Esc</kbd> | Cancel the running job |
| `/help` | All commands |

| Permission mode | File writes | Commands |
|---|---|---|
| `default` | asks | asks |
| `accept-edits` | automatic inside the project | asks |
| `plan` | read-only, no changes | not run |
| `bypass` | automatic | automatic; **dangerous commands are still asked** |

## Voice mode

Voice mode is designed for working without looking at the keyboard or screen: for developers who use screen readers, for
hands-free work, and for resting your eyes.

```sh
evren --sesli            # or inside a session: /sesli on
```

1. A short tone plays when evren starts listening. Speak; after about 1.2 seconds of silence your request is sent.
2. It says “Çalışıyorum” (working on it) when work starts and reads the answer when it is done. Code blocks and tables are
   skipped, and file paths are spoken clearly.
3. When approval is needed, it reads the question. Say **“evet”** (yes), **“hayır”** (no) or **“hep izin ver”** (always
   allow). For dangerous actions the warning is read before the question. A permanent permission needs an explicit phrase;
   saying just “hep” (always) or a question-shaped sentence does not count.
4. <kbd>Ctrl</kbd>+<kbd>R</kbd> pauses or resumes listening; <kbd>Esc</kbd> stops the voice. The keyboard always works.
5. In voice mode the interface switches to a calm mode: no spinners or animation, and status changes are written as full
   sentences.

To change the voice, set it in `~/.evren/config.toml` (options: `default`, `deniz`, `ece`, `emre`, `kaan`; the evren voice in
the demo video is `kaan`):

```toml
[voice]
voice = "kaan"
```

Manual use works too: in the full interface, speak with <kbd>Ctrl</kbd>+<kbd>R</kbd> to put text into the input box, check it,
and send it with <kbd>Enter</kbd>. `evren dinle` (speech to text) and `evren seslendir` (text to speech) are separate commands.
Speech recognition is tuned for Turkish in this release.

> [!NOTE]
> Every utterance spends speech-recognition credits and every spoken answer spends speech-synthesis credits (about 0.011 and
> 0.0023 CR/min). On macOS, give your terminal app microphone access under **System Settings › Privacy & Security ›
> Microphone**.

## Security and privacy

- **Your key is stored in the OS keychain** (macOS Keychain, Linux Secret Service); never written to disk in plain text,
  never logged and never passed to commands.
- **No change without approval**: in `default` mode every file write and command is confirmed with an approval card; the
  diff is shown before you approve.
- **Dangerous commands are asked in every mode**: recursive deletes, `sudo`, `git push`, `git reset --hard`, remote
  `curl`/`wget`/`ssh`, `… | sh`, inline code such as `python -c`, commands touching secret files such as `~/.ssh`, and more.
- **Command sandbox**: seatbelt on macOS, bubblewrap on Linux. Writes are limited to the project and temp folders; `~/.ssh`,
  `~/.aws` and `~/.gnupg` cannot be read; network is off by default.
- **Secret masking**: API keys and known token patterns in tool output are masked as `[GİZLİ]` before they reach the model.
- **No telemetry.** Your prompts, files that are read and command output go only to the EVREN API. Beyond that, evren only
  connects to MCP servers you define and web addresses you allow.
- **Undo**: `/undo` reverts file changes. Changes made with `bash` cannot be undone, which is why commands need approval by
  default.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Frequently asked questions

#### Install

<details>
<summary><b>Which systems does it run on?</b></summary>

macOS 11+ (Apple Silicon and Intel), Linux (x86_64 and arm64; glibc 2.30+) and Windows 10/11 (x64; ARM64 is experimental). Each platform's package and install steps are under
[Installation](#installation).
</details>

<details>
<summary><b>Do I need Node, Python or any other program?</b></summary>

No. evren is a single binary. Install it with the one-line command, a package, or the installer in the portable archive.
</details>

<details>
<summary><b>Where do I download it?</b></summary>

From this repository's [Releases](https://github.com/evrencli/evrencli/releases/latest) page. Check the file's SHA256 digest
against `SHA256SUMS.txt` before installing.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

For the archive install, `sh install.sh --uninstall`; for the Linux package, `sudo apt remove evren`; for the macOS package,
`sudo sh /usr/local/share/evren/uninstall.sh`. Uninstallers leave `~/.evren` and the key in your keychain alone; run
`evren logout` first if you want.
</details>

#### Key & privacy

<details>
<summary><b>Where is my API key stored?</b></summary>

In your OS keychain: macOS Keychain, Linux Secret Service. It is never written in plain text to the config file or disk, and
never logged. Without a keychain it is kept in memory for the open session only. If `EVREN_LLM_API_KEY` is set, it always
takes precedence.
</details>

<details>
<summary><b>Do secrets in command output reach the model?</b></summary>

API keys and known secret patterns (GitHub, AWS, Slack, GitLab tokens, `sk-` keys, private key blocks) in tool and
`!command` output are replaced with `[GİZLİ]` before they reach the model, the session log or the screen. This is
best-effort protection; it will not catch every secret.
</details>

<details>
<summary><b>Is there telemetry? What data goes where?</b></summary>

There is no telemetry. Your prompts, files that are read, command output and `EVREN.md` content are sent to the EVREN API.
Session files under `~/.evren/sessions` are plain text; do not use it on projects whose code you cannot share.
</details>

<details>
<summary><b>Does my key leak into child processes?</b></summary>

No. The key is not passed to bash, hook or MCP processes. Environment variables whose names contain KEY, TOKEN, SECRET,
PASSWORD and similar are also removed from child processes.
</details>

#### Permissions

<details>
<summary><b>Will evren change files without asking?</b></summary>

In the default `default` mode every file write and command is confirmed through an approval card that shows the change as a
diff. `accept-edits` applies in-project edits automatically and asks for commands. `plan` only reads. `bypass` runs without
approval, but dangerous commands are still confirmed.
</details>

<details>
<summary><b>Which commands are always confirmed?</b></summary>

Recursive deletes, `sudo`, nested shells, `eval`/`source`, remote `curl`/`wget`/`ssh`, `git push` / `reset --hard` / `clean`,
package publishing, disk operations, `crontab` and similar always ask, in every mode. In headless mode they cannot be asked,
so they are denied.
</details>

<details>
<summary><b>Why does it still ask in bypass mode?</b></summary>

Hard-to-reverse commands such as `git push`, recursive deletes, `sudo` or connecting to a remote server are deliberately asked
in every mode. Bypass only runs ordinary file edits and safe commands without approval.
</details>

<details>
<summary><b>What does the sandbox do?</b></summary>

The bash tool and `!command` run inside seatbelt on macOS and bubblewrap on Linux. Writes are limited to the project root and
temp folders; folders like `~/.ssh` and `~/.aws` cannot be read; network is off by default.
</details>

<details>
<summary><b>How do I undo a change?</b></summary>

`/undo` restores the file changes of the last turn and `/diff` shows the difference. It also works after resuming a session.
Effects of bash commands are not undone.
</details>

#### Voice mode

<details>
<summary><b>Can I work without a keyboard?</b></summary>

`evren --sesli`, or `/sesli on` inside a session, turns on voice chat: evren listens, sends your request when you stop
talking and reads the answer aloud. Approval questions are spoken too, and replies like “evet” (yes), “hayır” (no) or
“hep izin ver” (always allow) are understood. It was designed for people with visual impairments.
</details>

<details>
<summary><b>Can I use it with a screen reader?</b></summary>

Yes, that is what voice mode is for: requests, approvals and answers run by voice, the interface runs in a calm,
animation-free mode, and the `/ps` task board writes plain text with words instead of symbols. If you run into problems,
please open an Issue; accessibility feedback is a priority.
</details>

<details>
<summary><b>What does voice mode need?</b></summary>

A microphone and an EVREN API key. Every utterance and every spoken answer uses credits. On macOS your terminal app needs
microphone access; on Linux, dictation uses ALSA.
</details>

<details>
<summary><b>Does audio ever play on its own?</b></summary>

No. Spoken answers only play with `/oku on` or while voice chat is on; <kbd>Esc</kbd> stops playback. When you dictate with
<kbd>Ctrl</kbd>+<kbd>R</kbd> in the full interface, the text is not sent automatically, so you can edit it first.
</details>

#### Subagents

<details>
<summary><b>What is a subagent?</b></summary>

The agent hands a piece of work to a subagent with its own context through the task tool. There are two built-in kinds:
`general` (all tools) and `explore` (read-only). Tasks in the same reply run in parallel.
</details>

<details>
<summary><b>Can subagents bypass permissions?</b></summary>

No. A subagent runs with the parent session's permission mode and rules; actions that need approval come to the main screen
with an `[agent#N]` prefix and are asked one by one. Its usage is added to the main counter.
</details>

<details>
<summary><b>Can I define my own subagent?</b></summary>

Yes: in `~/.evren/agents/<name>.md` or `.evren/agents/<name>.md`, with `name` and `description` required and `tools` and
`model` optional. `/agents` lists the defined subagents.
</details>

#### Cost & network

<details>
<summary><b>Does evren cost money?</b></summary>

evren itself is a free download. Model calls spend credits from your own EVREN API account. Estimated spending shows in the
status line; `/cost` shows the session and `evren quota` shows your account.
</details>

<details>
<summary><b>How do I see what I am spending?</b></summary>

Usage is transparent: after every answer the status line shows tokens, cache ratio and estimated credits. `/cost` gives
request count, input/output/reasoning tokens, per-model breakdown and account quota; `evren quota` prints the quota as JSON.
The exact amount is what the server charges.
</details>

<details>
<summary><b>Can I cap my spending?</b></summary>

Yes. The `[budget]` section in `config.toml` sets per-task token, per-task credit and per-session credit limits; the task
stops when a limit is reached. There are no limits by default.
</details>

<details>
<summary><b>What works offline?</b></summary>

Anything that needs a model call connects to the EVREN API. `evren doctor`, `evren models`, `evren init` and
`evren sessions` stay off the network. Key validation and the live model list use free endpoints and spend no credits.
</details>

<details>
<summary><b>What else does evren connect to?</b></summary>

The EVREN API and, if configured, the update address. Network is off by default inside the command sandbox. Reading a web
page (`web_fetch`) asks for permission per domain; web search is off by default. MCP servers are only the ones you define.
</details>

#### About

<details>
<summary><b>Is evren an official EVREN product?</b></summary>

No. EVREN CLI is an independent community project. It is not an official client published by SSYZ or EVREN.
</details>

<details>
<summary><b>Which models does it use?</b></summary>

The built-in catalogue includes `deepseek-v4.1-flash` (default), `qwen3.8-flash-next`, `gemma-4-31b` and `glm-5.3`.
`evren models` lists them; pick one with the `-m` flag or `/model`.
</details>

<details>
<summary><b>Why is there no source code in this repository?</b></summary>

This repository distributes compiled releases, documentation and demo material. Please use Issues for bug reports and
suggestions.
</details>

## Releases

All releases, release notes and SHA256 digests are on the [Releases](https://github.com/evrencli/evrencli/releases) page.
Latest: `0.2.0-alpha.9.3` — first Windows packages (.msi, .zip), an Intel Mac package, and a one-line installer for Windows.

## Known limitations

- **Alpha release.** Commands, settings and behaviour may change in later releases.
- **Windows.** There is no command sandbox; commands are controlled by the permission system only. The x64 package was tested
  on Windows Server 2022, not with a real microphone and speaker. The ARM64 package was built but not run on a real ARM device.
- **Intel Mac.** Tested with Rosetta on Apple Silicon, not on a real Intel Mac.
- **Unsigned packages.** macOS packages are not signed or notarized by Apple; Linux and Windows packages are unsigned. Verify SHA256.
- **Live verification.** The web tools, remote MCP and smart routing are tested against a mock API only. The Linux
  sandbox and screenshots have not been tried on real hardware.
- **Images** are not passed directly to the main model and there is no clipboard paste (Ctrl+V); images are turned into
  text with the `look` tool.
- **Interface language** is Turkish only in this release.
- **No auto-update** yet; download new releases from the Releases page (the one-line installer upgrades an existing install on Windows; macOS/Linux archive: `sh install.sh --upgrade`).
- **Not in the code yet:** passing images directly to the main model, an untrusted-content filter (prompt-injection
  scanning), a git worktree adapter.

<div align="center">

### Open your terminal. Type evren.

On first launch a wizard asks for your key, model and permission mode. After that, it is one sentence.

[**Installation steps**](#installation) · [**Explore features**](#feature-catalogue)

</div>

## License

Compiled releases are distributed as **freeware, all rights reserved**: free to download and use for personal and commercial purposes; no modification, reverse engineering or redistribution. Details: [LICENSE.txt](LICENSE.txt). Third-party licenses ship in each release archive as `THIRD_PARTY_LICENSES.md`.

---

<div align="center">
<sub>EVREN CLI is an independent community project. It is not an official client published by SSYZ or EVREN.<br>
“EVREN” and related marks belong to their respective owners.</sub>
</div>
