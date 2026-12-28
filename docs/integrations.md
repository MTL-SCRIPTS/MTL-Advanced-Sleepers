# Integrations

## MTL-Bridge

Framework and third-party connections go through MTL-Bridge. Set these in `MTL-Bridge/shared/config.lua`:

| Bridge option | Used by the sleepers for |
| --- | --- |
| `Config.Framework` | Players, payments and stress |
| `Config.Inventory` | Fridge shop and storage stashes |
| `Config.ClothingSystem` | Wardrobe |
| `Config.VehicleKeySystem` | Key access to the truck |
| `Config.Database` | Vehicle ownership and saving interiors |
| `Config.MenuSystem` | Truck Menu |
| `Config.Notifications`, `Config.DrawText` | Notifications and prompts |
| `Config.Locale` | Language |

## MTL-Advanced-Trucking-Simulator

When MTL-Advanced-Trucking-Simulator is running, trucks owned through the trucking job count as owned vehicles, and installed interiors are saved to them.

## Stress

On QBCore and Qbox, resting lowers the `stress` metadata and updates the HUD. On ESX, it removes the `stress` status through `esx_status`.

## MTL-Advanced-Tablet

MTL-Advanced-Sleepers does not use MTL-Advanced-Tablet.

## Exports

This resource does not provide exports.
