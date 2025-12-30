# Other Commands

## Overview
While the basic ATOM communication focuses on pairing and data streaming, the host software may send additional commands that your firmware should handle gracefully. This section covers these optional commands.

## DISCONNECT Command

### Purpose
The DISCONNECT command is sent by the host software when it's closing, resetting, or when the user manually disconnects the device.

### Command Format
The software sends: DISCONNECT\n

### Device Behavior
When receiving DISCONNECT:
1. Stop Streaming: Immediately cease sending slider data
2. Reset State: Change from Paired to Unpaired
3. Update LED: Switch to blinking mode (if using LED)
4. Clear Buffers: Clear any pending serial data
5. Await Reconnection: Listen for new PAIR_REQ

### Implementation Example
Basic handling: if (strcmp(command, "DISCONNECT") == 0) { isPaired = false; }

## GET_SETTINGS Command

### Purpose
Requests current slider configuration from the device.

### Command Format
GET_SETTINGS\n

### Expected Response
Respond with key-value pairs for each slider:
S1_EN:1
S1_INV:0
S1_SENS:2
S2_EN:1
...etc

### Response Format
For each slider (1-indexed):
- S{index}_EN: Enabled (1) or disabled (0)
- S{index}_INV: Inverted (1) or normal (0)
- S{index}_SENS: Sensitivity level (0-4)

Note: If your firmware doesn't support these features, respond with defaults or ignore the command.

## Error Handling

### Malformed Commands
If receiving corrupted commands:
1. Clear serial buffer
2. Reset command parser
3. Continue normal operation
4. Don't send error responses

### Buffer Overflows Protection
Set maximum command length and reset if exceeded: #define MAX_CMD 64


---
