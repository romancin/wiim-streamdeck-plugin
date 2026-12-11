# HANDOFF — WiiM Controller Stream Deck Plugin

Snapshot of the project state so development can continue without prior context.
Last updated: 2026-12-05 · Current version: **1.0.12** · Branch: `main` (clean)

## What this is

An Elgato Stream Deck plugin ("Wiim Controller") that controls WiiM network
audio players (WiiM Mini, Pro, Pro Plus, Ultra, Amp, …) over the local
**LinkPlay HTTPS API** (`/httpapi.asp`) and **UPnP/SOAP** (port 49152) for
album art. It is a **Node.js plugin** (Stream Deck SDK v3, Node 20 runtime,
requires Stream Deck 6.9+).

Upstream: `git@github.com:romancin/wiim-streamdeck-plugin.git` (author: Román Martín, MIT license).

## Current state (v1.0.12)

Implemented and released:

| Action | UUID suffix | Notes |
|---|---|---|
| Play / Pause | `playpause` | toggles based on polled state |
| Next / Previous | `next` / `prev` | |
| Volume Up / Down | `volup` / `voldown` | adjustable step (1–20) |
| Mute | `mute` | 2-state button |
| Now Playing | `nowplaying` | artist + track title + album art with service banner |
| Input Cycle | `inputcycle` | WiFi, BT, Line In, Phono, Optical, HDMI, USB; per-button enabled list; Phono hidden unless device is WiiM Ultra |
| Preset | `preset` | triggers WiiM Home app presets (slots 1–12) |
| Output Cycle | `outputcycle` | Optical/SPDIF, Line Out, Coaxial |
| Now Playing Dial | `dial` | Stream Deck + encoder only; rotate = volume or track skip, push = mute or play/pause; album art on LCD; optional marquee text scroll |

Also: English + Spanish localization, per-plugin global settings (device IP),
"Test Connection" in every Property Inspector, automated GitHub release
pipeline (currently stamped through v1.0.12; tags up to v1.0.12 exist).

## Repository layout

```
com.romancin.wiim.sdPlugin/     ← the plugin bundle (this folder becomes the .streamDeckPlugin)
  plugin.js                     ← ENTIRE backend, ~970 lines, vanilla Node.js, only dep: ws
  manifest.json                 ← 11 actions, SDKVersion 3, Node 20, MinVersion 6.9
  inspector.html                ← PI for playback/volume/mute/now-playing actions
  inspector-input.html          ← PI for Input Cycle (source checkboxes from device)
  inspector-preset.html         ← PI for Preset (slot list from device + custom button name)
  inspector-output.html         ← PI for Output Cycle
  inspector-dial.html           ← PI for the Stream Deck + dial
  layouts/wiim-dial-volume.json ← feedback layouts for the dial LCD
  layouts/wiim-dial-track.json
  en.json / es.json             ← Stream Deck localization strings
  imgs/                         ← icons (svg @1x/@2x + plugin icons)
  package.json                  ← only dependency: ws ^8.18.0
.github/workflows/release.yml   ← automated release on every push to main
README.md, LICENSE, docs/
```

There is **no build step, no framework, no tests**. Inspectors are plain
HTML/JS talking to the Stream Deck app over their own WebSocket.

## Architecture quick map (plugin.js)

- **Transport to Stream Deck**: `connectStreamDeck()` opens `ws://127.0.0.1:<port>`
  (port from `-port` CLI arg), registers with `-registerEvent`/`-pluginUUID`,
  reconnects every 2s on close.
- **Global state**: single `state` object; per-button data keyed by context id
  in `state.contexts.<action>` (Sets) plus settings maps
  (`cycleSettings`, `presetSettings`, `outputCycleSettings`, `dialSettings`, …).
- **Polling**: `startPolling()` runs `getPlayerStatus` every 3 s while any
  action context is registered; polling stops when the last context disappears.
  Device model fetched once via `getStatusEx` (`state.deviceProject`).
- **WiiM commands**: `wiimCmd(command)` → `https://<ip>/httpapi.asp?command=…`
  with a 3 s AbortController timeout. TLS verification is globally disabled
  (`NODE_TLS_REJECT_UNAUTHORIZED = "0"`) because WiiM devices use self-signed certs.
- **Album art**: UPnP SOAP `GetPositionInfo` (port 49152) → `upnp:albumArtURI`
  (HTML-encoded DIDL-Lite) → fetch image → base64 → composited into SVG with a
  vendor banner (`compositeArtWithVendor`) / rounded corners for the dial
  (`roundedArtWithVendor`).
