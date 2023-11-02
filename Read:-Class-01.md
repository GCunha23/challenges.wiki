# Network Traffic Analysis with Wireshark

_Tools like Wireshark serve as examples of network packet analysis, which is essential for quickly resolving network problems, guaranteeing security from threats, and maximising performance. It is a fundamental competency for IT workers, fosters continuous innovation, and maintains the dependability of our globalised society._

### Layers of OSI Model

1. What does “OSI” stand for?

> "Open Systems Interconnection" is what "OSI" stands for.

2. List the 7 layers of the OSI model and what each one is responsible for.

> - Physical Layer: In charge of ensuring that devices are physically connected to one another and that individual bits are transmitted;
> - Data Link Layer: Manages MAC addresses and guarantees error-free data transport;
> - Network Layer: Controls routing and logical addressing as well as data transfer between various networks;
> - Transport Layer: Offers data acknowledgment, error control, and end-to-end delivery;
> - Session Layer: Provides synchronisation, security, and the ability to create, maintain, and terminate connections;
> - Data compression, data encryption and data translation are all performed by the presentation layer;
> - Application Layer: Acts as a conduit between users and network applications.

3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?

> The Physical, Data Link and Network levels of the OSI model are referred to as "hardware layers" since they handle the actual physical data transfer and network architecture. The term "software layers" refers to the management of software-related elements, such as user interfaces and data manipulation, by the Presentation, Application and Session levels.

4. How can the OSI model be used in troubleshooting?

> The OSI model offers an organised method for locating and fixing network problems, which makes it useful for troubleshooting. To identify issues, each layer of the model can be looked at:

> - Physical Layer: Inspect hardware, connectors, and cables for problems;
> - Data Link Layer: Look at issues with MAC addresses and data transfer faults;
> - Network Layer: Examine issues with IP configuration, routing, and addressing;
> - Transport Layer: Look into problems with error management and end-to-end data delivery;
> - Session Layer: Handle issues with security, upkeep, and connection establishment;
> - Presentation Layer: Check for problems with encryption/decryption or data format;
> - Application Layer: Look at issues pertaining to certain network apps or user interfaces.

### What Is Wireshark and How Is It Used?

1. What is Wireshark?

> A network protocol analyzer called Wireshark is a tool that collects and examines network packets from a network connection, enabling in-depth examination of network traffic.

2. What is a packet?

> In a typical Ethernet network, a packet is a discrete unit of data. It is the smallest data unit that can be sent over a network and includes control information, data payload, source and destination addresses, and other data.

3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?

> Three high-level tasks are accomplished by Wireshark:

> - Packet capture: It records real-time network traffic, possibly in huge volumes of packets;
> - Filtering: Within the captured packets, Wireshark gives the user the ability to isolate and concentrate on particular relevant data;
> - Visualisation: It gives users an in-depth perspective of network packets, allowing them to examine chats, spikes in traffic, and even geographic data.