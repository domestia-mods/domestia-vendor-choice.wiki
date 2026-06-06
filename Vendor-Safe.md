# Vendor Safe

The **Vendor Safe** is a private owner-protected storage block in Domestia Vendor Choice.

It is designed for secure commercial storage, sales revenue, supply stock, and protected logistics between trusted Vendor blocks.

## Purpose

Vendor Safes are designed for:

- private storage;
- protected sales revenue;
- shop supply storage;
- automated restock systems;
- protected payment collection;
- owner-aware logistics chains.

A Vendor Safe is not a public container. It is a protected storage block that belongs to the player who placed it.

## Crafting Recipe

    [I][I][I]
    [I][L][I]
    [I][I][I]

Where:

- `I` = Iron Ingot
- `L` = Lever

The Vendor Safe is crafted as an iron storage block with a mechanical locking handle. It is the basic protected storage component used by other Vendor blocks.

## Ownership

A Vendor Safe remembers its owner when placed.

In general:

- the owner can open and manage the safe;
- the owner can store and remove items;
- other players cannot access the contents;
- other players cannot break the safe;
- administrators can remove another player’s safe for recovery or moderation, but do not receive its contents;
- the owner can break their own safe and recover stored contents.

## Storage

A Vendor Safe works as a **54-slot storage container**.

It uses a familiar vanilla-style storage interface, similar in scale to a double chest.

Vendor Safes can store:

- sales revenue;
- restock items;
- valuable materials;
- shop supplies;
- logistics buffer items.

## Access Rules

Only the owner can open a Vendor Safe.

Other players cannot view, insert, remove, or manage its contents.

Administrators can remove the block when necessary, but this does not grant access to private stored items.

## Protected Logistics

Vendor Safes can participate in owner-aware protected logistics.

They can interact with:

- Vendor Machines;
- Vendor Hoppers;
- other trusted Vendor infrastructure.

Ownership must match for protected Vendor-to-Vendor interactions.

This allows players to build automated commercial systems while keeping storage and revenue protected.

For detailed logistics behavior, see:

- [[Protected Logistics Rules]]
- [[Vendor Machine]]
- [[Vendor Hopper]]

## Use With Vendor Machine

Vendor Safes are commonly used together with Vendor Machines.

A Vendor Safe can be used as:

- a supply storage block for restocking products;
- a protected payment collection block;
- a buffer between commercial components.

Typical setups may place Vendor Safes near Vendor Machines to support automated restock and payment routing.

## Use With Vendor Hopper

Vendor Hoppers can move items between Vendor Safes and other trusted Vendor blocks when ownership matches.

This allows more flexible shop layouts and private item movement while preserving access control.

Vendor Hoppers can also intentionally connect Vendor logistics to regular containers when the owner chooses to do so.

## Vanilla Hopper Access

Vendor Safes are protected from ordinary vanilla hopper access.

Vanilla hoppers cannot freely insert into or extract from a Vendor Safe.

Protected automation should use owner-aware Vendor blocks instead.

For more details, see:

- [[Vanilla Hopper Compatibility]]
- [[Protected Logistics Rules]]

## Breaking Rules

Vendor Safe breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Safe and recover its stored contents.

### Other Players

Other players cannot break another player’s Vendor Safe.

### Administrators

Administrators can remove another player’s Vendor Safe for recovery or moderation.

When an administrator breaks a Vendor Safe, private contents are not dropped to the administrator.

## Notes

- Vendor Safe is intended for multiplayer survival environments.
- It is useful both as private storage and as part of shop automation.
- It is a required component for crafting Vendor Hopper.
- It is also used in the Vendor Machine crafting recipe.
- For automated trading systems, Vendor Safe is the main protected storage component.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Hopper]]
- [[Protected Logistics Rules]]
- [[Ownership and Access Rules]]
- [[Automatic Restock and Payment Collection]]
- [[Crafting Recipes]]