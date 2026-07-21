English | [日本語](README.ja.md)

# Tokumaru Midnight Cockpit

**Publisher:** Tokumaru Labs
**Version:** 0.1.0 (Classic — no background image)
**License:** GPL-3.0-only for the source files (`manifest.json`, `README.md`). See [LICENSE](./LICENSE) and [TRADEMARKS.md](./TRADEMARKS.md) for brand-name terms.

## Concept

Tokumaru Midnight Cockpit is a Chrome theme inspired by Tokumaru Labs' secret-base cockpit aesthetic. It's built around deep navy and charcoal tones, with a calm cyan-to-blue accent reserved for the active tab. Rather than a flashy gaming-RGB look, it aims for a subdued tone that's easy on the eyes during long sessions. Inactive tabs are dimmed while text remains legible.

This release (v0.1.0 / Classic) uses no background image — it's built entirely from color values (`theme.colors` / `theme.tints` / `theme.properties`). It contains no JavaScript, no HTML, and requests no permissions.

## Safety & Privacy

- **No JavaScript** — the theme contains no scripts.
- **No HTML** — no HTML files are included.
- **No permissions** — the extension manifest requests zero permissions.
- **No network communication** — the theme makes no external requests.
- **No tracking** — nothing is collected, measured, or transmitted.

This is a pure Chrome theme: a `manifest.json` describing colors only.

## Key Colors

| Purpose | Key | HEX | RGB |
|---|---|---|---|
| Window frame (inactive-tab area background) | `frame` | #0F1720 | 15, 23, 32 |
| Frame of inactive windows | `frame_inactive` | #0B121A | 11, 18, 26 |
| Toolbar / active tab accent | `toolbar` | #1B3A4B | 27, 58, 75 |
| Active tab text color | `tab_text` | #E8EDF2 | 232, 237, 242 |
| Inactive tab text color | `tab_background_text` | #9FB3C8 | 159, 179, 200 |
| Bookmark bar text color | `bookmark_text` | #C7D2DE | 199, 210, 222 |
| New Tab Page background | `ntp_background` | #10181F | 16, 24, 31 |
| New Tab Page text color | `ntp_text` | #DCE3EA | 220, 227, 234 |
| New Tab Page link color | `ntp_link` | #5FA8C9 | 95, 168, 201 |
| New Tab Page header | `ntp_header` | #1B2A38 | 27, 42, 56 |

### Tints (secondary color adjustments)

- `buttons`: `[0.56, 0.18, 0.55]` — applies a faint blue tint to toolbar button icons, consistent with the accent color. Saturation (the 2nd value) is kept low at 0.18 to avoid a gaming-RGB look.
- `background_tab`: `[-1, -1, -1]` — disables Chrome's automatic color adjustment so inactive tabs use the `frame` color exactly as specified, preserving the intended readability and darkness balance.

## Manual Installation in Chrome (Windows)

This theme is not yet published on the Chrome Web Store, so it can currently only be loaded manually.

1. Open Chrome and go to `chrome://extensions`.
2. Toggle "Developer mode" ON in the top-right corner.
3. Click "Load unpacked" in the top-left corner.
4. In the folder picker, select this folder (`tokumaru-midnight-cockpit`).
5. Confirm that "Tokumaru Midnight Cockpit" appears in the extensions list and that Chrome's window colors have changed.
6. To revert to your previous theme, either remove this theme from `chrome://extensions`, or reset the theme from `chrome://settings/manageProfile`.

## About the Version

- **v0.1.0 (this release)**: Classic edition. No background image — colors only.
- A future variant with a background image may be added by placing assets under an `images/` folder and referencing them in the `theme.images` section of `manifest.json`.

## License & Brand Notice

- The source files (`manifest.json`, `README.md`) are released under GPL-3.0-only. See [LICENSE](./LICENSE) for details.
- No art assets (e.g. background images) exist as of this release.
- For the handling of the "Tokumaru Labs" and "Tokumaru Midnight Cockpit" brand and theme names — separate from the license grant — see [TRADEMARKS.md](./TRADEMARKS.md).

## Issues & Feedback

Found a bug or have a suggestion? Please open an issue on [GitHub Issues](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/issues).

---

Tokumaru Midnight Cockpit is developed and maintained by **Tokumaru Labs**.
