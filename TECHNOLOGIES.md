# X96 — Systems Engineering Workbench — technology and skills inventory

Based on inspected local source and dependency/build manifests, 2 December 2026. A configured dependency is not a claim of runtime validation or professional mastery.

## Technologies

- Python 3.10+, Bash/POSIX shell, GTK3/PyGObject, GLib, subprocess/threading, JSON, and SHA-256 manifests.
- ADB, scrcpy, polkit/pkexec, iproute2, coreutils, and pyamlboot-based USB recovery.
- Linux 4.9.113, ARM/ARM64 cross-compilation, GCC 15.2 in the recorded final build, kernel modules, U-Boot boot flows, and device-tree/build utilities.
- Device-specific register inspection, memory tests, boot traces, Android init/settings, and decoder/firmware investigations.
- unittest, mocks, virtual-display test support, Git, and a GitHub Actions configuration. Native ARM helpers and kernel/firmware payloads remain external/private inputs.

## Engineering skills represented

- Linux/Android troubleshooting and evidence-led failure investigation.
- Cross-compilation, kernel/module integration, boot-chain analysis, and recovery workflow design.
- CPU/GPU/DDR timing and stability investigation on a specific board.
- Desktop tooling, live process-output handling, privacy filtering, and process-lifecycle management.
- Tool curation, provenance tracking, mock tests, and clear separation of historical versus newly verified behavior.

Read the README validation section for the actual checks and limitations. Implementation source is not included in this showcase.
