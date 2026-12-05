<p align="center">
  <a href="https://1showcasetool.com"><img src="images/banner.png" alt="1ShowcaseTool: Click through your app once and ship the walkthrough." width="100%"></a>
</p>

<h1 align="center">1ShowcaseTool</h1>

<p align="center"><strong>Record a flow once and turn it into a film, a step-by-step guide, a 3D mockup or a click-through demo.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1showcasetool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1showcasetool-releases?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1showcasetool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1showcasetool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1showcasetool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1showcasetool-releases/issues">Report an issue</a>
</p>

---

1ShowcaseTool is a desktop app for product demos and setup guides. You click through a flow once, in the browser or on the desktop, and the same take becomes an edited film, a written guide with an overlay that walks the reader through it, a 3D mockup or a click-through demo. Secrets are burned out of the pixels, and nothing can be generated, exported or shared until you have reviewed every step. Recording, redaction and rendering all happen on your machine.

- **Redaction that can't be undone.** Masks are opaque fills or secure pixelate burned into the frames, never a blur, and a review gate blocks every export until you sign off.
- **Seven ways to record.** From a browser extension and a screen recorder to Autopilot, a scripted spec, or a coding agent recording the demo for you.
- **Free with no time limit.** Every recorder and exporter works on the free tier; Pro, from $29 once, removes the watermark and adds styling.

## Download

