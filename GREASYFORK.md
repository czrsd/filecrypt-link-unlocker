# FileCrypt Auto-Bypass & Decrypter (Link Extractor)

Extract original download links from Filecrypt containers directly in your browser while keeping ads and popups out of the way. Copy the extracted list straight into JDownloader or save it as a TXT file.

## Features

* **Direct link extraction:** Pulls the original download URLs from supported Filecrypt containers into one panel. When bulk Click'n Load data is missing, it falls back to resolving individual Filecrypt link pages two at a time.
* **Ad and popup removal:** Strips inline banners above the link table alongside ad boxes next to captchas. It also blocks fullscreen intro popups and Click'n Load gate modals from DDownload and Duckier as well as Rapidgator's `fiIItheadblockqueue*` banners, clearing any leftover page scroll lock. Keep your regular ad blocker running for network filtering.
* **Hoster filtering:** Multi-host containers show filter buttons per hoster. Click a hoster to select its links alone (Ctrl/Command-click toggles it).
* **Selection and export:** Pick links with checkboxes or Shift-click a range, then copy the selection or export it as TXT. Per-row **Copy** buttons plus **Select all** and **Clear** are built in while exact duplicate URLs are dropped.
* **Mirror and episode tracking:** Updates automatically when you switch mirrors or pick a different season/episode. Outdated requests are cancelled so old links never mix into the list.
* **Clean panel:** Renders inside Shadow DOM below Filecrypt's button row (or floats at the bottom when absent) and remembers whether you collapsed it.
* **Session cache:** Caches extracted results in `sessionStorage` for 30 minutes per container and selection. Use **Retry** anytime to reload links.
* **Sanitized diagnostics:** Export a JSON diagnostic report when troubleshooting. Nothing is sent automatically while sensitive data such as cookies or decryption keys is left out.

## Supported pages and filehosters

Configured for HTTPS container pages across Filecrypt (`.cc` / `.to` / `.co` including subdomains). Containers behind an unsolved captcha or DLC-only containers cannot be decrypted until unlocked.

Extracted links work with whatever filehoster the container uses (such as Rapidgator or DDownload). The script only decrypts URLs stored by Filecrypt without bypassing hoster speed limits or account rules.

## Keyboard shortcuts

Shortcuts work anywhere on the page even while the panel is collapsed (use Command instead of Ctrl on macOS):

* **Ctrl + A:** Select all links (or clear the selection if everything is checked).
* **Ctrl + Shift + A** or **Escape:** Clear the selection.
* **Ctrl + C:** Copy selected links without overriding highlighted page text.
* **Ctrl + S:** Export selected links as TXT.
* **Up / Down** or **Home / End** on a checkbox: Move focus between link checkboxes.
* **Space:** Toggle the focused checkbox.
* **Tab / Shift + Tab:** Move between controls.
* **Shift-click:** Select or deselect a range of links.

Text fields keep their normal shortcuts. Open **Keyboard shortcuts** inside the panel whenever you want a quick reminder.

## Installation

1. Install [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/).
2. Allow the extension to run userscripts if your browser prompts you.
3. Click **Install this script** and confirm in your userscript manager.
4. Open a Filecrypt container and solve any captcha or password prompt on the page.

---

[Source code and issue tracker on GitHub](https://github.com/czrsd/filecrypt-link-unlocker)
