<div align="center">

# evren

**An AI coding agent for your terminal, built to be used by voice too.**<br>
Reads your project, edits with your approval, runs commands. A single binary; no Node, Python or other CLI required.

[![Latest release](https://img.shields.io/github/v/release/evrencli/evrencli?include_prereleases&label=release&color=0ea5e9)](https://github.com/evrencli/evrencli/releases/latest)
[![Platforms](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon%20%7C%20Linux%20x86__64%20%7C%20Linux%20arm64-4b5563)](#installation)
[![Status](https://img.shields.io/badge/status-alpha-f59e0b)](#known-limitations)
[![License](https://img.shields.io/badge/license-freeware-9ca3af)](LICENSE.txt)

[Installation](#installation) · [Quick start](#quick-start) · [Voice mode](#voice-mode) · [Security](#security-and-privacy) · [Releases](https://github.com/evrencli/evrencli/releases) · [Türkçe](README.md)

</div>

> [!NOTE]
> **EVREN CLI is an independent community project. It is not an official client published by SSYZ or EVREN.**
> It works with your own EVREN API key; model calls spend credits from your account.

> [!IMPORTANT]
> This is an **alpha** release (`0.2.0-alpha.9.2`). The core chat and tool loop has been tried against the real EVREN API on a
> limited basis; some newer features are verified by automated tests only. See [Feature status](#feature-status).
> **The user interface is in Turkish in this release**; English UI is planned.

<div align="center">

https://github.com/user-attachments/assets/ecedc479-c300-4902-b30e-86a211fb69d9

▶ Play it above (3 min, Turkish audio, burned-in Turkish subtitles) · [Download 1080p](media/evren-tanitim.mp4) · [Subtitle file (SRT)](media/evren-tanitim.srt)<br>
<sub>The people and voices in the video are AI-generated; the terminal screen recordings are real (macOS).</sub>

</div>

## What it does

You type or say what you need; evren reads files, makes a plan, shows changes as diffs and applies them with your approval.
The clips below come from the demo video (they are silent; what is said is written underneath, translated).

<table>
  <tr>
    <td width="50%"><img src="assets/sesli-gorev.gif" width="100%" alt="evren in voice mode. The developer gives the task by voice; evren says 'Working on it' and two subagents start: one scans the form, one writes tests."></td>
    <td width="50%"><img src="assets/sesli-onay.gif" width="100%" alt="An approval card asks to write a test file. The developer says 'Yes'; evren answers 'Approved' and the subagent continues."></td>
  </tr>
  <tr>
    <td><sub><b>Voice task:</b> “Work with two subagents: one scans the form, the other writes tests.” → “Working on it.” → both subagents start.</sub></td>
    <td><sub><b>Voice approval:</b> “Say yes, no, or always allow.” → “Yes.” → “Approved.”</sub></td>
  </tr>
</table>

- **Voice mode** (`evren --sesli`): speak, pause, and the request is sent; answers and approval prompts are read aloud.
  Designed with **blind and low-vision developers** using screen readers in mind.
- **Parallel subagents**: split work across subagents, each with its own status card; `/ps` lists them as plain text.
  A subagent can use a cheaper or stronger model; a much more expensive model asks first.
- **Safe permissions**: dangerous commands (`git push`, recursive delete, `sudo`, remote `curl`/`ssh`, `… | sh` …) are
  confirmed in **every** mode, including `bypass`. `/undo` reverts file changes turn by turn.
- **Look at the screen or images** (`look`), **read the web** (`web_fetch`, https only, per-domain approval), **MCP**
  (stdio and remote HTTP/OAuth), **developer trace** (`--dev`, local-only web viewer), headless mode (`evren -p`, JSON output).

<p align="center">
  <img src="assets/kirmizi-yesil.gif" width="420" alt="A red test run (3 buttons without accessible names), the index.html fix as a diff, then a green run: 5 tests passed.">
  <img src="assets/guvenlik.gif" width="420" alt="Even in bypass mode, git push opens an approval card with a 'remote push' warning. The developer says 'No' and evren rejects the command.">
</p>
<p align="center">
  <img src="assets/voiceover-oncesi-sonrasi.gif" width="420" alt="Before: VoiceOver only says 'Button'. After the fix: 'Show password, toggle button' and 'Sign up, button'.">
  <img src="assets/terminal.png" width="420" alt="The evren terminal UI with a four-step plan and two subagents running in parallel.">
</p>

## Feature status

| Feature | Status |
|---|---|
| Interactive UI, file tools, `bash`, local `git`, sessions, `/undo`, permission modes and rules, dangerous-command prompts, headless mode | **Stable**: in code, covered by automated tests |
| Subagents and per-subagent model, MCP (stdio), `--dev` trace, macOS sandbox | **Beta** |
| Voice mode | **Beta**: the demo was recorded in a real session; broader live validation is ongoing |
| `look`, web tools, remote MCP, smart routing | **Not live-verified**: tested against a mock API only |
| Linux sandbox (bubblewrap), screenshots on Linux | **Not verified on real hardware** |
| English UI | **Planned** |

## Installation

Download from [GitHub Releases](https://github.com/evrencli/evrencli/releases/latest):

| System | Package | Portable archive |
|---|---|---|
| macOS, Apple Silicon (macOS 11+) | `evren-0.2.0-alpha.9.2-aarch64-apple-darwin.pkg` | `evren-0.2.0-alpha.9.2-aarch64-apple-darwin.tar.gz` |
| Linux x86_64 (glibc 2.30+) | `evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.deb` | `evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.tar.gz` |
| Linux arm64 (glibc 2.30+) | `evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.deb` | `evren-0.2.0-alpha.9.2-aarch64-unknown-linux-gnu.tar.gz` |
| Intel Mac, Windows | Not available in this release | — |

Verify the download against `SHA256SUMS.txt` before installing:

```sh
grep 'aarch64-apple-darwin.pkg$' SHA256SUMS.txt | shasum -a 256 -c          # macOS
grep 'x86_64-unknown-linux-gnu.deb$' SHA256SUMS.txt | sha256sum -c           # Linux
```

```sh
# macOS package (installs /usr/local/bin/evren)
sudo installer -pkg evren-0.2.0-alpha.9.2-aarch64-apple-darwin.pkg -target /

# Debian / Ubuntu (pulls in libasound2 / libasound2t64 automatically)
sudo apt install ./evren-0.2.0-alpha.9.2-x86_64-unknown-linux-gnu.deb

# Portable archive, no admin rights (installs ~/.local/bin/evren)
tar xzf evren-0.2.0-alpha.9.2-<target>.tar.gz && cd evren-0.2.0-alpha.9.2-<target> && sh install.sh
```

> [!WARNING]
> Packages are not yet signed or notarized by Apple. If macOS blocks a `.pkg` you double-clicked, right-click it in Finder
> and choose **Open**, or on macOS 15+ use **System Settings › Privacy & Security › Open Anyway** — only after the SHA256 check
> passes. The `installer` command above does not show this prompt. With the Linux archive, make sure ALSA (`libasound2`) is
> installed; `bubblewrap` is recommended for the command sandbox.

Open a **new terminal**, then run `evren --version` and `evren doctor`.

## Quick start

Get your personal EVREN API key from the EVREN panel (<https://evren.ssyz.org.tr/api-keys>).

```sh
evren login                         # stores the key in the OS keychain after a free validation call
evren                               # interactive session in the current project
evren --sesli                       # hands-free voice session
evren -p "summarize the tests"      # headless: run, print, exit
```

In a session: <kbd>Shift</kbd>+<kbd>Tab</kbd> cycles permission modes (`default` → `accept-edits` → `plan`),
`/model` picks a model, `/mode` sets the permission mode, `/undo` reverts, `/ps` shows subagents, `/help` lists everything.

## Voice mode

`evren --sesli` (or `/sesli on`): a short tone marks listening; after ~1.2 s of silence your request is sent. evren says
when it starts, reads the answer (skipping code blocks and tables), and reads approval prompts aloud — answer “evet” (yes),
“hayır” (no) or “hep izin ver” (always allow). Warnings for dangerous actions are read before the question; a permanent
permission requires an explicit phrase. <kbd>Ctrl</kbd>+<kbd>R</kbd> pauses listening, <kbd>Esc</kbd> stops playback,
and the keyboard always works. Voice mode switches the UI to a calm, animation-free mode. Voices: `default`, `deniz`, `ece`,
`emre`, `kaan` (`[voice] voice = "kaan"` in `~/.evren/config.toml`). Speech recognition and synthesis spend credits;
on macOS grant the terminal microphone access. Voice recognition is tuned for Turkish in this release.

## Security and privacy

- API key stored in the OS credential store (macOS Keychain, Linux Secret Service); never written in plain text or logged.
- In `default` mode every file write and command is confirmed with a diff/approval card; dangerous commands are confirmed in every mode.
- Command sandbox: seatbelt on macOS, bubblewrap on Linux; writes limited to the project and temp dirs; network off by default.
- Secrets in tool output are masked as `[GİZLİ]` before reaching the model. **No telemetry.** Your prompts, files read and
  command output go only to the EVREN API.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Known limitations

Alpha software; behaviour may change. macOS Apple Silicon and Linux only. Packages are unsigned — verify SHA256.
`look`, web tools and remote MCP are tested against a mock API only. No direct image input to the main model and no clipboard
paste. Turkish UI only. No auto-update yet — download new releases from the Releases page.

## License

Compiled releases are distributed as **freeware, all rights reserved**: free to download and use for personal and commercial purposes; no modification, reverse engineering or redistribution. Details: [LICENSE.txt](LICENSE.txt). Third-party licenses ship in each release archive as `THIRD_PARTY_LICENSES.md`.

---

<div align="center">
<sub>EVREN CLI is an independent community project. It is not an official client published by SSYZ or EVREN.<br>
“EVREN” and related marks belong to their respective owners.</sub>
</div>
