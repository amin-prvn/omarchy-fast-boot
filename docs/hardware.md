---
title: Which change helps which machine
category: reference
status: active
audience: [developer, ai-agent, omarchy-team]
authors: [Claude Opus 5.5]
created: 2026-12-19
updated: 2026-12-19
tags: [hardware, compatibility, nvidia, amd, intel]
related: [docs/improvements.md, docs/how-it-works.md]
depends_on: []
reading_time: 4 min
---
# Which change helps which machine

## Purpose

Say what to expect from each change on machines other than my test laptop: Intel or AMD graphics, laptops or desktops, NVIDIA or not.

## Table of Contents

- [Notes](#notes)
- [Other differences worth knowing](#other-differences-worth-knowing)
- [Related Documents](#related-documents)

---

Everything here was measured on one laptop: an ASUS GL752VW with Intel HD 530 graphics driving every screen and an NVIDIA GTX 960M for offloading (a "hybrid" laptop), a SATA SSD, the laptop screen and an HDMI monitor. This table says what to expect on other machines from **how each change works**. It isn't a test result. If you try one, measure it.

The CPU brand matters only through its built-in graphics: an AMD CPU with Radeon graphics belongs in the "AMD graphics" column.

✅ should help · ➖ no effect · ⚠️ needs care (see the notes below)

| Change | Intel graphics only | AMD graphics only | Hybrid laptop (screens on the built-in GPU, NVIDIA for offload) | NVIDIA drives the screens (most desktops with an NVIDIA card) |
|---|:---:|:---:|:---:|:---:|
| **The big idea:** start the system while you type | ✅ | ✅ ⚠️¹ | ✅ (tested) | ⚠️¹ |
| **Shell:** pre-compiled QML and JavaScript | ✅ | ✅ | ✅ (tested) | ✅ |
| **Shell:** startup cover waits for Hyprland (stock bug) | ✅ | ✅ | ✅ (tested) | ✅ |
| **Shell:** wallpaper from screen-sized copies, decoded once; lock screen without a second decode | ✅ | ✅ | ✅ (tested) | ✅ |
| **Shell:** bar first, dock with it, one reveal; helpers wait for the shell | ✅ | ✅ | ✅ (tested) | ✅ |
| **Hyprland:** Mesa's graphics library on hybrids | ➖ | ➖ | ✅ (tested) | ➖ (skipped automatically) |
| **Hyprland (aquamarine):** reuse the kernel's screen state | ✅ | ✅ | ✅ (tested) | ✅ |
| **Splash:** reuse the kernel's screen state; start with the system; keep the last frame | ✅ | ✅ | ✅ (tested) | ⚠️¹ |
| **Splash:** laptop screen first | ✅ laptops | ✅ laptops | ✅ (tested) | ➖ desktops |
| **Splash:** HDMI content type like Hyprland | ✅ | ❔² | ✅ (tested) | ❔² |
| **Boot image:** NVIDIA out of it | ➖ | ➖ | ✅ (tested) | ⚠️³ |
| **Boot image:** Intel display driver early | ✅ | ➖ ⁴ | ✅ (tested, Intel) | ➖ |
| **Boot image:** no driver modules of its own | ⚠️⁵ | ⚠️⁵ | ✅ (tested) ⚠️⁵ | ⚠️⁵ |
| **Boot image:** skip USB in the device wait | ⚠️⁶ | ⚠️⁶ | ✅ (tested) ⚠️⁶ | ⚠️⁶ |
| **Boot image:** keyboards remembered; warm-up while typing; log moved beside the login | ✅ | ✅ | ✅ (tested) | ✅ |
| **Kernel (i915):** color depth change without a full reset | ✅ | ➖ | ✅ (tested, Intel) | ➖ |
| **Kernel (i915):** keep the boot logo | ✅ with 2+ screens | ➖ | ✅ (tested, Intel) | ➖ |
| **Kernel (i915):** empty DisplayPort probed once | ✅ with an empty DP port | ➖ | ✅ (tested, Intel) | ➖ |
| **Firmware:** CSM off | ✅ if CSM is on | ✅ if CSM is on | ✅ (tested) | ✅ if CSM is on |

## Notes

1. **The splash needs a display driver before it can draw.** On my laptop the Intel driver loads early from the boot image, so the splash and password box show at 10.1 s. With AMD graphics, the AMD driver (`amdgpu`) should be loaded early the same way; untested. When NVIDIA drives the screens, the splash can only draw once NVIDIA's display driver (`nvidia-drm`) is up. Desktop 31's boot image doesn't load it, so the password box would come later or on the firmware's basic display. Untested.
2. **Content type** is a property of the display driver. Intel's driver has it and Hyprland sets it; with other drivers the change does nothing if the property is missing. Untested.
3. **If NVIDIA drives your screens, NVIDIA must stay in the boot image.** The change only removes NVIDIA when its GPU has no outputs, isn't the boot display, and another GPU is present, so it keeps NVIDIA automatically on such machines. Desktop 31's own install checks assume NVIDIA is out. On an NVIDIA desktop, put NVIDIA back in the boot image.
4. **AMD graphics:** the equivalent is loading `amdgpu` early. Untested.
5. **No driver modules in the boot image** only works when every driver needed to reach the system disk and the keyboard is built into the kernel. On my laptop that meant SATA (`ahci`, `sd_mod`), `btrfs`, the laptop keyboard (`atkbd`, `i8042`) and USB input (`xhci_pci`, `usbhid`, `hid_generic`). Check NVMe, RAID or Intel VMD controllers, other file systems, and unusual keyboards.
6. **Skipping USB devices in the boot image's device wait** is only safe when the password is asked by the main system (the big idea), or when USB keyboard drivers are built into the kernel. With stock Omarchy, which asks for the password inside the boot image, a USB keyboard could stop working there.

## Other differences worth knowing

- **NVMe disks:** the slow-waking-disk delay I saw came from a second, spinning hard disk. A single fast NVMe disk avoids it.
- **One monitor:** the HDMI changes do nothing, but nothing gets worse.
- **No disk encryption:** the big idea doesn't apply, because nothing waits for a password anyway. Most of the other changes still help.

---

## Related Documents

- [Desktop 31 improvements](improvements.md) — every change in detail
- [How it works](how-it-works.md) — the encryption split behind most of the gain
- [Documentation index](index.md) — every document and the reading order
