## Network Types 

### Network Infrastructure
1. End Devices
   - Desktop
   - Laptop
   - Smartphone
   - Printer
   - Telepresence Endpoint
   - IP Phone
   - Wireless Tablet 
   - File Servers
   - Web Servers
   - Mail Servers
2. Intermediary Devices
   - Wireless Router - Connects end devices wirelessly to access the internet and WLAN, but can connect devices through Ethernet. 
   - LAN Switch - Connects multiple LAN devices to the network.
   - Router - Forwards traffic based on rules and addresses.
   - Multilayer Switch - A multilayer switch forwards traffic based on MAC Addresses. 
   - Firewall Appliance - A firewall appliance can range from hardware filtering IP addresses and Port numbers to software filtering through apps, files, and end-device networks. 
   - Modem - Connects homes or small offices to the internet.
3. Network Media
   - Wireless Media
      - Flexibility in connecting a wide range of devices.
      - Provides mobility instead of being stationary.
      - Speed is dependent on how many devices are connected; the more devices, the slower the Wi-Fi speed.
      - Can be a security risk if improperly configured.   
   - LAN Media 
      - LAN connects devices through the Ethernet cable to a swith/router/hub.
      - Has the potential to offer a faster data rate compared to wireless.
      - Provides reliable traffic with little risk of being intercepted.
      - Requires a static location. 
   - WAN Media
   - <img width="790" height="526" alt="image" src="https://github.com/user-attachments/assets/821e152f-d4d8-472f-9d0f-1bac96b5bd37" />

### Network Diagrams 

1. PAN - A Personal Area Network connects devices through Bluetooth (802.15). Devices such as keyboards, mice, speakers, earbuds, smartphones, and printers can connect to personal devices over a short distance.
2. LAN - A Local Area Network connects devices through Ethernet (802.3) instead of wirelessly (802.11). A LAN covers a small geographical area and is owned by a homeowner, IT department, SOHO, etc.
3. WLAN - A Wireless Local Area Network connects devices in a small geographical area but utilizes radio waves over cable.
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/784b005d-1a86-424e-9bc1-72e463364a1b" />
5. WMN - Wireless Mesh Networks extend the coverage of signal strength throughout the area by APs repeating the signal or directing traffic to the main node.
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/addc83eb-71b1-41f2-a937-6b4521f06c57" />
6. MAN - A Metropolitan Area Network is a network that spans across a campus or a city, utilizing wireless or fiber optics.
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/c5aef219-87c2-4730-94e8-3ad2bc0b6eb7" />
7. WAN - A Wide Area Network connects two or more distinct locations that span a large geographical area. Example (Tokyo, Japan -> Washington, DC )
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/a589ebae-85d8-40d2-adf8-031f9a7659e4" />
8. NAS - Network Attached Storage is a local file-level storage device on a network.
   - <img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/6abf21bb-bc9c-4a08-9467-8a00736b512e" />
9. SAN - Storage Area Network is enterprise-level storage with high performance and a scalable architecture.
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/6278e1f6-17be-44b7-a8d2-77d2f6e78a17" />

### Network Reliability

1. Fault Tolerance: A fault-tolerant network is adaptable to unexpected events, for example, when Router R1 is down, an Ethernet cable is damaged, or a switch port isn't responding. The examples show that faults will happen; it's important to have another path for clients to reach the internet. Having multiple paths ensures connectivity, operational continuity, and happy end-users as well.
   - A packet-switched network provides reliable redundancy to a network. Packet switching splits traffic into packets that are routed through a shared network. Each packet has the source and destination. Routers switch the path packets take based on network conditions. So, packets can be rerouted through different paths to the destination.
   - <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/30902da6-2d1d-4136-a6e7-2b6a20c9cc51" />
2. Scalability: Adjusting the network to new demands. For example (Hiring new staff, adding more WAPs, additional IoT devices, etc.). Each event will strain the existing infrastructure if the engineers don't ensure scalability. That's why network engineers use best practices and protocols to keep operations moving.
   - <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/4b7149dd-c807-4c84-8819-3c03408cd64c" />
3. Quality of Service (QoS): Quality of Service (QoS) ensures the reliability of essential services. End-users in roles that require uninterrupted services typically have QoS configured to operate effectively. QoS is a key method for managing network congestion and delivering content to users. Congestion occurs when the demand for bandwidth exceeds the available capacity, causing the volume of traffic to surpass what can be transmitted across the network. In such cases, intermediary devices will hold onto data packets until transmission becomes available.
   - <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/2acf4f94-60a5-45cd-aaf7-e46e5046a2ca" />
4. Network Security: Network security focuses on securing networking infrastructure and information security. Network administrators must utilize software and hardware to combat unauthorized access. Network administrators must also protect outgoing packets on the network and the information stored on network-attached devices. To achieve this goal, network admins will follow these three statements. 
   - Confidentiality: Data confidentiality ensures that only authorized recipients can access and read the data.
   - Integrity: Data integrity ensures that users can trust the information has not been altered during transmission from origin to destination.
   - Availability: Data availability ensures timely and reliable access to services for authorized users.
   - <img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/5160cf5a-5823-4c03-8471-4ae42c6cd1fd" />





