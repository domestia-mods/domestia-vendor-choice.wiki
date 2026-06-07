# Ownership and Access Rules

This page describes the general ownership and access rules used by Domestia Vendor Choice.

These rules apply to protected Vendor blocks such as:

- Vendor Machine
- Vendor Safe
- Vendor Hopper

Future protected Vendor blocks should follow the same general ownership model unless documented otherwise.

## Main Principle

Domestia Vendor Choice is built around owner-aware trading infrastructure.

The basic rule is:

> The player who places a Vendor block becomes its owner.

Ownership controls who can access, manage, break, and use protected Vendor blocks as trusted parts of a logistics system.

## Owner Assignment

A Vendor block remembers its owner when placed in the world.

The owner is stored internally using the player's identity, not just the displayed player name.

This means the block remains protected even if the player display name changes.

## Owner Permissions

The owner can generally:

- open private interfaces;
- manage block settings;
- access protected contents;
- add or remove stored items;
- break their own Vendor blocks;
- recover stored contents when breaking their own blocks;
- use the block as part of owner-matched protected logistics.

Specific behavior depends on the block.

## Other Player Permissions

Other players generally cannot:

- open private interfaces;
- access protected contents;
- change settings;
- break protected Vendor blocks;
- use their own Vendor blocks to access another player's Vendor infrastructure.

Other players may still use public interfaces where intended.

For example, other players can use the public Sales interface of a Vendor Machine to buy listed products.

## Administrator Permissions

Administrators can remove protected Vendor blocks for moderation, recovery, cleanup, or server maintenance.

However:

- administrators do not receive private contents from another player's protected block;
- administrator removal is not the same as owner recovery;
- private storage is not exposed as loot when an administrator removes another player's block.

For details, see:

- [[Administrator Recovery Rules]]

## Vendor Machine Access

### Owner

The owner can:

- open the Control interface from the back side;
- configure Stock and Price slots;
- access the Vault;
- break the machine and recover stored contents;
- use the machine in protected logistics with trusted Vendor blocks.

### Other Players

Other players can:

- open the public Sales interface from the front side;
- buy listed products when payment is valid.

Other players cannot:

- open the Control interface;
- access the Vault;
- change Stock or Price settings;
- break the machine;
- use their own Vendor logistics blocks to access protected machine contents.

### Administrators

Administrators can remove another player's Vendor Machine for recovery or moderation, but private contents are not dropped to them.

## Vendor Safe Access

### Owner

The owner can:

- open the Vendor Safe;
- add or remove items;
- use it as protected storage;
- use it in protected logistics with trusted Vendor blocks;
- break it and recover stored contents.

### Other Players

Other players cannot:

- open the safe;
- view contents;
- insert or remove items;
- break the safe;
- use their own Vendor logistics blocks to access it.

### Administrators

Administrators can remove another player's Vendor Safe for recovery or moderation, but private contents are not dropped to them.

## Vendor Hopper Access

### Owner

The owner can:

- open the Vendor Hopper;
- access its Template and Buffer slots;
- configure Template slots manually;
- use Buffer slots as the working logistics inventory;
- use it for owner-aware item movement;
- connect it to trusted Vendor blocks with matching ownership;
- connect it to ordinary containers when intentionally desired;
- use it as an input gateway for vanilla automation;
- break it and recover stored contents.

### Other Players

Other players cannot:

- open the Vendor Hopper;
- access its contents;
- change Template slots;
- break the Vendor Hopper;
- use their own Vendor Hopper to access another player's Vendor blocks.

Other players may still drop items into an exposed Vendor Hopper input area, or feed it through ordinary vanilla automation, if the owner has built the layout in a way that allows public input.

That is treated as input into the owner's logistics system, not as access to the Vendor Hopper contents.

### Administrators

Administrators can remove another player's Vendor Hopper for recovery or moderation, but private contents are not dropped to them.

## Vendor Hopper Template and Buffer Slots

Vendor Hopper has two types of internal slots:

- Template slots;
- Buffer slots.

Template slots are owner-managed filter slots.

Buffer slots are the working logistics inventory.

Only Buffer slots participate in logistics output.

Template slots are not automatically moved into other containers.

When the owner breaks their own Vendor Hopper, both Template and Buffer contents are recovered.

## Public vs. Private Interfaces

Some Vendor blocks may have both public and private behavior.

The most important example is Vendor Machine:

- the Sales interface is public;
- the Control interface is private and owner-only.

Public access does not mean full access.

A buyer may be allowed to purchase products without being allowed to configure the machine or access its Vault.

## Protected Contents

Protected contents include items stored inside private Vendor inventories.

