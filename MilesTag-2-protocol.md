# MilesTag 2 protocol

**The MilesTag 2 protocol** is the very commonly used protocol for laser tag systems. Leading commercial manufacturers such as LASERWAR are using exactly this protocol.

The **MilesTag 2 protocol** is a variant of **Sony SIRC** protocol. While developing the system, I used lots of ways to do IR transmission - by using hardware PWM etc - until I mastered the very marvellous library, **IRremote**... And it's native support for Sony SIRC, and the magical overload of the function: 

`irSend.sendSony(packet, nbits);`

where _packet_ is the packet, and _nbits_ is the number of bits.

I didn't know anything about implementation of **MilesTag 2 protocol** in **IRremote**, simply because there was **none**. But in reality, it's **Sony SIRC protocol**.

On this wiki page, information provided by **Christopher Malton** ([source](https://openlasertag.org/language/en/milestag-2-protocol/)) will be shared. Future updates will be added.

***


**MilesTag 2 protocol** uses **pulse distance width data** with **36, 38 and 56 kHz** carrier. However, **40 kHz** (as implemented in this system by using SIRC commands) can also possibly be used.
Just like **SIRC**, it uses:
* 2400 us header mark
* 600 us zero mark
* 1200 us one mark
* 600 us space (both header, zero and one).

However, the difference between **SIRC** and **MilesTag 2** is that **MilesTag 2** is **little endian (MSB first)**, while **SIRC** is **big endian (LSB first)**.

## MilesTag 2 protocol signals

**MilesTag 2 protocol** uses these types of signals: **gunfire** and **message.**

**Gunfire packet** goes this way:

> _[Header]-[0ppppppp]-[ttdddd]._

Where:

_p_ - player ID (0-127, 7 bits). NOTE: First bit in the byte is ALWAYS zero to distinguish message from gunfire!!!

_t_ - team ID (0-3, 2 bits).

_d_ - damage (0-15, 4 bits).

**Message packet** goes this way:

> _[Header]-[1mmmmmmm]-[nnnnnnnn]-[0xE8]_

Where:

_m_ - message ID (0x80-0xFF, 8 bits). NOTE: First bit in the byte is ALWAYS one to distinguish message from gunfire!!!

_n_ - message value

_0xE8_ is used as a general message ending marker.

Overally, the **hex value** of the message packet will be:

> _0xMMNNE8_ 

where _M_ is **message ID**,
and _N_ is **message value**.


***

## MilesTag 2 protocol messages

**0x80XXE8** - Add health 0-100 (0x00-0x64)

_Adds health of certain value_

**0x81XXE8** - Add ammo 0-100 (0x00-0x64)

_Adds ammo of certain value_

_0x82xxE8_ - _Reserved_

**0x83XXE8** - Commands:

***

**0x8300E8** - Admin kill

_Instakills the player_

**0x8301E8** - Pause/Unpause

_Temporarily places the player off the game for a pause_

**0x8303E8** - Restore default settings

**0x8304E8** - Respawn

_Respawns a dead player without terminating the ongoing game (???)._

**0x8305E8** - Start new game (immediately)

_Starts a new game right in the moment._

**0x8306E8** - Full ammo

_Rearms the player's magazines_

**0x8307E8** - Game over

_Terminates the ongoing game_

**0x8308E8** - Reset clock

_0x8309E8_ - _Reserved_

**0x830AE8** - Initialize player

**0x830BE8** - Explosion

_Instakills the player with the explosion SFX_

**0x830CE8** - Initialize new game

**0x830DE8** - Full health

_Heals player by all 100 hit points_

_0x830EE8_ - _Reserved_

**0x830FE8** - Full armour

_0x8310E8_ - _Reserved_

_0x8311E8_ - _Reserved_

_0x8312E8_ - _Reserved_

_0x8313E8_ - _Reserved_

**0x8314E8** - Reset score

**0x8315E8** - Sensor test

_Fires the hit indication for 1 second for test_

**0x8316E8** - Disarm player

_Set ammo to 0_

***
