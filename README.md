# CoupFarsiPack — Persian Resource Pack for Coup Online

Resource pack for Coup Online that overrides game assets with Persian (Farsi) text and Vazirmatn font support.

## Pack contents

| Asset | Key | File |
|-------|-----|------|
| Brand banner | `brand.banner` | `brand/coup-wordmark.webp` |
| Table background | `backgrounds.table` | `table.webp` |
| Card back | `cards.back` / `cards.back_focus` | `cards/back.webp` |
| Duke | `cards.Duke` / `cards.Duke_focus` | `cards/duke.webp` |
| Assassin | `cards.Assassin` / `cards.Assassin_focus` | `cards/assassin.webp` |
| Captain | `cards.Captain` / `cards.Captain_focus` | `cards/captain.webp` |
| Ambassador | `cards.Ambassador` / `cards.Ambassador_focus` | `cards/ambassador.webp` |
| Contessa | `cards.Contessa` / `cards.Contessa_focus` | `cards/contessa.webp` |
| Inquisitor | `cards.Inquisitor` / `cards.Inquisitor_focus` | `cards/inquisitor.webp` |

## Installation

1. Copy this folder to the game's resource-packs directory:
   ```
   public/resource-packs/coup-farsi-pack/
   ```
2. Or import the zip through **Settings > Resource Packs** in the game.
3. Activate the pack and set it as the highest priority.

## Creating a zip

To distribute the pack as a single `.zip` file, run from the pack root directory:

```bash
# Linux / macOS
zip -r coup-farsi-pack.zip . -x '*.git*'

# Windows (PowerShell)
Compress-Archive -Path * -DestinationPath coup-farsi-pack.zip
```

The zip must contain `manifest.json` at the root level alongside the `brand/`, `cards/`, and `table.webp` entries.

## manifest.json

```json
{
  "id": "coup-farsi-pack",
  "name": "کودتا",
  "version": "1.0.0",
  "assets": {
    "brand.banner": "brand/coup-wordmark.webp",
    "backgrounds.table": "table.webp",
    ...
  }
}
```

## License

MIT — see LICENSE file in the parent Coup Online repository.