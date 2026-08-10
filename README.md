<p align="center">
  <img src="images/icon.png" alt="1ShowcaseTool" width="120">
</p>

<h1 align="center">1ShowcaseTool</h1>

<p align="center"><strong>Click through your app once and get a walkthrough.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1showcasetool-releases/releases/latest"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS-000000?style=for-the-badge&logo=apple"></a>
  <a href="https://github.com/stoicsoft/1showcasetool-releases/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows"></a>
  <a href="https://1showcasetool.com"><img alt="Website" src="https://img.shields.io/badge/Website-1showcasetool.com-2563EB?style=for-the-badge"></a>
</p>

---

This repository hosts the release artifacts and release notes for [1ShowcaseTool](https://1showcasetool.com) — a desktop app that records a setup flow once and turns it into a step-by-step guide someone else can actually follow.

> **Local-first.** Recordings, screenshots, guides and credentials stay on your machine. Nothing leaves it unless you export or publish.

---

## What it does

Writing setup documentation is the part nobody does. You perform the flow anyway — connect the API, create the key, paste it into the right field — so 1ShowcaseTool records that performance and turns it into the document.

| Step | What happens |
|------|--------------|
| **Record** | Click through the flow once. Every click, keystroke, navigation and page state is captured with an ordered list of selectors and a cropped screenshot. |
| **Redact** | Secrets are destroyed at capture time, then a mandatory review pass opens. Paint over anything that shouldn't ship, mask values into named placeholders, drop steps. |
| **Explain** | Say what you did, who it's for, and what matters. This is most of what separates a usable guide from a list of clicks. |
| **Generate** | Trace + screenshots + your prompt go to your AI agent CLI or your own API key, and come back as a guide. |
| **Follow** | An overlay points at the next target, nudges a wrong click, offers "take me back" on the wrong page, and asks the model for help when someone is stuck. |
| **Harvest** | At a step that produces a value — an API key, a client ID — the overlay offers to send it straight into the field it belongs to, on explicit confirmation, every time. |

---

## Two recorders

**Browser recorder.** A Chrome MV3 extension records web flows with the DOM intact — which is what makes selectors, live correction and value harvesting possible. Ten developer portals ship pre-approved; anything else is a per-site grant you approve in Chrome's own dialog. The manifest carries **no wildcard host permission** and never `<all_urls>`.

**Desktop recorder.** For flows that leave the browser — a native installer, a desktop client, a terminal. Capture a display, a window, or a dragged-out region. On macOS it uses a native ScreenCaptureKit helper; each click becomes a guide step.

**Screen recorder & studio.** The same capture, pointed at a different product: record a take, then trim it, apply an automatic camera, redraw the cursor, add a background, mask what shouldn't ship, and export MP4.

---

## Redaction is destructive, and it gates everything

This is the part the product is built around, not a feature bullet.

- **Two layers.** Layer 1 runs inside the page *before any bytes leave it*. Layer 2 overwrites stored pixels and stored values.
- **Fills are opaque rectangles, never blur.** Blur is a visual effect; this is a destruction primitive. There is no "unredact".
- **A review gate blocks everything downstream.** Generation, export and publish all refuse until you acknowledge the review, and any edit to a session clears that acknowledgement.
- **A guide file structurally cannot carry a secret.** Schema validation rejects a smuggled value rather than stripping it.
- **Exported footage is re-encoded with the masks filled in**, so the file you hand over never contained those pixels.
- **The redaction manifest is never hidden.** Whitelabel drops our name from an export; it never drops the record of what was masked. Someone auditing a guide they were handed can always see it.

---

## Exports

| Format | Notes |
|--------|-------|
| **Markdown** | Plain, portable, drops into any docs site. |
| **Self-contained HTML** | One file, no external fetches — logos are embedded, not linked. |
| **Animated walkthrough** | A deterministic HTML timeline, seeked frame by frame. |
| **MP4** | WebCodecs → MP4. No FFmpeg, no external binary, no child process. |

Guides can be generated in more than one language. Each extra language is a separate guide — the prose is translated, the selectors, URL patterns and placeholders never are.

---

## Bring your own AI

Generation runs through whichever transport you already have:

- **An agent CLI you've installed and authenticated** — Claude Code, Codex, Gemini, Kimi, Amp, OpenCode, Qwen, Antigravity, Cline, Grok, Hermes, Cursor or Aider.
- **Or your own API key** — Anthropic, OpenAI, Gemini, Azure OpenAI, or any OpenAI-compatible endpoint.

Both paths produce the same guide. The key path exists so the app is usable without a terminal. Keys live in the OS keychain, never in plaintext config, and generation is never automatic — it runs when you ask for it.

---

## Pricing

**The free tier blocks nothing.** Every recorder, the entire redaction suite and every exporter work unlicensed. Pro is **$29 once** — no subscription, no trial clock — and includes 12 months of updates. The app keeps working after that; you just stop receiving new versions unless you renew.

| | Free | Pro — $29 once |
|---|---|---|
| Recorders — browser, desktop, studio | ✅ | ✅ |
| Full redaction suite and review gate | ✅ | ✅ |
| Every exporter — Markdown, HTML, walkthrough, MP4 | ✅ | ✅ |
| Clean exports | First 10 guides | Unlimited |
| Annotation styling, video look presets | Defaults | ✅ |
| Extra languages, hiding the attribution line | — | ✅ |

Past ten guides, a free install still exports — the assets simply carry a watermark. Pro settings are **clamped to defaults, never refused**: pick a colour on free and you still get a guide, with a note saying the default was used.

Charging for redaction would be indefensible, so nothing in the licence can gate it.

---

## Platforms

| Platform | Architecture | Release asset |
|----------|--------------|---------------|
| macOS | Apple Silicon (arm64) | `.dmg` |
| macOS | Intel (x64) | `.dmg` |
| Windows | x64 | `.exe` installer |
| Linux | Roadmap | Not packaged yet |

electron-builder produces these names from the app source:

```
1ShowcaseTool-<version>-arm64.dmg      # macOS Apple Silicon
1ShowcaseTool-<version>.dmg            # macOS Intel
1ShowcaseTool Setup <version>.exe      # Windows x64 installer
```

When auto-updates are enabled in the desktop source, the generated update manifests (`latest-mac.yml`, `latest.yml`) get attached to the same GitHub Release and the app reads its update feed from this repository.

---

## System requirements

| | Minimum |
|---|---|
| **macOS** | 11 Big Sur or later. Screen Recording permission is required for the desktop recorder. Continuous video capture, microphone narration and pause need **macOS 15**; on older versions the desktop recorder falls back to still capture. |
| **Windows** | Windows 10 or later, x64. |
| **Browser recorder** | Chrome 120 or later. |
| **Hardware** | 4 GB RAM (8 GB recommended), 500 MB disk space. Video export benefits from a hardware H.264 encoder. |

Packaged builds bundle everything they need — no Node.js or developer toolchain required.

---

## Getting started

1. **Download** the build for your platform from [Releases](https://github.com/stoicsoft/1showcasetool-releases/releases/latest).
2. **Pick a transport** — sign in to an agent CLI you already use, or paste an API key in Settings.
3. **Load the browser extension** if you want to record web flows, and press **Connect** in its popup. Pairing needs one human approval in the app window, once per install.
4. **Record a flow**, review and redact what was captured, and acknowledge the gate.
5. **Describe what you did**, then generate.
6. **Export** it, or hand it to someone and let the overlay walk them through it.

---

## Verifying downloads

Download only from [this repository's Releases page](https://github.com/stoicsoft/1showcasetool-releases/releases) or from [1showcasetool.com](https://1showcasetool.com). Each release lists the SHA-256 of every asset in its notes — check it before you install:

```sh
shasum -a 256 1ShowcaseTool-<version>-arm64.dmg   # macOS
certutil -hashfile "1ShowcaseTool Setup <version>.exe" SHA256   # Windows
```

macOS builds run under the hardened runtime with only the entitlements the recorder needs — microphone input and JIT — and the native capture helper inherits them so it stays inside 1ShowcaseTool's own permission grant rather than prompting separately.

> **Note on the current track.** Builds on this track are not yet Developer ID signed or notarized, so macOS Gatekeeper and Windows SmartScreen will warn on first run. On macOS, open the app from Finder's right-click → **Open**. Signing and notarization land before the first stable release; this note comes down when they do.

---

## Privacy

- Guides, screenshots, recordings and settings live in a local SQLite database and a local media directory.
- API keys and licence material live in the macOS Keychain or Windows Credential Manager, consolidated into a single vault item. The database stores non-secret configuration only.
- Raw footage has no export path at all. It stays in the app's private directory until an export composites it into new frames, and anything nobody returns to is deleted after 7 days.
- Outbound network requests go to the AI provider you configured and, for a licensed install, the licence server. Nothing else.

---

## FAQ

<details>
<summary><strong>Does my recording go to the cloud?</strong></summary>

No. Recording, redaction, editing and export all run on your machine. The only thing that leaves is the generation request — your trace, screenshots and prompt — sent to the AI provider you chose. If you use a local agent CLI, that request goes wherever that CLI is already configured to send it.
</details>

<details>
<summary><strong>What stops a password ending up in a guide?</strong></summary>

Three things, in order. Credential-shaped fields are destroyed in the page before the screenshot is taken. A mandatory review pass shows you everything that was captured and refuses to let you generate, export or publish until you acknowledge it. And the guide file's schema has no field that can carry a value — a smuggled one fails validation rather than being quietly stripped.
</details>

<details>
<summary><strong>Can someone replay a desktop recording?</strong></summary>

No. Guides from the desktop recorder are documentation, not automation — there is no DOM to point at, so live correction and harvesting only apply to browser recordings. The app enforces that in three separate places rather than relying on you to know it.
</details>

<details>
<summary><strong>Do I need to keep paying to keep the app?</strong></summary>

No. A Pro licence is a one-time purchase with a one-year window for updates. The version you have keeps working after that; you just stop receiving new ones until you renew.
</details>

<details>
<summary><strong>Why is there a watermark on my export?</strong></summary>

A free install exports its first ten guides clean. Past that, exports carry a small mark. It is resolved at export time, not stamped on the guide — buying a licence makes the very next export clean, with nothing to regenerate.
</details>

<details>
<summary><strong>Is Linux supported?</strong></summary>

Not yet. The current targets are macOS and Windows.
</details>

---

## Support

- **Issues** — [GitHub Issues](https://github.com/stoicsoft/1showcasetool-releases/issues)
- **Changelog** — [CHANGELOG.md](CHANGELOG.md)
- **Email** — [hello@stoicsoft.com](mailto:hello@stoicsoft.com)

## Links

- **Website** — [1showcasetool.com](https://1showcasetool.com)
- **Pricing** — [1showcasetool.com/pricing](https://1showcasetool.com/pricing)
- **Releases** — [GitHub Releases](https://github.com/stoicsoft/1showcasetool-releases/releases)

## License

1ShowcaseTool is proprietary software. See [1showcasetool.com/terms](https://1showcasetool.com/terms) for terms.

---

## Keywords

step-by-step guide generator, screen recording to documentation, interactive walkthrough, software onboarding, SOP generator, runbook generator, click-through documentation, browser recorder, desktop screen recorder, screenshot annotation, automatic redaction, credential redaction, local-first desktop app, BYOK AI, agent CLI, guided walkthrough overlay, onboarding automation, API setup guide, developer portal documentation, MP4 export, self-contained HTML export, Electron app, macOS, Windows, StoicSoft

---

<p align="center">
  <strong>Do the flow once. Hand over the guide.</strong><br>
  <a href="https://1showcasetool.com">1showcasetool.com</a>
</p>

<p align="center">Built with care by <a href="https://stoicsoft.com">StoicSoft</a></p>
