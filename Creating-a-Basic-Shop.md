# Creating a Basic Shop

This guide explains how to create a simple working shop using a **Vendor Machine**.

A basic shop does not require complex logistics, command blocks, or redstone automation. You only need a Vendor Machine, products to sell, and the payment item you want to accept.

## What You Need

For a simple manual shop, you need:

- 1 **Vendor Machine**
- items you want to sell
- items you want to accept as payment
- a suitable place to put the machine

Optional:

- **Vendor Safe** for protected storage or payment collection
- **Vendor Hopper** for owner-aware logistics
- redstone components for purchase-triggered effects

## Basic Concept

A Vendor Machine has three important parts:

- **Stock** — items being sold
- **Price** — items required as payment
- **Vault** — protected storage for payments received from sales

The owner configures the machine from the back side.

Buyers use the machine from the front side.

## Step 1: Place the Vendor Machine

Place the **Vendor Machine** where players can easily access its front side.

When placed, the machine remembers you as its owner.

Only the owner can open the control interface and configure the machine.

## Step 2: Open the Control Interface

Open the machine from the **back side**.

This opens the owner-only control interface.

The control interface contains:

- Stock slots
- Price slots
- Vault slots

Other players cannot access this interface.

## Step 3: Add Products to Stock

Place the items you want to sell into the **Stock** slots.

Each stock position represents one product listing.

A Vendor Machine can list up to **5 different products**.

Example:

- Stock slot 1: Oak Logs
- Stock slot 2: Bread
- Stock slot 3: Iron Ingots

The items placed in Stock are the items buyers will receive after a successful purchase.

## Step 4: Set the Price

For each product, place the required payment item into the matching **Price** slot.

The item type and stack size in the Price slot define the payment requirement.

Example:

- Stock: Oak Log
- Price: Emerald x3

This means one purchase of that product costs 3 emeralds.

Another example:

- Stock: Bread
- Price: Iron Nugget x5

This means one purchase of bread costs 5 iron nuggets.

## Step 5: Check the Front Display

Items listed for sale are displayed on the front panel of the Vendor Machine.

This lets players see what the machine is selling without opening the control interface.

If a product is not displayed correctly, check that the corresponding Stock slot contains an item.

## Step 6: Buyer Uses the Sales Interface

A buyer opens the machine from the **front side**.

This opens the public sales interface.

The buyer can:

- view listed products;
- view prices;
- place payment into the payment slot;
- press the checkout button.

If the payment is valid, the purchase succeeds.

The buyer receives the product, and the payment is deposited into the protected Vault.

## Step 7: Collect Payments

The owner can collect payments from the **Vault** through the back-side control interface.

The Vault is protected storage.

Only the owner can access it.

Other players cannot open the control interface or take payments from the machine.

## Example: Simple Oak Log Shop

Suppose you want to sell oak logs for emeralds.

1. Place a Vendor Machine.
2. Open the back-side control interface.
3. Put Oak Logs into Stock slot 1.
4. Put 3 Emeralds into Price slot 1.
5. Close the control interface.
6. Buyers open the front-side sales interface.
7. Buyers pay 3 Emeralds to buy Oak Logs.
8. Payments go into the Vault.

This is the simplest working shop.

## Optional: Add a Vendor Safe

A **Vendor Safe** can be used as protected storage for supplies or payments.

For example:

- a Vendor Safe above the Vendor Machine can provide protected restock;
- a Vendor Safe below the Vendor Machine can receive protected payment collection.

Ownership must match for protected Vendor logistics.

This is optional for a basic shop.

For details, see:

- [[Vendor Safe]]
- [[Protected Logistics Rules]]
- [[Automatic Restock and Payment Collection]]

## Optional: Add a Vendor Hopper

A **Vendor Hopper** can move items between regular containers and trusted Vendor blocks.

It is useful when you want more flexible shop logistics.

For example:

- move restock items from storage into shop infrastructure;
- move payments from a Vendor Machine into protected storage;
- connect multiple parts of a larger shop system.

Vendor Hopper respects ownership rules when working with Vendor blocks.

This is optional for a basic shop.

For details, see:

- [[Vendor Hopper]]
- [[Protected Logistics Rules]]
- [[Vanilla Hopper Compatibility]]

## Optional: Add Redstone Automation

A successful purchase can emit a short redstone transaction pulse.

This can be used to trigger:

- lamps;
- doors;
- signs or indicators;
- command blocks;
- shop effects;
- custom server automation.

This is optional.

For details, see:

- [[Redstone Transaction Pulse]]

## Common Mistakes

### Opening the Wrong Side

The front side is for buyers.

The back side is for the owner.

If you cannot configure the machine, make sure you are opening the back side and that you are the owner.

### Missing Price

A product without a price cannot be purchased.

Make sure the matching Price slot contains the required payment item.

### Wrong Payment Item

The buyer must use the exact item required by the Price slot.

If the machine asks for emeralds, another item will not work.

### Not Enough Payment

The payment stack must contain enough items.

If the price is Emerald x3, the buyer must provide at least 3 emeralds.

### Vault Full

If the Vault cannot accept the payment, the purchase may fail.

The owner should collect payments regularly or connect protected payment collection.

### Empty Stock

If Stock is empty, the product cannot be purchased.

Restock the machine manually or use protected logistics.

## Basic Shop Checklist

Before opening your shop, check:

- the Vendor Machine has an owner;
- products are placed in Stock slots;
- matching Price slots are configured;
- the Vault has room for payments;
- the front side is accessible to buyers;
- the back side is protected from casual access;
- the shop location is clearly marked.

## Next Steps

After creating a basic shop, you may want to build a more advanced setup:

- add Vendor Safes for protected restock and payment storage;
- add Vendor Hoppers for owner-aware logistics;
- add redstone transaction pulse effects;
- create multiple Vendor Machines for different product categories;
- build a larger market or trading hub.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Automatic Restock and Payment Collection]]
- [[Redstone Transaction Pulse]]
- [[Protected Logistics Rules]]
- [[Crafting Recipes]]