# General Information

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_block.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_block.png?raw=true"
  alt="Vendor Machine block preview"
  align="right"
  width="25%"
/></a>

Vendor Machine is a block designed for direct trade transactions between players.

Using the setup interface located on the back of the block, the owner of the Vendor Machine (the seller) can list up to 5 different kinds of goods in a single block and set their item-based purchase price in whatever form works for them.

Listed items are automatically displayed in the "showcase" on the front panel of the block.

Using the purchase interface on the front side of the block, a buyer can purchase one of the displayed goods by paying the listed price.

- **Name:** Vendor Machine
- **Category:** Functional Blocks
- **ID:** `domestia_vendor_choice:vendor_machine`

<br clear="all" />

## Contents

- [Crafting and Breaking](#crafting-and-breaking)
- [Ownership and Privacy](#ownership-and-privacy)
- [Interfaces](#interfaces)
  - [Sales Interface](#sales-interface)
  - [Control Interface](#control-interface)
- [Functionality](#functionality)
  - [Restock](#restock)
  - [Vault Drain](#vault-drain)
  - [Redstone Transaction Pulse](#redstone-transaction-pulse)
  - [Naming](#naming)
- [Gallery](#gallery)
- [Related Pages](#related-pages)

<br clear="all" />

# Crafting and Breaking

See the [[Recipes]] page in the wiki for the Vendor Machine crafting recipe.

When broken in-game, Vendor Machine follows the basic block-breaking rules of the Domestia Vendor Choice mod. For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Ownership and Privacy

Vendor Machine follows all basic ownership rules for Domestia Vendor Choice objects.

For details, see the [[Ownership and Access Rules]] page in the wiki.

<br clear="all" />

# Interfaces

Vendor Machine has two interfaces.

<br clear="all" />

## Sales Interface

This interface is located on the front side of the block, in the same place where the item for sale is displayed as a showcase. The Sales Interface is available to everyone.

<p align="center">
<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_selling-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_selling-001.png?raw=true"
  alt="Vendor Machine sales interface with available goods and prices"
  width="33%" hspace="10"
/></a><a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_selling-002.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_selling-002.png?raw=true"
  alt="Vendor Machine sales interface with a selected item and payment slot"
  width="33%" hspace="10"
/></a>
</p>

The buyer can see the item price in the first column of the interface. The item itself and the number of units in stock are shown in the second column, opposite the "price tags."

In the transaction area, the buyer can select the desired item by clicking it in the second column. Each repeated click on the item increases the number of units being purchased by 1. Each click on the item image in the transaction area decreases the number of units being purchased by 1.

- You cannot buy more units than the Vendor Machine currently has in its inventory.
- You cannot buy two different goods at the same time.

In the transaction area, opposite the selected item, the buyer must place the type of payment set by the seller for that item, in an amount sufficient to purchase the selected number of units.

- You may place more payment than required — Vendor Machine will return the change.
- A smaller amount of payment will not be accepted, and neither will the wrong payment type.

The deal is completed by pressing the Checkout button. The selected item, in the specified quantity, goes into the buyer's inventory, along with any change from the payment, if there is any.

- There is no way to cancel a completed transaction.
- Within a single session, you can make as many deals as you want as long as the Vendor Machine has goods for sale and room to accept payment.
- If the transaction cannot be completed, Vendor Machine will report the reason.

<br clear="all" />

## Control Interface

The Control Interface of the Vendor Machine is located on the back side of the block, where the player-owner name is shown. The Control Interface is available only to the owner.

<p align="center">
<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_control-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_control-001.png?raw=true"
  alt="Vendor Machine control interface for stock and price setup"
  width="33%" hspace="10"
/></a><a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_control-002.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_interface_control-002.png?raw=true"
  alt="Vendor Machine control interface with stock, price, and vault slots"
  width="33%" hspace="10"
/></a>
</p>

In the Stock column, the seller can place up to five different types of goods for sale.

- If all units of a given item category are purchased, the corresponding stock slot is cleared.
- For uninterrupted trading, the seller must restock the stock slots in time, either manually or through automation.
- The number of sellable units in stock is limited by the standard vanilla stack mechanics for each item: 1, 16, or 64.

In the Price column, place the required amount of the "currency" item type that will be accepted as payment for the goods.

- The price is set per item unit, not for the entire stock.
- The buyer cannot purchase an item if no price has been assigned to it.
- The unit price of an item is limited by the standard vanilla stack mechanics for that item: 1, 16, or 64.

The Vault section is the equivalent of a chest where payments from buyers are deposited. The owner of the Vendor Machine can collect all received profit at any time, either manually or through automation.

- Vendor Machine will not complete a transaction if the Vault is full and cannot accept the required amount of payment.
- If the Vault is full, the transaction will not happen even if the purchased item is in stock and the buyer has enough money.
- To continue making sales, the seller must free up the Vault so it can accept payments, either manually or through automation.

<br clear="all" />

# Functionality

Like many other blocks in the game, Vendor Machine can interact with other blocks depending on their type and functionality.

<br clear="all" />

## Restock

Vendor Machine can automatically load goods into Stock from an appropriate block, such as a Vendor Hopper or Vendor Safe, placed above the Vendor Machine.

- Only items already set for sale in the Stock section will be accepted.
- Items are not loaded into empty Stock slots. If a slot was cleared because the item ran out, an item from the block above will not be loaded into that slot later, even if it appears there afterward.
- The purchase logic supports automatic item "top-up" within a single session. For example, if a non-stackable item, such as a sword, is being sold and the same sword is present in a Vendor Hopper or Vendor Safe located above the Vendor Machine, then buying it will trigger an instant restock. But if there is nothing available for restock at that moment and the buyer ends the session by closing the interface window, the slot will remain empty, even if the matching item later appears in the block above.
- With stackable items, everything is much simpler. Automatic restock happens as item units are spent, both during the purchase session and after it ends, as long as at least 1 unit remains in Stock.
- Direct restock is possible only through Vendor Safe. In all other cases, you need to use a Vendor Hopper.
- Nothing ever enters the Price or Vault slots from outside.
- Vendor Machine does not pick up items from the world if they are dropped on top of it. It does not behave like a hopper.

For additional details, see the [[Protected Logistics Rules]] page in the wiki.

<br clear="all" />

## Vault Drain

Vendor Machine can automatically unload the contents of its Vault the same way regular chests and similar blocks do. However, several conditions must be met.

- The Vault unloads only into a block located below the Vendor Machine.
- To unload the Vault, the receiving block must belong to the same player who owns the Vendor Machine and must be available under this mod's protected logistics rules. For example, Vendor Safe or Vendor Hopper. Nothing will be unloaded into a regular chest. The same applies to regular hoppers, minecarts, and so on.

It is possible to drain the Vault of one Vendor Machine into the Stock of another Vendor Machine, as long as both belong to the same owner. Naturally, the drain will only happen if the lower Vendor Machine has, in its Stock, the items that are accepted as payment by the Vendor Machine placed above it. Why would you need this? If you are asking that question, then trade and commodity speculation are not your true calling in life.

For additional details, see the [[Protected Logistics Rules]] page in the wiki.

<br clear="all" />

## Redstone Transaction Pulse

When a successful transaction is completed, meaning all conditions are met, the item has been transferred to the buyer, and the Vendor Machine has received payment, the Vendor Machine block initiates a short redstone transaction pulse.

- The pulse is emitted only downward and to the sides of the Vendor Machine block.

This allows secondary automation to be triggered when a transaction is completed. For example:

- Activate a dispenser or another similar block
- Light up a copper bulb
- Open a trapdoor under the buyer's feet, dropping them into a lava mine
- Trigger other actions initiated by a redstone pulse

It is no different from any other redstone pulse in the game. Everything that follows is entirely the product of your creativity and imagination.

<br clear="all" />

## Naming

You can change the label on the back panel of the Vendor Machine using an anvil.

<p align="center"><a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_naming-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_naming-001.png?raw=true"
  alt="Vendor Machine item being renamed in an anvil"
  width="33%" hspace="10"
/></a><a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_naming-002.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_naming-002.png?raw=true"
  alt="Custom Vendor Machine label displayed on the back panel"
  width="33%" hspace="10"
/></a>
</p>

- You can set any name the game allows you to enter, including special characters supported by the game font.
- You can set a name of any valid length, but when displayed on the back side of the block, it will be trimmed to 16 characters with an ellipsis at the end.
- The owner name shown in the same place cannot be changed. It is assigned when the block is placed and binds the block to the player who placed it.

<br clear="all" />

# Gallery

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-001.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-001.png?raw=true"
  alt="Small private shop built with Vendor Machines"
  align="left"
  width="50%"
/></a>
**Small private shop.**

Uses 3 Vendor Machines, other blocks from this mod, and blocks from the Domestia Player Choice mod. In the back of the shop, inside a closed-off area, each Vendor Machine has automatic restock, and all profits are automatically collected into one shared Vendor Safe through Vendor Hoppers.
<br clear="all" />

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-002.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-002.png?raw=true"
  alt="Bee farm shop using Vendor Hoppers and Vendor Safe"
  align="left"
  width="50%"
/></a>
**Shop attached to a bee farm.**

A classic Minecraft bee farm for producing honey and honeycombs, but with Vendor Hoppers used instead of vanilla hoppers. All collection is routed into a Vendor Safe, which then automatically restocks the Vendor Machine. Profits are drained into a Vendor Safe in a closed-off area.
<br clear="all" />

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-003.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-003.png?raw=true"
  alt="Self-service restaurant using multiple Vendor Machines"
  align="left"
  width="50%"
/></a>
**Self-service restaurant.**

Multiple Vendor Machines with automatic restock, plus a shared drain for all revenue through Vendor Hoppers into one common Vendor Safe. It is nice when a server has a player who loves cooking and is not too greedy about profit. With a restaurant like this, you do not need to build your own kitchen at all — ingredient-wise, eating at the restaurant is cheaper.
<br clear="all" />

<a href="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-004.png?raw=true"><img
  src="https://github.com/domestia-mods/domestia-vendor-choice/blob/main/docs/assets/images/vendor_machine_gallery-004.png?raw=true"
  alt="Spawn trading post with starter kits sold through Vendor Machines"
  align="left"
  width="50%"
/></a>
**Trading post at spawn.**

For new players. Sells various starter kits with essential supplies for newly arrived players at purely symbolic prices, such as a couple of logs and some sand. Symbolic payments are automatically disposed of through the Trash Can from MrCrayfish's Furniture Mod. Five shulker boxes with different contents: pickaxes, torches, a bed, and a cat in a bag for the greediest freeloaders — literally. The price determines the quantity and quality of the assortment. Other blocks from this mod and from Domestia Player Choice were also used.
<br clear="all" />

# Related Pages

- [[Recipes]]
- [[Protected Logistics Rules]]
- [[Ownership and Access Rules]]
