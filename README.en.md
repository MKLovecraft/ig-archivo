# IG Archivo

**English** · [Español](README.md)

A script to download Instagram content from your browser, in the largest version Instagram serves to the web and without recompressing it.

**[Install](https://raw.githubusercontent.com/MKLovecraft/ig-archivo/main/ig-archivo.user.js)** (requires [Tampermonkey](https://www.tampermonkey.net/))

## What it does

- **Buttons next to share:** one saves the photo or video you're viewing, the other saves the whole post.
- **Stories, highlights and reels:** their own on-screen buttons.
- **Right-click:** the same options on photos and videos. Shift + right-click opens the normal menu.
- **Whole profile as ZIP:** posts, reels, stories, highlights, tagged posts and profile picture. Large profiles are split into parts.
- **Only what's new:** run a profile again and it downloads just what's missing.
- **Repeat stories:** each story stays until you move on.
- **Language:** English or Spanish, in the gear menu.
- **Start page:** Instagram can open on your profile, Reels or your saved posts instead of the feed.

## Installation

1. Install Tampermonkey.
2. In Chrome, Edge or Brave, open the extension's details and turn on **Allow User Scripts**.
3. Open the **Install** link and confirm.
4. Reload Instagram. The logo and a gear appear at the bottom right.

To change the language, click the gear and use **Idioma / Language**.

## Profile modes

| Mode | How it works |
|---|---|
| Free | Scrolls the page and saves what Instagram already loads. Makes almost no extra requests. |
| Direct, no limits | Queries the profile without scrolling. The most likely to get your account flagged. |
| Direct, with limits | The same, with long pauses and hourly and daily limits. |

If Instagram warns about too much activity, the script stops.

## Limitations

- No downloader can guarantee that Instagram won't warn or limit your account.
- The original file each person uploaded can't be obtained: Instagram has already compressed it.
- For private accounts, you can only download what you can already see.
- This is an independent project, not affiliated with Instagram or Meta.

Respect other people's copyright and privacy.

## Credits and license

GPL-3.0. Some queries and headers come from [IG Helper](https://github.com/SN-Koarashi/ig-helper) by SN-Koarashi (GPL-3.0). Includes [Mediabunny](https://mediabunny.dev) 1.34.5 (MPL-2.0, see `LICENSE-mediabunny`) to join video and audio.
