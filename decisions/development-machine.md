# Development machine: everything runs inside WSL2

Decided between 2026-12-02 and 2026-12-05 (gtfs-platform/mobile#6). Concerns every repository worked on locally.

## Decision

The platform is developed on one Windows 11 machine (31 GB of memory, 16 threads), inside WSL2. Backend, mobile build, Android SDK and emulator all live on the Linux side.

- **WSL limits** (`.wslconfig`): 16 GB of memory, 8 processors, 8 GB of swap.
- **Android SDK inside WSL** (`~/Android/Sdk`, Linux packages), installed and driven with Android CLI; usage metrics are off (`--no-metrics` in `~/.androidrc`).
- **The emulator runs inside WSL, without a window**, on KVM. The agent starts and stops it on its own; there is one `adb` server.
- **One JDK, 25, for every repository.** The Android build compiles to Java 17 bytecode.
- **Build limits are in the repository, not in the machine:** `mobile/gradle.properties` caps the Gradle daemon at 3 GB and the Kotlin daemon at 2 GB. Nothing is tuned for more than 8 processors.
- **No separate Linux users per agent.** Parallel work is separated by git worktrees, resources by the Gradle limits.

## Why

- 16 GB is what the usual full loop needs: the backend running with its database (2 to 3 GB), a mobile build with lint, Robolectric and screenshot tests (5 to 7 GB), the emulator (3 to 5 GB), the system and the agent sessions (about 2 GB). The limit is a ceiling, not a reservation; the host keeps the rest.
- 8 of the 16 threads, so half of the processor always stays with Windows for whatever runs next to a build.
- An emulator inside WSL can be started by the agent without the user and shares one `adb` with the build. On the Windows side it would need the user, or `adb` over the network.
- Separate Linux users do not isolate memory (it is one virtual machine) and would duplicate the Claude config, the SSH keys, commit signing and the Gradle cache.
- Limits in `gradle.properties` travel with the repository and hold for every session and worktree; two builds at once cannot take everything.

## Measured on 2026-12-05

- The emulator (`medium_phone`, API 36, 2 GB of guest memory) boots headless in about 38 seconds and holds 3.4 GB right after the start. Rendering is software (SwiftShader): WSL gives the emulator no GPU. It is enough for running the app, screenshots and reading the layout.
- With the backend and its database running, the emulator started, and the mobile Gradle daemon (3.3 GB) and Kotlin daemon (1.8 GB) left idle after a build, 11 of the 16 GB were in use.
- `./gradlew check` in `mobile` (lint, ktlint, tests, screenshots) passes inside the limits; on GitHub's runner it takes about three minutes.
- Android Gradle Plugin 9.5, Robolectric and Roborazzi run on JDK 25; JDK 21 was not needed.
- Android CLI honours `--no-metrics` from `~/.androidrc`: with the flag nothing is written to its metrics spool, without it every command records one event.
- Rendering a Compose preview with `android preview render` works under WSL and takes about five seconds, without an emulator.

## Rejected

- **An emulator or a phone on the Windows side, over `adb`:** kept as the fallback if the emulator inside WSL proves too slow; so far it has not.
- **12 processors for WSL:** tried for a day, lowered to 8 so Windows stays usable during a build.
- **The Android SDK on the Windows side, used from WSL:** Linux builds need Linux binaries (`aapt2`, `adb`, the emulator), and crossing the file-system boundary is slow.
- **A second JDK for Android:** nothing needed it.

## Not verified

- Two mobile builds and the emulator at once: by the estimate above there is almost no margin left.
- How much slower builds are with 8 processors than with 12.
- Animations and anything GPU-heavy on the software-rendered emulator.
- An IDE: whether Android Studio on Windows works with a project inside WSL; Android Studio for Linux through WSLg is the alternative.
