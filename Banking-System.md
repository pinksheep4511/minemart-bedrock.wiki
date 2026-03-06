The **Banking System** manages player bank accounts, allowing players to store gold safely outside their purse. It supports deposits, withdrawals, savings interest, and transaction tracking.

The system is primarily accessed through the **Banker NPC**.

# Overview

The banking system includes two accounts:

| Account | Purpose |
|------|------|
| **Chequing** | Daily transactions and payments |
| **Savings** | Long‑term storage with interest |

Each player has both accounts automatically created when they first access the bank.

# Chequing Account

The **chequing account** is designed for frequent transactions.

## Features

- Deposit gold from purse  
- Withdraw gold to purse  
- No transaction limits  
- Transaction history tracking  

## Deposit Flow

1. Player selects **Deposit** from the banker menu  
2. Player selects an amount:
   - 100%
   - 50%
   - 20%
   - Custom
3. System checks purse balance  
4. Gold is removed from the purse  
5. Gold is added to the chequing account  
6. Transaction is recorded  

## Withdrawal Flow

1. Player selects **Withdraw**  
2. Amount is chosen  
3. System checks the chequing account balance  
4. Gold is transferred to the purse  
5. Transaction recorded  

# Savings Account

The **savings account** is used for storing large amounts of gold and earning interest.

## Features

- Deposit and withdraw funds  
- Earn interest periodically  
- Transaction limits  
- Transaction cooldowns  
- Excess transaction fees

Unlike chequing accounts, savings accounts limit how many transactions can occur during a time period. By default, players are limited to 6 transactions per 600 minutes (10 hours). Server administrators can reset transaction counts.

# Interest System

Savings accounts generate interest over time.

Interest depends on:

- Current savings balance  
- Interest rate  
- Maximum payout  
- Minimum balance requirement  

## Interest Calculation

Interest is calculated periodically using the formula:
interest = savings_balance * interest_rate

The result may be capped by a **maximum payout limit**.

Once calculated, the interest is added to the savings balance.

# Transaction History

The system records recent banking transactions.

Each record includes:

- Transaction type (Deposit / Withdraw)  
- Amount  
- Resulting balance  
- Timestamp  

The last ten transactions are stored for each account. Players may clear their history through the bank interface.

# Banker NPC Integration

Players interact with the banking system through the **Banker NPC**.

Available options include:

- Access Chequing  
- Access Savings  
- Deposit funds  
- Withdraw funds  
- View transaction history  

The NPC triggers the banking UI and executes the underlying functions.

# Admin Controls
Server operators can manage the banking system with additional features, including:

- Reset savings transaction limits
- Adjust interest settings
- Remove banker NPC

# Configuration

The banking system allows several configurable options.

| Setting | Description |
|------|------|
| `Interest Rate (%)` | Percentage interest earned |
| `Maximum Interest` | Maximum interest per cycle |
| `Minimum Balance for Interest` | Minimum savings account balance required for interest |
| `Savings Account Transaction Limit` | Max savings transactions per period |
| `Savings Account Transaction Cooldown (Minutes)` | Delay between savings transactions |
| `Excessive Transaction Fee` | Fee for exceeding limits |

# Related Systems

The banking system integrates with:

- **Currency System**
- **Banker NPC**
- **Transaction History**
- **Server Economy**