Examples:

- Vendor Machine Stock
- Vendor Machine Price slots
- Vendor Machine Vault
- Vendor Safe contents
- Vendor Hopper Template slots
- Vendor Hopper Buffer slots

Access to protected contents is controlled by ownership rules.

## Breaking Rules

Breaking rules are consistent across protected Vendor blocks.

### Owner Break

When the owner breaks their own protected Vendor block, recoverable contents are dropped normally.

### Other Player Break

Other players cannot break protected Vendor blocks they do not own.

### Administrator Break

Administrators can remove protected Vendor blocks for moderation or recovery, but private contents are not dropped to them.

## Logistics Access

Protected logistics also uses ownership rules.

Vendor blocks can interact with other Vendor blocks only when ownership matches.

This prevents another player from using their own logistics blocks to access your shop infrastructure.

For detailed logistics behavior, see:

- [[Protected Logistics Rules]]

## Ordinary Containers

Ordinary vanilla containers do not have Vendor ownership rules.

Examples include:

- chests
- barrels
- furnaces
- ordinary hoppers
- hopper minecarts
- other vanilla containers

When a player intentionally connects Vendor logistics to ordinary containers, those containers behave according to normal Minecraft rules.

This is considered a player design choice.

Use ordinary containers carefully in public or shared areas.

## Vanilla Hoppers

Vanilla hoppers are not owner-aware.

Because of that, they are not trusted for extracting from private Vendor storage.

Vanilla hoppers cannot drain protected Vendor Machine, Vendor Safe, or Vendor Hopper contents.

However, vanilla hoppers may feed items into a Vendor Hopper as an input gateway.

Items entering a Vendor Hopper from vanilla automation must still pass the Vendor Hopper Template and Buffer rules.

For details, see:

- [[Vanilla Hopper Compatibility]]

## Hopper Minecarts

Hopper minecarts are also not owner-aware.

They cannot extract items from protected Vendor storage.

Vendor Hopper can receive items from hopper minecarts as an input source, but hopper minecarts cannot drain Vendor Hopper contents.

Items entering a Vendor Hopper from hopper minecarts must still pass the Vendor Hopper Template and Buffer rules.

## Dropped Items

Vendor Hopper can collect dropped item entities from the world using vanilla-like hopper pickup behavior.

Dropped items are treated as input into the Vendor Hopper.

They must pass Template and Buffer rules.

If an exposed Vendor Hopper is placed in a public area, other players may be able to throw unwanted items into it.

Use Template slots, covers, protected layouts, or controlled input paths to reduce unwanted item intake.

## Ownership and Item Transfer

Ownership protects Vendor-to-Vendor interaction.

For example:

- a Vendor Hopper owned by Alice can interact with Alice's Vendor Safe;
- a Vendor Hopper owned by Bob cannot access Alice's Vendor Safe;
- Alice's Vendor Machine can use Alice's trusted Vendor infrastructure;
- Bob's Vendor blocks are not trusted by Alice's Vendor blocks.

Ordinary vanilla automation may feed items into Vendor Hopper, but it must not extract from private Vendor infrastructure.

## Common Examples

### Public Shop, Private Vault

A player places a Vendor Machine.

Other players can buy products from the front side.

Only the owner can open the back-side Control interface and access the Vault.

### Protected Supply Storage

A player places a Vendor Safe as shop supply storage.

Only the owner can open it.

Owner-matched Vendor logistics can use it as part of the shop system.

### Unauthorized Logistics Attempt

Another player places their own Vendor Hopper next to your Vendor Safe.

The ownership does not match.

The Vendor Hopper cannot access the Vendor Safe as a trusted Vendor block.

### Public Input Into Vendor Hopper

A player leaves a Vendor Hopper exposed in a public area.

Other players may be able to throw items into it.

This does not give them access to the Vendor Hopper contents, but it can add unwanted items to the owner's logistics system.

Use Template slots or protected layouts if this matters.

## Best Practices

- Place Vendor blocks only where you want to build protected infrastructure.
- Keep private Vendor storage separate from public vanilla containers unless you intentionally connect them.
- Use Vendor Hoppers for owner-aware logistics.
- Use Vendor Safes for protected storage and commercial buffers.
- Use Template slots to filter Vendor Hopper input.
- Cover or protect exposed Vendor Hopper inputs in public areas.
- Do not rely on ordinary vanilla hoppers for extracting from private Vendor storage.
- Make sure all Vendor blocks in an automated system belong to the same owner.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Protected Logistics Rules]]
- [[Vanilla Hopper Compatibility]]
- [[Administrator Recovery Rules]]