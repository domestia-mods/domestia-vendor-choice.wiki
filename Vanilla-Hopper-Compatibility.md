# Vanilla Hopper Compatibility

This page explains how ordinary vanilla hoppers interact with Domestia Vendor Choice blocks.

The short version:

> Vanilla hoppers are not trusted for private Vendor storage. Use Vendor Hopper for owner-aware logistics.

## Main Principle

Vanilla hoppers are not owner-aware.

A vanilla hopper does not know:

- who placed it;
- who owns it;
- whether it should be trusted;
- whether the nearby storage belongs to another player;
- whether it is part of a protected shop system.

Because of that, ordinary vanilla hoppers are not allowed to freely access protected Vendor inventories.

## Why This Matters

Domestia Vendor Choice is built around protected player-to-player trade.

Vendor blocks may contain:

- shop stock;
- payment items;
- private storage;
- logistics buffers;
- commercial supplies;
- sales revenue.

If vanilla hoppers could freely insert into or extract from protected Vendor blocks, any player could potentially bypass private access rules by placing a hopper nearby.

That would break the ownership model of the mod.

## Protected Vendor Blocks

Vanilla hopper restrictions apply to protected Vendor blocks such as:

- Vendor Machine;
- Vendor Safe;
- Vendor Hopper.

Future protected Vendor blocks should follow the same principle unless documented otherwise.

## Vendor Machine and Vanilla Hoppers

Vanilla hoppers cannot freely access Vendor Machine storage.

This includes:

- Stock;
- Price slots;
- Vault.

Vendor Machine uses special trading logic, so it is not treated like a normal container.

## Vendor Machine Stock

Stock is protected from uncontrolled vanilla hopper insertion and extraction.

This prevents ordinary hoppers from:

- inserting random items into product listings;
- filling unrelated empty Stock slots;
- extracting products from the machine;
- disrupting configured shop listings.

Use protected Vendor logistics instead.

## Vendor Machine Price Slots

Price slots are configuration slots.

They define what payment item is required for each product.

Vanilla hoppers cannot access Price slots.

Only the owner should configure prices through the Control interface.

## Vendor Machine Vault

The Vault stores payments received from successful purchases.

Vanilla hoppers cannot freely drain the Vault.

This is intentional, because the Vault is private sales revenue storage.

Use Vendor Safe or Vendor Hopper systems for protected payment collection.

## Vendor Safe and Vanilla Hoppers

Vendor Safe is private protected storage.

Vanilla hoppers cannot freely insert into or extract from Vendor Safe contents.

This prevents ordinary hoppers from bypassing the owner-only access rule.

Use Vendor Hopper or owner-matched Vendor logistics when automatic item movement is needed.

## Vendor Hopper and Vanilla Hoppers

Vendor Hopper is itself a protected private logistics block.

Vanilla hoppers cannot freely access Vendor Hopper contents.

This prevents ordinary hoppers from siphoning items out of a private logistics chain.

## Vendor Hopper Pulling From Vanilla Containers

A Vendor Hopper can pull items from regular vanilla containers when the layout allows it.

For example:

    [ Regular Chest ]
    [ Vendor Hopper ]

In this case, the Vendor Hopper is actively pulling from the regular container above it.

This is allowed because the owner intentionally placed the Vendor Hopper in that layout.

## Vendor Hopper Pushing Into Vanilla Containers

A Vendor Hopper can push items into a regular vanilla container in its output direction.

For example:

    [ Vendor Hopper ] -> [ Regular Chest ]

This is also allowed.

Once items enter an ordinary vanilla container, those items follow normal Minecraft behavior.

## Important Difference

There is an important difference between these two situations:

- Vendor Hopper intentionally pulls from or pushes into a regular container.
- A vanilla hopper tries to access protected Vendor storage.

The first is allowed.

The second is blocked.

## Regular Containers Are Not Protected

Ordinary vanilla containers do not have Vendor ownership rules.

Examples include:

- chests;
- barrels;
- furnaces;
- droppers;
- dispensers;
- ordinary hoppers;
- other vanilla inventory blocks.

If a player intentionally routes Vendor logistics into one of these containers, that container behaves like normal Minecraft storage.

