*Welcome to the PunchThemAll mod configuration guide! This page will help you understand where configuration files live, the global `pta-common.toml` options, and the (legacy) interaction JSON model.*

> **Writing interactions?** Since **2.0.0**, the recommended format is **`schema_version: 2`**.
> Start with the **[Getting Started](Getting-Started)** guide and the full
> **[Interaction Format](Interaction-Format)** reference. The interaction model documented lower on
> this page is the original (schema 1) format — it still works, but is deprecated.

***

<h1 align="center" id="overall">Overall Information</h1>
The configuration files for PunchThemAll are located in the `config/punchthemall` folder within your Minecraft directory. Initially, these files are not present when you download the mod. However, they will be automatically generated the first time you launch the game.
<br>
<br>

This is what your config folder will look like once the game has been run at least once:
```
Minecraft Directory/
└── config/
    └── punchthemall/
        ├── pta-common.toml
        └── interactions/
```
    

This folder is divided into two separate parts: 
- The `pta-common.toml` file contains configuration properties that affect the operation of the entire mod. Once this file has been modified, you will need to restart the game completely for the changes to take effect.
- The `interactions` folder is empty for the moment. It will be in this folder that files in Json format will have to be added to create custom interactions with PunchThemAll.

<br><br>
<h1 align="center" id="common">Common Configs</h1>

The `pta-common.toml` file controls global behaviour, grouped into sections. Most values are read
live; loader options apply on `/reload` or world load. Highlights:

| Section | Purpose | Key options |
| --- | --- | --- |
| `Interactions` | Global pipeline & gates | `enabled`, `cooldown_ticks`, `max_matches_per_click`, `cancel_vanilla_interaction`, `allow_left_click`, `allow_right_click`, `allow_block_interactions`, `allow_air_interactions`, `allow_fluid_interactions`, `allow_transformations` |
| `Players` | Real/fake-player behaviour | `allow_fake_players`, `apply_cooldown_to_fake_players`, `apply_player_effects_to_fake_players`, `allow_player_damage`, `allow_food_consumption` |
| `Drops` | Inventory insertion & world drops | `place_in_inventory`, `place_fake_player_drops_in_inventory`, `world_drop_offset`, `world_drop_velocity` |
| `Loader` | JSON discovery | `load_from_datapacks`, `recursive_discovery`, `fail_fast`, `lowercase_generated_ids` |
| `Debug` | Diagnostics | `log_loaded_interactions`, `log_skipped_interactions` |

**Datapack loading (optional).** Set `Loader.load_from_datapacks = true` to also load interactions
from `data/<namespace>/pta/interaction/*.json` inside datapacks, layered on top of the config folder
(a datapack file overrides a config file with the same id) and synchronised to clients by vanilla.

