# Claude Handoff — OssiytSSH

You are continuing an existing Android Studio project named **OssiytSSH**. Do not recreate it from scratch.

## Product definition
An original Android SSH client for connecting to user-owned VPS/Linux servers. It is not Termux and must not be presented as a Termux rebrand.

## Design direction
Cyber Premium:
- Near-black background
- Deep navy cards
- Cyan neon accent
- Electric blue secondary accent
- Clean, modern mobile layout
- Readable terminal typography

## Technical baseline
- Kotlin, Jetpack Compose
- Android Gradle Plugin 8.7.3, Kotlin 2.0.21, JDK 17
- compileSdk / targetSdk 35, minSdk 26
- Package: `com.ossiytssh.app`
- Version: 0.2.0 (versionCode 2)
- SSH library: `com.github.mwiede:jsch:2.27.5` (maintained JSch fork). Chosen because it is pure Java, needs no BouncyCastle (avoids clashes with Android's stripped-down BC), supports modern algorithms, and exposes a pluggable `HostKeyRepository` that makes the probe-then-pin host verification possible. Alternatives considered: sshj (needs BouncyCastle/EdDSA, known Android friction) and Apache MINA SSHD (heavy, built for the JVM server side).

## Architecture (0.2.0)
- `MainActivity.kt`: Compose UI (splash, home, servers, terminal/command console, settings, connect form, trust/changed/failure dialogs)
- `SshViewModel.kt`: owns `ConnectionRepository`, terminal lines, connection polling
- `ssh/ConnectionRepository.kt`: flow + state machine. Single place that decides trust/auth order
- `ssh/SshClient.kt`: transport interface; `ssh/JschSshClient.kt`: real implementation
- `ssh/ConnectionState.kt`: sealed state
- Tests in `app/src/test/.../ssh/`

## Implemented in 0.2.0
- Real SSH over JSch, password authentication, connect/disconnect, connection state, dropped-connection detection
- Host key probe (no credentials sent) -> explicit user trust of SHA256 fingerprint -> pinned login
- Changed host key blocks the login and discards the password
- Exec-channel command console (NOT a PTY)
- Validation and unit tests (written; see honesty boundary)

## Important honesty boundary
- The terminal is an exec-channel command console. It is NOT an interactive PTY. Do not describe it as a full terminal until PTY support exists.
- No SFTP, no public-key auth, no saved profiles, no credential vault yet.
- The 0.2.0 code was written without access to a Kotlin compiler, Gradle, an Android SDK, or a real SSH server. It has NOT been compiled, unit-tested, or run against a server by the author. Treat the first Android Studio sync/build/test run as the first verification, and fix compile errors before building new features. Never claim tests or a build passed unless they were actually run.

## Rules for every continuation
1. Inspect the existing project before editing.
2. Preserve the app name, package ID, cyber design, and working UI.
3. Do not silently remove existing screens or features.
4. Prefer small, testable milestones.
5. Provide complete contents for every changed file, not ellipses or pseudocode.
6. Keep networking off the Android main thread.
7. Never disable SSH host-key verification. Show the host fingerprint and require explicit user trust.
8. Never store passwords/private keys as plaintext or log credentials.
9. Add tests and explain exactly what was run. Never claim a test passed if it was not run.
10. After each milestone, list changed files, implemented behavior, limitations, and exact Android Studio build steps.

## Next task (0.3.0 candidates)
- Run the build and unit tests in Android Studio; fix anything that fails
- Manually test against a server you own: first connect + trust, wrong password, changed host key (e.g. after `ssh-keygen` regenerating host keys), disconnect, dropped network
- Then choose one: PTY-backed terminal (ChannelShell + terminal emulation + resize + special keys), or saved profiles with Android Keystore encryption


## Update 0.2.1 — theme selector
The existing UI now has three selectable appearances:
- Cyber Original (default)
- Hybrid Blue (navy + electric blue / cyan)
- Hybrid Violet (midnight graphite + violet / cyan)

Theme choice is persisted in app-private SharedPreferences under `ossiytssh_preferences/app_theme`.
Keep these themes and the selector when continuing the project. The user requested two additional Hybrid themes; do not remove the original Cyber theme.
