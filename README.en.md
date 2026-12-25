<div align="center">

<p>
  <a href="README.md">中文</a> · <b>English</b>
</p>

<p>
  <a href="https://github.com/cqzmc/vvpet-release/releases"><img src="https://img.shields.io/github/v/release/cqzmc/vvpet-release?style=for-the-badge&logo=github&color=22d3ee&labelColor=111827" alt="Latest release" /></a>
  <a href="https://github.com/cqzmc/vvpet-release/stargazers"><img src="https://img.shields.io/github/stars/cqzmc/vvpet-release?style=for-the-badge&logo=github&color=facc15&labelColor=111827" alt="GitHub stars" /></a>
  <a href="https://github.com/cqzmc/vvpet-release/releases"><img src="https://img.shields.io/github/downloads/cqzmc/vvpet-release/total?style=for-the-badge&logo=github&color=14b8a6&labelColor=111827" alt="GitHub downloads" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white&labelColor=111827" alt="Windows 10 / 11" />
  <img src="https://img.shields.io/badge/Tauri-2-24C8D8?style=for-the-badge&logo=tauri&logoColor=white&labelColor=111827" alt="Tauri 2" />
  <img src="https://img.shields.io/badge/Vue-3-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white&labelColor=111827" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Rust-stable-dea584?style=for-the-badge&logo=rust&logoColor=white&labelColor=111827" alt="Rust" />
</p>

<h3>Bring AI to your desktop without breaking focus: chat, reminders, translation, screenshots, meetings, and local search in one lightweight companion.</h3>

<p>
  <b>🐳 Whale girl pet · 🤖 Agent workbench · 🎙️ Offline ASR · 🗣️ Online/offline TTS · 🍅 Pomodoro · 📝 Recording workbench · 🔤 Selection translation · 📄 Document OCR · 🧠 Local LLM · 📧 Mail digest · 🏝️ Dynamic island · 📸 Screenshot toolkit · 🌍 Multilingual</b>
</p>

<p>
  <a href="https://github.com/cqzmc/vvpet-release/releases"><img src="https://img.shields.io/badge/Download%20for%20Windows-111827?style=for-the-badge&logo=github&logoColor=white" alt="Download for Windows" /></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick%20Start-14b8a6?style=for-the-badge&logo=rocket&logoColor=white" alt="Quick Start" /></a>
</p>

</div>

![vvPet](images/vvpet-poster-cn-v0.1.33.jpg)

## Why vvPet

vvPet is a Windows desktop AI office pet. It combines a **resident pet, Agent workbench, dynamic island, screenshots, translation, recording and meeting notes, Pomodoro, and local model management** in one lightweight desktop app. It uses local capabilities by default and calls remote services only when you explicitly ask for them.

vvPet combines a quiet desktop companion with an executable Agent workbench: use quick chat and reminders by the pet, or open a trusted workspace and actually finish the documents and code.

## Recent Highlights · v0.1.48

- **Workspace integrated into chat (Project-as-Conversation)**: collapsible project session tree on the left (collapsed by default, right inspector open by default) with one-click folder toggle, "More" folding for long project lists, and a `···` project menu (blur-to-save display rename, pin, view files, reveal in Explorer, clear project history, remove project).
- **Side-by-side files, deliverables card & chat timeline**: the right dock adds **Files** and **Changes**; assistant outputs render a **Deliverables** card (one-click Open File / Open Folder) plus inline `+added -removed` change cards, and inline local paths in Markdown replies support hover highlight and left/right-click open; a dynamic left-edge timeline minimap lets you hover-preview turns and jump straight to any message; daily briefs stay strictly isolated in General Chat.
- **`@` skill shortcut & global skill package execution**: type `@` to insert inline highlighted skill chips; paste a path, drag-and-drop, or upload `.zip` skill packages (`SKILL.md` or `skill.json` + `run.py`, no `local_` prefix required) straight into `private-skills` with custom display names/descriptions; Agent limits expand to 32 rounds / 96 calls / 10 min with `"always"` approval by default for reliable end-to-end skill runs.
- **Dynamic model capabilities, reasoning slider & context ring**: context window selection merges into the context ring popover, and reasoning intensity moves into the model menu as a tactile ocean-mint gradient slider backed by live `GET /models` capability metadata—removing the opaque "Default" stop and defaulting each model to its lowest active thinking tier.
- **Voice dictation, capture Q&A & composer polish**: customizable global voice shortcut (`Alt` by default), screenshot Q&A panel with image/OCR modes, structured task drafts, compact two-level `+` flyout, and an auto-growing composer with flush multi-line alignment.

