# Automatic Restock and Payment Collection

This guide explains how to build an automated Vendor Machine setup using **Vendor Safes** and **Vendor Hoppers**.

The goal is simple:

- keep products available for buyers;
- move payments out of the Vendor Machine;
- preserve ownership and protected access rules;
- use ordinary vanilla automation only where it is safe to do so.

## Basic Concept

A Vendor Machine has two important automated flows:

- **Restock** — moving items into the machine Stock.
- **Payment Collection** — moving received payments out of the machine Vault.

Domestia Vendor Choice handles private shop automation through owner-aware Vendor blocks.

The most basic protected setup is:

    [ Vendor Safe with products ]
    [ Vendor Machine          ]
    [ Vendor Safe for payment ]

The top Vendor Safe supplies products.

The bottom Vendor Safe receives payments.

Ownership must match.

## Important Rule

Protected automation works only between trusted Vendor blocks owned by the same player.

If ownership does not match, the blocks do not participate in protected logistics.

This prevents other players from using their own Vendor blocks to access your shop storage.

## Vanilla Automation

Ordinary vanilla automation is not owner-aware.

Vanilla hoppers and hopper minecarts cannot extract from private Vendor storage.

However, they may be used as input sources for **Vendor Hopper**.

This means:

- vanilla hoppers can feed items into Vendor Hopper;
- hopper minecarts can feed items into Vendor Hopper;
- dropped items can be collected by Vendor Hopper;
- vanilla automation cannot drain Vendor Hopper;
- vanilla automation cannot drain Vendor Machine or Vendor Safe.

Use **Vendor Hopper** as the gateway between ordinary automation and protected Vendor logistics.

## Simple Automatic Restock

To automatically restock a Vendor Machine:

1. Place a Vendor Machine.
2. Configure its Stock and Price slots.
3. Place a Vendor Safe directly above the Vendor Machine.
4. Make sure the Vendor Safe and Vendor Machine have the same owner.
5. Put matching restock items into the upper Vendor Safe.

The Vendor Machine will pull matching items from the upper Vendor Safe into configured Stock positions.

## Restock Rules

Automatic restock does not freely fill any empty Stock slot.

The machine restocks only configured product positions.

A Stock position is considered configured when it already contains a product.

During an active Sales session, recently sold-out positions can also be remembered and restocked.

This prevents random items from being inserted into unrelated empty Stock slots.

## Example: Restocking Oak Logs

Suppose Stock slot 1 contains Oak Logs.

If the upper Vendor Safe contains Oak Logs, the Vendor Machine can restock that Stock position.

If the upper Vendor Safe contains Cobblestone instead, Cobblestone will not be inserted into the Oak Log product position.

If another Stock slot is completely empty and not part of an active sold-out Sales session, the machine will not automatically fill it.

## Sold-Out Restock During Sales

When a buyer purchases the last item from a product slot, the visible Stock slot becomes empty.

During the active Sales session, the Vendor Machine can still remember what product was sold from that position.

This allows protected restock to refill the sold-out product while the buyer is still using the Sales interface.

After the Sales session closes, empty sold-out positions are forgotten.

This keeps automatic restock useful without allowing uncontrolled item insertion.

## Simple Payment Collection

To automatically collect payments:

1. Place a Vendor Machine.
2. Place a Vendor Safe directly below the Vendor Machine.
3. Make sure both blocks have the same owner.
4. Complete sales normally.

Payments received in the Vendor Machine Vault can move into the lower Vendor Safe.

This keeps the machine Vault from filling too quickly and gives the owner a protected payment storage block.

## Payment Collection Rules

Payment collection moves items from the Vendor Machine Vault into a trusted Vendor Safe.

The lower Vendor Safe must have the same owner as the Vendor Machine.

Stock and Price slots are not extracted during payment collection.

Only the Vault is used for payment collection.

## Recommended Basic Automated Setup

A practical automated shop can be built like this:

    [ Product Supply Vendor Safe ]
    [ Vendor Machine             ]
    [ Payment Collection Safe    ]

Use the upper safe for products.

Use the lower safe for payments.

The owner can open both safes directly to add supplies or collect revenue.

## Adding Vendor Hoppers

Vendor Hoppers are useful when the shop layout needs more flexibility than a simple vertical stack.

A Vendor Hopper can:

- move items from regular containers;
- accept input from vanilla hoppers;
- accept input from hopper minecarts;
- collect dropped items like a vanilla hopper;
- filter incoming items through Template and Buffer slots;
- move items into regular containers;
- interact with Vendor Machines, Vendor Safes, and other Vendor Hoppers when ownership matches;
- help build more complex restock and payment routing systems.

