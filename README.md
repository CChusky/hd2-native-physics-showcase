# HD2 Native Physics — Showcase

A Blender 4.3 add-on for authoring **native** Helldivers 2 bone physics: build and tune
`Jiggle` chains, preview with the decompiled full-chain solver, run diagnostics, and write custom
bones plus a compact physics state machine into an HD2SDK-CommunityEdition ActivePatch.

This repository is the **public showcase**: screenshots, a short demo, usage notes and support
links. The source code lives in a **private** repository; official builds are published on the
[releases repository](https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.0) for self-service download.

> Personal use is free. Redistribution and commercial use require written permission from the
> author. See [License](#license).

![The add-on panel](screenshots/panel.png)

## What it does

- **Native pipeline** — author and preview the decompiled HD2 full-chain solver: `Weight` (radius),
  `Param 3` (damping), `Param 4` (restoration), `Param 5` (limit angle), `Param 6` (external
  field), `Mode 0..3`, `RagdollKey`.
- **Diagnostics** — frame-by-frame trajectory recording, jump detection, limit-hit statistics,
  clipping trial with deflection suggestions that keep the original swing amplitude.
- **Export** — custom bones and a compact physics state machine into an SDKCE ActivePatch, with
  mesh/UV/material handling and lean activation lists per part.
- **Bilingual UI** — English and 简体中文 from one build, following Blender's interface language.
- **Tutorials** — a 16-page handbook and a 4 min 42 s walkthrough in each language.

## Screenshots

| | |
| --- | --- |
| ![Two straps on one rail](screenshots/scene-01.png) | ![Chain tuning](screenshots/scene-02.png) |
| ![Diagnostics](screenshots/scene-03.png) | |

## Demo

[`trailer.mp4`](trailer.mp4) — 60 seconds, English UI and captions. The full 4 min 42 s
walkthroughs (Chinese and English, silent and voiced) are distributed with the private project.

## Download

Official builds: <https://github.com/CChusky/hd2-native-physics-releases/releases/tag/v0.4.0>

Read the licence first: <https://github.com/CChusky/hd2-native-physics-releases/blob/main/PERSONAL_USE_LICENSE.md>

The release page shows the Personal Use License; downloading a build means you accept it. The
add-on is free for personal use, and you do **not** need to sponsor anything to download it.

Using the add-on to create and publish your own HD2 mods is explicitly allowed and needs no
permission.

## Install

1. In Blender 4.3: Edit → Preferences → Add-ons → Install… and pick the add-on ZIP.
2. Enable **HD2 Bone Physics**.
3. Open the 3D viewport sidebar (N) → **HD2 Physics** tab.

Requires HD2SDK-CommunityEdition for patch read/write.

## Support the project

Both are optional. The add-on stays free for personal use either way.

- ⭐ **Star this repository** — it is how other modders find the project.
- ☕ **Support development** — [Ko-fi](https://ko-fi.com/cchusky7680) for English,
  [爱发电](https://ifdian.net/a/CCHusky_6023) for Chinese users.

No paid features, no sponsor-only builds.

## License

The showcase content (text, screenshots, trailer) is licensed under
[CC BY-NC 4.0](LICENSE.md): share and adapt with attribution, no commercial use.

The add-on itself is proprietary and free for personal use under its Personal Use License
(`PERSONAL_USE_LICENSE.md`, held in the private repository). This repository contains no add-on
source code and no official builds.
