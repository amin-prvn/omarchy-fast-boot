---
title: P06 · Disposable Omarchy VM
category: guide
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-14
tags: [guide, vm, testing]
related: [proposals/P06-astra-6.3/image/README.md, docs/how-i-did-it.md]
depends_on: []
reading_time: 8 min
---

# Test Astra in a disposable Omarchy VM

## Purpose

How the disposable test VM for Astra's design was built and used.

## Table of Contents

- [Scope and safeguards](#scope-and-safeguards)
- [Test record · 2026-12-13](#test-record--2026-12-13)
- [Pinned dev session trial · 2026-12-13](#pinned-dev-session-trial--2026-12-13)
- [Optional bounded public reads · December 14](#optional-bounded-public-reads--december-14)

---
Run from the project directory on the laptop, as your normal desktop user.

```bash
bash proposals/astra-6.3/vm/run.sh
```

The test uses the December 6 VM, including its **dummy password `omarchy`**. Never enter your actual password. Do not start the original VM at the same time. There is no need to reboot the laptop. Press Ctrl+Alt+G to release QEMU's input grab if needed. Close the QEMU window to discard guest changes. Use this guest only with test data.

1. Look for the Omarchy splash and password box. Leave it idle briefly. The desktop should stay hidden.
2. Enter the test password. Look in the launching terminal for `ASTRA home verified`. Check the shell, wallpaper, keyboard and terminal. Inside the VM run `findmnt -M /home` and check for opt4-data and /@home.
3. Close and reopen the VM. Enter an incorrect password. The terminal should report `ASTRA BLOCKED` and the desktop must stay inaccessible. This prototype requires closing and relaunching on failure. The progress animation can remain visible.
4. Record failures and screenshots separately. This launcher boots the kernel directly. Do not compare the wall time to a complete UEFI boot or the historical 17.8 seconds.

## Scope and safeguards

The window uses KVM, four virtual CPUs, 6 GiB RAM and accelerated virtio graphics. The headless smoke mode uses QEMU TCG and software graphics. No network, host shares, physical disks, sudo or EFI variable writes. The launcher extracts the known v5 kernel, command line and initramfs from the read-only original disk, checks pinned hashes and appends the VM-only files. QEMU writes to a new temporary qcow2 overlay. The public system and verity images are attached read-only. Scratch files go under /tmp and are removed on normal exit.

The guest boots a verified EROFS root under integrity lockdown. Public prefetch overlaps the prompt. A FIFO replaces the previous regular password file. The splash stop and greetd require the successful unlock service and a fresh home marker. The service checks the mapper, Btrfs subvolume, user directory owner and shell file before creating that marker. Login waits for these checks, so earlier performance figures do not transfer.

This is a functional prototype. It retains the dummy public home and the original guest's single-user autologin behind the gate. It has no production account authorization or verified firmware chain. It does not implement TPM enrollment, signed A/B updates, or secure hibernation. The separate [kernel experiment](../lab/results.md) explains the hibernation blocker. See the [host update checks](../preflight/README.md).

Run `python3 proposals/astra-6.3/vm/test-gate.py` for the isolated mock checks. No real device is required.

## Test record · 2026-12-13

* Correct dummy password reached the verified home. Hyprland drew the wallpaper and Super+Enter opened a terminal. Software rendering was extremely slow. Hyprland reported a Lua timeout at default/hypr/apps/games.lua line 8. The terminal also reported a Starship directory scan timeout and delayed, repeating keystrokes. A clean shell startup was not verified.
* Wrong dummy password triggered cryptsetup rejection and ASTRA BLOCKED. The splash remained visible. No home or desktop appeared.
* The seven isolated script tests and ShellCheck passed. Guest logs contain selected serial markers only. Both final guests used the same build and software emulation. KVM, GTK and GPU acceleration remain untested here. Do not treat this as approval for laptop deployment.

### Owner test and follow-up · 2026-12-13

The owner reported a functional desktop and rejection of an incorrect password. No timing or mount details were reported. These results apply to the build before the following hook revision.

BusyBox ash continued after a failed command inside a subshell on the left side of || despite set -e. The revised hook explicitly checks each operation before handing over to the guest system. `python3 proposals/astra-6.3/vm/test-hook.py` passed the normal path and all 11 injected failures with initcpio BusyBox ash. All seven unlock checks passed again.

A fresh TCG boot reached READY and ASTRA overlay installed after the change. The guest was stopped there. Full login and rejection were last observed on the previous build.

## Pinned dev session trial · 2026-12-13

From the project directory, with all earlier VMs closed, run

```bash
bash proposals/astra-6.3/vm/run.sh window session
```

Use only the guest password `omarchy`. The unqualified launcher still tests the December baseline. The optional session mode builds the reviewed 3f284359 snapshot with astra.patch in a temporary directory, using the local rehearsal objects. It brings the updated bin, default/hypr and shell directories into the guest as read-only bind mounts only after verifying the private home. The new user units and login-session entry point are installed in the disposable guest. The wrapper selects the guest's Omarchy directory. The old guest PAM stack, kernel, splash and installed packages remain. No host configuration, guest package updates or migrations are performed. The mode cannot validate a native splash upgrade or full UEFI timing.

Check for ASTRA systemd session selected, ASTRA home verified, ASTRA compositor started and ASTRA reveal done. Independently check for a visible wallpaper and bar and open a terminal via Super+Enter. In the guest, `systemctl --user is-active omarchy-hyprland.service` should report active. Report any black screen, config errors or missing markers. Close the window to discard the overlay. A wrong password should prevent the dev desktop from mounting. Restart the guest to retry.

The separate dev option keeps the old UWSM startup with newer desktop files for comparison. In a software-emulated trial it passed the mount gate but the screen was still black when stopped. Use session for the paired systemd version. Headless smoke session requests a longer compositor startup timeout and readiness loop for software emulation. The window uses upstream defaults. Test scripts test-gate.py, test-hook.py and test-port.py use simulated operations.

Update findings and host precautions

### Software-emulated session result · 2026-12-13

Guest 9 serial events show successful unlock, read-only desktop staging, systemd startup and reveal. The screen after the reveal event still showed the splash. A black interval followed, then Super+Enter opened a terminal with the bar and wallpaper visible. Starship reported a scan timeout and the guest reported a snapshot subvolume warning. The guest uses a temporary root and cannot validate the host's snapshot recovery. This is a functional result only. Software rendering was very slow. The TCG timeout override was mode 0600 in this run and may have been ignored by the user manager. It is now 0644. The window option never installs that override. The new session mode still needs a hardware-accelerated check and a wrong-password trial.

### Owner confirmation · 2026-12-13

The owner reported a functional session desktop, three identical snapshot messages after login and ASTRA BLOCKED on an incorrect password. The prompt felt quicker. No elapsed time was recorded. This supersedes the pending window checks above.

### Measure the password prompt

With AC connected and the test VM closed, run from the project directory

```bash
python3 proposals/astra-6.3/vm/prompt.py
```

Leave the eight windows alone. Four pairs alternate the order of the original Astra launcher and the pinned session variant. Each guest is stopped at the first exact READY line or after a timeout. The code sends no keys. The clock starts immediately before QEMU process creation, after extracting and preparing the boot files. Both modes use KVM, the same display parameters and direct kernel boot. The vm-serial-marks hook polls /run/omarchy-splash/ready every 10 ms and writes READY to the serial port. This is a proxy for prompt readiness. It cannot certify first display scanout or keyboard responsiveness. It excludes firmware, Limine, typing, unlock and desktop startup. Treat the results separately from the historical 17.76 seconds. A negative paired difference means the session variant reached the marker sooner.

The local test-prompt.py fixture substitutes a fake QEMU binary and checks both launch paths, split serial lines, timeout, early exit and temporary directory removal. It produces no KVM measurement.

### Snapshot notifications · 2026-12-13

The EROFS image contains two saved December 6 notices in the public dummy home. The encrypted guest home overlays it at /home, so that count alone did not explain the owner's report. Guest 10 counted three matching rows in the mounted home before login. Omarchy's notifications Service.qml restores the entries in ~/.local/state/omarchy/notifications/live.json on shell startup. Each fresh qcow2 overlay inherited them.

Session mode now runs saved-notices.py as guest UID 1000 after home verification and before greetd. Only the exact limine-snapper-notify message from December 6 UTC is removed. It leaves history, other apps, later warnings and snapshot services alone. Cleanup failure prints a diagnostic and does not change the unlock decision. The disposable VM still has an EROFS plus RAM overlay system root. Guest snapshot recovery remains untested. This change cannot repair or assess the physical laptop's Btrfs subvolumes.

Guest 10 serial record and desktop screenshot confirm that the software-emulated session reached the wallpaper, bar and dock without the three alerts visible.

## Optional bounded public reads · December 14

From the project directory, run `bash proposals/astra-6.3/vm/run.sh window warm` for the pinned session with a single reader instead of v5's four cat workers. Use only the disposable guest password above. Existing session and original options are unchanged. The helper uses a fixed v5 public file list, rejects symlinks, skips absent files, and checks 64 MiB, one second and a stop marker between reads. An outstanding read can finish after the deadline. The unlock wrapper sets the marker when the password FIFO is detected. No part of the gate waits for the reader. A serial line records count, bytes and stop reason. Use `python3 proposals/astra-6.3/vm/test-warm.py` for isolated limits and path tests. See [the laptop budget](../target-19.md).

Correct dummy password reached verified home, shell load and reveal markers. The last sampled guest frame still showed the logo. The automated test stopped three seconds after the reveal marker. It did not establish usable desktop or wallpaper time. The guest also reported TSC clock instability. Incorrect password stopped at ASTRA BLOCKED without home or compositor markers. Both TCG runs hit the reader deadline on the second file. These tests cover the gate and startup sequence only.

---

## Related Documents

- [P06 · Package image test](../image/README.md) — How Astra built and tested the verified read-only system image (EROFS + dm-verity) in a VM
- [How I did it](../../../docs/how-i-did-it.md) — the laptop, the partitions, the test method
- [Documentation index](../../../docs/index.md) — every document and the reading order
