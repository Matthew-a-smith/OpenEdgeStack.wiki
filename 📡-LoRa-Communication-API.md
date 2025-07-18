## Overview

This API handles the basic LoRa uplink/downlink flow for secure device communication using session keys and HMAC authentication. 

Functions are grouped into:

* Join Handling
* Data Reception
* Data Acknowledgment

## Join Handling

### handleJoinRequest

```cpp
handleJoinRequest(buffer, len);
```
Handles a raw 22-byte JoinRequest packet.

Input:

   * buffer (22 bytes): [DevEUI (8)] [AppEUI (8)] [DevNonce (2)] [MIC (4)]

Behavior:

   * Validates MIC
   * Derives AppSKey and NwkSKey using the AppKey
   * Assigns DevAddr, JoinNonce, and stores the session
   * Sends back a 16-byte encrypted JoinAccept

Output:

 [DevAddr (4)] [JoinNonce (3)] [NetID (3)] [DevNonce (2)] encrypted with AppKey

### handleJoinIfNeeded

```cpp
handleJoinIfNeeded(buffer, len);
```
Wraps handleJoinRequest() with session existence check.

Behavior:

  *  Checks if session already exists via DevEUI

  *  Flushes old session if needed

  *  Calls handleJoinRequest() otherwise

## Data Reception

### handleLoRaPacket

```cpp
handleLoRaPacket(buffer, length);
```
Handles a normal LoRa packet.

Packet Format:

Offset | Field         | Notes
-------|---------------|--------------------------------
0–7    | srcID         | Sender DevEUI
8–23   | nonce         | AES nonce for CTR mode
24–N   | Encrypted Data
N–end  | HMAC (8 bytes)

Behavior:

   *  Verifies HMAC-SHA256

   *  Decrypts payload using AppSKey

   *  Extracts type: TYPE_TEXT, TYPE_FLOATS, TYPE_BYTES

   *  Prints and parses based on type

### sendDataAck

```cpp
sendDataAck(srcID, SenderID);
```
Sends an encrypted ACK response back to sender.

Input:

  *  srcID (String): Device EUI as hex

  *  SenderID (uint8_t[8]): Sender ID for session lookup

Behavior:

  *  Encrypts "ACK:" using AppSKey

  *  Packages with senderID and HMAC

  *  Sends the packet back over LoRa

### Recive

```cpp
Recive();
```
Main receive loop function. Call periodically.

Behavior:

  *  Reads incoming packet via RadioLib

  *  Checks packet type

      *  length == 22: JoinRequest → handleJoinIfNeeded()

      *  else: Normal data → handleLoRaPacket()

      *  Restarts LoRa receive