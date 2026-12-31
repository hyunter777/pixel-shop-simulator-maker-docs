# For programmers

The full C# source is in the package. This page shows where things are and how to add features of your own.

## Assemblies

| Assembly | What it holds |
|---|---|
| `PixelShop.Core` | Rules and the simulation of a day, without any Unity types. `Shop` holds a game, `ShopDay` runs one day, `ContentCheck` finds mistakes in content, `AutoPlayer` plays by itself |
| `PixelShop.Runtime` | `ShopGame` (flow and input), `ShopWorld` (pictures), `ShopUi` (menus), `ShopSaveFile` (saves) |
| `PixelShop.Editor` | The Shop Studio |
| `PixelShop.Setup` | Offers to install the packages that are missing |

## React to the game

`ShopGame` tells your own scripts what happens, for achievements, tutorials or analytics. Put a script like this on any object in the scene:

```csharp
using PixelShop;
using UnityEngine;

public class MyAchievements : MonoBehaviour
{
    void Start()
    {
        var game = FindFirstObjectByType<ShopGame>();
        game.DayStarted += day => Debug.Log("Day " + day);
        game.Sold += coins => Debug.Log("One visitor paid " + coins);
        game.DayEnded += report => Debug.Log("Pieces sold: " + report.Sold);
        game.GoalReached += goal => Debug.Log("Reward: " + goal.reward);
        game.GoodsRaised += (id, level) => Debug.Log(id + " is now level " + level);
        game.HeartWon += (id, hearts) => Debug.Log(id + " has " + hearts + " hearts");
        game.CrownWon += crowns => Debug.Log("Crowns: " + crowns);
        game.BranchOpened += (id, level) => Debug.Log(id + " is now level " + level);
        game.CornerRaised += c => Debug.Log(c.def.name + " reached level " + c.level);
    }
}
```

If your script is in an assembly of its own, add references to `PixelShop.Runtime` and `PixelShop.Core`.

## Read the state

Everything that is saved is in `game.Shop.State`:

```csharp
int money = game.Shop.State.money;
int day = game.Shop.State.day;
```

`game.Shop` answers questions about the shop, for example `Charm`, `Corners`, `Hearts(id)` and `GoodsLevel(id)`. On the title screen `game.Shop` is the small shop in the background, so read it after `DayStarted`.

## Saves

Saves are JSON files in `Application.persistentDataPath`, one for every slot, with a copy of the one before.
