<p align="center"><img src="assets/dictly-logo.png" alt="Dictly logo: a blue-to-violet microphone combined with a sound wave and text cursor" width="160"></p>

<h1 align="center">Dictly</h1>

<p align="center"><strong>Speak, then insert text where you work.</strong></p>

<p align="center">
  <a href="https://github.com/PierrunoYT/Dictly/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/PierrunoYT/Dictly/ci.yml?branch=main&label=CI&logo=github" alt="CI"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux%20(X11)-0078D4" alt="Platforms: Windows | macOS | Linux (X11)">
  <img src="https://img.shields.io/badge/made%20with-Rust-dea584?logo=rust" alt="Made with Rust">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-4c1" alt="License: GPL-3.0"></a>
</p>

<p align="center">
  <a href="#quick-start">Get started</a> ·
  <a href="#features">Features</a> ·
  <a href="docs/usage.md">User guide</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

Dictly is a free, open-source desktop dictation app for Windows, macOS and Linux (X11), written in
Rust with [eframe/egui](https://github.com/emilk/egui). Hold a global shortcut while you speak, or
tap it to start and stop, and Dictly inserts the transcript into the focused application. It uses
your own speech provider account. Optional AI cleanup asks the model to remove fillers and handle
spoken corrections.

Dictly is one of the open-source desktop apps from [Pierruno](https://pierruno.dev/).

## Features

- **Hold or tap to talk.** One global shortcut records while held or toggles with a tap; two more
  cancel a recording and recover a retained transcript.
- **Simple desktop window.** A large enable/disable button, status, shortcut reference, and grouped
  Provider, Audio and Output settings.
- **Your choice of provider.** OpenAI-compatible transcription with `gpt-4o-mini-transcribe` by
  default, language selection and dictionary hints. [Vercel AI Gateway](docs/configuration.md#vercel-ai-gateway)
  works too: set the provider URL to `https://ai-gateway.vercel.sh/v1`.
- **Optional AI cleanup.** It also receives the dictionary, and falls back to the original
  transcript on errors.
- **Typing or pasting.** Paced typing leaves the clipboard untouched; optional pasting restores the
  previous clipboard text.
- **Focus checks.** If the focused field changes, insertion is skipped and the text is kept for an
  explicit retry. The checks are best-effort.
- **Clear feedback.** Start/stop sounds, and on Windows an always-on-top status overlay that never
  takes focus.
- **Microphone picker.** Falls back to the first available microphone when Windows has no default.
- **Small uploads.** Audio stays in memory as mono WAV; device rates above 16 kHz are downsampled
  to 16 kHz.
- **Automatic retry.** One retry after rate limiting, a transient server error or a failed connection.
- **Saved settings.** Stored beside the executable. The masked API key is kept for the session only,
  or optionally in the operating system's key store.

No tray app, installer, configurable shortcuts, or offline model is included. See
[limitations and privacy](docs/usage.md#privacy-and-limitations) before dictating sensitive content.

## Platforms

| | Windows 10/11 (x64) | macOS | Linux (X11) |
| --- | :---: | :---: | :---: |
| Dictation, desktop window, typing and pasting | ✓ | ✓ | ✓ |
| Shortcut modifiers | Ctrl+Alt | Control+Option | Ctrl+Alt |
| Saved API key | Credential Manager | Keychain | Secret Service keyring |
| Status overlay | ✓ | | |

Wayland sessions are not supported. See [macOS and Linux](docs/usage.md#macos-and-linux) for
permissions and other differences.

## Quick start

### Windows

Use Windows 10/11 x64. [Build from source](#build-and-run) to get the current `target\release\dictly.exe`. If you have a ZIP containing this desktop build, extract it first. Older archives contain the console-only app. The executable is unsigned; use only a build you trust. No Rust installation or administrator privileges are required to run a prebuilt executable.

1. Double-click **`dictly.exe`**. No terminal or command-line arguments are needed. On first launch (no `config.toml` yet) a welcome dialog lists these steps; click **Get started**, press Esc, or click outside it to close it.
2. Review the **Provider URL** and **Transcription model**. The defaults use OpenAI. For [Vercel AI Gateway](docs/configuration.md#vercel-ai-gateway), enter `https://ai-gateway.vercel.sh/v1` and a model such as `openai/gpt-4o-mini-transcribe`.
3. Paste your provider's key into **API key**. It is masked. Turn on **Remember this key on this computer** to keep it in Windows Credential Manager; otherwise it is used for this session only. A compatible local server without authentication can turn off **Provider requires an API key**.
4. Optionally set a language such as `de` or `en`, enable AI cleanup, choose a microphone, or switch insertion to pasting.
5. Click **Enable dictation**, wait for **Ready**, then focus a text field in another app and use the shortcuts below.

You need your own speech provider credentials. Audio is sent to that provider after recording stops; cleanup sends the transcript in a second request when enabled. Provider charges and privacy policies apply. Enabling dictation registers shortcuts but does not start recording or verify your key with the provider.

Enabling dictation saves the window's non-secret settings to `config.toml` beside the executable (or to the file given with `--config`), and desktop launch reads that file next time. Saving rewrites the file without comments, replacing it in one step so an interrupted save never leaves it truncated. Keep existing configuration files when upgrading. See [configuration](docs/configuration.md) for every setting and for environment-variable credentials.

Allow desktop microphone access in Windows privacy settings. Focus Notepad, hold **Ctrl+Alt+Space** while you speak, and release it to finish. Alternatively, tap the shortcut, speak, and tap it again. A tone and an on-screen status pill show when Dictly is recording. Keep the same text field focused until processing finishes; returning to Dictly during processing counts as a focus change.

| Shortcut | Action |
| --- | --- |
| Ctrl+Alt+Space | Hold to talk, or tap to start and tap again to finish |
| Ctrl+Alt+Esc | Cancel and clear retained text |
| Ctrl+Alt+V | Retry insertion of retained text into the current field |

Minimize Dictly to keep dictating. **Disable dictation** releases the shortcuts and discards pending insertion and retained text; closing the window exits. Only one Dictly can run at a time. There is no tray icon. Cancellation stops retries and cleanup, but cannot retract an API request already underway.

### macOS and Linux

[Build from source](docs/development.md#macos-and-linux-builds), then run `target/release/dictly` and follow the same steps. On macOS, allow your terminal (or the app that starts Dictly) under Accessibility and Microphone in System Settings › Privacy & Security, and use **Control+Option** instead of Ctrl+Alt. On Linux, use an X11 session.

## Build and run

**Windows**

Install stable Rust through [rustup](https://rustup.rs/) and Visual Studio Build Tools with **Desktop development with C++**. In the source directory:

```powershell
cargo build --release --locked
.\target\release\dictly.exe --version
.\target\release\dictly.exe --config config.example.toml check
```

Run these commands from the directory containing `Cargo.toml`; the checkout folder does not need to be named `dictly`. The version command prints `dictly 0.1.0`, and `check` validates configuration without opening the microphone or contacting a provider.

**macOS and Linux**

Install the [platform prerequisites](docs/development.md#macos-and-linux-builds), then:

```sh
cargo build --release --locked
./target/release/dictly
```

Double-click `target\release\dictly.exe` on Windows, or run `dictly` without arguments, to open the desktop window. The `run`, `transcribe`, `check`, and `devices` CLI commands remain available; unlike desktop launch, they require `--config config.toml` to load a file. See the [usage guide](docs/usage.md#command-reference) and [development guide](docs/development.md) for CLI commands, cross-builds, and tests.

## Status

Dictly is a 0.1.0 MVP; the desktop window is not in a public release yet, and no installer has been
published.

- **Windows:** the native x64 build and its automated tests pass. An
  [end-to-end harness](docs/development.md#windows-end-to-end-harness) drives the real executable with
  global shortcuts; it passed 13 scenarios, including insertion into Notepad and one dictation
  through OpenAI.
- **macOS and Linux (X11):** live dictation passed scripted end-to-end runs with real shortcuts,
  typing and pasting into another app, and the live Vercel AI Gateway.
- **File transcription** through Vercel AI Gateway, with and without cleanup, was checked on Linux,
  macOS, and the Windows executable under Wine.
- **Not yet verified:** live microphone capture on any platform. The runs above replayed recorded
  audio, and macOS and Linux have not been tried by hand.

## Documentation

- [Usage, privacy, and troubleshooting](docs/usage.md)
- [Configuration reference, Vercel AI Gateway, and local providers](docs/configuration.md)
- [Development, tests, and Windows verification checklist](docs/development.md)
- [Changelog](CHANGELOG.md)
- [Example configuration](config.example.toml)

## Development

Run the main checks before pushing:

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo deny check
```

On Linux, run the tests with `xvfb-run -a cargo test --locked`: they grab global shortcuts and need
an X11 display. CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) builds, lints and tests on
Windows, Linux and macOS, and checks dependencies with `cargo deny` and `cargo audit`. See the
[development guide](docs/development.md) for the full list, cross-builds and the end-to-end harness.

## References

Dictly is an independent implementation inspired by Wispr Flow's public behavior, not its proprietary
source, private APIs, branding, or model weights. It is not affiliated with Wispr Flow or
feature-equivalent to it.

- [Wispr Flow features](https://wisprflow.ai/features): dictation across apps, cleanup, dictionary, and styles.
- [Wispr Flow setup guide](https://docs.wisprflow.ai/articles/3152211871-setup-guide): Windows permissions and shortcut-driven dictation.
- [OpenAI transcription API](https://platform.openai.com/docs/api-reference/audio/createTranscription): multipart request and JSON response contract.

These references describe public behavior, not Wispr Flow's internal architecture.

## License

Dictly is free software, licensed under the [GNU General Public License v3.0 or later](LICENSE).
It comes with no warranty; see [LICENSE](LICENSE) for details.
