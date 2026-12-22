# Wireless Networks

## Wireless Technologies

- Wireless technology is composed of unlicensed radio waves in the electromagnetic spectrum. ![image](https://github.com/user-attachments/assets/50905d55-3d23-4ff7-8af7-c18f59e224f7)
- The Wireless Fidelity (802.11) standard was created by the Institute of Electrical and Electronics Engineers; the organization is responsible for networking standards. The organization was founded in February 1980, which led to the creation of the 802 (year, month). 802.11 is the standard number for wireless local area network technologies.
- Bluetooth (802.15.1): A short-range wireless technology that uses radio waves (2.4 GHz) to connect personal devices—such as headphones, keyboards, and smartphones—over a Wireless Personal Area Network (WPAN) without needing cables.
- Cellular(3rd Generation Partnership Project (3GDPP)): A long-range wireless technology that provides wide-area network coverage by dividing geographic regions into "cells," each served by a fixed base station (cell tower) to support mobile voice and data communication.
- NFC (Near Field Communication): A very short-range wireless technology (typically a few centimeters) that enables two devices to exchange data when brought close together or tapped, commonly used for contactless payments and access badges.
- Zigbee: A low-power, low-data-rate wireless mesh networking standard (based on IEEE 802.15.4) designed for IoT and smart home devices like sensors, smart lights, and thermostats.

### 802.11 Standard

1. The 802.11 standard defines how radio frequencies are used for wireless links. 802.11 standards commonly specify how one antenna transmits and receives wireless frequencies on 2.4GHz or 5GHz.
2. Newer standards have been published to provide better performance by increasing speed and using Multiple-Input, Multiple-Output (MIMO) technology. MIMO requires the devices to have both input and output antennas to perform efficiently. Also, MIMO can use up to 8 transmitters or receivers to increase throughput.

| IEEE Wireless Standard | Radio Frequency | Description |
| --- | --- | --- |
| 802.11 | 2.4 GHz | Speed of up to 2 Mbps |
| 802.11a | 5 GHz | Speed of up to 54 Mbps, small coverage area, less effective at penetrating building structures, and not interoperable with 802.11b and 802.11g |
| 802.11b | 2.4 GHz | Speed of up to 11 Mbps, longer range than 802.11a, and better at seeping through buildings |
| 802.11g | 2.4 GHz | Speeds of up to 54 Mbps, backward compatible with 802.11b, and reduced bandwidth |
| 802.11n | 2.4 GHz & 5 GHz | Transmission rates from 150 Mbps to 600 Mbps with a distance of 70m (230 feet), APs and client devices requiring multiple antennas for Multiple-Input, Multiple-Output technology |
| 802.11ac | 5 GHz | Transmission rate from 450 Mbps to 1.3 Gbps (1300 Mbps), use up to eight antennas; backward compatible with 802.11a/n devices, with limited data rates |
| 802.11ax | 2.4 GHz & 5 GHz | Also known as Wi-Fi 6 or High-Efficiency Wireless (HEW), improved power efficiency, higher transmission rates, increased capacity, and handles many connected devices; uses 2.4 GHz, 5 GHz, or 1 GHz to 7 GHz when available; Wi-Fi 6E adds 6 GHz band to assist throughput in dense Wi-Fi areas |
| 802.11be | 2.4 GHz, 5 GHz, & 6 GHz | Also known as Wi-Fi 7 or Extremely High Throughput (EHT), delivers low latency, faster speeds, and reliability for AR/VR or 8K video |

### 802.15.1 Standard

| Bluetooth Standard / Version | Radio Frequency | Description |
| --- | --- | --- |
| IEEE 802.15.1 (Bluetooth 1.x) | 2.4 GHz | Original WPAN standard with speeds up to ~1 Mbps and typical range of ~10m |
| Bluetooth 2.0 + EDR | 2.4 GHz | Added Enhanced Data Rate (EDR), increasing speeds up to 3 Mbps and reducing power consumption |
| Bluetooth 3.0 + HS | 2.4 GHz (+ 5 GHz via 802.11) | High Speed (HS) mode capable of up to 24 Mbps by offloading large transfers to Wi-Fi |
| Bluetooth 4.0 – 4.2 (BLE) | 2.4 GHz | Introduced Bluetooth Low Energy (BLE) for low-power IoT devices, wearables, and sensors |
| Bluetooth 5.0 | 2.4 GHz | Doubled BLE speed (up to 2 Mbps), quadrupled range (up to ~240m line-of-sight), and 8x broadcast capacity |
| Bluetooth 5.1 – 5.4 | 2.4 GHz | Added direction finding (AoA/AoD), LE Audio (LC3 codec, Auracast), and improved power/security for IoT |
| Bluetooth 6.0 | 2.4 GHz | Added Channel Sounding for centimeter-level distance measurement and improved device tracking |

### Cellular Standards

| Cellular Standard / Generation | Radio Frequency | Description |
| --- | --- | --- |
| 1G (AMPS / NMT) | ~800 – 900 MHz | First-generation analog cellular network; voice-only with no encryption and low capacity |
| 2G (GSM / CDMA) | 850 / 900 / 1800 / 1900 MHz | Digital cellular introducing SMS text messaging, basic encryption, and early low-speed data (GPRS/EDGE) |
| 3G (UMTS / HSPA / CDMA2000) | 850 / 900 / 1700 / 1900 / 2100 MHz | Enabled mobile broadband (Mbps speeds), video calling, and early smartphone internet access |
| 4G (LTE / LTE-Advanced) | 600 MHz – 2.6 GHz (varies by region) | All-IP packet-switched network delivering high-speed mobile broadband (tens to hundreds of Mbps) and low latency |
| 5G (5G NR - New Radio) | Sub-6 GHz (600 MHz – 6 GHz) & mmWave (24 – 52 GHz) | Multi-gigabit speeds, ultra-low latency (~1 ms), and massive device density for IoT, AR/VR, and autonomous systems |

### NFC Standards

| NFC Standard | Radio Frequency | Description |
| --- | --- | --- |
| ISO/IEC 18092 (NFCIP-1) | 13.56 MHz | Core Near Field Communication standard defining peer-to-peer data exchange (up to 424 kbps) at distances under ~4 cm |
| ISO/IEC 21481 (NFCIP-2) | 13.56 MHz | Specifies how NFC devices select and switch between communication modes (peer-to-peer, reader/writer, card emulation) |
| ISO/IEC 14443 (Type A / Type B) | 13.56 MHz | Proximity smart card standard used for contactless payment cards (e.g., tap-to-pay) and access control badges |
| ISO/IEC 15693 | 13.56 MHz | Vicinity card standard supporting slightly longer read ranges (up to ~1 meter) for inventory, library tags, and tracking |
| FeliCa (JIS X 6319-4) | 13.56 MHz | High-speed contactless smart card standard (212 / 424 kbps) widely used in transit and mobile payments in Japan/Asia |

### Zigbee Standard

| Zigbee Standard | Radio Frequency | Description |
| --- | --- | --- |
| IEEE 802.15.4 | 2.4 GHz (global), 915 MHz (Americas), 868 MHz (Europe) | Foundational physical (PHY) and MAC layer standard for low-rate, low-power Wireless Personal Area Networks (LR-WPAN) |
| Zigbee 1.0 / 2006 / 2007 (PRO) | 2.4 GHz / Sub-GHz | Added mesh networking, AES-128 encryption, and larger network scaling for home automation and industrial sensors |
| Zigbee 3.0 | 2.4 GHz (250 kbps) | Unified standard combining previous Zigbee profiles (Home Automation, Light Link, etc.) for cross-brand IoT interoperability |
| Zigbee Green Power | 2.4 GHz | Ultra-low-power extension designed for battery-free, energy-harvesting devices like kinetic light switches and sensors |

#### WLAN Components

1. Hardware & Infrastructure Components
Wireless Access Point (AP): Broadcasts the wireless signal (SSID) and bridges wireless devices to the wired Ethernet network.
Wireless Client / Station (STA): End devices with a Wireless Network Interface Card (WNIC) and antenna (e.g., laptops, smartphones, IoT devices) that connect to the AP.
Wireless LAN Controller (WLC) (Enterprise): Centrally manages, configures, and monitors multiple APs across a building or campus.
Switch & Router: Connects the APs to the wired LAN (often supplying power via PoE – Power over Ethernet) and routes traffic to the internet or other networks.
2. Logical & Protocol Components
SSID (Service Set Identifier): The human-readable Wi-Fi network name that clients scan for and connect to.
BSSID (Basic Service Set Identifier): The MAC address of the AP's wireless radio, uniquely identifying that specific AP.
Radio Channels & Bands: Specific frequencies (2.4 GHz, 5 GHz, or 6 GHz) divided into channels to minimize interference between nearby APs.
3. Security Components
Encryption & Authentication (WPA2 / WPA3): Protects wireless traffic from eavesdropping and verifies authorized users (using a pre-shared key or an enterprise RADIUS server via 802.1X).

#### Bluetooth Components

1. Hardware Components
Bluetooth Radio / Transceiver: Sends and receives 2.4 GHz radio signals using Frequency-Hopping Spread Spectrum (FHSS).
Antenna: Radiates and captures the 2.4 GHz RF waves (usually built into the device's PCB or chassis).
Baseband / Link Controller: Handles low-level timing, frequency hopping, packet framing, error correction, and pairing/encryption.
2. Software & Protocol Components
Bluetooth Protocol Stack: Software layers (such as L2CAP, RFCOMM, and GATT for BLE) that translate application data into packets the radio can transmit.
Bluetooth Profiles: Standardized rules that define how devices communicate for specific use cases (e.g., A2DP for stereo audio, HFP for hands-free calling, HID for keyboards/mice).
Host Controller Interface (HCI): The bridge between the device's operating system (host) and the Bluetooth hardware (controller).
3. Network Roles (Piconet)
Central / Master (or Host): Initiates connections and controls timing/frequency hopping (e.g., your smartphone or laptop).
Peripheral / Slave (or Client): Advertises its presence and responds to the central device (e.g., wireless earbuds, smartwatch, or keyboard).

#### Cellular Components

1. User Equipment (UE)
Mobile Device: Smartphones, tablets, or cellular modems containing a cellular radio transceiver and antenna.
SIM / eSIM (Subscriber Identity Module): Stores the user's unique identity (IMSI) and authentication keys so the carrier can verify and bill the subscriber.
2. Radio Access Network (RAN)
Cell Tower / Base Station (eNodeB for 4G, gNodeB for 5G): Transmits and receives radio signals to/from mobile devices within a geographic "cell."
Antennas & Remote Radio Heads (RRH): Mounted on towers or buildings to provide directional or omnidirectional coverage across specific frequency bands.
Backhaul: High-speed fiber-optic (or microwave) links connecting cell towers back to the carrier's core network.
3. Core Network (EPC for 4G, 5GC for 5G)
Authentication & Subscriber Database (HSS / UDM): Verifies SIM credentials, manages user profiles, and tracks which cell tower a device is currently connected to.
Mobility Management (MME / AMF): Handles handoffs (seamlessly transferring your connection from one cell tower to the next as you move).
Gateways (SGW/PGW / UPF): Routes data traffic between the cellular network and the public internet or voice networks.

#### NFC Components

1. Hardware Components
NFC Controller / Chip: Manages the 13.56 MHz radio signal, modulation, and communication protocols.
Loop Antenna (Inductive Coil): A small copper coil inside the device or card that creates an electromagnetic field to transfer data (and power passive tags) via inductive coupling.
Secure Element (SE) (Optional, used in payments/access): A tamper-resistant chip that securely stores sensitive data like credit card tokens or transit/access keys.
2. Device Roles
Active Device (Initiator / Reader): Powered device (e.g., smartphone or payment terminal) that generates the 13.56 MHz RF field.
Passive Device (Target / NFC Tag): Unpowered tag, smart card, or key fob that draws power from the active device's RF field to send back its stored data. (Two active devices can also communicate peer-to-peer.)
3. Data & Protocol Components
NDEF (NFC Data Exchange Format): Standardized lightweight format used to structure data on NFC tags (e.g., URLs, text, or contact info).
NFC Modes:
Reader/Writer: Reads or writes data to passive NFC tags.
Card Emulation: Lets a phone act like a contactless smart card (e.g., Apple Pay / Google Wallet).
Peer-to-Peer (P2P): Exchanges data directly between two active NFC devices.

### Zigbee Components

1. Network Device Roles (Mesh Topology)
Zigbee Coordinator (ZC): The single "brain" of the network; it starts the network, assigns addresses, manages security keys, and often bridges Zigbee to Wi-Fi/Ethernet (e.g., a smart home hub).
Zigbee Router (ZR): Mains-powered devices (e.g., smart bulbs, smart plugs) that perform their normal function and relay/forward data for other devices to extend the mesh network's range.
Zigbee End Device (ZED): Low-power, usually battery-operated devices (e.g., door sensors, thermostats) that sleep most of the time and only talk to their parent Router or Coordinator.
2. Hardware Components
IEEE 802.15.4 Radio Transceiver & Antenna: Sends and receives low-power radio signals (typically on 2.4 GHz, or 915/868 MHz).
Microcontroller (MCU): Runs the Zigbee protocol stack and handles device logic (reading sensors, toggling switches).
3. Protocol & Security Components
Zigbee Stack & Profiles: Built on top of IEEE 802.15.4, handling mesh routing (self-healing paths) and standardized device behaviors (e.g., lighting, HVAC, locks).
Trust Center & AES-128 Encryption: Usually handled by the Coordinator to authenticate joining devices and encrypt all mesh traffic.

#### Wireless Settings

![image](https://github.com/user-attachments/assets/6db4f7dc-49df-4a59-a6d6-251aea7733a7)

- Network Mode determines the technology standard being used. Devices that comply with the 802.11 AP standard can achieve maximum transmission speed. If the AP is set up with only one mode, devices must be able to connect to that specific mode. One Service Set Identifier maps to a VLAN in an office environment. Also, several AP's can have the same SSID depending on how they're configured.
- Network Name (SSID): Is used to identify the Wi-Fi so that end devices can connect to the Wi-Fi. SSID stands for Service Set Identifier.
- Network Broadcast: The AP broadcasts the SSID to nearby devices. Broadcasting the name has been disabled; client devices must enter it manually. Tip: Even disabling the broadcast will not make it secure; ensure the AP uses the strongest encryption and change the default password.
- Channel Settings: The channel settings refer to which frequency band to use when transmitting wireless data. Wireless routers and Access Points can scan the radio frequency channels and select a channel setting automatically. You can manually set the channel if there's interference.
- Security Mode: Security mode refers to the security parameter, and the security parameter can be WEP, WPA, WPA-2, WPA-3, etc.

##### AP Categories

- An Autonomous AP is a standalone device that is set up in a SOHO setup, small office, or organizational event. Typically, you can set up an autonomous AP via a GUI or CLI interface, and it doesn't need to be managed by a centralized system.
- ![image](https://github.com/user-attachments/assets/ccc83e61-52e5-45d2-99c3-62892ee4a0e5)
- A Controller-Based AP is a centralized system that controls APs in an office or campus-wide area. Each AP is a lightweight AP (LAP) because it uses the Lightweight Access Point Protocol (LWAPP) to communicate with a WLAN Controller (WLC). The WLAN Controller automatically manages and configures each AP in a network.
- ![image](https://github.com/user-attachments/assets/1e2a1136-bad8-4558-a203-e0d628c87819)
- Example: [TP-Link Omada APs](https://www.omadanetworks.com/us/landing/omada-access-point/)

##### Common Problems & Solutions to WLAN

1. Range and Coverage Problems:
   - Problem: WLAN has a limited coverage area. Devices that are too far from the router will experience latency and lose connection.
   - Solution: To resolve the issue, it's best to set up repeaters or a wireless mesh network to expand coverage.
2. Bandwidth Bottlenecks:
   - Problem: Too many devices connected to the same WLAN, and network congestion leads to slow data speeds.
   - Solution: Upgrade the current WLAN or add more AP's. When expanding, make sure that the channels do not overlap.
3. Compatibility Issues:
   - Problem: Modern wireless routers have a higher standard, making it harder for older wireless technologies to connect.
   - Solution: Check the online manual of the wireless router to see if there's an option to support old standards. If that option isn't available, go buy a wireless router that can support older wireless standards.
