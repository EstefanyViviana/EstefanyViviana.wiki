# Networking Types
Local networks, Mobile devices, connected home devices, GPs, and other devices. 


## Data transmission
A bit is stored and transmitted as one of two possible discrete states: 1 or 0. 

## Common methods of signal transmission: 
* Electrical signals: electrical pulses on copper wire
* Optical signals: electrical signals into light pulses
* Wireless signals: infrared, microwave, radio waves through the air. 

## Bandwidth
* Thousands of bits per second (Kbps)
* Millions of bits per second (Mbps)
* Billions of bits per second (Gbps)

 <img width="1041" height="356" alt="image" src="https://github.com/user-attachments/assets/bb7df87e-a553-45be-925a-326f99327774" />

## Throughput (rendimiento)
It measures the transfer of bits across the medium over a given period:
* The amount of data being sent and received over the connection
* The types of data being transmitted
* The latency created by the number of network devices encountered between source and destination

# Network Components, types and Connection 
* Client and Servers: In modern networks, a computer host can act as a client, a server, or both. (P2P), But P2P has disadvantages: no centralized information, not secure, not scalable, and slow performance. 
* Network Components: End devices, intermediary devices, network media. 
* ISP Connectivity Options: ftp hosting, web hosting, applications and media hosting, technical support, voice over IP, POP internet access, equipment co-location. 
* ISP Connections: 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/4f747c96-fe0e-46d7-ae2b-31a104e3fe2f" />/
* DSL Connections: Cable, DSL Digital Subscriber Line. 
* Additional Connectivity Options: Cellular, satellite, dial-up Telephone, satellite connection ISP. 

# Wireless and Mobile Networks
* GPS
* Wi-Fi
* Bluetooth
* NFC

| Technology | Primary Function | Typical Range | Bandwidth / Speed | Primary Frequency | Key Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GPS** | Positioning & Timing | Global (Satellite-to-Earth) | Very Low (Data signals) | $1.57542\text{ GHz}$ ($L1$), $1.2276\text{ GHz}$ ($L2$) | Navigation, asset tracking, geotagging, time synchronization |
| **Wi-Fi** | Local Area Networking | $30-100\text{ meters}$ | Up to $9.6\text{ Gbps}$ (Wi-Fi 6) | $2.4\text{ GHz}$, $5\text{ GHz}$, $6\text{ GHz}$ | Home/office internet, high-throughput data transfer |
| **Bluetooth** | Personal Area Networking | $10-100\text{ meters}$ | $1-3\text{ Mbps}$ (Basic/EDR), $2\text{ Mbps}$ (BLE) | $2.4\text{ GHz}$ ISM band | Wireless audio, peripheral connection, IoT sensors |
| **NFC** | Proximity Communication | $< 10\text{ cm}$ (Touch range) | $106-424\text{ kbps}$ | $13.56\text{ MHz}$ | Contactless payments, tap-to-pair, access control |

# Communications principles
* Communications protocols: have a method, language, and confirmation. 
## Protocol characteristics: 
* Message format: depends on format and channel 
* Message size: size of pieces of information across the network 
* Timing: Determinates the speed at which the bits are transmitted across the network. 
* Encoding: Messages sent across the network are first converted into bits. 
* Encapsulation: Each message needs to include address information and other information. 
* Message pattern: This is a confirmation (request/response). 

## Communications Standards
* Network standards organizations: IEEE, IANA, IETF, ICANN, ITU, TIA. 
> RFC: Request for Comments. (These types of documents are published by the IETF). 

## Network Communications Models
* TCP/IP (Network Access, Internet, Transport, Application). 
* Modelo OSI (Physical, Data Link, Network, Transport, Session, Presentation, Application). 

# Network Media
## Media types
* Cooper
* Fiber - optic
* Wireless

# The Access Layer
Each message is encapsulated in a specific format, called a frame, before it is sent over the network. 

>An Ethernet packet begins with a 7-byte preamble and a 1-byte start frame delimiter (SFD) that together synchronize receiver clocks and signal the arrival of the frame. 
> The Ethernet protocol standards define many aspects, including frame format, frame size, timing, and encoding.  Specifically, the location of the destination and source MAC address. 