### v0.1.47

- **Drop a file, get suggested actions**: merge or compare multiple spreadsheets, clean or summarise a single one, OCR images, transcribe audio and video, extract text from PDF / Word / PPT.
- **Act on downloaded files**: the card gains "Send to chat" and "Smart process", matching an office skill to the file type.
- **Mail straight into the chat**: "Bring into chat" and "Draft a reply" in the preview carry over the subject, sender and a body summary.
- **Minutes become todos**: todos found in meeting minutes can be ticked and added to today's list in one click.
- **Better model management**: newest first, retired models filtered out, per-model delete, and a probe for local Ollama / LM Studio; a quick-connect guide appears when no model is configured.
- **Extensions prepare while idle**: semantic search, the Python runtime and offline OCR are prepared silently after about three idle minutes. On by default; switch it off in the extensions panel.
- **A more measured companion**: the pet and Dynamic Island vary their lines by time of day, weather and todo load, and limit how often they interrupt; interaction modes are now just Office and Companion.

### v0.1.46

- **Offline extensions**: select capabilities in the sidebar and set up missing components in one click, with individual retries for failures.
- **File transfer**: see download results in the panel and Dynamic Island, and click a downloaded filename to open its folder.
- **Recording minutes**: read formatted headings, lists, and tables at the chat font size.

### v0.1.45

- **Search model is separate**: Settings → Models adds a Search model panel for a Baidu Qianfan Bearer key, independent of the chat model.
- **Companion search prefers Qianfan**: order is Qianfan → DeepSeek → MiniMax; multi-day weather falls back to web search when Seniverse fails.
- **Tighter + menu**: type matches the Smart approval control, fewer rows by default with More + scroll when needed.
- **Cleaner companion replies**: strip label echoes and planning drafts so reasoning text is less likely to show as the answer.
- **Mail UI split**: message card and body extraction move into dedicated modules for preview and decisions.

### v0.1.44

- **Single instance**: opening the app again focuses the running windows instead of starting a second copy.
- **Today lives in the chat dock**: the separate Today rail page is gone; todos, briefs and focus sit in the dock, with date and time pickers for todos.
- **Clearer thinking and replies**: a thinking orb and reply spinner mark generation; chat content renders as safe Markdown.
- **Companion and speech**: English replies keep the 【心声】 / 【回复】 labels; main chat, companion and quick chat share one speech channel.
- **Mail and Agent**: Outlook lists the inbox with unread first; Agent can preview batch rename and file organise before confirming.

### v0.1.43

- **Pet resizing no longer drifts**: resize is anchored to the window centre.
- **Reply bubbles fit their content**: short replies fold after seven seconds, long ones after up to twenty.
- **The companion can act**: "add a todo", "remind me" and "today's brief" run directly; asking about todos no longer triggers a web search.
- **Outlook and Agent**: date variants read correctly; tool limits and moderation / budget messages are spelled out.

### v0.1.42

- **The quick dock follows the pet**: its anchor tracks the pet position live, and the artwork is centred on the ring before scaling, so nothing drifts after a resize.
- **Two quick chat modes**: companion mode shows the reply in a bubble and folds away after seven seconds, conversation mode returns to the input so you can keep typing. Switch with the wheel or a click; the choice is remembered. The dock also folds itself when the pet is covered.
- **Briefs no longer wait for tomorrow**: a saved brief is reused for an hour, then it goes stale so mail that arrived later can enter the next pass.
- **Start a fresh conversation**: the composer gains a "New chat" entry.
- **Outlook lists no longer report a failure**: Items.GetFirst / GetNext return a non-empty VARIANT when the enumeration ends, which is the end of the list rather than a broken connection; the variant type is now classified properly.

### v0.1.41

