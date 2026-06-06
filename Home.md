![ешеду](/domestia-mods/domestia-vendor-choice/raw/main/docs/assets/github-header.png)

# Domestia Vendor Choice Wiki

**Domestia Vendor Choice** is a Fabric mod for Minecraft that adds owner-aware trading, storage, and logistics tools for multiplayer survival worlds.

The mod is built around player-to-player economy: selling goods, collecting payments, protecting commercial storage, and building automated trade infrastructure while preserving ownership and controlled access.

## Main Idea

Domestia Vendor Choice is not a general decoration mod or a generic storage expansion.

Its purpose is to provide practical tools for multiplayer trade infrastructure:

- player shops
- vending systems
- protected sales revenue
- private commercial storage
- owner-aware logistics
- server economy experiments
- survival-friendly trade automation

The core principle is simple:

> Players should be able to build useful commercial systems without giving up control over their property, inventory, or sales revenue.

## Main Blocks

### Vendor Machine

A player-owned vending machine for direct item exchange.

The owner configures products, prices, and accepted payment items. Other players can use the public sales interface to buy listed goods.

Vendor Machines can also emit a short redstone transaction pulse after a successful purchase, allowing shop owners to connect purchases to redstone devices, command blocks, lamps, doors, indicators, or other automation.

### Vendor Safe

A private owner-protected storage block.

Vendor Safes are used for secure storage, sales revenue, supply stock, and protected logistics. They are designed as part of the commercial infrastructure rather than as generic public storage.

### Vendor Hopper

An owner-protected logistics block.

Vendor Hoppers provide private item movement for trading infrastructure. They can work with regular containers and trusted Vendor blocks, while preserving ownership rules when interacting with Vendor Machines, Vendor Safes, and other Vendor Hoppers.

## Protected Infrastructure

Domestia Vendor Choice uses owner-aware rules for its trading and logistics blocks.

Vendor blocks remember who placed them and use that ownership information to decide who can access, manage, break, or interact with protected contents.

This makes it possible to build automated shop systems without turning private stock, payments, or storage into public infrastructure.

Detailed behavior is described on the dedicated pages for each block and in the protected logistics rules.

## Ownership Rules

Vendor blocks remember their owner when placed.

In general:

- the owner can access and manage the block;
- the owner can break their own block and recover stored contents;
- other players cannot access private contents;
- other players cannot break protected Vendor blocks;
- administrators can remove protected blocks for recovery or moderation, but do not receive private contents.

Specific rules may vary slightly by block and are documented on the corresponding block pages.

## Getting Started

A basic shop setup usually starts with a **Vendor Machine**.

For a simple manual shop:

1. Place a Vendor Machine.
2. Open the control interface.
3. Add products to stock slots.
4. Set the required payment item and price.
5. Let other players buy from the public sales interface.

For more advanced setups, add:

- **Vendor Safes** for protected storage and payment collection;
- **Vendor Hoppers** for owner-aware logistics;
- redstone components or command blocks for purchase-triggered automation.

## Suggested Wiki Pages

Recommended reading order:

- **Vendor Machine**
- **Vendor Safe**
- **Vendor Hopper**
- **Protected Logistics**
- **Crafting Recipes**
- **Ownership and Administrator Rules**
- **Redstone Transaction Pulse**

## Mod Status

Domestia Vendor Choice is currently in beta and is being tested on the Domestia server.

The mod is designed for multiplayer survival gameplay, where trust, ownership, trade, and protected infrastructure matter.![alt](url)