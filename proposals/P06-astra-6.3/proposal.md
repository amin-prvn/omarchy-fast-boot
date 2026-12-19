---
title: P06 · Astra 6.3: verified Omarchy with an early password prompt
category: proposal
status: superseded
audience: [developer, ai-agent, omarchy-team]
authors: [Astra 6.3]
created: 2026-12-13
updated: 2026-12-14
tags: [proposal, astra, verity]
related: [proposals/README.md, proposals/P06-astra-6.3/revision-2.md, proposals/R02-opus-5.5/audit-2026-12-16.md]
depends_on: []
reading_time: 7 min
---

# Astra 6.3 proposal — Verified Omarchy with an early password prompt

## Purpose

Neon's split (verified public system, encrypted personal data) combined with Design 2's early password prompt. Revision 1.

## Table of Contents

- [Decision](#decision)
- [What is available while I type?](#what-is-available-while-i-type)
- [Cold boot and authentication](#cold-boot-and-authentication)
- [Fast Startup experiment](#fast-startup-experiment)
- [TPM and update policy](#tpm-and-update-policy)
- [How to get below 17 seconds](#how-to-get-below-17-seconds)
- [Order of work](#order-of-work)

---
**2026-12-13 · Revision 1 · Independent draft for review.** Scope covers a new Omarchy layout, a cold boot and an experimental Fast Startup path. The owner reopened hibernation subject to security review. No installation or key enrollment on the laptop is proposed at this stage.

## Decision

Adopt Neon's split between a verified public OS, limited machine state and password-encrypted personal storage. Keep Design 2's early prompt and overlap. Build both boot paths against the same storage and login contract. A failed security test disqualifies a path regardless of speed.

The [guest experiment](lab/results.md) found a release blocker for hybrid shutdown. This Omarchy kernel removes disk hibernation under integrity lockdown. Keep that protection. Make cold boot independently usable on every update and recovery.

## What is available while I type?

The December VM image copied the entire dummy home in the builder. It exposes a copy of Omarchy under /home/<user>/omarchy before the real home mounts. That explains why the shell could start so early. Never copy a real home this way. Overmounting an existing home also leaves old file descriptors and processes with inconsistent views.

| Storage | Contents and availability | Update contract |
|---|---|---|
| ESP | Boot manager and two signed UKIs. Treat the filesystem as untrusted. | Publish the candidate last. Retain the previous boot entry and a signed rescue path. |
| Root A and B | Each has an EROFS payload and its own verity tree. Ship Omarchy code in /usr/share/omarchy, system services, signed modules, fonts and generic greeter here. | Bind slot ID, partition IDs, hash offset and root digest into each signed UKI. Activate verification before reading the OS. |
| Public settings | Optional signed, versioned data bundle for palette, fonts and approved wallpaper. Anyone with the disk can read it. | Bind to a compatible OS and reject old unauthorized generations. Use a stock theme on failure. Keep executable QML, Lua, scripts and arbitrary dotfiles out of this bundle. |
| Machine state | Start with RAM for /etc overrides, scratch and logs. Add a dedicated authenticated encrypted volume only for inventoried persistent needs. | TPM release for approved boots only. No overrides of PAM, services, login code or trust roots from this volume. Use per-slot state or reversible migrations. |
| Personal volume | Password-gated LUKS2 with home, private configuration, credentials, Wi-Fi profiles, browser state, private logs and keys. | Start with the existing isolated LUKS test volume. Evaluate homed for per-user lifecycle separately. Keep the same password cost in comparisons. |
| Resume area | Separate disposable storage for candidate snapshots only. No ordinary disk swap of private memory in the test. | Disabled for release until the resume requirements below pass. |

Use the packaged Omarchy path before login. Resolve the user's editable checkout only in the authenticated session. Export settings through an allowlist with a preview of public values. Keep signing keys off the public image. A custom build may sign locally after authentication. A distribution image needs an independent release key. Define rotation, revocation and offline recovery before deployment.

## Cold boot and authentication

1. Verify the signed boot chain and selected root. Fail to trusted recovery on any verification error. Never collect the password through an unverified fallback.
2. Show the early splash prompt. While the user types, start required services, load drivers and read selected public desktop files. Avoid private networking, user agents, browser prewarm and arbitrary user scripts.
3. Pass the password once over restricted local IPC to a privileged authentication service. No credential files, arguments or journal entries. Bound retries, clear secrets and handle cancellation. The Enter event permits additional public preparation only.
4. Overlap unlock with isolated graphics preparation under a separate greeter identity. Start with file loading and compiled caches. Test a separate compositor only if the display handoff cost is justified. Never promote a pre-authentication process to the user's session.
5. Require successful account authorization, the intended encrypted mapping, verified mount identity and usable home before starting the user session. On timeout, incorrect password, crash or failed mount, remain locked, clean up and retry. Start private networking only after success.
6. Measure when the authenticated desktop accepts input and opens a file from the correct home. Keep the old cover marker for comparison. Stronger isolation can cost some of Design 2's measured gain.

## Fast Startup experiment

Save only an authenticated, minimal pre-login state. A clean boot that has never processed private data is the preferred source for experiments. A normal logout cannot establish that property. Generating a fresh state on shutdown may require an extra boot and substantial shutdown time. Measure that cost. Never reuse a golden RAM snapshot across boots.

* Require native, supported resume under lockdown or an independently audited equivalent before production. An encrypted swap device alone does not satisfy this requirement. Do not silently relax the kernel policy.
* Require confidentiality, authentication before restored memory executes, a fresh per-image key, and a one-use generation protected outside replayable disk storage. Bind authorization to the exact kernel, root, settings, machine and firmware policy. Consume authorization atomically before transfer of control. Handle power loss by discarding the candidate.
* Resume before any writable filesystem mounts. Never carry writable shared mounts across an image boundary. Reject stale, incomplete or incompatible images, updates, hardware changes and repeated resumes. Reinitialize randomness, clocks and devices. Test both GPUs and external monitors on hardware later.
* Present the password box from the restored trusted greeter. A normal resume replaces the boot kernel's memory. A password typed into that kernel cannot simply survive the transition. Do not buffer it on disk. Measure lost typing overlap explicitly.
* On rejection, discard resume authority and cold boot a verified slot. Security failures in the boot chain itself require recovery. Restart always uses cold boot.

## TPM and update policy

Use Secure Boot to authorize the boot components. Measure and authorize the intended UKI and boot phase using a reviewed TPM policy. Assess PCR 7, 11 and any externally supplied parameters separately. Test both slots, policy changes, clearing the TPM and recovery. TPM release never unlocks the user's private volume. A TPM unseal failure alone cannot authenticate the password prompt to the owner. Include firmware setup protection and a documented recovery trust check. Exclude compromised firmware and invasive hardware attacks from the initial assurance claim.

Stage a signed release manifest, root, verity tree, compatible extensions and UKI in that order. Verify before selecting the candidate. Keep a last-known-good slot within the allowed security generation. Permit bounded trials. Bless only after a real session, correct home and usable shell succeed. Distinguish abandoned logins from failed boots. Commit irreversible migrations and advance the security floor only with a compatible recovery image. Simulate interrupted updates, full disks, rejected keys, broken PAM and a failing shell.

Keep system packages and drivers in reproducible images. Offer containers for development and optional desktop apps. Test package hooks, Hyprland plugins, privileged services and GPU drivers separately. Existing pacman workflows that modify the host need an explicit image rebuild path.

## How to get below 17 seconds

[December data](../../docs/timings.md) for v5 gives 17.54, 17.80 and 17.93 seconds including typing. The middle run splits into 1.88 firmware + 5.37 loader + 2.44 to prompt + 2.14 typing + 5.97 after Enter. Its unlock took 4.63 seconds inside that last interval.

* Below 17 requires over 0.80 seconds off that run. At the same prompt and typing speed, eliminating all post-unlock work would yield 16.46 seconds **if unlock cost stayed fixed**. A 15-second target needs earlier work or lower contention as well.
* The [old VM timeline](../P04-boot-while-typing.md) reports a three-second menu. Test one second with a recovery key path. Exactly two seconds saved would model 15.80 seconds. It is a menu change, separate from OS gains. The laptop already used one second.
* At unchanged loader settings test smaller signed images, first-use ordered prefetch, fewer eager Qt image plugins and packaged uwsm bytecode, one change at a time. F63's 0.8 seconds of contention may overlap other work. Do not add it to expected savings.
* Compare a real resume to the same cold boot. Holding 7.25 seconds before kernel and 2.14 typing fixed leaves 5.61 seconds for resume, unlock and desktop combined at 15 seconds, or 3.61 at 13. Neon has no evidence those stages fit. A faster loader helps both paths.

Run at least ten paired, alternating boots on AC with identical VM resources, firmware, graphics, menu, password workload and disk cache policy. Include fast and slow typing and wrong passwords. Report median, range, p90, failures, prompt, Enter, home ready, usable desktop, shutdown and bytes written. Report typing separately. Require all safety tests and a median below 17 seconds including typing before claiming that target. Compare laptop results separately. Never convert software emulation times into KVM forecasts.

## Order of work

1. Reproduce the [kernel and image tests](lab/results.md). Secure resume is currently blocked.
2. Build clean slots and isolated login in a disposable KVM clone. Test bad signatures, tampered data, failed authentication and recovery before timings. Use OVMF test keys and a virtual TPM with independent state.
3. Benchmark the verified cold path. Compare each optimization to the same baseline. Record the cost of replacing prototype autologin.
4. If the resume requirements pass, benchmark hybrid startup, including failed resume and shutdown costs. Otherwise ship only the verified cold path for further evaluation.

This proposal makes no claim of production readiness or a measured 13–15 second boot.

---

## Related Documents

- [Proposals and reviews](../README.md) — every proposal, what each review fixed, the final decisions
- [P06 revision 2 · combined laptop trial](revision-2.md) — What Desktop 9 took from Design 2, Neon, Fable and Astra's own proposal, and what was still missing
- [R02 · Claude Opus 5.5 project audit](../R02-opus-5.5/audit-2026-12-16.md) — The audit after Desktop 30: the result was real but not like for like, so Desktop 31 had to be a complete Omarchy measured the same way as the original
- [Documentation index](../../docs/index.md) — every document and the reading order
