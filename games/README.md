# Studio games list

`games.json` is read by every Kealon game (Studio Kit, "More games" in Settings). A game appears only when `released` is `true`, and never inside itself.

When a game goes live on Google Play:
1. Set its `released` to `true` here and commit. Every installed game picks it up at its next start.
2. Add a square icon (about 192 px) in `icons/` and put its full URL in `icon`.
3. Optionally copy this file into each game's `Resources/studio_games.json` at its next update (the copy used before the first download).
