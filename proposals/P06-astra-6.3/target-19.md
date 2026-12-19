---
title: P06 · First laptop target: 17–19 seconds
category: plan
status: historical
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-14
updated: 2026-12-14
tags: [plan, astra, budget]
related: [proposals/P06-astra-6.3/revision-2.md, docs/timings.md]
depends_on: []
reading_time: 3 min
---

# First laptop target · 17–19 seconds

## Purpose

The time budget and experiments for the first laptop target of 19 s including typing.

## Table of Contents

- [Hardware budget](#hardware-budget)
- [Experiments](#experiments)
- [One-boot laptop procedure](#one-boot-laptop-procedure)
- [December 14, 10:15 result](#december-14-1015-result)

---
December 14, 2026. Start with **19 seconds from power-on to wallpaper including normal password entry**. Also check that an authenticated terminal opens and reads the intended home. A visible wallpaper alone does not establish a usable session. Report typing separately. Keep the 13–15 s target for later. Do not rank virtual and physical machines together.

## Hardware budget

The 09:19 boot took 26.78 s including ~1.96 s of typing. The target requires **7.78 s** off that run. Firmware and loader took 8.42 s and the password box appeared at 14.14 s. At the same prompt time, 2 s typing and ~2.1 s unlock would leave 0.76 s for everything else at 19 s. The present root-to-wallpaper interval alone is 8.60 s. Improving the prompt and starting public work earlier both matter.

| Example budget at 19 s | Seconds | Evidence |
|---|---:|---|
| Firmware and loader | 8.42 | Observed 09:19 |
| Kernel to prompt | 3.00 | Target, 2.69 s faster than observed |
| Typing | 2.00 | Comparison assumption |
| Unlock | 2.10 | Estimate, must measure under contention |
| Remaining authenticated work | 3.48 | Allowance, not a prediction |

Public initialization must overlap the prompt and unlock for this example to work. A slower unlock reduces the remaining allowance. F63 measured unlock contention. Do not lower password cost or start the user's compositor before authorization. The 17.76 s VM used a different prompt, firmware, login gate and storage. No laptop speed claim follows from it.

## Experiments

1. **One boot on the current laptop.** Test only the effect of reading 15 installed desktop binaries and libraries during system initialization. The encrypted root makes these files available only *after* unlock. No new boot entry or persistent login change. This isolates a component of Design 2. Do not expect this alone to recover 7.78 seconds.
2. **Disposable guest.** Use the same component order on the verified root before private unlock. The optional warm mode keeps the stricter Astra gate. Check success and rejection. The existing dummy home and lack of production account authorization still preclude deployment.
3. **Earlier prompt.** Work against the native splash and current kernel. Compare the first display commit and the earlier A21 evidence before rebuilding anything. The old module targeted a different kernel. Keep a working fallback and test the actual recovery route first.
4. **Combine only validated changes.** A physical pre-unlock trial needs a separately verified public system image, authenticated boot chain, isolated credentials, tested recovery and an independent test disk or equivalent disposable target. Preserve the current laptop root. Keep hibernation out of this phase.

## One-boot laptop procedure

In the project directory, on AC with both monitors connected, run `bash scripts/desktop-warm/run.sh arm` as the desktop user. The script checks the pinned unit and installed files, verifies systemd syntax, reloads Hyprland and restarts the shell through the normal preflight. It installs and enables the unit only after those checks pass. If any step fails stay logged in. Use `bash scripts/desktop-warm/run.sh off` to cancel an installed test before reboot.

After both PASS messages, reboot normally. Type normally with no extra pause. Note phone time to wallpaper and terminal responsiveness. Run `bash scripts/desktop-warm/run.sh report` to show the service result, remove the trial and print the latest two boot rows. Compare with 09:19 and 00:25, excluding deliberate prompt waits and the failed heavy trace. Repeat only if promising. One trial can reveal breakage or a large regression. Establish a repeatable gain with alternating controls before keeping it.

The unit runs one low-priority unprivileged head process with output discarded. The 15 pinned files total 59,460,496 bytes on this installation. The unit has a one-second runtime limit and no ordering dependency from greetd or Hyprland. The scheduler may ignore I/O priority. Reads can compete with startup. The used marker prevents another run after it is created. If the marker cannot be created the service may retry at the next boot. Remove it with off. No login, kernel, partition or boot image changes.

## December 14, 10:15 result

The one-boot laptop trial completed and removed the reader. Root to reveal was 8.62 s versus 8.60 s at 09:19. Leave this variant off. See F80. The next check is the exact current kernel recipe via `python3 proposals/astra-6.3/kernel/recipe.py`. It saves a matching recipe as text only and performs no install.

---

## Related Documents

- [P06 revision 2 · combined laptop trial](revision-2.md) — What Desktop 9 took from Design 2, Neon, Fable and Astra's own proposal, and what was still missing
- [Boot timings](../../docs/timings.md) — Every measured boot, stage by stage: one table per test series, from the stock baseline to Desktop 31 0.2-14
- [Documentation index](../../docs/index.md) — every document and the reading order
