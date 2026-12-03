---
title: "ArchBang Isn't Dead, It's Going Seasonal"
date: "2026-12-03"
slug: "archbang-going-seasonal"
tags: ["archbang", "linux"]
draft: false
---

Short answer first: ArchBang isn't going anywhere. It's slowing down.

Two more ISOs this year, then from 2027 a new release once a quarter. Spring, summer, autumn, winter. Fixes in between only if something breaks badly.

## Why Slow Down

Honestly? Disappointment, mostly.

Downloads have dropped to a trickle. Donations dried up a while ago. Building, testing and uploading an ISO most weeks takes real time, and when hardly anyone is grabbing it, that time is hard to justify. I'd rather say that plainly than pretend everything's fine and quietly stop.

It's not anyone's fault. The ground has moved.

## The Ground Moved

A few years ago a small distro saved you a weekend: someone had already picked the window manager, wired up the bar, sorted the audio and made it boot. That was the point of ArchBang.

Now you can point an AI at a fresh Arch install and have your own setup in an afternoon. Projects like Omarchy have taken the "opinionated Arch desktop" space with far more people behind them. Rolling your own has never been easier, and that's a good thing for Linux, even if it's hard on one-person distros.

So ArchBang doesn't need to chase every week any more. It needs to be a solid, minimal starting point that works when you reach for it.

## What to Expect in 2027

- **Quarterly ISOs.** Four a year, each one properly tested: BIOS and UEFI installs, sound, wifi.
- **Same stack.** MangoWC, Noctalia, plain Arch underneath. No big reworks.
- **Fixes when needed.** If something serious breaks, an extra release. Otherwise, wait for the next season.
- **The guide stays.** Still maintained, still the place to start.

## If You Already Run It

Nothing changes for you. ArchBang is Arch once installed, so:

```
sudo pacman -Syu
```

keeps you current between ISOs, same as always. A new ISO only matters for fresh installs.

## Before the Year Ends

The latest build adds laptop sound firmware (`sof-firmware`, `alsa-ucm-conf`), `alsa-utils`, Bluetooth (`bluez`, off until you enable it) and the wireless regulatory database. One more ISO after that in December, then it's seasonal.

If you're using ArchBang, a quick hello does more for motivation than you'd think: `mrgreen [at] archbang [dot] org` or [@mrgreen_archbang](https://t.me/mrgreen_archbang) on Telegram.

Not dead. Just pacing itself. Bit like me.

*Drafted with Claude from my notes; the decisions, and the grumbling, are mine.*

*MrG*
