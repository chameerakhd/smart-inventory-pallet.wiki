# API Integration

## 📤 ESP32 → Backend

- **Method**: HTTP POST
- **URL**: `https://your-backend.com/api/pallet/update`
- **Headers**:
  - `Content-Type: application/json`
  - `Authorization: Bearer <token>`
- **Payload Example**:
```json
{
  "pallet_id": "PALLET-001",
  "weight_kg": 16.5,
  "timestamp": "2025-08-01T10:24:00Z"
}