- **Presets (firmware quirk)**: `getPresetInfo` (HTTPS) returns named presets on
  older firmware; newer firmware stores WiiM Home app presets as *routines* that
  are not listed there, so `fetchKeyMappingPresets()` falls back to SOAP
  `GetKeyMapping` (PlayQueue service) to detect which of slots 1–12 are filled —
  **names are unavailable** in that case, hence the "Button name" field in the PI.
  Trigger is `MCUKeyShortClick:<slot>`.
- **Inputs**: `ALL_SOURCES` catalog; `MODE_TO_ID` maps `getPlayerStatus.mode`
  to source ids and handles **numeric mode strings on newer firmware**
  (e.g. `"54"` = Phono on WiiM Ultra). `PHONO_MODELS` gates the Phono source.
- **Dial**: `setFeedbackLayout` switches between volume/track LCD layouts;
  marquee scrolling is implemented in plugin.js (`marqueeView`, 280 ms tick,
  `TITLE_VISIBLE=13`, `SUBTITLE_VISIBLE=18`) and only runs when any dial has
  `scrollText` enabled.
- **Inspector protocol** (`sendToPlugin` → plugin): `saveSettings`,
  `saveOutputSettings`, `saveDialSettings`, `savePresetSettings`,
  `testConnection`, `getSources`, `getPresets`, `getOutputs`.
  Plugin replies via `sendToPropertyInspector` with: `sourceCatalog`,
  `presetCatalog`, `outputCatalog`, `testResult`.
- **i18n**: hardcoded `I18N` object in plugin.js (en/es), language from
  `-info` JSON arg. `en.json`/`es.json` cover the Stream Deck UI strings.

## Release process (important — automated)

`.github/workflows/release.yml` runs on **every push to main**:

1. `paulhatch/semantic-version` decides the bump: patch by default,
   **minor** if the commit message contains `(MINOR)`, **major** for `(MAJOR)`.
2. Stamps the new version into `manifest.json` (first `"Version"` occurrence
   only — the `Nodejs.Version` must not be touched), `plugin.js` header/log,
   and `package.json`/`package-lock.json` (via `npm version`).
3. Commits `chore: bump version to X [skip ci]`, tags `vX`, builds
   `com.romancin.wiim.streamDeckPlugin` (zip of the `.sdPlugin` folder),
   publishes a GitHub Release.

So: **never bump versions manually**; choose the bump via the commit message
marker instead. Commits whose message contains `[skip ci]` do not trigger a
release (that's what the bot's own bump commits use).

## Build / run locally

```bash
cd com.romancin.wiim.sdPlugin
npm install --production        # only dependency is "ws"
cd ..
zip -r com.romancin.wiim.streamDeckPlugin com.romancin.wiim.sdPlugin/ -x "*.DS_Store"
```

Double-click the `.streamDeckPlugin` to install (or use the dev flow of putting
the `.sdPlugin` folder into the Stream Deck plugins directory, e.g.
`~/Library/Application Support/Elgato/StreamDeck/Plugins` on macOS, and
restarting the Stream Deck app). Debug logs are visible with
`Nodejs.Debug: enabled` (already set) in the Stream Deck plugin log directory.

**Testing requires physical hardware**: a WiiM device on the same LAN and a
Stream Deck. There is no simulator/harness; verify manually against a device.

## Known issues / stale spots / next steps

1. **README is stale after the plugin rename** (`com.wiim.streamdeck` →
   `com.romancin.wiim`): the "Installation" download filename and the whole
   "Building from source" section still reference the old folder and artifact
   names. Fix these first.
2. `package.json` `"name"` is still `com.wiim.streamdeck` (cosmetic; CI only
   rewrites `version`).
3. Dial layout JSON `id` fields still read `com.wiim.streamdeck.wiim-dial-*`
   (likely harmless, but worth cleaning up).
4. No tests and no linting; changes are validated manually on hardware.
5. Firmware variance is the biggest ongoing risk: mode strings, preset naming,
   and project identifiers differ between WiiM models/firmware generations.
   Defensive parsing (`MODE_TO_ID`, dual-case field names, fallbacks) is the
   established pattern — keep it when adding features.
6. Possible future work (not committed anywhere): more actions (EQ/preset
   editing, grouping multi-room sync), additional languages, HTTPS art for
   services that need auth, multi-device support (single IP is global today).