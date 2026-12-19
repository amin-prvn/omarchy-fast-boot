---
title: P06 revision 2 · combined laptop trial
category: proposal
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-14
updated: 2026-12-14
tags: [proposal, astra, desktop-9]
related: [proposals/P06-astra-6.3/proposal.md, proposals/P06-astra-6.3/target-19.md]
depends_on: []
reading_time: 2 min
---

# Combined laptop trial · Astra 6.3 revision 2

## Purpose

What Desktop 9 took from Design 2, Neon, Fable and Astra's own proposal, and what was still missing.

---
December 14, 2026 · Desktop 9 · hardware test pending. Preserve [Desktop 7 and 8 measurements](../../docs/timings.md#j-desktop-7-with-hdmi--2026-12-14). The 21.11 s phone result and Desktop 8's 11.95 s kernel uptime have different starting points.

| Input | What the trial keeps or adds | Remaining work |
|---|---|---|
| [Design 2](../P04-boot-while-typing.md) and F60–63 | Early prompt, public system before unlock, file reads during typing, parallel Intel module insertion and storage setup, early device discovery. Keep the terminal in control of input throughout typing. | The VM launched the session at Enter alongside unlock. It used a dummy home copy. Desktop 9 still waits for verified home before launching the personal compositor. The splash, continuous display handoff and full session services remain missing. |
| [Neon](../P05-neon/astra-review-2026-12-13.md) | Slot A verified EROFS, RAM state, private LUKS home, separate ESP, reserved B. Check free space before staging a new EFI image. | B is empty. No signed slot activation, TPM enrollment, authenticated hybrid resume or update rollback system. |
| [Fable](../R01-fable-5.2/astra-review-2026-12-13.md) | Separate edition, integrity lockdown, no resume, one-use boot selection, post-reveal readiness probe. | BootNext returns to the original default. No persistent boot counting or promotion. Full UKI trust, recovery and key policy still require separate validation. |
| [Astra](proposal.md) | Offscreen public Quickshell and configuration check, Mesa, Qt, fonts and LLVM reads, additional display dependencies capped at 8 MiB, private test session only after home checks. | No PAM account authorization or Secure Boot. Use disposable credentials. A successful IPC check does not prove physical input, so open a terminal after reveal. |

The old scope in §3 of Design 2 describes an earlier approach. The measured winner in §0 showed a prompt first, then began interactive graphics after Enter. F61 found worse results from waiting for Hyprland to draw the prompt or switching displays mid-typing. F63 found contention during unlock. Preserve password cost and keep user processes out of the public preparation service. The VM's 599 MiB read list targeted a different image and delayed initialization. Use the small image-specific reads here. Preloading is still static. Adaptive byte ranges and settings signing are pending.

Desktop 9 compresses the initramfs more tightly, waits for Intel insertion before handoff, and joins device discovery before seat allocation. It retains the default boot selection and the prior EFI files. Compare init, intel-start, verity-mounted, intel-joined, prompt, udev-settled, unlocked, devices-joined, compositor-launch, client, reveal-done and session-responsive. Concurrent events can be interleaved. Check the sampler PID against process start ticks. Measure power-on to usable desktop with HDMI and normal typing. Compare to Desktop 7 under matched conditions before attributing any gain. This combined build cannot isolate individual changes.

---

## Related Documents

- [P06 · Astra 6.3: verified Omarchy with an early password prompt](proposal.md) — Neon's split (verified public system, encrypted personal data) combined with Design 2's early password prompt
- [P06 · First laptop target: 17–19 seconds](target-19.md) — The time budget and experiments for the first laptop target of 19 s including typing
- [Documentation index](../../docs/index.md) — every document and the reading order
