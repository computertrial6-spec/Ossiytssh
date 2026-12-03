# OssiytSSH

OssiytSSH is an original Android SSH-client project for connecting to user-owned VPS/Linux servers.

## Current milestone: 0.2.1 — SSH core + themes

Included:
- Everything from 0.1.0: splash, dashboard, Server Manager, Terminal, Settings, new-connection form
- Three selectable themes: Cyber Original, Hybrid Blue, and Hybrid Violet
- Theme selection is saved locally and restored on the next app launch
- Real SSH transport using the maintained JSch fork `com.github.mwiede:jsch`
- Password authentication (password is never saved, never logged)
- Host-key fingerprint verification with an explicit trust step (trust on first use, shown as SHA256)
- Connect / disconnect and a visible connection state (`Disconnected`, `Connecting`, `AwaitingHostTrust`, `HostKeyChanged`, `Connected`, `Failed`)
- Dropped-connection detection (state changes to `Failed: connection lost`)
- Command console: runs one command at a time over an SSH exec channel
- Input validation (host, port, username, password) with inline form errors
- Unit tests for validation, fingerprinting, connection state/flow and terminal text cleanup

### How host verification works
1. The app opens the connection only far enough to read the server host key. No credentials are sent.
2. Unknown server: a dialog shows the key type and SHA256 fingerprint. You must press **TRUST & CONNECT**; otherwise the password is discarded.
3. Known server with the same key: continues straight to authentication.
4. Known server with a different key: the connection is blocked, the password is discarded, and a warning shows both fingerprints. You can optionally forget the saved key and verify the new one next time.
5. The real login only accepts the exact fingerprint you trusted. `StrictHostKeyChecking` is always `yes`.

Trusted fingerprints (public data) are stored in app-private SharedPreferences. Passwords are not stored.

### Limitations (read before use)
- **Not a full terminal.** Commands run through an SSH *exec* channel, not a PTY. `vim`, `top`, `sudo` password prompts, and shell state such as `cd` or exported variables do not persist between commands. Output is capped at 64 KB and a command is stopped after 30 s. ANSI escape codes are stripped.
- One SSH session at a time. Starting a new connection replaces the current one.
- Password authentication only. No public-key auth, no SFTP.
- Server profiles are not saved yet (Saved Servers stays at 0). Only trusted host fingerprints are remembered.
- The session lives in the app process. It is not kept alive by a foreground service, so Android may end it in the background.
- The password field is a Compose `String`, which cannot be wiped from memory; the `CharArray` copy used for the login is wiped after use.
- Which host-key algorithms work depends on JSch and the Android version. If a server only offers algorithms unavailable on the device, the app reports a negotiation error.
- This build has not been verified on a real device or against a real server by the author of this change. Test on a server you own.

## Requirements
- Android Studio with Android SDK 35
- JDK 17
- Gradle sync with internet access (downloads Compose, JSch, coroutines, JUnit)

## Open and run
1. Extract the ZIP.
2. Open the `OssiytSSH` folder in Android Studio.
3. Allow Gradle sync to complete.
4. Connect an Android device with USB debugging, or create an emulator (API 26+).
5. Select the `app` run configuration and press Run.

Run unit tests: right-click `app/src/test` > *Run Tests*, or `gradle :app:testDebugUnitTest`.

Build a debug APK: `Build > Build Bundle(s) / APK(s) > Build APK(s)` or `gradle :app:assembleDebug`.
The APK is written to `app/build/outputs/apk/debug/`.

This archive does not include the Gradle wrapper JAR. Android Studio can configure Gradle on import; alternatively run `gradle wrapper` with a local Gradle installation.

If you later enable R8/minification, add keep rules for `com.jcraft.jsch.**`.

## Package identity
- App name: OssiytSSH
- Application ID: `com.ossiytssh.app`
- Namespace: `com.ossiytssh.app`
- Minimum Android: API 26
- Target SDK: 35
- Version: 0.2.1 (versionCode 3)

## Project layout
- `MainActivity.kt` — Compose UI, selectable themes, screens, connection dialogs
- `SshViewModel.kt` — bridges UI and connection logic, keeps the session across rotation
- `ssh/ConnectionRepository.kt` — connection flow and state machine
- `ssh/JschSshClient.kt` — JSch transport, host-key probe and pinned verification, exec channel
- `ssh/SshClient.kt` — transport interface (faked in tests)
- `ssh/ConnectionState.kt`, `SshError.kt`, `SshProfile.kt`, `HostKey.kt`, `TrustedHostStore.kt`, `SharedPrefsTrustedHostStore.kt`, `TerminalText.kt`

## Next development milestones
1. PTY-backed interactive terminal with resize and special keys.
2. Saved profiles with Android Keystore-backed encrypted credential storage.
3. Public-key authentication.
4. SFTP browser and file operations.
5. Foreground service to keep sessions alive; multiple sessions.
6. Instrumented tests against a local test SSH server (authentication failure, host-key change, reconnect).

## Build APK from an Android phone
A GitHub Actions workflow is included at `.github/workflows/build-apk.yml`. Follow `BUILD-APK-DARI-HP.md` to upload this source to your own GitHub repository, run the cloud build from the Actions tab, and download the resulting `app-debug.apk` artifact on your phone. The workflow has not been run from this environment; the APK exists only after a successful Actions run.
