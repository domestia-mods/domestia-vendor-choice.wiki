# General Information

Breaking rules define who may remove protected Domestia Vendor Choice blocks and what happens to the block and its stored contents when removal succeeds.

This page describes breaking, recovery, and drops only. Ownership and access rules are documented separately.

The core idea is simple: a protected block cannot be broken by random players. The owner may break it normally. Administrators may break it for recovery, but administrative breaking is not the same as owner access.

## Contents

- [Breaking Concept](#breaking-concept)
- [Denied Breaking](#denied-breaking)
- [Owner Breaking](#owner-breaking)
- [Administrative Breaking](#administrative-breaking)
- [Drops and Stored Contents](#drops-and-stored-contents)
- [Special Cases](#special-cases)
- [Related Pages](#related-pages)

<br clear="all" />

# Breaking Concept

Protected blocks use server-side breaking checks.

A player is allowed to break a protected block only if that player is allowed by the block breaking rules. The visible state of the client is not trusted as authority.

Breaking permission is checked before the block is actually removed. If the breaking attempt is denied, the block remains in the world.

<br clear="all" />

# Denied Breaking

If a player is not allowed to break a protected block, the attempt is denied.

Denied breaking means:

- the block is not removed;
- no block item is dropped;
- no stored contents are dropped;
- no ownership changes;
- no private data is exposed.

The denied player may receive an in-game message explaining that the block cannot be broken.

<br clear="all" />

# Owner Breaking

The owner may break a protected block.

When the owner breaks a protected block, the block is removed and the normal block item drop may be produced, subject to normal Minecraft drop behavior.

If the block contains stored contents, those contents are returned as item drops where that block supports content drops on owner breaking.

Owner breaking is the normal way to recover both the block and its contents.

<br clear="all" />

# Administrative Breaking

Administrators may break protected blocks for recovery and moderation.

Administrative breaking removes the block and may produce the block item, but it does not grant owner access to private stored contents.

If the block contains private stored contents, those contents are not dropped for the administrator. They are cleared as part of the recovery process.

After a recovered block item is placed again, ownership follows the normal placement rules unless the block has a documented preserved-owner exception.

<br clear="all" />

# Drops and Stored Contents

The block item and stored contents are handled separately.

The block item represents the block itself.

Stored contents represent private items or internal data held by the block.

The general rule is:

- denied breaking drops nothing;
- owner breaking may drop the block item and stored contents;
- administrative breaking may drop the block item but does not drop private stored contents to the administrator.

Some protected blocks do not have stored contents. In that case, only the block item behavior applies.

<br clear="all" />

# Special Cases

Individual protected blocks may have additional breaking details.

Some blocks may preserve custom block data when returned to item form. Some may have no stored contents. Some may handle internal data differently from ordinary inventory contents.

Those details are documented on the page for the specific block. This page describes only the shared breaking model.

<br clear="all" />

# Related Pages

- [[Ownership and Access Rules]]
- [[Protected Logistics Rules]]