# Protected Logistics Rules

This page describes how protected logistics work in Domestia Vendor Choice.

Protected logistics are item-transfer rules used by Vendor blocks to move items while preserving ownership, access control, and private commercial storage.

## Main Principle

Domestia Vendor Choice uses owner-aware logistics.

The basic rule is:

> Vendor blocks can interact with protected Vendor storage only when ownership matches.

This prevents one player from using logistics blocks to access another player's shop, safe, machine, or private item flow.

## Blocks Covered

Protected logistics currently applies to:

- Vendor Machine
- Vendor Safe
- Vendor Hopper

Future Vendor logistics blocks should follow the same general ownership model unless documented otherwise.

## Why Protected Logistics Exists

Ordinary Minecraft item automation is not owner-aware.

Vanilla hoppers, hopper minecarts, and regular containers do not know who placed them, who owns them, or whether they should be trusted by a private shop system.

Domestia Vendor Choice uses protected logistics so players can build automated commercial infrastructure without exposing private stock, payments, or storage to uncontrolled extraction.

## Ownership Matching

Vendor-to-Vendor logistics requires matching ownership.

A transfer is allowed only when the participating Vendor blocks belong to the same owner.

Examples:

- Alice's Vendor Hopper can interact with Alice's Vendor Safe.
- Alice's Vendor Hopper can interact with Alice's Vendor Machine.
- Alice's Vendor Hopper cannot interact with Bob's Vendor Safe.
- Bob's Vendor Hopper cannot access Alice's Vendor Machine.
- Alice's Vendor Machine can use Alice's trusted Vendor storage.
- Alice's Vendor Machine cannot use Bob's Vendor storage.

## Vendor Machine Logistics

Vendor Machine has special logistics rules because it is not a generic container.

It has separate areas for:

- Stock
- Price
- Vault

These areas are protected differently.

## Vendor Machine Stock Input

Stock is the product area of the Vendor Machine.

Protected logistics may restock Vendor Machine Stock only through allowed paths.

General rules:

- items may be inserted only into Stock;
- Price slots are protected from logistics insertion;
- Vault slots are protected from logistics insertion;
- unrelated empty Stock positions are not freely filled;
- configured product positions can be restocked with matching items.

This prevents logistics from corrupting product listings or inserting random items into the machine.

## Configured Stock Positions

A Stock position is configured when it already contains a product item.

For example:

- Stock slot contains Oak Logs.
- A trusted logistics block provides Oak Logs.
- The machine may restock that position.

If the logistics block provides a different item, the machine will not insert it into that product position.

## Sold-Out Stock Positions

During an active Sales session, the Vendor Machine can remember recently sold-out product positions.

This allows a product that was just bought out to be restocked correctly while the buyer is still using the Sales interface.

After the Sales session ends, empty sold-out positions are forgotten.

This protects empty Stock slots from uncontrolled automatic insertion.

## Vendor Machine Price Slots

Price slots define accepted payment items.

They are configuration slots, not logistics storage.

Protected logistics must not insert into or extract from Price slots.

Only the owner should configure price slots through the Control interface.

## Vendor Machine Vault Output

The Vault stores payments received from successful purchases.

Protected logistics may collect items from the Vault through allowed trusted paths.

General rules:

- logistics may extract from the Vault;
- logistics must not extract from Stock;
- logistics must not extract from Price slots;
- ownership must match when interacting with Vendor blocks.

This keeps product listings and price configuration safe while allowing protected payment collection.

## Vendor Safe Logistics

Vendor Safe is protected storage.

It can participate in owner-aware logistics when ownership matches.

A Vendor Safe can be used as:

- product supply storage;
- payment collection storage;
- logistics buffer storage;
- private commercial storage.

Vendor Safes do not allow uncontrolled public logistics access to private contents.

## Vendor Safe With Vendor Machine

A simple protected setup is:

    [ Supply Vendor Safe ]
    [ Vendor Machine     ]
    [ Payment Vendor Safe ]

The upper Vendor Safe can supply products to the Vendor Machine.

The lower Vendor Safe can receive payments from the Vendor Machine Vault.

Ownership must match.

## Vendor Safe With Vendor Hopper

Vendor Hoppers can move items into or out of Vendor Safes when ownership matches.

This allows more flexible shop layouts than a simple vertical stack.

Examples:

    [ Vendor Safe   ]
    [ Vendor Hopper ]
    [ Storage Path  ]

or:

    [ Supply Storage ]
    [ Vendor Hopper  ]
    [ Vendor Safe    ]

If ordinary containers are involved, normal Minecraft container behavior applies to those ordinary containers.

## Vendor Hopper Logistics

Vendor Hopper is the owner-aware logistics block of the mod.

It can:

- pull items from a container above it;
- pick up dropped items from the world using vanilla-like hopper pickup behavior;
- receive items from vanilla hoppers;
- receive items from hopper minecarts;
- push items into a container in its output direction;
- interact with regular vanilla containers;
- interact with Vendor blocks when ownership matches;
- filter input using Template and Buffer slots.

