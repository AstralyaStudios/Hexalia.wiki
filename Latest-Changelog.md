# Hexalia 1.3.7

### Added

- Added **Heartseed**, a Nature’s Ritual item that instantly tames an untamed vanilla tameable animal.
- Added **Gravebloom Brew**, a 90-second beneficial brew. Killing a hostile creature while affected creates a small moss patch and places plants, including at least one Hexalia herb.
- Added **Cinderhew**, an Ancient-tier axe that:
  - Deals 2 additional fire damage and ignites struck targets.
  - Converts burnable logs into 1–2 charcoal when broken while sneaking.
  - Can be thrown, damages and ignites targets on impact, and returns to its owner.
- Added five equippable accessories:
  - **Seafoam Talisman:** improves air recovery underwater.
  - **Moonward Ring:** removes Blindness and Darkness.
  - **Witchheart Cluster:** grants four additional maximum health.
  - **Wyrd Feather:** has a 10% chance to dodge eligible direct attacks.
  - **Green Omen:** has a 10% chance to duplicate the final item drops from harvested crops.
- Added accessories to selected dungeon, mineshaft, stronghold, Ancient City, ruined portal, mansion, jungle temple, and desert pyramid chests.
- Added Wild Mandrake and Wild Sunfire Tomato to the Hexalia creative inventory.

### Changed

- Bonemealing **Wild Mandrake** or **Wild Sunfire Tomato** can now spread one matching plant nearby. Spreading uses an 80% success chance, respects local density limits, and validates terrain before placement.
- Wild Mandrake and Wild Sunfire Tomato can now be harvested with shears to obtain the wild plant itself.
- Bonemealing Witchweed, Spirit Bloom, Dreamshroom, Siren Kelp, Ghost Fern, Celestial Bloom, or Lotus Flower now attempts controlled nearby propagation instead of directly dropping another item.
- Increased Silk Moth natural spawn weight from 2 to 6 while retaining the existing biome eligibility and group size.
- Corrected herb classification and limited resin-producing logs to eligible unstripped Dark Oak, Cottonwood, and Willow logs and wood.
- Restored the Herbalist Hut generation.
- Updated artwork for the new 1.3.7 content and refreshed several existing brew, salve, and spawn-egg sprites.

### Fixed

- Fixed a Fabric 1.21.1 client crash when rendering Willow standing and wall signs.
- Fixed custom sign registration on NeoForge 1.21.1 so Willow and Cottonwood sign materials resolve correctly.
- Fixed mature Mandrakes applying an invalid `Stunned` effect reference on 1.21.1.
- Fixed the Fabric 1.20.1 Thorn Arrow Bleeding duration to the intended 60 ticks.
- Fixed Herbalist Hut pool and structure references that could prevent or alter generation.

### Compatibility

- Added conventional biome-tag support so appropriately classified modded biomes can generate Hexalia's wgeneration.
- Added accessory integration for:
  - Accessories on 1.21.1.
  - Trinkets on Fabric 1.20.1.
  - Curios on Forge 1.20.1.
- The standalone 1.20.1 integrations are  optional; Hexalia continues to load when Trinkets or Curios is absent.