# Communication Logic (The "Handshake")

## Protocol Overview
The ATOM protocol uses a **Master-Slave** relationship for initial connection, followed by **Asynchronous Streaming** for data transmission.

## State Management
Your firmware should maintain two states:
1. **Unpaired (Listening)**: Device listens for pairing requests but doesn't send data
2. **Paired (Streaming)**: Device actively sends slider updates to the host

## Phase 1: Listening (Unpaired State)

When your device boots up, it enters the **Unpaired** state. In this state:
- The device should **NOT** send any slider data
- It should continuously listen on the serial port
- Typically indicated by a blinking LED (optional)

### Trigger Command
The host software initiates pairing by sending:
PAIR_REQ\n
*(Command terminated by a newline character `\n`)*

## Phase 2: Identification (The Response)

Upon receiving `PAIR_REQ`, your device must immediately respond with a **14-byte binary packet** that identifies the device and its capabilities.

### The 14-Byte Handshake Packet
This packet must be sent as **raw bytes** (not ASCII text).

| Byte | Name | Value (Public Default) | Description |
| :--- | :--- | :--- | :--- |
| **0** | `HEADER` | **`0xA5`** | Fixed start byte |
| **1** | `RESERVED` | `0x00` | Always 0 (reserved for future use) |
| **2** | `MAJOR` | `1` | Firmware version major number |
| **3** | `MINOR` | `0` | Firmware version minor number |
| **4** | `PATCH` | `0` | Firmware version patch number |
| **5** | `SUFFIX` | **`'P'`** | **Important:** `'P'` identifies this as Public firmware |
| **6** | `SLIDERS` | `5` | Number of physical sliders (e.g., 5) |
| **7** | `PROFILES` | `1` | Number of software profiles supported (1 for basic) |
| **8** | `ACTIVE` | `0` | Current active profile index (0 for first profile) |
| **9** | `FEATURES` | `0` | Feature flags (0 = Basic firmware) |
| **10** | `NR_MASK` | `1` | Noise Reduction support (1 = Off only) |
| **11** | `FILT_MASK` | `1` | Filter support (1 = Off only) |
| **12** | `CHECKSUM` | *(Calculated)* | **XOR** of Bytes 2 through 11 |
| **13** | `FOOTER` | **`0x5A`** | Fixed end byte |

### Checksum Calculation
The host software verifies packet integrity using a checksum. You must calculate it by XORing bytes 2 through 11:

```cpp
byte calculateChecksum(byte packet[14]) {
  byte checksum = 0;
  
  // XOR bytes [2] to [11] inclusive
  for (int i = 2; i <= 11; i++) {
    checksum ^= packet[i];
  }
  
  return checksum;
}

// In your handshake function:
packet[12] = calculateChecksum(packet);
```


