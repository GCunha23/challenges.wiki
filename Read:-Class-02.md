# Network scanning with NMAP

_Understanding port numbers is essential in the world of networking and cybersecurity. It's akin to knowing the right keys to open specific doors. These port numbers facilitate communication between devices and services, making it possible for us to browse the web, send emails, and much more. Knowing them helps maintain network security and ensures that everything runs smoothly in the digital realm._

### What is a Port Scanner and How Does it Work?

1. What is a port? Describe it with an analogy that would help a family member understand.

> A port is comparable to a home's front door. Just as family members use the front door to enter the house, it is a designated entry point that enables various services or applications to communicate with a computer.

2. What does a port scanner send to a port to check the current status?

> A port scanner checks to see if a port is open and responsive by sending out a message, much like a knock on the front door.

3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.

> Three responses are possible for a port scanner that sends a request: "Open," which indicates that the port is available and responsive; "Closed," which indicates that the port is present but not accepting connections; and "Filtered," which implies that the port might be concealed or guarded, similar to a door with a peephole.

4. What is the difference between TCP and UDP?

> Transmission Control Protocol, or TCP, is similar to a phone call in that data is sent in a predetermined order and a connection is guaranteed. Sending messages via UDP (User Datagram Protocol) is faster than sending postcards, but there is no assurance of delivery or order.

### Common Ports

1. List and describe the ports used for the following:

> - Telnet: TCP port 23 is used by Telnet. It transmits data without encryption, making it insecure, but it permits remote console access to devices;
> - SSH: TCP port 22 is used by Secure Shell (SSH). It offers remote console access similar to Telnet, but for security reasons, it encrypts the data;
> - DNS: UDP port 53 is used by the Domain Name System (DNS). It converts domain names to IP addresses, however it may use TCP port 53 when transferring large amounts of data;
> - SMTP: TCP port 25 is used by the Simple Mail Transfer Protocol (SMTP) for unencrypted communication. It frequently uses TCP port 587 with TLS for secure email;
> - HTTP: TCP port 80 is used by HTTP, or Hypertext Transfer Protocol, to carry out unencrypted web traffic;
> - HTTPS: Hypertext Transfer Protocol Secure (HTTPS) encrypts web traffic using TCP port 443 and is typically used with TLS;
> - RDP: TCP port 3389 is used by the Remote Desktop Protocol (RDP) to share a Windows desktop with distant users;
> - Ping: A tool for network troubleshooting that sends and receives ICMP (Internet Control Message Protocol) Echo Requests and Echo Replies. It does not have a specific port.