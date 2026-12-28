# config.lua

`shared/config.lua` holds the sleeper settings.

## Config.Sleeper

| Option | Default | Description |
| --- | --- | --- |
| `payments.cash` | `true` | Allows paying for interiors with cash. |
| `payments.bank` | `true` | Allows paying for interiors from the bank. |
| `ownerOnly` | `true` | Only the truck owner or someone with its keys can buy interiors and use the fridge and storage. |
| `lockUnpaid` | `true` | Resets a paid interior to stock if it was installed from somewhere other than the sleeper menu. |

## Config.Prices

Price of each interior. `0` is free. Once an interior is bought for a truck, switching back to it is free.

| Renegade | Default | Ironclad | Default |
| --- | --- | --- | --- |
| `classic` (Classic Walnut) | `0` | `industrial` (Industrial Loft) | `0` |
| `modern` (Modern Slate) | `5000` | `nordic` (Nordic Light) | `5000` |
| `luxury` (Luxury Lounge) | `15000` | `executive` (Executive Suite) | `15000` |
| `sport` (Sport Carbon) | `10000` | `racer` (Racer Garage) | `10000` |
| `cabin` (Cabin Bunks) | `8000` | `outpost` (Outpost Bunks) | `8000` |
| `night` (Midnight Lounge) | `12000` | `neon` (Neon Lounge) | `12000` |

The top bunk is only available with the `cabin` and `outpost` interiors.

## Config.SleeperFeatures

Set `enabled = false` on a feature to remove it from every truck. `label` values are keys from `locales/*.lua`. Any other text is shown as written.

### fridge

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables the fridge. |
| `label` | `'feature_fridge'` | Name shown to players. |
| `items` | `water_bottle`, `sandwich`, `coffee` | Items sold in the fridge. |

Each item has a `name` from your inventory, a `price` (`0` is free) and an `amount`.

### wardrobe

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables the wardrobe. |
| `label` | `'feature_wardrobe'` | Name shown to players. |

### storage

Each storage spot is a separate stash saved per truck plate. Keep the `id` values unchanged, because they link to spots inside the truck.

| id | Name | slots | weight |
| --- | --- | --- | --- |
| `cabinets` | Kitchen Cabinets | `20` | `50000` |
| `drawers` | Bed Drawers | `15` | `40000` |

Remove an entry to disable that storage spot.

### sleep

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables recovery while lying on a bed. |
| `interval` | `5` | Seconds between each recovery tick. |
| `health` | `5` | Health restored each tick. |
| `stress` | `5` | Stress removed each tick. |

### lights

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables cabin lights. |
| `label` | `'feature_lights'` | Name shown to players. |
| `color` | `{ 255, 220, 170 }` | RGB light color. |
| `range` | `2.2` | Light range. |
| `intensity` | `1.5` | Light brightness. |

### tv

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables the TV. |
| `label` | `'feature_tv'` | Name shown to players. |
| `volume` | `40` | Volume from 0 to 100. |
| `allowLinks` | `false` | Lets players paste their own link. |
| `channels` | Lofi Radio | List of channels with a `label` and `url`. |

Links can be YouTube videos or direct `.mp4`, `.webm`, `.mp3` or `.ogg` files.