- **Windows cut from 8 to 4**: the recording bar, editing workbench, region capture and selection translation no longer open their own windows — they are overlays inside the main window, with a single window manager handling layering and readiness. Selection translation now reads the selection through UI Automation.
- **Dead code removed**: `SettingsPanel.vue` (1,397 lines) and `MeetingPanel.vue` (211 lines), which nothing referenced, are gone along with the source-text test that only read them and two leftover root files — **1,661 lines** deleted.
- **Rust module split**: Outlook COM reading (`outlook_com.rs`, 472 lines) and window/overlay management (`window_manager.rs`, 241 lines) move out of the main process file; the frontend gains a shared model client and companion popover positioning.
- **Ten agent office tools**: read meeting transcripts, take screenshot OCR context, query the Pomodoro state and control a focus session, on top of the existing read-only set.
- **Credentials are state-only**: `load_api_key` becomes `has_api_key`, so the frontend can no longer read the key itself; enterprise sign-in drops password auto-login in favour of session status and explicit credential deletion.
- **Permissions narrow again**: the asset scope keeps only the two recording directories and the resource directory, and reading a UI file requires a path the user explicitly authorised.

### v0.1.40

- **Assistant rules (AGENT.md)**: an `AGENT.md` file in the app data root stays in sync with the settings panel and is injected as a system rule on every chat; a workspace `AGENT.md` / `AGENTS.md` is layered on top. Priority is system safety boundaries > workspace rules > global rules, with a 4000-character global limit.
- **Agent office tools**: the agent can now read the local knowledge base (FTS5 full text + BGE vectors), query Outlook and QQ/163 mail, read the calendar, and list to-dos and meeting records. Only "add Pomodoro to-do" writes; tools are registered per agent mode.
- **Tighter security**: the asset protocol scope drops from a full-disk `**` to explicit application data and resource directories; external address validation, clipboard non-text detection, update filename sanitizing and an MCP host probe are added.
- **Runtime hardening**: Python skills now stream their output with a 120-second timeout inside a process group, so cancelling really ends the child process; idle BGE sessions are unloaded; skill file hashing is streamed.
- **Slimmer dependencies**: `ndarray`, `rayon` and the unused `playwright` and `translate.js` npm packages are removed (selection translation still loads from a CDN), and `npm test` is added.

### v0.1.39

- **Office navigation cleanup**: Quick Tools is gone and its slot is now Recording; the Pomodoro timer moved into Today and Mail Summary moved into the Mail Summary tab, leaving one entry for recording, focus and summaries.
- **Tighter Today page**: focus and to-dos share an equal-width two-column layout; the focus duration is adjusted by hovering the ring and clicking ±1 minute, with the slider removed.
- **Models and safety**: saved API keys are never shown again and are only replaced by entering a new key; Kimi/GLM/MiMo/OpenAI presets are removed, the local model sits after the enterprise gateway, and the trusted-directory bar is pinned above the composer for quick switching.
- **Workspace records**: Skills opens by default; execution records and file changes are merged into Records with history deletion and attention badges; the duplicate Skills page under Engine is removed and its presets/advanced arguments moved into the workspace.
- **Companion and UI**: the action library joins the companion toolbar and expands upward into seven groups plus All; the same mail appears only once in chat; Settings, Recording and the island no longer show a close X, and Engine tabs use the solid cyan selected style.

### v0.1.38

- **Workspace takes over library search**: search, scope, preview and "open original location" move into the workspace, the separate library page is gone, and Ctrl+3 opens workspace search.
- **Safer deletes**: the remove button on a trusted folder only appears on hover, renaming saves on blur or Enter, and deletion is confirmed in-app before moving to the system recycle bin.
- **Mail and mail summaries**: Outlook cards align with the other providers and previews reuse the same judgment and feedback; a summary can target any added mailbox and only one summary is kept per day, week or month.
- **New built-in skill**: Excel column matching, which uses the first sheet as the base table, left-joins the others on key columns and exports the result.

### v0.1.37