<!-- release:download -->
**Latest: [v1.20.2](https://github.com/stoicsoft/1showcasetool-releases/releases/tag/v1.20.2)**, released December 4, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1ShowcaseTool-1-20-2-mac-arm64.dmg`](https://github.com/stoicsoft/1showcasetool-releases/releases/download/v1.20.2/1ShowcaseTool-1-20-2-mac-arm64.dmg) | 232 MB |
| macOS, Intel | [`1ShowcaseTool-1-20-2-mac-x64.dmg`](https://github.com/stoicsoft/1showcasetool-releases/releases/download/v1.20.2/1ShowcaseTool-1-20-2-mac-x64.dmg) | 239 MB |
| Windows installer | [`1ShowcaseTool-1-20-2-windows-setup.exe`](https://github.com/stoicsoft/1showcasetool-releases/releases/download/v1.20.2/1ShowcaseTool-1-20-2-windows-setup.exe) | 198 MB |
| Linux, AppImage | [`1ShowcaseTool-1-20-2-linux.AppImage`](https://github.com/stoicsoft/1showcasetool-releases/releases/download/v1.20.2/1ShowcaseTool-1-20-2-linux.AppImage) | 230 MB |
| Linux, Debian and Ubuntu (.deb) | [`1ShowcaseTool-1-20-2-linux-amd64.deb`](https://github.com/stoicsoft/1showcasetool-releases/releases/download/v1.20.2/1ShowcaseTool-1-20-2-linux-amd64.deb) | 176 MB |
<!-- /release:download -->

On a Mac, pick the DMG for your chip and drag the app to Applications. Mac builds are signed and notarized, so Gatekeeper opens them without a warning. The Windows installer is not code-signed yet, so SmartScreen will ask on first run: choose **More info**, then **Run anyway**. Linux builds are unsigned; install the `.deb` with `sudo apt install ./1ShowcaseTool-*-linux-amd64.deb`, or make the AppImage executable and run it. The SHA-512 of every file is in the `latest*.yml` files attached to the release.

Older versions are on the [Releases](https://github.com/stoicsoft/1showcasetool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.20.2

- **A redesigned workspace.** A narrow rail of icons replaces the sidebar, the library shows a thumbnail for every recording and guide and marks takes that still need review, and Settings opens on a list of categories.
- **Export a film as an animated GIF.** Up to 30 fps and 1280 pixels on the long edge, with a size estimate first, made from the same reviewed, mask-burned frames as an MP4.
- **Captions on review steps.** Guide generation reads a step's caption as the clearest statement of what it does; a caption that looks like a password or key is refused.
- **One agent name, `stoicsoft_1showcasetool`.** Agent access writes one entry through the StoicSoft MCP gateway built into the app, moves existing `oneshowcasetool` entries on first start with a backup of each file, and lists many more coding agents.
- **Oh My Pi, Mistral Vibe and DeepSeek Harness.** All three can now write guides and work in the studio chat; Mistral Vibe and DeepSeek Harness run read-only.
- **Recording bar and fixes.** Restart or delete a take while recording; long Windows exports finish in minutes, npm-installed agents start on Windows, and Windows no longer offers an older version as an update.

Recent releases: **1.19.0** added scripted recording, the tutorial harness for coding agents, and Autopilot on Windows. **1.17.0** added Autopilot and moved the app to Electron 44, which needs macOS 13 Ventura or later.

[Full release notes](https://github.com/stoicsoft/1showcasetool-releases/releases/tag/v1.20.2)
<!-- /release:notes -->

## Features

### Record

- **Browser recorder.** A Chrome extension captures each click with its selectors and a cropped screenshot, and destroys credential-shaped fields inside the page before anything is captured.
- **Desktop and screen recorders.** Capture a display, a window or a region for flows that leave the browser, as steps or as a continuous take with microphone, system audio and a camera bubble.
- **Autopilot.** Describe the flow and a Claude model, on your own Anthropic key, performs it while each action becomes a step. It is the one source that sends screenshots off your machine, and only while the run is live.
- **Scripted recording and tutorial harness.** Play a YAML spec with its narration timed first, or tell a connected coding agent to "record this feature demo". You approve every run, and every take waits for your review.

### Edit

- **Screen recording studio.** Edit, Review and Guide modes, a camera that pushes in on your clicks, a timeline where every bar can be copied and moved, clip speed up to 24×, captions, and arrows, boxes and text burned into the export.
- **Screenshot studio.** Capture a still, set it in a device frame or a drawn scene, annotate it, animate it, and export PNG, WebP, GIF or APNG.
- **3D Mockup and 3D World.** Stand a shot or clip in one of 23 unbranded 3D devices with a keyframed camera, or hang your screenshots in one of ten walkable venues and export the tour as an MP4.
- **Music Studio.** Write a score once and fit it to any take's cuts, performed on your machine.

### Redact

- **Destructive redaction and review gate.** Two layers: secrets are destroyed in the page before capture, then masks overwrite the stored pixels. Generation, export and sharing wait for your review, and any edit reopens it. On macOS, an on-device OCR scan can suggest masks.

### Share

- **AI-written guides.** Turn a reviewed take into a guide, SOP or runbook with a coding agent CLI you already use or your own Anthropic, OpenAI, Gemini, Azure OpenAI or OpenAI-compatible key. Generation runs only when you ask.
- **Follow-along overlay and value harvesting.** A browser-recorded guide points the reader at the next target, nudges a wrong click and offers a way back from the wrong page. When a step produces a key, it can deliver it into the field it belongs to, after you confirm.
- **Many export formats.** Markdown, self-contained HTML, PDF, PowerPoint, SCORM 1.2, MP4, a click-through demo, a scrollytelling page and a LinkedIn carousel, all from the same take.

## Screenshots

<p align="center"><img src="images/screenshots/01-studio-timeline.jpg" alt="The screen recording studio in Edit mode: a recorded settings page on a gradient background, the Look panel, and a timeline with tracks for keys, clips, mic, system audio, camera, notes, masks and music" width="100%"></p>
<p align="center"><sub><b>Screen recording studio.</b> Edit a take on a timeline with a track for each kind of change, from camera push-ins to the masks burned into the export.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-autopilot-setup.jpg" alt="Autopilot setup: a brief for the computer, a choice between one window and a whole display, a grid of open windows to pick from, and notes on what leaves the machine" width="380"><br><sub><b>Autopilot.</b> Describe the flow, pick the window it may work in, and read what leaves your machine before you start.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-autopilot-live.jpg" alt="Autopilot running: the current action, counts of steps, actions and turns, Pause, Take over and Stop run buttons, and the list of steps recorded so far" width="380"><br><sub><b>Autopilot, running.</b> Each action becomes a step as it happens, and you can pause, take over or stop the run.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-scripted-recording.jpg" alt="Scripted recording: a spec with numbered Say, Click and Point steps, their narration lines and targets, and checks listed before the run starts" width="380"><br><sub><b>Scripted recording.</b> A spec plays step by step with its narration timed first, and the take waits for your review.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-handoff-review.jpg" alt="Handoff review: a queue of takes recorded by a coding agent, a shut review gate, the checks to read before watching, the step guide and the output files" width="380"><br><sub><b>Handoff review.</b> Takes a coding agent recorded wait here, and nothing exports until you have watched them.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-review-and-redact.jpg" alt="Review and redact: the filmstrip of steps, a frame with its API key field masked in black, the destructive crop and mask tools, and a banner saying generation, export and publish are locked" width="380"><br><sub><b>Review and redact.</b> Masks overwrite the stored pixels, and generation, export and sharing stay locked until the review is done.</sub></td>
    <td></td>
  </tr>
</table>

## Updates

1ShowcaseTool updates itself with electron-updater. Each release carries `latest-mac.yml`, `latest-windows.yml` and `latest-linux.yml`; the app reads the one for your platform, downloads the new build (the ZIP on macOS, the setup `.exe` on Windows, the AppImage on Linux) and checks its SHA-512 before installing. You can check, download and relaunch into a new version from Settings ▸ About. The `.deb` is not in the update feed, so install new versions of it by hand. Free installs always get updates; Pro licences include 12 months of them. Only published releases are served; drafts are not.

## System requirements

- **macOS:** 13 Ventura or later, on Apple silicon or Intel. Desktop capture needs the Screen Recording permission. Continuous video capture, microphone and pause in the auto and manual recorders need macOS 15; the auto screen recorder and OCR mask suggestions are macOS-only.
- **Windows:** 10 or later, 64-bit.
- **Linux:** 64-bit (x86_64) with glibc, as a `.deb` or an AppImage.
- **Browser recorder:** Chrome 120 or later. The extension is loaded from a folder the app exports (Settings ▸ Browser extension), not from the Chrome Web Store.
- **Agent access:** Node.js 18 or newer on the coding agent's `PATH`.

## Pricing

- **Free:** $0, no account and no time limit. Every recorder, the full redaction suite and review gate, every exporter, the studio, Music Studio, 3D Mockup and 3D World. Your first 10 guides export without a mark; after that, and on every screenshot, mockup and world, free exports carry "Made with 1ShowcaseTool".
- **Pro:** one payment of $29 for one device, $59 for three or $89 for five, with 12 months of updates; the version you have keeps working after that. Never watermarked, plus video look presets, caption and annotation styling, extra guide languages, Compose with AI, all six music moods and hiding the attribution line.
- A StoicSoft bundle key also activates Pro.

Details on [1showcasetool.com/pricing](https://1showcasetool.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1showcasetool-releases/issues)
- **Email:** [hello@stoicsoft.com](mailto:hello@stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
