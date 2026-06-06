# Administrator Recovery Rules

This guide explains how administrator recovery works for protected Vendor blocks.

Administrator recovery exists so server staff can remove or clean up protected blocks when needed without turning private player storage into loot.

## Purpose

Domestia Vendor Choice is designed for multiplayer servers where ownership matters.

Protected Vendor blocks may contain:

- shop stock;
- sales revenue;
- private storage;
- logistics buffer items;
- player-owned commercial supplies.

Sometimes administrators still need to remove blocks for moderation, cleanup, world editing, abandoned builds, or server maintenance.

Administrator recovery rules make this possible while preserving the privacy model of the mod.

## Main Principle

The core rule is:

> Administrators can remove protected Vendor blocks, but they do not receive private contents from blocks they do not own.

This means administrator recovery is a moderation tool, not a way to access player inventories.

## Blocks Covered

Administrator recovery rules apply to protected Vendor blocks, including:

- Vendor Machine
- Vendor Safe
- Vendor Hopper

Future owner-protected Vendor blocks should follow the same general principle unless documented otherwise.

## Owner Breaking

When the owner breaks their own Vendor block, stored contents are recovered normally.

For example:

- the owner breaks their own Vendor Machine and receives its recoverable contents;
- the owner breaks their own Vendor Safe and receives stored items;
- the owner breaks their own Vendor Hopper and receives items currently inside it.

This is normal owner recovery.

## Other Player Breaking

Other players cannot break protected Vendor blocks owned by someone else.

This protects:

- shop stock;
- payment vaults;
- private safes;
- protected logistics buffers.

If a non-owner attempts to break another player’s Vendor block, the break is denied.

## Administrator Breaking

Administrators can remove protected Vendor blocks owned by other players.

However, when an administrator breaks another player’s protected Vendor block:

- the block can be removed;
- private contents are not dropped to the administrator;
- the administrator does not gain access to the owner’s stored items.

This allows moderation and cleanup without compromising private storage.

## Why Contents Are Not Dropped

If administrator breaking dropped private contents, protected storage would become unsafe.

A staff member removing a block for cleanup could unintentionally expose another player’s inventory to the world.

The safer rule is:

> Administrative removal removes the protected block without handing private contents to the administrator.

This keeps administrator tools separate from player property recovery.

## Common Use Cases

Administrator recovery may be useful when:

- a player abandons a shop;
- a protected block is placed in a restricted area;
- a build needs to be cleaned up;
- a marketplace is being reorganized;
- a bugged or misplaced block needs to be removed;
- a server rule violation requires staff intervention;
- world maintenance requires protected blocks to be cleared.

## Not a Player Support Inventory Tool

Administrator recovery is not intended as a normal way to retrieve a player’s items.

If a player wants to recover contents from their own Vendor block, the owner should break the block themselves when possible.

If a server has separate item-restoration rules, those rules are outside the mod’s built-in recovery behavior.

## Vendor Machine Recovery

When the owner breaks their own Vendor Machine, recoverable contents are dropped.

This may include:

- stock items;
- price items;
- vault contents.

When an administrator breaks another player’s Vendor Machine, private contents are not dropped to the administrator.

## Vendor Safe Recovery

When the owner breaks their own Vendor Safe, stored contents are dropped.

When an administrator breaks another player’s Vendor Safe, private contents are not dropped to the administrator.

## Vendor Hopper Recovery

When the owner breaks their own Vendor Hopper, items inside the Vendor Hopper are dropped.

When an administrator breaks another player’s Vendor Hopper, private contents are not dropped to the administrator.

## Access vs. Removal

Administrator recovery does not mean administrators use the normal private interface.

The protected access model remains:

- owners can access their own protected contents;
- other players cannot access protected contents;
- administrators can remove protected blocks for moderation, but do not receive private contents through that action.

## Server Policy Notes

Different servers may have different moderation policies.

Domestia Vendor Choice provides the technical behavior for protected block removal, but server rules should define when administrators are allowed to use it.

Recommended policy language:

- administrators may remove protected Vendor blocks for moderation, cleanup, or server maintenance;
- player contents are not automatically restored by the mod after administrator removal;
- players should manage and recover their own protected contents whenever possible;
- disputes should be handled according to server rules.

## Best Practices for Administrators

Before removing a protected Vendor block, consider:

- whether the block owner is active;
- whether the block is violating server rules;
- whether the block can be moved or recovered by the owner instead;
- whether the area cleanup requires immediate removal;
- whether the server has a policy for abandoned shops or expired market plots.

For large marketplace changes, it is usually better to notify players before removing protected commercial blocks.

## Best Practices for Players

Players should:

- keep shops in approved areas;
- avoid placing protected Vendor blocks where they may block public builds;
- recover their own contents before moving shops;
- follow server marketplace rules;
- ask administrators before abandoning large commercial setups.

## Troubleshooting

### I Cannot Break Another Player’s Vendor Block

This is expected.

Protected Vendor blocks can only be broken by the owner or by an administrator.

### I Am an Administrator, but Contents Did Not Drop

This is expected.

Administrator recovery removes another player’s protected block without giving private contents to the administrator.

### I Own the Block, but Contents Did Not Drop

Check that you are breaking a block you actually own.

If ownership is unclear, check the block label or ask a server administrator.

### A Player Wants Their Items Back After Admin Removal

The mod does not automatically provide private contents to administrators during recovery.

Any manual restoration should follow the server’s own support and moderation policy.

## Related Pages

- [[Ownership and Access Rules]]
- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Protected Logistics Rules]]