Vendor Hoppers still respect protected Vendor ownership rules.

## Vendor Hopper Templates and Buffer

Vendor Hopper has two rows of internal slots:

    [ Template ][ Template ][ Template ][ Template ][ Template ]
    [ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ][ Buffer   ]

The upper row contains **Template** slots.

The lower row contains **Buffer** slots.

Template slots define optional item filters.

Buffer slots are the working logistics inventory.

Only Buffer slots are used for output.

Template slots are not automatically moved into other containers.

## Vendor Hopper Input Filtering

When an item enters a Vendor Hopper, the hopper checks its Template slots.

If the item matches one or more Template slots:

- the item can be inserted only into the corresponding linked Buffer slots;
- matching Template slots are checked from left to right;
- duplicate Template items are allowed.

If the item does not match any Template slot:

- the item can be inserted only into a Buffer slot whose linked Template slot is empty.

If no matching or allowed Buffer slot has room, the item is not accepted.

This allows the owner to reduce unwanted item intake from exposed inputs, farms, vanilla hoppers, hopper minecarts, or dropped item collection.

## Vendor Hopper With Restock

A Vendor Hopper can help move supply items toward the Vendor Machine or its supply storage.

For example:

    [ Regular storage chest ]
    [ Vendor Hopper        ]
    [ Vendor Safe          ]
    [ Vendor Machine       ]

In this kind of setup, the owner intentionally connects ordinary storage to protected shop infrastructure.

Items entering the Vendor Hopper must pass its Template and Buffer rules.

When regular containers are involved, make sure the layout matches your intended access and security model.

## Vendor Hopper With Vanilla Hopper Input

A vanilla hopper can feed items into Vendor Hopper.

For example:

    [ Vanilla Hopper ]
    [ Vendor Hopper  ]
    [ Vendor Safe    ]

The vanilla hopper provides input.

The Vendor Hopper applies Template and Buffer rules.

Allowed items may then move into trusted Vendor storage.

The vanilla hopper cannot extract items from the Vendor Hopper.

## Vendor Hopper With Hopper Minecart Input

A hopper minecart can feed items into Vendor Hopper.

For example:

    [ Hopper Minecart ]
    [ Vendor Hopper   ]
    [ Vendor Safe     ]

This is useful for farm systems and moving collection setups.

The hopper minecart cannot extract items from the Vendor Hopper.

Items entering from the hopper minecart must pass Template and Buffer rules.

## Vendor Hopper With Dropped Item Collection

Vendor Hopper can collect dropped items from the world using vanilla-like hopper pickup behavior.

For example:

    [ Dropped Items ]
    [ Vendor Hopper ]
    [ Vendor Safe   ]

Dropped items must pass Template and Buffer rules.

If no allowed Buffer slot has room, the item remains in the world.

This is useful for simple collection systems, but exposed inputs in public areas may receive unwanted items.

## Vendor Hopper With Payment Collection

A Vendor Hopper can also move collected payments away from trusted Vendor storage.

For example:

    [ Vendor Machine        ]
    [ Payment Vendor Safe   ]
    [ Vendor Hopper         ]
    [ Owner storage system  ]

If the final destination is an ordinary container, that container follows normal vanilla behavior.

Only use ordinary containers when you intentionally want items to leave protected Vendor storage.

## Owner Matching

For Vendor-to-Vendor logistics, owner matching is required.

The following can interact when ownership matches:

- Vendor Machine with Vendor Safe;
- Vendor Machine with Vendor Hopper;
- Vendor Safe with Vendor Hopper;
- Vendor Hopper with Vendor Hopper.

If ownership does not match, the transfer is blocked.

## Common Layouts

### Manual Shop

    [ Vendor Machine ]

The owner manually adds stock and manually collects payments.

This is the simplest setup.

### Protected Restock Only

    [ Supply Vendor Safe ]
    [ Vendor Machine     ]

The upper safe supplies matching products to the Vendor Machine.

The owner still collects payments manually from the machine Vault.

### Protected Payment Collection Only

    [ Vendor Machine      ]
    [ Payment Vendor Safe ]

The lower safe receives payments from the Vendor Machine Vault.

The owner still restocks manually.

### Full Basic Automation

    [ Supply Vendor Safe  ]
    [ Vendor Machine      ]
    [ Payment Vendor Safe ]

The upper safe supplies products.

The lower safe receives payments.

This is the recommended first automated shop setup.

### Vanilla Feeder Into Protected Storage

    [ Vanilla Hopper ]
    [ Vendor Hopper  ]
    [ Vendor Safe    ]

