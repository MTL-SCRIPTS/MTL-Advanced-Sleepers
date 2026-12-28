# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access for owned vehicles |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the sleepers to your framework, inventory, clothing and vehicle keys |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

## Trucks

The sleeper system works with these MTL trucks:

| Truck | Spawn name |
| --- | --- |
| Renegade | `Renegade` |
| Ironclad | `ironclad` |

Install and start the vehicle resources for the trucks you use.

## Optional

- MTL-Advanced-Trucking-Simulator, so trucks owned through the trucking job are recognized. See [Integrations](integrations.md).
