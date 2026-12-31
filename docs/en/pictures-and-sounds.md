# Pictures and sounds

![The page Skin and Sounds](assets/images/studio-skin.png)

The easiest way to change a menu picture, a room picture or a sound is the page **Skin and Sounds**: choose your own file next to the name of the old one. Emptying the field brings the original back. Goods, furniture and people have their pictures on their own pages.

The three samples share one skin. A new game gets its own copy.

## Formats

| Picture | Format |
|---|---|
| Goods | Any sprite. 16 x 16 fits the samples |
| Furniture | 24 pixels per cell, Pixels Per Unit 24, pivot bottom left. May be taller than its cells |
| Room looks | `wall_N`, `window_N`, `floor_N_0`, `floor_N_1`, `side_N`, `front_N`, `corner_N` in the skin. Choose N as **Picture Number** of a shop size or a wall style |
| Seasons | Garden pictures with `_summer`, `_autumn` or `_winter` after the name, such as `tree_0_winter`. Without one the usual picture stays |
| Menus | `hud_...` pictures in `Art/Hud`: smooth panels and signs, 4 pixels per menu unit. Take one out of the skin and the pixel version is used |

Use Filter Mode **Point** and no compression for pixel art. The package only sets import settings for its own art folder.

### People

One texture with 3 rows: facing down, up and right. Left is mirrored. There are two ways to fill a row:

- **16 frames**: 8 walk, 4 stand, 4 reach. The samples use 40 x 48 pixels per frame, with the feet 4 pixels above the lower edge.
- **4 walk frames**, for example 24 x 32 pixels per frame, with the feet on the lower edge.

A sheet more than twice as wide as high counts as the first kind.

## Music

**Music of This Game** holds one piece each for the title, the morning, the evening, contest days and every season while the shop is open. Empty fields play the music of the skin, and an empty season plays the one before it.

The music of the samples is in `Audio` and `Audio/Music`. Each piece loops without a gap.

## Fonts

**Text Font** is for menus and numbers. Choose one with digits of equal width, so that columns of numbers stay straight. **Title Font** is for titles, the top bar and the main buttons.
