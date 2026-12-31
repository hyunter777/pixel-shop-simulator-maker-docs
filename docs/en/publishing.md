# Building and updating

## Build your game

1. Check **Title** and **Save Name** on the page **Rules**.
2. Make sure the badge in the Shop Studio says **Valid**.
3. Add your scene in **File ▸ Build Profiles ▸ Scene List** and build.

On phones and tablets the game turns to landscape by itself. Try it on a real device before you release it.

## Update a game that is out

Players keep their saves when you change your game.

- Goods, furniture, helpers, upgrades and so on that no longer exist are taken out of the save. Goods from a display that is gone go to the storage.
- When furniture does not fit any more, because a size changed or a room got smaller, it is sold for its full price.
- Keep the **Id** of an entry, whatever else you change. An entry with a new id is a new thing for old saves.
- The game keeps the save before the last one too, and uses it when a file was cut off.

## Update this package

Your own games live in their own folders outside `Assets/PixelShop`, so an update does not touch them. Do not edit the samples themselves: make [a game of your own](your-game.md) instead. Make a backup before every update.
