On end devices, it's essential to call sendJoinRequest() during setup.
This ensures the device can properly receive the join response and derive session keys for encryption.

If sendJoinRequest() is called too early, the join response might be missed due to the radio not being in receive mode. This can result in failed session negotiation and no encryption keys.

```cpp
// For end devices (transmitters)
Module module(LORA_CS, LORA_DIO1, LORA_RST, LORA_BUSY); // Pin configuration
SX1262 radioModule(&module);                            // Create SX1262 instance
PhysicalLayer* lora = &radioModule;                     // Set global radio pointer
float frequency_plan = 915.0;                           // Frequency (in MHz)

void setup() {
  // Mount SPIFFS to persist sessions across reboots
  if (!SPIFFS.begin(true)) {
    Serial.println("[ERROR] SPIFFS Mount Failed");
    while (true);
  }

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