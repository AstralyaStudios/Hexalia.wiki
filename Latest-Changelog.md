- Major **Ritual overhaul**:
  * **Nature, Celestial, and Summoning Rituals** now share the Ritual Table system while keeping their own identities.
  * Rituals now use recipe-specific environmental energy costs.
  * Nature and Summoning consume nearby mature crops, while Celestial Rituals use nearby Celestial Blooms.
  * Offerings are now presented more gradually, hovering, shrinking, and being drawn into the catalyst.
  * Added dedicated ritual glyphs, new particles, Fireflies around participating crops, and stronger audiovisual feedback.
  * Added new ritual sounds including `ritual_start`, `ritual_process`, `ritual_end`, `ritual_whispers`, and `firefly_bush`.

- **Celestial Blooms** have been reworked:
  * They now reliably open at night and close during the day.
  * Fresh and Withered Blooms have emissive visuals and emit real light while open.
  * Fresh Blooms emit stronger light than Withered Blooms.
  * Celestial Rituals now degrade Blooms from **Fresh → Withered → Dead Bush**.

- **Sage Pendant** has been completely redesigned:
  * Stores **25% additional XP**, up to **300 XP**.
  * Shift + Right-click releases stored XP.
  * No longer uses durability.
  * Remains usable from the accessory slot or offhand.

- **Bogshade Boots** have been reworked around wetland mobility:
  * Ignore Mud slowdown.
  * Improve shallow-water movement.
  * Improve movement and jumping while partially submerged.
  * No longer gives Water Breathing.

- **Cacofey** received several improvements:
  * Improved steal → flee → eat → resume behavior.
  * Better farming and anchor reliability.
  * Protected from several environmental plant and freezing hazards.
  * Added the new `cacofey_idle` sound.

- **Silk Moths** received major AI polish:
  * Better exploration and navigation.
  * New inspect, rest, and social behavior.
  * Improved light attraction and cooldown handling.
  * Better recovery from stuck or stagnant movement.

- **Mutavis and Morphora** are now more visual and gradual:
  * Mutavis transformations now build up before completing.
  * Morphora performs staged area mutations with visible energy movement.
  * Successful Morphora mutations consume nearby Grass Blocks, turning them into Coarse Dirt.
  * Added the shared **Hex Motes** particle family for magical transformation effects.

- **Moonweave progression** has been adjusted:
  * All Silkweave → Moonweave Ritual recipes now require **2 Diamonds** in addition to their existing offerings.
  * Celestial Bloom energy costs remain unchanged.

- Several smaller gameplay changes:
  * Silkworm Egg output increased to **2**.
  * Most Sacs now stack to 16, with the Purifying Sac retaining its existing stack size.
  * Dreamcatchers no longer require a Fire Node in their crafting recipe; Fire Nodes remain their fuel.
  * Crouch-breaking a Herb Jar drops an empty jar and releases its stored contents separately.
  * Spiritroot Tethers now provide clearer stored-entity feedback and an occupied glint.
  * Cinderhew now has **1561 durability**, matching Rootshaper.
  * Hex Focus and Ladle now use handheld item rendering.

- **Brews and Censers** received several identity and balance adjustments:
  * Spikeskin now uses Rabbage instead of Celestial Crystal.
  * Arachnid Grace now uses Tree Resin instead of Black Dye.
  * Siphon now uses Mandrake instead of Dream Paste.
  * Gravebloom now uses Bone Meal instead of Tree Resin.
  * **Ethereal Grazing** has been renamed to **Spectral Allure**.
  * **Tidal Pull** now pulls entities more strongly the closer they are to the Censer.
  * Phantom Drift received clearer magical feedback.

- Various fixes and polish:
  * Brew Shelf multiplayer syncing.
  * Infused Dirt/Farmland mining behavior.
  * Saltsprout support on Infused Farmland.
  * Herbalist Hut loot cleanup.
  * Mandrake Crop visual fixes.
  * Celestial Bloom emissive rendering fixes.
  * Recipe viewer categories split into **Nature, Celestial, and Summoning**.
  * Improved ritual requirement text and layout.
  * Censer targeting performance improvements.
  * Hexalia's passive accessories can now activate from the offhand as well as supported accessory slots.
  * Expanded accessory compatibility across Accessories, Trinkets, and Curios, depending on the mod loader.
  * Improved Witchheart Cluster activation and removal behavior to prevent its bonus hearts from lingering.
  * Updated the Morphora texture.
  * 1.20.1 armor rendering fixes across Fabric and Forge.