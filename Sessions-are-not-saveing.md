## Sessions are not saveing 
SPIFFS is required during setup before sending the join to save all of the session infomation.
You can connect multiple end devices (e.g., sensors, nodes, etc.) to a single gateway — usually up to 8 or more depending on memory.

Each device must send a valid JoinRequest() first. Once accepted, the session keys are derived and stored separately using the unique 8-byte DevEUI of that device.

There’s no hardcoded limit to how many devices can join. The only constraints are the available RAM (for runtime session storage) and flash space (if persisting sessions across reboots).


```cpp
                         
#include <Preferences.h>

#include <FS.h>
#include <SPIFFS.h>

void setup() {
  // Mount SPIFFS to persist sessions across reboots
  if (!SPIFFS.begin(true)) {
    Serial.println("[ERROR] SPIFFS Mount Failed");
    while (true);
  }
```
