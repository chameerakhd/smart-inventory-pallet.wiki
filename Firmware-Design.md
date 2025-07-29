# Firmware Design

## File Structure

## Logic Flow
1. Initialize sensors & WiFi
2. Continuously read weight (filtered)
3. Detect crate add/remove events
4. Send data to backend via HTTP

## Libraries Used
- `HX711.h`
- `WiFi.h`
- `HTTPClient.h`
- `Adafruit_SSD1306.h`
- `ArduinoJson.h`

## Sample Code Snippet
```cpp
if (abs(newWeight - oldWeight) > threshold) {
   sendToServer(newWeight);
   oldWeight = newWeight;
}

