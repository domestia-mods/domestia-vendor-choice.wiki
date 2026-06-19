# Vendor Note

The **Vendor Note** is an owner-protected writing display block in Domestia Vendor Choice.

It is designed for player-written shop notices, public labels, small announcements, and other server infrastructure text where ownership and preservation matter.

## Purpose

Vendor Notes are designed for:

- shop signs and notices;
- item descriptions;
- price explanations;
- public messages;
- player-made announcements;
- rules and instructions;
- quest hints;
- decorative commercial signage;
- persistent written labels for protected Vendor infrastructure.

A Vendor Note is not a storage block and not a logistics block.

It is a protected written notice that belongs to a player.

## Crafting Recipe

    [L][G][L]
    [S][W][S]
    [P][P][P]

Where:

- `L` = any Planks
- `G` = Glass
- `S` = Stick
- `W` = Writable Book
- `P` = any Wooden Slab

The Vendor Note uses a Writable Book as its writing component and wooden materials as its display frame.

## Official Name and Internal Names

The official user-facing name is:

- **Vendor Note**

Some internal files and registry names may still use older or technical names such as:

- `vendor_stand`
- `VendorStand`
- `vendor_note_stand`

These are internal implementation names.

In documentation, tooltips, player-facing text, and wiki pages, use **Vendor Note**.

## Placement

A Vendor Note can be placed in two forms:

- floor form;
- wall form.

### Floor Form

When placed on the top face of a block, the Vendor Note becomes a small floor-standing note display.

The floor form faces the player who placed it.

### Wall Form

When placed on the side face of a block, the Vendor Note becomes a wall-mounted note display.

The wall form faces outward from the clicked wall side.

### Placement Restrictions

Vendor Note cannot be placed on the underside of a block.

It does not require support after placement.

## Opening a Vendor Note

To open a Vendor Note, click its readable surface.

For floor Vendor Notes:

- the top writing surface can be clicked;
- the front readable side can also be clicked.

For wall Vendor Notes:

- the front readable face can be clicked.

Opening a Vendor Note shows its title, owner, and body text.

## Ownership

A Vendor Note remembers its owner when placed.

In general:

- the owner can edit the Vendor Note;
- other players can open it in read-only mode;
- other players cannot edit it;
- other players cannot break it;
- administrators can remove it for recovery or moderation;
- administrators do not become the owner;
- administrator relocation does not change authorship.

Ownership is stored with the note.

If a Vendor Note is broken and placed again, it keeps its stored owner data.

## Editing

The owner can edit:

- Title;
- Text.

The title is a short single-line label.

The text is the main body of the note.

The editor supports normal text-editing behavior such as:

- text selection;
- copy;
- cut;
- paste;
- select all;
- keyboard navigation;
- word-based navigation;
- word-based deletion.

Typical shortcuts include:

- `Ctrl+A` to select all text in the active field;
- `Ctrl+C` to copy selected text;
- `Ctrl+X` to cut selected text;
- `Ctrl+V` to paste clipboard text;
- `Shift+Arrow` to extend selection;
- `Ctrl+Arrow` to move by word;
- `Ctrl+Backspace` to delete the previous word;
- `Ctrl+Delete` to delete the next word.

The editor wraps body text only at whitespace boundaries.

It does not split words in the middle when wrapping text to the next line.

## Read-Only Mode

Players who are not the owner can open a Vendor Note in read-only mode.

In read-only mode:

- the note can be read;
- the title can be viewed;
- the owner can be viewed;
- the body text can be viewed;
- the text cannot be edited;
- changes cannot be saved.

This makes Vendor Notes useful for public signs while keeping control in the hands of the owner.

## Text Limits

Vendor Note text is normalized and stored safely.

Current limits are:

- Owner name: 64 characters;
- Title: 32 characters;
- Body text: 4096 characters.

The title is intended to be short.

Long titles may be trimmed visually on the rendered block surface.

## Block Display

A placed Vendor Note renders visible text on its front surface.

The visible block display shows:

- owner name;
- title.

The full body text is available by opening the Vendor Note interface.

Long visible text may be shortened with an ellipsis on the block surface.

The floor and wall forms use the same stored note data.

## Data Preservation

Vendor Note data is preserved when the block is broken through valid ownership rules.

Stored data includes:

- owner UUID;
- owner name;
- title;
- body text.

The dropped Vendor Note item keeps this data.

When placed again, the Vendor Note restores the stored data instead of assigning a new owner.

This allows Vendor Notes to be relocated without losing their content or authorship.

## Stack Behavior

Vendor Note items are non-stackable.

This prevents different written notes from merging into one stack and losing their individual stored data.

## Breaking Rules

Vendor Note breaking follows protected ownership rules.

### Owner

The owner can break their own Vendor Note.

When the owner breaks it, the dropped item preserves:

- owner;
- title;
- body text.

### Other Players

Other players cannot break another player's Vendor Note.

If they try to break it, the action is denied.

### Administrators

Administrators can remove another player's Vendor Note for recovery or moderation.

When an administrator breaks a Vendor Note:

- the note item is dropped;
- the original owner is preserved;
- the title is preserved;
- the body text is preserved;
- authorship is not transferred to the administrator.

This allows administrators to move or recover notes without rewriting ownership history.

## Interaction With Vendor Blocks

Vendor Note does not transfer items and does not participate in logistics.

It is commonly used near other Vendor blocks such as:

- Vendor Machine;
- Vendor Safe;
- Vendor Hopper.

Typical uses include:

- explaining what a Vendor Machine sells;
- showing shop rules;
- labeling protected storage areas;
- marking payment or restock systems;
- adding public instructions near trading infrastructure.

Vendor Note does not modify the behavior of nearby Vendor blocks.

## Interaction With Containers and Hoppers

Vendor Note has no inventory.

It does not accept items.

It does not output items.

It does not interact with:

- vanilla hoppers;
- hopper minecarts;
- Vendor Hoppers;
- chests;
- barrels;
- Vendor Safes;
- Vendor Machines.

It is purely a protected written display block.

## Security Notes

Vendor Notes are public reading surfaces.

They should be used for public information.

Do not store private secrets, passwords, hidden coordinates, or other confidential information in a Vendor Note unless you intentionally want players to read it.

Ownership protects editing and breaking.

Ownership does not make the written text private.

## Common Use Cases

### Shop Notice

A player can place a Vendor Note next to a Vendor Machine to explain:

- what is being sold;
- how pricing works;
- whether restock is automatic;
- special conditions;
- owner contact information.

### Public Rule Sign

A Vendor Note can be used as a protected rules board in a shared area.

Other players can read it, but cannot edit or remove it.

### Quest Hint

A server administrator or player can use Vendor Notes for small quest hints or exploration messages.

### Infrastructure Label

Vendor Notes can label protected logistics systems, storage rooms, farms, or payment collection areas.

## Notes

- Vendor Note is the official public name.
- `vendor_stand` is an internal registry name.
- `vendor_note_stand` is an internal floor model name.
- Vendor Note is owner-protected.
- Vendor Note is public read-only for non-owners.
- Vendor Note stores owner, title, and body text.
- Vendor Note preserves its content when moved by the owner or an administrator.
- Vendor Note is non-stackable.
- Vendor Note does not store or move items.
- Vendor Note is best used as a protected public writing surface for shops and shared spaces.

## Related Pages

- [[Ownership and Access Rules]]
- [[Vendor Machine]]
- [[Vendor Safe]]
- [[Vendor Hopper]]
- [[Protected Logistics Rules]]