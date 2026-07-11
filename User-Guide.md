# User Guide

This guide explains how players interact with Minemart Bedrock's economy systems: gold, banking, server shops, player shops, auctions, payments, and personal settings. All information here is based on the actual in‑game behavior of the addon.

---

# 1. Gold System

Gold is the main currency of Minemart Bedrock. It is stored safely in dynamic properties and cannot be lost due to inventory wipes.

## How to Earn Gold

### • Mob Kills  
Killing mobs grants gold based on their XP values.

### • Gold Item Pickups  
Picking up custom gold items gives fixed amounts:

### • Taming Cats  
Taming a cat gives a configurable gold reward.

### • Playtime Rewards  
The tick loop may grant gold over time (if enabled).

### • Selling Items  
Sell items through:
- Player Sell Shops  
- Server Shops  

### • Auction Payouts  
Earn gold when your auction ends and someone wins your item.

---

# 2. Banking System (NPC Banker)

Banking is accessed **through Banker NPCs**, not the menu item.

## Accounts
Players have two accounts:

### • Chequing  
- Unlimited transactions  
- Ideal for everyday use  

### • Savings  
- Earns interest  
- Has transaction limits  
- May have cooldowns  
- Best for long‑term storage  

## Banking Actions
Through the Banker NPC, players can:

- Deposit gold  
- Withdraw gold  
- Transfer between accounts  
- View transaction history  
- Earn interest automatically

---

# 3. Server Shops (NPC Server Shop)

Server Shops are NPC‑based shops created by operators.

## What You Can Do
Players can:

- Buy items from server offers  
- Sell items to server offers  
- View stock limits  
- View restock timers  
- See taxes applied to sales  

## Stock Types
Server shops support:

### • Unlimited Stock  
Always available.

### • Limited Stock  
Runs out after a certain number of uses.

### • Dynamic Stock  
Restocks after a configurable timer.

---

# 4. Player Shops

Players create and manage their own shops using the **Minemart Bedrock Menu** item.

## Types of Player Shops

### • Buy Shops  
You request items.  
Other players sell items to you.

### • Sell Shops  
You sell items.  
Other players buy items from you.

## Creating a Shop
From the Minemart Menu:

- Select **Create a player shop**
- Choose Buy or Sell mode
- Set price
- Set amount
- Create listings

## Listing Features

### • Listing Limits  
Operators can configure:
- Max listings per shop  
- Max listing price  
- Creation costs  
- Listing costs  

### • Taxes  
Player Shop sales may have taxes applied.

---

# 5. Auctions (NPC Auction Master)

Auctions are accessed **through Auction Master NPCs**, not the menu item.

## What Players Can Do

### • Create Auctions  
Choose an item, set:
- Amount  
- Starting bid  
- Duration  
- Start on first bid (optional)

### • Bid on Auctions  
Place bids on active auctions.

### • Claim Winnings  
Winners claim items when the auction ends.

### • Claim Refunds  
Non‑winning bidders can claim refunds.

### • Claim Seller Payout  
Sellers claim gold after the auction ends.

## Auction Features

### • Anti‑Snipe  
If a bid is placed near the end, the timer resets.

### • Creation Fees  
Auctions may cost gold to create.

### • Hourly Runtime Fees  
Auctions may charge gold per hour.

### • Taxes  
A percentage of the final bid may be taxed.

### • Maximum Active Auctions  
Players can only have a certain number of active auctions.

---

# 6. Paying Other Players

Players can pay gold to others using the **Minemart Bedrock Menu** item.

## How It Works
- Select **Pay other players**
- Choose a player
- Enter amount
- Confirm

Operators can configure:
- Whether paying is allowed  
- Maximum pay amount

---

# 7. Personal Settings

Players can customize their experience using the **Personal settings** menu.

## Categories

### • General  
Show gold above the hotbar, recent gold collected, exact/abbreviated purse displays, and toggle the Minemart Bedrock Menu item behavior in your inventory.

### • Chat Feedback  
Notifications for:
- Purchases  
- Sales  
- Bids  
- Outbids  
- Auction wins  
- Auction sales  
- Bank interest  

### • Confirmations  
Toggle confirmation prompts for various things, such as:
- Server shop purchases  
- Server shop sales  
- Player shop actions  

### • Addon Settings  
Operators can configure:
- Death penalties  
- PvP rewards  
- Starting gold  
- Pay limits  
- Savings rules  
- Interest rate  
- Auction rules  
- Shop rules  
- Gold source values

---

# 8. Minemart Bedrock Menu

The Minemart Bedrock Menu item opens the main interface.

## Menu Options

### • Create a player shop  
Opens the shop creation UI.

### • Pay other players  
Send gold to another player.

### • Personal settings  
Configure UI, notifications, confirmations, and more.

### • Guide  
Shows an in‑game guide with:
- Gold  
- Server shops  
- Player shops  
- Listing tips  
- NPC restrictions  
- Paying players  
- Banking  
- Auctions  

### • Operator menu (operators only)  
Access operator tools.

---

# 9. Death Penalties

Players lose gold when they die.

## Types of Death Penalties

### • PvE Death  
Lose a percentage of purse gold.
A percentage can be recovered if the player picks it up before it disappears.

### • PvP Death  
Lose a percentage of purse gold.  
Killer receives a percentage of the lost gold.

---

# 10. Summary

Minemart Bedrock provides:

- A safe gold currency  
- NPC‑based banking  
- NPC‑based auctions  
- NPC‑based server shops  
- Player‑created shops  
- Payments  
- Personal settings  
- Operator tools  

Use the Minemart Bedrock Menu for player‑level features.  
Use NPCs for economy systems.