# Streaming Data (Paired State)

## Entering the Paired State
[cite_start]Once the handshake is successful, your device enters the **Paired** state[cite: 34]. [cite_start]In this state, the host software is ready to receive data, and you can start sending slider positions[cite: 34].

> **Tip**
> Only send data on demand. [cite_start]Try to reduce spamming the serial port with the same value repeatedly[cite: 35].

---

## The Slider Packet

[cite_start]Every time a slider moves, you must send a **4-byte binary packet**[cite: 37].

| Byte | Name | Description |
| :--- | :--- | :--- |
| **0** | `HEADER` | [cite_start]`0xB1` (Fixed header for "Slider Update") [cite: 38] |
| **1** | `INDEX` | Which slider moved? (0 = Fader 1, 1 = Fader 2, etc.) [cite_start][cite: 38] |
| **2** | `VAL_HI` | [cite_start]High Byte of the 10-bit analog value[cite: 38]. |
| **3** | `VAL_LO` | [cite_start]Low Byte of the 10-bit analog value[cite: 38]. |

---

## Encoding 10-bit Analog Values

[cite_start]Arduino's `analogRead()` function typically returns a value between **0 and 1023**, which fits into 10 bits[cite: 40]. [cite_start]Since the Serial protocol sends 8 bits at a time, this 10-bit integer must be split across two bytes[cite: 41].

### The Math
* [cite_start]**High Byte:** Take the value, shift right by 8 bits (`val >> 8`)[cite: 43].
* [cite_start]**Low Byte:** Take the value, apply a mask with 0xFF (`val & 0xFF`)[cite: 44].

### Example C++ Implementation
```cpp
int val = analogRead(A0); // e.g., 1023

Serial.write(0xB1);       // 1. Header
Serial.write(0);          // 2. Slider Index (0 for Fader 1)
Serial.write((val >> 8) & 0xFF); // 3. High Byte
Serial.write(val & 0xFF);        // 4. Low Byte