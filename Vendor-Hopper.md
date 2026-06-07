# Vendor Hopper

The **Vendor Hopper** is an owner-protected logistics block in Domestia Vendor Choice.

It is designed to move items for player trading infrastructure while respecting Vendor ownership rules. It also supports simple built-in filtering through Template and Buffer slots.

## Purpose

Vendor Hoppers are designed for:

- private item logistics;
- automated shop restock;
- protected payment routing;
- item movement between trusted Vendor blocks;
- controlled integration with ordinary vanilla containers;
- filtered item intake;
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

## Storage and Filtering

A Vendor Hopper has two rows of internal slots:

    [ Template ][ Template ][ Template ][ Template ][ Template ]
    [ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ]

The upper row contains **Template** slots.

The lower row contains **Buffer** slots.

### Template Slots

Template slots define optional item filters.

Each Template slot:

- can hold only one item;
- is configured manually by the owner;
- is linked to the Buffer slot directly below it;
- is never used as logistics output;
- is not automatically filled by logistics.

Template items are used as filters, not as items to be moved by the hopper.

### Buffer Slots

Buffer slots are the working inventory of the Vendor Hopper.

Only Buffer slots are used for logistics output.

Items that pass the Vendor Hopper input rules are stored in Buffer slots before being moved onward.

## Input Rules

When an item enters a Vendor Hopper, the hopper checks its Template slots.

If the item matches one or more Template slots:

- the item can be inserted only into the corresponding linked Buffer slots;
- matching Template slots are checked from left to right;
- duplicate Template items are allowed.

If the item does not match any Template slot:

- the item can be inserted only into a Buffer slot whose linked Template slot is empty.

If no matching or allowed Buffer slot has room, the item is not accepted.

## Filtering Examples

### No Templates

    [ Empty ][ Empty ][ Empty ][ Empty ][ Empty ]
    [  Any ][  Any  ][  Any  ][  Any  ][  Any  ]

If all Template slots are empty, the Vendor Hopper behaves like an unfiltered logistics buffer.

It can accept different item types into available Buffer slots.

### Single Template With Open Slots

    [ Emerald ][ Empty ][ Empty ][ Empty ][ Empty ]
    [ Buffer  ][ Buffer][ Buffer][ Buffer][ Buffer]

Emeralds go only into the first Buffer slot.

Other items may still go into Buffer slots linked to empty Template slots.

### Strict Emerald Filter

    [ Emerald ][ Emerald ][ Emerald ][ Emerald ][ Emerald ]
    [ Buffer  ][ Buffer  ][ Buffer  ][ Buffer  ][ Buffer  ]

Only emeralds can pass through this Vendor Hopper.

Other items are rejected because there are no empty Template lanes for unmatched items.

### Mixed Filter

    [ Emerald ][ Diamond ][ Oak Log ][ Empty ][ Empty ]
    [ Buffer  ][ Buffer  ][ Buffer  ][ Buffer][ Buffer]

Emeralds go into the Emerald lane.

Diamonds go into the Diamond lane.

Oak Logs go into the Oak Log lane.

Unmatched items can use only the lanes with empty Templates.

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
- pick up dropped items from the world like a vanilla hopper;
- pull items from a hopper minecart in its pickup area;
- accept input from vanilla hoppers;
- push items into a container in its output direction;
- move items gradually over time;
- work with regular vanilla containers;
- work with trusted Vendor blocks when ownership matches;
- filter input using Template and Buffer slots.

## Dropped Item Pickup

Vendor Hopper can pick up dropped item entities from the world using vanilla-like hopper pickup behavior.

This means:

- items dropped directly into the hopper pickup area can be collected;
- items on a full solid block above the hopper are not collected;
- items must still pass the Template and Buffer rules;
- if no allowed Buffer slot has room, the item remains in the world.

This behavior is useful for farms, manual item drops, and simple collection systems.

## Interaction With Regular Containers

Vendor Hopper can interact with ordinary vanilla containers such as chests and barrels.

This allows players to intentionally connect protected Vendor logistics to regular storage when they want to.

For example:

- a Vendor Hopper can pull items from a regular chest above it;
- a Vendor Hopper can push items into a regular chest or barrel in its output direction.

If the owner routes items into an unprotected container, that is considered an intentional design choice by the owner.

## Interaction With Vanilla Hoppers

Vanilla hoppers can feed items into a Vendor Hopper.

This allows ordinary vanilla automation to send items into owner-protected Vendor logistics.

However:

- vanilla hoppers cannot extract items from a Vendor Hopper;
- Vendor Hopper does not push items into vanilla hoppers;
- items entering from vanilla hoppers must pass the Template and Buffer rules.

This makes vanilla hoppers useful as input feeders without allowing them to drain private Vendor logistics.

For more details, see:

- [[Vanilla Hopper Compatibility]]
- [[Protected Logistics Rules]]

## Interaction With Hopper Minecarts

Vendor Hopper can receive items from hopper minecarts as an input source.

This is useful for farm systems and moving collection setups.

However:

- hopper minecarts cannot extract items from a Vendor Hopper;
- Vendor Hopper does not push items into hopper minecarts;
- items entering from hopper minecarts must pass the Template and Buffer rules.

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

When one Vendor Hopper sends items into another Vendor Hopper, the receiving hopper still applies its Template and Buffer rules.

Vendor Hoppers owned by different players do not interact with each other as trusted Vendor blocks.

## Template Protection

Template slots are not logistics storage.

They are protected from automatic transfer.

This means:

- Template items are not pushed into other containers;
- Template items are not pushed into Vendor Machines;
- Template items are not pushed into Vendor Safes;
- Template items are not pushed into other Vendor Hoppers;
- Template items are not extracted by hopper minecarts or vanilla hoppers.

Only Buffer slots participate in normal logistics output.

## Shift-Click Behavior

Shift-clicking from the player inventory into a Vendor Hopper sends items only into Buffer slots.

This prevents accidental changes to Template slots.

Template slots should be configured manually by the owner.

## Breaking Rules

Vendor Hopper breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Hopper and recover its stored contents.

This includes:

- Buffer slot contents;
- Template slot contents.

### Other Players

Other players cannot break another player’s Vendor Hopper.

### Administrators

Administrators can remove another player’s Vendor Hopper for recovery or moderation.

When an administrator breaks a Vendor Hopper, private contents are not dropped to the administrator.

## Notes

- Vendor Hopper is intended for multiplayer survival trade infrastructure.
- It is not just a decorative version of a vanilla hopper.
- It is the owner-aware logistics component of the mod.
- It can connect protected Vendor systems to ordinary containers when the owner intentionally builds that connection.
- It can collect dropped items like a vanilla hopper.
- It can receive input from vanilla hoppers and hopper minecarts.
- It does not allow vanilla hoppers or hopper minecarts to extract from it.
- Open Vendor Hopper inputs in public areas can still receive unwanted items, just like ordinary exposed hopper inputs.
- Use Template slots to reduce unwanted item intake.
- Cover or protect exposed inputs if you do not want other players to throw items into your logistics system.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Protected Logistics Rules]]
- [[Vanilla Hopper Compatibility]]
- [[Automatic Restock and Payment Collection]]
- [[Ownership and Access Rules]]