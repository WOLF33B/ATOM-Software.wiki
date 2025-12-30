# Streaming Data (Paired State)

## Overview
Once the handshake is successful, your device enters the **Paired** state. In this state, the host software is ready to receive data, and you can start sending slider position updates.

## The Slider Packet
Every time a slider moves, you must send a **4-byte binary packet**:

| Byte | Name | Description |
| :--- | :--- | :--- |
| **0** | `HEADER` | `0xB1` (Fixed header for "Slider Update") |
| **1** | `INDEX` | Which slider moved (0 = Fader 1, 1 = Fader 2, etc.) |
| **2** | `VAL_HI` | High Byte of the 10-bit analog value |
| **3** | `VAL_LO` | Low Byte of the 10-bit analog value |

## Packet Format in Detail

### Header Byte (Byte 0)
Always `0xB1` (decimal 177). This tells the host software that this is a slider data packet.

### Index Byte (Byte 1)
Zero-based index of which slider moved:
- `0` = First slider (typically A0)
- `1` = Second slider (A1)
- `2` = Third slider (A2)
- `3` = Fourth slider (A3)
- `4` = Fifth slider (A4)
- ... continue for additional sliders

### Value Bytes (Bytes 2-3)
The 10-bit analog value (0-1023) split into two 8-bit bytes.

## Encoding 10-bit Analog Values
Given a 10-bit value from `analogRead()` (0-1023):
1. **High Byte:** `(value >> 8) & 0xFF`
2. **Low Byte:** `value & 0xFF`

### Quick Reference Table
| Analog Value | High Byte | Low Byte |
| :--- | :--- | :--- |
| 0 | 0x00 | 0x00 |
| 511 | 0x01 | 0xFF |
| 512 | 0x02 | 0x00 |
| 1023 | 0x03 | 0xFF |

### Implementation Example
`Serial.write(0xB1); Serial.write(index); Serial.write((value >> 8) & 0xFF); Serial.write(value & 0xFF);`

## Best Practices for Data Streaming

### 1. Send Only When Changed
Don't flood the serial port with unchanged values. Implement change detection with a deadzone:
`if (abs(currentValue - lastValues[index]) > DEADZONE) { send update }`

### 2. Rate Limiting
Consider implementing a minimum time between updates:
`if (currentTime - lastSendTime[index] >= MIN_UPDATE_INTERVAL) { send update }`

### 3. Multi-Slider Optimization
Read and send sliders in sequence:
`for (byte i = 0; i < SLIDER_COUNT; i++) { readAndSendSlider(i); }`

## State Management

### Entering Paired State
After successful handshake:
1. Set state flag: `isPaired = true;`
2. Update LED to solid ON (if used)
3. Begin reading and sending slider data

### Handling Disconnection
If you receive `DISCONNECT` command:
1. Stop sending slider data
2. Reset `isPaired = false;`
3. Return to listening state

## Debugging Data Streaming

### Common Issues
1. **Incorrect Byte Order** - Verify: `(val >> 8) & 0xFF` and `val & 0xFF`
2. **Too Much Data** - Implement change detection and rate limiting
3. **Missing Updates** - Reduce deadzone or increase polling frequency
4. **Wrong Slider Index** - Check slider index mapping

### Testing Your Implementation
Use a serial monitor (250000 baud) to verify:
- 4 bytes per update
- First byte: 0xB1
- Second byte: slider index (0-4)
- Third/fourth bytes: change with slider movement

## Adding More Sliders
To expand beyond 5 sliders:
1. Update `SLIDER_COUNT` constant
2. Update Byte 6 in handshake packet
3. Add additional analog pin definitions
4. Ensure loop reads all indices (0 through SLIDER_COUNT-1)

## Performance Considerations
- Avoid `delay()` in main loop
- Use `millis()` for timing
- Consider analog smoothing for jitter
- For >8 sliders, optimize analog reads

---