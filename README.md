# FileCrypt Auto-Bypass & Decrypter (Link Extractor)

[Website and installation](https://filecrypt.czrsd.com/) · [Greasy Fork](https://greasyfork.org/en/scripts/548711-filecrypt-link-unlocker)

Extract original download links from Filecrypt containers directly in your browser while keeping ads and popups out of the way. Copy the link list into a download manager or save it as a TXT file.

## Installation

1. Install [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/).
2. Allow the extension to run userscripts if your browser requires it.
3. Install from Greasy Fork or open `script.user.js` directly in your userscript manager.
4. Open a Filecrypt container and complete any captcha or password prompt on the page.

Configured for HTTPS container pages on Filecrypt (`.cc` / `.to` / `.co` including subdomains). Support can vary if Filecrypt changes the page layout.

### Browser compatibility

Requires a supported browser with Violentmonkey (2.10+) or Tampermonkey (4.18+), or Safari Userscripts on macOS and iOS:

| Browser | Minimum version | Notes |
| --- | --- | --- |
| Chrome / Brave | 116+ | Tested on Chrome |
| Edge | 116+ | Desktop and Android |
| Firefox | 128+ | Desktop and Android (`CSS.registerProperty` requirement) |
| Opera | 102+ | Chromium 116+ base |
| Safari | 17.4+ | macOS and iOS/iPadOS via Userscripts or Tampermonkey |

## How extraction works

1. Checks `sessionStorage` first and reuses matching results under 30 minutes old.
2. Decodes embedded `CNLPOP(...)` payloads when available, falling back to `jk`/`crypted` or plain URL form fields.
3. Requests and decodes `_CNL` data from the current Filecrypt origin when a season or episode is selected.
4. Resolves individual `/Link/...` pages two at a time when bulk data is missing, reading explicit HTML meta refreshes and literal JS redirects without running response scripts.

AES-CBC decryption runs locally through the browser's Web Crypto API. Requests keep your active Filecrypt session and stop before following redirects to another origin.

## Features

- Copy your checked links to the clipboard or export the selection as TXT (individual **Copy** buttons sit on each row). Use checkboxes or Shift-click ranges alongside **Select all** and **Clear** to adjust what gets exported.
- Filter links by hoster when a container spans multiple hosts (click to pick one host or Ctrl/Command-click to toggle).
- Remove DDownload and Duckier ads (inline banners above the link table plus captcha ad boxes) alongside `fiIItheadblockqueue*` Rapidgator banners using modular cleaner rules. Intro popups and Click'n Load gate overlays are closed automatically without leaving scroll locks behind. Keep your usual ad blocker active for network filtering tho.
- Preserve full URLs (including query strings and fragments) in their original container order while dropping exact duplicates.
- Track mirror or season/episode switches, cancelling stale requests and storing separate cache entries.
- Render in an isolated Shadow DOM panel below Filecrypt's button row (or float at the bottom with 16px margins when absent) and remember your collapsed state per origin.
- Retry extraction manually or download JSON diagnostics report when you have issues which can be sent to me.

Extraction only returns links provided by Filecrypt. Hoster download limits and account rules still apply. DLC-only containers cannot be decrypted locally.

## Keyboard shortcuts

Shortcuts work across the Filecrypt page even while the panel is collapsed (use Command instead of Ctrl on macOS).

| Shortcut | Action |
| --- | --- |
| Ctrl + A | Select all links (or clear if everything is selected) |
| Ctrl + Shift + A or Escape | Clear the link selection |
| Ctrl + C | Copy selected links (keeps highlighted text copy behavior) |
| Ctrl + S | Export selected links as TXT |
| Up / Down on a checkbox | Focus the previous or next link checkbox |
| Home / End on a checkbox | Focus the first or last link checkbox |
| Space on a checkbox | Toggle it |
| Tab / Shift + Tab | Move between controls |

Shortcuts ignore text inputs and leave highlighted page text copyable. You can also view this table under **Keyboard shortcuts** inside the panel.
