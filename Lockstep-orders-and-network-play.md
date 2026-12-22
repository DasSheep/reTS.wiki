*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (the simulation is compared with the original frame by frame on recorded games; this page's details have not each been compared separately). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

A network game is lockstep: every machine runs the whole simulation and sends only the players' orders. An order is carried out some frames after it is given, on the same frame on every machine, and no machine runs ahead of the others far enough to miss one. This page covers the order list, frame scheduling, packet layouts, pacing, timeouts and desync handling. Finding and setting up a game is in [LAN lobby protocol](LAN-lobby-protocol); the checksum is in [Sync checksum](Multiplayer-sync-checksum).

## Orders

Everything a player does that changes the game (move, attack, build, sell, ally, change speed) becomes an order: a type, a frame, a house and a short data block. New orders go into an outgoing list of 64 entries; when it is full, a further order is lost. They then move to a list of orders to be carried out, 64 times as large.

In a campaign or skirmish game the outgoing list moves over and is carried out in the same frame. In a network game it is sent first.

Carrying out goes house by house in house order (human and player-controlled houses), and within a house in list order. Exit, options and page orders act only on the machine of the player who gave them, except that another player's exit removes that player. Object numbers in an order are looked up only when it is carried out, so every machine resolves them against the same state. An order for an object that no longer exists does nothing.

## Frame scheduling

Two values govern timing:

| Value | Meaning | Start value in a LAN game |
|---|---|---|
| Send rate | Orders are sent every this many frames | 3 |
| Max ahead | How many frames ahead orders are dated | from the lobby's measured response time, at least 6 |

Orders are sent on frames that are a multiple of the send rate. They are dated:

`frame = ceil((current frame + max ahead) / send rate) * send rate`

Each network frame runs like this:

1. The game logic runs, then the state checksum is taken.
2. On a sending frame, the machine sends its new orders.
3. It waits until it may continue: for every other player, the number of orders received is at least the number that player says they sent, **and** the current frame is less than the oldest frame reported by any player plus max ahead.
4. Due orders are carried out.

The second rule exists because the heartbeat and the orders travel separately: a player's frame number can arrive while some of their orders are still missing, so each packet carries a running count of orders sent.

At frame 0 each machine sends a "frame sync" packet carrying a checksum of the scenario, waits for one from every other machine, and ends the frame without carrying out orders. A different scenario checksum ends the game. Checksums of the game state are compared only from frame 256 on.

An order (other than the heartbeat) whose frame has already passed is fatal: the original reports that a packet arrived too late and ends the game.

## Packet layers

All integers are little-endian. A datagram is built like this:

| Layer | Size | Content |
|---|---|---|
| Datagram checksum | 4 | Over everything that follows |
| Connection header | 7 | Magic, code, packet number |
| Packet head | 17 | The heartbeat or frame sync record |
| Orders | 0 and up | Packed orders |

The head plus orders of one packet is at most 506 bytes; further orders go in further packets.

**Datagram checksum.** Read the rest of the datagram as 32-bit words (a last partial word is padded with zeros). Starting from 0, for each word: rotate the sum left by one bit, then add the word. A datagram with a wrong checksum is thrown away.

**Connection header**

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Magic number, `0xAA02` for Tiberian Sun |
| 2 | 1 | 0 data that must be acknowledged, 1 data that need not be, 2 acknowledgement |
| 3 | 4 | Packet number |

**Packet head** (offsets from the end of the connection header)

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Type: 27 heartbeat (frame info), 24 frame sync |
| 1 | 4 | Frame on which the packet's orders are carried out |
| 5 | 1 | "Carried out" flag, sent as 0 |
| 6 | 4 | House number of the sender |
| 10 | 4 | Checksum: game state (heartbeat) or scenario (frame sync) |
| 14 | 2 | Orders sent by this player so far, including this packet's (16 bits, wraps) |
| 16 | 1 | Max ahead used by the sender |

The sender's current frame is the frame field minus the max ahead byte. A frame sync packet carries no orders.

**Packed orders** follow the head of a heartbeat. Each is one type byte and then that type's data. Move-and-attack orders (type 4) are run-length packed: type byte, a count byte, one full 28-byte data block, then 8 bytes (the ordered object only) for each further object. Consecutive orders are merged when mission, target and destination are the same.

## Order types and data

| No. | Order | Data bytes |
|---|---|---|
| 0 | Empty | 0 |
| 1, 2 | Power on, power off | 8: object |
| 3 | Ally or break alliance | 4: house |
| 4 | Move, attack and other missions | 28 |
| 5 | The same with formation speed | 36 |
| 6, 7 | Idle, scatter | 8: object |
| 8 | Surrender | 0 |
| 9 | Deploy | 8: object |
| 10 | Place a finished building or unit | 8: object kind, cell |
| 11 | Open options | 0 |
| 12 | Game speed (0 to 6) | 4 |
| 13, 14, 15 | Start, suspend, abandon production | 8: type kind, type number |
| 16 | Toggle primary factory | 8: object |
| 17 | Fire a superweapon | 8: superweapon number, cell |
| 18 | Exit | 0 |
| 19 | Flash an animation | 16 |
| 20, 21 | Repair, sell | 8: object |
| 22 | Sell a wall | 4: cell |
| 23 | Special game options | 4 |
| 24 | Frame sync (packet head only) | |
| 25 | Message | 0 |
| 26 | Set max ahead | 1 |
| 27 | Heartbeat (packet head only) | |
| 28 | Save game | 0 |
| 29 | Set an object's archived target | 16: object, target |
| 30 | Add player | variable |
| 31 | New timing | 5: frame rate (2), max ahead (2), send rate (1) |
| 32 | Processing time | 2: milliseconds per frame |
| 33 | Page a player | 0 |
| 34 | Remove player | 4: house |
| 35 | Latency slack (0 to 3) | 4 |

A **cell** field is two signed 16-bit values, x then y. An **object or target** is 8 bytes: a 4-byte kind (0 nothing, 11 a map cell, 52 a game object) and a 4-byte value (for a cell `x + 1000 * y`, for an object its unique number). The type-4 data is: object (8), mission number (4), target (8), destination (8). Type 5 adds a speed class (4) and a maximum speed (4). Production type kinds are 3 aircraft, 7 building, 16 infantry, 40 vehicle.

The reTS engine sends types 4 and 5 data without applying the formation speeds, and does not carry out special options or save game.

## Acknowledgement and resending

Orders travel in packets that must be acknowledged; a heartbeat with no orders need not be. Acknowledged packets are read strictly in their number order, and are resent until the other side answers. Each player's connection has queues of 32 packets.

Times are counted in ticks of 1/60 second. The response time is the mean time from first sending a packet to its acknowledgement, a plain average for the first 256 samples and a sliding one after that.

The original drops a new packet when a send queue is full, even one that needs an answer. The reTS engine drops only packets that need no answer, once the queue is nearly full. The engine also starts with a resend delay of 2 ticks until the first processing time order; the original sets at least 30 ticks when the lobby hands over to the game.

## Pacing

Every 128 frames each machine issues a processing time order: its average milliseconds per frame since the last one. It also sets its resend delay to the slack time below plus 10 ticks.

The **latency slack** setting (0 to 3) scales the measured response time: by 1, 1.5, 2 or 3. The original sets the slack to 0 when a LAN game starts; the engine starts at 1 and does not do this yet.

Every 256 frames the first human player's machine issues a timing order, once it has sent at least 5 orders and heard from everyone:

1. Wanted frame rate from the game speed setting: 0 gives 60, 1 gives 45, any other value `s` gives `60 / s`.
2. Frame rate = the lower of that and `1000 / slowest milliseconds per frame` (60 if the slowest is 0), at least 1.
3. `ahead = send rate + slack time * frame rate / 120`
4. Add 0, 10, 20 or 30 frames for slack setting 0 to 3 (nothing if the response time is 0), then round as `floor((ahead + add - 1) / send rate) * send rate`.
5. Keep it at least `3 * send rate` and at most `send rate * floor((send rate + 249) / send rate)`.
6. With fog of war on, add 10. Each receiver subtracts it again, so the value in force does not include it.

The send rate stays at 3 on a LAN. When max ahead or send rate grows, orders already dated between the current frame and the new horizon are moved to that horizon, so none arrives too late.

**Example.** Response time 20 ticks, slack 0, 30 frames per second: `ahead = 3 + 20 * 30 / 120 = 8`, then `floor(7 / 3) * 3 = 6`, raised to the minimum 9.

## Waiting, timeouts and leaving

While waiting, a machine sends a frame sync packet once a second (60 ticks).

| Situation | Reconnect window after | Give up after |
|---|---|---|
| Waiting at the start | 15 s | 40 s |
| Waiting during play | the larger of 7 s and 3 response times | 40 s |

At the start, giving up ends the game with "not responding". During play it drops the player who is furthest behind and continues. While the reconnect window is open, players can vote to remove someone; a player is removed when all other players have voted for it.

A player who **leaves** hands the house to the computer on the frame their exit order is carried out. For a player who is **dropped**, the remaining machines issue a remove-player order, which does the same on an agreed frame. The takeover abandons the house's production with a refund and, if it has a construction yard, adopts its standing buildings into a computer base plan.

## Desync

A received heartbeat whose checksum differs from the local one for the same frame means the games have diverged. The original asks the player whether to continue or stop. Continuing drops the connections to all others and plays on alone with computer opponents. The engine does the same.

## Red Alert 2 and Yuri's Revenge

The reTS engine has its own order, packet and lobby code for these games and shares the connection design. It adds a latency slack value to the lobby options and lets each machine's orders follow the same lockstep rules. Packet details, order layouts and pacing for these games are not yet confirmed against the original.

## Not covered

- Play over modem, serial cable or the discontinued online service.
- The chat message path.
- Recording and playback: see [Saved games and recordings](Saved-games-and-recordings).

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
