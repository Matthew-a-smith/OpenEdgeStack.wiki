Welcome to the OpenEdgeStack wiki!

## Initialization (`begin`)

### Include Library

```cpp
#include <LoraWANLite.h>
#include <EndDevice.h>

#include <RadioLib.h>
#include <Wire.h>

#include <FS.h>
#include <SPIFFS.h>
```

### Setup Device
Initialize the library just like The Things Network.  
The following parameters are required:

- Frequency (e.g., 915.0 MHz)
- Device EUI (8 bytes)
- Application EUI (8 bytes)
- App Key (16 bytes)
- HMAC Key (16 bytes)

```cpp
// LoRa SX1262 pins for Heltec V3
#define LORA_CS     8
#define LORA_RST    12
#define LORA_BUSY   13
#define LORA_DIO1   14

Module module(LORA_CS, LORA_DIO1, LORA_RST, LORA_BUSY); // Pin configuration
SX1262 radioModule(&module); // Create SX1262 instance

PhysicalLayer* lora = &radioModule; // Set global radio pointer

float frequency_plan = 915.0; // Frequency (in MHz)
```
### Keys to use
You must create your own keys. The most important is the hmacKey, which should be kept secret.
appEUI and appKey are used once during join to derive appsKey and nwkSKey.

Your gateway does not need the gatewayEUI that is only for end devices if you want to send stuff directly to the endDevice from the gateway.

```cpp
// Device EUI (64-bit unique device ID)
uint8_t devEUI[8] = {
  0x4F, 0x65, 0x75, 0xC5, 0xF0, 0x31, 0x00, 0x00
};

// Application EUI (64-bit application ID)
uint8_t appEUI[8] = {
  0x10, 0x20, 0x30, 0x40, 0x50, 0x60, 0x70, 0x80
};

// Application root key (AES-128 encryption key)
uint8_t appKey[16] = {
  0x2A, 0xC3, 0x76, 0x13, 0xE4, 0x44, 0x26, 0x50,
  0x2B, 0x8D, 0x7E, 0xEE, 0xAB, 0xA9, 0x57, 0xCD
};

// Shared 16-byte static HMAC key for message integrity
const uint8_t hmacKey[16] = {
  0xAA, 0xBB, 0xCC, 0xDD, 0x11, 0x22, 0x33, 0x44,
  0x55, 0x66, 0x77, 0x88, 0x99, 0x00, 0xDE, 0xAD
};
```
---
### Setup functions

Device Roles

   - End Device: Sends a join request in setup().

   - Gateway: Listens and responds to join requests; does not send its own.

---

### Start reciveing on End Device
```cpp
void setup() {
  // Mount SPIFFS to persist sessions across reboots
  if (!SPIFFS.begin(true)) {
    Serial.println("[ERROR] SPIFFS Mount Failed");
    while (true);
  }

  // Start preferences for sessions  
  preferences.begin("lora", false);

  // Register the chosen radio module globally
  setRadioModule(&radioModule);  
  delay(1000);

  // Initialize the radio module
  int state = radioModule.begin(frequency_plan);
  if (state != RADIOLIB_ERR_NONE) {
    Serial.printf("[LoRa] Init FAILED: %d\n", state);
    while (true);
  }

  // Set flags and begin listening
  radioModule.setDio1Action(setFlags);
  radioModule.setPacketReceivedAction(setFlags);
  
  state = radioModule.startReceive();
  if (state != RADIOLIB_ERR_NONE) {
    Serial.printf("[LoRa] startReceive FAILED: %d\n", state);
    while (true);
  }
  // IMPORTANT: Send join request AfTER enabling receive mode
  int maxRetries = 3; //Number of retries
  int retryDelay = 3000; //Timeout per attempt in milliseconds
   sendJoinRequest(maxRetries, retryDelay);  // Wait for session handshake
}

```

---

### Start Receiving on gateway

```cpp
void setup() {
  // Mount SPIFFS to persist sessions across reboots
 if (!SPIFFS.begin(true)) {
    Serial.println("[ERROR] SPIFFS Mount Failed");
    while (true);  // prevent further operation
  }

  // Start preferences for sessions  
  preferences.begin("lora", false);
  
  Serial.begin(115200);
  delay(100);

  // Register the chosen radio module globally
  setRadioModule(&radioModule);  
  delay(1000);

  // Initialize the radio module
  Serial.println("[INFO] LoRa Init...");
  int state = radioModule.begin(frequency_plan);
  if (state != RADIOLIB_ERR_NONE) {
    Serial.printf("Radio init failed: %d\n", state);
    while (true);
  }
  // Set flags  
  radioModule.setDio1Action(setFlags);
  radioModule.setPacketReceivedAction(setFlags);
  
  // begin listening
  state = radioModule.startReceive();
  if (state != RADIOLIB_ERR_NONE) {
    Serial.printf("[LoRa] startReceive failed: %d\n", state);
    while (true);
  }
  Serial.println("[Setup] Setup complete.");

}

```
### Join Request not working
On end devices, it's essential to call sendJoinRequest() during setup.
This ensures the device can properly receive the join response and derive session keys for encryption.

If sendJoinRequest() is called too early, the join response might be missed due to the radio not being in receive mode. This can result in failed session negotiation and no encryption keys.

### Sessions are not saveing 
SPIFFS is required during setup before sending the join to save all of the session infomation.

You will also have to start preferances as well in order to for the check to works as it maps it to lookup in memory.

You can connect multiple end devices (e.g., sensors, nodes, etc.) to a single gateway — usually up to 8 or more depending on memory.

Each device must send a valid JoinRequest() first. Once accepted, the session keys are derived and stored separately using the unique 8-byte DevEUI of that device.

