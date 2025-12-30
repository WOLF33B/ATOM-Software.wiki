# Introduction

Welcome to the ATOM Firmware Development documentation. This guide details how to build custom firmware compatible with the ATOM software.

> **Disclaimer**  
> This Wiki is mostly placeholder. A proper one will be added later.

---

## Documentation Index

Please navigate through the sections below to understand the protocol:

### 1. [[Hardware and Connection Specs]]
Learn about the required Serial Configuration (Baud Rate, Parity, etc.) to ensure your firmware can communicate with the host software.

### 2. [[Communication Logic]]
Details the "Handshake" process, the Master-Slave relationship, and how to construct the 14-byte Identification Packet.

### 3. [[Streaming Data]]
Instructions on the "Paired" state, how to handle the Slider Packet, and encoding 10-bit analog values.

### 4. [[Other Commands]]
Handling additional commands such as `DISCONNECT` and managing state resets.

### 5. [[Advanced Features]]
Deep dive into Onboard Memory, Profiles, and handling `GET_PROFILE`, `SET_PROFILE_VAL`, and `LOAD_PROFILE` commands.

### 6. [[Troubleshooting]]
FAQ regarding connection issues, fader jitter, and hardware expansion.

---

> **Note:** This wiki is actively being updated. Check back soon for more detailed examples and community contributions.