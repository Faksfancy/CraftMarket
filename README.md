# CraftMarket - Artisan Goods Trading Network

A decentralized marketplace smart contract for artisan goods trading, built on Clarity for the Stacks blockchain. This contract enables artisans to catalog, trade, and manage their goods while earning from their craft.

## Overview

CraftMarket is a blockchain-based trading network that allows artisans to:
- Catalog and list their handcrafted goods
- Trade goods with other artisans
- Exchange goods for earnings
- Create items in workshops with bonus rewards
- Build prestige and earn badges
- Reserve inventory for future use

## Features

### Core Trading Functions

**Catalog Management**
- `catalog-goods`: List items for sale with custom pricing
- `decatalog-goods`: Remove items from your catalog
- `trade-goods`: Purchase goods from other artisans
- `exchange-goods`: Convert goods to earnings through the marketplace

**Workshop System**
- `workshop-create`: Start crafting items in your workshop
- `workshop-complete`: Finish crafting and earn time-based bonuses

**Inventory Management**
- `reserve-inventory`: Lock items for a specific number of blocks
- `claim-reserved`: Retrieve reserved items after the lock period
- `distribute-goods`: Send items to multiple artisans in one transaction

### Prestige & Rewards

- Earn prestige points through successful trades
- Receive special badges from the marketplace admin
- Badge holders gain prestige bonuses and earning rewards
- Track your reputation on the network

## Constants

### Error Codes
- `u100` - not-permitted: Unauthorized access
- `u101` - goods-unavailable: Insufficient inventory
- `u102` - trade-failed: Transaction failed
- `u103` - pricing-error: Invalid price value
- `u104` - quantity-error: Invalid quantity
- `u105` - commission-error: Invalid commission rate
- `u106` - exchange-failed: Exchange transaction failed
- `u107` - duplicate-user: Cannot trade with yourself
- `u108` - inventory-full: Circulation limit reached
- `u109` - capacity-error: Capacity constraint violated
- `u110` - workshop-busy: Workshop items locked
- `u111` - badge-missing: Badge not found
- `u112` - badge-exists: Badge already awarded
- `u113` - payout-failed: Insufficient funds for payout

## Key Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| goods-valuation | 100 | Base value per item |
| artisan-capacity | 10,000 | Maximum capacity per artisan |
| marketplace-commission | 5% | Fee on all trades |
| exchange-ratio | 90% | Conversion rate when exchanging goods |
| inventory-limit | 1,000,000 | Total goods circulation limit |
| workshop-bonus | 10% | Time-based crafting bonus |
| badge-reward | 50 | Earnings bonus for badge recipients |

## Public Functions

### Artisan Functions

#### `catalog-goods (items uint) (value uint)`
List items for sale in your catalog.
- **items**: Number of items to catalog
- **value**: Price per item
- Requires sufficient inventory

#### `decatalog-goods (items uint)`
Remove items from your catalog.
- **items**: Number of items to remove

#### `trade-goods (crafter principal) (items uint)`
Purchase goods from another artisan.
- **crafter**: Address of the selling artisan
- **items**: Number of items to buy
- Deducts payment + commission from buyer's earnings
- Increases buyer's prestige

#### `exchange-goods (items uint)`
Convert inventory to earnings at the exchange rate.
- **items**: Number of items to exchange
- Removes items from circulation

#### `workshop-create (items uint)`
Start crafting items in your workshop.
- **items**: Number of items to create
- Items are locked until completion

#### `workshop-complete (items uint)`
Complete crafting and receive time-based bonuses.
- **items**: Number of items to complete
- Bonus calculated based on blocks elapsed since creation

#### `reserve-inventory (items uint) (blocks uint)`
Lock inventory for future use.
- **items**: Number of items to reserve
- **blocks**: Number of blocks to lock items

#### `claim-reserved`
Retrieve reserved items after the lock period expires.

#### `distribute-goods (recipients (list 10 {artisan: principal, items: uint}))`
Send goods to multiple artisans in one transaction.
- **recipients**: List of up to 10 recipients with item quantities

### Admin Functions

#### `adjust-valuation (value uint)`
Set the base goods valuation (admin only).

#### `adjust-commission (rate uint)`
Set the marketplace commission rate, max 100% (admin only).

#### `adjust-exchange-ratio (ratio uint)`
Set the exchange rate for goods-to-earnings conversion (admin only).

#### `adjust-inventory-limit (limit uint)`
Set the total circulation limit (admin only).

#### `set-artisan-capacity (capacity uint)`
Set the maximum capacity per artisan (admin only).

#### `set-workshop-bonus (bonus uint)`
Set the workshop time bonus rate (admin only).

#### `set-badge-reward (reward uint)`
Set the badge award amount (admin only).

#### `award-badge (artisan principal)`
Award a badge to an artisan (admin only).
- Grants +100 prestige
- Provides badge reward earnings

## Read-Only Functions

- `get-goods-valuation`: Current base valuation
- `get-marketplace-commission`: Current commission rate
- `get-exchange-ratio`: Current exchange ratio
- `get-artisan-inventory (artisan principal)`: Artisan's inventory count
- `get-artisan-earnings (artisan principal)`: Artisan's earnings balance
- `get-goods-listing (artisan principal)`: Artisan's catalog details
- `get-artisan-capacity`: Maximum artisan capacity
- `get-goods-in-circulation`: Total goods in the marketplace
- `get-inventory-limit`: Maximum circulation limit
- `get-workshop-items (artisan principal)`: Workshop status
- `get-reserved-inventory (artisan principal)`: Reserved items details
- `get-artisan-prestige (artisan principal)`: Prestige score
- `has-badge (artisan principal)`: Badge status

## Usage Examples

### Listing Goods for Sale
```clarity
;; Catalog 100 items at 150 units each
(contract-call? .craftmarket catalog-goods u100 u150)
```

### Buying from Another Artisan
```clarity
;; Purchase 50 items from artisan
(contract-call? .craftmarket trade-goods 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM u50)
```

### Creating Items in Workshop
```clarity
;; Start crafting 20 items
(contract-call? .craftmarket workshop-create u20)

;; After some blocks, complete crafting to earn bonus
(contract-call? .craftmarket workshop-complete u20)
```

## Economics

The marketplace operates with a commission-based model:
1. **Trading**: 5% commission on all peer-to-peer trades
2. **Exchange**: 90% return when converting goods to earnings
3. **Workshop**: Time-based bonuses incentivize longer crafting periods
4. **Prestige**: Successful trades build reputation

## Security Considerations

- Only the marketplace admin can adjust economic parameters
- Artisans cannot trade with themselves
- All transactions validate sufficient balances
- Circulation is capped to prevent inflation
- Reserved inventory is time-locked