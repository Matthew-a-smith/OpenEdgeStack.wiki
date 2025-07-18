### Overview

The End Device communicates with the Gateway over LoRa using encrypted and authenticated packets. This section documents all available functions and expected behaviors for device-side interactions.

## storePacket

```cpp
storePacket(data, length, dataType, pathBase);
```
Stores a payload into SPIFFS under a group file.

Parameters:

   *  data – pointer to binary payload

   *  length – number of bytes

   *  dataType – type of payload (e.g., TYPE_TEXT, TYPE_FLOATS)

   *  pathBase – prefix string for file (e.g., "Grp1")

Usage:
Used to log or group collected data prior to batch transmission.

## listenForIncoming

```cpp
listenForIncoming();
```
Continuously listens for and processes LoRa packets.

Behavior:

   *  Checks for JoinAccept, ACKs, or normal packets

   *  Routes packet through handlePacket() internally

## sendJoinRequest

```cpp
sendJoinRequest(maxRetries, retryDelay);
```
Initiates the LoRaWAN-style OTAA Join flow.

Parameters:

   *  maxRetries – number of retries before failure

   *  retryDelay – milliseconds between retries

Behavior:

   *  Sends a JoinRequest including DevEUI, AppEUI, DevNonce

   *  Awaits and decrypts a JoinAccept

   *  Derives session keys and stores them

## pollLora

```cpp
pollLora(payloadData, payloadLen, dataType, preDelayMillis);
```

Sends an encrypted request expecting a response (ACK or data).

Parameters:

   *  payloadData – raw data to send

   *  payloadLen – size in bytes

   *  dataType – how the data should be interpreted (text, bytes, etc.)

   *  preDelayMillis – optional delay before transmit

Behavior:

   *  Encrypts payload and sends it using session keys

   *  Appends nonce + HMAC

   *  Waits for response packet if applicable

## sendStoredGroupFile

```cpp
sendStoredGroupFile(pathBase);
```

Sends one or two stored group files over LoRa.

Parameters:

   *  pathBase – base filename, like "Grp1" or "BatchA"

Behavior:

   *  Opens the group file(s)

   *  Sends each payload with encryption and ACK expectation

   *  Optionally deletes files on success

## sendLora

```cpp
sendLora(payloadData, payloadLen, dataType);
```

Encrypts and sends a data payload over LoRa.

Parameters:

   *  payloadData – data to transmit

   *  payloadLen – size in bytes

   *  dataType – type specifier byte (text, bytes, float, etc.)

Behavior:

   *  Prepends a dataType byte

   *  Encrypts using session AppSKey

   *  Appends nonce and HMAC

   *  Sends using sender()

## handlePacket

```cpp
handlePacket(buffer, length);
```

Processes a received packet on the device side.

Parameters:

   *  buffer – raw received packet

   *  length – length of the packet

Behavior:

   *  Verifies HMAC and decrypts

   *  Checks session validity

   *  Decodes payload type and prints output

## Globals

```cpp
extern String globalReply;
extern GroupConfig groupConfig;
extern uint8_t gatewayEUI[8];
```
* **globalReply:** stores last gateway message (for printing or diagnostics)

* ***groupConfig:** config struct for group file management

* **gatewayEUI:** the known gateway's DevEUI