# Hexalia 1.3

## New Content

### Items & Tools
- **Thornbow & Thorn Arrow**: Bow that uses its own durability for projectiles; arrows inflict Bleeding effect
- **Briar Sickle**: Harvests grass/leaves in an area; shift-click to shear blocks
- **Rootshaper Pikacaxe**: Shape-shifts between pickaxe and shovel; high enchantability; shift to toggle 3×3 mining mode
- **Spiritroot Tether**: Captures mobs and teleports them to bound Spirit Blooms
- **Ladle**: New item used for stirring the Small Cauldron
- **Salves**:
  - Brambleguard Salve: Grants Brambleguard effect
  - Mender's Salve: Grants short-duration Regeneration
- **New Armor Sets**:
  - **Silkweave Set**: Iron-tier protection, grants magic resistance (replaces Bogged and Ghost armor materials)
  - **Moonweave Set**: Diamond-tier protection, enhanced magic resistance, extends Brew duration
  - **Bloomwrap Set**: Iron-tier protection, each piece grants unique special effect

### Blocks & Plants
- **Lourdes**: Enchanted plant that passively grants Regeneration in an area; cleanses negative effects when fed Lotus Blossom; stronger effect on animals
- **Aegiflora**: Enchanted plant that prevents creeper explosions in large area; withers after use, then becomes Dead Bush
- **Mortar & Pestle**: Converted into a block with block entity and crafting recipes
- **Small Cauldron**: Major overhaul with new brewing system (see Mechanics)

### Entities
- **Cacofey**: New entity found in Jungles; steals edible items from player inventory; when tamed, can be bound to a container to harvest and store crops

### Effects
- **Brambleguard**: Increases armor per level; grants immunity to Bleeding
- **Bloodlust** (rework): Heals portion of damage dealt; disables Regeneration while active
- **Spikeskin** (rework): Increases armor; reduces movement speed by 10%
- **Siphon** (rework): Increases mining speed and item attraction; adds extra exhaustion per block broken
- **Slimewalker** (rework): Negates fall damage, allows upward bounce when sneaking; applies Slowness I while grounded
- **Daybloom** (rework): Grants Regeneration and Speed in daylight; damages user in low light
- **Arachnid Grace** (rework): Grants wall climbing, removes Poison; applies Weakness in water/rain/bubble columns
- **Hollow Silence** (new effect): Silences presence near sound-sensitive entities; applies periodic Darkness while active

### Censer Combinations (Witchweed Additions)
- **Blighted Bloom** (Witchweed + Dreamshroom): Corrupts terrain outward, converts soil to mycelium, sprouts mushrooms, rarely turns cows to Mooshrooms
- **Tidal Pull** (Witchweed + Siren Kelp): Creates current dragging mobs and items toward censer
- **Withering Calm** (Witchweed + Ghost Fern): Applies Wither II to all entities while removing mob aggression
- **Hollow Aura** (Witchweed + Spirit Bloom): Periodically strips all beneficial effects from nearby entities

### Revised Censer Effects
- **Tidewarden** (Siren Kelp + Spirit Bloom): Grants Resistance and Slow Falling
- **Ethereal Grazing** (Ghost Fern + Siren Kelp): Compels same-species adult animals to breed without food
- **Tide's Memory** (Dreamshroom + Siren Kelp): Periodically releases aquatic loot from water, occasionally summons Guardian
- **Phantom Drift** (Dreamshroom + Ghost Fern): Phases loose items into nearest containers
- **Undead Veil** (Ghost Fern + Spirit Bloom): Pacifies all undead mobs, removing aggression

## Changes

### Blocks & Items
- **Mutavis**: Now crafted in Mortar and Pestle; can be used from Dispenser; added transmutation for Witchweed, Cottonwood Sapling, Willow Sapling
- **Morphora**: Now displays message if morphing fails
- **Dreamcatcher**: Requires Fire Node fuel (lasts 3 nights); burns Phantoms while active
- **Ghostveil Rework**: Now reduces mob detection range instead of providing invisibility
- **Bogshade Boots**: Grants swimming speed and increased speed in Mud
- **Witchweed**: Added to Censer combinations (see above)
- **Armor Materials**: Removed Bogged and Ghost; added Silkweave as mid-tier material
- **Textures**: Updated for multiple items and blocks

### Mechanics
- **Small Cauldron Brewing System Overhaul**:
  - New flow: Water → Add up to 4 ingredients → Stir with Ladle → Cook → Result
  - Invalid combinations produce Spoiled Mixture
  - Cooking lasts 4 minutes by default
  - Overcooked mixtures (left 4+ minutes after ready) reduce to single serving
  - **Spoiled Mixture**: Emits corrupted particles in 3×3 area, applies Poison to nearby players; cleansed with Lotus Blossom or by breaking block

- **Celestial Infusion Update**:
  - Requires sky exposure and at least 3 Celestial Blooms nearby
  - Added particles and infusion animation
  - Blooms wither into Withered Celestial Blooms after use, then become Dead Bushes

- **Kelpweave Blade Update**: Now has passive riptide-like effect

- **Automation**:
  - Block entities compatible with sided inventories (hoppers, pipes)
  - Mortar and Pestle activates with redstone signal
  - Blocks requiring item activation can be activated via Dispenser

### Silk Moth Breeding System
- Moths hover over light sources instead of just watching them
- Can be bred with Fragrant Nectar
- Lay Egg Clusters on Leaves or Nesting Block (priority)
- Eggs hatch into Silkworms or inside Nesting Block
- Silkworms right-clicked onto logs form Silkworm Cocoon
- Cocoons hatch into more Silk Moths

### World Generation
- Increased rarity of Siren Kelp
- Added Saltsprout spawn in Deserts
- Modified loot chance of Ancient Seeds in Jungle Pyramids to 35%

### Technical
- Added additional JEI entries (Ritual Table, Lotus Blossom, etc.)
- Fixed enchantable tags (DURABILITY_ENCHANTABLE) for all tools, armor, weapons
- Updated Spore particle
- Updated Brew recipes
- Updated Sac recipes
- Added Hollow Silence Brew
- Added Searing Sac
- Numerous bug fixes

## Recipe Updates
- Mortar and Pestle now used for Mutavis crafting
- Brew recipes updated
- Sac recipes updated