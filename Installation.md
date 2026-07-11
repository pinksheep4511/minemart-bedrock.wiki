# Installation

This page explains how to install **Minemart Bedrock** into your Minecraft world, including required toggles, setup steps, and verification checks to ensure the addon is working correctly.

---

## Requirements

Minemart Bedrock requires:

- Minecraft Bedrock Edition
- A world with **Experiments enabled**
- Permission to add behavior packs
- Operator permissions (for server tools)

---

## 1. Download the Addon

Download the latest `.mcaddon` or `.zip` release from:

**https://github.com/pinksheep4511/minemart-bedrock/releases**

Import it into Minecraft by opening the file.

---

## 2. Add the Pack to Your World

1. Open **World Settings**
2. Go to **Behavior Packs**
3. Activate **Minemart Bedrock**
4. Make sure it appears under *Active Packs*

---

## 3. Enable Required Experiments

Minemart Bedrock uses dynamic properties, server UI, and advanced scripting features.  
Enable the following toggles:

### Required Experiments
- **Beta APIs**

---

## 4. Start the World

When you join the world:

- The addon initializes dynamic properties  
- Your player receives the **Minemart Bedrock Menu** item
- A message appears in chat with the prefix: <Minemart Bedrock>

This confirms the addon is running.

If you do **not** see the prefix, check:
- Experiments are enabled  
- The pack is active  
- No conflicting addons are installed  

---

## 5. Verify the Addon is Working

### Check 1 — Menu Item
You should receive a **gold ingot icon** item named: **Minemart Bedrock Menu**

Right‑click / interact to open the main menu.

### Check 2 — Dynamic Properties
The addon automatically creates:

- `minemartbedrock` (boolean flag)
- Gold storage properties
- Personal settings properties

### Check 3 — Actionbar Gold Display
If enabled, you will see Purse: 0 in your actionbar.

### Check 4 — Operator Menu
If you are an operator, open the main menu and find "Operator menu" or run /give @s minemartbedrock:operator_menu and use it.

This opens the Operator Menu.

---

## 6. Multiplayer Notes

Minemart Bedrock is fully multiplayer‑safe:

- All gold is stored in dynamic properties  
- All menus use server‑side UI  
- Auctions, shops, and banking are synchronized  
- No client‑side scripts are used  

For best results:

- Avoid mixing multiple economy addons  
- Ensure all players join with the same version  
- Restart the world after updating the addon  

---

## 7. Updating the Addon

When updating:

1. Remove the old pack  
2. Add the new version  
3. Restart the world  
4. Verify the menu item and prefix appear  

Player gold, settings, and shop data are preserved automatically.

---

## Next Steps

Continue to:

- **[Getting Started](Getting-Started)** — basic concepts and first steps  
- **[User Guide](User-Guide)** — gold, banking, shops, auctions  
- **[Operator Guide](Operator-Guide)** — NPCs, settings, diagnostics  
- **[Developer Reference](Developer-Reference)** — internal modules and APIs