The mod does not make ordinary containers private.

## When To Use Vanilla Hoppers

Vanilla hoppers are still useful for ordinary Minecraft automation.

Use vanilla hoppers when working with:

- ordinary farms;
- ordinary storage systems;
- public collection systems;
- non-private item movement;
- vanilla container chains.

Do not rely on vanilla hoppers for private Vendor storage.

## When To Use Vendor Hoppers

Use Vendor Hopper when item movement needs to respect Vendor ownership.

Vendor Hopper is appropriate for:

- private shop restock;
- protected payment routing;
- moving items between Vendor Safes;
- connecting Vendor Machines to protected storage;
- building owner-aware commercial logistics;
- integrating Vendor infrastructure with ordinary storage intentionally.

## Common Examples

### Vanilla Hopper Into Vendor Safe

    [ Vanilla Hopper ]
    [ Vendor Safe    ]

Blocked.

Vendor Safe is protected storage.

### Vanilla Hopper Under Vendor Safe

    [ Vendor Safe    ]
    [ Vanilla Hopper ]

Blocked.

Vanilla hopper cannot drain private Vendor Safe contents.

### Vanilla Hopper Into Vendor Machine

    [ Vanilla Hopper  ]
    [ Vendor Machine  ]

Blocked.

Vendor Machine storage is protected and has special rules.

### Vanilla Hopper Under Vendor Machine

    [ Vendor Machine  ]
    [ Vanilla Hopper  ]

Blocked.

Vanilla hopper cannot drain the Vendor Machine Vault or other internal slots.

### Vendor Hopper Pulling From Chest

    [ Regular Chest  ]
    [ Vendor Hopper  ]

Allowed.

Vendor Hopper can intentionally pull from regular containers.

### Vendor Hopper Pushing Into Chest

    [ Vendor Hopper ] -> [ Regular Chest ]

Allowed.

The owner intentionally routes items into ordinary storage.

### Vendor Hopper With Vendor Safe

    [ Vendor Safe    ]
    [ Vendor Hopper  ]

Allowed only when ownership matches.

Blocked when ownership does not match.

### Vendor Hopper With Vendor Machine

Allowed only when ownership matches and Vendor Machine slot rules allow the transfer.

Vendor Machine Stock, Price, and Vault boundaries are still respected.

## Security Notes

Vanilla hopper restrictions are not a bug.

They are part of the privacy model of the mod.

Without these restrictions, ordinary hoppers could bypass owner-only storage rules.

Protected automation should be built with Vendor blocks that understand ownership.

## Troubleshooting

### My Vanilla Hopper Does Not Insert Into a Vendor Safe

This is expected.

Vendor Safe is protected storage.

Use Vendor Hopper if you need owner-aware logistics.

### My Vanilla Hopper Does Not Drain a Vendor Machine

This is expected.

Vendor Machine Vault and internal storage are protected.

Use Vendor Safe or Vendor Hopper systems for protected payment collection.

### My Vanilla Hopper Does Not Insert Into Vendor Hopper

This is expected.

Vendor Hopper is a private logistics block.

### My Vendor Hopper Pulls From a Vanilla Hopper Above It

This may happen because Vendor Hopper can pull from ordinary containers above it.

In that case, the Vendor Hopper is performing the pull.

The vanilla hopper is not being granted protected access to the Vendor Hopper.

### Items Entered an Ordinary Chest

If a Vendor Hopper pushes items into an ordinary chest, the chest behaves like a normal Minecraft chest.

This is considered an intentional layout choice by the owner.

Use protected Vendor storage if the items should remain private.

## Best Practices

- Use Vendor Hopper for private logistics.
- Use Vendor Safe for protected storage.
- Use Vendor Machine for controlled sales.
- Use vanilla hoppers only for ordinary, non-private automation.
- Do not place ordinary containers in public areas if they will receive valuable shop items.
- Keep protected Vendor infrastructure owner-matched.
- Test complex logistics layouts before opening a shop to buyers.

## Related Pages

- [[Vendor Hopper]]
- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Protected Logistics Rules]]
- [[Ownership and Access Rules]]
- [[Automatic Restock and Payment Collection]]