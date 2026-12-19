---
title: P06 · Package image test
category: evidence
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-14
updated: 2026-12-15
tags: [evidence, astra, erofs]
related: [proposals/P06-astra-6.3/proposal.md, proposals/P06-astra-6.3/vm/README.md]
depends_on: []
reading_time: 5 min
---

# Astra package image · December 14

## Purpose

How Astra built and tested the verified read-only system image (EROFS + dm-verity) in a VM.

## Table of Contents

- [System service and encrypted home trial](#system-service-and-encrypted-home-trial)
- [Prompt and graphical session trial](#prompt-and-graphical-session-trial)
- [Desktop 30 shell checks](#desktop-30-shell-checks)

---
Disposable package and service tests only. Do not install or use for credentials.

Run from the project directory as the normal user. The builder creates a new trial directory and prints its path. To repeat only the VM checks, use the existing trial as shown.

```bash
python3 -I proposals/astra-6.3/image/build.py
bash proposals/astra-6.3/image/check.sh artifacts/astra/trial-vv1h3oaq
```

Measured manifest and guest serial log.

The curated package set covers Intel graphics and an Omarchy desktop subset. It omits NVIDIA and the full application set. The builder reads packaged /usr files against the installed pacman mtree hashes, excluding /usr/local, and streams a tar archive to mkfs.erofs. Six unreadable files totaling 500,216 bytes are listed in the report. The count of entries includes omissions. Ownership, file capabilities, extended attributes and privileged mode bits are not preserved. No personal home, live /etc or /var is copied.

The local manifest and digest share a trust boundary with the build. They establish consistency only. For deployment obtain independently authenticated packages, preserve required metadata and replace unsigned test inputs with an authenticated boot path.

The host decompressed the image with fsck.erofs and checked the full SHA-512 tree with veritysetup. The guest uses a separate test initramfs and direct kernel boot under TCG. PID 1 mounts the verified payload read-only, reads shell.qml and runs the image loader with --list inside a chroot. This checks ELF dependencies only. The default check stops before systemd. The second boot substitutes a zero digest and must fail before reading the shell. No virtual disk with a personal installation, network interface or writable guest drive is attached.

## System service and encrypted home trial

Run the harness as an ordinary user from the project root. Only check.sh is a host entry point for these tests. The guest script gate.sh creates a test filesystem inside QEMU and powers the guest off.

```bash
bash proposals/astra-6.3/image/check.sh artifacts/astra/trial-vv1h3oaq system
```

The same initramfs code verifies the OS and binds its read-only /usr into a RAM root. The packaged systemd runs as PID 1 with synthetic /etc, generators disabled and a minimal test target. An unprivileged service reads the 15 files from the desktop warm-up trial before the private data service starts. This tests ordering. The service must finish before the unlock attempt, so this run cannot establish an overlap or speedup.

Three separate boots share a disposable 64 MiB image in the temporary directory. Only the first boot has write access. It creates a LUKS2 container with an ext4 filesystem and a private dummy home. The wrong-key boot must get cryptsetup exit status 2 and find no second mapping or private marker. The correct-key boot opens and mounts the image read-only and runs a shell as UID 1000 to read the marker. The harness removes the image on exit.

The scripted dummy key and low PBKDF2 iteration count are fixture data only. Never reuse them. This exercise has no interactive prompt, PAM login, desktop session, authenticated boot chain or real user secrets. The host's password policy and disks are outside this test.

Selected serial output from the three boots.

## Prompt and graphical session trial

From the project directory, run the following command as the desktop user. The driver supplies disposable input automatically. Never type a personal password into this test.

```bash
bash proposals/astra-6.3/image/check.sh artifacts/astra/trial-vv1h3oaq interactive
```

The first boot makes a disposable encrypted home. The following three boots attach it read-only. Each enables a serial prompt with echo off, starts the same public service asynchronously and waits for input. The Python driver waits for service completion before sending a wrong answer, an empty line to cancel, or the correct dummy answer. It checks the serial event order. This models a user pausing at the prompt. It does not measure typical typing or prove that parallel I/O always helps.

The two negative tests require shutdown without any session or home success marker. The positive test checks the mounted directory and a private file as UID 1000 before starting the graphics stack. It uses a virtual GPU, software rendering, a minimal Lua configuration, seatd, a session bus and the packaged Omarchy shell. The harness requires an active output, a Foot terminal that reads the same private marker, and a true shell desktopReady response.

All graphics configuration is temporary. There is no physical display check, native splash, PAM account login, Secure Boot, hibernation, or production password handling. The disposable fixture key is known to the harness. A desktop readiness check alone cannot establish that the real wallpaper or all plugins are working.

The guest uses the shell's local socket protocol from the packaged omarchy-shell command. Only a complete affirmative reply passes. The helper does not infer readiness from startup log text. After readiness, the guest stops UID 1000 processes, unmounts the dummy home and closes the mapping. The serial harness checks for guest disk errors and a close marker before passing the graphical trial. Run `python3 -I proposals/astra-6.3/image/test-driver.py` for offline checks of event ordering, input handling and incomplete socket replies.

The test does not start the full system bus or a logind session. Polkit registration, PipeWire, network, Bluetooth and power management integrations are unavailable in this target. It also lacks a tested pointer and keyboard path. Only run check.sh on the host. The scripts it packages for the guest assume a disposable VM.

Final interactive trial log with terminal control sequences removed.

## Desktop 30 shell checks

From the project directory, run these checks as the normal user. Run the two VM tests one at a time.

```bash
bash proposals/astra-6.3/laptop/test-watcher.sh
bash proposals/astra-6.3/image/check.sh artifacts/astra/trial-vv1h3oaq shell 30
bash proposals/astra-6.3/image/check.sh artifacts/astra/trial-vv1h3oaq shell 30 fade
```

The first check extracts the packaged registry and substitutes a temporary home. It tests the watcher during a normal fade, a skipped fade and the original fallback timer. Each case must observe one watcher start, another scan and a directory event. A separate queue test runs the generated widget functions with a simulated sequence of changes.

Both VM checks verify the registered EFI hash and kernel, then extract the test userland into a temporary initramfs. Each guest uses the packaged QML overrides, a disposable RAM home, software rendering, a virtual GPU and a second headless Hyprland output. Only the OS image and its verity tree are attached, both read-only. The guest waits for the warmup and uses longer service and probe timeouts under software emulation. The system has no network or audio session. The host checks for the warmup, a single watcher start, 17 widget hosts on each output, Foot, shell confirmation and the session response.

The default VM run keeps the laptop's two QML timeouts. Emulation can take long enough to trigger the 1.5 s watcher fallback and the 10 s startup cover fallback. The `fade` run extends both deadlines to 120 s in guest RAM, then requires a reveal start, watcher startup between media readiness and release, and a subsequent scan that finishes. The EFI stays unchanged.

This is a functional check. Use the laptop to measure time, observe when the widgets and HDMI are visible, and test keyboard response. The VM bypasses the firmware, graphical unlock and laptop display handoff.

---

## Related Documents

- [P06 · Astra 6.3: verified Omarchy with an early password prompt](../proposal.md) — Neon's split (verified public system, encrypted personal data) combined with Design 2's early password prompt
- [P06 · Disposable Omarchy VM](../vm/README.md) — How the disposable test VM for Astra's design was built and used
- [Documentation index](../../../docs/index.md) — every document and the reading order
