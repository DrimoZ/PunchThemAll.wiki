# PunchThemAll Troubleshooting Guide

Welcome to the PunchThemAll troubleshooting guide. This page aims to help you resolve common issues encountered while using the mod.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Configuration Problems](#configuration-problems)
3. [Interaction Not Working](#interaction-not-working)
4. [Crashes and Errors](#crashes-and-errors)
5. [Additional Support](#additional-support)

---

## Installation Issues

### Mod Not Loading

**Problem:** PunchThemAll mod does not appear in the mod list when launching Minecraft.

**Solution:**
1. **Check Mod Dependencies:** Ensure PunchThemAll mod is compatible with your Minecraft version and Forge version.
2. **Correct Installation:** Verify that the mod JAR file is placed in the `mods` folder within your Minecraft directory.
3. **Forge Version:** Make sure you are using the correct version of Forge that matches the mod requirements.

### Forge Mod Loader Errors

**Problem:** Forge Mod Loader (FML) displays errors related to PunchThemAll during startup.

**Solution:**
1. **Log Analysis:** Check the Forge log (`latest.log`) for specific error messages related to PunchThemAll.
2. **Mod Dependencies:** Ensure all required dependencies for PunchThemAll are installed and up to date.
3. **Mod Version:** Try updating PunchThemAll to the latest version compatible with your Minecraft environment.

---

## Configuration Problems

### Invalid JSON Syntax

**Problem:** Error messages related to JSON syntax or missing properties when loading configurations.

**Solution:**
1. **JSON Validation:** Use online JSON validators or IDE plugins to validate your configuration files for syntax errors.
2. **Property Requirements:** Refer to the mod documentation for required and optional properties in each configuration section.
3. **Example Configurations:** Compare your configuration files with provided examples to ensure correct structure and property usage.

### Incorrect Property Values

**Problem:** Interactions or behaviors in-game do not match intended configurations.

**Solution:**
1. **Property Check:** Double-check each property in your configuration files for accuracy, including item names, block types, and interaction types.
2. **Debugging Tools:** Use Minecraft debug tools or mod-specific logs to track interactions and check property values during gameplay.
3. **Mod Updates:** Ensure you are using the latest version of PunchThemAll, as updates may resolve known issues with property handling.

---

## Interaction Not Working

### Block Interactions Not Triggering

**Problem:** Player interactions with specific blocks do not trigger configured behaviors.

**Solution:**
1. **Block Registration:** Verify that the block types and names specified in your configurations match exactly with Minecraft block IDs.
2. **Interaction Type:** Check the `input_type` property in your configurations to ensure it matches the player action triggering the interaction (e.g., right-click, left-click).
3. **Event Handling:** Review mod-specific event handling code to ensure interactions are correctly registered and triggered in-game.

### Item Requirements Not Enforced

**Problem:** Players can trigger interactions without having the required item in hand.

**Solution:**
1. **Hand Item Check:** Confirm that the `interaction_hand` property in your configurations correctly specifies the required item and hand (main hand, off hand).
2. **Item Detection:** Debug the interaction code to ensure proper detection of items in the player's hand during interactions.
3. **Item Existence:** Check Minecraft item registry and mod compatibility to ensure the specified items exist and are correctly referenced in your configurations.

---

## Crashes and Errors

### Game Crashes When Interacting

**Problem:** Minecraft crashes or freezes when specific interactions are triggered.

**Solution:**
1. **Error Logs:** Examine crash reports (`crash-reports` folder) and Minecraft logs (`latest.log`) for error messages related to PunchThemAll interactions.
2. **Memory Allocation:** Verify that your Minecraft instance has sufficient memory allocated to prevent crashes during mod interactions.
3. **Forge Updates:** Update Forge to the latest recommended version, as updates may include stability fixes for mod interactions.

---

## Additional Support

For additional support and community help, consider the following resources:

- [PunchThemAll Wiki](link-to-wiki): Detailed documentation and examples.
- Mod-specific forums and communities.
- Developer contact information for direct assistance.

If you encounter persistent issues not covered in this guide, don't hesitate to seek help from the PunchThemAll community or the mod developers for personalized assistance.

---
