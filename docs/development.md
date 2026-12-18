# Development and verification

[README](../README.md) · [Usage](usage.md) · [Configuration](configuration.md) · [Changelog](../CHANGELOG.md)

Use the source archive or local repository, not just the prebuilt executable. Run commands from the directory containing `Cargo.toml`; its folder name does not affect the `dictly` package or executable name. Dependencies are recorded in `Cargo.lock`; keep `--locked` for repeatable dependency resolution. The initial MVP was built with Rust 1.99.0 on Linux. The native Windows checks below passed with Rust 1.97.1 (`x86_64-pc-windows-msvc`); a minimum supported Rust version has not been established.

## Windows build

Install stable Rust using [rustup](https://rustup.rs/) and Visual Studio Build Tools with the **Desktop development with C++** workload and Windows SDK. Use the normal x64 MSVC Rust toolchain for native development.

```powershell
cargo build --release --locked
.\target\release\dictly.exe --help
.\target\release\dictly.exe --version
.\target\release\dictly.exe --config config.example.toml check
```

These commands build and validate configuration without uploading audio. Double-click `target\release\dictly.exe` to open the desktop window without a console. The binary uses the Windows GUI subsystem and attaches to a parent console for CLI arguments. Follow the [usage guide](usage.md) to set provider credentials and test real dictation. The original Windows archive was cross-built with the GNU target on Linux; the new desktop build is verified natively on Windows.

`src/desktop.rs` owns the egui/eframe window and session settings. A worker thread runs the existing Windows hotkey loop and sends status/errors back to the window. Disabling or closing signals the worker to stop, release its shortcuts, discard capture/recovery state, and suppress pending insertion. Closing then waits up to one second for the worker to finish, so an insertion in progress restores the clipboard before the process exits; console `run` does the same from its Ctrl+C handler. Already-sent HTTP requests are not recalled. The settings window is excluded from dictation targets.

The package rename produces `target\release\dictly.exe`; Cargo may leave an old `rust-dictate.exe` in the build directory. Use the new path rather than assuming the old executable was updated. The local build does not create a ZIP, checksum manifest, installer, or published release.

`build.rs` embeds `assets/dictly.ico` as the executable icon when targeting Windows (via `winresource`); the desktop window icon comes from `assets/dictly-logo.png`. Regenerate the `.ico` from the PNG whenever the logo changes.

## Linux development and Windows cross-build

See [macOS and Linux builds](#macos-and-linux-builds) for native builds there. The cross-built Windows executable was also run under Wine, where the desktop test that registers global shortcuts fails because Wine has no interactive desktop.

On a Debian-based Linux development machine, install stable Rust and the MinGW cross-linker:

```sh
sudo apt-get update
sudo apt-get install -y gcc-mingw-w64-x86-64-posix
rustup target add x86_64-pc-windows-gnu
cargo build --release --locked --target x86_64-pc-windows-gnu
```

The output is `target/x86_64-pc-windows-gnu/release/dictly.exe`. The source repository also includes an executable `.agents/setup` script for Amp's Linux orbs. It installs missing cross-build tools, prepares Rust components, and fetches locked dependencies. It is idempotent and does not start the app or configure provider credentials. It is stored locally with this project; it is not configured on a remote project's default branch.

## Automated checks

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo clippy --all-targets --locked --features test-audio -- -D warnings
cargo test --locked
cargo test --locked --release
cargo deny check
cargo audit
```

GitHub Actions (`.github/workflows/ci.yml`) runs these on every push to `main` and every pull request: formatting, both Clippy runs, and tests in debug (so the standard library's undefined-behaviour checks run) and release on `windows-latest`, plus `cargo deny` and `cargo audit` on Linux. `deny.toml` holds the license allowlist, denies yanked crates and unknown sources, and lists the unmaintained-crate advisories that arrive only through egui or Linux-only dependencies. Both crate roots deny `unsafe_op_in_unsafe_fn` and `clippy::undocumented_unsafe_blocks`, so every `unsafe` block needs a `// SAFETY:` comment.

From Linux, also check Windows-only code:

```sh
cargo clippy --target x86_64-pc-windows-gnu --all-targets --locked -- -D warnings
cargo build --release --locked --target x86_64-pc-windows-gnu
```

The 18 integration tests in `tests/contracts.rs` cover several areas. Audio: in-memory PCM/WAV encoding, recording boundaries, and 16 kHz downsampling. Configuration: validation, saving then reloading settings (replacing the file without leaving a temporary file), older files without the new fields, a UTF-8 byte-order mark, and a clear error for UTF-16 files. Provider calls: multipart upload fields, Unicode responses, optional cleanup with dictionary terms, and failure fallback with the reported cause. Errors: rejection of malformed, oversized (over 1 MB), and redirected responses, invalid HTTP header characters in API keys and Vercel model names, the single retry for transient failures and for a refused connection with a realistic upload size, and that cancellation suppresses retries and cleanup (including during retry backoff). Also: session-key authentication (including whitespace trimming), trimmed environment keys, and CLI output/exit codes, including a redirected `transcribe` that keeps provider control characters unchanged. HTTP fixtures bind ephemeral loopback ports. They use no real microphone, credentials, paid API, or speech model. `tests/proxy.rs` runs as its own process because it sets `HTTP_PROXY`/`ALL_PROXY`; it checks that loopback HTTP requests bypass the proxy.

On Windows, unit tests in `src/windows/credential.rs` save, replace, read, and delete throwaway Credential Manager entries (`Dictly/test credential <pid>` and `Dictly/test empty credential <pid>`), including an entry with an empty secret; they never touch a real saved key. They also check that saved keys are bound to the provider origin (scheme, host, and port). The egui accessibility tests in `src/desktop.rs` click controls and type into fields to check missing-key errors, invalid language settings, enabling/disabling dictation, re-enabling after shortcut release, that a failed configuration load is not reported as loaded and enabling afterwards leaves the file unchanged, that a filled-in saved key is cleared when the provider URL moves to another origin without deleting the original saved key, that enabling syncs trimmed fields back to the window, and that closing waits for a stopping worker. Close other running Dictly dictation sessions before running them: the tests reserve the real global shortcuts briefly (one test at a time), but do not record or submit audio. Default, enabled/cleanup, and missing-credential native windows were also rendered and inspected locally.

A passing API test confirms transport and response handling, **not** transcription accuracy, model adherence to cleanup instructions, or dictation in a Windows application. The existing Linux CLI smoke check also confirmed exact Unicode stdout through a local HTTP fixture. Cross-compilation only confirms that Windows code compiles and links.

## macOS and Linux builds

Install stable Rust with rustup. On macOS, install the Xcode command-line tools. On Debian or Ubuntu, install the ALSA headers for microphone capture and the libraries the window loads at run time:

```sh
sudo apt-get install pkg-config libasound2-dev libxkbcommon-x11-0 libegl1 xvfb
cargo build --release --locked
cargo clippy --all-targets --locked -- -D warnings
xvfb-run -a cargo test --locked   # Linux; on macOS run cargo test --locked
```

The desktop test enables dictation, which grabs the X11 shortcuts, so Linux tests need a display; `xvfb-run` provides one. CI runs these on `ubuntu-latest` and `macos-latest`.

Code layout: `src/dictation.rs` is the shared recording, transcription, and insertion state machine. `src/windows/` and `src/unix/` supply shortcuts, focus tracking, key state, typing, the clipboard, saved keys, and sounds. `src/unix/macos.rs` reads shortcuts with a Quartz event tap; `src/unix/x11.rs` grabs them on the X11 root window. Typing uses `enigo`, the clipboard `arboard`, and saved keys `keyring`.

Live dictation was checked end to end on Linux (Xvfb with Openbox, a Tk text window) and macOS 27 (a native AppKit text window), with the `test-audio` build replaying a WAV, shortcuts sent as real key events (XTEST, or Quartz HID events on macOS), and transcription through Vercel AI Gateway. Each passed hold-to-talk, tap-to-toggle, cancel, focus change with retained text and recovery, single instance, and both typing and paste insertion (clipboard restored; typing never touched it). Saving, reading, and deleting a key was checked against GNOME Keyring and a macOS keychain. Not yet checked: a real microphone, a hand-driven session, Wayland (unsupported), and other apps such as browsers and terminals.

## Windows end-to-end harness

`scripts/windows_e2e.py` (Python 3.10+, standard library only) drives a real `dictly.exe run` with synthesized global shortcuts. It uses a local mock provider that records every request, its own Tk test windows, and one Notepad file in a temporary directory (matching that window by PID or filename). It types only into windows it creates, and it restores your clipboard's text afterwards. Do not use the keyboard while it runs. Close other Dictly instances first.

```powershell
# With a working microphone; --play makes it hear speech through the speakers.
cargo build --release --locked
python scripts\windows_e2e.py --play speech.wav

# Without a microphone: replay a 16-bit WAV in place of capture.
cargo build --release --locked --features test-audio --target-dir target\e2e
python scripts\windows_e2e.py --exe target\e2e\release\dictly.exe --audio speech.wav

# Add --live to also dictate once through the provider in OPENAI_API_KEY (paid).
```

Scenarios: tap-to-toggle with Unicode text, 16 kHz upload, and an unchanged clipboard; hold-to-talk, with the overlay visible without stealing focus and hidden after insertion; cancel while recording (no upload) and while processing; provider error; focus change followed by Ctrl+Alt+V recovery; insertion waiting for held modifiers; second instance refused; Notepad typing and Notepad pasting checked from the saved file; paste mode restoring the clipboard; the recording limit; optionally one live dictation.

The `test-audio` feature makes `DICTLY_TEST_AUDIO=<file.wav>` replace the microphone. It exercises everything except device capture. Use a separate `--target-dir` as shown, and never ship a build that has it enabled. Generate test speech with Windows TTS, for example `System.Speech.Synthesis.SpeechSynthesizer.SetOutputToWaveFile` with a 16-bit mono format.

On 2026-10-16 all 13 scenarios passed with replayed audio and `--live`. On 2026-11-26 they passed again after the overlay redesign, with Windows TTS speech (16 kHz mono) replayed through the `test-audio` build; the live OpenAI dictation inserted the spoken sentence exactly. The test machine had no active capture device, so live microphone capture is still unverified.

## Windows desktop verification checklist

Rows marked *automated* are covered by the end-to-end harness above. The rest are pending, not claims of completed verification. Use non-sensitive phrases and a disposable Notepad document. API calls may incur charges. Observe a local test provider's request log if you need to establish whether a cancellation uploaded audio.

| Case | Expected result |
| --- | --- |
| Tap Ctrl+Alt+Space to start and stop *(automated)* | Recording continues hands-free after the tap; stopping uploads audio and inserts the transcript after modifiers are released |
| Hold Ctrl+Alt+Space, then release *(automated)* | Release finishes and inserts; the overlay shows while recording without taking focus |
| Cancel while recording *(automated)* | Audio is discarded; provider receives no request for that recording |
| Cancel during a slow response *(automated)* | No text is inserted; no retry or cleanup follows; another recording waits for the existing request |
| Switch to another window during processing *(automated)* | Automatic insertion is skipped; Ctrl+Alt+V retries only after explicitly focusing the intended field |
| Hold shortcut keys after stopping *(automated)* | Text is not inserted while modifiers remain held; a prolonged hold retains text for retry |
| Accented text and emoji *(automated: Tk, Notepad)* | Unicode characters appear correctly in the receiving application |
| Keep a clipboard sentinel *(automated)* | Typing leaves the clipboard unchanged; paste mode restores its text |
| Real microphone capture | Speech from the selected or default microphone is transcribed; sounds play at start and stop |
| Disconnect or deny the microphone | An actionable capture error is reported and the app remains usable for another attempt |
| Launch a second instance *(automated for `run`)* | "Already running" is reported without disrupting the first instance |
| Reach the configured recording limit *(automated)* | Capture stops automatically and proceeds to transcription |
| Provider failure or invalid response *(automated: HTTP 500)* | No fabricated transcript is inserted; app allows another recording |
| Cleanup unavailable or empty | Original transcription is used with a warning |
| Elevated or unsupported target app | Inspect for blocked/partial input; remove partial text before any recovery attempt |
| Browsers, VS Code, Slack, terminals | Compare typing and paste modes per app |

Test each intended application separately. Browser control handles do not uniquely identify input fields; focus checking cannot make a wrong-field guarantee. Record the Windows build, device, provider/model, target application, and observed result without saving private speech or keys in the repository.

## Documenting future changes

Add user-visible changes under `Unreleased` in [CHANGELOG.md](../CHANGELOG.md). Use a dated version heading only when a version is actually prepared, and state whether it is local or published. Keep verification claims tied to checks that ran. Documentation edits do not require a package-version bump.
