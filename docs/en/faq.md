# FAQ and troubleshooting

## Installing

**The menu has only Install Required Packages and Online Documentation.**
The game needs the packages Input System and Unity UI. Choose **Tools ▸ Pixel Shop Simulator Maker ▸ Install Required Packages** and wait until Unity has compiled.

**The game does not react to the mouse or the keyboard.**
Set *Project Settings ▸ Player ▸ Active Input Handling* to **Input System Package** or **Both**. Unity restarts for this.

**The buttons Bakery and Market are missing on the title screen.**
Add all three scenes to **File ▸ Build Profiles ▸ Scene List**.

## Making a game

**An item never sells.**
Look at **Who Buys It** on the page **Goods**. Either no customer wants its category, or the price is above every budget.

**Furniture turns red.**
Every display, the counter and the door must stay reachable.

**My pictures look blurred.**
Set Filter Mode to **Point** and Compression to **None** in the import settings of the picture.

**The Balance page does not run.**
Solve the problems at the bottom of the window first.

**Two of my games show the same saves.**
Give each its own **Save Name** on the page **Rules**. A game made with **New Shop Game...** has one from the start.

## Playing

**I want to start again.**
**New Game** uses a free save slot, or asks which one to replace.

**I changed a sample and want it back.**
**Tools ▸ Pixel Shop Simulator Maker ▸ Reset Sample Content** puts the three samples back and leaves your own games alone.

**A visitor passes through another one.**
People may pass each other while walking. They never stop on the same cell.

**Can the shop be shown on a portrait screen?**
No. The game needs a wide screen.
