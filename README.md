1. School Network with Secure Internet Access

 1.1 Project Overview

This project was developed using Cisco Packet Tracer to simulate a secure school network with Internet connectivity. The network is divided into three separate sections: Staff, Students, and Guests. Each section has its own subnet and receives IP addresses automatically through DHCP.

Static Routing is used to enable communication between different networks, while Network Address Translation (NAT) allows internal devices to access the Internet using public IP addresses. A DNS server is configured for domain name resolution, and wireless connectivity is provided for Student and Guest users.

The project demonstrates the implementation of fundamental networking concepts in a realistic academic environment.


1.2 Objectives

- Design a school network with separate Staff, Student, and Guest networks.
- Configure Static Routing between routers.
- Implement DHCP for automatic IP address assignment.
- Configure a DNS server for name resolution.
- Enable Internet access using NAT.
- Provide wireless connectivity for Student and Guest users.
- Verify network connectivity using ping tests.


1.3 Software Used

- Cisco Packet Tracer


1.4 Network Components

The project includes the following network devices:

- Routers
- Switches
- DHCP Servers
- DNS Server
- Wireless Devices
- PCs
- Laptops
- Smartphones
- Printers
- Servers
- Internet Cloud


1.5 Network Addressing

| Network | IP Address |
|----------|------------|
| Student Wired | 172.16.0.0/24 |
| Student Wireless | 172.16.1.0/24 |
| Staff Wired | 172.16.64.0/24 |
| Staff Wireless | 172.16.65.0/24 |
| Guest Wired | 172.16.128.0/24 |
| Guest Wireless | 172.16.129.0/24 |


1.6 Implemented Configurations

1.7 Static Routing

Static Routing is configured between routers to allow communication among the different networks.

A. DHCP

DHCP servers automatically assign IP addresses to devices connected to each network.

B. DNS

A DNS server is configured to provide domain name resolution.

C. Network Address Translation (NAT)

NAT enables private IP addresses to access external networks through public IP addresses.

D. Wireless Connectivity

Wireless connectivity is available for Student and Guest users.


1.8 Connectivity Testing

Network connectivity was verified successfully using ICMP Ping tests.

The following communication was tested successfully:

- Student Network to Guest Network
- Student Network to Staff Network

The successful ping results confirm that routing and network communication are functioning correctly.

 
1.9 Project Screenshots

2.0 Network Topology

![Network Topology](images/topology.png)

A. Ping Test 1

Successful communication between the Student and Guest networks.

![Ping Test 1](images/ping-test-1.png)

B. Ping Test 2

Successful communication between the Student and Staff networks.

![Ping Test 2](images/ping-test-2.png)


2.1 Repository Structure

School-Network-with-Secure-Internet-Access/
│
├── README.md
├── School_Network_with_Secure_Internet_Access.pkt
│
└── images/
    ├── topology.png
    ├── ping-test-1.png
    └── ping-test-2.png

2.2 Learning Outcomes

This project provided practical experience in the following networking concepts:

- IPv4 Addressing
- Network Subnetting
- Static Routing
- DHCP Configuration
- DNS Configuration
- Network Address Translation (NAT)
- Wireless Networking
- End-to-End Network Connectivity Testing
- Cisco Packet Tracer Network Simulation



2.3 Author

Samidul Islam Imran Kayes

B.Sc. in Computer Science and Engineering

Academic Networking Project using Cisco Packet Tracer