- **Real streaming output**: the chat page used to wait for the whole answer before showing anything. It now consumes the real SSE stream and renders text as it arrives; thinking is shown separately, and stopping keeps what already arrived while ignoring late events.
- **Per-model brief budget**: MiniMax M3.1 Flash now gets a 131072 total output budget and `low` reasoning effort, fixing briefs that came back empty because the model ran out of budget while thinking. An explicit output cap you set is respected; other models keep their existing strategy.
- **Companion web lookup**: the companion page can look up real information on demand (Bing search RSS, Baidu trending, Seniverse weather) with "Automatic / Every message / Off". Only the query text or city is sent, and sources are saved with the reply for hover inspection.
- **Island entries and fuller presets**: the island carousel gains always-discoverable "Start focus" and "Screenshot" cards; the three personality presets now fill personality, speaking style, interests and example dialogue, and enable character feelings.
- **Capture sounds**: screenshot capture and "Save as" use a project-generated 0.22 s shutter and 0.30 s confirmation tone, embedded in the binary with no online request.

### v0.1.36

- **Character settings**: the companion chat header now edits the character name, how it addresses you, personality, speaking style, interests and example dialogue; three personality presets apply in one click while keeping existing interests and examples, with a separate reset action.
- **Reply language and conversation style**: replies can follow the interface, stay Chinese, stay English, or come back as a Chinese + English pair; conversation style offers natural, thoughtful or creative, all persisted on their own.
- **Companion voice playback**: read replies in Chinese or English, read the latest reply, preview a fixed sample, or enable automatic reading. Automatic reading is off by default and only covers newly generated replies in this page, never history or character feelings.
- **Native Edge synthesis fixes**: the missing WebSocket handshake headers are added and the current v2 challenge protocol is supported, fixing the 403 that broke playback. Chinese is pinned to Xiaoyi and English to Ana, without touching the main chat voice settings.

### v0.1.35

- **Domestic mail accounts**: QQ and 163 connect over read-only IMAP with TLS, and the authorization code is stored in the Windows Credential Manager. A dedicated Mail page in the left rail configures accounts, tests the connection, syncs and opens the original message; enabled accounts sync incrementally every two minutes.
- **Daily brief cleanup**: “Add selected”, “Open to-dos” and “Update brief” share one action bar; suggested actions come from real mail evidence and join the same to-do list without duplicates.
- **163 cursor compatibility**: when the server omits UIDNEXT, the client now reads the real UID of the last message instead of trusting a count, so account setup no longer stops at “mailbox did not provide a valid sync cursor”.
- **Companion page, phase one**: an independent AI conversation, memories you can review and edit, real to-do context and opt-in proactive care; replies also appear in the pet bubble and never carry office history or tool permissions.

### v0.1.33

- **Agent workbench**: Ask, Smart and Always approval levels with independent trusted-directory checks; agent settings now live under Engine.
- **Expanded workspace**: trusted local folders, file browsing and editing, change/artifact history, backups, restore and task records.
- **Code and document execution**: exact text patches, verified writes, bounded Python/Node/npm/Cargo/Git execution, real exit results and Windows process cancellation.
- **Recording workbench**: start recording or screen capture directly, with a shared timer and level bar; audio lands on disk, gets transcribed offline and turned into minutes, while the editor handles MP4 conversion, subtitles and resumable transfers.
- **Lightweight pet controls**: a white dock follows the visible pet artwork, with compose, screenshot and notification controls; the light single-line input collapses on blur and preserves drafts, with useful reminders and replies in its inbox.
- **Capture and island**: window/native-control snapping, annotation tools above and actions below; PNG captures save to the system Downloads folder by default, with separate Save as and Attach to chat actions. Weather symbols follow conditions; the island has rounded loading and retry states.
- **Model connections**: saved provider connections, endpoint-specific credentials, model discovery and direct model/context/reasoning selection in the composer.
- **Compact conversations**: content-sized bubbles, hover actions, copy feedback, edit/resend, context estimates and compaction commands.
- **Office-friendly behavior**: distinct Office, Hybrid and Companion behavior; scrolling island notices and consistent full-width office pages.
- **File transfer and details**: embedded WeChat file transfer, action-library cards and a separately scrolling engine list; existing voice, capture, meeting and local-model features remain.

See [release notes](CHANGELOG.md).

