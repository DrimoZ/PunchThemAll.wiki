*Welcome to the PunchThemAll mod configuration guide! This page will help you understand how to configure interactions, where to place configuration files, provide examples, and detail each property used in the configuration.*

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
<h2 align="center" id="common">Common Configs</h2>

*This part has not yet been implemented in the mod. The common configurations (`pta-common.toml` file) will be added in a future version of **PunchThemAll**.*

<br><br>
<h2 align="center" id="interactions">Custom Interactions</h2>

<h3 id="interaction_model">Empty Interaction Model</h3>

All custom interactions must be created by adding a Json file to the `configs/punchthemall/interactions/` folder. This file must also follow a precise structure so that the mod recognises the interaction. 

So here's a model showing **ALL** the properties that exist and are available : <br>

*(It is important to note that some properties are not mandatory, as explained below, and should only be added if they are necessary for the interaction)*.

```json
{
  "type": "",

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
    "state": {}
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

<br>
<h3 id="main_properties">Main Json Properties</h3>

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
<h3 align="center" id="properties_detail">Detailed Json Properties</h3>

<h4 id="damage_details"><u>Damage Property</u></h4>

 - **Type**: Optional
 - **Description**: Defines whether the player is likely to take damage when performing the interaction
 - **Properties**:
    - `chance` : 
       - **Type**: Required
       - **Description**: Probability of the player getting hurt
       - **Values**: Double (Decimal) - Between `0.0` _(never)_ and `1.0` _(always)_
    - `count` or `min` / `mix` : 
       - **Type**: Required
       - **Description**: Amount of life lost by the player
       - **Values**: Integer - Greater then `0`
 - **Example**:
    - _1 heart every interaction (100% Chance)_
    ```json
    "damage": {
      "chance": 1.0,
      "count": 1
    },
    ```
 
<h4 id="hunger_details"><u>Hunger Property</u></h4>

 - **Type**: Optional
 - **Description**: Defines whether the player is likely to consume food when performing the interaction
 - **Properties**:
    - `chance` : 
       - **Type**: Required
       - **Description**: Probability of the player consuming food
       - **Values**: Double (Decimal) - Between `0.0` _(never)_ and `1.0` _(always)_
    - `count` or `min` / `mix` : 
       - **Type**: Required
       - **Description**: Amount of food lost by the player
       - **Values**: Integer - Greater then `0`
 - **Example**:
    - _Between 2 and 8 food (50% Chance)_
    ```json
    "hunger": {
      "chance": 0.5,
      "min": 2,
      "max": 8
    },
    ```
 
<h4 id="hand_details"><u>Hand Property</u></h4>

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
          - **Values**: `{"whitelist": [...], "blacklist: [...]"}` - Any NBTs (Check [NBT Section]() for more information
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

<h4 id="block_details"><u>Block Property</u></h4>

 - **Type**: Optional
 - **Description**: Defines parameters related to the block interaction.
 - **Properties**:
    - `block` or `fluid` or `tag`
      - **Type**: Required
      - **Description**: Specifies the block to perform the interaction on.
      - **Values**: Any Block, Fluid or BlockTag - Using a Tag allows to use any block having that tag
    - `state`
      - **Type**: Optional
      - **Description**: Specifies the precise BlockStates the block has to have (Whitelist / Blacklist)
      - **Values**: `{"whitelist": [...], "blacklist: [...]"}` - Any BlockState (Check [BlockStates Section]() for more information
    - `nbt`
      - **Type**: Optional
      - **Description**: Specifies the precise NBTs the block has to have (Whitelist / Blacklist)
      - **Values**: `{"whitelist": [...], "blacklist: [...]"}` - Any NBTs (Check [NBTs Section]() for more information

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

### `interacted_block`
- **Type**: Required
- **Description**: Defines parameters related to the block interaction.
- **Properties**:
  - `block_type` Type of block interaction
    - **Type**: Required
    - **Description**: Type of block for the interaction
    - **Values**: `block` / `fluid` / `air`
  - `block_base`
    - **Type**: Required when `block_type` is `block` or `fluid` 
    - **Description**: Base block to interact with, including optional NBT tags
    - **Values**: `{"block": "XXX"}` / `{"fluid": "XXX"}`
  - `block_transformation`
    - **Type**: Optional
    - **Description**: Specifies parameters for block transformation upon interaction. When configured, this feature allows the block being interacted with to potentially transform into another block with a specified probability.
    - **Properties**:
      - `transformation_chance` Type of block interaction
        - **Type**: Required
        - **Description**: Chance for Block Transformation
        - **Value**: Double between `0` and `1`
      - `transformation_type` Type of block interaction
        - **Type**: Required
        - **Description**: Type of block for the interaction
        - **Values**: `block` / `fluid` / `air`
      - `transformed_base`
        - **Type**: Required when `decay_type` is `block` or `fluid` 
        - **Description**: Base block to interact with, including optional NBT tags
        - **Values**: `{"block": "XXX"}` / `{"fluid": "XXX"}`
- **Example**:
  ```json
  "interacted_block": {
    "block_type": "block",
    "block_base": {
      "block": "minecraft:bedrock"
    },
    "block_transformation": {
      "transformation_chance": 0.5,
      "transformation_type": "block",
      "transformed_base": {
        "block": "minecraft:dirt"
      }
    }
  }
  ```

### `drop_pool`
- **Type**: Required
- **Description**: List of items that can drop from the interaction
- **Properties**:
  - `item` or `tag`
    - **Type**: Required
    - **Description**: Item to drop (Takes first item of Tag pool if tag provided)
    - **Values**: `{"item": "XXX"}` / `{"tag": "XXX"}`
  - `count`
    - **Type**: Optional
    - **Description**:  Number of items dropped
    - **Values**: Integer `> 0` (Default : `1`)
  - `chance`
    - **Type**: Required
    - **Description**: Probability of the item dropping
    - **Values**: Integer `> 0`
- **Example**:
 ```json
  "drop_pool": [
    {
      "item": "minecraft:iron_ingot",
      "count": 1,
      "chance": 10
    },
    {
      "tag": "minecraft:planks",
      "chance": 10
    }
  ]
  ```
