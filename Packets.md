Online games developed by TQ Digital Entertainment employ a custom binary protocol containing a packet header and footer. Packets are written to the binary protocol using custom packet encoding rules that change between versions of the client. This section outlines those changes and documents packet structures across patches.

## Header

The table below defines TQ's packet header. The header is written to all packets first and contains the size of the packet (aka. the packet length minus the size of the footer) and the packet type (a constant identifier for handling the packet on the client and server).

| Offset | Type | Description | Example |
|--------|------|-------------|---------|
| 0 | UInt16 | Packet Size | 60 |
| 2 | UInt16 | Packet Type | 1001 |

## Footer

The packet footer in Conquer Online was added in patch 5018. The footer contains an 8-byte string identifying the sender of the packet. If the client sent the packet, the footer would be "TQClient"; else, it would be "TQServer".

## Types

The navigation menu below links packet type identifiers to packet definitions.

| Type | Name | Abstract |
| ---- | ---- | -------- |
| 1001 | [MsgRegister](Packets/MsgRegister) | New character creation |
| 1004 | [MsgTalk](Packets/MsgTalk) | Chat messages and system messages |