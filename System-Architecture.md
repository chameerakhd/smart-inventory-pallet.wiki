# System Architecture

This section outlines the high-level system design and data flow.

## Block Diagram
![System Architecture Diagram](https://your-image-link-here.com)

## Main Components
- **ESP32**: Reads weight data from load cell via HX711 and sends to backend
- **Load Cell**: Measures the weight on the pallet
- **HX711**: Amplifies the signal from the load cell
- **SaaS Backend**: Receives and processes stock updates

## Data Flow
1. User loads item → weight changes
2. ESP32 detects Δweight
3. ESP32 sends POST request to backend
4. Backend updates stock level

