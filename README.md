<p align="center">
  <img src="assets/concat-mark-dark.png" alt="Concat" width="100" />
</p>

<h1 align="center">Concat</h1>
<h3 align="center">The free, open-source, cross-platform video editor.</h3>

<div align="center">
  <a href="../../releases/latest">
    <img alt="Concat The free, open-source, cross-platform video editor." src="assets/editor.png" />
  </a>
</div>

## About

Concat is a free, open-source video editor for macOS, Windows, Linux and Android. It covers what most edits need: auto-captions, voice isolation, text-to-speech, background removal, animations and keyframes, effects and titles, multi-track cutting, 4K export. With none of the catches: no watermark, no account, no subscription, no upload.

Everything runs on your machine. Install it, drop in footage, cut. The AI models for captions, voices and cutout download once from Settings and work offline after that. Your footage never leaves your disk.

**Good for:** TikTok, Reels and Shorts, YouTube videos, tutorials and screen recordings, podcast clips, memes.

**Also for machines:** a built-in MCP server for AI agents (`concat --mcp`) and a JSON-RPC API for scripts, so they can cut video with it too.

## Highlights

- 🚫 **No watermarks. No account. No paywall.** Ever.
- 🔒 **100% local.** Nothing uploads, the AI included. Works offline.
- 💬 **Auto-captions.** In the language you speak, made on your machine, styled and on the timeline.
- 🎤 **Voice isolation.** Pull a voice out of its music or its noise, or take it out, each part at its own level.
- 🗣️ **Text-to-speech + voice cloning.** A free local voice, or any voice from a few seconds of a recording. On the desktop.
- 🧍 **Background removal, chroma key and masks.** People and objects cut out for you, a green screen that keys itself, and a stack of masks on every clip, each with its own mode and keyframes.
- 🌀 **In, Out and Loop animations.** For clips, pictures, titles and shapes. Every one plays on its card before you pick it.
- ✨ **100+ effects, filters and transitions, 25 sound effects.** Cinematic looks, shakes and impacts, retro, wipes, all live in the preview. A transition is a clip you move and trim like any other.
- 🎞️ **Keyframes.** Position, scale, size, rotation, opacity, volume, effect parameters. Curve editor built in.
- 🏃 **Speed ramps and curves.** Constant or drawn, smooth or straight. Freeze frames and reverse.
- 🪄 **Enhance and Stabilize.** Restore soft or old footage, up to 2K. Steady a shaky shot.
- ✂️ **Cut fast, cut exact.** Split, trim, ripple, merge, linked captions and overlays, a magnetic timeline if you want it. Every cut lands on the frame, the same in the preview and the export.
- 🎚️ **Multi-track, multi-timeline.** Stack video, stills, titles and shapes on as many tracks as you like. Several cuts in one project. Blend modes, crop, flips.
- 📝 **Titles and shapes.** Fonts, stroke, shadow, plates, colour emoji, and presets for Arabic, Chinese, Hindi, Thai and eight more languages. Shapes with gradients, stars, outlines and shadows.
- 🎙️ **Voiceover and one-switch voice cleanup.** Record over your cut. Denoise, enhance voice, level the loudness. Plus chipmunk, robot, telephone and friends.
- 📤 **Export.** H.264, HEVC, AV1, on your computer's own encoder. Up to 4K 60, 10-bit colour.
- ⚡ **Fast.** Proxies built in, so 4K scrubs smoothly. Titles paint on every core, and every effect is ready the moment the window opens.
- 🛟 **Keeps going on any machine.** When the graphics chip gives up, the preview keeps drawing.
- 🤖 **Scriptable.** An MCP server built in, so Claude and other AI agents can edit with it, and a JSON-RPC API for scripts. A build from source adds a command-line tool.
- 🖥️ **macOS, Windows, Linux, Android.** 27 languages. Same app, same project files.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Concat-Setup-x64.exe](../../releases) | Run installer → launch Concat |
| **macOS Intel** | [Concat-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Apple Silicon** | [Concat-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **Linux x64** | [Concat-Linux-x64.run](../../releases) | `chmod +x` → run installer |

Concat is in **beta**: it works, and it still has edges.

- **Windows:** if SmartScreen stops an unsigned build: **More info** › **Run anyway**
- **macOS:** if macOS refuses to open an unsigned build: `xattr -dr com.apple.quarantine /Applications/Concat.app`

## Licence

- Concat is free software under AGPL-3.0-or-later.
- A commercial licence is available for closed-source use.