- **Daily brief**: when enabled, opening the main window shows today’s saved brief or generates one with the selected model. Suggestions can be added to to-dos. Remote models receive the office data needed for the brief (mail, calendar, chat and tasks); disable daily briefs in System settings or select a local model if needed.
- **Engines and daily planning**: extensions, runtimes (including OCR), skills and agent tools share four sections. Pinned resources download up to three files at once and reuse verified payloads. Today restores saved daily briefs and links suggested actions to the same to-do list without duplicates.
- **Offline engine repairs**: pinned, multi-source verified Python/OCR/Kokoro installs with real invocation probes; fixed interactive local Qwen calls and truncated embedding models. Mail assessment uses the currently configured language model on request, with human review.
- **Pre-release fixes**: stale connection/key results, disappearing long-running task notices, and shared transcript protection after partial recording deletion failures.

## Highlights

| Capability | What it does |
| --- | --- |
| 🐳 Resident pet | Whale girl by default, Pixel Cat compatible; right-click menu, expressions, floating notices, and companion-stage interactions. The lightweight dock below the pet tracks its anchor live and remembers whether you prefer companion or conversation mode |
| 💞 Companion assistant | Editable character settings (name, personality, speaking style, interests and example dialogue), three personality presets, reply language and conversation style, manageable memories and voice playback, on-demand web lookup with sources |
| 🤖 Agent assistant | Three approval levels, model connections, enterprise gateway, bounded tools, step budget, task history and explicit resume; `AGENT.md` assistant rules are injected as a system rule on every chat |
| 🔎 Agent office tools | Read the local knowledge base (FTS5 + BGE mix), query Outlook and QQ/163 mail, read the calendar, list to-dos and meeting records, read meeting transcripts, take screenshot OCR context, query and control the Pomodoro; only "add Pomodoro to-do" writes |
| 📂 Projects & Skills | Left project tree binds multi-turn conversations to trusted folders, right dock handles files and diffs/revert side-by-side; `@` triggers built-in and private `.zip` skill packages, with global search across all trusted directories |
| 🧑‍💻 Code and document execution | Exact text patches, verified writes, bounded Python/Node/npm/Cargo/Git runs, real exit codes |
| 🎙️ Recording workbench | Audio and screen recording, shared timer and level bar, offline transcription, generated minutes, MP4 conversion and subtitles; the bar and editor live inside the main window |
| 🧠 Local LLM | Local GGUF / llama.cpp runtime and model management for offline and privacy-first workflows |
| 🎙️ Offline ASR | Whisper / SenseVoice offline recognition with runtime and model management |
| 🗣️ Text-to-speech | Edge TTS online first (Xiaoxiao / Aria in the main chat, Xiaoyi / Ana on the companion page); offline Piper fallback; optional Kokoro ONNX bilingual; Windows system voice as the final fallback |
| 🍅 Pomodoro | Focus timer, todos, priority, event size, postpone / complete / delete, and pet-state sync |
| 📝 Meeting notes | Meeting recording, local saving, offline transcription, generated minutes, and attachment handoff |
| 🔤 Selection translation | Translate, summarize, add to todo, copy, or continue in chat from a lightweight popup |
| 📸 Screenshot toolkit | Region capture, window snapping, annotation, mosaic, text, shapes, local OCR, copy, and chat attachments; project-generated shutter and confirmation tones |
| 📄 Document OCR | PDF text extraction, image OCR, local preview, and context injection; PPTX is read-only |
| 📧 Mail digest | Local Outlook COM and read-only QQ/163 IMAP for reminders, briefs and mail actions |
| 📋 Daily brief | Today's brief opens with the main window; suggestions trace back to real mail sentences and can become to-dos. The output budget is chosen per model, and a saved brief is reused for an hour before newer mail can enter the next pass |
| 🏝️ Dynamic island | Compact status island for screenshots, reminders, search, Pomodoro, recording, editing and downloads; reads the current media title, artist and playback state |
| 📨 File transfer | WeChat file transfer assistant embedded directly in the main window |
| 🌍 Multilingual UI | Chinese, English, and French across chat, settings, island, pet menu, and translation windows |

## Interface Preview

| Assistant rules | Dynamic island |
| --- | --- |
| ![Assistant rules](images/AGENT.png) | ![Dynamic island](images/灵动岛.png) |

## Three approval levels