There’s no hardcoded limit to how many devices can join. The only constraints are the available RAM (for runtime session storage) and flash space (if persisting sessions across reboots).

---

### Sending Packets

Each packet contains up to 256 bytes of data, in the form of:
  - Arduino String
  - null-terminated char array (C-string)
  - arbitrary binary data (byte array)
  - floats (4 bytes)

## Normal Encrypted Send

Send a single encrypted packet.

```cpp
String payload = "this is a test sentence up to and over 16 bytes in length";
sendLora((const uint8_t*)payload.c_str(), payload.length(), TYPE_TEXT);
```

## Delayed Send (Poll Send)

Send an encrypted packet after a delay.

```cpp
pollLora((const uint8_t*)payload.c_str(), payload.length(), TYPE_TEXT, 5000); // Delay 5000 ms
```

---

## Grouped Packet Storage

Grouped data is stored and encrypted using AES-CTR. Since CTR mode doesn't require padding, data is stored with its actual length.

group settings  can be change depending on size requirements
maxFileSize applies only to the raw stored group files on the sender  
not to the final encrypted and transmitted LoRa packets, which will grow due to 
padding, metadata, and HMAC.

  Storage logic overview:

  Each entry stored to a group file follows this format:
    [2-byte length][1-byte type][N-byte raw payload]

  So, total entry size = 2 + 1 + N bytes

  Keep this in mind when designing how much data you store per group file,
  especially when you want to avoid splitting into multiple files due to size limits.


## Group Settings

| Setting            | Description                                         |
| ------------------ | --------------------------------------------------- |
| `maxFileSize`      | Max bytes allowed per group file                    |
| `groupLimit`       | Max total group files per prefix                    |
| `groupPrefixLimit` | Max unique group name prefixes (e.g., Grp1, Grp1.1) |

---

## Function Parameters

| Parameter Type    | Name     |
| ----------------- | -------- |
| `const uint8_t *` | data     |
| `size_t`          | length   |
| `enum DataType`   | dataType |
| `const char *`    | pathBase |

---

## Supported Data Types

| Data Type     |
| ------------- |
| `TYPE_TEXT`   |
| `TYPE_BYTES`  |
| `TYPE_FLOATS` |

---

## Example Group Configuration and Use

```cpp
/*
    Group1 
    Stores 57 raw bytes to /Grp1_0.bin as the raw payload.
    1 byte type + 57 raw bytes = 58 byte payload size
    58 bytes + 2 byte length = 60 byte file size

    - 8 bytes sender ID
    - 16 bytes nonce
    - 58 bytes encrypted payload
    - 8 bytes HMAC
  
    Total size = 8 + 16 + 58 + 8 = 90 bytes   
*/

GroupConfig groupConfig = {
    .maxFileSize = 80,
    .groupLimit = 4,
    .groupPrefixLimit = 2
};

const char* Group1 = "Grp1";

String groupOne = "this is a test sentence up to and over 16 bytes in length";
storePacket((const uint8_t*)groupOne.c_str(), groupOne.length(), TYPE_TEXT, Group1);

// When ready
sendStoredGroupFile(Group1);
```
---

### Session management
LoRa device sessions are tracked using a combination of in-memory (std::map) and non-volatile flash (Preferences) storage.
  SessionInfo Structure

  ```cpp 
  struct SessionInfo {
    uint32_t devAddr;           // Device address
    uint8_t devEUI[8];          // Device EUI (64-bit)
    uint8_t appSKey[16];        // Application session key
    uint8_t nwkSKey[16];        // Network session key
    uint8_t joinNonce[3];       // Server join nonce
    uint8_t netID[3];           // Network ID
    uint8_t devNonce[2];        // Device-generated join nonce
};
  ```

## In-Memory Cache
All sessions are cached at runtime using

```cpp
std::map<String, SessionInfo> sessionMap;
```
The key is a string-encoded DevEUI (encodeDevEUI() or devEUIToString()).

## Flash Storage
Session state is persisted using the ESP32 Preferences API:

    Stored under the "lora" namespace.

    Keys are devEUI.substring(0, 8) for compactness.

    Data is encrypted before writing.

## Naming Conventions

| Term         | Meaning                              |
| ------------ | ------------------------------------ |
| `devEUI`     | 64-bit unique device ID              |
| `devAddr`    | 32-bit address assigned on join      |
| `joinNonce`  | Server-side nonce (3 bytes)          |
| `devNonce`   | Client nonce (2 bytes) used for join |
| `appSKey`    | App layer session key (16B)          |
| `nwkSKey`    | Network session key (16B)            |
| `sessionMap` | In-RAM session cache                 |

## Session Lifecycle

**1) Join Request sent**

**2) Session keys derived using deriveSessionKey(...)**

**3) Session stored in memory + NVS via storeSessionFor(...)**

**4) Lookup for later packets via getSessionFor(...)**

**5) Verified using verifySession(...) and verifyHmac(...)**

**6) Flushed if needed with flushSessionFor(...) or flushAllSessions()**

## Key API

| Function                | Description                               |
| ----------------------- | ----------------------------------------- |
| `deriveSessionKey(...)` | Generates App/Nwk SKey from join data     |
| `storeSessionFor(...)`  | Stores a session to RAM + NVS             |
| `getSessionFor(...)`    | Retrieves a session from RAM or flash     |
| `flushSessionFor(...)`  | Deletes session from both RAM and NVS     |
| `verifySession(...)`    | Validates session presence                |
| `verifyHmac(...)`       | Confirms packet integrity via session key |
| `flushAllSessions()`    | Clears all sessions permanently           |
