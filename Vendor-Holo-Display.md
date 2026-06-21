# Vendor Holo Display

The **Vendor Holo Display** is an owner-protected holographic display block in Domestia Vendor Choice.

It is designed for large advertising boards, shop signs, item previews, public notices, and other commercial server decoration where ownership and controlled editing matter.

## Purpose

Vendor Holo Displays are designed for:

- large player-made advertisements;
- shop billboards;
- floating shop signs;
- item previews;
- public notices;
- market navigation;
- event announcements;
- decorative commercial displays;
- protected signage for Vendor infrastructure.

A Vendor Holo Display is not a storage block and not a logistics block.

It is a protected holographic billboard that belongs to a player.

## Crafting Recipe

    [ ][L][ ]
    [ ][S][ ]
    [ ][S][ ]

Where:

- `L` = Soul Lantern
- `S` = Vendor Scrap

The Vendor Holo Display uses a Soul Lantern as its holographic light source and Vendor Scrap as its protected Vendor infrastructure component.

## Official Name and Internal Names

The official user-facing name is:

- **Vendor Holo Display**

The main registry name is:

- `vendor_holo_display`

Some internal resource files may use technical model names such as:

- `vendor_holo_display_floor`
- `vendor_holo_display_ceiling`

These are internal implementation names.

In documentation, tooltips, player-facing text, and wiki pages, use **Vendor Holo Display**.

## Placement

A Vendor Holo Display can be placed in two forms:

- floor form;
- ceiling form.

### Floor Form

When placed on the top face of a block, the Vendor Holo Display becomes a floor-mounted projector.

The floor form faces the player who placed it.

The holographic display is projected above the block.

### Ceiling Form

When placed on the underside of a block, the Vendor Holo Display becomes a ceiling-mounted projector.

The ceiling form is mounted upside down.

The holographic display is projected below the block.

The display content keeps its normal readable orientation.

### Placement Restrictions

Vendor Holo Display can be placed on:

- the top face of a block;
- the underside of a block.

It does not use a wall-mounted form.

## Opening a Vendor Holo Display

To open a Vendor Holo Display, click the projector block.

Only the owner can open the control interface.

Other players can see the holographic display in the world, but cannot open or edit it.

Opening the control interface allows the owner to configure:

- displayed item or block;
- display size;
- text lines;
- text size for each line;
- dye color for each line.

## Ownership

A Vendor Holo Display remembers its owner when placed.

In general:

- the owner can open and edit the display;
- other players can view the display in the world;
- other players cannot open the control interface;
- other players cannot edit the display;
- other players cannot break it;
- administrators can remove it for recovery or moderation;
- administrators do not become the owner.

Ownership protects editing and breaking.

It does not hide the display from other players.

## Control Interface

The Vendor Holo Display control interface contains:

- one IMG slot;
- five text lines;
- five dye slots;
- one board size slider;
- five row size sliders;
- Save and Cancel buttons.

### IMG Slot

The IMG slot accepts a single item stack.

The inserted item or block is rendered as the main visual preview on the holographic display.

Typical uses include:

- showing the item being advertised;
- showing the main shop product;
- showing a decorative icon;
- showing a block preview for building materials.

The IMG slot stores only one item.

### Text Lines

The display supports five short text lines.

Each line is edited separately.

Current limits are:

- Line count: 5
- Line length: 16 characters per line

Empty lines are skipped on the rendered hologram.

### Row Size

Each text line has its own row size setting.

Available row sizes are:

- Small
- Medium
- Large
- Auto

Medium is the default size.

Small, Medium, and Large use fixed font sizes.

Auto is adaptive.

When a line is set to Auto, the text is scaled so that the entered text fills the available row width.

This means a very short Auto line can become very large.

### Board Size

The board size controls the width of the holographic display.

Available board sizes are:

- 3
- 5
- 7
- 9
- 11
- 13
- 15

The default board size is 5.

The board height is calculated from the displayed content.

### Dye Slots

Each text line has a matching dye slot.

A dye in a row dye slot changes the color of that text line.

If no dye is present, the line uses the default white color.

