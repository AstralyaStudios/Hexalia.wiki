# Configuration

Hexalia includes configurable settings for gameplay balance, rituals, block behavior, enchanted plants, transportation, and visual effects.

---

## Configuration Files

| Minecraft Version | Mod Loader | Configuration File |
| :--- | :--- | :--- |
| **1.20.1** | Fabric | `config/hexalia.json` |
| **1.20.1** | Forge | Common and client TOML files. |
| **1.21.1** | Fabric | `config/hexalia-common.properties` |
| **1.21.1** | NeoForge | Common TOML file. |

---

## Rituals

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Mature Crops** | 8 | Required mature crops for Nature's Ritual when not specified by the recipe. |

---

## Functional Blocks

| Block | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Censer** | Effect Radius | 16 blocks | Area affected by Censer effects. |
| **Censer** | Effect Duration | 6 minutes | Duration of Censer effects. |
| **Small Cauldron** | Overcooking Duration | 4 minutes | Time before a finished mixture is reduced to one serving. |
| **Dreamcatcher** | Detection Radius | 16 blocks | Range for detecting Phantoms. |
| **Dreamcatcher** | Phantom Ignite Duration | 5 seconds | Burn duration applied to Phantoms. |
| **Egg Cluster** | Hatch Duration | 8 minutes | Time required for Egg Clusters to hatch. |

---

## Tools & Items

| Item / Mechanic | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Mutation** | Spawns Item Entity | True | Determines whether mutations spawn items instead of directly placing blocks. |
| **Mandrake** | Scream Radius | 5 blocks | Area affected by the Mandrake's scream. |
| **Mandrake** | Stun Duration | 6 seconds | Duration of the stun effect. |
| **Foul Sac** | Cloud Duration | 8 seconds | Duration of the poison cloud. |
| **Frost Sac** | Cloud Duration | 8 seconds | Duration of the frost cloud. |
| **Searing Sac** | Cloud Duration | 8 seconds | Duration of the fire cloud. |
| **Purifying Sac** | Cloud Duration | 8 seconds | Duration of the cleansing cloud. |
| **Siphon** | Effect Radius | 5 blocks | Area affected by the Siphon effect. |
| **Bleeding** | Damage | 0.5 | Damage dealt per Bleeding damage tick. |

---

## Enchanted Plants

| Plant | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Nautilite** | Duration | 2 minutes | Active duration. |
| **Nautilite** | Effect Radius | 16 blocks | Area affected by its ability. |
| **Windsong** | Duration | 30 seconds | Active duration. |
| **Windsong** | Effect Radius | 6 blocks | Projectile-deflecting radius. |
| **Astrylis** | Duration | 1 minute | Active duration. |
| **Astrylis** | Bonemeal Interval | 12 seconds | Time between growth pulses. |
| **Morphora** | Mutation Radius | 6 blocks | Area affected by mutations. |
| **Grimshade** | Duration | 2 minutes | Active duration. |
| **Grimshade** | Effect Radius | 16 blocks | Aura radius. |
| **Lourdes** | Duration | 30 seconds | Active duration. |
| **Lourdes** | Effect Radius | 8 blocks | Healing and cleansing radius. |
| **Waylock** | Interception Radius | 24 blocks | Area in which eligible teleportation is redirected. |
| **Waylock** | Required Charges | 5 | Charges required to collect Warp Sap. |
| **Waylock** | Charge Interval | 5 seconds | Interval between eligible charge accumulation events. |

---

## Transportation

| Mechanic | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Veilroot Gateways** | Maximum Distance | 4,096 blocks | Maximum horizontal distance between linked gateways. |
| **Veilroot Gateways** | Reentry Cooldown | 1 second | Cooldown between gateway teleportations. |

---

## Entities

| Entity | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Cacofey** | Harvest Radius | 16 blocks | Area an anchored Cacofey searches for mature crops. |

---

## Visual Effects

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Ghost Fern Particles** | True | Enables Ghost Fern ambient particles. |
| **Celestial Bloom Particles** | True | Enables Celestial Bloom ambient particles. |
| **Dreamshroom Particles** | True | Enables Dreamshroom ambient particles. |

---

### Important Notes

- 20 ticks equal 1 second.
- Most gameplay settings are server-side.
- Configuration options may differ between Minecraft versions and mod loaders.
- Consult the generated configuration files for all available settings and accepted values.
- Back up your world before making major configuration changes.