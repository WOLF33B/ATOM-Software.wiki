# Hardware & Connection Specs

## Serial Configuration

Your firmware must match these settings exactly to communicate with the host software .

| Setting | Value |
| :--- | :--- |
| **Baud Rate** | 250000 |
| **Data Bits** | 8 |
| **Parity** | None |
| **Stop Bits** | 1 |

> **Note for Beginners**
> You must initialize your serial connection with `Serial.begin(250000);`. If you use a different speed, the software will not detect your device .