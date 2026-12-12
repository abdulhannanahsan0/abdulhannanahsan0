<h1 align="center">Abdul Hannan</h1>
<p align="center">
  <b>Electrical Engineering @ NUST</b> · Embedded systems · Space avionics · Digital hardware
</p>
<p align="center">
  <a href="mailto:abdulhannanahsan0@gmail.com"><img src="https://img.shields.io/badge/Email-abdulhannanahsan0%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Based%20in-Lahore%20%2F%20Islamabad%2C%20PK-1f2937?style=flat">
  <img src="https://img.shields.io/badge/Open%20to-research%20internships-2ea44f?style=flat">
</p>

---

I build hardware that has to work the first time, and I verify it in simulation before the soldering iron comes out. Most recently that meant **avionics and ground software for a 3U CubeSat we built from scratch**, and I also make **digital logic designs** that do a lot with very few chips.

```text
recent   → Research Assistant, Resolve @ UET Lahore (Jun–Sep 2026): CubeSat avionics & ground software
studying → B.E. Electrical Engineering, NUST (2025–2029)
interests→ embedded & networked systems · analog IC / VLSI · space communications
```

### 🛰️ CubeSat avionics (Resolve, UET Lahore)

Our intern team built it from scratch. The code is public: **[cubesat-flatsat](https://github.com/abdulhannanahsan0/cubesat-flatsat)** is the internship build, and **[cubesat-avionics](https://github.com/abdulhannanahsan0/cubesat-avionics)** is the version Team NUST took to the WSW 2026 RESOLVE Hackathon (3rd place). It is an engineering model and FlatSat; it has not flown. My parts:

- **On-board computer:** ESP32 on ESP-IDF + FreeRTOS, with tasks for sensor sampling, packetization, microSD logging and radio, connected by queues.
- **Protocol stack:** CCSDS Space Packets with an ECSS **PUS** service layer: APIDs for power, attitude, GPS and housekeeping, CRC-16-CCITT, and telecommands with staged acknowledgements.
- **RF link:** Heltec V3 (SX1262) LoRa, moved to 923 MHz to fit Pakistan's licence-exempt band, with a two-sided handshake so the spreading factor can be changed from the ground. The team later replaced LoRa with ESP-NOW.
- **Ground segment:** a Python mission-control server with a Leaflet ground track, a Three.js attitude view and Yamcs-style limit alarms.
- **Hardware:** a five-sheet hierarchical KiCad schematic (OBC, EPS, sensors, TT&C, payload), with 0 ERC errors, and the FlatSat wiring. The Raspberry Pi 5 payload was team-mates' work.
- **Bring-up bugs fixed:** BNO055 I²C clock stretching (raised the timeout from the 100 µs default on our 100 kHz bus to ~13 ms), a tick-rounding bug that halved BMP180 pressure, and little-endian structs on a big-endian link.

### 🔧 Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[cubesat-flatsat](https://github.com/abdulhannanahsan0/cubesat-flatsat)** | 3U CubeSat built from scratch during my RESOLVE internship: ESP32 on-board computer, CCSDS/PUS, LoRa radios, Pi 5 payload, web ground station | C · ESP-IDF · FreeRTOS · Python · KiCad |
| **[cubesat-avionics](https://github.com/abdulhannanahsan0/cubesat-avionics)** | The same CubeSat as taken to the WSW 2026 RESOLVE Hackathon (3rd place): ESP-NOW radios, housekeeping scheduler, ADCS and imaging tasks | C · Python · WebGL |
| **[ttl-attendance-system](https://github.com/abdulhannanahsan0/ttl-attendance-system)** | PIN-protected attendance machine from 25 74LS chips. A ROM-based state machine, gate-level simulation of the real netlist (42/42), and an interactive 3D build guide | 74LS logic · Python · C++ · Three.js |
| **[rom-7segment-display](https://github.com/abdulhannanahsan0/rom-7segment-display)** | 4-digit multiplexed display where an EEPROM lookup table replaces the BCD decoder | Digital design · Proteus · Three.js |
| **[ipad-bluetooth-hid](https://github.com/abdulhannanahsan0/ipad-bluetooth-hid)** | Turns a Linux laptop into a Bluetooth keyboard + touchpad for an iPad, using a raw HID descriptor and HCI-level latency tuning | Python · BlueZ · L2CAP · evdev |
| **[drive2photos](https://github.com/abdulhannanahsan0/drive2photos)** | Resumable, parallel Google Drive → Photos migrator that repairs missing EXIF capture dates | Python · Google APIs |

### 🧰 Toolbox

**Embedded:** &nbsp;
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black">
<img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white">
<img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=flat&logo=espressif&logoColor=white">
<img src="https://img.shields.io/badge/FreeRTOS-3C8C3C?style=flat">
<img src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white">
<img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white">
<img src="https://img.shields.io/badge/I²C%20·%20SPI%20·%20UART-374151?style=flat">

**Space & RF:** &nbsp;
<img src="https://img.shields.io/badge/CCSDS%20%2F%20PUS-0B3D91?style=flat">
<img src="https://img.shields.io/badge/ESP--NOW-0B3D91?style=flat">
<img src="https://img.shields.io/badge/LoRa%20(SX1262%2FSX1276)-0B3D91?style=flat">
<img src="https://img.shields.io/badge/SDR%20(Pluto%2C%20bladeRF)-0B3D91?style=flat">

**Hardware & EDA:** &nbsp;
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat&logo=kicad&logoColor=white">
<img src="https://img.shields.io/badge/LTspice-374151?style=flat">
<img src="https://img.shields.io/badge/OrCAD%20PSpice-374151?style=flat">
<img src="https://img.shields.io/badge/Proteus-374151?style=flat">

**Software:** &nbsp;
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black">
<img src="https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white">

### 📌 Also
- Taught CubeSat sessions at **Space Camp 2026** and demonstrated the CubeSat at **C-MARS, ITU Lahore**
- Research intern at **LUMS** (Summer Research Initiative, 2023): IR intruder detector, from sensor calibration to PCB
- Run a home server on Arch/NixOS with Docker, QEMU/KVM and NAS storage
