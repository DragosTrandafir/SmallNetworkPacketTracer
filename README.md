# SmallNetworkPacketTracer

## Packet Tracer project with a given Network IP, mask and subnetworks.

### Project Overview: SmallNetworkPacketTracer

This project demonstrates a comprehensive Network Infrastructure Design using Cisco Packet Tracer, focusing on efficient IP address management and cross-device connectivity. It showcases the implementation of a segmented network architecture tailored to specific departmental or sub-network requirements.

### Technical Specifications:

-   IP Schema & Subnetting: Developed using a base Network IP of 166.4.251.0 and a /25 mask (255.255.255.128), effectively dividing the address space into five distinct functional sub-networks (N1 through N5) to optimize host capacity and minimize broadcast domains.

-   Network Topology: Features a robust star-bus hybrid topology connecting various end-devices, including laptops, PCs, smartphones, and dedicated servers (Web, DNS, and DHCP) through a series of interconnected routers (R1–R5) and access points.
-   Service Integration:

        * DHCP Server: Configured in sub-network N1 to handle dynamic IP allocation for the 22 required host addresses.

        * Web & DNS Hosting: Integrated centralized services to simulate real-world internet and local resource resolution.

-   Verification & Documentation: Includes a systematic check_connections.txt registry for end-to-end connectivity validation across all hardware types and a detailed computations.txt file outlining the VLSM/Subnetting logic used during the design phase.

You can check the connections from the check_connections.txt file on any device (laptop, PC, phone, etc...). Also, in the computations.txt file, you have all the subnetworks calculations and explanations.

<img width="1920" height="930" alt="Screenshot 2025-11-20 at 16-06-51 User Area" src="https://github.com/user-attachments/assets/9ff7a1d6-6baf-4ba1-8b55-4091b052b4a6" />
