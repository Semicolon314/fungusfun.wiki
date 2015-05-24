# Network Protocol

This page documents the packets sent between server and client. All packets are simple JSON objects. The network manager on the server and client take care of encoding, decoding, and compression.

Every packet always has a `type` field. The packet descriptions in this file are organized by `type`.

# List of packets
## requestname
Sent from client to server. Asks to be identified as `name`. `name` should be between 3 and 20 characters. Server replies with [validatename](##validatename).

## validatename
Send from server to client. Response to [requestname](##requestname). `valid` is a boolean, indicating whether or not the name is accepted. If `valid` is False, `reason` indicates why the name was rejected.

`reason` is currently one of ["regex", "inuse"].

## joingame
Sent from client to server. A temporary packet used to join the single game on the server. No fields.

## setmap
Sent from server to client. `map` is the serialized map object.

## inputupdates
Sent from client to server. `updates` is a list of objects of the form `{tick: #, inputs, []}`. `tick` is the client tick for those inputs, and `inputs` is a list of inputs for that tick. The objects should be sorted by `tick` such that the smallest `tick` is first.

## gameupdates
Sent from server to client. Contains updates about the current game state. `updateTick` is tick on the client that the update is for (the tick of the last action received by the server from the client for that tick). `playerUpdates` is a list of serialized player objects.