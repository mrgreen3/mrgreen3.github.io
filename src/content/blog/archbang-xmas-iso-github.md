---
title: "ArchBang Xmas ISO, and Why It's on GitHub"
date: "2026-12-21"
slug: "archbang-xmas-iso-github"
tags: ["archbang", "linux"]
---

**Update, 24 December:** the ISO is now on [SourceForge](https://sourceforge.net/projects/archbang/files/ArchBANG/), and I've removed it from GitHub. Download it there. The rest of this post is how things stood on the 21st.

The new ArchBang Xmas ISO is out. It's not on SourceForge, and that's not my choice.

## The ISO

Same MangoWM and noctalia desktop as the regular build, with a festive red and white palette. It's a temporary edition. It comes down after Christmas, and the regular ISO carries on as normal.

This is the 20 December build, so it replaces the one from the 12th.

## The Problem

SourceForge's upload server (`frs.sourceforge.net`) has been down since Sunday. SSH connections get closed before the login even starts. I'm not the only one: their support forum has a pile of tickets about it, and staff are promising a fix by the end of Monday, Pacific time.

The web uploader still works, but it caps files at 500 MB. The ISO is 1.4 GB. SourceForge's own advice is to use FTP, scp or rsync, which all go through the server that's down.

So the new ISO can't go up there yet.

## The Workaround

GitHub allows up to 2 GiB per release asset, so I put it there as a pre-release. Claude did the upload with `gh` and made the checksum file. Where it lives was my call.

- **Download:** <https://sourceforge.net/projects/archbang/files/ArchBANG/>
- **SHA-256:** `2321df8276e0d1e9bd94374a9f3abdbba8ef165d61f0bd16df1671d15da86334`

Check it before you write it to a stick:

```
sha256sum archbang-xmas-201226-x86_64.iso
```

## Current State

The 12 December Xmas ISO is still on SourceForge. I'll upload the new one there once their server is back, and I'll update this post when I do.

Happy Christmas.

*MrG*
