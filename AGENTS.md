# AGENTS.md — guidance for AI coding agents

Instructions for agents (or humans) working in this repository. Read
`HANDOFF.md` first for project state; this file covers *how* to work here.

## Project in one paragraph

Stream Deck plugin ("Wiim Controller") for WiiM network audio players. A single
vanilla-JavaScript Node.js backend (`com.romancin.wiim.sdPlugin/plugin.js`, ~970
lines) talks to the Stream Deck app over a local WebSocket and to the WiiM
device over the LinkPlay HTTPS API plus UPnP/SOAP for album art. Property
Inspectors are plain HTML files with inline JS. No framework, no bundler, no
TypeScript, no tests. Keep it that way unless asked otherwise.

## Hard rules

1. **Never bump versions manually.** Releases are automated by
   `.github/workflows/release.yml` on every push to `main`. Version bump is
   chosen by commit message: default = patch, `(MINOR)` = minor, `(MAJOR)` =
   major. The CI stamps versions into `manifest.json` (only the top-level
   `"Version"` key — never `Nodejs.Version`), `plugin.js` (header comment +
   connection log line), and `package.json`/`package-lock.json`.
2. **Do not add dependencies casually.** The only runtime dependency is `ws`.
   The plugin bundles `node_modules` into the release zip, so every dependency
   increases package size and install risk. Prefer Node built-ins (`fetch`,
   `AbortController`, `Buffer` are all available on the SD's Node 20).
3. **Match the existing single-file style.** `plugin.js` is intentionally one
   file with section banner comments (`// ─── Section ───`). Add new features in
   the appropriate section rather than splitting files, unless the user asks
   for a refactor.
4. **No new build tooling.** No TypeScript, no linters, no test runners unless
   explicitly requested.

## Conventions to follow

- **Style**: 2-space indent, double quotes, `const` arrow-function helpers,
  `state` object for all mutable plugin state, per-button data keyed by
  Stream Deck context id. Follow the surrounding code exactly.
- **WiiM requests**: always go through `wiimCmd()` (3 s timeout via
  `AbortController`); raw `fetch` to the device only for the UPnP/SOAP calls
  (`fetchAlbumArtURI`, `fetchKeyMappingPresets`) which follow their existing
  timeout pattern.
- **Firmware tolerance is sacred.** WiiM firmwares differ: `mode` can be a
  symbolic name or a numeric string (`"54"` = Phono), metadata fields come in
  two casings (`Title`/`title`), preset names exist only on older firmware
  (hence the `getPresetInfo` → `GetKeyMapping` fallback and the manual
  "Button name" setting). When touching anything that parses device responses,
  keep every fallback path working and add tolerant mappings (see `MODE_TO_ID`,
  `decodeWiimString`).
- **Model gating**: device capabilities vary per model (`state.deviceProject`
  from `getStatusEx`, e.g. `PHONO_MODELS` for the WiiM Ultra). Gate model-
  specific features the same way and filter stale saved settings at runtime.
- **Stream Deck messages**: use `sendToStreamDeck()` / `sendToPropertyInspector()`.
  Button updates go through `sendToStreamDeck` with `setTitle`/`setImage`/
  `setState`/`setFeedback`. New actions must be added to: `manifest.json`
  (Actions array), `ACTION_KEY` map, `handleKeyDown` (or the dial handlers),
  `state.contexts`, and the update loops in `updateAllButtons()`.
- **Inspectors**: copy the structure of an existing `inspector-*.html`
  (same WebSocket handshake with `registerEvent`/`uuid`, `sendToPlugin`
  helper, dark theme CSS). New PI events must be handled in
  `handleInspectorMessage()` in plugin.js. Reply catalogs (`getSources`,
  `getPresets`, `getOutputs` pattern) so the UI reflects live device state.
- **i18n**: user-facing strings in plugin.js go in the hardcoded `I18N` object
  (en + es); UI strings in `en.json`/`es.json`. Add both languages for any new
  string. Detect language via `SD_LANG`.
- **Dial/LCD work**: layouts live in `layouts/*.json` and are switched with
  `setFeedbackLayout`; icons sent to the LCD are SVG data URIs (see
  `roundedArtWithVendor`, `getDialPlaceholderIcon`). Dial text widths are
  fixed: `TITLE_VISIBLE=13`, `SUBTITLE_VISIBLE=18`.

## Security/privacy notes

- `NODE_TLS_REJECT_UNAUTHORIZED = "0"` at the top of plugin.js is deliberate
  (WiiM self-signed certs). Do not "fix" it; do not extend TLS bypasses.
- The device IP is stored in Stream Deck global settings. Don't log full IPs
  more than the existing debug lines do.

## Workflow

- Repo is small and flat; everything relevant is in
  `com.romancin.wiim.sdPlugin/`. `docs/` only holds the README screenshot.
- Before committing, re-verify version consistency is *not* your job (CI does
  it), but do not leave `manifest.json`, `plugin.js` header, and `package.json`
  versions in conflict if you must edit them.
- There are no automated checks. Validate changes by reasoning through the
  code paths and, if hardware is available, by installing the built
  `.streamDeckPlugin` (see HANDOFF.md "Build / run locally"). State clearly in
  your response what could and could not be verified without a physical WiiM
  device.
- Commit messages: imperative, concise (see `git log`). Add `(MINOR)`/`(MAJOR)`
  only when the user asks for that bump level. Avoid `[skip ci]` — it would
  suppress a release the user may be expecting.

## Known traps

- `manifest.json` has two `"Version"` keys (`"Version"` and `"Nodejs.Version"`).
  Only the first is the plugin version; the CI sed deliberately targets it.
- `package-lock.json` exists and is stamped by CI (`npm version`); if you edit
  `package.json` by hand, keep the lock in sync or let CI regenerate it.
- The README's build instructions still reference the old UUID
  (`com.wiim.streamdeck`) — outdated; the real folder/artifact is
  `com.romancin.wiim`. Fix when touching docs.
- Polling lifecycle: `startPolling()` clears any existing interval and is
  called from several places (settings save, `willAppear`, global settings).
  Keep it idempotent; never add a second polling mechanism.
- Contexts are Sets; always clean up in `unregisterContext` when adding new
  per-context state, or you leak state across profile switches.