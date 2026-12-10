# Studio games list

`games.json` is read by every Kealon game (Studio Kit, "More games" in Settings). A game appears only when `released` is `true`, and never inside itself.

When a game goes live on Google Play:
1. Set its `released` to `true` here and commit. Every installed game picks it up at its next start.
2. Add a square icon (about 192 px) in `icons/` and put its full URL in `icon`.
3. Optionally copy this file into each game's `Resources/studio_games.json` at its next update (the copy used before the first download).

The home page (`/index.html`) builds its game cards from this same file, so a new entry shows on the site and, once `released` is `true`, in every game's More games. Unreleased games show on the site as "Coming soon". Two optional fields are read by the site only (the games ignore them):
- `art`: wide key art for the card (the Play feature graphic, 1024 x 500, saved as JPG in `art/`). Without it the card shows the icon.
- `privacy`: the game's privacy policy URL, linked from its card.