See the full, per-key reference with defaults and presets in
[configuration.md](https://github.com/DrimoZ/PunchThemAll/blob/master/docs/configuration.md).

<br><br>
<h1 align="center" id="interactions">Custom Interactions</h1>

<div align="center">
<i>PunchThemAll provides no interaction by default. Each mod user must create their own interactions based on this wiki and examples, according to their needs.</i>
</div>

<h2 align="center" id="interaction_model">Empty Interaction Model</h2>

All custom interactions must be created by adding a Json file to the `configs/punchthemall/interactions/` folder. This file must also follow a precise structure so that the mod recognises the interaction. 

So here's a model showing **ALL** the properties that exist and are available : <br>

*(It is important to note that some properties are not mandatory, as explained below, and should only be added if they are necessary for the interaction)*.

```json
{
  "type": "",

  "damage": {
    "chance": 0.0,
    "count": 0
  },

  "hunger": {
    "chance": 0.0,
    "min": 0,
    "max": 0,
  },

  "hand": {
    "hand": "",
    "item": {
      "item": "", // Or tag
      "nbt": {
        "whitelist": {},
        "blacklist": {}
      }
    },
    "consumable": false,
    "damageable": false,
    "chance": 0
  },

  "block": {
    "block": "", // Or tag - fluid
    "nbt": {
      "whitelist": {},
      "blacklist": {}
    },
    "state": {
      "whitelist": {},
      "blacklist": {}
    }
  },
  
  "transformation": {
    "chance": 0,
    "block": "", // Or fluid
    "nbt": {},
    "state": {},
    "sound": "",
    "particles": ""
  },
  
  "pool": [
     {
       "item": "",  // Or tag
       "chance": 0,
       "min": 0,
       "max": 0
     },
     {
       "item": "minecraft:air",
       "chance": 0,
       "count": 0
     }
   ]
 }
```
<div align=center><i>Remember to remove the unused properties</i></div>

<br>
<h2 align="center" id="main_properties">Main Json Properties</h2>

|   Property Name  |  Description                                              |  Type      |        Allowed Values        |
|:----------------:|:----------------------------------------------------------|:----------:|:----------------------------:|
| `type`           | Type of player action required to trigger the interaction | Required |  `right_click`<br>`shift_right_click`<br>`left_click`<br>`shift_left_click`
| `damage`         | Defines whether the player is likely to take damage when performing the interaction | Optional |  [Damage Wiki](Configuration#damage_details)
| `hunger`         | Defines whether the player is likely to consume food when performing the interaction | Optional |  [Hunger Wiki](Configuration#hunger_details)
| `hand`           | Defines the hand and item required for the interaction - If not defined, an empty hand is required to perform the interaction | Optional |  [Interaction Hand Wiki](Configuration#hand_details)
| `block`          | Defines parameters related to the block the player must interact with - If not defined, interaction will take place in the air | Optional |  [Interacted Block Wiki](Configuration#block_details)
| `transformation` | Specifies parameters for block transformation upon interaction. When configured, this feature allows the block being interacted with to potentially transform into another block with a specified probability | Optional |  [Transformation Wiki](Configuration#transformation_details)
| `pool`          | List of items that can drop from the interaction | Optional |  [Drop Pool Wiki](Configuration#pool_details)

_Note : Optional properties can be removed from the model if not used for the interaction. An interaction only composed of a `type` won't work._

<br>
<h2 align="center" id="properties_detail">Detailed Json Properties</h2>

<br>
<h3 id="type_details"><u>Type Property</u></h3>

 - **Type**: Required
 - **Description**: Type of player action required to trigger the interaction
 - **Values**: `right_click` / `shift_right_click` / `left_click` / `shift_left_click`
<br>
<h3 id="damage_details"><u>Damage Property</u></h3>

 - **Type**: Optional
 - **Description**: Defines whether the player is likely to take damage when performing the interaction
 - **Properties**:
    - `chance` : 
       - **Type**: Required
       - **Description**: Probability of the player getting hurt
       - **Values**: Double (Decimal) - Between `0.0` _(never)_ and `1.0` _(always)_
    - `count` or `min` / `max` : 
       - **Type**: Required
       - **Description**: Amount of life lost by the player
       - **Values**: Integer - Greater than `0`
 - **Example**:
    - _1 heart every interaction (100% Chance)_
    ```json
    "damage": {
      "chance": 1.0,
      "count": 1
    },
    ```
<br>
<h3 id="hunger_details"><u>Hunger Property</u></h3>

 - **Type**: Optional
 - **Description**: Defines whether the player is likely to consume food when performing the interaction
 - **Properties**:
    - `chance` : 
       - **Type**: Required
       - **Description**: Probability of the player consuming food
       - **Values**: Double (Decimal) - Between `0.0` _(never)_ and `1.0` _(always)_
    - `count` or `min` / `max` : 
       - **Type**: Required
       - **Description**: Amount of food lost by the player
       - **Values**: Integer - Greater than `0`
 - **Example**:
    - _Between 2 and 8 food (50% Chance)_
    ```json
    "hunger": {
      "chance": 0.5,
      "min": 2,
      "max": 8
    },
    ```
<br>
<h3 id="hand_details"><u>Hand Property</u></h3>

 - **Type**: Optional
 - **Description**: Defines the hand and item required for the interaction.
 - **Properties**:
    - `hand`
      - **Type**: Required
      - **Description**: Specifies the used hand
      - **Values**: `main_hand` / `off_hand` / `any`
    - `item`
      - **Type**: Optional
      - **Description**: Specific item required for the interaction
      - **Properties**:
        - `item` or `tag`
          - **Type**: Required
          - **Description**: Specific item/items required for the interaction
          - **Values**: Existing Item or Tag - Using a Tag allows to use any item having that tag
        - `nbt`
          - **Type**: Optional
          - **Description**: Specifies the precise NBTs the item has to have (Whitelist / Blacklist)
          - **Values**: `{"whitelist": {...}, "blacklist": {...}}` - Any NBTs (Check [NBT Section]() for more information
    - `damageable`
      - **Type**: Optional (Only if `item` is an item with durability and `consumable` is not defined)
      - **Description**: Specifies if the item takes damage during the interaction (Unbreaking works)
      - **Values**: `true` / `false`
    - `consumable`
      - **Type**: Optional (Only if `damageable` is not defined)
      - **Description**: Specifies if the item is consumed during the interaction
      - **Values**: `true` / `false`
 - **Example**:
    - Any Hoe (item with tag `minecraft:hoes`) that has less than `500 Damages` and has `Unbreaking (level II to VII)` and `Fortune III` enchantments. The item will be damaged each interaction.
    ```json
    "hand": {
      "hand": "off_hand",
      "item": {
        "tag": "minecraft:hoes",
        "nbt": {
          "whitelist": {
            "Damage": {
              "RangeTag": [0, 500]
            },
            "Enchantments": [
              {
                "lvl": {
                  "RangeTag": [2s, 7s]
                },
                "id": "minecraft:unbreaking"
              },
              {
                "lvl": 3s,
                "id": "minecraft:fortune"
              }
            ]
          },
        }
      },
      "damageable": true
    },
    ```
<br>
<h3 id="block_details"><u>Block Property</u></h3>

 - **Type**: Optional
 - **Description**: Defines parameters related to the block interaction.
 - **Properties**:
    - `block` / `fluid` / `tag`
      - **Type**: Required
      - **Description**: Specifies the block to perform the interaction on.
      - **Values**: Any Block, Fluid or BlockTag - Using a Tag allows to use any block having that tag
    - `state`
      - **Type**: Optional
      - **Description**: Specifies the precise BlockStates the block has to have (Whitelist / Blacklist)
      - **Values**: `{"whitelist": {...}, "blacklist": {...}}` - Any BlockState (Check [BlockStates Section]() for more information)
    - `nbt`
      - **Type**: Optional
      - **Description**: Specifies the precise NBTs the block has to have (Whitelist / Blacklist)
      - **Values**: `{"whitelist": {...}, "blacklist": {...}}` - Any NBTs (Check [NBTs Section]() for more information)
 - **Example**:
    - Fluix Stairs (from Applied Energistics 2 mod) with their base positioned on the lower half of the block.
    ```json
    "block": {
      "block": "ae2:fluix_stairs",
      "state": {
        "whitelist": {
          "half" : "bottom"
        }
      }
    },
    ```
<br>
<h3 id="tranfromation_details"><u>Transformation Property</u></h3>

 - **Type**: Optional
 - **Description**: Specifies parameters for block transformation upon interaction
 - **Properties**:
   - `chance`
     - **Type**: Required
     - **Description**: Chance for Block Transformation
     - **Value**: Double (Decimal) - Between `0.0` _(never)_ and `1.0` _(always)_
   - `block`
      - **Type**: Required
      - **Description**: Specifies the block to transform to.
      - **Values**: Any Minecraft Block
    - `state`
      - **Type**: Optional
      - **Description**: List of Blockstates the block will have
      - **Values**: `{...}` - Any BlockState (Check [BlockStates Section]() for more information)
    - `nbt`
      - **Type**: Optional
      - **Description**: List of NBTs the block will have
      - **Values**: `{...}` - Any NBTs (Check [NBTs Section]() for more information)
    - `sound`
      - **Type**: Optional
      - **Description**: Existing Sound name that will be played when transforming
      - **Values**: Any Sound Id
    - `particles`
      - **Type**: Optional
      - **Description**: Precise existing block the break particles will be copied
      - **Values**: Any Block Id
 - **Example**:
    - 20% chance of transforming into a Crafting Table. Produces Diamond Block Particles and a Beacon activation when the block is transformed
    ```json
    "transformation": {
      "chance": 0.2,
      "block": "minecraft:crafting_table",
      "particles": "minecraft:diamond_block",
      "sound": "minecraft:block.beacon.activate"
    },
    ```
<br>
<h3 id="pool_details"><u>Drop Pool Property</u></h3>

 - **Type**: Optional
 - **Description**: List of items that can drop from the interaction
 - **Values**: `[...]` - List of Drop Items
   - `item` / `tag`
     - **Type**: Required
     - **Description**: Item that will be dropped
     - **Values**: Any Item or ItemTag - Using a Tag will drop one of the specified items - `minecraft:air` will create empty rolls
   - `chance` : 
     - **Type**: Required
     - **Description**: Probability of the item dropping
     - **Values**: Integer - Greater than `0` - Each Chance will be 
   - `count` or `min` / `max` : 
     - **Type**: Required
     - **Description**: Amount of item dropped
     - **Values**: Integer - Greater than `0`
 - **Example**:
   - 10% chance of dropping an Iron Ingot. 10% chance of dropping 1 to 10 plank. 80% chance of dropping nothing
   ```json
   "drop_pool": [
     {
       "item": "minecraft:air",
       "count": 1,
       "chance": 80
     },
     {
       "item": "minecraft:iron_ingot",
       "count": 1,
       "chance": 10
     },
     {
       "tag": "minecraft:planks",
       "min": 1,
       "max": 10,
       "chance": 10
     }
   ]
   ```