Dye slots accept normal Minecraft dyes.

## Block Display

A placed Vendor Holo Display renders a holographic panel in the world.

The display can show:

- an item or block image;
- up to five text lines;
- per-line colors;
- per-line text sizes.

The hologram is rendered bright and readable in the world.

The projector block also emits light.

## Text Rendering

Vendor Holo Display uses its own pixel-style holographic text renderer.

The renderer is designed for short, readable billboard text.

Supported text includes:

- uppercase letters;
- lowercase letters;
- numbers;
- common punctuation;
- selected symbols;
- selected box-drawing characters.

Unsupported characters may render as a fallback glyph.

For best results, use short readable text.

## Data and Item Slots

A Vendor Holo Display stores:

- owner UUID;
- owner name;
- board size;
- five text lines;
- five row size settings;
- IMG slot item;
- five dye slot items.

The IMG slot and dye slots are real internal item slots.

They are used only for display configuration.

They are not logistics slots.

## Stack Behavior

Vendor Holo Display items are non-stackable.

This prevents configured display blocks from merging into normal item stacks.

## Breaking Rules

Vendor Holo Display breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Holo Display.

When the owner breaks it, the block is dropped.

The internal IMG item and dye items are also returned to the owner.

### Other Players

Other players cannot break another player's Vendor Holo Display.

If they try to break it, the action is denied.

### Administrators

Administrators can remove another player's Vendor Holo Display for recovery or moderation.

Administrators do not become the owner.

Administrator removal is intended for server maintenance and moderation.

## Interaction With Vendor Blocks

Vendor Holo Display does not transfer items and does not participate in logistics.

It is commonly used near other Vendor blocks such as:

- Vendor Machine;
- Vendor Safe;
- Vendor Hopper;
- Vendor Note.

Typical uses include:

- advertising what a Vendor Machine sells;
- showing a large shop billboard;
- marking a market stall;
- showing a product preview above a shop;
- labeling protected storage or logistics areas;
- adding public commercial signage to a settlement.

Vendor Holo Display does not modify the behavior of nearby Vendor blocks.

## Interaction With Containers and Hoppers

Vendor Holo Display is not an automation block.

It does not accept automated input.

It does not output items.

It does not interact with:

- vanilla hoppers;
- hopper minecarts;
- Vendor Hoppers;
- chests;
- barrels;
- Vendor Safes;
- Vendor Machines.

Its internal slots are configured manually by the owner through the control interface.

## Security Notes

Vendor Holo Displays are public visual displays.

They should be used for public information.

Do not put private secrets, passwords, hidden coordinates, or confidential instructions on a Vendor Holo Display unless you intentionally want players to see them.

Ownership protects editing and breaking.

Ownership does not make the displayed content private.

## Common Use Cases

### Advertising Billboard

A player can place a Vendor Holo Display above or near a shop to create a large public advertisement.

This is the primary use case for the block.

### Shop Sign

A Vendor Holo Display can be used as a bright shop sign showing a product icon and short shop text.

### Item Preview

A shop owner can place an item or block in the IMG slot to show what is being sold or advertised.

### Market Navigation

Vendor Holo Displays can mark shop districts, market entrances, public roads, or teleport destinations.

### Public Notice

A Vendor Holo Display can show short public announcements in shared areas.

## Notes

- Vendor Holo Display is the official public name.
- `vendor_holo_display` is the main registry name.
- Vendor Holo Display is owner-protected.
- Vendor Holo Display is visible to all players.
- Only the owner can edit it.
- Other players cannot break it.
- Vendor Holo Display supports one IMG slot.
- Vendor Holo Display supports five text lines.
- Each text line has its own dye slot.
- Each text line has its own row size setting.
- Auto row size stretches the line text to the available display width.
- Vendor Holo Display emits light.
- Vendor Holo Display does not store or move logistics items.
- Vendor Holo Display is best used as a protected public billboard for shops, markets, and shared spaces.

## Related Pages

- [[Ownership and Access Rules]]
- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Vendor Note]]
- [[Protected Logistics Rules]]