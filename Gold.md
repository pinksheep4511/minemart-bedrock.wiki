Gold is the primary currency used in Minemart Bedrock. Players earn gold through gameplay activities and spend it in shops, listings, and other economic features.

Gold is stored in a player's **purse** and can also be moved into a **savings account** for interest.

# Overview

Gold powers the entire Minemart Bedrock economy.

Players can:

- Earn gold from gameplay
- Spend gold in server shops
- Buy items from other players
- Deposit gold into savings accounts
- Lose gold when dying (depending on settings)

Gold is tracked using player dynamic properties.

# Purse

The **purse** is the player's main wallet.

Gold in the purse can be used instantly for:

- Server shop purchases
- Player shop purchases
- Market listings
- Other economic actions

Example display:
Purse: 12,450

If enabled, the purse balance appears in the **actionbar**.

# Gold Sources

Gold can be earned from several gameplay systems.

## Mob Kills

Players receive gold when killing mobs. The amount depends on the mob type and the amount of XP it drops.

Server operators can control how much gold is earned from mobs with addon settings.

## Fishing

When fishing up an item, players can earn between 10 and 150,000 gold depending on the item caught.

| Item Category | Gold Earned |
|------|------|
| Junk | 10 - 60 |
| Fish | 100 - 600 |
| Treasure | 1,000 - 150,000 |

If the player collects a treasure item, there is a 1/31 chance to earn between 50,000 and 150,000 gold; otherwise, they will earn between 1,000 and 6,000.

## Cat Taming

Players can earn gold by taming cats. This reward is given once the taming event succeeds.

By default, players earn 1,600 gold per black cat tamed and 200 for other variants.

## Playtime Rewards

Players earn gold for staying active on the server. By default, players earn 1,000 gold per 60 minutes of playtime.

# Spending Gold

Gold can be spent in multiple places across Minemart Bedrock.

## Server Shops

Players can purchase items from **server-run shops**.

Example:
Diamond Sword — 10,050 Gold

## Player Shops

Players can create their own shops and sell items to other players.

Gold is transferred directly between players when purchases occur.

## Listings

Players may create listings in their **player shop inventory**.

Other players can purchase items from these listings using gold.

# Bank Accounts

Players may deposit gold into their **bank accounts**. Savings accounts generate interest over time.

Gold must be withdrawn from bank accounts before it can be spent.

# Death Penalties

Players will lose 50% of their purse gold if they die. They can recover 50% of what they lost if it hasn't disappeared beforehand.

If a player kills another player, they instantly get 100% of the gold lost from the death penalty.

Bank account balances are **not affected** by death penalties. Death penalties can be configured in the addon settings.

# Display Options

Players can customize how gold appears by adjusting their personal settings.

Available options include:

- Showing purse balance in the actionbar
- Displaying recently collected gold
- Abbreviating large numbers (1.2M, 5.4B)

# Technical Details

Gold is stored using **Minecraft dynamic properties** attached to each player. All transactions update this value through Minemart Bedrock's economy system.

# Related Systems

- Banking System
- Player Shops
- Server Shops