Every edit, program run and web request is decided by the approval level on the left of the composer:

| Level | Behavior |
| --- | --- |
| Ask first | Ask before edits, programs or web access |
| Smart approval | Create and patch automatically; overwrites and executions still need approval |
| Always | Run automatically inside the trusted scope; irreversible operations are approved separately |

The scope is “App and trusted directories”, checked independently from directory trust.

## Voice and Models

### Speech chain

```text
Edge TTS online (Xiaoxiao / Aria)
      ↓ unavailable
Online backup voice
      ↓ unavailable
Piper offline (en_US-lessac-medium / zh_CN-huayan-medium)
      ↓ unavailable
Windows system voice
```

When Kokoro is selected:

```text
Kokoro ONNX (v1.1-zh int8, Chinese + English)
      ↓ unavailable
Piper offline
      ↓ unavailable
Windows system voice
```

> Kokoro requires a one-time Python dependency install (`kokoro-onnx`, etc.) and a roughly 168 MB model download. After that it works offline. CPU synthesis takes a few seconds.

### Companion page speech

The companion page uses its own Edge synthesis entry with Chinese pinned to `zh-CN-XiaoyiNeural` and English pinned to `en-US-AnaNeural`, independent of the main chat voice settings:

```text
Edge TTS online (companion: Xiaoyi / Ana)
      ↓ unavailable
Playback error (no other voice is substituted)
```

The companion page and the main chat share playback ownership: stopping cancels the native synthesis and discards late results.

### Models and runtimes

| Model / runtime | Purpose | Source and fallback |
| --- | --- | --- |
| Whisper / SenseVoice | Offline ASR | HuggingFace ↔ hf-mirror |
| Kokoro v1.1-zh int8 | Bilingual offline TTS | GitHub Release ↔ ghfast / gh-proxy |
| Piper lessac / huayan | Offline TTS fallback | HuggingFace ↔ hf-mirror |
| bge-small-zh-v1.5 | Local vector retrieval | HuggingFace ↔ hf-mirror |
| Qwen2.5 0.5B GGUF | Local chat | HuggingFace ↔ hf-mirror |
| llama.cpp / sherpa-onnx | Local runtimes | GitHub ↔ ghfast / gh-proxy |
| RapidOCR | Local OCR | HuggingFace ↔ hf-mirror |
| Python 3.12 | Documents / OCR / skills / Kokoro | Tsinghua ↔ python.org |

## Workflows

- **Ask quickly**: open chat from the pet menu or a shortcut and ask directly.
- **Hand over the work**: let the Agent edit documents and run scripts inside a trusted directory, verify the write afterwards, and restore a backup if something goes wrong.
- **Summarize meetings**: record locally, transcribe offline, then generate minutes.
- **Read documents without leaving the desktop**: upload PDFs, images, or documents, extract text locally, then summarize or translate.
- **Capture and process screenshots**: capture, annotate, OCR, translate, copy, or send to the AI.
- **Stay focused**: run Pomodoro sessions while important mail and reminders appear through the pet or island.
- **Speak offline**: install Piper or Kokoro and read messages even without a network.

## Windows and Architecture

vvPet is composed of 4 Tauri windows that cooperate. The recording bar, editing workbench, region capture and selection translation no longer open their own windows — they are presented as overlays inside the main window:

| Window | Purpose |
| --- | --- |
| `chat` | Main chat, tools, settings, workspace, library, mail, companion, and history; hosts the recording bar, editing workbench, capture and selection translation as overlays |
| `pet` | Transparent always-on-top desktop pet and quick menu |
| `pet-quick` | Lightweight pet dock for quick chat, capture, and recent notices |
| `island` | Compact status island and quick actions |

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Desktop | Tauri 2, Rust, NSIS |
| Frontend | Vue 3, TypeScript, Vite, vue-i18n |
| Local capability | SQLite FTS5, Windows Credential Manager, Windows COM, WebView2 |
| AI / Voice | OpenAI-compatible APIs, enterprise gateway, llama.cpp / GGUF, Whisper, SenseVoice, Edge TTS, Piper, Kokoro ONNX |

## Quick Start

### Install