The vanilla hopper feeds items into the Vendor Hopper.

The Vendor Hopper applies Template and Buffer rules before moving accepted items into protected storage.

### Farm Collection With Hopper Minecart

    [ Farm Output / Track ]
    [ Hopper Minecart    ]
    [ Vendor Hopper      ]
    [ Vendor Safe        ]

The hopper minecart feeds items into the Vendor Hopper.

The Vendor Hopper filters and routes accepted items into protected storage.

### Dropped Item Collection

    [ Dropped Items ]
    [ Vendor Hopper ]
    [ Vendor Safe   ]

Vendor Hopper collects dropped items using vanilla-like pickup behavior.

Use Template slots if unwanted items are a concern.

### Extended Logistics

    [ Storage / Supply System ]
    [ Vendor Hoppers          ]
    [ Supply Vendor Safe      ]
    [ Vendor Machine          ]
    [ Payment Vendor Safe     ]
    [ Vendor Hoppers          ]
    [ Storage / Collection    ]

Use this style only when you need a larger shop or market system.

## Troubleshooting

### Items Are Not Restocking

Check the following:

- the upper block is a Vendor Safe or trusted Vendor logistics block;
- ownership matches;
- the Vendor Machine Stock position is configured;
- the restock item matches the configured Stock item;
- the supply storage actually contains the item;
- the relevant chunk is loaded.

### Payments Are Not Moving Out

Check the following:

- the lower block is a Vendor Safe or trusted Vendor logistics block;
- ownership matches;
- the lower storage has free space;
- the Vendor Machine Vault contains payment items;
- the relevant chunk is loaded.

### Wrong Items Are Not Inserted Into Vendor Machine

This is expected.

Vendor Machine Stock positions are protected from uncontrolled insertion.

Only matching configured products can be restocked.

### Empty Stock Slot Does Not Fill

This is usually expected.

A completely empty Stock slot is not automatically treated as a product listing.

Configure the product manually first.

Recently sold-out positions can be restocked during an active Sales session, but empty positions are forgotten after the session ends.

### Vanilla Hopper Does Not Insert Into Vendor Safe

This is expected.

Vendor Safe is protected storage.

Use Vendor Hopper as the input gateway if you need to connect vanilla automation to protected logistics.

### Vanilla Hopper Does Not Insert Into Vendor Machine

This is expected.

Vendor Machine has protected Stock, Price, and Vault rules.

Use Vendor Safe or Vendor Hopper systems for protected restock and payment collection.

### Vanilla Hopper Does Not Drain Vendor Hopper

This is expected.

Vanilla hoppers may feed Vendor Hopper, but they cannot extract from it.

### Hopper Minecart Does Not Drain Vendor Hopper

This is expected.

Hopper minecarts may feed Vendor Hopper, but they cannot extract from it.

### Vendor Hopper Does Not Accept an Item

Check the following:

- Template and Buffer rules;
- whether the item matches a Template slot;
- whether a matching Buffer slot has room;
- whether unmatched items are allowed by empty Template lanes;
- whether all Template lanes are filled with other item types.

### Items Move Into an Ordinary Container

If a Vendor Hopper is connected to a regular container, normal vanilla container behavior applies.

This is considered an intentional design choice by the owner.

## Public Input Warning

Vendor Hopper can accept dropped items and input from vanilla automation.

This is useful, but it also means an exposed Vendor Hopper input can receive unwanted items.

In public areas, players should:

- use Template slots to filter accepted items;
- cover or protect exposed inputs;
- avoid leaving important logistics intake points open to public item drops.

Vendor Hopper protects against unauthorized extraction, but it does not make public item input impossible.

## Best Practices

- Use Vendor Safes for protected supply and payment storage.
- Use Vendor Hoppers when you need flexible logistics.
- Use Template slots to filter unwanted items.
- Keep public containers separate from private commercial storage unless you intentionally connect them.
- Use Vendor Hopper as the gateway between vanilla automation and protected Vendor logistics.
- Check ownership when building multi-block shop systems.
- Keep the front of the Vendor Machine accessible to buyers.
- Keep the back of the Vendor Machine accessible to the owner.
- Cover or protect exposed Vendor Hopper inputs in public areas.
- Leave room around the machine for future redstone or logistics upgrades.

## Related Pages

- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Protected Logistics Rules]]
- [[Vanilla Hopper Compatibility]]
- [[Creating a Basic Shop]]
- [[Redstone Transaction Pulse]]
- [[Ownership and Access Rules]]