Vendor Hopper has an internal inventory and moves items gradually, similar in purpose to a vanilla hopper.

## Vendor Hopper Template and Buffer Slots

Vendor Hopper has two rows of internal slots:

    [ Template ][ Template ][ Template ][ Template ][ Template ]
    [ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ]

The upper row contains Template slots.

The lower row contains Buffer slots.

Template slots define optional item filters.

Buffer slots are the working inventory used by logistics.

Only Buffer slots are used for output.

Template slots are not used as logistics output and are not automatically moved into other containers.

## Vendor Hopper Input Rules

When an item enters a Vendor Hopper, the hopper checks its Template slots.

If the item matches one or more Template slots:

- the item can be inserted only into the corresponding linked Buffer slots;
- matching Template slots are checked from left to right;
- duplicate Template items are allowed.

If the item does not match any Template slot:

- the item can be inserted only into a Buffer slot whose linked Template slot is empty.

If no matching or allowed Buffer slot has room, the item is not accepted.

## Vendor Hopper With Regular Containers

Vendor Hopper can interact with ordinary containers such as chests and barrels.

This is allowed so players can intentionally connect Vendor logistics to normal storage systems.

Examples:

- Vendor Hopper pulls from a regular chest above it.
- Vendor Hopper pushes into a regular barrel in its output direction.

If the owner routes items into an ordinary unprotected container, that is considered an intentional layout choice.

## Vendor Hopper With Dropped Items

Vendor Hopper can collect dropped item entities from the world like a vanilla hopper.

Dropped items must still pass Template and Buffer rules.

If no allowed Buffer slot has room, the item remains in the world.

This behavior is useful for farms, manual item drops, and simple collection systems.

## Vendor Hopper With Vanilla Hoppers

Vanilla hoppers can feed items into a Vendor Hopper.

This allows ordinary vanilla automation to send items into owner-protected Vendor logistics.

However:

- vanilla hoppers cannot extract items from a Vendor Hopper;
- Vendor Hopper does not push items into vanilla hoppers;
- items entering from vanilla hoppers must pass Template and Buffer rules.

This makes vanilla hoppers useful as input feeders without allowing them to drain private Vendor logistics.

## Vendor Hopper With Hopper Minecarts

Vendor Hopper can receive items from hopper minecarts as an input source.

This is useful for farm systems and moving collection setups.

However:

- hopper minecarts cannot extract items from a Vendor Hopper;
- Vendor Hopper does not push items into hopper minecarts;
- items entering from hopper minecarts must pass Template and Buffer rules.

## Vendor Hopper With Vendor Blocks

When Vendor Hopper interacts with Vendor blocks, ownership matters.

Allowed when ownership matches:

- Vendor Hopper with Vendor Safe
- Vendor Hopper with Vendor Machine
- Vendor Hopper with Vendor Hopper

Blocked when ownership does not match:

- Vendor Hopper with another player's Vendor Safe
- Vendor Hopper with another player's Vendor Machine
- Vendor Hopper with another player's Vendor Hopper

## Vendor Hopper With Vendor Machine

Vendor Hopper uses special rules when interacting with Vendor Machine.

When pushing into a Vendor Machine:

- items can go only into Stock;
- Price slots are protected;
- Vault slots are protected;
- Stock rules still apply.

When pulling from a Vendor Machine:

- items can come only from the Vault;
- Stock is protected from extraction;
- Price slots are protected from extraction.

This prevents Vendor Hopper from breaking the machine's trading configuration.

## Vendor Hopper With Vendor Safe

Vendor Hopper can move items into or out of a Vendor Safe when ownership matches.

This makes it useful for:

- supplying shops;
- collecting revenue;
- connecting larger storage systems;
- building private logistics chains.

## Vendor Hopper With Vendor Hopper

Vendor Hoppers can interact with each other when ownership matches.

This allows private logistics chains.

Example:

    [ Supply Container ]
    [ Vendor Hopper   ]
    [ Vendor Hopper   ]
    [ Vendor Safe     ]

If two Vendor Hoppers have different owners, they do not interact as trusted Vendor logistics blocks.

When one Vendor Hopper sends items into another Vendor Hopper, the receiving hopper still applies its Template and Buffer rules.

## Vanilla Hopper Compatibility

Vanilla hoppers are not trusted for extracting from private Vendor storage.

They cannot freely drain protected Vendor Machine, Vendor Safe, or Vendor Hopper contents.

They may feed items into Vendor Hopper as an input gateway.

This is intentional.

Use Vendor Hopper when owner-aware logistics are required.

For more details, see:

- [[Vanilla Hopper Compatibility]]

## Regular Containers

Regular containers do not have Vendor ownership rules.

Examples:

- chests
- barrels
- furnaces
- ordinary hoppers
- hopper minecarts
- other vanilla containers

