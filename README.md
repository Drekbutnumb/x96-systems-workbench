<div align="center">

# X96 - Systems Engineering Workbench

### A TV-box engineering project, from diagnosis to custom kernel recovery.

**X96 Control desktop · Curated tooling · Kernel investigation · Evidence-led troubleshooting**

Created by **Drekbutnumb** for an X96 Mini+ running a custom Linux kernel beneath Android.

![Host](https://img.shields.io/badge/Host-Linux-334155?logo=linux&logoColor=white)
![Language](https://img.shields.io/badge/Language-Python_%2B_Shell-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-GTK3-4A86CF?logo=gtk&logoColor=white)
![Target](https://img.shields.io/badge/Target-X96_Mini%2B-CA8A04)
![Collection](https://img.shields.io/badge/Curated_tools-54-15803D)
![Repository](https://img.shields.io/badge/Repository-Public_showcase-7C3AED)

[Project](#the-project) · [Engineering scope](#engineering-scope) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Validation](#validation) · [Rights](#rights-and-access)

</div>

![X96 Control rescue ladder and live output area](docs/screenshots/rescue.png)

<p align="center"><em>The original X96 Control interface: recovery steps, tool status, and live output.</em></p>

---

## The project

X96 Workbench brings together the work developed while debugging, rebuilding, tuning, and recovering an X96 Mini+ Android TV box.

The project grew from individual experiments into a structured engineering collection: a GTK desktop interface, 54 curated scripts across 14 groups, recorded recovery procedures, and a review of the assumptions connecting the hardware, boot chain, kernel, drivers, and Android userspace.

This repository is a **portfolio showcase**. It presents the work, interface, architecture, and verification scope. **The implementation remains private.** Application source, shell tools, binaries, private backups, raw logs, firmware, and device-specific secrets are not included.

### What makes the work substantial

- **Kernel bring-up:** working across a vendor-era 32-bit kernel and a custom 64-bit kernel, with matching modules and firmware.
- **Hardware investigation:** distinguishing reported clocks from observed register behavior, diagnosing memory faults, and recording experimental conditions.
- **Recovery engineering:** maintaining a route from Android-level access to startup interception and USB loader recovery.
- **Operational tooling:** streamed progress, system checks, boot diaries, black-box capture, and benchmark orchestration.
- **Consolidation:** selecting canonical tools by operational history and dependency, rather than keeping every numbered revision as a current option.

## Engineering scope

| Area | Project work |
| :--- | :--- |
| **Hardware diagnostics** | Device inventory, kernel identification, memory-controller readings, clocks, boot timing, and failure capture. |
| **Kernel development** | Build recipes, source-fix stages, module matching, front-panel work, 64-bit adaptation, and image packaging. |
| **Boot workflows** | One-shot trials, internal-storage boot experiments, loader operations, and recorded fallback paths. |
| **CPU/GPU/RAM experiments** | Clock and bus investigations, memory timing and margin sweeps, retention tests, and combined workloads. |
| **Recovery** | Incident-specific startup repair, USB loader interception, and boot-critical backup workflows. |
| **Media and Android** | Decoder/firmware pairing, video-path diagnosis, display-plane configuration, and selected system adjustments. |
| **Desktop interface** | Connection, status, actions, rescue ladder, diagnostics, backup, guide, and live output. |

### Device context

The recorded target is an **Amlogic GXL/S905W, p281 board, 2 GB DDR3, 16 GB eMMC** X96 Mini+, running rooted Android 9 SlimBOX with 32-bit userspace.

The latest project records describe a custom **Linux 4.9.113 #14** built with **GCC 15.2**, a 1560 MHz CPU setting, RAM setting 1200, and an internal-storage kernel boot route. These are historical observations for the creator’s device, not recommended settings or a compatibility guarantee for another unit. Earlier RAM experiments include corruption and failed boots.

## X96 Control

The desktop wraps a deliberately small set of tools rather than exposing every experiment as a button.

| Page | Purpose |
| :--- | :--- |
| **Connect** | Ordered discovery using USB ADB, saved endpoints, neighbor hints, and authorized local-network discovery. |
| **Status** | Kernel identity, clock information, temperature, memory, selected settings, and startup observations. |
| **Actions** | Restart, pointer settings, screen mirroring, selected Android settings, and an identified experimental fan workflow. |
| **Rescue ladder** | Choose a recovery route according to the access still available. |
| **Diagnostics** | System checks, boot timelines, startup stalls, USB observations, and filtered logs. |
| **Backup** | Run the recorded boot-area backup process and inspect locally available backup sets. |
| **Guide** | Keep boot-chain knowledge, incident history, and procedure limits beside the tools. |

The updated desktop uses explicit connection initiation, a supported-board check, positive kernel classification, unknown states for missing sensors, and filtering of both partial and completed sensitive output. It does not provide CPU or RAM tuning buttons.

## Screenshots

Screenshots were supplied by the creator on **2 December 2026**. They show the original interface **before consolidation, with no box connected**. They are interface evidence, not proof of a completed live recovery. The implementation review is described under Validation.

<details>
<summary><strong>Connection and actions</strong></summary>

<table>
<tr><td width="50%"><img src="docs/screenshots/connect.png" alt="X96 Control connection discovery and live progress" width="100%"></td><td width="50%"><img src="docs/screenshots/actions.png" alt="X96 Control actions and experimental fan-heartbeat controls" width="100%"></td></tr>
<tr><td><strong>Connect.</strong> Discovery order and diagnostic progress stay visible.</td><td><strong>Actions.</strong> A focused operation set with experimental work identified.</td></tr>
</table>

</details>

<details>
<summary><strong>Diagnostics and backup</strong></summary>

<table>
<tr><td width="50%"><img src="docs/screenshots/diagnostics.png" alt="System, boot, USB, and log diagnostics in X96 Control" width="100%"></td><td width="50%"><img src="docs/screenshots/backup.png" alt="Boot-area backup workflow in X96 Control" width="100%"></td></tr>
<tr><td><strong>Diagnostics.</strong> Focused checks and a shared live output pane.</td><td><strong>Backup.</strong> Boot-critical backup support, kept separate from a full Android image.</td></tr>
</table>

</details>

<details>
<summary><strong>Embedded operator guide</strong></summary>

![Original X96 Control guide with boot-chain and recovery notes](docs/screenshots/guide.png)

</details>

## Architecture

```mermaid
flowchart TD
    GUI[X96 Control desktop] --> ALLOW[Small action allowlist]
    CLI[Private CLI and tool catalog] --> WORKSPACE[Verified private working copies]
    ALLOW --> WORKSPACE
    TOOLS[Grouped canonical tool sources] --> WORKSPACE
    WORKSPACE --> ADB[ADB and device-side operations]
    WORKSPACE --> USB[USB recovery transport]
    WORKSPACE --> BUILD[Kernel work tree and build prerequisites]
    GUI --> OUTPUT[Live output and process tracking]
    WORKSPACE --> RECORDS[Private logs, artifacts, and backups]
```

The full private project maintains one canonical copy per selected script. Source fingerprints detect unexpected changes. A compatibility workspace adapts the original flat Downloads layout to the grouped project while retaining cross-tool calls.

Firmware, partition dumps, native ARM helpers, kernel trees, and device secrets are treated as separate private or third-party inputs. BoxLab, a broader phase-one workbench project, is kept separate rather than represented as completed X96 Control functionality.

## Troubleshooting approach

1. **Identify the actual state.** Distinguish the kernel, board, boot route, and clock evidence from names and assumptions.
2. **Capture the failure.** Correlate crash records, boot progress, memory observations, and media-driver behavior.
3. **Change one variable.** Separate clock, timing, firmware, and Android startup experiments.
4. **Keep recovery visible.** Record which access route works and what each recovery procedure actually restores.
5. **Separate proof from a lead.** Historical success, mock tests, interface screenshots, and physical measurements are different kinds of evidence.

## Validation

**Creator-reported physical validation:** the creator has tested and proven the X96 work on the target device outside the consolidation session and Git history. That device testing is part of the project's development record; detailed per-procedure logs and measurements are not included in this showcase. The table below records the narrower consolidation checks and does not describe all testing performed during development.



Recorded during consolidation on **2 December 2026**:

| Check | Result |
| :--- | :--- |
| Canonical tools | 54 unique selected scripts in 14 groups |
| Shell syntax | Canonical and staged copies passed Bash parsing |
| Core checks | 12 tests passed |
| Headless application-method checks | 13 tests passed |
| GTK interface checks | 12 skipped because the review workspace could not initialize a GTK3 display |
| Physical device procedures | Not executed during this consolidation |

The application source was reviewed in full and compared with the installed copy. Review-driven improvements addressed output privacy, sensor unknown states, positive identity checks, serial handling, shell validation, workspace integration, and process tracking.

[Read the validation scope](docs/VALIDATION.md). These results do not establish universal board compatibility, stable overclock settings, firmware authenticity, or successful recovery on another device.

## Local use

This checkout contains portfolio documentation and screenshots, not the private application, device scripts, firmware, or dependencies. Clone it to read the files locally; there is no application install command or `.env` requirement in this public repository.

```bash
git clone https://github.com/Drekbutnumb/x96-systems-workbench.git
cd x96-systems-workbench
```

Future documentation can add sanitized device-validation records while keeping the implementation and raw device data private.

## Project boundaries

- Device-specific tooling is not a universal TV-box flasher.
- Boot-critical backup sets are not complete Android filesystem backups.
- A host-side Stop request does not guarantee termination of a detached Android job.
- Sensitive-output filtering is best-effort; raw records remain private.
- Historical labels refer to the creator’s recorded setup, not certification.
- Third-party firmware and kernel licensing are separate from ownership of original project material.

## Technologies

- Python 3.10+, Bash/POSIX shell, GTK3/PyGObject, GLib, subprocess/threading, JSON, and SHA-256 manifests.
- ADB, scrcpy, polkit/pkexec, iproute2, coreutils, and pyamlboot-based USB recovery.
- Linux 4.9.113, ARM/ARM64 cross-compilation, GCC 15.2 in the recorded final build, kernel modules, U-Boot boot flows, and device-tree/build utilities.
- Device-specific register inspection, memory tests, boot traces, Android init/settings, and decoder/firmware investigations.
- unittest, mocks, virtual-display test support, Git, and a GitHub Actions configuration. Native ARM helpers and kernel/firmware payloads remain external/private inputs.

## Engineering skills

- Linux/Android troubleshooting and evidence-led failure investigation.
- Cross-compilation, kernel/module integration, boot-chain analysis, and recovery workflow design.
- CPU/GPU/DDR timing and stability investigation on a specific board.
- Desktop tooling, live process-output handling, privacy filtering, and process-lifecycle management.
- Tool curation, provenance tracking, mock tests, and clear separation of historical versus newly verified behavior.

## Rights and access

**This public repository intentionally excludes the implementation.** Contact the project owner through the GitHub profile for project enquiries.

Original material is attributed to **Drekbutnumb**. No general open-source reuse license is granted. Public files can still be viewed and copied, and GitHub permits viewing and forking through its service. Third-party rights and applicable legal exceptions remain unaffected.

[Rights notice](RIGHTS.md) · [GitHub licensing documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)

---

<div align="center">

**X96 Workbench · Diagnose with evidence. Keep recovery in view.**

</div>
