# PunchThemAll Mod Configuration Guide

Welcome to the PunchThemAll mod configuration guide! This page will help you understand how to configure interactions, where to place configuration files, provide examples, and detail each property used in the configuration.

## Configuration Files

### Location

Configuration files for PunchThemAll are located in the `config/punchthemall` folder within your Minecraft directory.

### File Naming

Each configuration file should be named appropriately to reflect its purpose or interaction. For example, `example_interaction.json`.

## Example Configuration

Here's an example configuration JSON file with explanations of each property:

```json
{
  "input_type": "right_click",
  "interaction_hand": {
    "hand": "main_hand",
    "item": {
      "item": "minecraft:diamond_pickaxe"
    },
    "damage": true
  },
  "interacted_block": {
    "block_type": "block",
    "block_base": {
      "block": "minecraft:bedrock",
      "nbt": {}
    },
    "block_decay": {
      "decay_chance": 0.5,
      "decay_type": "block",
      "decay_base": {
        "block": "minecraft:dirt",
        "nbt": {}
      }
    }
  },
  "drop_pool": [
    {
      "item": "minecraft:iron_ingot",
      "count": 1,
      "chance": 10
    }
  ]
}
```

## Configuration Properties
### `input_type`
- **Type**: Required
- **Description**: Type of player action required to trigger the interaction.
- **Values**: `right_click` / `shift_right_click` / `left_click` / `shift_left_click`

### `interaction_hand`
- **Type**: Optional
- **Description**: Defines the hand and item required for the interaction.
- **Properties**:
  - `hand`
    - **Type**: Required
    - **Description**: Specifies the hand used
    - **Values**: `main_hand` / `off_hand` / `any`
  - `item`
    - **Type**: Optional
    - **Description**: Specific item required for the interaction
    - **Values**: `{"item": "XXX"}` / `{"tag": "XXX"}`
  - `damage`
    - **Type**: Optional (Only if `item` is an item with durability)
    - **Description**: Specifies if the item takes damage during the interaction (Unbreaking works)
    - **Values**: `true` / `false`



Example:
json
Copier le code
"interaction_hand": {
  "hand": "main_hand",
  "item": {
    "item": "minecraft:diamond_pickaxe"
  },
  "damage": true
}
interacted_block
Description: Defines parameters related to the block interaction.
Properties:
block_type: Type of block interaction (block, air, fluid).
block_base: Base block to interact with, including optional NBT tags.
block_decay (optional): Specifies block transformation parameters upon interaction.
Examples:
json
Copier le code
"interacted_block": {
  "block_type": "block",
  "block_base": {
    "block": "minecraft:bedrock",
    "nbt": {}
  },
  "block_decay": {
    "decay_chance": 0.5,
    "decay_type": "block",
    "decay_base": {
      "block": "minecraft:dirt",
      "nbt": {}
    }
  }
}
drop_pool
Description: List of items that can drop from the interaction.
Properties:
item: Item to drop (can be an item or tag).
count (optional): Number of items dropped (default is 1).
chance: Probability of the item dropping.
Example:
json
Copier le code
"drop_pool": [
  {
    "item": "minecraft:iron_ingot",
    "count": 1,
    "chance": 10
  }
]
Conclusion
Configuring PunchThemAll allows you to create customized interactions and behaviors within Minecraft. Experiment with different configurations to create unique gameplay experiences!

For more detailed documentation and examples, refer to the PunchThemAll Wiki.

Happy configuring!
