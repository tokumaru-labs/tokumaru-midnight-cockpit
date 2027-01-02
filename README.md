English | [日本語](README.ja.md)

# Tokumaru Midnight Cockpit

**Publisher:** Tokumaru Labs

**License:** GPL-3.0-only for the source files (`manifest.json`, `README.md`). See [LICENSE](./LICENSE) and [TRADEMARKS.md](./TRADEMARKS.md) for brand-name terms.

![Night runway artwork above Chrome's deep navy frame and blue active tab](store/en/01-night-approach.png)

[Compare the default and themed tab bars](store/en/02-theme-comparison.png)

## Get the theme

| Distribution | Version | How to install |
| --- | --- | --- |
| [Chrome Web Store](https://chromewebstore.google.com/detail/tokumaru-midnight-cockpit/beojajgnobiaklkccnjlnpndbdcbebke) | v0.1.2 · January 1, 2027 (Japan time) | Open the listing on a computer and select **Add to Chrome**. |
| [GitHub release](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/releases/tag/v0.1.1) | v0.1.1 | Download and extract the ZIP, then follow the manual steps below. |

Prefer a lighter tab strip? [Tokumaru Daylight Stillwater - Mist](https://chromewebstore.google.com/detail/tokumaru-daylight-stillwa/nhmedpgoaajadlkaeaicadpoigmadgno) pairs lavender-blue tabs with a pale sky-blue New Tab page.

The palette and installation instructions below describe the files in this repository.

## Concept

Tokumaru Midnight Cockpit is a Chrome theme inspired by Tokumaru Labs' secret-base cockpit aesthetic. It's built around deep navy and charcoal tones, with a calm cyan-to-blue accent reserved for the active tab. Rather than a flashy gaming-RGB look, it aims for a subdued tone that's easy on the eyes during long sessions. Inactive tabs are dimmed while text remains legible.

Classic sets the browser's colors through `theme.colors`, `theme.tints`, and `theme.properties`. The runway artwork appears in the icon and store listing. The theme contains no JavaScript or HTML and requests no permissions.

## Safety & Privacy

- **No JavaScript** — the theme contains no scripts.
- **No HTML** — no HTML files are included.
- **No permissions** — the extension manifest requests zero permissions.
- **No network communication** — the theme makes no external requests.
- **No tracking** — nothing is collected, measured, or transmitted.

## Key Colors

| Purpose | Key | HEX | RGB |
|---|---|---|---|
| Window frame (inactive-tab area background) | `frame` | #08131D | 8, 19, 29 |
| Frame of inactive windows | `frame_inactive` | #060E16 | 6, 14, 22 |
| Toolbar / active tab accent | `toolbar` | #1D465A | 29, 70, 90 |
| Active tab text color | `tab_text` | #F4FCFF | 244, 252, 255 |
| Inactive tab text color | `tab_background_text` | #7890A5 | 120, 144, 165 |
| Bookmark bar text color | `bookmark_text` | #D8E5ED | 216, 229, 237 |
| New Tab Page background | `ntp_background` | #10181F | 16, 24, 31 |
| New Tab Page text color | `ntp_text` | #DCE3EA | 220, 227, 234 |
| New Tab Page link color | `ntp_link` | #5FA8C9 | 95, 168, 201 |
| New Tab Page header | `ntp_header` | #1B2A38 | 27, 42, 56 |

### Tints (secondary color adjustments)

- `buttons`: `[0.56, 0.18, 0.55]` — applies a faint blue tint to toolbar button icons, consistent with the accent color. Saturation (the 2nd value) is kept low at 0.18 to avoid a gaming-RGB look.
- `background_tab`: `[-1, -1, -1]` — disables Chrome's automatic color adjustment so inactive tabs use the `frame` color exactly as specified, preserving the intended readability and darkness balance.

## Manual Installation in Chrome (Windows)

To install from a local copy of this repository, follow these steps.

1. Open Chrome and go to `chrome://extensions`.
2. Toggle "Developer mode" ON in the top-right corner.
3. Click "Load unpacked" in the top-left corner.
4. In the folder picker, select this folder (`tokumaru-midnight-cockpit`).
5. Confirm that "Tokumaru Midnight Cockpit" appears in the extensions list and that Chrome's window colors have changed.
6. To revert to your previous theme, either remove this theme from `chrome://extensions`, or reset the theme from `chrome://settings/manageProfile`.

## GitHub release history

- **v0.1.1** adds the night runway icon and English and Japanese store artwork.
- **v0.1.0** introduced the Classic color theme.
- A future variant with a background image may be added by placing assets under an `images/` folder and referencing them in the `theme.images` section of `manifest.json`.

## License & Brand Notice

- The source files (`manifest.json`, `README.md`) are released under GPL-3.0-only. See [LICENSE](./LICENSE) for details.
- The [original runway icon](store/night-approach.png) and the English and Japanese screenshots are in the `store/` directory.
- For the handling of the "Tokumaru Labs" and "Tokumaru Midnight Cockpit" brand and theme names — separate from the license grant — see [TRADEMARKS.md](./TRADEMARKS.md).

## Issues & Feedback

Found a bug or have a suggestion? Please open an issue on [GitHub Issues](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/issues).

---

Tokumaru Midnight Cockpit is developed and maintained by **Tokumaru Labs**.
