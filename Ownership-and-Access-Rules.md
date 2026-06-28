# General Information

Ownership and access rules define who controls protected Domestia Vendor Choice blocks and which actions are private, public, or denied.

The core idea is simple: a protected block belongs to its owner. Owner-only actions are reserved for that owner. Other players may use only the public interactions that a specific block explicitly provides.

This page describes the shared ownership and access concept.

## Contents

- [Ownership](#ownership)
- [Access](#access)
- [Ownership Transfer](#ownership-transfer)
- [Public Interaction](#public-interaction)
- [Special Cases](#special-cases)
- [Related Pages](#related-pages)

<br clear="all" />

# Ownership

A protected block receives an owner when it is placed.

Ownership is stored as the placing player's [Minecraft account UUID ↗](https://minecraft.wiki/w/UUID).

<blockquote>
A UUID (Universally Unique Identifier) is a permanent identifier assigned to each Minecraft account. Unlike usernames, which can change, UUIDs remain constant and are used by servers to identify players regardless of name changes.
</blockquote>

- This UUID is the real authority for access checks.
- The visible player name is stored only as display text and does not grant access by itself.
- Because ownership is based on UUID, changing a visible player name does not make another player the owner.

Interacting with a protected block does not transfer ownership. A player who uses a public action does not become the owner and does not receive owner permissions.

<br clear="all" />

# Access

Access is divided into owner-only access and public interaction.

Owner-only access may include private interfaces, protected settings, editable content, private storage, or other management actions, depending on the block.

The shared rule is:

- the owner may use owner-only actions;
- non-owners are denied owner-only actions;
- denied access does not expose private contents or settings;
- denied access does not change ownership.

Server-side checks are the authority for ownership and access. Client screens, labels, and visual state are not trusted as permission sources.

<br clear="all" />

# Ownership Transfer

In the normal case, ownership is assigned when a protected block is placed.

- If the same player places the block again, ownership remains effectively the same because the same player UUID is written again.
- If the block item is transferred to another player before placement, the player who places it becomes the new owner. The transfer method does not matter for this rule. The item may be dropped, stored, moved, traded, or otherwise passed to another player before placement.

Some protected blocks may preserve ownership data inside the item and restore it when placed again. These preserved-owner cases are exceptions and are documented on the page for the specific block.

<br clear="all" />

# Public Interaction

Some protected blocks intentionally provide public interaction.

- Public interaction is limited by design. It may allow a specific public action, but it does not grant owner-only access, does not expose private data, and does not make the interacting player an owner.

A public interaction is valid only within the rules of the block that provides it.

<br clear="all" />

# Special Cases

Individual protected blocks may have additional access details.

- Some blocks may provide public read-only use, public deposit-only use, owner-only editing, filtered transfer, preserved ownership after recovery, or other special behavior.

Those details are documented on the page for the specific block.

<br clear="all" />

# Related Pages

- [[Breaking Rules]]
- [[Protected Logistics Rules]]
