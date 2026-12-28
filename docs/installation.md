# Installation

## 1. Add the resource

Place the `MTL-Advanced-Sleepers` folder in your server's `resources` folder.

No SQL files are needed. Installed interiors are saved in your existing vehicle records, and purchased interiors are remembered by the server for each truck plate.

## 2. Check the fridge items

The fridge sells `water_bottle`, `sandwich` and `coffee` by default. Make sure these items exist in your inventory, or replace them in `Config.SleeperFeatures.fridge.items`.

## 3. Start the resources

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Sleepers
```

Start your Renegade and Ironclad vehicle resources as well.

## 4. Configure

1. Open `shared/config.lua` and adjust the interior prices in `Config.Prices`.
2. Turn off any features you do not want in `Config.SleeperFeatures`.
3. Check your inventory, clothing and vehicle key settings in `MTL-Bridge/shared/config.lua`.

## 5. Try it in-game

1. Spawn a Renegade or Ironclad that you own or have the keys to.
2. Sit in the driver's seat and press **G**, then choose **Exit Into Cab**. You can also walk to the rear of an unlocked truck and open the sleeper door from the truck menu.
3. Inside the sleeper, press **G** and open **Sleeper Cabs** to preview and buy an interior.
