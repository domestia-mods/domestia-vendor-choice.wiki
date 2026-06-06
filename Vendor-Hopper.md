# Vendor Hopper

The **Vendor Hopper** is an owner-protected logistics block in Domestia Vendor Choice.

It is designed to move items for player trading infrastructure while respecting Vendor ownership rules.

## Purpose

Vendor Hoppers are designed for:

- private item logistics;
- automated shop restock;
- protected payment routing;
- item movement between trusted Vendor blocks;
- controlled integration with ordinary vanilla containers;
- more flexible commercial infrastructure layouts.

A Vendor Hopper is similar in purpose to a vanilla hopper, but it is built for owner-aware trading systems.

## Crafting Recipe

    [I][ ][I]
    [I][S][I]
    [ ][I][ ]

Where:

- `I` = Iron Ingot
- `S` = Vendor Safe

The Vendor Hopper follows the vanilla hopper pattern, but uses a Vendor Safe instead of a regular chest. This makes it a protected logistics block rather than a public vanilla hopper.

## Ownership

A Vendor Hopper remembers its owner when placed.

In general:

- the owner can open and manage the Vendor Hopper;
- the owner can access its contents;
- other players cannot access its contents;
- other players cannot break it;
- administrators can remove another player’s Vendor Hopper for recovery or moderation, but do not receive its contents;
- the owner can break their own Vendor Hopper and recover stored contents.

## Storage

A Vendor Hopper works as a private **5-slot logistics container**.

It can temporarily hold items while moving them between connected inventories.

## Direction

Vendor Hopper has an output direction, similar to a vanilla hopper.

It can face:

- down;
- north;
- south;
- east;
- west.

It does not output upward.

Items are pushed in the direction the Vendor Hopper is facing.

## Basic Behavior

Vendor Hopper can:

- pull items from a container above it;
- push items into a container in its output direction;
- move items gradually over time;
- work with regular vanilla containers;
- work with trusted Vendor blocks when ownership matches.

## Interaction With Regular Containers

Vendor Hopper can interact with ordinary vanilla containers such as chests and barrels.

This allows players to intentionally connect protected Vendor logistics to regular storage when they want to.

For example:

- a Vendor Hopper can pull items from a regular chest above it;
- a Vendor Hopper can push items into a regular chest or barrel in its output direction.

If the owner routes items into an unprotected container, that is considered an intentional design choice by the owner.

## Interaction With Vendor Blocks

Vendor Hopper can interact with Vendor blocks only when ownership matches.

Trusted Vendor blocks include:

- Vendor Machine;
- Vendor Safe;
- Vendor Hopper.

If ownership does not match, the Vendor Hopper does not pull from or push into that Vendor block.

This prevents other players from using their own Vendor Hopper to access another player’s Vendor infrastructure.

## Interaction With Vendor Machine

Vendor Hopper uses special protected rules when interacting with Vendor Machines.

When pushing into a Vendor Machine:

- items can go only into Stock;
- Price slots are protected;
- Vault slots are protected;
- unrelated empty Stock positions are not freely filled.

When pulling from a Vendor Machine:

- items can be pulled only from the Vault;
- Stock is protected from extraction;
- Price slots are protected from extraction.

This keeps the Vendor Machine’s trading logic intact.

## Interaction With Vendor Safe

Vendor Hopper can move items into or out of a Vendor Safe when both blocks have the same owner.

This makes Vendor Safe useful as:

- protected supply storage;
- protected payment storage;
- logistics buffer storage;
- shop infrastructure storage.

## Interaction With Other Vendor Hoppers

Vendor Hoppers can interact with other Vendor Hoppers when ownership matches.

This allows private logistics chains to be built from multiple Vendor Hoppers.

Vendor Hoppers owned by different players do not interact with each other as trusted Vendor blocks.

## Vanilla Hopper Access

Vanilla hoppers cannot access the contents of a Vendor Hopper.

This is intentional.

A vanilla hopper does not know who placed it, so it cannot safely participate in private owner-protected logistics.

Vendor Hopper may interact with regular containers, but ordinary vanilla hoppers are not allowed to freely insert into or extract from Vendor Hopper storage.

For more details, see:

- [[Vanilla Hopper Compatibility]]
- [[Protected Logistics Rules]]

## Breaking Rules

Vendor Hopper breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Hopper and recover its stored contents.

### Other Players

Other players cannot break another player’s Vendor Hopper.

### Administrators

Administrators can remove another player’s Vendor Hopper for recovery or moderation.

When an administrator breaks a Vendor Hopper, private contents are not dropped to the administrator.

## Crafting

Vendor Hopper uses a recipe based on the vanilla hopper pattern, but with a Vendor Safe as its protected storage component.

For the exact recipe, see:

- [[Crafting Recipes]]

## Notes

- Vendor Hopper is intended for multiplayer survival trade infrastructure.
- It is not just a decorative version of a vanilla hopper.
- It is the owner-aware logistics component of the mod.
- It can connect protected Vendor systems to ordinary containers when the owner intentionally builds that connection.
- It should be used when ordinary vanilla hopper behavior would be unsafe for private commercial storage.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Protected Logistics Rules]]
- [[Vanilla Hopper Compatibility]]
- [[Automatic Restock and Payment Collection]]
- [[Ownership and Access Rules]]
- [[Crafting Recipes]]