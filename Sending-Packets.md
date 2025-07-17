
## Sending Packets

Each packet contains up to 256 bytes of data, in the form of:
  - Arduino String
  - null-terminated char array (C-string)
  - arbitrary binary data (byte array)
  - floats (4 bytes)

### Normal Encrypted Send

Send a single encrypted packet.

```cpp
String payload = "this is a test sentence up to and over 16 bytes in length";
sendLora((const uint8_t*)payload.c_str(), payload.length(), TYPE_TEXT);
```

### Delayed Send (Poll Send)

Send an encrypted packet after a delay.

```cpp
pollLora((const uint8_t*)payload.c_str(), payload.length(), TYPE_TEXT, 5000); // Delay 5000 ms
```

---

## Grouped Packet Storage

Packets can be grouped and sent later as bulk encrypted files to reduce transmission frequency.
everything includeing groups gets paddded to the nearest 16 for AES standards.

group settings  can be change depending on size requirements
maxFileSize applies only to the raw stored group files on the sender  
not to the final encrypted and transmitted LoRa packets, which will grow due to 
padding, metadata, and HMAC.

  Storage logic overview:

  Each entry stored to a group file follows this format:
    [2-byte length][1-byte type][N-byte raw payload]

  So, total entry size = 2 + 1 + N bytes

  Important considerations:
  - AES encryption works in 16-byte blocks.
  - Therefore, the raw payload is padded to the next multiple of 16 before encryption.
  - Final encrypted packet structure:
      - 8 bytes  : Sender ID
      - N bytes  : Encrypted payload (AES padded)
      - 8 bytes  : HMAC
    → Total size = 8 + padded(N) + 8 bytes

  Keep this in mind when designing how much data you store per group file,
  especially when you want to avoid splitting into multiple files due to size limits.


### Group Settings

| Setting            | Description                                         |
| ------------------ | --------------------------------------------------- |
| `maxFileSize`      | Max bytes allowed per group file                    |
| `groupLimit`       | Max total group files per prefix                    |
| `groupPrefixLimit` | Max unique group name prefixes (e.g., Grp1, Grp1.1) |

---

### Function Parameters

| Parameter Type    | Name     |
| ----------------- | -------- |
| `const uint8_t *` | data     |
| `size_t`          | length   |
| `enum DataType`   | dataType |
| `const char *`    | pathBase |

---

### Supported Data Types

| Data Type     |
| ------------- |
| `TYPE_TEXT`   |
| `TYPE_BYTES`  |
| `TYPE_FLOATS` |

---

### Example Group Configuration and Use

```cpp
GroupConfig groupConfig = {
    .maxFileSize = 80,
    .groupLimit = 4,
    .groupPrefixLimit = 2
};

const char* Group1 = "Grp1";

String groupOne = "this is a test sentence up to and over 16 bytes in length";
storePacket((const uint8_t*)groupOne.c_str(), groupOne.length(), TYPE_TEXT, Group1);

// When ready, send the stored group file
sendStoredGroupFile(Group1);
```

---

## Packet Format

```
[SenderID (8 bytes)] + [Encrypted Payload] + [HMAC (8 bytes)]
```

---

## Supported Data Types

| Data Type   |
|-------------|
| `TYPE_TEXT` |
| `TYPE_BYTES`|
| `TYPE_FLOATS`|
```