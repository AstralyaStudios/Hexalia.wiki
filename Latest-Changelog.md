# Hexalia 1.3.7 — Roots & Rituals Update

## Highlights

- Overhauled Nature’s Ritual with free-form brazier placement and variable offering counts.
- Added soul-sacrifice rituals for summoning Silk Moths and Cacofey.
- Added the Herb Jar, Heartseed, Gravebloom Brew, and Cinderhew.
- Expanded the accessory system with several new magical relics.
- Added new enchanted-plant behaviors and improved herb propagation.
- Updated artwork for the new 1.3.7 content and refreshed several existing brew, salve, and spawn-egg sprites.

## Nature’s Ritual

- Ritual Braziers can now be placed freely within eight blocks of the Ritual Table, provided they share its height.
- Added soul-sacrifice rituals. After preparing the ritual, slay a nearby creature with an Athame to complete the summoning.
- Added rituals for summoning Silk Moths and Cacofey.
- Added new ritual recipes for Heartseed and Cinderhew.
- Expanded and rebalanced the offerings required by existing rituals.

## New Items & Gameplay

- Added the **Herb Jar**, which stores up to eight matching herbs or ingredients and retains its contents when broken.
- Added the **Heartseed**, which instantly tames compatible animals.
- Added the **Brew of Gravebloom**, causing slain monsters to occasionally leave behind mossy patches filled with herbs and other plants.
- Added **Cinderhew**, a fire-infused axe that can be thrown and returns after striking or landing.
- Cinderhew can also turn logs into charcoal when used while crouching.

## Accessories

- Added wearable accessory support and distributed magical accessories throughout structure loot.
- Added the **Seafoam Talisman**, which restores air underwater.
- Added the **Moonward Ring**, which removes Blindness and Darkness.
- Added the **Green Omen**, which can double the drops from mature crops.
- Added the **Witchheart Cluster**, granting two additional hearts.
- Added the **Wyrd Feather**, which can negate direct melee or projectile hits.
- Added **Earplugs** as an accessory, protecting their wearer from Mandrake cries.
- The **Sage Pendant** now works while worn or held in the off hand, tripling experience gains at the cost of durability.

## Enchanted Plants & Herbalism

- Added working on-the-go activations for Grimshade, Nautilite, and Windsong by holding the enchanted plant on the off-hand and a Hex Focus.
- Improved the growth and natural propagation of herbs and wild crops. Bonemealing Witchweed, Spirit Bloom, Dreamshroom, Siren Kelp, Ghost Fern, Celestial Bloom, or Lotus Flower now attempts controlled nearby propagation instead of directly dropping another item.
- Bonemealing Wild Mandrake or Wild Sunfire Tomato can now spread one matching plant nearby. Spreading uses an 80% success chance, respects local density limits, and validates terrain before placement.
- Wild Mandrake and Wild Sunfire Tomato can now be harvested with shears to obtain the wild plant itself.


## Recipe Viewers & Verdant Grimoire

- Improved Nature’s Ritual displays in EMI, JEI, and REI, including variable offerings and soul-sacrifice indicators.
- Updated in-book ritual recipe displays for the overhauled system.
- Expanded the Verdant Grimoire with the new ritual rules, summoning recipes, items, accessories, brew, and enchanted-plant information.

## Fixes & Improvements

- Improved ritual-table rendering, offering displays, particles, and synchronization.
- Improved Herb Jar and thrown Cinderhew rendering across Fabric and NeoForge.
- Improved several combat and status-effect interactions, including thorn arrows, Hollow Silence, cobweb movement, magic resistance, and Mandrake cries.
- Improved tool compatibility through standard melee, ranged, axe, mining, durability, and enchantment tags.
- Improved optional Accessories compatibility and platform parity.
- Corrected Silk Moth spawning and several vegetation biome assignments.
- Corrected Herbalist Huts spawning to suitable biomes, with dedicated plant and supply loot.
- Improved Cottonwood and Willow rendering registration on NeoForge.
- Fixed a Fabric 1.21.1 client crash when rendering Willow standing and wall signs.
- Fixed custom sign registration on NeoForge 1.21.1 so Willow and Cottonwood sign materials resolve correctly.
- Fixed mature Mandrakes applying an invalid Stunned effect reference on 1.21.1.
- Fixed the Fabric 1.20.1 Thorn Arrow Bleeding duration to the intended 60 ticks.
- Fixed Herbalist Hut pool and structure references that could prevent or alter generation.

## Compatibility
- Added conventional biome-tag support so appropriately classified modded biomes can generate Hexalia's wgeneration.
- Added accessory integration for: Accessories on 1.21.1, Trinkets on Fabric 1.20.1 and Curios on Forge 1.20.1.