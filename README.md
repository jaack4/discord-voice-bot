<div align="center">

<img src="assets/icon.svg" width="72" height="72" alt="discord-voice-bot icon">

# discord-voice-bot

**A voice-activated Discord music bot for YouTube playback powered by local `whisper.cpp` recognition.**

[![Node.js 22.12+](https://img.shields.io/badge/Node.js-22.12+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![discord.js v14](https://img.shields.io/badge/discord.js-v14-5865F2?logo=discord&logoColor=white)](https://discord.js.org/)
[![whisper.cpp](https://img.shields.io/badge/ASR-whisper.cpp-111827)](https://github.com/ggml-org/whisper.cpp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

`discord-voice-bot` streams YouTube audio into Discord voice channels and listens hands-free for spoken commands using a local `whisper.cpp` server. Say **"Hey Bart, play Dreams"** in voice chat to queue a track, skip songs, or check what's playing — all transcribed locally in memory with no cloud speech APIs or saved recordings.

```text
🎙️ Voice Channel (#general)
───────────────────────────────────────────────────────────────────
  You   "Hey Bart, play Dreams"
  ASR   whisper.cpp (local) ──▶ wake phrase matched ──▶ !play Dreams
  Bot   ▶ Now playing: Fleetwood Mac - Dreams (4:18)
        Queued by @you · Voice activation active
```

## Features

- **Hands-free voice commands** — Listens in your voice channel with a configurable wake phrase (`hey bart` by default) and executes natural spoken commands like *"play …"*, *"skip this song"*, *"what's playing"*, *"clear the queue"*, and *"leave"*.
- **100% local transcription** — Runs against a local `whisper.cpp` server (CUDA GPU or CPU) with speech held only in memory; audio is never written to disk.
- **YouTube playback & search** — Play direct YouTube URLs, auto-play the top search hit, or pull the top 5 results and pick one via emoji reactions (`!search`).
- **Per-server queues** — Independent queues, now-playing metadata, skip, clear, and music-only stop (`!stopmusic`) that keeps voice activation connected.
- **Always-listening mode** — Optionally auto-join a voice channel on startup and route voice commands to a designated text channel.

## Requirements

- **Node.js 22.12+**
- **FFmpeg** available on `PATH`
- A Discord bot token with **Message Content** and **Guild Voice States** intents enabled
- Bot permissions: View Channels, Send Messages, Read Message History, Add Reactions, Connect, Speak, Use Voice Activity

## Quick Start

```bash
git clone https://github.com/jaack4/discord-voice-bot.git
cd discord-voice-bot
npm install

cp .env.example .env       # set DISCORD_BOT_TOKEN
npm run setup              # optional: verify Node.js, FFmpeg, and yt-dlp
npm start
```

### Enable Local Voice Commands (Windows)

Install the bundled `whisper.cpp` runtime and English `base.en` model (auto-detects NVIDIA CUDA via `nvidia-smi` and falls back to CPU):

```powershell
npm run setup:whisper
```

The runtime is stored in `whisper_runtime/` (git-ignored) and started automatically when `WHISPER_START_SERVER=true`. On macOS/Linux, point `WHISPER_SERVER_URL` (or `WHISPER_EXECUTABLE_PATH` and `WHISPER_MODEL_PATH`) at your local `whisper.cpp` server.

## Voice Activation

Voice activation turns on automatically when the bot joins a voice channel and the local Whisper server is reachable. Speak the wake phrase followed by a command in one breath or back-to-back:

- *"Hey Bart, play Bohemian Rhapsody"*
- *"Hey Bart, skip this song"*
- *"Hey Bart, what's currently playing"*
- *"Hey Bart, show the queue"*
- *"Hey Bart, stop the music"* / *"Hey Bart, leave"*

Set `VOICE_LOG_TRANSCRIPTS=false` to suppress console transcript logs, or set both `VOICE_AUTOJOIN_CHANNEL_ID` and `VOICE_COMMAND_TEXT_CHANNEL_ID` for always-listening startup.

## Commands

All text commands use the `!` prefix.

| Command | Description |
| :--- | :--- |
| `!play <url or query>` / `!p` | Play a YouTube URL or the top search result |
| `!search <query>` | Show the top 5 YouTube results and pick via reaction |
| `!queue` / `!q` | Show the current track and upcoming queue |
| `!nowplaying` / `!np` | Show the currently playing track |
| `!skip` / `!s` | Skip the current track |
| `!clear` | Clear upcoming tracks while keeping the current song |
| `!stopmusic` | Stop playback while staying connected for voice commands |
| `!stop` / `!leave` | Stop playback, clear the queue, and leave voice |
| `!voice on` / `off` / `status` | Toggle or check local voice activation |
| `!help` | Show command help in Discord |

## Configuration

All environment variables are documented in [`.env.example`](.env.example), including `DISCORD_BOT_TOKEN`, `VOICE_WAKE_PHRASE`, `VOICE_SILENCE_MS`, `WHISPER_SERVER_URL`, `WHISPER_START_SERVER`, `WHISPER_USE_GPU`, and `WHISPER_THREADS`. (`DISCORD_TOKEN` is also accepted as a legacy alias.)

## Project Layout

```text
discord-voice-bot/
├── bot.js              # Discord client, music queue, and text command router
├── voiceCommands.js    # Voice capture, wake-phrase detection, and command normalization
├── localWhisper.js     # Local whisper.cpp server lifecycle and inference client
├── scripts/            # Windows whisper.cpp setup script
└── test/               # Node test suite
```

## Development

```bash
npm test
```

## License

[MIT](LICENSE)
