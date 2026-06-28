# General Information

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_hopper_block.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_hopper_block.png?raw=true"
  alt="Vendor Hopper block"
  align="right"
  width="25%"
/></a>

Vendor Hopper is an owner-matched protected logistics block for automatic item transfer. Unlike a vanilla hopper, Vendor Hopper respects the owner of protected Vendor blocks and does not expose private logistics to other players or vanilla automation.

The key feature of Vendor Hopper is its internal slot split into Template and Buffer slots. Template slots define filtering rules, while Buffer slots are used for actual item transfer.

Vendor Hopper can work with other protected Vendor blocks owned by the same player, as well as with regular containers where its logic allows it.

- **Name:** Vendor Hopper
- **Category:** Functional Blocks
- **ID:** `domestia_vendor_choice:vendor_hopper`


<br clear="all" />

## Contents

- [Crafting and Breaking](#crafting-and-breaking)
- [Ownership and Privacy](#ownership-and-privacy)
- [Interface](#interface)
  - [Template Slots](#template-slots)
  - [Buffer Slots](#buffer-slots)
- [Functionality](#functionality)
  - [Filtering](#filtering)
  - [Input](#input)
  - [Output](#output)
- [Filtering Examples](#filtering-examples)
- [Gallery](#gallery)
- [Related Pages](#related-pages)

<br clear="all" />

# Crafting and Breaking

See the [[Recipes]] page in the wiki for the Vendor Hopper crafting recipe.

When broken in-game, Vendor Hopper follows the basic block-breaking rules of the Domestia Vendor Choice mod. For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Ownership and Privacy

Vendor Hopper follows all basic ownership rules for Domestia Vendor Choice objects.

For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Interface

Vendor Hopper has one interface, used to configure filtering and inspect the working transfer slots.

## Template Slots

Template slots define the filtering condition for each Buffer slot below them. This means that only the item assigned as the template can enter the corresponding buffer slot. If no template is assigned above a buffer slot, that buffer slot can accept any item for regular protected logistics input.

- Template slots are used only as sample slots for filtering. No item transfer happens through them.
- Each Template slot stores only one item.
- Items in Template slots are set manually and are not filled from the player's inventory through shift-click.

## Buffer Slots

Buffer slots are used as the normal working slots of the Vendor Hopper. They transfer any item if no template is set for the buffer slot, or only one specific item if a template is set.

Dropped items from the world and deposits from Vendor Receiver are stricter: they can enter Buffer only through explicitly matching Template slots.

- Items enter the Buffer during transfers between blocks and through shift-click from the player's inventory.
- Items can be taken from the Buffer manually through the interface, the same way as from a regular container.

<br clear="all" />

# Functionality

Vendor Hopper is an active logistics block. It accepts items into its working Buffer slots, applies filtering rules through Template slots, and passes items onward in the direction of its output.

<br clear="all" />

## Filtering

Vendor Hopper filtering is based on a vertical Template-Buffer slot pair:

- Template slot defines the rule
- The corresponding Buffer slot accepts items according to that rule

If a Template slot is empty, the corresponding Buffer slot works as unfiltered and can accept any suitable item for regular protected logistics input. If a Template slot is filled, the corresponding Buffer slot accepts only items that match the Template by item type and components.

Items in Template slots:

- are used only as samples;
- are not transferred by logistics;
- are not unloaded as regular cargo;
- do not replace items in the Buffer.

When loading through regular protected logistics, Vendor Hopper first tries to place an item into Buffer slots with matching Template samples, and then into unfiltered Buffer slots with empty Templates.

Dropped items from the world and deposits from Vendor Receiver use explicit Template filtering only. Empty Template slots are ignored for these inputs.

See filtering examples below.

<br clear="all" />

## Input

Vendor Hopper can receive items into Buffer slots from compatible sources.

Main input options:

- from a container placed above it
- from dropped items in the pickup area, only if they match an explicitly set Template
- from a Vendor Receiver placed above it, only if the deposited item matches an explicitly set Template
- from a vanilla hopper in the pickup area or other objects with similar behavior, including carts
- from owner-matched Vendor blocks, if such transfer is allowed by their logic

When working with protected Vendor blocks, the owner must match. Items are accepted only into Buffer slots and only if they pass the filtering rules.

Dropped items and Vendor Receiver deposits are accepted only through filled Template slots. Empty Template slots do not work as unfiltered Buffer input for these cases.

<br clear="all" />

## Output

Vendor Hopper transfers items only from Buffer slots.

- Normal transfer happens in the direction of the Vendor Hopper output.
- Vendor Hopper does not transfer items upward.

Transfer is possible into:

- regular compatible containers
- owner-matched Vendor blocks, if such transfer is allowed by their logic
- Vendor Hopper does not transfer items into a vanilla hopper.

**Important direction exception:** if another Vendor Hopper owned by the same player is placed directly below this Vendor Hopper and has an explicitly set matching Template, an item can be transferred downward into that lower Vendor Hopper **before** the normal transfer in the output direction. This makes it possible to build through-flow sorting, "pulling" matching items out of the passing stream.

For this lower diversion, only filled Template slots in the lower Vendor Hopper are considered. Empty Template slots do not work in this case.

<br clear="all" />

# Filtering Examples

...


<br clear="all" />

# Gallery

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_safe_gallery-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_safe_gallery-001.png?raw=true"
  alt="Vendor Hopper gallery example"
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