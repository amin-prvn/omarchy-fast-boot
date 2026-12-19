---
title: TPM unlock explained
category: background
status: complete
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-05
updated: 2026-12-04
tags: [tpm, encryption, security]
related: [docs/how-it-works.md, proposals/README.md]
depends_on: []
reading_time: 4 min
---

# TPM unlock: what it is, why Windows uses it, why Omarchy doesn't

## Purpose

What TPM unlock is, why Windows uses it, and why Omarchy (and this project) does not.

## Table of Contents

- [What a TPM is](#what-a-tpm-is)
- [Today: the password is the key](#today-the-password-is-the-key)
- [With TPM unlock](#with-tpm-unlock)
- [Why Windows uses it](#why-windows-uses-it)
- [Why Omarchy doesn't (from Omarchy's code and docs; no statement from DHH found)](#why-omarchy-doesnt-from-omarchys-code-and-docs-no-statement-from-dhh-found)
- [What it would take here (only if the owner ever chooses it)](#what-it-would-take-here-only-if-the-owner-ever-chooses-it)

---
**Written:** 2026-12-05 ~00:45. Owner's question: "if TPM is the only way to start disk work during the
splash, explain it; why does Omarchy/DHH not use it but Windows does?" Not a plan: the owner's rule stands, TPM
(with a PIN) is the **last** option. Kept here for the video and for the decision.

## What a TPM is

A small security chip, or a part of the CPU's firmware, that stores a secret and only hands it back when the
boot looks exactly as it did when the secret was stored. While the computer starts, every stage (firmware, boot
loader, kernel, boot image) is "measured" (hashed) into the TPM's registers (PCRs). The secret is sealed to
those values. Change the boot loader or the kernel, and the TPM refuses.

This laptop has a TPM 2.0 (`/sys/class/tpm/tpm0`, ACPI id MSFT0101; on a 2016 Skylake laptop most likely
Intel's firmware TPM in the CPU (PTT), not checked). `bootctl status`: Secure Boot off (setup mode), measured
UKI yes, but "Loader reports active TPM2 PCR banks" is not met (Limine does not report them).

## Today: the password is the key

The disk is LUKS-encrypted. Its key is derived from your password (slow on purpose, ~2.1 s here, so guessing
is slow). Before Enter, nothing on the disk can be read, so nothing of the real system can start. One password
also logs you in (greetd autologin), so you type once.

## With TPM unlock

The disk key is sealed in the TPM. At boot the TPM releases it by itself if the boot is unchanged:
- **TPM only:** no typing at boot. The disk opens about as soon as the boot image runs; the system, NVIDIA,
  greetd all start during the splash. Then you need a **login screen** with your password (otherwise anyone who
  presses the power button gets your desktop). You still type, but now the system is already up while you type.
  That is the "do it in parallel" idea, for real.
- **TPM + PIN:** you type a PIN at the splash. The TPM checks it (and locks out after a few wrong tries, so the
  PIN does not need the slow key derivation). The disk still waits for your typing, so only the unlock time
  shrinks; nothing runs in parallel with typing.

Rough gain on this laptop (estimate, not measured): TPM only, roughly 3–5 s off "power → desktop, without
typing" (unlock ~2.1 s gone, system start hidden behind the splash/login screen); TPM + PIN, about 1.5–2 s
(the unlock). The TPM's own time to unseal must be measured (TPMs are slow chips; often 0.1–0.5 s).

## Why Windows uses it

- Windows 11 requires a TPM 2.0, and BitLocker / Device Encryption uses **TPM only** by default: the disk opens
  by itself, and Windows Hello / the login screen protects the session.
- Microsoft controls the whole chain: Secure Boot keys, a signed boot manager, PCR 7/11 policies, and the
  recovery key is saved to the Microsoft account. Updates that change the boot are planned around it.
- Microsoft's own guidance says TPM only is the convenience choice and recommends **TPM + PIN** where physical
  attacks matter ([BitLocker countermeasures](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/countermeasures)).
- Known weakness: on laptops with a separate TPM chip, the key travels over a wire and can be sniffed; in 2024
  Thomas Roth ("stacksmashing") read a BitLocker key in 43 s with a Raspberry Pi Pico
  ([Hackaday](https://hackaday.com/2024/02/06/beating-bitlocker-in-43-seconds),
  [Tom's Hardware](https://tomshardware.com/pc-components/cpus/youtuber-breaks-bitlocker-encryption-in-less-than-43-seconds-with-sub-dollar10-raspberry-pi-pico)).
  TPMs inside the CPU are not open to that sniffing.

## Why Omarchy doesn't (from Omarchy's code and docs; no statement from DHH found)

1. **Its stance in the manual.** The install guide says to turn off Secure Boot and/or TPM: "They're Microsoft
   security schemes meant for Windows and Microsoft-affiliated Linux distributions" (`manual/02-getting-started.md`).
   The security page puts "full-disk encryption is always on" first, so a lost laptop "can't lead to a
   security emergency" (`manual/48-security.md`). A password at boot does that without trusting a chip.
2. **The boot path can't do it today.** Omarchy's boot image uses the classic `encrypt` hook
   (`HOOKS=(… omarchy-splash … encrypt …)`), which takes only a password or a key file. TPM unlock needs the
   systemd-based boot image (`sd-encrypt`, `systemd-cryptenroll`). The splash and the snapshot-restore hooks
   are built around the current path, so this is a large change, not a setting.
3. **TPM unlock is only as safe as the measured chain, and that needs Secure Boot.** Omarchy's Secure Boot is
   new and opt-in, needs systemd-boot (this laptop uses Limine) and Omarchy-signed kernels.
4. **Rolling release.** The kernel and boot image change often. Every change alters the measured values, so
   the TPM refuses until the key is sealed again (or signed PCR policies are set up). Done wrong, users get a
   recovery prompt after updates.
5. **Known attacks on Linux TPM auto-unlock.** With a loose policy, someone with ~10 minutes of physical
   access can trick the boot into unlocking (a "filesystem confusion" attack, shown on Fedora and NixOS;
   [oddlama's write-up](https://inks.tedunangst.com/l/5169),
   [Fedora ticket](https://forge.fedoraproject.org/security/tickets/issues/7)). openSUSE's fix is TPM + PIN
   ([openSUSE](https://news.opensuse.org/2025/07/18/fde-rogue-devices/)).
6. **One password today does two jobs.** With TPM only, Omarchy would need a login screen with a password
   anyway (it has one: `default/splash/greeter`), so the user still types, just later.

Omarchy does have **Passwordless Login** (_Setup > Security_): a key file in the boot image, for servers or
agent machines; the manual warns the key then "travels with" the machine.

## What it would take here (only if the owner ever chooses it)

Secure Boot (Omarchy's opt-in, systemd-boot instead of Limine), the systemd-based boot image, the splash ported
to it, `systemd-cryptenroll --tpm2-device=auto --tpm2-with-pin=yes` (TPM + PIN), a recovery key kept safe.
Large, and every step touches the boot. Owner's rule: last option.

---

## Related Documents

- [How it works](how-it-works.md) — the encryption split and the boot, step by step
- [Proposals and reviews](../proposals/README.md) — every proposal, what each review fixed, the final decisions
- [Documentation index](index.md) — every document and the reading order
