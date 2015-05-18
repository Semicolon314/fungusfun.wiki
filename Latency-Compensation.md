# Latency Compensation

A tick is 1/60th of a second. The client or server frame rate may vary, but they should both update the game approximately 60 times a second.

The server provides information about the other players by sending their positions and current inputs in each packet. It can also provide corrections to the player's own state.

The client assumes that its own state is accurate unless corrected, in which case it rewinds to the corrected tick, makes the correction, and reapplies the inputs that have occurred since then. It does a similar rewinding procedure for opponents: to extrapolate the opponent's positions until the next server packet, the client can assume that the inputs remain the same and it can simulate ticks since then.

## Client process at each tick
1. Check which inputs are applied ("right arrow continued hold", "item use")
2. Apply a tick using current inputs for own inputs and last received inputs for opponents
3. Package up current inputs/state/tick#, ready to be sent to server
4. If enough input/state/tick# packages have been stored, send them all off to the server (number required is configurable)

## Server process at each server-tick
Server-ticks happen less than 60 times per second. The exact frequency is configurable.

1. Determine how many ticks have happened since the last server-tick
2. For each tick, apply client inputs if available and run tick.
3. Send update packet to each client (optimize to only update if the client was wrong about something)

If the server sees that a client has not yet sent input packets for a specific tick that it thinks it is time to apply, it should assume that it is running too fast (or that it is too far ahead of clients) and simply pause for a tick, letting the clients catch up. In this way, the server will align itself to the laggiest player. The other players may simply see themselves move back a frame or two.

Similarly, if the server has input for all players for a tick that it thinks it shouldn't apply yet, it may decide to apply an extra tick. Clients probably won't even notice this (in fact, they may notice themselves becoming more laggy if 

## Client process when receiving update packet
1. Determine how many ticks ago the update is for; rewind that many ticks, remembering own inputs
2. Set own state, opponents' states, and opponents' inputs to values specified in packet; if not mentioned, leave as is
3. Reapply the ticks that were rewound

If the update is for many ticks ago, the client should assume that it is too far ahead of the server and should not reapply all the ticks.

## Dealing with items and other non-player objects
When an item (or other object) first appears, its state will be included in the update packet. After that point, the client is trusted to be able to simulate it accurately (since it has no inputs, it should be deterministic). In any case, if something strange happens to a player as a result of incorrect item knowledge, it will be corrected in a player update.

The server may periodically update the client on long-living objects such as mines.