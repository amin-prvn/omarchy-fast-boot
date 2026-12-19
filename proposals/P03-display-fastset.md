---
title: P03 · Display fastset (A21)
category: proposal
status: implemented
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-06
updated: 2026-12-06
tags: [proposal, kernel, i915]
related: [proposals/README.md, docs/improvements.md]
depends_on: []
reading_time: 5 min
---

# Proposal: don't power-cycle a lit screen just because "max bpc" went down (A21)

## Purpose

Stop the Intel driver from switching a lit screen off and on when only "max bpc" changes. Built and proven; it became kernel patch K1 in Desktop 31.

## Table of Contents

- [1. The benefit](#1-the-benefit)
- [2. Why it happens (this laptop, measured)](#2-why-it-happens-this-laptop-measured)
- [3. Why it was built this way (history and today's positions)](#3-why-it-was-built-this-way-history-and-todays-positions)
- [4. The fix, and where it goes](#4-the-fix-and-where-it-goes)
- [5. How we test it (on this laptop)](#5-how-we-test-it-on-this-laptop)
- [6. Credits (for the video)](#6-credits-for-the-video)

---
**Status:** recorded 2026-12-06 (owner's choice: option 1, the kernel fix). **Built and proven 12:51–13:18:** password box −0.95 s,
Hyprland unchanged, kernel log shows [fastset] and no panel power-off (investigation.md F51–F52). Upstream report waits for the end. Evidence: investigation.md
F44–F47. Related tests: A20 (wlroots, splash only; live), prs/wlroots/A20-keep-max-bpc-when-it-fits.patch.

## 1. The benefit

- **About 1 s off every boot on this laptop** (Intel Skylake, eDP panel): the laptop screen is switched fully off and
  on once per boot for nothing. Measured: ~0.95 s in the splash (stock, F44), ~1.0 s in Hyprland's start (with A20, F47).
- **No black flash.** The owner saw it on the 11:43 boot: "first the laptop screen went dark and after that the HDMI
  monitor". With the fix the firmware's picture stays on until the splash, and the splash stays on until the desktop.
- **Every Intel laptop with an eDP panel, with any compositor** that lowers max bpc (sway/wlroots, Hyprland, and
  SDDM-style greeters before them), not just Omarchy. markpash reported the same ~1.2 s on a Tiger Lake laptop
  ([aquamarine #423](https://github.com/hyprwm/aquamarine/issues/423), 2026-09-25, open, no replies), and henn hit it on
  an LOQ laptop's boot logo ([henn-dotfiles/boot-splash](https://github.com/henn-dotfiles/boot-splash), 2026-12-03).

## 2. Why it happens (this laptop, measured)

1. The firmware lights the panel. The kernel reads that state; the connector's "max bpc" starts at its maximum, 12.
2. The first program that asks for less (sway in the splash, or Hyprland if the splash didn't) writes max bpc = 8.
3. The DRM core treats **any** change of max bpc as "connectors changed" (`drm_atomic_helper_check_modeset()`), and
   that always means a full modeset. The Intel driver's fastset check can clear "mode changed", but not "connectors
   changed".
4. A full modeset on an eDP panel waits for the panel's own power delays: backlight off 200 ms, power down 50 ms,
   **power-cycle 500 ms**, power up 200 ms. About 1 s, with the screen black.
5. Nothing on screen changes: the panel's EDID caps it at 18 bpp, so the pipe runs at 18 bpp with max bpc 12 or 8
   (identical pipe state dumps, F44/F47). HDMI runs at 8 bpc either way.

## 3. Why it was built this way (history and today's positions)

- **The kernel rule (2018).** "max bpc" was added by Radhakrishna Sripada (Intel) so users could force a lower depth
  when 12 bpc HDMI fails on "faulty cables, dongles level shifters etc." ([commit 47e22ff1a9e0](https://github.com/torvalds/linux/commit/47e22ff1a9e0),
  [v14 thread](https://lore.kernel.org/all/20181024224950.GH3942@intel.com/T/), reviewed by Ville Syrjälä, Daniel Vetter,
  Rodrigo Vivi). A change had to re-drive the link, so it was put next to `link_status` under "connectors changed".
  At that time i915 had no general fastset; it became the default on Skylake and newer later. The rule never got
  revisited for that, and 2026's new "color format" and the proposed "min bpc" copy the same pattern.
- **What kernel developers say the property means** (dri-devel, "How should "max bpc" KMS property work?", May 2022):
  it is only an upper limit and the kernel picks the real depth (Simon Ser; Pekka Paalanen: "'max bpc' is just a max
  and not 'use this exactly'"; Michel Dänzer, 2026: "simply an upper limit for the effective bpc"). Hans de Goede
  called an unrequested link change on the first modeset after boot "a bug" (Plymouth's 8 → 10 bpc blank). Sebastian
  Wick asked that a commit that changes nothing must not cause a modeset. Pekka asked whether max bpc should start at
  the depth the boot firmware used. (Read from the mail-archive copy; lore refused automated reads.)
  So a max bpc change that leaves the link as it is shouldn't need a modeset by the kernel's own reading.
- **Why the compositors lower it.** They want the link depth to follow the user's setting, not the kernel's high
  default: wlroots writes max bpc to match the buffer format (8 for normal buffers) on every modeset; Hyprland sets it
  to the configured bitdepth (8, or 10 with the 10-bit rule), "closer to what kwin does"
  ([Hyprland #16708](https://github.com/hyprwm/Hyprland/pull/16708) and [aquamarine #463](https://github.com/hyprwm/aquamarine/pull/463),
  fxzzi, merged 2026-10/11; they fixed a black flash on every fullscreen game when it followed the buffer format,
  [aquamarine #453](https://github.com/hyprwm/aquamarine/issues/453)). So asking the compositors to stop lowering it
  (A20, markpash's proposal) goes against a choice they made on purpose; the kernel is the place where "nothing
  actually changes" is known.

## 4. The fix, and where it goes

| Where | What | Good | Bad |
|---|---|---|---|
| **DRM core** (preferred for upstream) | `drm_atomic_helper_check_modeset()`: a max bpc change sets `mode_changed`, not `connectors_changed` | Drivers with a fastset check (i915) skip the modeset when the pipe is unchanged; drivers without one behave exactly as today (still a full modeset) | Core is built into this kernel: testing needs a whole linux-omarchy rebuild; needs review from all driver teams |
| **i915 only** (test first) | In `intel_crtc_check_fastset()`: when the pipe config compares equal and the only connector change is max bpc (same connectors and encoders, same `link_status`), clear `connectors_changed` | Testable by rebuilding just `i915.ko` (a module here); narrow | Intel only; must not skip a `link_status` retrain (henn's patch clears it for any connector change, which would) |
| Compositors (A20 / markpash) | Never lower max bpc on its own | Works today | Against wlroots'/Hyprland's design; each compositor separately |

Plan: prove it with the i915 version, then take the numbers to the kernel lists (intel-gfx + dri-devel) and let the
maintainers (Ville Syrjälä for i915 display) say whether it belongs in the core or in i915.

## 5. How we test it (on this laptop)

1. Get the linux-omarchy 7.3.6-11 source (its PKGBUILD's kernel tag + patches) and its config (`/proc/config.gz`).
2. Patch `drivers/gpu/drm/i915/display/intel_display.c` (fastset check, narrow version above) and build only the
   i915 module against the installed `linux-omarchy-headers`. Module signing is on but not enforced; lockdown is off.
3. Install it as a test copy that wins over the stock one (`/usr/lib/modules/7.3.6-11-omarchy/updates/`, depmod), and
   rebuild the boot images, because A14 loads i915 from the boot image.
4. **Undo A20** (stock wlroots in the splash again), so the only variable is the kernel.
5. Preflight, then one drm.debug boot: sway's 12 → 8 must show "[fastset]" for pipe A and no panel power waits.
   Then 2 cold boots: splash start → password box should drop ~0.95 s, and Hyprland's start must stay at ~1.54 s.
6. Undo: remove the test module, depmod, rebuild images. A kernel update also drops it (it is built for 7.3.6-11 only).

Risks: a wrong i915 module could leave the screens dark at boot (the disk password still works blind at the text
prompt; the boot menu's other kernel, `linux`, uses its own stock modules). The phone recovery doc gets the undo steps
before the first boot.

## 6. Credits (for the video)

Radhakrishna Sripada and the i915 reviewers (the 2018 property); Pekka Paalanen, Simon Ser, Hans de Goede, Ville
Syrjälä, Sebastian Wick, Alex Deucher, Michel Dänzer (the 2022 discussion); markpash (aquamarine #423, same bug,
2026-09); henn (i915 fastset DKMS patch, 2026-12-03); fxzzi (aquamarine #463, Hyprland #16708); Nicolas Frattaroli
("link bpc" and "color format" properties, 2026).

---

## Related Documents

- [Proposals and reviews](README.md) — every proposal, what each review fixed, the final decisions
- [Desktop 31 improvements](../docs/improvements.md) — Every Desktop 31 change in detail: what it does, why, the evidence, its files and where it could go upstream
- [Documentation index](../docs/index.md) — every document and the reading order
