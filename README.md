# MTL-Advanced-Sleepers

## Overview

MTL-Advanced-Sleepers turns the sleeper cabs of the MTL Renegade and Ironclad trucks into usable living spaces for QBCore, Qbox and ESX. Players walk into the cab, buy and preview interiors, sit, rest, store items and watch TV.

Money, inventory, clothing, vehicle keys and menus go through **MTL-Bridge**.

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`

## Key Features

| Area | What it does |
| --- | --- |
| Walk-in sleeper | Enter through the rear sleeper door or step in from the driver's cab. |
| Interiors | Preview and buy one of six interiors per truck. Purchased interiors can be reinstalled for free. |
| Fridge | Buy food and drinks from your inventory's shop interface. |
| Storage | Cabinets and drawers with separate stashes saved per truck plate. |
| Wardrobe | Opens saved outfits from your clothing system. |
| Seating and rest | Sit at the table or sofa, or lie on a bed to recover health and reduce stress. |
| Lights and TV | Toggle cabin lights and play YouTube or media links on the cabin screens. |
| Doors | Open and close the driver, passenger and sleeper doors from the truck menu. |
| Translations | Eleven languages, following each player's MTL-Bridge language. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Sleepers
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).
