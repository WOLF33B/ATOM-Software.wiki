# Hardware & Connection Specs

## Overview
The ATOM firmware communicates with the host software via a standard **USB Serial** connection. This section details the required hardware configuration, serial settings, and connection logic to ensure reliable communication.

## Serial Configuration
Your firmware must match these settings exactly to communicate with the host software.

| Setting | Value | Description |
| :--- | :--- | :--- |
| **Baud Rate** | 250000 | Data transmission speed (bits per second) |
| **Data Bits** | 8 | Number of data bits in each character |
| **Parity** | None | No parity checking |
| **Stop Bits** | 1 | Single stop bit after each character |
| **Flow Control** | None | No hardware or software flow control |

> **⚠️ Critical: Baud Rate Must Match**
> You **must** initialize your serial connection with `Serial.begin(250000);` in your Arduino `setup()` function. Using a different baud rate will prevent the ATOM software from detecting your device.



