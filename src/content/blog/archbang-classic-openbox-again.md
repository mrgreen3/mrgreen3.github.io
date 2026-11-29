---
title: "ArchBang Classic: Openbox, Again"
date: "2026-11-29"
slug: "archbang-classic-openbox-again"
tags: ["archbang", "linux", "desktop", "wm"]
draft: false
---

ArchBang started life as Arch with Openbox. These days it's Wayland and MangoWC, which is where it should be. But every so often I missed the old thing: right-click the desktop, get a menu, get on with it.

So I built it again.

## What Came Back

ArchBang Classic is a live ISO that boots straight into the old look:

- **Openbox** — stock Onyx-Citrus theme, centred titles, right-click root menu with Terminal, Web, File, Editor and an Applications submenu
- **tint2** — compact panel, desktops 1–4, a plain HH:MM clock
- **conky** — top right, system info, CPU and RAM bars, and five keybinds so you're not lost
- **lxterminal, rofi, dunst, feh, Thunar** — the light stuff, nothing heavy

X11, `startx` on tty1, no display manager. Like it used to be.

![ArchBang Classic desktop: Openbox root menu, conky system info and keybinds top right, Thunar and lxterminal open, tint2 panel along the bottom](./archbang-classic-openbox-again/abclassic.png)

## The Fiddly Bit

Most of it went together in a day. Roughly forty-five commits, and a good third of those were conky. Black text. Dark grey. White. Amber. Bold heading. No bold heading. Back to black.

It ended with one rule: no bold text anywhere. Once that was settled everything else fell into place.

Claude did the building and the hundred small edits over SSH into a test VM. Every "no, darker" was still my call.

## Keeping It Light

The first build came out at 1.30 GB, which felt wrong for something meant to be lean. A trim later — no Python, no man pages, no GRUB, firmware split down to what most machines actually use — it's 943 MB. It boots on both BIOS and UEFI.

## The Catch

It's **live only**. There's no installer. Boot it, poke about, remember. If you want ArchBang on disk, the main release is the one to grab.

It's also not forever. ArchBang is moving to seasonal releases in 2027 and Classic will likely bow out then. Enjoy it while it's here.

## Grab It

[archbang-classic-291126 on SourceForge](https://sourceforge.net/projects/archbang/files/ArchBang-Classic/). Write it to a stick or point a VM at it. Right-click the desktop.

Feels like home.

*MrG*
