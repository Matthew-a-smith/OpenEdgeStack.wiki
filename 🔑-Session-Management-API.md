## Overview

This module handles cryptographic session lifecycle: deriving keys, persisting sessions, and validating identities using SessionInfo structs, stored both in memory and non-volatile storage (Preferences).

### deriveSessionKey

```cpp
deriveSessionKey(outKey, keyType, appKey, joinNonce, netID, devNonce)
```
Derives a LoRaWAN session key (NwkSKey or AppSKey) using AES-CMAC-like construction.

Parameters:

   *  outKey – 16-byte output buffer
   *  keyType – 0x01 for NwkSKey, 0x02 for AppSKey
   *  appKey – 16-byte root key (same for both)
   *  joinNonce, netID, devNonce – 3B, 3B, and 2B respectively

### saveSessionToNVS

```cpp
saveSessionToNVS(devEUI, session)
```

Saves a session to ESP32's non-volatile storage (Preferences).

Example:

```cpp
saveSessionToNVS("AABBCCDDEEFF1122", session);
```
### loadSessionFromNVS

```cpp
loadSessionFromNVS(devEUI, session)
```

Loads a session from NVS into memory.

Returns true if found and loaded successfully.

## storeSessionFor

```cpp
storeSessionFor(devEUI, session)
```

Stores a session in an in-memory map (std::map<String, SessionInfo>).

### getSessionFor

```cpp
getSessionFor(devEUI, session)
```

Retrieves session from memory (does not load from disk). Returns true if found.

### sessionExists

```cpp
sessionExists(devEUI);
```
Checks if a session exists in memory.

### verifySession

```cpp
verifySession(srcID, session);
```

Checks whether a session is valid. Returns a SessionStatus enum:

   *  SESSION_OK
   *  SESSION_NOT_FOUND
   *  SESSION_INVALID_HMAC
   *  SESSION_EXPIRED
   *  SESSION_CORRUPTED

### verifyHmac

```cpp
verifyHmac(buffer, length, receivedHMAC);
```
Validates a session’s authenticity via HMAC integrity check.

Returns a SessionStatus

### flushSessionFor

```cpp
flushSessionFor(devEUI);
```

Removes both the in-memory and NVS-stored session for a device.

### flushSessionFor
```cpp
flushSessionFor();
```
Wipes all sessions from memory and NVS. Use with caution.

SessionInfo Structure

```cpp
struct SessionInfo {
    uint32_t devAddr;        // 4-byte device address
    uint8_t devEUI[8];       // 8-byte device EUI
    uint8_t appSKey[16];     // 16-byte application session key
    uint8_t nwkSKey[16];     // 16-byte network session key
    uint8_t joinNonce[3];    // 3-byte JoinNonce
    uint8_t netID[3];        // 3-byte network ID
    uint8_t devNonce[2];     // 2-byte device nonce
};
```

## Utility Functions

```cpp
// Converts raw bytes to a hex string.
String bytesToHex(data, len);

// Encodes the device's DevEUI (8 bytes) into a readable string.
String encodeDevEUI();

// Converts a byte array to string format (usually 8-byte DevEUI).
String devEUIToString(id, len = 8);

// Returns the new length after trimming trailing 0x00 bytes.
size_t trimTrailingZeros(data, len);
```