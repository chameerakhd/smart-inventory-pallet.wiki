# Firmware Design

## File Structure
The firmware is organized into modular components for maintainability and clarity.

## Logic Flow
1. Initialize sensors & WiFi
2. Continuously read weight (filtered)
3. Detect crate add/remove events
4. Send data to backend via MQTT/HTTP
5. Update OLED display with current status

## Libraries Used

### Core Libraries
- **`Arduino.h`** → Standard Arduino core functions (setup, loop, Serial, etc.)
- **`HX711.h`** → Interface with the HX711 ADC for the load cell
- **`Preferences.h`** → Store calibration factor in ESP32 flash (non-volatile memory)

### Display & Communication Libraries
- **`Wire.h`** → I2C communication (used by OLED display)
- **`Adafruit_GFX.h`** → Graphics library foundation for OLED display
- **`Adafruit_SSD1306.h`** → OLED display driver for status visualization

### Networking Libraries
- **`WiFi.h`** → Connect ESP32 to WiFi network
- **`PubSubClient.h`** → MQTT client for publishing/subscribing to topics
- **`ArduinoJson.h`** → Create structured JSON payloads for MQTT/HTTP communication

## Sample Code Snippet
```cpp
#include <Arduino.h>
#include <HX711.h>
#include <Preferences.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>

// Weight detection and transmission logic
if (abs(newWeight - oldWeight) > threshold) {
   sendToMQTT(newWeight);
   updateDisplay(newWeight);
   oldWeight = newWeight;
}
```

## Key Features
- **Non-volatile storage** for calibration data using Preferences
- **OLED display** for real-time weight and status monitoring  
- **MQTT communication** for reliable data transmission
- **JSON payloads** for structured data exchange
- **Filtered weight readings** to reduce noise and false triggers