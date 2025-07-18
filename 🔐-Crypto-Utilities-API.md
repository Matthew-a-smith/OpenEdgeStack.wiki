## Overview

These utility functions support encryption, decryption, session encoding, and message authentication (HMAC/MIC) for secure LoRa packet communication.

### encryptAndPackage

```cpp
encryptAndPackage(payloadData, payloadLen, session, finalLen, Sender);
```
Encrypts a payload and packages it with sender ID, nonce, and HMAC.

Parameters:

   *  payloadData – plaintext payload
   *  payloadLen – length of data
   *  session – active SessionInfo (holds session keys, counters, etc.)
   *  finalLen – output variable (set to final encrypted packet length)
   *  Sender – 8-byte sender device EUI

Returns: pointer to dynamically allocated packet buffer.

### decryptPayload

```cpp
decryptPayload(appSKey, nonce, encryptedPayload, length, output);
```

Decrypts a CTR-encrypted payload using the session key and nonce.

Parameters:

   *  appSKey – 16-byte AES encryption key
   *  nonce – nonce used during encryption (CTR mode)
   *  encryptedPayload – ciphertext buffer
   *  length – must be a multiple of 16 bytes
   *  output – output buffer for decrypted data

### computeHMAC_SHA256

```cpp
computeHMAC_SHA256(key, keyLen, msg, msgLen, out);
```
Computes a full HMAC-SHA256 digest.

Parameters:

    * key – secret HMAC key (typically session key)
    * keyLen – key length (16 bytes)
    * msg – input data to authenticate
    * msgLen – length of the message
    * out – 32-byte output buffer (SHA256 result)

### verifyHMAC

```cpp
verifyHMAC(buffer, length, receivedHMAC);
```
Verifies the first 8 bytes of a computed HMAC against a received one.

Parameters:

   *  buffer – full message including sender ID + encrypted data
   *  length – length of the full message before appending the HMAC
   *  receivedHMAC – pointer to 8-byte HMAC attached at end

Returns: true if HMAC matches, otherwise false.

### verifyMIC

```cpp
verifyMIC(buffer, length, receivedHMAC);
```
Same as verifyHMAC() — used for join checks.

### aes128_encrypt_block

```cpp
aes128_encrypt_block(key, input, output)
```
Encrypts a single 16-byte block using AES-128 in ECB mode.

### aes128_decrypt_block

```cpp
aes128_decrypt_block(key, input, output)
```
Decrypts a single 16-byte block using AES-128 in ECB mode.

### encryptSession

```cpp
encryptSession(session, out)
```
Serializes and encrypts a session struct using a known session key.

   *  session – the SessionInfo to store
   *  out – destination buffer (typically 32 bytes)

### decryptSession

```cpp
decryptSession(in, session)
```
Decrypts and parses a serialized session struct.

   * in – buffer of encrypted session data
   *  session – reference to output session struct

### aes128_encrypt_ctr

```cpp
aes128_encrypt_ctr(key, nonce, input, length, output);
```
Encrypts or decrypts using AES-128 in CTR mode.

CTR mode is symmetric — same function works for both encryption and decryption.

Parameters:

   *  key – 16-byte session key
   *  nonce – unique nonce (16 bytes)
   *  input – data to encrypt/decrypt
   *  length – total length
   *  output – destination buffer