Vendor Hoppers may interact with regular containers.

However, once items enter ordinary storage, those items follow ordinary Minecraft access and automation behavior.

Use ordinary containers carefully in shared or public areas.

## Common Protected Layouts

### Basic Manual Shop

    [ Vendor Machine ]

The owner manually adds stock and manually collects payments.

### Protected Restock

    [ Supply Vendor Safe ]
    [ Vendor Machine     ]

The upper safe supplies matching products to the machine.

### Protected Payment Collection

    [ Vendor Machine      ]
    [ Payment Vendor Safe ]

The lower safe receives payments from the machine Vault.

### Full Basic Automation

    [ Supply Vendor Safe  ]
    [ Vendor Machine      ]
    [ Payment Vendor Safe ]

The upper safe supplies products.

The lower safe receives payments.

### Vanilla Feeder Into Vendor Hopper

    [ Vanilla Hopper ]
    [ Vendor Hopper  ]
    [ Vendor Safe    ]

The vanilla hopper feeds items into Vendor Hopper.

The Vendor Hopper applies Template and Buffer rules.

The Vendor Hopper may then pass allowed items into trusted Vendor storage.

### Dropped Item Collection

    [ Dropped Items  ]
    [ Vendor Hopper  ]
    [ Vendor Safe    ]

Vendor Hopper collects dropped items using vanilla-like pickup behavior.

Collected items must pass Template and Buffer rules.

### Extended Owner-Aware Logistics

    [ Supply Storage      ]
    [ Vendor Hopper       ]
    [ Supply Vendor Safe  ]
    [ Vendor Machine      ]
    [ Payment Vendor Safe ]
    [ Vendor Hopper       ]
    [ Storage System      ]

Use extended layouts when a shop needs more flexible item routing.

## What Protected Logistics Does Not Do

Protected logistics does not replace all server protection systems.

It does not:

- protect ordinary chests;
- protect ordinary barrels;
- protect ordinary vanilla hoppers;
- protect hopper minecarts;
- manage land claims;
- prevent all possible server rule violations;
- restore items after administrator recovery;
- make public containers private.

It protects Vendor infrastructure according to Vendor ownership rules.

## Public Input Warning

Vendor Hopper can accept dropped items and input from vanilla automation.

This is useful, but it also means an exposed Vendor Hopper input can receive unwanted items.

In public areas, players should:

- use Template slots to filter accepted items;
- cover or protect exposed inputs;
- avoid leaving important logistics intake points open to public item drops.

Vendor Hopper protects against unauthorized extraction, but it does not make public item input impossible.

## Troubleshooting

### My Vendor Blocks Are Not Transferring Items

Check:

- both Vendor blocks have the same owner;
- the source contains items;
- the target has space;
- the layout supports the intended transfer;
- the relevant chunk is loaded;
- the item matches the configured product position, if restocking a Vendor Machine.

### My Vendor Machine Is Not Restocking

Check:

- the Stock position is configured;
- the supply item matches the Stock item;
- the supply block is trusted and owner-matched;
- the supply block contains the correct item;
- the Sales session behavior is understood for sold-out positions.

### My Vendor Machine Is Not Collecting Payments

Check:

- the Vault contains items;
- the target storage is trusted and owner-matched;
- the target storage has free space;
- the output path follows protected logistics rules.

### My Vendor Hopper Does Not Accept an Item

Check:

- Template and Buffer rules;
- whether a matching Buffer slot has room;
- whether unmatched items are allowed by empty Template lanes;
- whether all Template lanes are filled with other item types.

### My Vendor Hopper Does Not Access Another Vendor Block

Check ownership.

Vendor Hopper cannot access Vendor blocks owned by another player.

This is expected.

### My Vanilla Hopper Does Not Drain Vendor Hopper

This is expected.

Vanilla hoppers can feed Vendor Hopper, but they cannot extract from it.

### My Hopper Minecart Does Not Drain Vendor Hopper

This is expected.

Hopper minecarts can feed Vendor Hopper, but they cannot extract from it.

### Items Entered an Ordinary Container

If a Vendor Hopper pushes items into a regular container, those items are now in ordinary Minecraft storage.

This is considered an intentional connection by the owner.

## Best Practices

- Use Vendor Safe for protected storage.
- Use Vendor Hopper for flexible owner-aware logistics.
- Use Template slots to filter unwanted items.
- Keep private Vendor infrastructure separate from public containers unless intentionally connected.
- Make sure all Vendor blocks in one protected logistics system have the same owner.
- Configure Vendor Machine Stock positions before relying on automatic restock.
- Use the lower Vendor Safe pattern for protected payment collection.
- Cover or protect exposed Vendor Hopper inputs in public areas.
- Test complex logistics layouts before opening a shop to buyers.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Automatic Restock and Payment Collection]]
- [[Ownership and Access Rules]]
- [[Vanilla Hopper Compatibility]]
- [[Creating a Basic Shop]]