---
title: Guide for AI agents
category: meta
status: active
audience: [ai-agent]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [agents, onboarding, rules]
related: [docs/index.md, docs/improvements.md, docs/hardware.md]
depends_on: []
reading_time: 3 min
---

# Guide for AI agents

## Purpose

Tell an AI agent that has been given this repository what it is, what to read, and the rules that keep a rebuild of this work safe and its results comparable.

---

## What this repository is

Research, not code. It documents how Omarchy's boot went from 35.3 s to 19.7 s (power button to a full desktop, typing included) on one laptop, and every change that did it. The source code of the test build (Desktop 31) isn't published; [docs/improvements.md](docs/improvements.md) describes each change well enough to rebuild it.

- **Omarchy version:** dev branch, commit `02e76235` (December 13, 2026). Release 4.6.1 sits on a separate release branch, so dev isn't "4.6.1 plus changes". Rebase every change onto the current code first.
- **Test machine:** ASUS GL752VW (2016): i7-6700HQ, 16 GB, 128 GB SATA SSD, Intel HD 530 + NVIDIA GTX 960M (hybrid), laptop screen + HDMI monitor.

## Reading order

1. [README.md](README.md): the result and every change in one page.
2. [docs/how-it-works.md](docs/how-it-works.md): the design most changes depend on.
3. [docs/improvements.md](docs/improvements.md): the change you want to rebuild. Read its **State** line: `laptop-tested`, `VM-tested` or `no gain`.
4. [docs/hardware.md](docs/hardware.md): whether the change applies to the user's machine.
5. [docs/investigation.md](docs/investigation.md) and [docs/timings.md](docs/timings.md): the evidence, by F-number and timing section.

## Rules

- **Check the user's hardware first.** Several changes are Intel-only, laptop-only or need drivers built into the kernel. If NVIDIA drives the screens, NVIDIA stays in the boot image.
- **Keep the security properties:**
  - the same disk-encryption cost as the user's install;
  - nothing personal ever written to the unencrypted partition;
  - no user session, Hyprland or shell before the password is accepted.
- **Dependencies:** most D changes, and B3, K5, U2, W2 and W3, assume the big idea (the system starts while the password is typed). The README's "Works on" column marks them. Without it, use the shell, Hyprland, kernel and other boot-image changes.
- **Measure carefully:** cold boots, the same boot path on both sides, at least two runs per claim (most of mine were single runs), log times over stopwatch times. VM times say nothing about hardware times.
- **Keep the user's system safe:** test on separate partitions, start test systems once through the firmware's one-time boot entry, and keep the user's install the default.
- **Security reports:** some weaknesses I found in Omarchy are being reported to its team privately. Don't guess at them in public.

## Change codes

D = design and splash, B = boot image, K = kernel and display, S = shell, Q = Quickshell's compiled-code cache, W = warm-up, U = logs, O = Omarchy helpers, A = changes tested on the installed Omarchy. Full list in [docs/index.md](docs/index.md#how-the-documents-are-written).

---

## Related Documents

- [Documentation index](docs/index.md) — every document and the reading order
- [Desktop 31 improvements](docs/improvements.md) — every change in detail
- [Hardware](docs/hardware.md) — which change helps which machine
