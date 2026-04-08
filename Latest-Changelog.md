# Hexalia 1.3.0

Hexalia 1.3.0 introduces automation, major system overhauls, new creatures, and expanded equipment, improving both progression and gameplay depth.

---

## New Content

### Tools & Items
- **Thornbow & Thorn Arrows** → Uses durability instead of arrows, applies *Bleeding*  
- **Briar Sickle**
  - Harvests plants in a **3×3 area**  
  - Right-click breaks and drops items normally  
  - Shift + Right-click shears blocks directly  

- **Rootshaper**
  - Switches between **pickaxe and shovel** automatically  
  - Optional **3×3 mining mode** (Shift while mining)  
  - High enchantability  

- **Spiritroot Tether**
  - Captures and releases mobs  
  - Preserves mob data  
  - Can bind to **Spirit Blooms** for teleportation  

- **Ladle**
  - Required to **stir the Small Cauldron** and begin brewing  

---

### Weapons
- **Kelpweave Blade**
  -  Now gains **riptide-like mobility** in water/rain when right-clicking 

---

### Throwable Sacs
- **Searing Sac** → Bleeding + burning  

---

## Armor & Equipment

### Utility Wearables
- **Ghost Veil**
  - Reduces **mob detection range**  

- **Bogshade Boots**
  - Increases **swim speed**  
  - Grants speed on **Mud**  

---

### Armor Sets

#### Silkweave Set (Iron Tier)
- Iron-tier durability and resistance  
- +5% **magic resistance per piece**  
- +10% **full set bonus**  

#### Moonweave Set (Diamond Tier)
- Diamond-tier durability and resistance  
- +10% **magic resistance per piece**  
- +10% **full set bonus**  
- Extends brew duration by **+2 minutes**  

#### Bloomwrap Set (Iron Tier)
Each piece grants a unique effect:
- **Hat** → Knockback resistance + stun protection  
- **Robes** → Reflects damage to attackers  
- **Leggings** → Regeneration near flowers  
- **Boots** → Increased speed on leaves  

**Magic Damage Includes:**
- Magic & indirect magic  
- Wither  
- Dragon Breath  

---

### Consumables
- **Brambleguard Salve** → Defense + Bleeding immunity  
- **Mender’s Salve** → Short Regeneration  

---

## New Entity — Cacofey

- **Wild**
  - Steals food from players and consumes it  

- **Tamed**
  - Tamed with **Galeberries Cookie** (chance-based)  

- **Automation Utility**
  - Can be anchored to a container using a **Hex Focus**  
  - Harvests and replants nearby crops  
  - Deposits items into its bound container  

- **Modes**
  - Follow / Stay / Wander (required for farming)  

---

## Blocks & Plants

- **Lourdes**
  - Passive regeneration aura and cleanses negative effects when fed a Lotus Blossom

- **Aegiflora**
  - Prevents creeper explosions  
  - Withers after activation 
  - After a second use it turns into a Dead Bush

- **Mortar & Pestle**
  - Functional crafting block  

- **Small Cauldron**
  - Reworked brewing system  

---

## Brewing Overhaul

- Lit: Right-clicking the block with a Flint and Steel to heat it
- Flow: **Water → Ingredients (max 4) → Stir → Cook → Result**  
- Requires **Ladle** to start  
- Cooking time ~4 minutes  

### Spoiled Mixture
- Created from invalid recipes  
- Emits particles and applies **Poison**  
- Removed with Lotus Blossom or breaking  

- Overcooking reduces output  

---

## Effects Update

### New
- **Hollow Silence**
  - Silences presence for entities such as the Warden
  - Applies periodic Darkness  

### Reworked (with trade-offs)
- Bloodlust, Spikeskin, Siphon  
- Slimewalker, Daybloom, Arachnid Grace  

---

## Censer Expansion

- Added **Witchweed combinations**  
- Improved existing combinations for:
  - Utility  
  - Automation  
  - Mob control  

---

## Silk Moth Overhaul

- Hover over light sources  
- Breedable with **Fragrant Nectar**  
- Lay **Egg Clusters**  

Lifecycle:
- Eggs → Silkworms  
- Silkworms → Cocoons  
- Cocoons → Silk Moths  

---

## Automation

- **Dispensers**
  - Can use **Hex Focus** to activate enchanted plants  
  - Can feed **Lourdes** and **Astrylis**  

- **Item Transport**
  - All inventory blocks support:
    - Hoppers  
    - Pipes  

- **Redstone**
  - **Mortar & Pestle** can be triggered automatically  

Applies to:
- Small Cauldron, Censer, Ritual Brazier/Table  
- Nesting Block, Shelf, Mortar & Pestle  

---

## World & Balance

- **Saltsprout** now spawns in Deserts  
- Adjusted rarity of certain plants  
- Updated loot tables  

---

## Gameplay Changes

- **Mutavis** → Crafted in Mortar & Pestle, usable via Dispenser  
- **Morphora** → Displays failure feedback  
- **Dreamcatcher** → Requires fuel, burns Phantoms  
- **Sacs** → Cheaper recipes, improved effects  

---

## *Integration**

Recipe viewing and in-game documentation have been restructured to improve stability, compatibility, and clarity.

* **REI added to Forge 1.20.1 and NeoForge 1.21.1**
* **EMI added across all loaders and versions**
* **JEI added to Fabric 1.20.1**
* **Fabric 1.21.1 uses REI and EMI**
* **Patchouli added across all loaders and versions**

All Hexalia systems are fully supported across the available viewers, including custom categories for rituals, brewing, and processing.

The **Verdant Grimoire** now provides in-game documentation for mechanics that are not explicitly shown in recipe viewers, including:
* Enchanted Plant effects  
* Censer aura combinations  
* Brewing and system explanations  
* Equipment, tools, entities, and automation  

JEI is not included on Fabric 1.21.1 due to compatibility limitations with the current toolchain, making REI and EMI the stable alternatives on that version.

---

## Visual & Technical

- Updated textures  
- Fixed enchantability tags  
- Updated particles and recipes  
- Bug fixes  