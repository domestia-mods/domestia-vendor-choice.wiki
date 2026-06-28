# General Information

Protected logistics rules define how protected Domestia Vendor Choice blocks may move items between each other and between regular containers without exposing private storage to uncontrolled automation.

This page describes shared logistics behavior only. Ownership, manual access, and breaking rules are documented separately.

The core idea is simple: private logistics must stay private. Protected transfers use explicit rules, owner matching where required, and limited internal transfer paths instead of exposing every stored item to ordinary automation.

## Contents

- [Logistics Concept](#logistics-concept)
- [Protected Transfers](#protected-transfers)
- [Regular Containers](#regular-containers)
- [Internal Slot Boundaries](#internal-slot-boundaries)
- [Public and World Input](#public-and-world-input)
- [Vanilla Automation](#vanilla-automation)
- [Transfer Behavior](#transfer-behavior)
- [Special Cases](#special-cases)
- [Related Pages](#related-pages)

<br clear="all" />

# Logistics Concept

Protected logistics is controlled item movement between blocks.

It is not the same as player access. A transfer rule may allow an item to move into or out of a protected block without giving any player permission to open, inspect, configure, or manage that block.

Protected logistics is intentionally explicit. A protected block accepts or provides items only through the transfer paths defined by its own logic.

<br clear="all" />

# Protected Transfers

When protected blocks move items between each other as private logistics, ownership matching is the normal rule.

If a transfer path requires owner matching, both protected blocks must belong to the same owner. If the owner does not match, the transfer is denied.

A denied transfer means:

- no item is moved;
- no private storage is exposed;
- no ownership changes;
- no player receives access to either block.

Owner matching applies to protected logistics between protected blocks. It does not automatically apply to regular containers or to explicitly documented public input paths.

<br clear="all" />

# Regular Containers

Regular containers do not have Domestia Vendor Choice ownership rules.

Protected logistics may interact with regular containers only where the active protected block allows it. In those cases, the regular container is treated as an ordinary Minecraft inventory and normal insertion or extraction rules may apply.

A regular container does not become protected just because a protected block moves items into or out of it.

<br clear="all" />

# Internal Slot Boundaries

Protected logistics does not expose every internal slot of a protected block.

Each protected block decides which internal storage areas can participate in transfer. Some internal areas may accept input. Some may provide output. Some may be completely private and never exposed to logistics.

The shared rule is:

- transfer uses only the internal areas explicitly allowed by the block;
- private control slots are not treated as cargo;
- filter or template slots are not transferred as ordinary items unless the specific block says otherwise;
- payment, stock, buffer, storage, or other internal areas follow the rules of the block that owns them.

This prevents ordinary automation from reaching private data just because a block contains items.

<br clear="all" />

# Public and World Input

Some transfer paths are public or external by design.

Public input may allow a player or world item to send an item into a protected block without owner matching. This still does not grant access to the target block.

Public or world input is always limited by the receiving block. The receiving block decides whether the item is accepted, which internal area may receive it, and what filtering rules apply.

If the target rejects the item, the transfer does not happen.

<br clear="all" />

# Vanilla Automation

Vanilla automation is not trusted with private storage by default.

Protected blocks should not expose private contents to ordinary vanilla extraction. Where vanilla automation is allowed, it is limited to the specific direction, slot area, or input path documented for that behavior.

A protected block may allow one-way input from vanilla automation while still blocking extraction. A protected block may also refuse vanilla automation entirely.

The goal is to support useful infrastructure without allowing vanilla automation to siphon private contents.

<br clear="all" />

# Transfer Behavior

Protected logistics moves items conservatively.

A transfer succeeds only when the target accepts the item. If the target is missing, full, incompatible, filtered against the item, or otherwise rejects the transfer, the source keeps the item.

Transfers may be rate-limited and may move only a small number of items per cycle. This is intentional and keeps protected logistics predictable, readable, and close to normal Minecraft pacing.

Filtering uses item type and item components where applicable. Items with different components are not treated as the same item for protected filtering or matching.

<br clear="all" />

# Special Cases

Individual protected blocks may have additional logistics details.

Some blocks may provide filtered input, public deposit-only input, owner-matched transfer, one-way automation input, protected output, or special routing behavior.

Those details are documented on the page for the specific block. This page describes only the shared protected logistics model.

<br clear="all" />

# Related Pages

- [[Ownership and Access Rules]]
- [[Breaking Rules]]