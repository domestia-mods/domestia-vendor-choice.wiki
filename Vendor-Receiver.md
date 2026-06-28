# General Information

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_receiver_block.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_receiver_block.png?raw=true"
  alt="Vendor Receiver block"
  align="right"
  width="25%"
/></a>

Vendor Receiver is an owner-protected public deposit block for controlled one-way item delivery. It allows any player to manually send items into the compatible block placed directly below it, without opening that block or exposing its inventory.

Vendor Receiver has no internal inventory and no interface. It does not store items, pull items, or output items by itself. Each successful use transfers exactly one item from the player's active hand into the target block below.

Vendor Receiver can deposit into regular containers and supported Domestia Vendor Choice blocks where their own logic allows public deposit.

- **Name:** Vendor Receiver
- **Category:** Functional Blocks
- **ID:** `domestia_vendor_choice:vendor_receiver`


<br clear="all" />

## Contents

- [Crafting and Breaking](#crafting-and-breaking)
- [Ownership and Privacy](#ownership-and-privacy)
- [Interface](#interface)
- [Functionality](#functionality)
  - [Deposit Rules](#deposit-rules)
  - [Input](#input)
  - [Output](#output)
  - [Supported Targets](#supported-targets)
- [Usage Examples](#usage-examples)
- [Gallery](#gallery)
- [Related Pages](#related-pages)

<br clear="all" />

# Crafting and Breaking

See the [[Recipes]] page in the wiki for the Vendor Receiver crafting recipe.

When broken in-game, Vendor Receiver follows the basic block-breaking rules of the Domestia Vendor Choice mod. For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Ownership and Privacy

Vendor Receiver follows all basic ownership rules for Domestia Vendor Choice objects.

The owner controls the block itself, including who may break it. However, deposit use is public: any player may right-click Vendor Receiver with an item to attempt a delivery into the block below.

Vendor Receiver does not give the sender access to the target block. The sender cannot open, inspect, extract from, or otherwise control the target inventory through Vendor Receiver.

For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Interface

Vendor Receiver has no interface.

It cannot be opened as a container and does not show any storage slots. Interaction is done only by right-clicking the block with an item in the active hand.

<br clear="all" />

# Functionality

Vendor Receiver is a manual public deposit block. It attempts to move one item from the player's active hand into the compatible block directly below it.

The block below Vendor Receiver decides whether the item can be accepted.

<br clear="all" />

## Deposit Rules

Each successful use transfers exactly one item.

The item is removed from the player's hand only after the target block successfully accepts it. If the target is missing, full, incompatible, or rejects the item, nothing is removed from the player.

Vendor Receiver does not store failed deposits.

The same player cannot use the same Vendor Receiver more than once per second.

<br clear="all" />

## Input

Vendor Receiver accepts only manual player interaction.

Main input option:

- right-click by any player, from any side of the block, with an item in the active hand

Vendor Receiver does not accept automated input from hoppers, droppers, dispensers, hopper minecarts, or Vendor Hopper.

<br clear="all" />

## Output

Vendor Receiver always attempts to deposit downward into the block directly below it.

Vendor Receiver does not output in any horizontal direction and does not output upward.

Vendor Receiver has no stored contents, so there is nothing to extract from it.

<br clear="all" />

## Supported Targets

Vendor Receiver can deposit into:

- regular compatible containers
- Vendor Safe
- Vendor Hopper
- Vendor Machine

Target-specific rules:

- Vendor Safe accepts deposits into its normal storage slots.
- Vendor Hopper accepts deposits only into Buffer slots and only through explicitly matching Template slots.
- Vendor Machine accepts deposits only into Stock slots and only by its normal Stock acceptance rules.
- Vendor Note does not accept deposits.
- Vendor Holo Display does not accept deposits.
- Vendor Receiver does not accept deposits from another Vendor Receiver.

The target block does not need to belong to the same player as the Vendor Receiver.

<br clear="all" />

# Usage Examples

...


<br clear="all" />

# Gallery

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_receiver_gallery-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_receiver_gallery-001.png?raw=true"
  alt="Vendor Receiver gallery example"
  align="left"
  width="50%"
/></a>
**...**

...
<br clear="all" />



# Related Pages

- [[Recipes]]
- [[Protected Logistics Rules]]
- [[Ownership and Access Rules]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Vendor Machine]]