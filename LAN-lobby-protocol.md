*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Before a LAN game starts there are no connections between machines. They find each other and set the game up with fixed-format packets on a shared "global channel", sent to one address or broadcast to everyone. This page describes that channel, the packet layouts, joining, options and map transfer. Play itself is covered in [Lockstep orders and network play](Lockstep-orders-and-network-play).

## Transport

The original program's LAN calls use IPX. The reTS engine sends UDP datagrams, by default on port 1234, and can also aim at port 5000 to meet an original installation whose IPX calls are carried over UDP.

Each datagram starts with a 4-byte checksum, described under [packet layers](Lockstep-orders-and-network-play#packet-layers). The engine ignores datagrams of 1024 bytes or more.

## Channel header

All integers are little-endian.

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Magic number `0x1235` (global channel) |
| 2 | 1 | 0 needs acknowledgement, 1 does not, 2 acknowledgement |
| 3 | 4 | Packet number |
| 7 | 2 | Product number, `0xAA02` for Tiberian Sun |

A packet to one address may require an acknowledgement. It is resent every half second (30 ticks of 1/60 s) and given up after 10 seconds. A receiver remembers the recent sender and number pairs and reads a repeated packet only once, but acknowledges it again. Broadcasts are sent once. Order is not guaranteed.

## The general packet

Every message except a file block is 455 bytes.

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Command |
| 4 | 20 | Name of the sender (or of the game), zero-terminated |
| 24 | 23 | Serial number of the sender's copy (the engine sends zeros) |
| 47 | 408 | Data, depending on the command |

The name box in the dialog accepts 16 characters.

## Commands

Offsets are from the start of the packet. Numbers are 4 bytes.

| No. | Meaning | Data |
|---|---|---|
| 0 | Which games are there? | none |
| 1 | I host a game | 47: flags, bit 0 open to join, bit 1 Firestorm |
| 2 | Who is in this game? | name field holds the game name |
| 3 | I am in it | 47: side, 51: colour, 55: checksum of the game name |
| 4 | I am in the chat | 47: unique number, 51: colour |
| 5 | Announce yourself | none |
| 6 | Let me join | see below |
| 7 | You may join | 47: side, 51: colour |
| 8 | You may not | 47: reason |
| 10 | I am leaving | none |
| 11 | Start | 47: max ahead in frames |
| 12 | Chat message | 47: text (112), 159: colour, 163: game name checksum |
| 15 | Loading progress | 47: percent |
| 16 | Send me the map | none |
| 17 | Map file information | 131: length (4), 135: file name (13), 148: digest (32) |
| 18 | File block | see below |
| 19 | Ready to go | none |
| 21 | File information received | none |
| 22 | Public options | 47: text (400), 447: colour, 451: game name checksum |
| 23 | Private options (guest to host) | as 22 |
| 24, 25, 26 | Map picture offered, accepted, asked for | none |
| 27 | Proposal to remove a player | 47: player to remove, 51: proposer |

The engine leaves the digest field of command 17 empty; the digest also travels in the options text. The **game name checksum** is the game name in upper case folded one character at a time: rotate the sum left by one, add the character.

### Join request (command 6)

| Offset | Field |
|---|---|
| 47 | Side |
| 51 | Colour wanted |
| 55 | Unused in this message (zero) |
| 59, 63 | Lowest and highest program version accepted |
| 67 | Checksum of the rules (RULES.INI, plus FIRESTRM.INI with Firestorm) |
| 71 | Checksum of the AI rules (AI.INI, plus AIFS.INI) |
| 75 | Checksum of the art file (ART.INI, plus ARTFS.INI) |
| 79 | Build number of the program |

The engine sends its own build number, so it and the original refuse each other unless it is told to play with the original.

Reasons for refusal (command 8):

| Value | Reason |
|---|---|
| 0 | Name already in use |
| 1 | Game full (8 players) |
| 2, 3 | Version too old, too new |
| 4 | Sent away by the host |
| 5 | Game disbanded |
| 6 | Rules, AI, art or build differ |
| 7 | Duplicate serial number |

The engine compares only names, the three checksums and build, and the player limit; it does not check versions or serial numbers.

### File block (command 18)

A block packet is 200 bytes.

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Command 18 |
| 4 | 2 | Block number, from 0 |
| 6 | 2 | Bytes used in this block |
| 8 | 192 | Data |

## Discovery

The list screen repeats three calls:

| Call | Interval |
|---|---|
| Which games are there | every 2 s (not while hosting) |
| Who is in the game being looked at | every 35 ticks |
| I am in the chat | every 83 ticks, while in no game |

A game not heard from for 5 seconds is dropped from the list, a chat user after 6 seconds (they are asked to announce themselves after 5). A game is named after its host.

A guest sends command 6 to the host; the host answers 7 or 8. The host gives the guest the wanted colour if free, otherwise the next free one of the 8. Any change in who is in the game, or in the options, takes back the guests' acceptance.

## The options text

The host's public options are one text string of comma-separated values, sent when they change (at most once a second) and about every 2 seconds anyway:

`unit count, tech level, credits, fog, bridge destruction, crates, redeployable construction yard, alliances, harvester truce, bases, capture the flag, seed, game speed, AI players, AI difficulty, short game, restricted engineers, game speed, map description, official map, map file length, map file name, map digest:`

Flags are 0 or 1 and game speed 0 is the fastest. After the colon follows `name,side,colour,` for each player. A guest accepts with the text `A1` and withdraws with `A0` as public options; `R<side>,<colour>` as private options asks the host for a change.

The original puts names and descriptions into this string unescaped, so a comma or colon in them breaks parsing. The engine removes those characters.

## Starting

The host can start when there are at least two players and all have accepted.

1. The host sends command 11. Max ahead is the channel's response time in ticks divided by 8, rounded up to a multiple of 3 frames, at least 6.
2. Each guest answers "ready to go" (19), or "send me the map" (16) if it does not have the map with that name and digest. The original waits about 10 seconds for these answers.
3. For guests who lack it, the host sends command 17, waits for acknowledgement (21), then sends the blocks.
4. All machines load and then enter the [frame-0 sync](Lockstep-orders-and-network-play#frame-scheduling).

The engine accepts a map of at most 8 MB and a map picture of at most 1 MB from another machine, and clamps out-of-range option values.

## Red Alert 2 and Yuri's Revenge

The reTS engine has a separate lobby for these games with its own option list, including a latency slack value. Its packet layout and compatibility with the original games are not yet confirmed.

## Not covered

- Modem, serial and the discontinued online service.
- Additions made by community extensions (such as beacons).
- The format of the map picture data.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
