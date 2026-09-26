# Portable TTS Server V2

**A portable speech studio for Windows, powered by its own WSL2 Linux distro.** Generate speech, manage engines and voices, create subtitles, and edit audio in a desktop window. A Windows CLI and authenticated HTTP API are included.

**Distro source:** [aivrar/portable-linux-in-a-box](https://github.com/aivrar/portable-linux-in-a-box). This TTS app originated as a child of Portable Linux in a Box; the public V2 runtime is rebuilt from clean Ubuntu with the speech dependencies bundled.

**19 speech engines plus Whisper:** Kokoro, XTTS v2, F5-TTS, Chatterbox, Fish Speech, Bark, Dia, Higgs Audio, Qwen Omni, VibeVoice, SpeechT5, Parler-TTS, OuteTTS, VITS, Edge TTS, Voxtral, VoxCPM2, Sesame CSM, and Orpheus. See the [engine catalog](https://github.com/aivrar/portable-tts-server-V2/wiki/Engine-Catalog) for voice cloning, languages, and hardware requirements.

**[Download the portable release](https://github.com/aivrar/portable-tts-server-V2/releases/latest)** · **[Follow the illustrated quickstart](https://github.com/aivrar/portable-tts-server-V2/wiki/Quickstart)** · **[Browse the complete manual](https://github.com/aivrar/portable-tts-server-V2/wiki/Manual-Index)**

![Portable TTS Server V2 with a real Kokoro narration in the Editor](https://raw.githubusercontent.com/wiki/aivrar/portable-tts-server-V2/images/github-hero.png)

## Get running

1. Use Windows 10/11 x64 with **WSL2** enabled. Python, .NET, WebView2, Linux dependencies, and Kokoro are bundled. A GPU is optional; GPU use needs the Windows NVIDIA driver.
2. Download **[Download-TTSServer.exe](https://github.com/aivrar/portable-tts-server-V2/releases/latest/download/Download-TTSServer.exe)** and open it. Choose a local folder. It downloads the complete release, checks SHA256 hashes, extracts the app, and launches it. The download is about 6.3 GiB.
3. Allow at least **35 GiB free** for downloads and first setup. After verifying the app works, remove `.tts-download` to reclaim download cache space. GitHub's automatic **Source code** ZIP contains source only.
4. For later starts, double-click **TTSServer.exe** in the app folder. Startup progress and errors appear in a window. First launch imports the bundled Linux image. WSL installation can require administrator approval and a reboot; the downloader does not enable Windows features.
5. In **Server**, select **Kokoro 82M**, choose CPU or a GPU, and spawn a worker. In **Testing**, choose a built-in voice, enter text, and generate.

**Kokoro works offline.** Other engines install into this portable copy when selected and need internet for their downloads. Gated models require your Hugging Face access. Edge uses an online service; optional Whisper transcription weights download separately.

Follow the [illustrated first narration](https://github.com/aivrar/portable-tts-server-V2/wiki/Quickstart) for screenshots of generating speech, loading the waveform, applying effects, and saving an edit.

## Find the instructions you need

| Task | Pages |
| --- | --- |
| Install and start | [Requirements](https://github.com/aivrar/portable-tts-server-V2/wiki/Requirements) · [Start and stop](https://github.com/aivrar/portable-tts-server-V2/wiki/Start-Stop-and-Portability) · [Storage and ports](https://github.com/aivrar/portable-tts-server-V2/wiki/Storage-and-Ports) |
| Use the desktop | [Overview](https://github.com/aivrar/portable-tts-server-V2/wiki/Desktop-Overview) · [Setup](https://github.com/aivrar/portable-tts-server-V2/wiki/Setup) · [Server](https://github.com/aivrar/portable-tts-server-V2/wiki/Server) · [Voices](https://github.com/aivrar/portable-tts-server-V2/wiki/Voices) · [Testing](https://github.com/aivrar/portable-tts-server-V2/wiki/Testing-and-Generation) · [Editor](https://github.com/aivrar/portable-tts-server-V2/wiki/Editor) · [Log and Shutdown](https://github.com/aivrar/portable-tts-server-V2/wiki/Log-and-Shutdown) |
| Choose an engine | [Engine workflow](https://github.com/aivrar/portable-tts-server-V2/wiki/Engines) · [All 20 engines](https://github.com/aivrar/portable-tts-server-V2/wiki/Engine-Catalog) |
| Work with audio | [Jobs and projects](https://github.com/aivrar/portable-tts-server-V2/wiki/Jobs-and-Projects) · [Audio editing](https://github.com/aivrar/portable-tts-server-V2/wiki/Audio-Editing) · [Subtitles and Whisper](https://github.com/aivrar/portable-tts-server-V2/wiki/Subtitles-and-Whisper) |
| Automate | [Windows CLI](https://github.com/aivrar/portable-tts-server-V2/wiki/Windows-CLI) · [HTTP API](https://github.com/aivrar/portable-tts-server-V2/wiki/HTTP-API) |
| Maintain or troubleshoot | [Diagnostics](https://github.com/aivrar/portable-tts-server-V2/wiki/Diagnostics-and-Maintenance) · [Troubleshooting](https://github.com/aivrar/portable-tts-server-V2/wiki/Troubleshooting) · [A to Z](https://github.com/aivrar/portable-tts-server-V2/wiki/A-to-Z) |

## Move your installation

Run **Stop-TTSServer.cmd** first. When it confirms the disk is released, copy the **entire app folder**, including `wsl/ext4.vhdx`, voices, projects, and settings.

If WSL keeps the disk locked, use the transfer helper from the app folder:

```powershell
.\Copy-TTSServer.ps1 -Destination 'D:\Portable-TTS-Server-V2'
```

This preserves the original and transfers its Linux state without stopping unrelated WSL apps. See [portable storage and transfer](https://github.com/aivrar/portable-tts-server-V2/wiki/Portable-Storage-and-Transfer) for space, startup, and snapshot cleanup instructions.

## About this manual

The eight app screenshots and repository hero show a real Kokoro workflow. GPU names and timings are examples from the capture session. See [screenshot notes](https://github.com/aivrar/portable-tts-server-V2/wiki/Screenshot-Notes) for captions and capture details.

Maintainers can read [building a release](https://github.com/aivrar/portable-tts-server-V2/wiki/Building-a-Release) and the [source repository](https://github.com/aivrar/portable-tts-server-V2). The source manual also ships with the portable app for local reading.
