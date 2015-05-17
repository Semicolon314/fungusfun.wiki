# Network Protocol

This page documents the packets sent between server and client. All packets are simple JSON objects. The network manager on the server and client take care of encoding, decoding, and compression.

Every packet always has a `type` field. The packet descriptions in this file are organized by `type`.

# List of packets
## requestname
Sent from client to server. Asks to be identified as `name`. `name` should be between 3 and 20 characters. Server replies with [validatename](##validatename).

## validatename
Send from server to client. Response to [requestname](##requestname). `valid` is a boolean, indicating whether or not the name is accepted. If `valid` is False, `reason` indicates why the name was rejected.

`reason` is currently one of ["length", "chartype", "inuse"].