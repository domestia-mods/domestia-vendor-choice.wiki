# Vendor Machine

The **Vendor Machine** is the central trading block in Domestia Vendor Choice.

It allows a player to create a protected vending machine for direct item exchange. The owner configures products and prices, while other players use the public sales interface to buy items.

## Purpose

Vendor Machines are designed for:

- player shops;
- vending systems;
- server economy setups;
- automated commercial infrastructure;
- protected payment collection;
- purchase-triggered redstone automation.

A Vendor Machine is not a generic container. It is a controlled trading block with separate stock, price, payment, and vault logic.

## Crafting Recipe

    [I][H][I]
    [I][L][I]
    [S][R][S]

Where:

- `I` = Iron Ingot
- `H` = Vendor Hopper
- `L` = Lever
- `S` = Vendor Safe
- `R` = Redstone Block

The Vendor Machine recipe is intentionally expensive. It represents a complete private trading device built from protected storage, protected logistics, redstone control, and metal casing.

## Ownership

A Vendor Machine remembers its owner when placed.

In general:

- the owner can configure the machine;
- the owner can access the protected vault;
- other players can buy from the public sales interface;
- other players cannot access the control interface;
- other players cannot break the machine;
- administrators can remove another player’s machine for recovery or moderation, but do not receive its contents;
- the owner can break their own machine and recover stored contents.

## Interfaces

The Vendor Machine has two main interaction sides.

### Front Side

The front side opens the **Sales** interface.

This is the public interface used by buyers.

Players can:

- view listed products;
- see prices;
- place payment into the payment slot;
- complete a purchase.

### Back Side

The back side opens the **Control** interface.

This interface is owner-only.

The owner can:

- configure stock;
- configure prices;
- view and access the vault;
- manage the machine contents.

## Stock and Prices

A Vendor Machine can list up to **5 different products**.

Each product position has:

- a stock slot;
- a corresponding price slot.

The stock slot defines what is being sold.

The price slot defines what item is accepted as payment and how many items are required per purchase.

Example:

- Stock: `Oak Log`
- Price: `Emerald x3`

This means one listed purchase requires 3 emeralds.

## Vault

Payments from successful purchases are stored in the machine’s protected **Vault**.

The vault is private and can only be accessed by the owner through the Control interface.

The vault is also used by protected logistics systems when ownership rules allow it.

## Buying Items

To buy from a Vendor Machine:

1. Open the Sales interface from the front side.
2. Select the product.
3. Place the required payment item into the payment slot.
4. Press the checkout button.
5. The purchased item is delivered to the buyer.
6. Payment is deposited into the machine vault.

If the payment is wrong, insufficient, or the vault cannot accept the payment, the purchase fails.

## Sold-Out Behavior

If a product is sold out, its stock position becomes empty.

During an active Sales session, the machine can remember recently sold-out product positions so protected logistics can restock them correctly.

After the Sales session ends, empty sold-out positions are forgotten.

This prevents unrelated items from being inserted into empty product positions automatically.

## Protected Logistics

Vendor Machines support protected owner-aware logistics with Vendor Safes and Vendor Hoppers.

The machine does not expose its private storage to ordinary public automation.

Protected logistics follows ownership rules:

- trusted Vendor blocks must have the same owner;
- stock can be restocked only through allowed protected logistics paths;
- payments can be collected only through allowed protected logistics paths;
- stock, price, and vault boundaries are respected.

For detailed logistics behavior, see:

- [[Protected Logistics Rules]]
- [[Vendor Safe]]
- [[Vendor Hopper]]

## Redstone Transaction Pulse

After a successful purchase, the Vendor Machine emits a short redstone transaction pulse.

The pulse is emitted from the utility faces of the block:

- top;
- bottom;
- left side;
- right side.

The front and back faces are reserved for the Sales and Control interfaces and do not emit transaction pulse signals.

The transaction pulse can be used to activate:

- lamps;
- redstone components;
- command blocks;
- doors;
- indicators;
- custom shop automation.

A command block placed directly under the Vendor Machine can be triggered by a successful purchase.

## Breaking Rules

Vendor Machine breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Machine and recover its stored contents.

### Other Players

Other players cannot break another player’s Vendor Machine.

### Administrators

Administrators can remove another player’s Vendor Machine for recovery or moderation.

When an administrator breaks a Vendor Machine, private contents are not dropped to the administrator.

## Notes

- A Vendor Machine is intended for multiplayer survival trade.
- It is designed around controlled access, ownership, and protected commercial storage.
- For simple manual shops, a Vendor Machine alone is enough.
- For automated shops, combine it with Vendor Safes, Vendor Hoppers, and optional redstone systems.

## Related Pages

- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Creating a Basic Shop]]
- [[Automatic Restock and Payment Collection]]
- [[Redstone Transaction Pulse]]
- [[Ownership and Access Rules]]
- [[Protected Logistics Rules]]
- [[Crafting Recipes]]