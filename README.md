<p align="center">
  <img src="docs/banner-v2.png" alt="Karuta Companion" width="100%">
</p>

<p align="center">
  <a href="https://github.com/slashneck/KarutaCompanion/releases/latest"><img src="https://img.shields.io/github/v/release/slashneck/KarutaCompanion?style=flat-square&label=release&color=ff5c40&labelColor=0e0d10" alt="Latest release"></a>
  <a href="https://github.com/slashneck/KarutaCompanion/releases"><img src="https://img.shields.io/github/downloads/slashneck/KarutaCompanion/total?style=flat-square&color=ff5c40&labelColor=0e0d10" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/status-early%20access-ff5c40?style=flat-square&labelColor=0e0d10" alt="Early access">
  <img src="https://img.shields.io/badge/Windows-10%20%26%2011-f4f0ea?style=flat-square&labelColor=0e0d10" alt="Windows 10 and 11">
</p>

<p align="center">
  <a href="https://github.com/slashneck/KarutaCompanion/releases/latest"><b>Download for Windows</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#safety">Safety</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#updates">Updates</a>
</p>

---

Karuta Companion is a desktop app for your [Karuta](https://karuta.io/) card collection. Export your cards in Discord with `k!sheet`, import the file, and you can browse, sort and plan with your whole collection on screen. Cards are redrawn to look as close to the in-game version as I could get them.

> Early access: the app is still being worked on, so expect changes and some rough spots (dyes and morphs aren't drawn yet). It updates itself when new versions come out.

## Download

1. Get the latest `KarutaCompanionSetup-*.exe` from the [releases page](https://github.com/slashneck/KarutaCompanion/releases/latest).
2. Run it. It installs for your Windows user only, so there's no admin prompt.
3. Windows might show a SmartScreen warning since the app isn't signed yet. Click More info, then Run anyway.

Your collection and settings live in `%AppData%\com.karutacompanion.app`, separate from the app itself. Updating or uninstalling won't touch them.

## Features

- **Collection:** import your `k!sheet` and see every card with its artwork, frame, condition and print. Search with Karuta's own filters (`tag=burn wl>50`) and copy the matching `k!c` command.
- **Card details:** everything about a card, the album it sits in, and the Karuta commands for it, one click away.
- **Albums:** lay out album pages with drag and drop and your own backgrounds, then follow the steps to build the album in Karuta. Save a page or the whole album as a picture.
- **Shop:** price your cards, items and frames, and copy a ready-made trade ad that fits in a Discord message.
- **Wishlist:** see the cards other players want most, and bring over your own `k!wl`.
- **Workers, items and timers:** your job board, work log, healing workers, bits, and every cooldown at a glance.
- **Frame tester** (early access): try any Karuta frame on your own cards.
- **Shared card data:** wishlist counts and card pictures stay up to date for everyone who uses the app.

## Safety

This is a helper app. You still play everything in Discord yourself.

- The app never plays, drops, grabs, trades or sends messages for you, and it doesn't touch Karuta's economy.
- Signing in with Discord is optional. It's only used to link you to the read-only Karuta Companion bot, and the app only learns your Discord name and id. It never asks for your password or token.
- The bot only reads Karuta's replies about you (grabs, cards you show with `k!view`) and never posts in channels or runs Karuta commands.
- The shared card data only holds public game facts (character wishlist counts and Karuta's own picture links), never your cards, codes or name.

The cards in the app are redrawn from Karuta's artwork and frames, so wear, dyes and text can look a bit different from Karuta's own image. Use `k!view` in Discord to see the real card.

## Updates

The app checks this repo for new versions, downloads them in the background and installs them when you close it. You can also install right away, or turn auto updates off, in Settings > Updates. Each download is checked against its checksum before anything gets replaced.

---

<sub>Not affiliated with or endorsed by Karuta or Discord. Character art belongs to its owners. This repo only hosts the Windows download and updates; Karuta Companion itself is closed source, all rights reserved. See [LICENSE](LICENSE).</sub>
