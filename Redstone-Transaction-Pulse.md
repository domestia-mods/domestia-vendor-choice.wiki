# Redstone Transaction Pulse

This guide explains how the **Vendor Machine** redstone transaction pulse works and how to use it in shop automation.

A transaction pulse is emitted only after a successful purchase.

It is useful for triggering redstone devices, command blocks, indicators, shop effects, doors, lamps, or other server-side systems connected to a sale.

## Basic Concept

When a buyer completes a valid purchase, the Vendor Machine briefly emits a redstone signal.

This signal is called the **transaction pulse**.

It represents one successful transaction.

The pulse does not happen when the machine is opened, closed, configured, restocked, or used incorrectly.

## When the Pulse Happens

The transaction pulse is emitted when all purchase conditions are satisfied:

- the selected product is available;
- the buyer provides the correct payment item;
- the buyer provides enough payment;
- the machine Vault can accept the payment;
- the transaction completes successfully.

After that:

- the buyer receives the product;
- the payment is stored in the Vault;
- the transaction pulse is emitted.

## When the Pulse Does Not Happen

The transaction pulse is not emitted for failed or non-purchase actions.

No pulse is emitted when:

- the Sales interface is opened;
- the Sales interface is closed;
- the Control interface is opened;
- the Control interface is closed;
- a purchase fails;
- payment is missing;
- payment is wrong;
- payment is insufficient;
- the product is sold out;
- the Vault cannot accept payment;
- the machine is manually configured;
- stock is restocked;
- logistics move items in or out.

Only a successful checkout creates the pulse.

## Output Faces

The Vendor Machine emits the transaction pulse from its utility faces:

- top;
- bottom;
- left side;
- right side.

The front and back faces do not emit the pulse.

This is intentional.

The front side is reserved for the public Sales interface.

The back side is reserved for the owner-only Control interface.

## Front and Back Faces

The front and back faces are interaction faces, not redstone transaction output faces.

Front side:

- opens the Sales interface;
- used by buyers.

Back side:

- opens the Control interface;
- used by the owner.

No transaction pulse is emitted from these two faces.

## Signal Strength

The transaction pulse emits a full-strength redstone signal.

This makes it suitable for activating nearby redstone components directly.

Typical connected components include:

- redstone lamps;
- trapdoors;
- doors;
- pistons;
- note blocks;
- command blocks;
- redstone dust;
- repeaters;
- observers;
- custom redstone circuits.

## Pulse Duration

The transaction pulse is short.

It is designed as a trigger, not as a permanent power source.

Use redstone memory, latches, repeaters, command blocks, or other systems if you need a longer effect.

## Basic Lamp Indicator

A simple use case is a purchase indicator lamp.

Place a redstone lamp next to one of the utility faces:

    [ Lamp ]
    [ Vendor Machine ]

When a purchase succeeds, the lamp briefly flashes.

This can be used as a simple visual confirmation that a transaction happened.

## Command Block Under the Machine

A command block can be placed directly under the Vendor Machine.

Since the bottom face emits the transaction pulse, a successful purchase can activate the command block.

Example layout:

    [ Vendor Machine ]
    [ Command Block  ]

This is useful for server-side shop automation, reward systems, restock systems, custom effects, announcements, or teleport-related mechanics.

The command block should be configured according to the server rules and the intended automation.

## Important Command Block Notes

The Vendor Machine only provides the redstone trigger.

It does not control what the command block does.

Make sure the command block command is safe, tested, and appropriate for the shop.

Recommended practice:

- test the command separately;
- keep the command block hidden or protected;
- avoid commands that can be abused by repeated purchases;
- remember that every successful purchase can trigger the command;
- design the shop price accordingly if the command gives valuable rewards.

## Avoiding Accidental Triggers

The transaction pulse is intentionally limited to successful purchases.

This means players cannot trigger purchase automation simply by opening the interface or clicking incorrectly.

Failed checkout attempts do not emit the pulse.

This makes the transaction pulse suitable for systems where the trigger must represent actual payment.

## Using Repeaters

If the connected device does not respond reliably to a short pulse, place a repeater or a small redstone circuit after the Vendor Machine output.

A repeater can help:

- clean up the signal;
- extend timing;
- control direction;
- feed a larger circuit;
- separate the machine from the final redstone device.

## Using Redstone Dust

Redstone dust can carry the pulse away from the machine.

Use dust when the device does not need to be directly adjacent.

Remember that only the utility faces emit the transaction pulse.

If redstone dust is connected to the front or back face, it will not receive the transaction signal from that face.

## Using Observers

Observers may be useful for detecting state changes in surrounding redstone systems, but the Vendor Machine already emits a direct redstone pulse after purchase.

In most cases, direct redstone wiring is simpler and more reliable.

## Using Trapdoors or Doors

A transaction pulse can open or toggle nearby trapdoors and doors.

This can be used for:

- reward doors;
- decorative shop effects;
- temporary access gates;
- dispenser rooms;
- visual feedback.

Be careful with layouts where repeated purchases may toggle the door into an unwanted state.

For predictable behavior, use redstone circuits that reset themselves.

## Using Note Blocks

A note block connected to a utility face can play a sound after each successful purchase.

This can be used as a shop bell or transaction confirmation.

If you want a more elaborate sound effect, use redstone timing or command blocks.

## Common Layouts

### Lamp Above the Machine

    [ Redstone Lamp ]
    [ Vendor Machine ]

The lamp flashes after a successful purchase.

### Command Block Below the Machine

    [ Vendor Machine ]
    [ Command Block  ]

The command block runs after a successful purchase.

### Side Output

    [ Redstone Device ][ Vendor Machine ]

A redstone component placed on the left or right side can be triggered by the pulse.

### Redstone Line

    [ Vendor Machine ] -- redstone dust -- [ Device ]

A redstone line carries the pulse to a nearby device.

## Troubleshooting

### Nothing Happens After Purchase

Check the following:

- the purchase actually succeeded;
- the connected block is on a utility face;
- the device is not connected to the front or back face;
- redstone wiring is correct;
- the target device can respond to a short pulse;
- the command block is enabled on the server, if using command blocks.

### Pulse Happens Only on Successful Purchase

This is expected.

The pulse is not emitted for opening the interface, closing the interface, failed checkout, or configuration changes.

### Command Block Does Not Run

Check the following:

- command blocks are enabled on the server;
- the command block is placed on an output face;
- the command block mode is correct;
- the command itself works when tested directly;
- the command block is not blocked by server permissions or rules.

### Lamp Does Not Flash

Check the following:

- the lamp is adjacent to a utility output face;
- the lamp is not connected only to the front or back face;
- the purchase succeeds;
- no block update issue is preventing redstone from reaching the lamp.

### Device Toggles Incorrectly

Some devices, such as doors and trapdoors, may toggle state every time they receive a pulse.

If this is not desired, use a redstone circuit that converts the pulse into the behavior you want.

## Best Practices

- Use the transaction pulse for effects that should happen only after payment.
- Keep command block automation protected.
- Test every command block setup before opening the shop to players.
- Use repeaters or simple circuits if a device needs a longer signal.
- Avoid placing critical output wiring on the front or back faces.
- Make sure repeated purchases cannot abuse the triggered system.
- Price the product according to the value of the automation being triggered.

## Related Pages

- [[Vendor Machine]]
- [[Creating a Basic Shop]]
- [[Automatic Restock and Payment Collection]]
- [[Protected Logistics Rules]]
- [[Ownership and Access Rules]]