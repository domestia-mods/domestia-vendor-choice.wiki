# Automatic Restock and Payment Collection

This guide explains how to build an automated Vendor Machine setup using **Vendor Safes** and **Vendor Hoppers**.

The goal is simple:

- keep products available for buyers;
- move payments out of the Vendor Machine;
- preserve ownership and protected access rules.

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

## Vanilla Hoppers

Ordinary vanilla hoppers are not used for private Vendor storage.

They cannot directly access protected Vendor Machine, Vendor Safe, or Vendor Hopper contents.

Use **Vendor Hopper** when you need owner-aware item movement.

Use regular containers only when you intentionally want to connect Vendor logistics to ordinary storage.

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
- move items into regular containers;
- interact with Vendor Machines, Vendor Safes, and other Vendor Hoppers when ownership matches;
- help build more complex restock and payment routing systems.

Vendor Hoppers still respect protected Vendor ownership rules.

## Vendor Hopper With Restock

A Vendor Hopper can help move supply items toward the Vendor Machine or its supply storage.

For example:

    [ Regular storage chest ]
    [ Vendor Hopper        ]
    [ Vendor Safe          ]
    [ Vendor Machine       ]

In this kind of setup, the owner intentionally connects ordinary storage to protected shop infrastructure.

When regular containers are involved, make sure the layout matches your intended access and security model.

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

### Wrong Items Are Not Inserted

This is expected.

Vendor Machine Stock positions are protected from uncontrolled insertion.

Only matching configured products can be restocked.

### Empty Stock Slot Does Not Fill

This is usually expected.

A completely empty Stock slot is not automatically treated as a product listing.

Configure the product manually first.

Recently sold-out positions can be restocked during an active Sales session, but empty positions are forgotten after the session ends.

### Vanilla Hopper Does Nothing

This is expected for protected Vendor storage.

Ordinary vanilla hoppers cannot freely access private Vendor inventories.

Use Vendor Hoppers for owner-aware logistics.

### Items Move Into an Ordinary Container

If a Vendor Hopper is connected to a regular container, normal vanilla container behavior applies.

This is considered an intentional design choice by the owner.

## Best Practices

- Use Vendor Safes for protected supply and payment storage.
- Use Vendor Hoppers when you need flexible logistics.
- Keep public containers separate from private commercial storage unless you intentionally connect them.
- Check ownership when building multi-block shop systems.
- Keep the front of the Vendor Machine accessible to buyers.
- Keep the back of the Vendor Machine accessible to the owner.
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