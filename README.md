# AI Usage Widget

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WinUI 3](https://img.shields.io/badge/WinUI%203-0078D4?style=flat-square)
![Windows 10/11](https://img.shields.io/badge/Windows-10%2F11-0078D4?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-v1.0.10-0078D4?style=flat-square)

English · [한국어](README.ko.md)

Shows the **5-hour and weekly limit usage** of Claude Code / Codex CLI as a Windows tray icon and a small always-on-top window (PiP). (Windows 10/11 only, unofficial tool)

> **A C#/WinUI 3 app distributed on the [Microsoft Store](https://apps.microsoft.com/detail/9NN9GN3KMSWN) (v1.0.10, `UsageWidget/`).** The earlier Python version remains under the [`python-legacy`](https://github.com/do-gongil/ai-usage-widget/tree/python-legacy) tag (no longer maintained).

## Demo

| PiP window | Mini mode |
|---|---|
| ![PiP window](docs/widget.png) | ![Mini mode](docs/widget-mini.png) |

## Data flow

Based on the fetch loop in `UsageWidget/App.xaml.cs`. If a value passed by Claude Code through statusLine is less than 5 minutes old, the API is not called.

```mermaid
flowchart LR
    CC["Claude Code<br/>statusLine"] -->|"rate_limits JSON"| LIVE["~/.claude/claude-live.json<br/>(ClaudeLink)"]
    LIVE -->|"FileSystemWatcher<br/>1 s debounce"| WAKE["wake fetch loop<br/>LoopAsync"]
    CODEX["~/.codex/sessions<br/>latest *.jsonl"] -->|"FileSystemWatcher"| WAKE
    TIMER["Interval 5 min (300~86400 s)<br/>or reset time"] --> WAKE
    WAKE --> REF["RefreshAsync"]
    REF --> CL{"ClaudeAsync"}
    CL -->|"live value within 5 min"| USAGE
    CL -->|"ShouldFetch passes"| API["FetchClaudeAsync<br/>.credentials.json OAuth token<br/>api.anthropic.com/api/oauth/usage"]
    API -->|"429"| BO["RetryDelay<br/>Retry-After, or doubling from 120 s up to 600 s"]
    BO -.->|"backoffUntil"| CL
    API -->|"success"| USAGE["Usage<br/>5-hour · weekly %"]
    REF -->|"Codex enabled"| RC["ReadCodex<br/>jsonl rate_limits"] --> USAGE
    USAGE -->|"on success"| LAST[("last.json<br/>SaveLast")]
    LAST -.->|"LoadLast at startup<br/>previous value if fetch fails"| DRAW
    USAGE --> DRAW["Draw"]
    DRAW --> TRAY["tray icon<br/>RenderIcon + tooltip"]
    DRAW --> PIP["PiP window<br/>MainWindow.Update"]
```

## Folder structure

```
ai-usage-widget/
├── UsageWidget/                  C#/WinUI 3 app (Store version, MSIX)
│   ├── App.xaml(.cs)             entry point: tray menu · fetch loop · file watching · icon rendering · single instance
│   ├── MainWindow.xaml(.cs)      PiP window: usage bars · mini mode · Ctrl+Alt+U hotkey
│   ├── UsageService.cs           token reading · usage API fetch · 429 backoff · Codex jsonl parsing
│   ├── ClaudeLink.cs             Claude Code statusLine integration · reading claude-live.json
│   ├── Settings.cs               reading/writing config.json · last.json
│   ├── TransparentBackdrop.cs    transparent window background
│   ├── WindowTransparency.cs     applies window opacity
│   ├── Package.appxmanifest      MSIX manifest
│   ├── UsageWidget.csproj, app.manifest
│   └── Assets/                   app icon · MSIX logos (5)
├── UsageWidget.Tests/            C# unit tests (UsageService · ClaudeLink)
├── tools/make_icon.py            generates the app icon and MSIX logos (Python + Pillow)
├── build_store.bat               MSIX build for the Store
├── docs/                         widget screenshots · privacy · release-checklist · store-listing
├── .github/workflows/ci.yml      CI
└── LICENSE
```

## Features

**Tray icon**
- Number: Claude usage (Codex if Claude is turned off). Top-left badge `5` (5-hour) / `W` (weekly)
- Color: green < 60% · orange 60–79% · red ≥ 80% · limit exhausted `!` · gray = fetch failed (shows the previous value, or `?` if there is none)
- Hover: 5-hour/weekly %, reset time, last update time
- Left click: show/hide the PiP
- Right click: select Claude / Codex, Claude Code live sync, show PiP, switch the icon between 5-hour and weekly, refresh now, run at startup, quit

**PiP window**
- 5-hour and weekly usage bars with reset times. Drag an empty area to move it, and resize with `◢` at the bottom right.
- Top row: ⟳ refresh · update time · ⚙ settings (always on top, window color, opacity 30–100%) · — mini mode · ✕ hide (quit from the tray)
- **Mini mode**: no top row, just bars at taskbar height (48px). Toggle with the `—` button or the global hotkey **Ctrl+Alt+U**, and return with the ↗ button on the right. The normal and mini windows remember their position and size separately.
- It is a borderless widget window, so it does not appear on the taskbar.

**Common**
- Only one instance runs at a time. It refreshes every 5 minutes, and when rate-limited (429) it stretches the fetch interval up to 10 minutes. Within 5 minutes of a successful fetch, pressing refresh does not query Claude again (to avoid 429s).
- Settings and last values: `%LOCALAPPDATA%\Packages\do-gongil.SessionUsageWidget_<ID>\LocalCache\Roaming\UsageTray\` (MSIX redirects `%APPDATA%` writes to this location. A PC that already has `%APPDATA%\UsageTray` from the earlier Python version uses that folder). `interval` in `config.json` is 300~86400 seconds
- **Claude Code live sync** (tray menu, shown as "Claude Code 즉시 반영"): hooks into Claude Code's `statusLine` so that usage is updated on every response while you use Claude Code (no API fetch). Values arrive through `~\.claude\claude-live.json`. An existing statusLine command (claude-hud etc.) keeps running as before, and turning this off restores the original command. Every time `settings.json` is changed, it is backed up to `settings.json.usagewidget.bak`.

## Installation

**[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9NN9GN3KMSWN)** — install, update and uninstall are all handled by the Store.

- **You must be logged in to Claude Code** (run `claude` → log in). Even if you only use the web or desktop app, logging in to Claude Code once shows the usage of the same account.
- Uninstalling the Store app also removes the Store settings folder above and the "run at startup" registration. `~\.claude` and `~\.codex` are left as they are. If you were using live sync, turn it off from the tray menu before uninstalling (uninstalling with it on leaves the statusLine command in `~\.claude\settings.json` and `~\.claude\claude-live.json` behind). `%APPDATA%\UsageTray` created by the earlier Python version also remains, so delete it yourself if needed.

## Keeping the icon always visible

New tray icons go into the `^` overflow area by default.
Turn on Session Usage Widget under Settings → Personalization → Taskbar → **Other system tray icons**.

## How it works and security

| Target | Method |
|---|---|
| Claude | Queries `https://api.anthropic.com/api/oauth/usage` with the OAuth token in `%USERPROFILE%\.claude\.credentials.json`. With live sync on, the `rate_limits` that Claude Code passes to statusLine are received through `%USERPROFILE%\.claude\claude-live.json` and used first |
| Codex | Reads `rate_limits` from the latest jsonl in `%CODEX_HOME%` or `%USERPROFILE%\.codex\sessions` (no network use) |

- It uses **the login information on your own PC**. The repository contains no credentials of any kind.
- The token is **only read**; it is never stored or logged, and it is not sent anywhere other than `api.anthropic.com` (redirects are not followed either). Token refresh is left to Claude Code.
- Fetching usage does not call a model, so it consumes no usage.

## Limitations

- `/api/oauth/usage` is **an endpoint that is not in the official documentation**, so it may change without notice. If no usage value can be read from the response, the app shows "응답 형식 변경" (response format changed) and keeps the previous value in gray.
- When the token expires, the app shows "토큰 만료" (token expired). Running Claude Code once brings it back to normal.
- Codex values are as of **the last time Codex was used**.
- API key (Console billing) users have no 5-hour or weekly limits, so there is nothing to show.
- This is an unofficial tool with no affiliation with Anthropic or OpenAI.

## Tests

```
dotnet test UsageWidget.Tests
```
