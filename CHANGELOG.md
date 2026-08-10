# Changelog

All notable public release changes for [1ShowcaseTool](https://1showcasetool.com) are tracked here.
Each entry corresponds to a [GitHub Release](https://github.com/stoicsoft/1showcasetool-releases/releases) with downloadable builds.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

Nothing published yet. This repository is the destination for 1ShowcaseTool builds; the first release will appear here.

## 0.1.0 — Initial release track

The v1 scope: record a flow, redact it, generate a guide, and either export it or hand it over and let the overlay walk someone through it.

### Recording

- Browser recorder as a Chrome MV3 extension — clicks, keystrokes, navigations and page state, each step carrying an ordered selector list and a cropped screenshot
- Ten developer portals pre-approved; every other site is a per-site grant approved in Chrome's own dialog, with no wildcard in the extension's required permissions
- Desktop recorder for flows that leave the browser — display, window or dragged-out region, with an explicit target chosen before recording starts
- Continuous video capture on macOS 15 via a native ScreenCaptureKit helper, falling back to still capture elsewhere
- Pause closes a recording segment rather than marking a range to trim, so paused moments are never written to disk
- The two recorders are mutually exclusive, guarded on both sides

### Redaction

- Layer 1 destroys credential-shaped fields inside the page before any bytes are captured
- Layer 2 overwrites stored pixels and stored values; fills are opaque rectangles, never blur
- A mandatory review pass gates generation, export and publish, and any edit to a session clears the acknowledgement
- Values can be masked into named placeholders that the follow-along overlay fills in later
- A separate review gate for captured footage, cleared only by edits that change what actually ships
- Guide files are structurally incapable of carrying a secret — schema validation rejects one rather than stripping it

### Generation

- Runs through an installed agent CLI — Claude Code, Codex, Gemini, Kimi, Amp, OpenCode, Qwen, Antigravity, Cline, Grok, Hermes, Cursor or Aider
- Or through your own API key for Anthropic, OpenAI, Gemini, Azure OpenAI, or any OpenAI-compatible endpoint
- Generation is never automatic; it runs when you ask for it
- Customisation panel for annotations, branding, document type, narration and video look
- Annotation placement comes from the element box measured during recording, never from the model
- Multi-language output, each language a separate guide, with selectors and placeholders left untranslated

### Following a guide

- Overlay points at the next target, nudges a wrong click, and offers "take me back" on the wrong page
- Model-backed help when a follower is stuck
- Value harvesting delivers a produced key straight into the field it belongs to, over localhost, on explicit confirmation each time
- Desktop-recorded guides are documentation only and are never replayable

### Studio and export

- Screen-recording studio with trim, automatic camera, redrawn cursor, backgrounds and destructive masks
- Export composites masks into new frames, so the exported file never contained those pixels
- Markdown, self-contained HTML, animated walkthrough and MP4 exporters
- MP4 encoding through WebCodecs with no external binary and no child process
- Export is a deterministic seek loop, so the same take renders identically on any machine

### Licensing and privacy

- Free tier blocks nothing: every recorder, the whole redaction suite and every exporter work unlicensed, with the first ten guides exporting clean
- Pro removes the watermark and unlocks annotation styling, video look presets, extra languages and hiding the attribution line
- Pro settings are clamped to defaults on free rather than refused
- Redaction can never be gated by a licence
- Local SQLite storage, with credentials and licence material in the OS keychain
- Raw footage has no export path and is swept after 7 days

### Platforms

- macOS on Apple Silicon and Intel
- Windows x64

Linux packaging is on the roadmap.
