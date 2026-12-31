# Quick start

## 1. Install

1. Import the package. Everything goes into `Assets/PixelShop/`.
2. If your project does not have the **Input System** and **Unity UI**, a window offers to install them. Press **Install**.
3. Unity may ask to turn on the new input backend. Choose **Yes**. The setting is *Project Settings ▸ Player ▸ Active Input Handling*, and it must be **Input System Package** or **Both**.

**Tools ▸ Pixel Shop Simulator Maker** then holds these items:

| Menu item | What it does |
|---|---|
| **Shop Studio** | Opens the editor window for the whole game |
| **New Shop Game...** | Makes a game of your own |
| **Reset Sample Content** | Puts the three samples back to how they shipped. Your own games stay as they are |
| **Install Required Packages** | Installs Input System and Unity UI. Gray when they are there |
| **Online Documentation** | Opens this manual |

## 2. Play the sample

1. Open the scene `Assets/PixelShop/Scenes/Shop` and press Unity's **Play** button.
2. Choose **New Game**.
3. Morning: press **Stock up**, look at the prices, then press **Open Shop**.
4. While the shop is open, serve the people at the counter and refill the displays.
5. Evening: the report shows what sold, and why other things did not. Press a price hint to use it.

![The title screen of the general store](assets/images/title.png)

All keys are on [Controls](controls.md).

!!! tip "Three samples in one build"
    The title screen can switch between the samples. The buttons appear when all three scenes are in **File ▸ Build Profiles ▸ Scene List**.

## 3. Change an item

1. Open **Tools ▸ Pixel Shop Simulator Maker ▸ Shop Studio**.
2. On the page **Goods** choose an item. Change its name, its icon or its **Fair Price**.
3. Press **Play with this**. The game starts with that item already on display.

![The page Goods of the Shop Studio](assets/images/studio-goods.png)

## 4. Go on

Make [a game of your own](your-game.md). The samples stay as they are.
