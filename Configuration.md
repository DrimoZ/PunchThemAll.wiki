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
