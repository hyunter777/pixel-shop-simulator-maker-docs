# Goods and furniture

## Goods

![The page Goods](assets/images/studio-goods.png)

| Field | Meaning |
|---|---|
| **Category** | Customers want categories. Type a new one or pick one from the list |
| **Icon** | Any sprite. 16 x 16 pixels fits the samples |
| **Cost** | What the keeper pays for one piece |
| **Fair Price** | What an average visitor finds right |
| **Needs** | The stars or crowns the shop needs before this can be ordered |

The numbers below the prices show what one piece earns. **Who Buys It** lists the customers and up to which price they buy. **Play with this** starts the game with the item already on display.

## Furniture

![The page Furniture](assets/images/studio-furniture.png)

Every piece has a picture, a size in cells, a price and charm. Switch on **Can Be Walked On** for rugs. **Animation** is optional: pictures that play one after the other, all as big as the first.

| Kind | What it is for |
|---|---|
| **Display** | Holds goods |
| **Maker** | Makes goods while the shop is open |
| **Decor** | Brings charm |
| **Counter** | Where people pay |

### Displays

| Field | Meaning |
|---|---|
| **Spots** | How many different goods it holds, all rows together |
| **Rows** | 2 = a second row of goods behind the first, for furniture that is 2 cells deep |
| **Back Row Higher By** | How many pixels the back row stands above the front row |
| **Pieces per Spot** | How much fits on one spot |
| **Goods Height** | Where the goods stand, in pixels from the bottom of the picture. The preview shows goods on it |
| **Price Bonus** | 0.1 = visitors accept 10% more for goods shown here |

### Makers

| Field | Meaning |
|---|---|
| **Makes** | The category it makes. At least one item of it must be unlocked |
| **Pieces at a Time**, **Takes** | How many, and how many seconds |
| **Most per Shop** | How many of it a player may buy. 0 = as many as they like. The samples allow one of each |

A maker makes what is missing most on the displays, or what the player has chosen.

## Wall styles

![The page Wall Styles](assets/images/studio-wall-styles.png)

A wall style is paid once, and the player can switch between bought styles for free. **Picture Number** chooses the pictures `wall_N`, `floor_N_0`, `floor_N_1` and so on of the skin. See [Room pictures](pictures-and-sounds.md#formats).