Download the Windows installer from [GitHub Releases](https://github.com/cqzmc/vvpet-release/releases).

Release builds are generated at:

```text
vv/src-tauri/target/release/bundle/nsis/vvPet_<version>_x64-setup.exe
```

### Develop Locally

Requirements:

- Windows 10 / 11
- Node.js 18+
- Rust stable
- Visual Studio C++ Build Tools
- Microsoft Edge WebView2

```bash
cd vv
npm install
npm run dev
```

Common commands:

```bash
npm run check            # Vue / TypeScript type check
npm run build:frontend   # Build frontend assets
npm run build:app        # Build frontend + Tauri / NSIS installer
npm run test:rust        # Rust tests
```

Frontend contract tests:

```bash
node --experimental-strip-types --test src/*.test.mjs tests/*.test.ts
```

## Model Downloads and Network

vvPet prefers official sources and provides reachable mirrors:

- HuggingFace ↔ `hf-mirror.com`
- GitHub Release ↔ `ghfast.top` / `gh-proxy.com`
- Python ↔ Tsinghua mirror / `python.org`
- FFmpeg ↔ npmmirror / gyan.dev / GitHub

Models, runtimes, and Python packages live in the local application data directory and survive app upgrades.

## Privacy and Local-First Design

| Data | Handling |
| --- | --- |
| API keys / tokens | Stored in Windows Credential Manager, not plaintext config files; **the frontend can only ask whether a key exists, never read it back** |
| Local search | Indexes only directories explicitly authorized by the user |
| Documents and screenshots | Parsed locally by default; model context is triggered by user action |
| Meeting audio | Saved locally, with offline transcription preferred |
| Outlook mail | Read through local COM integration, without a relay service |
| QQ/163 mail | Direct encrypted IMAP; authorization codes stay in Windows Credential Manager. The Mail page provides account setup, official guides and recent messages; initial support polls every two minutes |
| Companion web lookup | When enabled, only the current query text or weather city is sent to public search / trending / weather services. **No** memories, office chats or character settings are sent; results are treated as untrusted input and shown with sources |
| Offline voice models | Stored under local application data |
| Online TTS / translation | Text is sent only when you trigger speech or translation; Piper / Kokoro can be used offline |
| Program execution | Runs with the current Windows account rights; a fixed working directory is not an OS sandbox |
| UI file reads | A UI file can only be read after its path has been registered as explicitly authorized by the user; unauthorized paths are refused. The asset scope exposes only the two recording directories and the resource directory |

## Repository Layout

```text
vvpet/
├─ docs/                 Product docs, proposals, and validation records
├─ vv/                   Main application
│  ├─ src/               Vue frontend source
│  ├─ src/i18n/          Locale resources
│  ├─ src-tauri/         Rust / Tauri backend
│  ├─ public/            Pets and static assets
│  └─ scripts/           Build and release scripts
├─ showcase/             Showcase site source
├─ images/               README and documentation artwork
├─ AGENTS.md             Repository collaboration instructions
├─ CHANGELOG.md          Release notes
├─ README.md             Chinese README
└─ README.en.md          English README
```

## Languages

Built in:

- Chinese
- English
- French

---

<div align="center">

If vvPet helps you, consider starring the release repository.

</div>

## Project Stats

<div align="center">

<a href="https://star-history.com/#cqzmc/vvpet-release&Date">
  <img src="https://api.star-history.com/svg?repos=cqzmc/vvpet-release&type=Date" alt="vvPet Star History" />
</a>

<br>

<a href="https://github.com/cqzmc/vvpet-release/stargazers">
  <img src="https://img.shields.io/github/stars/cqzmc/vvpet-release?style=flat-square&logo=github&label=Stars" alt="GitHub stars" />
</a>
<a href="https://github.com/cqzmc/vvpet-release/releases">
  <img src="https://img.shields.io/github/downloads/cqzmc/vvpet-release/total?style=flat-square&logo=github&label=Downloads" alt="GitHub downloads" />
</a>
<a href="https://github.com/cqzmc/vvpet-release/releases/latest">
  <img src="https://img.shields.io/github/v/release/cqzmc/vvpet-release?style=flat-square&logo=github&label=Latest" alt="Latest release" />
</a>

</div>

## License

MIT
