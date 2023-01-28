# Protocol changes

The protocol is based on a 772 client with the modifications that will be listed here.

## New Server Codes

- **Parameters** (0x0C - 12)
Sends server extra parameters like:
    - Diagonal step extra cost (server can decide this)
    - Viewport that the client should use


- **RequireTarget** (0x34 - 52)
Server will send this message after casting a spell that requires to select a target via cursor.


- **PlayerSpellTree** (0x35 - 53)
Server sends all the spells that the player has learned or can learn.

- **StartSellTransaction** (0xA9 - 169)
New system to sell items fast by selecting them via cursor.
After this message, an NPC has started this kind of transaction.

- **NpcFocusLost** (0xB9 - 185)
Needed to tell the client that the "selling transaction" has finished


## New Client Codes

- **TalkTargeted** (0x34 - 52)
Used to cast a spell to a specific target

- **SellItemToNpc** (0x35 - 53)
After a "selling transaction" has started, this will tell the server what to sell

- **CancelSellingTransaction** (0x36 - 54) **[Not needed, pending removal]**
"Selling transaction" has been stopped by the user

## Deletions
- **ClientDisbandParty** (0xA9 - 169)
Not sure why it has been removed. Maybe it was never called?

## Modifications
- **GameServerPlayerModes** (0xA7 - 167)
    Added pick up mode, used to auto pickup throwables just standing on them.
    ```
    fightMode -> uint8      -->        fightMode -> uint8
    chaseMode -> uint8                 chaseMode -> uint8
    safeMode -> uint8                  pickUpMode -> uint8
                                       safeMode -> uint8
    ```


- Items parse
    - Item count size increased from 8 bytes to 16 bytes
    - If item is not stackable, rank value will be recovered
    ```
    itemId -> uint8         -->        itemId -> uint8
    count -> uint8                     rank -> uint8 (only if item si not stackable)
                                       count -> uint16
    ```