# CCNA Day 2 - Basic Networking

## 1. What is the Internet?
The Internet is a global network of interconnected networks.
Remember: Internet = Network of Networks.

## 2. Components of a Network
- PC / Laptop
- NIC (Network Interface Card)
- Network cables and connectors
- Network devices
- Transmission media

### What is NIC?
NIC stands for Network Interface Card. It allows a device to connect to a network. A physical Ethernet NIC has a MAC address, generally assigned by its manufacturer.

### What is a Host?
A host is a device connected to a network that communicates using an IP address. Examples: PC, laptop, server and smartphone.

## 3. Wired vs Wireless
- Wired: Uses physical cables and is generally more stable.
- Wireless: Uses radio signals and can experience interference.

## 4. What is Network Topology?
Network topology is the physical or logical arrangement of network devices and their connections.

### Types of Topology

1. Bus Topology: All devices connect through a single backbone cable.
2. Star Topology: All devices connect to a central device, such as a switch.
3. Mesh Topology: Every device connects to every other device in a full mesh.
4. Partial Mesh Topology: Some devices have multiple connections, but not all devices connect to each other.
5. Ring Topology: Devices connect to neighboring devices in a circular arrangement.

### Full Mesh Link Formula
L = N(N-1)/2

Where:
- L = Number of links
- N = Number of devices

Example: For 4 routers:
L = 4(4-1)/2 = 6 links.

## 5. What is a Router?
A router is a Layer 3 networking device that connects different IP networks and forwards packets based on destination IP addresses.

## 6. Unicast, Multicast and Broadcast
- Unicast: One sender to one receiver (one-to-one).
- Multicast: One sender to a selected group of receivers.
- Broadcast: One sender to all devices in a broadcast domain.

## 7. Network Devices

### Hub
A Layer 1 device used to connect multiple devices in a LAN. It forwards incoming data to all other ports.

### Bridge
A Layer 2 device used to connect LAN segments and filter traffic using MAC addresses.

### Switch
A Layer 2 device that forwards Ethernet frames based on MAC addresses.

### Gateway
An entry or exit point for communication between networks. A typical LAN uses a router interface as its default gateway.

### Modem
Modem stands for Modulator-Demodulator.
- Modulation: Converts digital data into signals suitable for transmission.
- Demodulation: Recovers digital data from received signals.

### Repeater
A Layer 1 device that regenerates signals to extend transmission distance.

### Access Point (AP)
An Access Point allows wireless devices to connect to a wired network through Wi-Fi.

Examples of vendors:
- Cisco
- Aruba
- Meraki
- Ruckus
- Ubiquiti

## 8. What is Routing?
Routing is the process of selecting a path and forwarding packets from one network to another.

## 9. What is IEEE 802.11n?
802.11n is a Wi-Fi standard, also known as Wi-Fi 4.
- Supports 2.4 GHz and 5 GHz.
- Supports MIMO technology.
- Theoretical maximum speed is up to 600 Mbps.

Note: 1300 Mbps is commonly associated with certain 802.11ac configurations, not the standard maximum of 802.11n.

## 10. Interview Questions
1. What is the Internet?
2. What is NIC?
3. What is a MAC address?
4. What is a host?
5. What is network topology?
6. Explain bus, star and mesh topology.
7. What is the full mesh link formula?
8. Difference between hub and switch?
9. Difference between router and gateway?
10. Explain unicast, multicast and broadcast.
11. What is a modem?
12. What is an Access Point?
13. What is a repeater?
14. What is routing?
15. What is IEEE 802.11n?

## 11. Practical Exercises
1. Draw a star topology with 4 PCs and 1 switch.
2. Draw a full mesh topology with 4 routers.
3. Calculate full mesh links for 5 routers.
4. Explain hub vs switch.
5. Explain how a router connects a LAN to the Internet.
