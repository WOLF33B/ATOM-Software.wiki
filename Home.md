# Introduction

Welcome to the ATOM Firmware Development documentation. [cite_start]This guide details how to build custom firmware compatible with the ATOM software[cite: 4].

> **Disclaimer**
> This Wiki are mostly placeholder. [cite_start]A proper one will be add later[cite: 3].

---

## Documentation Index

Please navigate through the sections below to understand the protocol:

### 1. [[Hardware and Connection Specs]]
[cite_start]Learn about the required Serial Configuration (Baud Rate, Parity, etc.) to ensure your firmware can communicate with the host software[cite: 5, 7].

### 2. [[Communication Logic]]
[cite_start]Details the "Handshake" process, the Master-Slave relationship, and how to construct the 14-byte Identification Packet[cite: 14, 23].

### 3. [[Streaming Data]]
[cite_start]Instructions on the "Paired" state, how to handle the Slider Packet, and encoding 10-bit analog values[cite: 33, 36].

### 4. [[Other Commands]]
[cite_start]Handling additional commands such as `DISCONNECT` and managing state resets[cite: 48].

### 5. [[Advanced Features]]
[cite_start]Deep dive into Onboard Memory, Profiles, and handling `GET/SET/LOAD` profile commands[cite: 54].

### 6. [[Troubleshooting]]
[cite_start]FAQ regarding connection issues, fader jitter, and hardware expansion[cite: 87].