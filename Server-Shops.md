**Server Shops** allow server operators to create NPCs that buy and sell items for the server economy.

These shops are controlled by operators and provide a stable marketplace where players can purchase or sell items using gold.

Server Shops store their data using persistent properties so that shop offers remain saved even after the server restarts.

# 🤖 Creating a Server Shop

1. Open the Operator Menu.
2. Select Summon NPC -> Server Shop.
3. Interact with the NPC.
4. Configure the shop offers.

Once configured, players can interact with the NPC to access the shop menu.

# 📦 Shop Offers

Server Shops use **offers** to define what items players can buy or sell.

Each offer contains:

- Item type
- Item amount
- Price
- Offer mode
- Optional stock limits
- Optional restock timers

Offers are stored as persistent data on the NPC.

# 🛒 Buy Offers

Buy offers allow players to **purchase items from the shop**.

Example:

| Item | Amount | Price |
|-----|------|------|
| Diamond | 1 | 5,000 |
| Iron Ingot | 16 | 12,800 |

When a player buys an item:

1. Gold is removed from the player's balance.
2. The item is added to the player's inventory.
3. The offer usage counter increases.

If the offer has a stock limit, the shop may temporarily run out of stock until it restocks.

# 💰 Sell Offers

Sell offers allow players to **sell items to the shop**.

Example:

| Item | Amount | Price |
|-----|------|------|
| Wheat | 16 | 40 |
| Coal | 16 | 100 |

When a player sells items:

1. The items are removed from the player's inventory.
2. Gold is added to the player's balance.
3. Shop tax may be applied.
4. The offer usage counter increases.

# 📊 Limited Stock

Offers may optionally have a **maximum number of uses**.

When an offer reaches its usage limit:

- The offer becomes **out of stock**
- Players must wait until the shop **restocks**

The shop will automatically restock after the configured time.

# 🔄 Restocking

Server Shops can automatically restock limited offers.

Restocking resets:

- Offer usage count
- Stock availability

Restock timers are tracked internally using server ticks.

# 🔎 Searching Offers

Players can search for offers using filters such as:

- Item ID
- Offer mode (Buy or Sell)
- Stock type (Unlimited or Limited)
- Minimum price
- Maximum price

This makes it easier to find specific items in large shops.

# ⚙️ Managing a Shop

Operators can manage server shops through the **Manage Shop** menu.

Operators can:

- Add new offers
- Edit existing offers
- Remove offers
- Remove all offers
- Configure prices
- Configure stock limits
- Configure restock timers
- Enable or disable buying
- Enable or disable selling

# 🔐 Permissions

Server Shops have two permission levels:

### Players
Players can:

- View shop offers
- Buy items
- Sell items
- Search for offers

### Operators
Operators can:

- Manage shop offers
- Configure shop settings
- Remove the shop NPC

# 🧠 How Server Shops Work

Server Shops store data using **dynamic properties** attached to the NPC.

This includes:

- Shop configuration
- Offer data
- Usage counters
- Restock timers

This ensures that shops remain persistent across server restarts.

# 📌 Tips

- Use server shops to stabilize the economy.
- Avoid setting sell prices higher than buy prices.
- Use stock limits to control item inflation.
- Large shops benefit from the search system.

# 📖 Related Pages

- Player Shops
- Banking System
- Auction System
- NPC Roles